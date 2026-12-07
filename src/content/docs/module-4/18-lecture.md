---
title: "Робота з файлами та директоріями"
description: "Шляхи у файловій системі й константа __DIR__, швидке читання і запис (file_get_contents, file_put_contents, file), потокова робота через fopen/fgets/fwrite, CSV, інформація про файли, блокування й атомарний запис, робота з директоріями та ітераторами, права доступу, потоки php://, безпека шляхів і віддача файлів на завантаження."
type: lecture
pair: 18
topic: 67
---

## Мета заняття

- Зрозуміти, як PHP-скрипт бачить файлову систему сервера: абсолютні й відносні шляхи, поточна директорія, `__DIR__`.
- Навчитися читати й записувати файли цілком (`file_get_contents`, `file_put_contents`) і порядково через дескриптори (`fopen`, `fgets`, `fwrite`).
- Працювати з CSV-файлами з урахуванням кодування та налаштувань Excel.
- Отримувати інформацію про файли, копіювати, перейменовувати й видаляти їх.
- Розв'язати проблему одночасного запису, яку ми помітили в `data/posts.json` на П6: блокування `flock()` і атомарний запис.
- Створювати й обходити директорії, зокрема рекурсивно.
- Розуміти права доступу Unix і обгортки потоків `php://`.
- Захищатися від обходу шляхів (path traversal) і правильно віддавати файли на завантаження.

## План лекції

1. Файлова система і шляхи.
2. Швидке читання і запис.
3. Потокова робота з файлами.
4. CSV-файли.
5. Інформація про файли.
6. Копіювання, перейменування, видалення. Блокування й атомарний запис.
7. Директорії.
8. Права доступу.
9. Потоки й обгортки `php://`.
10. Безпека та практичне застосування.

## 1. Файлова система і шляхи

PHP працює з файлами **на сервері**, а не на комп'ютері користувача. Скрипт бачить файлову систему з правами того користувача, від імені якого запущено вебсервер або PHP-FPM (на Linux — зазвичай `www-data`, у XAMPP на Windows — ваш користувач).

### Абсолютні й відносні шляхи

| Шлях | Приклад | Відносно чого |
|---|---|---|
| Абсолютний (Linux/macOS) | `/var/www/mini-blog/data/posts.json` | Кореня файлової системи |
| Абсолютний (Windows) | `C:\xampp\htdocs\mini-blog\data\posts.json` | Диска |
| Відносний | `data/posts.json`, `../config.php` | **Поточної робочої директорії** процесу |

Відносні шляхи — підступні: поточна директорія (`getcwd()`) залежить від того, як запущено скрипт (через браузер, з консолі, з cron), а **не** від того, де лежить файл з кодом. Тому в нашому проєкті всі шляхи будуються від магічної константи `__DIR__` — папки поточного файлу:

```php
// includes/helpers.php
const POSTS_FILE = __DIR__ . '/../data/posts.json';   // завжди mini-blog/data/posts.json

require __DIR__ . '/db.php';                           // сусідній файл
```

### Функції для роботи зі шляхами

```php
$path = '/var/www/mini-blog/uploads/avatars/photo.final.JPG';

basename($path);              // 'photo.final.JPG'
basename($path, '.JPG');      // 'photo.final'
dirname($path);               // '/var/www/mini-blog/uploads/avatars'
dirname($path, 2);            // '/var/www/mini-blog/uploads' — на 2 рівні вгору

pathinfo($path);
// ['dirname' => '/var/www/mini-blog/uploads/avatars', 'basename' => 'photo.final.JPG',
//  'extension' => 'JPG', 'filename' => 'photo.final']

strtolower(pathinfo($path, PATHINFO_EXTENSION)); // 'jpg'

realpath(__DIR__ . '/../data/../config.php');    // '/var/www/mini-blog/config.php' або false
```

`realpath()` перетворює шлях на канонічний абсолютний: розкриває `..`, `.`, символічні посилання. Якщо файлу не існує — повертає `false`. Ця функція знадобиться для захисту від обходу шляхів (розділ 10).

:::tip[Роздільник `/` працює і на Windows]
PHP на Windows приймає прямий слеш `/` у шляхах так само, як `\`. Пишіть завжди `/` — код однаково працюватиме в XAMPP на Windows і на Linux-хостингу. Константа `DIRECTORY_SEPARATOR` потрібна хіба що для виведення шляхів користувачу.
:::

## 2. Швидке читання і запис

Для невеликих файлів (до кількох мегабайт) найзручніше читати й записувати файл **цілком**.

### Читання

```php
// Увесь файл — в один рядок
$json = file_get_contents(__DIR__ . '/data/posts.json');

// Увесь файл — у масив рядків
$lines = file(__DIR__ . '/data/banned-words.txt', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
// ['spam', 'casino', ...] — без "\n" в кінці і без порожніх рядків
```

| Прапорець `file()` | Дія |
|---|---|
| `FILE_IGNORE_NEW_LINES` | Не залишати символ нового рядка в кінці кожного елемента |
| `FILE_SKIP_EMPTY_LINES` | Пропускати порожні рядки (працює разом з попереднім) |
| `FILE_USE_INCLUDE_PATH` | Шукати файл у `include_path` (рідко потрібно) |

### Запис

```php
// Перезаписати файл (створюється, якщо не існує)
file_put_contents(__DIR__ . '/data/stats.txt', "Відвідувань: 42\n");

// Дописати в кінець, заблокувавши файл на час запису
file_put_contents(
    __DIR__ . '/storage/logs/app.log',
    date('c') . " Користувач #5 увійшов\n",
    FILE_APPEND | LOCK_EX,
);
```

`file_put_contents()` повертає кількість записаних байтів або `false`. Аргумент може бути і масивом рядків — вони запишуться послідовно.

### Обробка помилок

Файлові функції при невдачі **не кидають винятків**: вони виводять попередження (`Warning: file_get_contents(...): Failed to open stream: No such file or directory`) і повертають `false`. Тому результат треба перевіряти:

```php
function read_json_file(string $path): array
{
    if (!is_file($path)) {
        return [];
    }

    $json = file_get_contents($path);
    if ($json === false) {
        throw new RuntimeException("Не вдалося прочитати файл {$path}");
    }

    return json_decode($json, true, flags: JSON_THROW_ON_ERROR);
}
```

:::caution[Не глушіть помилки через `@`]
Оператор `@file_get_contents(...)` приховує попередження, але не саму проблему: ви отримаєте `false` і не дізнаєтеся причину. Якщо потрібен текст помилки без виведення на екран, після невдалого виклику його можна взяти з `error_get_last()['message']`, але краще заздалегідь перевірити `is_file()` / `is_readable()`.
:::

## 3. Потокова робота з файлами

Файл на 2 ГБ не варто читати через `file_get_contents()` — він цілком потрапить у пам'ять, і скрипт упаде на `memory_limit`. Для великих файлів використовують **дескриптор** (file handle) — «курсор» у відкритому файлі, який читає дані частинами.

### Режими відкриття `fopen()`

| Режим | Читання | Запис | Якщо файл існує | Якщо не існує | Курсор |
|---|---|---|---|---|---|
| `r` | ✓ | | Відкрити | Помилка | На початку |
| `r+` | ✓ | ✓ | Відкрити | Помилка | На початку |
| `w` | | ✓ | **Обнулити** | Створити | На початку |
| `w+` | ✓ | ✓ | **Обнулити** | Створити | На початку |
| `a` | | ✓ | Відкрити | Створити | Завжди в кінці |
| `a+` | ✓ | ✓ | Відкрити | Створити | Запис — у кінець |
| `x` | | ✓ | **Помилка** | Створити | На початку |
| `c` | | ✓ | Відкрити, не обнуляючи | Створити | На початку |
| `c+` | ✓ | ✓ | Відкрити, не обнуляючи | Створити | На початку |

Режим `x` зручний, щоб гарантовано не перезаписати чужий файл; режим `c+` — для схеми «заблокувати → прочитати → переписати» (розділ 6).

### Читання по рядках

```php
$handle = fopen(__DIR__ . '/storage/logs/access.log', 'r');
if ($handle === false) {
    throw new RuntimeException('Не вдалося відкрити журнал');
}

$errors = 0;
try {
    while (($line = fgets($handle)) !== false) {   // fgets читає до "\n" включно
        if (str_contains($line, ' 500 ')) {
            $errors++;
        }
    }
} finally {
    fclose($handle);       // закриваємо навіть у разі винятку
}

echo "Помилок 500: {$errors}";
```

Пам'ять тут не залежить від розміру файлу — у ній лише поточний рядок. У поєднанні з генератором (лекція 16) виходить зручна функція:

```php
function lines(string $path): Generator
{
    $handle = fopen($path, 'r') ?: throw new RuntimeException("Немає файлу {$path}");
    try {
        while (($line = fgets($handle)) !== false) {
            yield rtrim($line, "\r\n");
        }
    } finally {
        fclose($handle);
    }
}

foreach (lines(__DIR__ . '/storage/logs/access.log') as $line) { /* ... */ }
```

### Запис і переміщення курсора

```php
$h = fopen(__DIR__ . '/report.txt', 'w');
fwrite($h, "Звіт за " . date('d.m.Y') . "\n");
fwrite($h, str_repeat('=', 20) . "\n");
fclose($h);
```

| Функція | Дія |
|---|---|
| `fread($h, 8192)` | Прочитати до 8192 байтів (для двійкових файлів) |
| `fgets($h)` | Прочитати рядок |
| `fgetc($h)` | Прочитати один байт |
| `fwrite($h, $s)` | Записати рядок, повертає кількість байтів |
| `feof($h)` | Чи досягнуто кінця файлу |
| `ftell($h)` / `fseek($h, $pos)` / `rewind($h)` | Позиція курсора / перемістити / на початок |
| `ftruncate($h, 0)` | Обрізати файл до заданого розміру |
| `fflush($h)` | Скинути буфер на диск |

PHP закриє всі дескриптори автоматично наприкінці запиту, але явний `fclose()` — гарна звичка: файл звільняється одразу, а блокування знімається.

## 4. CSV-файли

**CSV** (Comma-Separated Values) — найпростіший формат таблиць: кожен рядок — запис, значення розділені комою (або крапкою з комою). Його відкривають Excel і Google Таблиці, тому CSV — типовий формат експорту й імпорту.

### Експорт

```php title="export-posts.php"
<?php
declare(strict_types=1);
require __DIR__ . '/includes/helpers.php';

$posts = db()->query('SELECT id, title, created_at FROM posts ORDER BY id')->fetchAll();

header('Content-Type: text/csv; charset=utf-8');
header('Content-Disposition: attachment; filename="posts.csv"');

$out = fopen('php://output', 'w');        // пишемо прямо у відповідь (розділ 9)
fwrite($out, "\xEF\xBB\xBF");               // BOM — щоб Excel розпізнав UTF-8 і кирилицю
fputcsv($out, ['ID', 'Заголовок', 'Створено'], ';', '"', '');

foreach ($posts as $post) {
    fputcsv($out, [$post['id'], $post['title'], $post['created_at']], ';', '"', '');
}
fclose($out);
```

- Роздільник `;` — Excel з українськими регіональними налаштуваннями очікує саме його, бо кома використовується як десятковий роздільник.
- `fputcsv()` сам бере в лапки значення, що містять роздільник, лапки або перенесення рядка.
- Останній аргумент `''` вимикає застарілий механізм екранування зворотним слешем. З PHP 8.4 параметр `escape` треба передавати явно, інакше з'являється попередження Deprecated.

### Імпорт

```php
$handle = fopen(__DIR__ . '/import/users.csv', 'r');
$header = fgetcsv($handle, null, ';', '"', '');
$header[0] = preg_replace('/^\xEF\xBB\xBF/', '', $header[0]);  // прибрати BOM, якщо є

$imported = 0;
$errors = [];
$lineNo = 1;

while (($row = fgetcsv($handle, null, ';', '"', '')) !== false) {
    $lineNo++;
    if ($row === [null]) {                // порожній рядок
        continue;
    }
    if (count($row) !== count($header)) {
        $errors[] = "Рядок {$lineNo}: очікувалось " . count($header) . ' стовпців';
        continue;
    }
    $user = array_combine($header, $row);
    if (!filter_var($user['email'], FILTER_VALIDATE_EMAIL)) {
        $errors[] = "Рядок {$lineNo}: некоректний email";
        continue;
    }
    // ... INSERT через підготовлений запит
    $imported++;
}
fclose($handle);
```

### `SplFileObject`

Об'єктна альтернатива функціям `f*`: файл можна перебирати `foreach`, а режим CSV вмикається прапорцями.

```php
$file = new SplFileObject(__DIR__ . '/import/users.csv');
$file->setFlags(SplFileObject::READ_CSV | SplFileObject::SKIP_EMPTY | SplFileObject::READ_AHEAD);
$file->setCsvControl(';', '"', '');

foreach ($file as $i => $row) {
    if ($i === 0) {
        continue;   // заголовок
    }
    // $row — масив значень
}
```

## 5. Інформація про файли

| Функція | Повертає |
|---|---|
| `file_exists($p)` | Чи існує файл **або директорія** |
| `is_file($p)` / `is_dir($p)` | Чи це звичайний файл / директорія |
| `is_readable($p)` / `is_writable($p)` | Чи має PHP права на читання / запис |
| `filesize($p)` | Розмір у байтах |
| `filemtime($p)` | Час останньої зміни (Unix timestamp) |
| `touch($p)` | Створити порожній файл або оновити час зміни |
| `disk_free_space($dir)` | Вільне місце на диску |
| `(new finfo(FILEINFO_MIME_TYPE))->file($p)` | Справжній MIME-тип за вмістом (лекція 13) |

```php
function human_size(int $bytes): string
{
    $units = ['Б', 'КБ', 'МБ', 'ГБ'];
    $i = 0;
    while ($bytes >= 1024 && $i < count($units) - 1) {
        $bytes /= 1024;
        $i++;
    }
    return round($bytes, 1) . ' ' . $units[$i];
}

$path = __DIR__ . '/data/posts.json';
if (is_file($path)) {
    echo human_size(filesize($path)) . ', змінено ' . date('d.m.Y H:i', filemtime($path));
}
```

Для перевірки «чи можна прочитати файл» використовуйте `is_file()`, а не `file_exists()`: остання поверне `true` і для директорії, і `file_get_contents()` на ній впаде.

:::note[Кеш stat]
PHP кешує результати `filesize()`, `filemtime()`, `is_file()` тощо в межах одного запиту. Якщо в тому самому скрипті ви змінили файл і хочете отримати новий розмір, спершу викличте `clearstatcache()`.
:::

## 6. Копіювання, перейменування, видалення. Блокування й атомарний запис

```php
copy($src, $dst);         // копіювати (перезаписує $dst)
rename($old, $new);       // перейменувати або перемістити
unlink($path);            // видалити файл
tempnam(sys_get_temp_dir(), 'exp'); // створити унікальний тимчасовий файл, повертає шлях
```

Усі повертають `true`/`false`. Видалений через `unlink()` файл не потрапляє в «кошик» — він видаляється остаточно.

### Проблема одночасного запису

На П6 ми зберігали пости в `data/posts.json` за схемою «прочитати весь файл → змінити масив → записати весь файл» і зазначили: `LOCK_EX` у `file_put_contents()` захищає лише сам запис. Розглянемо, що відбувається, коли два користувачі додають пост одночасно:

```text
Запит A: читає [1, 2, 3]
                       Запит B: читає [1, 2, 3]
Запит A: додає 4 → записує [1, 2, 3, 4]
                       Запит B: додає 4 → записує [1, 2, 3, 4']   ← пост A втрачено
```

Це **стан гонитви** (race condition). Щоб її уникнути, блокування має охоплювати **всю** операцію.

### `flock()`: блокування на всю операцію

```php
function update_json_file(string $path, callable $modify): void
{
    $h = fopen($path, 'c+');                 // відкрити без обнулення, створити за потреби
    if ($h === false) {
        throw new RuntimeException("Не вдалося відкрити {$path}");
    }

    try {
        flock($h, LOCK_EX);                  // чекаємо, доки інші процеси звільнять файл

        $json = stream_get_contents($h);
        $data = $json === '' ? [] : json_decode($json, true, flags: JSON_THROW_ON_ERROR);

        $data = $modify($data);              // зміна даних — під блокуванням

        ftruncate($h, 0);
        rewind($h);
        fwrite($h, json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR));
        fflush($h);
    } finally {
        flock($h, LOCK_UN);
        fclose($h);
    }
}

update_json_file(POSTS_FILE, function (array $posts) use ($title, $body): array {
    $posts[] = ['id' => next_post_id($posts), 'title' => $title, 'body' => $body];
    return $posts;
});
```

| Тип блокування | Значення |
|---|---|
| `LOCK_SH` | Спільне (shared): кілька процесів можуть читати одночасно, писати не можна |
| `LOCK_EX` | Виключне (exclusive): лише один процес |
| `LOCK_UN` | Зняти блокування |
| `LOCK_EX \| LOCK_NB` | Не чекати: якщо файл зайнятий, `flock()` одразу повертає `false` |

Блокування `flock()` — **рекомендаційне** (advisory): воно діє лише між процесами, які теж викликають `flock()`. Код, що просто відкриває файл, його не помітить.

### Атомарний запис

Якщо під час запису скрипт впаде (закінчиться місце на диску, вичерпається час), файл залишиться напівзаписаним, тобто пошкодженим. **Атомарний запис** розв'язує це: дані пишуться в тимчасовий файл, а потім одним `rename()` підміняють оригінал. Перейменування в межах однієї файлової системи — атомарна операція: інші процеси бачать або старий файл, або новий, але ніколи — проміжний.

```php
function write_atomic(string $path, string $content): void
{
    $tmp = $path . '.' . bin2hex(random_bytes(4)) . '.tmp';  // у тій самій директорії!
    if (file_put_contents($tmp, $content) === false) {
        throw new RuntimeException("Не вдалося записати {$tmp}");
    }
    if (!rename($tmp, $path)) {
        unlink($tmp);
        throw new RuntimeException("Не вдалося замінити {$path}");
    }
}
```

Саме ці проблеми — одночасний доступ, цілісність, пошук без читання всього файлу — бази даних розв'язують «з коробки». Файли залишаються доречними для конфігурації, журналів, кешу, експорту й завантажених користувачами файлів.

## 7. Директорії

### Створення і видалення

```php
$dir = __DIR__ . '/storage/exports/2026/12';

if (!is_dir($dir) && !mkdir($dir, 0775, recursive: true) && !is_dir($dir)) {
    throw new RuntimeException("Не вдалося створити {$dir}");
}

rmdir($dir);   // лише порожню директорію!
```

Подвійна перевірка `is_dir()` у прикладі не зайва: між першою перевіркою і `mkdir()` директорію міг створити паралельний запит, і тоді `mkdir()` поверне `false`, хоча мета досягнута.

### Перелік вмісту

```php
// scandir — масив імен, включно з '.' і '..'
$items = array_diff(scandir(__DIR__ . '/uploads'), ['.', '..']);

// glob — за шаблоном, повертає шляхи
$jsonFiles = glob(__DIR__ . '/data/*.json');            // ['/.../data/posts.json', ...]
$images = glob(__DIR__ . '/uploads/*.{jpg,png}', GLOB_BRACE); // GLOB_BRACE є не на всіх системах

// FilesystemIterator — об'єкти SplFileInfo з розміром, датою, розширенням
foreach (new FilesystemIterator(__DIR__ . '/uploads') as $file) {
    if ($file->isFile()) {
        echo $file->getFilename(), ' — ', human_size($file->getSize()), PHP_EOL;
    }
}
```

### Рекурсивний обхід

Для обходу дерева директорій поєднують два ітератори: `RecursiveDirectoryIterator` (знає, як заходити у вкладені папки) і `RecursiveIteratorIterator` (перетворює дерево на плаский потік для `foreach`).

```php
// Загальний розмір директорії з усіма вкладеними
function dir_size(string $dir): int
{
    $size = 0;
    $it = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator($dir, FilesystemIterator::SKIP_DOTS),
    );
    foreach ($it as $file) {
        $size += $file->getSize();
    }
    return $size;
}

// Видалити директорію з усім вмістом: спочатку файли, потім порожні папки
function remove_dir(string $dir): void
{
    $it = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator($dir, FilesystemIterator::SKIP_DOTS),
        RecursiveIteratorIterator::CHILD_FIRST,     // діти — раніше за батьків
    );
    foreach ($it as $item) {
        $item->isDir() ? rmdir($item->getPathname()) : unlink($item->getPathname());
    }
    rmdir($dir);
}
```

:::danger[Рекурсивне видалення]
Функція на кшталт `remove_dir()` з помилковим шляхом (наприклад, порожня змінна, і шлях перетворився на `/` або корінь проєкту) знищить усе, до чого має доступ PHP. Ніколи не передавайте в неї шлях з даних користувача; перевіряйте, що шлях лежить усередині дозволеної директорії (розділ 10).
:::

### Прибирання застарілих файлів

```php
// Видалити тимчасові експорти, старші за добу
foreach (glob(__DIR__ . '/storage/exports/*.csv') as $file) {
    if (filemtime($file) < time() - 86_400) {
        unlink($file);
    }
}
```

Такий скрипт зазвичай запускають за розкладом (cron) з консолі — детальніше в лекції 23.

## 8. Права доступу

У Linux (а більшість хостингів працює на Linux) кожен файл має **власника**, **групу** і три набори прав: для власника, групи та всіх інших.

| Цифра | Права | Для файлу | Для директорії |
|---|---|---|---|
| 4 | `r` — читання | Читати вміст | Переглядати список файлів |
| 2 | `w` — запис | Змінювати вміст | Створювати й видаляти файли в ній |
| 1 | `x` — виконання | Запускати як програму | Заходити в директорію |

Права записують вісімковим числом: `0644` = власник `rw-` (4+2), група `r--` (4), інші `r--` (4).

| Права | Типове призначення |
|---|---|
| `0644` | Звичайні файли проєкту: `.php`, `.css` |
| `0755` | Директорії проєкту |
| `0775` / `0664` | Директорії й файли, у які пише вебсервер, якщо він у групі власника (`storage/`, `uploads/`) |
| `0600` | Секрети, доступні лише власнику: `config.local.php`, ключі |
| `0777` | ❌ Писати може будь-хто на сервері — ніколи не використовуйте на продакшні |

```php
chmod(__DIR__ . '/config.local.php', 0600);
printf('%o', fileperms(__FILE__) & 0777);   // 644
```

Типова проблема після розгортання: `file_put_contents(): Failed to open stream: Permission denied`. Причина — PHP працює від імені користувача вебсервера, а директорія `storage/` належить вам і не дозволяє йому запис. Розв'язок — надати права на запис саме цій директорії (через панель хостингу або `chmod`/`chown` по SSH), а не «чмодити 777» увесь проєкт. На Windows (XAMPP) права влаштовані інакше, і ця проблема зазвичай не виникає — вона «вистрілює» лише на хостингу.

## 9. Потоки й обгортки `php://`

Функції `fopen()`, `file_get_contents()`, `file_put_contents()` працюють не лише з файлами на диску, а з будь-якими **потоками** (streams). Тип потоку визначає префікс-обгортка (wrapper):

| Обгортка | Що це | Приклад застосування |
|---|---|---|
| `file://` (за замовчуванням) | Локальна файлова система | Звичайні шляхи |
| `php://input` | Сире тіло HTTP-запиту | JSON у REST API (П12) |
| `php://output` | Вихідний буфер (те саме, що `echo`) | Генерація CSV прямо у відповідь |
| `php://memory`, `php://temp` | Тимчасовий потік у пам'яті (`temp` переходить на диск після 2 МБ) | Побудова CSV у рядок |
| `php://stdin`, `php://stdout`, `php://stderr` | Стандартні потоки консолі | CLI-скрипти |
| `http://`, `https://` | HTTP-запит | Звернення до зовнішніх API (лекція 21) |
| `data://` | Дані, вбудовані в URI | Тести |
| `compress.zlib://` | Прозоре стиснення gzip | Читання `.gz`-архівів журналів |

```php
// JSON з тіла запиту (як у api/posts.php)
$input = json_decode(file_get_contents('php://input'), true, flags: JSON_THROW_ON_ERROR);

// CSV у рядок — без тимчасових файлів на диску
function to_csv(array $rows): string
{
    $h = fopen('php://temp', 'r+');
    foreach ($rows as $row) {
        fputcsv($h, $row, ';', '"', '');
    }
    rewind($h);
    $csv = stream_get_contents($h);
    fclose($h);
    return $csv;
}

// Читання стиснутого журналу рядок за рядком
foreach (lines('compress.zlib://' . __DIR__ . '/storage/logs/access.log.1.gz') as $line) { /* ... */ }
```

:::caution[`allow_url_fopen` і шляхи від користувача]
Якщо в `file_get_contents($path)` потрапить значення з запиту, зловмисник може передати `php://filter/...`, `http://внутрішній-сервер/` або `data://...`. Шлях до файлу ніколи не повинен напряму залежати від введення користувача.
:::

## 10. Безпека та практичне застосування

### Обхід шляхів (path traversal)

```php
// ❌ download.php?file=../../config.local.php — і пароль до БД у зловмисника
$file = __DIR__ . '/storage/exports/' . $_GET['file'];
readfile($file);
```

Захист — переконатися, що канонічний шлях лежить **усередині** дозволеної директорії:

```php
function safe_path(string $baseDir, string $name): ?string
{
    $base = realpath($baseDir);
    $full = realpath($baseDir . '/' . $name);

    // realpath повертає false для неіснуючих файлів;
    // str_starts_with з роздільником — щоб /exports-old не пройшов як /exports
    if ($base === false || $full === false || !str_starts_with($full, $base . DIRECTORY_SEPARATOR)) {
        return null;
    }
    return is_file($full) ? $full : null;
}
```

Ще надійніше — взагалі не приймати імена файлів від користувача: зберігати файли під випадковими іменами (`bin2hex(random_bytes(16))`), а в URL передавати `id` запису в БД, з якого береться справжній шлях. Так ми робили з аватарами в лекції 13.

### Віддача файлу на завантаження

```php title="download.php"
<?php
declare(strict_types=1);
require __DIR__ . '/includes/helpers.php';

$user = require_login();
$path = safe_path(__DIR__ . '/storage/exports', (string) ($_GET['file'] ?? ''))
    ?? abort(404, 'Файл не знайдено');

$downloadName = 'posts-' . date('Y-m-d') . '.csv';

header('Content-Type: text/csv; charset=utf-8');
header('Content-Length: ' . filesize($path));
header('Content-Disposition: attachment; filename="' . $downloadName . '"');
header('X-Content-Type-Options: nosniff');

readfile($path);   // віддає файл потоком, не завантажуючи цілком у пам'ять
exit;
```

`Content-Disposition: attachment` змушує браузер зберегти файл, а не відкрити його у вкладці. Для назв з кирилицею додають параметр `filename*=UTF-8''` з `rawurlencode()`-закодованим іменем.

### Простий файловий кеш

```php
function cache_remember(string $key, int $ttl, callable $compute): mixed
{
    $file = __DIR__ . '/storage/cache/' . sha1($key) . '.json';

    if (is_file($file) && filemtime($file) > time() - $ttl) {
        return json_decode(file_get_contents($file), true);
    }

    $value = $compute();
    write_atomic($file, json_encode($value, JSON_UNESCAPED_UNICODE));
    return $value;
}

// Кількість постів перераховується не частіше ніж раз на 5 хвилин
$total = cache_remember('posts.count', 300, fn() => (int) db()->query('SELECT COUNT(*) FROM posts')->fetchColumn());
```

Ім'я файлу кешу — хеш ключа, тому жоден ключ не може вийти за межі директорії `storage/cache/`. Цей прийом знадобиться в лекції 21 для кешування відповідей зовнішніх API.

## Підсумки

- PHP бачить файлову систему сервера з правами користувача вебсервера; шляхи будуємо від `__DIR__`, а не відносно поточної директорії.
- `file_get_contents()` / `file_put_contents()` / `file()` — для невеликих файлів; `fopen()` + `fgets()` / `fwrite()` — для великих, з обов'язковим `fclose()` у `finally`.
- Файлові функції при помилці повертають `false` і виводять попередження — перевіряйте результат, не використовуйте `@`.
- CSV для Excel: роздільник `;`, BOM на початку, явний параметр `escape` (PHP 8.4+).
- `is_file()` замість `file_exists()`; `clearstatcache()` після змін у тому самому запиті.
- «Прочитати → змінити → записати» без блокування всієї операції — стан гонитви. Захист — `flock()` з `LOCK_EX`; від пошкодження файлу — атомарний запис через тимчасовий файл і `rename()`.
- Директорії: `mkdir(..., recursive: true)`, `scandir`, `glob`, `FilesystemIterator`, рекурсивні ітератори з `CHILD_FIRST` для видалення.
- Права Unix: `0644` для файлів, `0755` для директорій, запис — лише туди, де він потрібен; `0777` — ніколи.
- Обгортки `php://input`, `php://output`, `php://temp` розширюють файлові функції на тіло запиту, відповідь і пам'ять.
- Шлях із запиту — потенційний обхід директорій: перевіряйте `realpath()` + `str_starts_with()` або не приймайте імен файлів від користувача взагалі.

## Контрольні питання

1. Чому відносний шлях `data/posts.json` може працювати в браузері і не працювати з консолі? Як правильно будувати шляхи?
2. Що повертають `basename()`, `dirname()`, `pathinfo()` і `realpath()` для шляху `/var/www/blog/uploads/../data/posts.json`?
3. Коли варто використовувати `file_get_contents()`, а коли — `fopen()` і `fgets()`? Чому?
4. Чим відрізняються режими `fopen()` `w`, `a`, `x` і `c+`? Для якої задачі підходить кожен?
5. Як файлові функції повідомляють про помилку? Чому `@` — погане рішення?
6. Які налаштування потрібні, щоб CSV з кирилицею коректно відкрився в Excel? Навіщо явно передавати параметр `escape`?
7. Що таке стан гонитви на прикладі `posts.json`? Чому `LOCK_EX` у `file_put_contents()` його не усуває, а `flock()` на всю операцію — усуває?
8. Що таке атомарний запис і чому тимчасовий файл треба створювати в тій самій директорії?
9. Як рекурсивно обійти директорію? Навіщо режим `CHILD_FIRST` при видаленні?
10. Що означають права `0644`, `0755`, `0600`? Чому `chmod 777` — погане рішення проблеми «Permission denied»?
11. Що таке `php://input`, `php://output` і `php://temp`? Наведіть приклад використання кожного.
12. Як працює атака обходу шляхів? Напишіть перевірку, яка її зупиняє.

## Домашнє завдання

1. Створіть `htdocs/hw-18/guestbook.php` — гостьову книгу, що зберігає записи у файлі `data/guestbook.csv` (ім'я, повідомлення, дата). Додавання запису — форма з валідацією і PRG (П7), запис у файл — з блокуванням `flock()`. Виведіть записи від найновіших, з екрануванням.
2. Додайте сторінку `export.php`, яка віддає всю гостьову книгу на завантаження як CSV для Excel (BOM, `;`), і сторінку `stats.php`, що показує розмір файлу, кількість записів, дату останньої зміни і топ-3 найактивніших авторів.
3. Напишіть консольний скрипт `cleanup.php`, який рекурсивно обходить директорію `storage/` і виводить список файлів, старших за 7 днів, з їхнім розміром і загальною сумою. Видалення виконуйте лише з ключем `--force` (аргументи — у масиві `$argv`).

**Що здати:** PHP-файли, приклад згенерованого CSV, скриншоти сторінок і виводу консольного скрипта з ключем і без.
