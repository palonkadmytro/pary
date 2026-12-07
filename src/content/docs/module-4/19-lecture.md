---
title: "Використання PDO для роботи з БД"
description: "Архітектура PDO і порівняння з mysqli, DSN і опції підключення, query/exec/prepare, підготовлені запити поглиблено (іменовані й позиційні заповнювачі, bindValue і типи, LIMIT, IN), режими вибірки, rowCount і lastInsertId, транзакції та ACID, блокування й рівні ізоляції, обробка помилок через PDOException і SQLSTATE, організація коду доступу до даних."
type: lecture
pair: 19
topic: 69
---

## Мета заняття

- Узагальнити досвід роботи з PDO з практичних 8–12 і зрозуміти, як PDO влаштований: класи `PDO`, `PDOStatement`, `PDOException`.
- Свідомо обирати між `query()`, `exec()` і `prepare()` + `execute()`.
- Глибоко розібратися з підготовленими запитами: типи заповнювачів, прив'язка значень і типів, пастки з `LIMIT`, `IN` і повторними іменами.
- Опанувати режими вибірки, які економлять код: `FETCH_COLUMN`, `FETCH_KEY_PAIR`, `FETCH_GROUP`, `FETCH_UNIQUE`.
- Використовувати транзакції для операцій, що складаються з кількох запитів, і розуміти властивості ACID.
- Знати, що таке рівні ізоляції, блокування рядків і взаємоблокування (deadlock).
- Правильно обробляти помилки БД: розпізнавати їх за кодом SQLSTATE, перетворювати на зрозумілі повідомлення і не розкривати деталі користувачу.

## План лекції

1. PDO в екосистемі PHP.
2. Підключення: DSN та опції.
3. Три способи виконати запит.
4. Підготовлені запити поглиблено.
5. Отримання результатів: режими вибірки.
6. Зміна даних: `rowCount()`, `lastInsertId()`, upsert.
7. Транзакції.
8. Одночасний доступ: ізоляція і блокування.
9. Обробка помилок.
10. Організація коду доступу до даних.

## 1. PDO в екосистемі PHP

**PDO** (PHP Data Objects) — вбудований у PHP **єдиний інтерфейс доступу до баз даних**. Код працює з об'єктами PDO однаково, а конкретну СУБД обслуговує **драйвер**: `pdo_mysql`, `pdo_sqlite`, `pdo_pgsql` та інші.

```text
  Ваш код ──► PDO / PDOStatement ──► драйвер pdo_mysql  ──► MySQL / MariaDB
                                 ├─► драйвер pdo_sqlite ──► файл .sqlite
                                 └─► драйвер pdo_pgsql  ──► PostgreSQL
```

Важливо розуміти межі цієї абстракції: PDO уніфікує **API** (як підключитися, виконати запит, отримати рядки), але **не SQL**. Запит з `LIMIT 10 OFFSET 20` чи `AUTO_INCREMENT` залежить від СУБД, і при переході з MySQL на PostgreSQL SQL доведеться перевірити.

| | PDO | mysqli |
|---|---|---|
| СУБД | Понад 10 драйверів | Лише MySQL/MariaDB |
| Стиль | Об'єктний | Об'єктний і процедурний |
| Іменовані заповнювачі `:name` | Так | Ні, лише `?` |
| Вибірка в об'єкти класу | Так | Обмежено |
| Специфічні можливості MySQL (асинхронні запити, multi-query) | Частково | Повніше |
| Використовують фреймворки | Laravel, Symfony (Doctrine DBAL) | Рідко |

Для більшості проєктів PDO — стандартний вибір; саме його ми використовуємо в «Міні-блозі».

Три класи, з якими ви працюєте:

| Клас | Що представляє | Головні методи |
|---|---|---|
| `PDO` | З'єднання з БД | `prepare()`, `query()`, `exec()`, `beginTransaction()`, `lastInsertId()` |
| `PDOStatement` | Підготовлений запит і його результат | `execute()`, `bindValue()`, `fetch()`, `fetchAll()`, `rowCount()` |
| `PDOException` | Помилка БД | `getMessage()`, `getCode()`, властивість `errorInfo` |

## 2. Підключення: DSN та опції

**DSN** (Data Source Name) — рядок, що описує, куди і як підключатися. Його формат залежить від драйвера:

```php
// MySQL / MariaDB
$dsn = 'mysql:host=127.0.0.1;port=3306;dbname=mini_blog;charset=utf8mb4';

// SQLite — файл або база в оперативній пам'яті (для тестів)
$dsn = 'sqlite:' . __DIR__ . '/storage/blog.sqlite';
$dsn = 'sqlite::memory:';

// PostgreSQL
$dsn = 'pgsql:host=127.0.0.1;port=5432;dbname=mini_blog';
```

Параметр `charset=utf8mb4` у DSN обов'язковий для MySQL: без нього з'єднання може використовувати інше кодування, і кирилиця або емодзі перетворяться на `????`.

### Опції з'єднання

На П8 ми задали три опції у функції `db()`. Нагадаємо їх і додамо ще кілька корисних:

| Опція | Значення | Навіщо |
|---|---|---|
| `PDO::ATTR_ERRMODE` | `PDO::ERRMODE_EXCEPTION` | Помилки — винятки (з PHP 8.0 це значення за замовчуванням, але явність не завадить) |
| `PDO::ATTR_DEFAULT_FETCH_MODE` | `PDO::FETCH_ASSOC` | Рядки — асоціативні масиви без дублювання числовими ключами |
| `PDO::ATTR_EMULATE_PREPARES` | `false` | Справжні серверні підготовлені запити; числа повертаються як `int` |
| `PDO::ATTR_STRINGIFY_FETCHES` | `false` | Не перетворювати числа на рядки при вибірці |
| `PDO::ATTR_TIMEOUT` | Секунди | Тайм-аут підключення |
| `PDO::ATTR_PERSISTENT` | `true` | Постійні з'єднання між запитами. Обережно: «залишки» незавершених транзакцій і змінних сесії переходять до наступного запиту |

### Класи драйверів (PHP 8.4)

У PHP 8.4 з'явилися підкласи для конкретних драйверів — `Pdo\Mysql`, `Pdo\Sqlite`, `Pdo\Pgsql` — і фабричний метод `PDO::connect()`, який повертає об'єкт потрібного підкласу. Специфічні для драйвера константи й методи тепер живуть у цих класах:

```php
$pdo = PDO::connect($dsn, $user, $pass, [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
    Pdo\Mysql::ATTR_INIT_COMMAND => "SET time_zone = '+00:00'", // виконати одразу після підключення
]);

var_dump($pdo instanceof Pdo\Mysql); // true
```

Старі імена на кшталт `PDO::MYSQL_ATTR_INIT_COMMAND` у PHP 8.5 позначено застарілими. Звичайний `new PDO(...)` продовжує працювати, тож код з П8 змінювати не обов'язково.

:::tip[Одне з'єднання на запит]
Створення з'єднання з MySQL — дорога операція (мережа, автентифікація). Тому функція `db()` і клас `Database` з П12 створюють PDO **ліниво і один раз** за HTTP-запит, а всі репозиторії отримують той самий об'єкт.
:::

## 3. Три способи виконати запит

| Метод | Повертає | Коли використовувати |
|---|---|---|
| `$pdo->query($sql)` | `PDOStatement` з результатом | `SELECT` **без даних ззовні**: `SELECT COUNT(*) FROM posts` |
| `$pdo->exec($sql)` | Кількість змінених рядків (`int`) | Команди без результату і без даних ззовні: `CREATE TABLE`, `SET ...` |
| `$pdo->prepare($sql)` + `execute($params)` | `PDOStatement` | **Будь-який** запит, у якому є значення змінних |

```php
// Без параметрів — query
$total = (int) $pdo->query('SELECT COUNT(*) FROM posts')->fetchColumn();

// Службові команди — exec
$pdo->exec('CREATE TABLE IF NOT EXISTS tags (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50) UNIQUE)');

// Будь-які дані ззовні — тільки prepare
$stmt = $pdo->prepare('SELECT * FROM posts WHERE user_id = :uid ORDER BY created_at DESC');
$stmt->execute(['uid' => $userId]);
```

Правило просте: якщо в тексті SQL з'являється змінна PHP, — це `prepare()`. Навіть якщо змінна «точно ціла» сьогодні, завтра код змінять.

## 4. Підготовлені запити поглиблено

### Життєвий цикл

```text
prepare()  ──►  шаблон SQL надсилається серверу, розбирається, план виконання зберігається
execute()  ──►  надсилаються лише значення; сервер виконує вже готовий план
execute()  ──►  ...можна повторювати з іншими значеннями
fetch()    ──►  отримання рядків результату
```

Тому підготовлений запит не лише захищає від SQL-ін'єкцій (лекція 13), а й прискорює **багаторазове** виконання:

```php
// Масова вставка: один prepare, багато execute
$stmt = $pdo->prepare('INSERT INTO tags (name) VALUES (:name)');
foreach (['php', 'mysql', 'pdo', 'rest'] as $tag) {
    $stmt->execute(['name' => $tag]);
}
```

### Іменовані та позиційні заповнювачі

```php
// Позиційні — порядок значень відповідає порядку знаків ?
$stmt = $pdo->prepare('SELECT * FROM posts WHERE user_id = ? AND created_at >= ?');
$stmt->execute([$userId, '2026-01-01']);

// Іменовані — порядок не важливий, запит читабельніший
$stmt = $pdo->prepare('SELECT * FROM posts WHERE user_id = :uid AND created_at >= :since');
$stmt->execute(['since' => '2026-01-01', 'uid' => $userId]);
```

Змішувати `?` і `:name` в одному запиті не можна. Ще одна пастка: при **вимкненій емуляції** (наш випадок) одне іменоване значення не можна використати двічі — `WHERE title LIKE :q OR body LIKE :q` дасть `SQLSTATE[HY093]: Invalid parameter number`. Саме тому в `PostRepository::searchCondition()` (П12) заповнювачі називаються `:q1` і `:q2`.

### `bindValue()`, `bindParam()` і типи

`execute($array)` передає всі значення як рядки (`PDO::PARAM_STR`). Найчастіше це не проблема — MySQL сам приведе `'5'` до числа. Але іноді тип важливий, і тоді значення прив'язують явно:

```php
$stmt = $pdo->prepare('SELECT * FROM posts ORDER BY created_at DESC LIMIT :limit OFFSET :offset');
$stmt->bindValue('limit', $perPage, PDO::PARAM_INT);
$stmt->bindValue('offset', ($page - 1) * $perPage, PDO::PARAM_INT);
$stmt->execute();
```

| Константа | Тип |
|---|---|
| `PDO::PARAM_STR` | Рядок (за замовчуванням) |
| `PDO::PARAM_INT` | Ціле число |
| `PDO::PARAM_BOOL` | Логічне значення |
| `PDO::PARAM_NULL` | SQL `NULL` |
| `PDO::PARAM_LOB` | Великі двійкові дані (файли, зображення) |

`LIMIT` — класичний випадок: з увімкненою емуляцією `execute(['limit' => 10])` підставить `LIMIT '10'`, і MySQL відповість синтаксичною помилкою. `bindValue(..., PDO::PARAM_INT)` працює в будь-якому режимі.

`bindParam()` відрізняється від `bindValue()` тим, що прив'язує **змінну за посиланням**: її значення читається в момент `execute()`, а не в момент прив'язки.

```php
$stmt = $pdo->prepare('INSERT INTO tags (name) VALUES (:name)');
$stmt->bindParam('name', $name);
foreach (['laravel', 'symfony'] as $name) {
    $stmt->execute();   // щоразу береться поточне значення $name
}
```

На практиці `bindValue()` або масив у `execute()` зрозуміліші — `bindParam()` трапляється рідко.

### Що не можна передати заповнювачем

Заповнювачі — лише для **значень**. Імена таблиць і стовпців, `ASC`/`DESC`, ключові слова — частина структури запиту, для них використовують білі списки (`match`, як у сортуванні «Міні-блогу»). Список `IN (...)` будують, генеруючи потрібну кількість знаків `?`:

```php
function find_posts_by_ids(PDO $pdo, array $ids): array
{
    $ids = array_values(array_unique(array_map('intval', $ids)));
    if ($ids === []) {
        return [];             // IN () — синтаксична помилка, тому окремий випадок
    }
    $marks = implode(',', array_fill(0, count($ids), '?'));
    $stmt = $pdo->prepare("SELECT * FROM posts WHERE id IN ({$marks})");
    $stmt->execute($ids);
    return $stmt->fetchAll();
}
```

## 5. Отримання результатів: режими вибірки

### Методи

| Метод | Повертає |
|---|---|
| `fetch()` | Наступний рядок або `false`, якщо рядків більше немає |
| `fetchAll()` | Масив усіх рядків (порожній масив, якщо нічого не знайдено) |
| `fetchColumn($n = 0)` | Значення одного стовпця наступного рядка або `false` |
| `fetchObject(Class::class)` | Наступний рядок як об'єкт класу |
| `foreach ($stmt as $row)` | Перебір рядків по одному |

```php
$post = $stmt->fetch() ?: null;                 // false → null: зручно для ?array
$count = (int) $stmt->fetchColumn();            // одне число
```

### Режими, що економлять код

Другий аргумент `fetchAll()` визначає форму результату. Кілька режимів позбавляють від ручних циклів і `array_column()`:

```php
// FETCH_COLUMN — плаский список значень одного стовпця
$titles = $pdo->query('SELECT title FROM posts')->fetchAll(PDO::FETCH_COLUMN);
// ['Вступ', 'Масиви', 'PDO']

// FETCH_KEY_PAIR — словник з двох стовпців: перший — ключ, другий — значення
$names = $pdo->query('SELECT id, name FROM users')->fetchAll(PDO::FETCH_KEY_PAIR);
// [1 => 'Олена', 2 => 'Петро'] — ідеально для <select>

// FETCH_UNIQUE — індексація за першим стовпцем
$byId = $pdo->query('SELECT id, title, views FROM posts')->fetchAll(PDO::FETCH_UNIQUE | PDO::FETCH_ASSOC);
// [1 => ['title' => 'Вступ', 'views' => 120], 2 => [...]]

// FETCH_GROUP — групування за першим стовпцем
$commentsByPost = $pdo->query('SELECT post_id, author, body FROM comments')->fetchAll(PDO::FETCH_GROUP | PDO::FETCH_ASSOC);
// [5 => [['author' => 'Оля', 'body' => '...'], [...]], 7 => [...]]

// FETCH_GROUP | FETCH_COLUMN — групування значень
$tagsByPost = $pdo->query('SELECT pt.post_id, t.name FROM post_tag pt JOIN tags t ON t.id = pt.tag_id')
    ->fetchAll(PDO::FETCH_GROUP | PDO::FETCH_COLUMN);
// [5 => ['php', 'pdo'], 7 => ['mysql']]
```

### Рядки як об'єкти

`PDO::FETCH_OBJ` повертає об'єкти `stdClass` (`$post->title`). Режим `PDO::FETCH_CLASS` заповнює властивості об'єкта вашого класу, але робить це **до** виклику конструктора і в обхід його перевірок — з `readonly`-властивостями і просуванням у конструкторі він погано поєднується. Надійніше мати явний фабричний метод (лекція 11):

```php
final readonly class Post
{
    public function __construct(
        public int $id,
        public string $title,
        public string $body,
        public DateTimeImmutable $createdAt,
    ) {}

    public static function fromRow(array $row): self
    {
        return new self(
            id: (int) $row['id'],
            title: $row['title'],
            body: $row['body'],
            createdAt: new DateTimeImmutable($row['created_at']),
        );
    }
}

$posts = array_map(Post::fromRow(...), $stmt->fetchAll());
```

:::note[Великі вибірки]
`fetchAll()` завантажує всі рядки в пам'ять PHP. Для експорту сотень тисяч рядків перебирайте результат через `foreach ($stmt as $row)` або `while ($row = $stmt->fetch())`. Драйвер MySQL за замовчуванням все одно буферизує весь результат на боці клієнта; для дуже великих вибірок буферизацію вимикають атрибутом `Pdo\Mysql::ATTR_USE_BUFFERED_QUERY => false`, але тоді до завершення читання не можна виконувати інші запити на цьому з'єднанні.
:::

## 6. Зміна даних: `rowCount()`, `lastInsertId()`, upsert

```php
// Ідентифікатор щойно вставленого рядка (стовпець AUTO_INCREMENT)
$stmt = $pdo->prepare('INSERT INTO posts (user_id, title, body) VALUES (?, ?, ?)');
$stmt->execute([$userId, $title, $body]);
$id = (int) $pdo->lastInsertId();   // повертає рядок — приводимо до int

// Кількість рядків, які змінив UPDATE або DELETE
$stmt = $pdo->prepare('DELETE FROM posts WHERE id = ? AND user_id = ?');
$stmt->execute([$id, $userId]);
if ($stmt->rowCount() === 0) {
    abort(404, 'Пост не знайдено або він не ваш');
}
```

Особливості `rowCount()`:

- Для `SELECT` результат не гарантований (залежить від драйвера) — для підрахунку використовуйте `SELECT COUNT(*)`.
- MySQL рахує лише **фактично змінені** рядки: `UPDATE` з тими самими значеннями поверне `0`, хоча рядок знайдено. Тому для перевірки існування перед оновленням краще окремий `SELECT` (як у `edit.php`) або атрибут `Pdo\Mysql::ATTR_FOUND_ROWS => true`.

### Upsert: вставити або оновити

Типова задача — лічильник переглядів, налаштування користувача, кошик: «якщо запису немає — створити, якщо є — оновити». Виконувати `SELECT`, а потім `INSERT` або `UPDATE` ненадійно: між двома запитами інший процес встигне вставити той самий рядок. MySQL дозволяє зробити це одним атомарним запитом за наявності унікального ключа:

```sql
CREATE TABLE post_views (
    post_id INT UNSIGNED NOT NULL,
    view_date DATE NOT NULL,
    views INT UNSIGNED NOT NULL DEFAULT 0,
    PRIMARY KEY (post_id, view_date)
);
```

```php
$stmt = $pdo->prepare('
    INSERT INTO post_views (post_id, view_date, views) VALUES (:post_id, CURDATE(), 1)
    ON DUPLICATE KEY UPDATE views = views + 1
');
$stmt->execute(['post_id' => $postId]);
```

## 7. Транзакції

### Навіщо

Багато операцій складаються з кількох запитів, які мають виконатися **разом або не виконатися зовсім**:

- створити пост і прив'язати до нього теги (`posts` + `post_tag`);
- оформити замовлення: вставити `orders`, рядки `order_items`, зменшити залишок `products.stock`;
- переказати бали з одного рахунку на інший.

Якщо після першого запиту виникне помилка (порушення обмеження, обрив з'єднання), без транзакції в БД залишиться «половина» операції: пост без тегів, замовлення без товарів, бали, що зникли з одного рахунку і не з'явилися на іншому.

**Транзакція** (transaction) — група запитів, яку СУБД виконує як єдине ціле. Вона гарантує властивості **ACID**:

| Властивість | Значення |
|---|---|
| **Atomicity** — атомарність | Або всі зміни, або жодної |
| **Consistency** — узгодженість | Після транзакції БД задовольняє всі обмеження (ключі, `NOT NULL`, `UNIQUE`) |
| **Isolation** — ізольованість | Паралельні транзакції не бачать незавершених змін одна одної (у межах рівня ізоляції) |
| **Durability** — довговічність | Підтверджені зміни зберігаються навіть після збою сервера |

У MySQL транзакції підтримує рушій **InnoDB** (за замовчуванням для нових таблиць). Таблиці MyISAM транзакцій не підтримують.

### Шаблон транзакції в PDO

```php
function create_post_with_tags(PDO $pdo, int $userId, string $title, string $body, array $tagIds): int
{
    $pdo->beginTransaction();
    try {
        $stmt = $pdo->prepare('INSERT INTO posts (user_id, title, body) VALUES (?, ?, ?)');
        $stmt->execute([$userId, $title, $body]);
        $postId = (int) $pdo->lastInsertId();

        $link = $pdo->prepare('INSERT INTO post_tag (post_id, tag_id) VALUES (?, ?)');
        foreach ($tagIds as $tagId) {
            $link->execute([$postId, $tagId]);   // неіснуючий tag_id → помилка зовнішнього ключа
        }

        $pdo->commit();                          // підтвердити всі зміни
        return $postId;
    } catch (Throwable $e) {
        $pdo->rollBack();                        // скасувати все, що встигли зробити
        throw $e;                                // і передати помилку далі
    }
}
```

Ключові моменти:

- `catch (Throwable)`, а не лише `PDOException`: транзакцію треба відкотити за **будь-якої** помилки, зокрема `TypeError` у вашому коді.
- Після `rollBack()` виняток **перекидається далі** — транзакція не повинна «ковтати» помилку.
- Поки транзакція не підтверджена, інші з'єднання не бачать нового поста.

Цей шаблон зручно оформити функцією вищого порядку, щоб не повторювати `try/catch`:

```php
function transaction(PDO $pdo, callable $callback): mixed
{
    $pdo->beginTransaction();
    try {
        $result = $callback($pdo);
        $pdo->commit();
        return $result;
    } catch (Throwable $e) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }
        throw $e;
    }
}

$orderId = transaction(db(), function (PDO $pdo) use ($cart, $userId): int {
    // ... INSERT orders, INSERT order_items, UPDATE products
    return $id;
});
```

:::caution[Неявне підтвердження в MySQL]
Команди, що змінюють структуру (`CREATE TABLE`, `ALTER TABLE`, `DROP`, `TRUNCATE`), у MySQL **автоматично підтверджують** поточну транзакцію. Їх неможливо відкотити, а наступний виклик `commit()` у PHP 8 кине виняток «There is no active transaction». Не змішуйте зміни структури і даних в одній транзакції.
:::

## 8. Одночасний доступ: ізоляція і блокування

### Втрачене оновлення

Нехай на складі 1 ноутбук і два покупці одночасно оформлюють замовлення:

```text
Покупець A: SELECT stock → 1          Покупець B: SELECT stock → 1
Покупець A: 1 > 0, продаємо           Покупець B: 1 > 0, продаємо
Покупець A: UPDATE stock = 0          Покупець B: UPDATE stock = 0
                    → продано 2 ноутбуки, які існують в одному екземплярі
```

Транзакція сама по собі цього не запобігає: обидві транзакції прочитали значення до того, як інша його змінила.

### Розв'язок 1: атомарне оновлення з умовою

Найпростіше — перенести перевірку в сам `UPDATE`:

```php
$stmt = $pdo->prepare('UPDATE products SET stock = stock - :qty WHERE id = :id AND stock >= :qty2');
$stmt->execute(['qty' => $qty, 'qty2' => $qty, 'id' => $productId]);
if ($stmt->rowCount() === 0) {
    throw new OutOfStockException($productId);
}
```

### Розв'язок 2: блокування рядка `SELECT ... FOR UPDATE`

Якщо між читанням і записом потрібна складна логіка в PHP, рядок блокують до кінця транзакції:

```php
transaction($pdo, function (PDO $pdo) use ($productId, $qty): void {
    $stmt = $pdo->prepare('SELECT stock FROM products WHERE id = ? FOR UPDATE');
    $stmt->execute([$productId]);
    $stock = (int) $stmt->fetchColumn();   // інші FOR UPDATE на цьому рядку чекають

    if ($stock < $qty) {
        throw new OutOfStockException($productId);
    }
    $pdo->prepare('UPDATE products SET stock = stock - ? WHERE id = ?')->execute([$qty, $productId]);
});
```

### Рівні ізоляції

| Рівень | Що може побачити транзакція | Примітка |
|---|---|---|
| `READ UNCOMMITTED` | Навіть непідтверджені зміни інших («брудне читання») | Майже не використовується |
| `READ COMMITTED` | Лише підтверджені зміни; повторне читання може дати інший результат | За замовчуванням у PostgreSQL |
| `REPEATABLE READ` | Знімок даних на момент першого читання | **За замовчуванням в InnoDB** |
| `SERIALIZABLE` | Ніби транзакції виконуються по черзі | Найповільніший |

### Взаємоблокування

Якщо транзакція A заблокувала рядок 1 і чекає рядок 2, а транзакція B — навпаки, виникає **взаємоблокування** (deadlock). InnoDB виявляє його і відкочує одну з транзакцій з помилкою `SQLSTATE 40001` (код MySQL 1213). Правильна реакція — **повторити** транзакцію кілька разів. Щоб такі ситуації були рідшими, блокуйте рядки завжди в однаковому порядку (наприклад, за зростанням `id`) і робіть транзакції короткими: жодних HTTP-запитів до зовнішніх API чи відправлення пошти всередині транзакції.

## 9. Обробка помилок

### Режими помилок

| Режим | Поведінка |
|---|---|
| `ERRMODE_SILENT` | Методи повертають `false`, деталі — у `errorInfo()`. Помилки легко пропустити |
| `ERRMODE_WARNING` | Те саме плюс попередження PHP |
| `ERRMODE_EXCEPTION` | Виняток `PDOException` — **рекомендований** і з PHP 8.0 типовий режим |

### Що містить `PDOException`

```php
try {
    $stmt = $pdo->prepare('INSERT INTO users (name, email, password_hash) VALUES (?, ?, ?)');
    $stmt->execute([$name, $email, $hash]);
} catch (PDOException $e) {
    $e->getCode();       // '23000' — SQLSTATE (рядок!)
    $e->errorInfo[0];    // '23000' — SQLSTATE
    $e->errorInfo[1];    // 1062     — код помилки драйвера MySQL
    $e->errorInfo[2];    // "Duplicate entry 'olena@example.com' for key 'email'"
}
```

**SQLSTATE** — стандартний п'ятисимвольний код класу помилки, однаковий для різних СУБД. Код драйвера уточнює причину:

| SQLSTATE | Код MySQL | Причина | Реакція застосунку |
|---|---|---|---|
| `23000` | 1062 | Дублікат унікального ключа | «Такий email уже зареєстровано» (422) |
| `23000` | 1451 / 1452 | Порушення зовнішнього ключа | «Неможливо видалити: є залежні записи» / «Некоректне посилання» |
| `23000` | 1048 | `NULL` у стовпці `NOT NULL` | Помилка в коді — 500 |
| `42S02` | 1146 | Таблиці не існує | Не виконано міграцію — 500 |
| `42000` | 1064 | Синтаксична помилка SQL | Помилка в коді — 500 |
| `40001` | 1213 | Взаємоблокування | Повторити транзакцію |
| `HY000` | 2002 / 1045 | Немає з'єднання / доступ заборонено | Сторінка «Сервіс тимчасово недоступний» (503) |

### Перетворення на винятки предметної області

Ловіть лише ті помилки, які **знаєте, як обробити**, і перетворюйте їх на зрозумілі винятки. Решта хай спливає до глобального обробника (П14, лекція 15):

```php
final class EmailAlreadyTakenException extends RuntimeException {}

function register_user(PDO $pdo, string $name, string $email, string $password): int
{
    try {
        $stmt = $pdo->prepare('INSERT INTO users (name, email, password_hash) VALUES (?, ?, ?)');
        $stmt->execute([$name, $email, password_hash($password, PASSWORD_DEFAULT)]);
        return (int) $pdo->lastInsertId();
    } catch (PDOException $e) {
        if (($e->errorInfo[1] ?? null) === 1062) {
            throw new EmailAlreadyTakenException('Цей email уже зареєстровано', previous: $e);
        }
        throw $e;   // будь-яка інша помилка — не наша відповідальність
    }
}
```

Така перевірка надійніша, ніж `SELECT` «чи є такий email» перед `INSERT`: між двома запитами інший користувач може зареєструватися з тим самим email, а унікальний індекс гарантує цілісність за будь-яких умов.

:::danger[Повідомлення помилок — не для користувача]
Текст `PDOException` містить фрагменти SQL, імена таблиць, а при помилці підключення — ім'я користувача й хост БД. Виводьте його лише в журнал (`error_log((string) $e)`); користувачу — загальне повідомлення. Окремо стежте, щоб виняток з конструктора `new PDO()` не потрапив на екран з трасуванням стека: у старих версіях PHP у ньому був видимий навіть пароль.
:::

## 10. Організація коду доступу до даних

За модуль код роботи з БД у «Міні-блозі» пройшов шлях від SQL-запитів прямо в сторінках (П8) через функції в `includes/posts.php` (П9) до класу `PostRepository` (П12). Підсумуємо рівні абстракції, які зустрічаються в PHP-проєктах:

| Рівень | Приклад | Плюси | Мінуси |
|---|---|---|---|
| Чистий PDO у сторінках | `db()->prepare(...)` в `index.php` | Просто, швидко на старті | Дублювання, SQL розкиданий по проєкту |
| Функції / репозиторій | `PostRepository::find()` | SQL в одному місці, легко тестувати | Код пишемо вручну |
| Конструктор запитів (query builder) | `$db->table('posts')->where('id', 5)->first()` | Менше рядків SQL, безпечні значення за замовчуванням | Ще одна бібліотека, складні запити все одно пишуть на SQL |
| ORM | Doctrine, Eloquent (Laravel): `Post::find(5)->comments` | Об'єкти замість рядків, зв'язки, міграції | Складність, приховані запити (N+1), продуктивність |

Незалежно від рівня, під капотом завжди PDO і підготовлені запити — тому розуміння цієї лекції потрібне і тим, хто працюватиме з фреймворками.

### Тестування з SQLite у пам'яті

Завдяки впровадженню залежностей репозиторій можна протестувати без MySQL — на базі в оперативній пам'яті, що створюється і зникає разом зі скриптом:

```php
$pdo = new PDO('sqlite::memory:', options: [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);
$pdo->exec('CREATE TABLE tags (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT UNIQUE)');

$repo = new TagRepository($pdo);
$id = $repo->create('php');
assert($repo->find($id)['name'] === 'php');
```

SQL MySQL і SQLite трохи відрізняються (`AUTO_INCREMENT` проти `AUTOINCREMENT`, функції дат), тому для серйозних тестів використовують окрему тестову базу MySQL, а SQLite — для швидких перевірок логіки.

## Підсумки

- **PDO** — єдиний API для різних СУБД через драйвери; він уніфікує виклики, але не діалекти SQL.
- DSN містить драйвер, хост, базу і `charset=utf8mb4`; базові опції — винятки, `FETCH_ASSOC`, вимкнена емуляція. У PHP 8.4 з'явилися класи `Pdo\Mysql`, `Pdo\Sqlite` і `PDO::connect()`.
- `query()` і `exec()` — лише для SQL без зовнішніх даних; усе інше — `prepare()` + `execute()`.
- Заповнювачі — для значень; `LIMIT`/`OFFSET` прив'язуємо з `PDO::PARAM_INT`; з вимкненою емуляцією одне ім'я не можна використати двічі; `IN (...)` будуємо з потрібної кількості `?`.
- Режими `FETCH_COLUMN`, `FETCH_KEY_PAIR`, `FETCH_UNIQUE`, `FETCH_GROUP` замінюють ручні цикли; для об'єктів — фабричний метод `fromRow()`.
- `lastInsertId()` — id нового рядка, `rowCount()` — кількість фактично змінених; upsert — `INSERT ... ON DUPLICATE KEY UPDATE`.
- **Транзакції** забезпечують ACID: `beginTransaction()` → запити → `commit()`, при будь-якій помилці — `rollBack()` і повторне кидання винятку.
- Одночасний доступ: атомарні `UPDATE ... WHERE stock >= ?`, `SELECT ... FOR UPDATE`, короткі транзакції, повторення при deadlock.
- Помилки розпізнаємо за SQLSTATE і кодом драйвера (`errorInfo[1]`), перетворюємо на винятки предметної області, деталі пишемо лише в журнал.

## Контрольні питання

1. Що уніфікує PDO, а що — ні? Чим PDO відрізняється від mysqli?
2. З чого складається DSN для MySQL? Навіщо в ньому `charset=utf8mb4`?
3. Чим відрізняються `query()`, `exec()` і `prepare()`? Наведіть приклад запиту для кожного.
4. Які два етапи має підготовлений запит? Чому він захищає від SQL-ін'єкцій і прискорює повторне виконання?
5. Чому при вимкненій емуляції запит `WHERE title LIKE :q OR body LIKE :q` завершується помилкою? Як це виправити?
6. Навіщо `bindValue(..., PDO::PARAM_INT)` для `LIMIT`? Чим `bindParam()` відрізняється від `bindValue()`?
7. Що повертають режими `FETCH_COLUMN`, `FETCH_KEY_PAIR` і `FETCH_GROUP`? Наведіть задачу для кожного.
8. Чому `rowCount()` після `UPDATE` може повернути 0, хоча рядок існує?
9. Що таке транзакція і властивості ACID? Опишіть шаблон транзакції в PDO і поясніть, чому ловимо `Throwable`.
10. Що таке втрачене оновлення? Назвіть два способи його уникнути.
11. Що таке взаємоблокування і як на нього має реагувати застосунок?
12. Як розпізнати помилку «дублікат email» у `PDOException`? Чому перевірка через унікальний індекс надійніша за попередній `SELECT`?

## Домашнє завдання

1. Додайте в «Міні-блог» теги: таблиці `tags` і `post_tag` (зовнішні ключі з `ON DELETE CASCADE`), поле «Теги через кому» у формі створення поста. Створення поста разом з тегами виконайте **в транзакції**; нові теги вставляйте через `INSERT ... ON DUPLICATE KEY UPDATE` або `INSERT IGNORE`.
2. На сторінці списку постів виведіть теги кожного поста, отримавши їх **одним** запитом для всієї сторінки з режимом `FETCH_GROUP | FETCH_COLUMN` (без N+1).
3. У `register.php` замініть попередню перевірку «чи є такий email» (або доповніть її) обробкою `PDOException` з кодом 1062 і власним винятком `EmailAlreadyTakenException`. Перевірте, що користувач бачить зрозуміле повідомлення, а не текст помилки SQL.

**Що здати:** SQL-скрипт міграції, змінені PHP-файли, скриншоти сторінки зі списком тегів і повідомлення про зайнятий email; коротке пояснення, що станеться з постом, якщо один із тегів не вдасться вставити.
