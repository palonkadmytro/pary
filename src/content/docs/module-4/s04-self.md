---
title: "Захист форм у PHP від SQL-ін'єкцій"
description: "Студент досліджує SQL-ін'єкції у власному навчальному середовищі та будує захищений CRUD-застосунок на PDO з підготовленими запитами, валідацією, екрануванням і CSRF-токенами."
type: self
topic: 9
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про механізм SQL-ін'єкцій та методи захисту від них, навчити працювати з базою даних MySQL через PDO з підготовленими запитами, валідувати й фільтрувати дані форм.
- **Дослідна (розвиваюча):** розвивати аналітичне мислення та вміння оцінювати вразливості веб-застосунків, досліджувати поведінку системи за некоректних вхідних даних.
- **Виховна (патріотична):** виховувати етичне ставлення до інформаційної безпеки, усвідомлення відповідальності за захист даних громадян і ролі кіберзахисту в обороноздатності України.

:::note[Обсяг і звітність]
**5 год. самостійної роботи, 4 семестр.**

Створіть у GitHub репозиторій з назвою роботи: PHP-скрипти (без паролів — лише `config.example.php`), `README.md` з інструкцією запуску (`php -S localhost:8000` або XAMPP) і скриншотами. Обов'язково додайте **SQL-скрипт створення бази даних** (без реальних паролів) і **скриншоти дослідження вразливості та її усунення**. Посилання надішліть викладачу через систему дистанційного навчання.
:::

:::danger[Лише у власному середовищі]
Експерименти з атаками виконуйте **тільки** у власній локальній навчальній базі даних. Спроби атакувати чужі системи є кримінальним правопорушенням (стаття 361 Кримінального кодексу України).
:::

## Короткі теоретичні відомості

### Що таке SQL-ін'єкція

**SQL-ін'єкція** — атака, за якої в поле форми вводять фрагмент SQL-коду, що змінює логіку запиту. Причина — **конкатенація** даних користувача з текстом запиту.

```php
// НЕБЕЗПЕЧНО
$sql = "SELECT * FROM users WHERE login = '$login'";
```

Якщо ввести `' OR '1'='1`, запит стає:

```sql
SELECT * FROM users WHERE login = '' OR '1'='1'
```

Умова завжди істинна — сервер повертає всіх користувачів. Різновиди атак: на основі `UNION` (дописування власного SELECT), сліпі (blind) ін'єкції (висновки за поведінкою сторінки), ін'єкції через повідомлення про помилки. Наслідки: обхід автентифікації, витік або знищення даних.

### PDO і підготовлені запити

**PDO** (PHP Data Objects) — уніфікований інтерфейс доступу до БД:

```php
<?php
declare(strict_types=1);

$pdo = new PDO('mysql:host=localhost;dbname=college;charset=utf8mb4', $dbUser, $dbPass, [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
]);

$stmt = $pdo->prepare('SELECT id, login, password_hash FROM users WHERE login = :login');
$stmt->execute(['login' => $_POST['login'] ?? '']);
$user = $stmt->fetch();

if ($user && password_verify($_POST['password'] ?? '', $user['password_hash'])) {
    echo 'Вхід виконано';
}
```

**Підготовлений запит** розділяє структуру і дані: сервер спершу отримує шаблон із заповнювачами (`:name` або `?`), а потім значення, які **ніколи** не інтерпретуються як SQL. Методи: `prepare()`, `execute([...])`, `bindValue()`, `fetch()`, `fetchAll()`.

:::caution[Що не можна параметризувати]
Заповнювачі підставляють лише **значення**. Імена таблиць, стовпців і ключові слова (`ASC`/`DESC`) параметрами передати не можна — їх звіряють з **білим списком** дозволених значень.
:::

### Три рівні захисту

| Рівень | Інструмент | Від чого захищає |
| --- | --- | --- |
| Запит до БД | підготовлені запити | SQL-ін'єкції |
| Вхідні дані | `filter_var`, `mb_strlen`, регулярні вирази | некоректні дані |
| Виведення | `htmlspecialchars()` | XSS |

Валідація:

```php
filter_var($email, FILTER_VALIDATE_EMAIL);
filter_var($age, FILTER_VALIDATE_INT, ['options' => ['min_range' => 14, 'max_range' => 100]]);
mb_strlen($name) <= 50;
```

**Принцип найменших привілеїв:** користувач БД застосунку має лише `SELECT, INSERT, UPDATE, DELETE` на свою базу, а не права `root`. Додатково: хеші паролів (`password_hash`), CSRF-токени, обмеження спроб входу, журналювання підозрілих запитів.

## Завдання

### Завдання 1. Підготовка бази даних і підключення

1. Створіть файл `schema.sql` і виконайте його в phpMyAdmin або консолі:

   ```sql
   CREATE DATABASE college CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   USE college;

   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       login VARCHAR(50) NOT NULL UNIQUE,
       email VARCHAR(100) NOT NULL UNIQUE,
       password_hash VARCHAR(255) NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

   CREATE TABLE students (
       id INT AUTO_INCREMENT PRIMARY KEY,
       last_name VARCHAR(50) NOT NULL,
       first_name VARCHAR(50) NOT NULL,
       group_name VARCHAR(20) NOT NULL,
       avg_grade DECIMAL(4,2) NOT NULL
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
   ```

2. Додайте щонайменше 15 записів у `students` (`INSERT INTO students (...) VALUES (...), (...);`).
3. Створіть окремого користувача з мінімальними правами:

   ```sql
   CREATE USER 'college_app'@'localhost' IDENTIFIED BY 'змініть_пароль';
   GRANT SELECT, INSERT, UPDATE, DELETE ON college.* TO 'college_app'@'localhost';
   ```

4. `config.php` (у `.gitignore`!) повертає масив параметрів; у репозиторії — лише `config.example.php`.
5. `db.php` повертає налаштований об'єкт PDO:

   ```php
   <?php
   declare(strict_types=1);

   function db(): PDO {
       static $pdo = null;
       if ($pdo === null) {
           $c = require __DIR__ . '/config.php';
           $pdo = new PDO("mysql:host={$c['host']};dbname={$c['name']};charset=utf8mb4",
               $c['user'], $c['pass'], [
                   PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                   PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                   PDO::ATTR_EMULATE_PREPARES => false,
               ]);
       }
       return $pdo;
   }
   ```

**Очікуваний результат:** `var_dump(db()->query('SELECT COUNT(*) FROM students')->fetchColumn());` виводить кількість записів.

### Завдання 2. Дослідження вразливості в навчальному середовищі

1. Створіть `vulnerable.php` з формою пошуку за прізвищем і **навмисно вразливим** запитом:

   ```php
   $q = $_GET['q'] ?? '';
   $sql = "SELECT id, last_name, first_name, group_name, avg_grade
           FROM students WHERE last_name = '$q'"; // ⚠ лише для дослідження
   echo '<pre>' . htmlspecialchars($sql) . '</pre>';   // показуємо фактичний запит
   $rows = db()->query($sql)->fetchAll();
   ```

2. Введіть по черзі й зафіксуйте скриншотами:
   - `Коваленко` — звичайний пошук;
   - `' OR '1'='1` — повертаються всі студенти;
   - `' UNION SELECT id, login, email, password_hash, 0 FROM users -- ` — підберіть кількість стовпців (5), щоб у таблиці студентів з'явилися дані користувачів.
3. Під кожним скриншотом поясніть, який SQL-запит фактично виконано.
4. Створіть `safe.php` з тією ж формою на підготовленому запиті:

   ```php
   $stmt = db()->prepare('SELECT id, last_name, first_name, group_name, avg_grade
                          FROM students WHERE last_name = :q');
   $stmt->execute(['q' => $_GET['q'] ?? '']);
   $rows = $stmt->fetchAll();
   ```

5. Повторіть ті самі введення і покажіть, що результат порожній — рядок шукається буквально.

**Очікуваний результат:** пара скриншотів «атака вдалася / атака не працює» для кожного введення.

### Завдання 3. Реєстрація та вхід із захистом

1. Форма реєстрації: логін, email, пароль, приховане поле CSRF.
2. Серверна валідація:

   ```php
   $errors = [];
   if (!preg_match('/^[A-Za-z0-9_]{3,30}$/', $login)) $errors['login'] = 'Логін: 3–30 символів, латиниця, цифри, _';
   if (!filter_var($email, FILTER_VALIDATE_EMAIL))   $errors['email'] = 'Некоректний email';
   if (mb_strlen($password) < 8)                       $errors['password'] = 'Пароль — щонайменше 8 символів';

   $stmt = db()->prepare('SELECT 1 FROM users WHERE login = ? OR email = ?');
   $stmt->execute([$login, $email]);
   if ($stmt->fetchColumn()) $errors['login'] = 'Логін або email уже зайнято';
   ```

3. Якщо помилок немає — `INSERT` з `password_hash($password, PASSWORD_DEFAULT)`.
4. Вхід: вибірка за логіном, `password_verify`, **однакове** повідомлення «Неправильний логін або пароль» для обох випадків, `session_regenerate_id(true)` після успіху.
5. Обидві форми перевіряють CSRF-токен через `hash_equals()` (функції з самостійної роботи про сесії).

**Очікуваний результат:** у таблиці `users` пароль зберігається як `$2y$10$…`; повторна реєстрація з тим самим email відхиляється.

### Завдання 4. Пошук, сортування та пагінація

1. Сторінка `students.php` з GET-параметрами `q`, `group`, `sort`, `dir`, `page`.
2. Сортування — **лише через білий список**:

   ```php
   $allowedSort = ['last_name', 'group_name', 'avg_grade'];
   $sort = in_array($_GET['sort'] ?? '', $allowedSort, true) ? $_GET['sort'] : 'last_name';
   $dir  = ($_GET['dir'] ?? '') === 'desc' ? 'DESC' : 'ASC';
   $page = max(1, (int) ($_GET['page'] ?? 1));
   $offset = ($page - 1) * 10;

   $stmt = db()->prepare("SELECT * FROM students
       WHERE last_name LIKE :q AND (:group = '' OR group_name = :group2)
       ORDER BY $sort $dir LIMIT :limit OFFSET :offset");
   $stmt->bindValue(':q', '%' . ($_GET['q'] ?? '') . '%');  // % додаємо до значення
   $stmt->bindValue(':group', $_GET['group'] ?? '');
   $stmt->bindValue(':group2', $_GET['group'] ?? '');
   $stmt->bindValue(':limit', 10, PDO::PARAM_INT);
   $stmt->bindValue(':offset', $offset, PDO::PARAM_INT);
   $stmt->execute();
   ```

3. Список груп для фільтра отримайте запитом `SELECT DISTINCT group_name FROM students ORDER BY group_name`.
4. Заголовки стовпців — посилання, що перемикають сортування; під таблицею — номери сторінок (загальну кількість отримайте через `COUNT(*)` з тими самими умовами).
5. Усі значення під час виведення — через `htmlspecialchars()`, посилання — через `http_build_query()`.

**Очікуваний результат:** підстановка `?sort=id;DROP TABLE students` в адресу нічого не ламає — застосовується сортування за замовчуванням.

### Завдання 5. Захищений CRUD

1. Додавання, редагування і видалення студентів доступні лише авторизованим (функція `requireAuth()`).
2. Кожна зміна — методом POST з CSRF-токеном і підготовленим запитом:

   ```php
   $stmt = db()->prepare('UPDATE students
       SET last_name = :ln, first_name = :fn, group_name = :g, avg_grade = :avg
       WHERE id = :id');
   ```

3. Серверна валідація: прізвище й ім'я непорожні, до 50 символів; середній бал — `filter_var($avg, FILTER_VALIDATE_FLOAT)` у межах 1–12.
4. Помилки БД обробляйте так, щоб користувач не бачив технічних деталей:

   ```php
   try {
       $stmt->execute([...]);
       flash('success', 'Запис збережено');
   } catch (PDOException $e) {
       error_log('[students] ' . $e->getMessage());
       flash('error', 'Не вдалося зберегти дані. Спробуйте пізніше.');
   }
   header('Location: students.php', true, 303);
   exit;
   ```

:::tip[«Міні-блог»]
Перевірте свій «Міні-блог»: чи всі запити до таблиць постів і коментарів підготовлені, чи сортування й пагінація використовують білий список і цілі параметри. Це хороша розминка перед завданням третього рівня (аудит безпеки власного проєкту).
:::

## Методичні рекомендації

- Опрацюйте розділи PHP Manual «PDO», «Підготовлені запити та збережені процедури», «Функції фільтрації» (`filter_var`, `filter_input`) та матеріали OWASP про SQL Injection. Використовуйте локальний MySQL/MariaDB (XAMPP, Docker) і phpMyAdmin.
- Параметри підключення — в `config.php`, який не потрапляє в репозиторій; у репозиторії лише `config.example.php`. Для застосунку — окремий користувач БД з мінімальними правами.
- Увімкніть `PDO::ERRMODE_EXCEPTION` і вимкніть емуляцію підготовлених запитів. Технічні помилки — в журнал, користувачу — загальне повідомлення.
- Пам'ятайте про три рівні: підготовлені запити, валідація, `htmlspecialchars()` під час виведення.
- Імена таблиць і стовпців звіряйте з білим списком.

## Критерії оцінювання

| Бали | Рівень виконання |
| --- | --- |
| 1–3 | Створено базу даних і підключення; інші завдання не виконано або запити вразливі. |
| 4–6 | Виконано завдання 1–2: досліджено вразливість і показано її усунення підготовленими запитами. |
| 7–9 | Виконано завдання 1–3 (або 1–4 з недоліками): реєстрація і вхід з валідацією, хешами і CSRF. |
| 10–11 | Виконано всі завдання: пошук, білий список сортування, пагінація, захищений CRUD з обробкою помилок; SQL-скрипт і скриншоти у звіті. |
| 12 | Усе зазначене вище бездоганно; окремий користувач БД з мінімальними правами; виконано завдання третього рівня — аудит безпеки власного PHP-проєкту зі звітом і виправленнями. |

## Контрольні питання

1. Що таке SQL-ін'єкція і що є її причиною?
2. Що таке підготовлений запит і чому він захищає від ін'єкцій?
3. Чому функції екранування рядків не є повноцінною заміною підготовлених запитів?
4. Чому назви стовпців для `ORDER BY` не можна передати як параметр і як безпечно реалізувати сортування?
5. Яку функцію використовують для перевірки email у PHP? Наведіть приклад перевірки цілого числа з діапазоном.
6. Чому паролі не можна зберігати у відкритому вигляді?
7. Як принцип найменших привілеїв зменшує наслідки успішної атаки?
8. Навіщо однакове повідомлення про помилку для неіснуючого логіна і неправильного пароля?

## Рекомендована література

1. Васильєв О. Програмування мовою PHP: навчальний посібник. Київ: Ліра-К, 2022. 368 с.
2. [PHP Manual](https://www.php.net/manual/uk/) [Електронний ресурс].
3. Бунке О. С. Серверні web-технології: навчальний посібник. Київ: КПІ ім. Ігоря Сікорського, 2023. 109 с.
4. Nixon R. Learning PHP, MySQL & JavaScript. 7th ed. Sebastopol: O'Reilly Media, 2025. 654 p.
