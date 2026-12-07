---
title: "Поглиблене вивчення основ ООП у PHP"
description: "Студент проєктує і реалізує класи PHP 8 з інкапсуляцією, наслідуванням, інтерфейсами, трейтами, переліками, просторами імен, автозавантаженням і власними винятками."
type: self
topic: 8
---

## Мета роботи

- **Освітня (навчальна):** поглибити знання про об'єктно-орієнтоване програмування в PHP 8: класи, властивості з типами, конструктори з просуванням властивостей, наслідування, інтерфейси, абстрактні класи, трейти, переліки (enum) і простори імен.
- **Дослідна (розвиваюча):** розвивати вміння проєктувати структуру програми з урахуванням принципів інкапсуляції, наслідування й поліморфізму, аналізувати й удосконалювати архітектуру коду.
- **Виховна (патріотична):** виховувати навички командної роботи та відповідальність за якість коду, який використовуватимуть інші розробники.

:::note[Обсяг і звітність]
**4 год. самостійної роботи, 4 семестр.**

Створіть у GitHub репозиторій з назвою роботи: PHP-скрипти з розв'язками (без паролів — лише `config.example.php`), `README.md` з інструкцією запуску (`php -S localhost:8000`, `php index.php` або XAMPP), скриншотами результатів і **діаграмою класів** (draw.io або фото з паперу). Посилання надішліть викладачу через систему дистанційного навчання.
:::

## Короткі теоретичні відомості

### Клас, об'єкт, модифікатори доступу

**Клас** — шаблон, що описує властивості (дані) і методи (поведінку); **об'єкт** створюють оператором `new`. Модифікатори `public`, `protected`, `private` визначають, звідки доступний член класу.

PHP 8 дозволяє **просування властивостей конструктора**: параметр з модифікатором доступу одразу стає властивістю. `readonly` (PHP 8.1) дозволяє присвоїти значення лише один раз.

```php
<?php
declare(strict_types=1);

enum Status: string {
    case Active = 'active';
    case Blocked = 'blocked';
}

interface HasLabel { public function label(): string; }

final class Student implements HasLabel {
    public function __construct(
        public readonly string $name,
        private array $grades = [],
        public Status $status = Status::Active,
    ) {}

    public function addGrade(int $grade): void {
        if ($grade < 1 || $grade > 12) {
            throw new InvalidArgumentException('Оцінка має бути від 1 до 12');
        }
        $this->grades[] = $grade;
    }

    public function average(): float {
        return $this->grades ? round(array_sum($this->grades) / count($this->grades), 1) : 0.0;
    }

    public function label(): string { return "{$this->name} ({$this->average()})"; }
}
```

### Наслідування, абстракції, поліморфізм

- `extends` — дочірній клас отримує методи батька і може їх перевизначати; `parent::__construct()` викликає конструктор батька; `final` забороняє наслідування чи перевизначення.
- `abstract class` не можна створити напряму; абстрактні методи обов'язково реалізують нащадки.
- `interface` — лише контракт (набір методів); клас може реалізувати кілька інтерфейсів (`implements A, B`).
- **Поліморфізм** — робота з різними класами через спільний тип: функція з параметром `Shape $s` прийме будь-який клас, що реалізує `Shape`.

```php
abstract class Shape {
    abstract public function area(): float;
    public function describe(): string {
        return static::class . ': ' . round($this->area(), 2);
    }
}

final class Circle extends Shape {
    public function __construct(private float $r) {}
    public function area(): float { return M_PI * $this->r ** 2; }
}
```

### Трейти, переліки, статичні члени

- **Трейт** (`trait`) — набір методів, який «вклеюється» в клас через `use`, без наслідування.
- **Enum** (PHP 8.1) — обмежений набір значень; backed enum має скалярні значення і методи `from()` (виняток для невідомого значення) та `tryFrom()` (повертає `null`).
- `static` властивості й методи належать класу: `Book::fromArray($row)` — типова «статична фабрика».

### Простори імен і автозавантаження

`namespace App\Shop;` запобігає конфліктам назв. Стандарт **PSR-4** задає відповідність: клас `App\Shop\Order` лежить у `src/Shop/Order.php`. Автозавантаження налаштовують через Composer або `spl_autoload_register`.

### Винятки

Помилки генерують `throw`, обробляють `try … catch … finally`. Власні винятки наслідують `Exception` або його підкласи (`InvalidArgumentException`, `DomainException`, `RuntimeException`).

## Завдання

### Завдання 1. Клас з інкапсуляцією

1. Створіть клас `Transaction` (readonly-властивості `DateTimeImmutable $date`, `string $type` — `'deposit'`/`'withdraw'`, `float $amount`).
2. Створіть власний виняток:

   ```php
   final class InsufficientFundsException extends RuntimeException {}
   ```

3. Реалізуйте `BankAccount`:

   ```php
   final class BankAccount {
       private float $balance = 0;
       /** @var Transaction[] */
       private array $history = [];

       public function __construct(
           public readonly string $number,
           public string $owner,
       ) {}

       public function deposit(float $amount): void {
           if ($amount <= 0) {
               throw new InvalidArgumentException('Сума має бути додатною');
           }
           $this->balance += $amount;
           $this->history[] = new Transaction(new DateTimeImmutable(), 'deposit', $amount);
       }

       public function withdraw(float $amount): void {
           // перевірка суми, перевірка балансу → InsufficientFundsException
       }

       public function getBalance(): float { return $this->balance; }
       public function getHistory(): array { return $this->history; }
   }
   ```

4. У `index.php` продемонструйте: успішні операції, спробу зняти більше, ніж є, і від'ємну суму — кожну в окремому `try/catch` з виведенням повідомлення. Спробуйте змінити `$account->number` і зафіксуйте помилку `Cannot modify readonly property`.

**Очікуваний результат:** таблиця історії операцій і три повідомлення про перехоплені винятки.

### Завдання 2. Ієрархія класів і поліморфізм

1. Абстрактний клас `Employee` з властивостями `name`, `position`, `baseRate` і абстрактним методом `calculateSalary(): float`.
2. Нащадки:
   - `Developer` — `baseRate + projects * 2000`;
   - `Manager` — `baseRate + subordinates * 1500`;
   - `Intern` — фіксована стипендія, `baseRate` ігнорується.
3. Створіть масив різних працівників і в **одному циклі** виведіть таблицю:

   ```php
   $total = 0;
   foreach ($staff as $e) {
       $salary = $e->calculateSalary(); // поліморфний виклик
       $total += $salary;
       printf("<tr><td>%s</td><td>%s</td><td>%s</td></tr>",
           htmlspecialchars($e->name), $e->position, number_format($salary, 2, ',', ' '));
   }
   ```

4. Під таблицею виведіть загальний фонд оплати праці.

**Очікуваний результат:** цикл не містить жодного `if ($e instanceof ...)` — різна поведінка забезпечується перевизначенням методу.

### Завдання 3. Інтерфейси, трейти та переліки

1. Опишіть контракт і трейт:

   ```php
   interface Exportable { public function toArray(): array; }

   trait JsonExportable {
       public function toJson(): string {
           return json_encode($this->toArray(), JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT);
       }
   }
   ```

2. Перелік статусів з українськими назвами:

   ```php
   enum OrderStatus: string {
       case New = 'new';
       case Paid = 'paid';
       case Shipped = 'shipped';
       case Delivered = 'delivered';

       public function label(): string {
           return match ($this) {
               self::New => 'Нове',
               self::Paid => 'Оплачене',
               self::Shipped => 'Відправлене',
               self::Delivered => 'Доставлене',
           };
       }
   }
   ```

3. Клас `Order implements Exportable` з `use JsonExportable;`, властивостями `id`, `customer`, `items`, `OrderStatus $status`.
4. Створіть замовлення з рядка статусу: `OrderStatus::tryFrom($input) ?? throw new InvalidArgumentException("Невідомий статус: $input");` — перевірте на `'paid'` і `'lost'`.

**Очікуваний результат:** виведено JSON замовлення зі статусом `"paid"`, назву «Оплачене» і перехоплену помилку для `'lost'`.

### Завдання 4. Простори імен та автозавантаження

1. Реорганізуйте код:

   ```text
   src/
   ├── Bank/  BankAccount.php, Transaction.php, InsufficientFundsException.php
   ├── Staff/ Employee.php, Developer.php, Manager.php, Intern.php
   └── Shop/  Order.php, OrderStatus.php, Exportable.php, JsonExportable.php
   ```

   На початку кожного файлу — `namespace App\Bank;` тощо.

2. Налаштуйте Composer: у `composer.json`

   ```json
   {
     "autoload": {
       "psr-4": { "App\\": "src/" }
     }
   }
   ```

   і виконайте `composer dump-autoload`. Альтернатива без Composer:

   ```php
   spl_autoload_register(function (string $class): void {
       $prefix = 'App\\';
       if (!str_starts_with($class, $prefix)) return;
       $path = __DIR__ . '/src/' . str_replace('\\', '/', substr($class, strlen($prefix))) . '.php';
       if (is_file($path)) require $path;
   });
   ```

3. В `index.php` залиште лише `require 'vendor/autoload.php';` та імпорти `use App\Bank\BankAccount;`.

**Очікуваний результат:** жодного `require` окремих класів; усі демонстрації з попередніх завдань працюють як раніше.

### Завдання 5. Міні-застосунок «Бібліотека»

1. Класи: `Book` (назва, автор, рік, ISBN, `BookState $state`), `Reader`, `Library`.
2. `enum BookState: string { case Available = 'available'; case Issued = 'issued'; }`.
3. Статична фабрика:

   ```php
   public static function fromArray(array $row): self {
       return new self($row['title'], $row['author'], (int) $row['year'], $row['isbn']);
   }
   ```

4. `Library`: `addBook()`, `findByAuthor(string $author): array`, `issue(string $isbn, Reader $reader)`, `returnBook(string $isbn)`, `issued(): array`. Видача вже виданої книги кидає власний `BookNotAvailableException`.
5. Додайте щонайменше один інтерфейс (наприклад, `Searchable`).
6. Сторінка `library.php`: завантажте 6–8 книг українських авторів через `Book::fromArray()`, виконайте серію операцій (видати, повернути, спробувати видати двічі) і виведіть стан бібліотеки таблицею.

:::tip[Перенесення в «Міні-блог»]
Цей самий підхід — сутність (`Post`), перелік (`PostStatus: draft/published`), сховище (`PostRepository`) і автозавантаження PSR-4 — можна застосувати до «Міні-блогу», щоб замінити розрізнені функції на класи.
:::

## Методичні рекомендації

- Опрацюйте розділ PHP Manual «Класи та об'єкти» і нововведення PHP 8: просування властивостей, `readonly`, `enum`, nullsafe `?->`, `match`. На початку кожного файлу — `declare(strict_types=1);`.
- «Один клас — один файл», назва файлу збігається з назвою класу; класи — у `src/` з простором імен `App\…`.
- Вказуйте типи для всіх властивостей, параметрів і значень, що повертаються. Властивості робіть `private`/`protected` і давайте доступ через методи.
- Перш ніж писати код, накресліть діаграму класів і додайте її до звіту.
- Для перевірки створіть `index.php`, що демонструє всі можливості (HTML або `php index.php`).

## Критерії оцінювання

| Бали | Рівень виконання |
| --- | --- |
| 1–3 | Створено окремі класи без типізації; більшість завдань не виконано. |
| 4–6 | Виконано завдання 1–2: інкапсуляція і наслідування працюють, винятки обробляються частково. |
| 7–9 | Виконано завдання 1–4: інтерфейси, трейт, enum, простори імен і автозавантаження налаштовані. |
| 10–11 | Виконано всі завдання, зокрема «Бібліотеку» з фабрикою і власним винятком; є діаграма класів і README. |
| 12 | Усе зазначене вище, бездоганна типізація і структура; виконано завдання третього рівня — система бронювання аудиторій з перевіркою перетину часу. |

## Контрольні питання

1. Чим клас відрізняється від об'єкта? Які модифікатори доступу існують у PHP?
2. Що означає модифікатор `readonly` і що таке просування властивостей конструктора?
3. Порівняйте абстрактний клас та інтерфейс. Коли доцільно використовувати кожен?
4. Поясніть на прикладі принцип поліморфізму.
5. Чим трейт відрізняється від наслідування?
6. Які переваги дають переліки (enum) порівняно з рядковими константами? Чим `from()` відрізняється від `tryFrom()`?
7. Що описує стандарт PSR-4 і як працює автозавантаження класів?
8. Навіщо створювати власні класи винятків?

## Рекомендована література

1. Васильєв О. Програмування мовою PHP: навчальний посібник. Київ: Ліра-К, 2022. 368 с.
2. [PHP Manual](https://www.php.net/manual/uk/) [Електронний ресурс].
3. Бунке О. С. Серверні web-технології: навчальний посібник. Київ: КПІ ім. Ігоря Сікорського, 2023. 109 с.
4. Nixon R. Learning PHP, MySQL & JavaScript. 7th ed. Sebastopol: O'Reilly Media, 2025. 654 p.
