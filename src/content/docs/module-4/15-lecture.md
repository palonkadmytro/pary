---
title: "Принципи роботи PHP-сервера: HTTP-запити та структура веб-застосунку"
description: "Як вебсервер передає запит PHP (SAPI, вбудований сервер, Apache і PHP-FPM, Nginx), що PHP знає про запит через $_SERVER і заголовки, як формувати відповідь із правильним кодом статусу й заголовками, і як організувати застосунок за патерном front controller зі структурою public/ і src/."
type: lecture
pair: 15
topic: 58
---

## Мета заняття

- Зрозуміти, як саме вебсервер передає HTTP-запит інтерпретатору PHP: інтерфейси SAPI, модуль Apache, FastCGI і PHP-FPM.
- Навчитися налаштовувати вбудований сервер PHP зі скриптом-маршрутизатором для розробки.
- Знати, які дані про запит PHP надає через `$_SERVER`, як читати заголовки і тіло запиту.
- Формувати відповідь свідомо: код статусу, заголовки, перенаправлення, кешування; розуміти помилку «headers already sent» і буферизацію виводу.
- Засвоїти патерн «єдина точка входу» (front controller) і просту маршрутизацію запитів.
- Організовувати PHP-проєкт за сучасною структурою папок: `public/`, `src/`, `templates/`, `config/`, `vendor/`.

## План лекції

1. Від «файл = сторінка» до застосунку.
2. Як вебсервер передає запит PHP: SAPI.
3. Вбудований сервер і скрипт-маршрутизатор.
4. Apache + PHP-FPM і Nginx + PHP-FPM.
5. Що PHP знає про запит: `$_SERVER`, заголовки, тіло.
6. Формування відповіді: статус, заголовки, буферизація.
7. Перенаправлення і кешування.
8. Патерн front controller і маршрутизація.
9. Структура папок вебзастосунку.
10. Обробка помилок на рівні застосунку.

Приклад для лекції — «Міні-блог», який ми будували впродовж модуля. Подивимося, як його можна перебудувати так, як влаштовані професійні PHP-застосунки та фреймворки.

## 1. Від «файл = сторінка» до застосунку

У «Міні-блозі» кожна сторінка — окремий PHP-файл, до якого браузер звертається напряму:

```text
mini-blog/
├── includes/        ← хелпери, шапка, підвал, auth.php
├── api/posts.php    ← REST API (П12)
├── index.php        ← GET /mini-blog/index.php
├── post.php         ← GET /mini-blog/post.php?id=5
├── create.php       ← GET і POST /mini-blog/create.php
├── login.php
└── config.local.php ← пароль до БД (П14)
```

Такий підхід називають **page controller** («сторінка-контролер»): URL прямо відповідає файлу на диску. Він простий і чудово підходить для навчання, але з ростом проєкту з'являються проблеми:

| Проблема | Прояв |
|---|---|
| Дублювання | Кожен файл починається з тих самих `require`, `session_start()`, перевірки входу |
| Безпека | Корінь сайту містить **усі** файли, зокрема `includes/` і `config.local.php`. Їх доводиться ховати через `.htaccess` (П14), і досить однієї помилки в налаштуваннях, щоб конфіг став доступним |
| «Некрасиві» адреси | `post.php?id=5` замість `/posts/5`; зміна імені файлу ламає всі посилання |
| Немає єдиного місця | Неможливо в одному місці обробити помилку, записати журнал, додати заголовок безпеки для всіх відповідей |

Щоб розв'язати ці проблеми, треба спершу точно знати, як запит потрапляє в PHP і що PHP про нього знає.

## 2. Як вебсервер передає запит PHP: SAPI

На лекції 1 ми бачили загальну схему: браузер → вебсервер → PHP → відповідь. Тепер подивимося на ланку «вебсервер → PHP» уважніше.

Сам інтерпретатор PHP нічого не знає про мережу і HTTP. Зв'язок з навколишнім світом забезпечує **SAPI** (Server Application Programming Interface) — шар, який отримує запит від сервера, заповнює суперглобальні масиви, запускає скрипт і передає назад заголовки та вивід.

| SAPI | `php_sapi_name()` | Де використовується |
|---|---|---|
| CLI | `cli` | Запуск у терміналі: `php script.php`, Composer, міграції, cron |
| Вбудований сервер | `cli-server` | `php -S localhost:8000` — лише для розробки |
| Модуль Apache (mod_php) | `apache2handler` | XAMPP; PHP працює всередині процесу Apache |
| PHP-FPM | `fpm-fcgi` | Більшість сучасних серверів: Apache або Nginx + окремий процес PHP-FPM |
| CGI / FastCGI | `cgi-fcgi` | Старі або спеціальні конфігурації, деякі хостинги |

Історично першим був **CGI** (Common Gateway Interface): на **кожен** запит сервер запускав новий процес інтерпретатора і передавав йому дані через змінні середовища — надійно, але повільно. **FastCGI** — протокол, за яким процеси інтерпретатора **запускаються заздалегідь і живуть довго**, а вебсервер надсилає їм запити через сокет. Багато ключів `$_SERVER` (`REQUEST_METHOD`, `QUERY_STRING`, `SCRIPT_FILENAME`) — «спадщина» змінних середовища CGI.

### PHP-FPM

**PHP-FPM** (FastCGI Process Manager) — офіційний менеджер процесів PHP, що реалізує FastCGI. Він складається з головного процесу (master) і **пулу** робочих процесів (workers):

```text
                     ┌──────────── PHP-FPM ────────────┐
                     │  master (керує пулом)           │
Apache / Nginx ──────┼──► worker 1  — обробляє запит A │
  (FastCGI через     │    worker 2  — обробляє запит B │
   сокет або порт    │    worker 3  — вільний          │
   127.0.0.1:9000)   │    ...                          │
                     └─────────────────────────────────┘
```

- Кожен worker обробляє **один запит за раз**. Скільки workers — стільки одночасних PHP-запитів.
- Процес не завершується після запиту, але **стан скрипту все одно обнуляється**: змінні, об'єкти, з'єднання з БД (якщо вони не persistent) зникають. Принцип share-nothing з лекції 1 зберігається.
- Скомпільований байт-код зберігається в спільній пам'яті **OPcache** і доступний усім workers.

Основні параметри пулу (файл на кшталт `/etc/php/8.4/fpm/pool.d/www.conf`):

```text title="www.conf (фрагмент)"
listen = /run/php/php8.4-fpm.sock   ; сокет, на який вебсервер надсилає запити
pm = dynamic                        ; кількість процесів змінюється за навантаженням
pm.max_children = 10                ; максимум одночасних запитів
pm.start_servers = 3
pm.min_spare_servers = 2
pm.max_spare_servers = 5
pm.max_requests = 500               ; перезапуск worker після 500 запитів (захист від витоків)
```

Чому FPM, а не mod_php? У mod_php інтерпретатор PHP вбудовано в **кожен** процес Apache, навіть той, що віддає картинку чи CSS. PHP-FPM відокремлює PHP від вебсервера: вебсервер ефективно віддає статику, PHP-процесів рівно стільки, скільки треба, різні сайти можуть працювати в різних пулах від різних користувачів ОС і навіть на різних версіях PHP.

## 3. Вбудований сервер і скрипт-маршрутизатор

Команду `php -S localhost:8000` ви вже знаєте з лекції 1. У неї є дві корисні можливості, які знадобляться для front controller.

**Корінь документів** (document root) задається ключем `-t`:

```bash
php -S localhost:8000 -t public
```

Тепер браузер бачить лише вміст папки `public/`, а файли поза нею (конфігурація, класи) недоступні за жодною адресою.

**Скрипт-маршрутизатор** (router script) — PHP-файл, який виконується для **кожного** запиту. Якщо він повертає `false`, сервер віддає запитаний файл як є (картинку, CSS); інакше відповідь формує сам маршрутизатор.

Перевірку «чи існує такий статичний файл» ми додамо на початок front controller (розділ 8). Запуск зі скриптом-маршрутизатором:

```bash
php -S localhost:8000 -t public public/index.php
```

Тепер адреси `/`, `/posts/5`, `/login` потрапляють у `public/index.php`, а `/assets/style.css` віддається напряму.

## 4. Apache + PHP-FPM і Nginx + PHP-FPM

На реальному сервері (VPS, хмара) найчастіше зустрічаються дві конфігурації. Детально адмініструвати їх ви не будете, але повинні вміти прочитати конфіг і зрозуміти, куди дивитися.

### Apache + PHP-FPM

Apache передає `.php`-файли у PHP-FPM через модуль `mod_proxy_fcgi`. Зверніть увагу: `DocumentRoot` вказує на `public/`, а не на корінь проєкту.

```text title="/etc/apache2/sites-available/blog.conf"
<VirtualHost *:80>
    ServerName blog.example.com
    DocumentRoot /var/www/blog/public

    # Усі .php — у PHP-FPM через Unix-сокет
    <FilesMatch "\.php$">
        SetHandler "proxy:unix:/run/php/php8.4-fpm.sock|fcgi://localhost"
    </FilesMatch>
</VirtualHost>
```

### Nginx + PHP-FPM

Nginx не має вбудованого PHP і завжди працює через FastCGI:

```text title="/etc/nginx/sites-available/blog"
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/blog/public;
    index index.php;

    # Існуючий файл — віддати; інакше — передати в index.php (front controller)
    location / {
        try_files $uri /index.php$is_args$args;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }
}
```

:::caution[Хто віддає помилку 502]
Якщо PHP-FPM не запущено або сокет вказано неправильно, вебсервер не може передати запит і повертає **502 Bad Gateway**. Якщо скрипт виконується довше дозволеного — **504 Gateway Timeout**. Це помилки на ланці «вебсервер → PHP», а не у вашому коді: дивіться журнали вебсервера і PHP-FPM.
:::

## 5. Що PHP знає про запит: `$_SERVER`, заголовки, тіло

Перед запуском скрипту SAPI розбирає запит і заповнює суперглобальні масиви. Про `$_GET`, `$_POST`, `$_COOKIE`, `$_FILES` ви вже знаєте з практичних 6–10. Найбільше службової інформації містить `$_SERVER`.

### Найважливіші ключі `$_SERVER`

Для запиту `GET http://localhost:8000/posts/5?sort=new`, обробленого `public/index.php`:

| Ключ | Приклад значення | Пояснення |
|---|---|---|
| `REQUEST_METHOD` | `GET` | Метод запиту |
| `REQUEST_URI` | `/posts/5?sort=new` | Шлях **разом** з рядком параметрів, як його надіслав браузер |
| `QUERY_STRING` | `sort=new` | Лише рядок параметрів |
| `SCRIPT_NAME` | `/index.php` | URL-шлях до скрипту, що виконується |
| `SCRIPT_FILENAME` | `/home/olena/blog/public/index.php` | Повний шлях до скрипту на диску |
| `DOCUMENT_ROOT` | `/home/olena/blog/public` | Корінь документів |
| `HTTP_HOST` | `localhost:8000` | Заголовок `Host` |
| `HTTP_USER_AGENT` | `Mozilla/5.0 ...` | Заголовок `User-Agent` |
| `HTTP_ACCEPT` | `text/html,...` | Які формати приймає клієнт |
| `CONTENT_TYPE` | `application/json` | Тип тіла запиту (без префікса `HTTP_`) |
| `REMOTE_ADDR` | `127.0.0.1` | IP-адреса клієнта (або проксі) |
| `HTTPS` | `on` | Присутній і не порожній, якщо запит прийшов через HTTPS |
Шлях без параметрів отримують так:

```php
$path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);   // "/posts/5"
$path = rawurldecode($path);                                 // кирилиця в URL → звичайні літери
```

:::danger[Не все в `$_SERVER` — від сервера]
Усі ключі з префіксом `HTTP_` — це **заголовки, які надіслав клієнт**. Їх можна підробити так само, як поля форми. Особливо небезпечні `HTTP_X_FORWARDED_FOR` та `HTTP_CLIENT_IP`: не використовуйте їх для визначення IP-адреси, обмеження доступу чи підрахунку спроб входу, якщо перед вашим сервером немає довіреного проксі, який їх перезаписує. Навіть `HTTP_HOST` треба перевіряти, якщо ви формуєте з нього абсолютні посилання (наприклад, у листі для скидання пароля).
:::

### Заголовки запиту

Кожен заголовок запиту потрапляє в `$_SERVER` за правилом: великі літери, дефіси замінено підкресленнями, додано префікс `HTTP_`. Заголовок `Accept-Language` → `$_SERVER['HTTP_ACCEPT_LANGUAGE']`, `X-Requested-With` → `$_SERVER['HTTP_X_REQUESTED_WITH']`. Винятки — `Content-Type` і `Content-Length`: вони доступні як `CONTENT_TYPE` і `CONTENT_LENGTH`.

Усі заголовки одразу, з оригінальними назвами, повертає `getallheaders()` (працює в Apache, PHP-FPM і вбудованому сервері).

### Тіло запиту

| Тип тіла (`Content-Type`) | Де дані в PHP |
|---|---|
| `application/x-www-form-urlencoded` | `$_POST` |
| `multipart/form-data` | `$_POST` і `$_FILES` |
| `application/json`, `text/plain`, XML | **Лише** в потоці `php://input` |

```php
$raw = file_get_contents('php://input');
$data = json_decode($raw, true, flags: JSON_THROW_ON_ERROR);
```

Саме так працювало наше API в практичній 12. Для методів `PUT`, `PATCH`, `DELETE` PHP теж не заповнює `$_POST` — тіло читають з `php://input`.

## 6. Формування відповіді: статус, заголовки, буферизація

HTTP-відповідь складається з рядка статусу, заголовків і тіла. Тіло — це все, що скрипт виводить (`echo`, HTML поза тегами `<?php ?>`). Рядок статусу і заголовки задаються функціями.

### Код статусу

За замовчуванням PHP відповідає `200 OK`. Інший код задає `http_response_code()`:

```php
http_response_code(404);   // до будь-якого виводу
```

Таблицю кодів ви бачили в практичній 12. Для серверного розробника важливо пам'ятати правило: **код статусу має відповідати змісту**. Сторінка «Пост не знайдено» з кодом 200 — помилка: пошукова система проіндексує її як нормальну сторінку, а клієнт API вирішить, що запит успішний.

### Заголовки відповіді

```php
header('Content-Type: application/json; charset=utf-8');
header('X-Content-Type-Options: nosniff');
header('Cache-Control: no-store');
header_remove('X-Powered-By');   // не розкривати версію PHP
```

| Заголовок | Призначення |
|---|---|
| `Content-Type` | Формат і кодування тіла: `text/html; charset=utf-8`, `application/json` |
| `Location` | Адреса для перенаправлення (з кодами 3xx) або нового ресурсу (з 201) |
| `Cache-Control`, `ETag`, `Last-Modified` | Правила кешування |
| `Set-Cookie` | Встановлення кукі (краще через `setcookie()`, П10) |
| `Allow` | Дозволені методи (з кодом 405) |
Другий параметр `header()` визначає, чи замінювати попередній заголовок з тим самим ім'ям (за замовчуванням `true`), третій — задає код статусу: `header('Location: /login', true, 303)`.

### «Headers already sent»

У HTTP заголовки йдуть **перед** тілом. Щойно скрипт вивів перший байт тіла, PHP змушений надіслати заголовки, і змінити їх уже неможливо — `header()` або `session_start()` видають попередження *Cannot modify header information — headers already sent by (output started at file.php:1)*.

Типові причини: HTML або пробіл перед `<?php`, порожній рядок після `?>` у підключеному файлі, BOM на початку файлу (редактор зберіг UTF-8 «з BOM»), `echo` або `var_dump` для налагодження перед `header()`. Саме тому у файлах лише з PHP-кодом не ставлять закриваючий тег `?>`.

Перевірити стан можна функцією `headers_sent($file, $line)` — вона повідомляє, де розпочався вивід.

### Буферизація виводу

**Буфер виводу** (output buffer) накопичує вивід у пам'яті замість негайної відправки. Поки вміст у буфері, заголовки ще можна змінювати. Буферизацію вмикає `ob_start()`, а `ob_get_clean()` повертає накопичене і очищає буфер.

Найкорисніше застосування — **рендеринг шаблону в рядок**:

```php title="src/View.php"
<?php
namespace App;

final class View
{
    public function __construct(private string $templatesDir) {}

    /** Виконує шаблон і повертає HTML-рядок */
    public function render(string $template, array $data = []): string
    {
        extract($data, EXTR_SKIP);          // ['post' => ...] → змінна $post
        ob_start();
        require $this->templatesDir . '/' . $template . '.php';
        return ob_get_clean();
    }
}
```

Контролер спочатку повністю формує сторінку, а потім вирішує, що надіслати: якщо під час рендерингу виникла помилка, частина сторінки не «витече» до браузера, і можна показати чисту сторінку 500.

## 7. Перенаправлення і кешування

### Перенаправлення

| Код | Значення | Коли використовувати |
|---|---|---|
| `301 Moved Permanently` | Ресурс переїхав назавжди | Зміна адреси сторінки, перехід з `http` на `https` |
| `302 Found` | Тимчасово за іншою адресою | Значення за замовчуванням у `header('Location: ...')` |
| `303 See Other` | Перейти на іншу адресу методом GET | Після успішної обробки форми (патерн PRG) |
| `307 Temporary Redirect` | Тимчасово, **зберегти метод** і тіло | Перенаправлення POST-запиту API |
| `308 Permanent Redirect` | Назавжди, зберегти метод | Постійний переїзд API |

```php
function redirect(string $url, int $status = 303): never
{
    header('Location: ' . $url, true, $status);
    exit;
}
```

Тип `never` (PHP 8.1) означає, що функція ніколи не повертає керування. Без `exit` після `header('Location: ...')` скрипт продовжить виконання — і, наприклад, видалить пост, хоча користувача «перенаправили» на сторінку входу.

### Кешування й умовні запити

Браузер може не завантажувати сторінку повторно, якщо сервер дозволив кешування. Для динамічних сторінок корисний механізм **умовних запитів** (conditional requests): сервер надсилає «відбиток» вмісту в заголовку `ETag`, а браузер при наступному запиті повертає його в `If-None-Match`. Якщо вміст не змінився, сервер відповідає `304 Not Modified` **без тіла**.

```php
$html = $view->render('posts/show', ['post' => $post]);
$etag = '"' . md5($html) . '"';

header('Cache-Control: no-cache');   // кешувати можна, але щоразу перевіряти
header('ETag: ' . $etag);

if (($_SERVER['HTTP_IF_NONE_MATCH'] ?? '') === $etag) {
    http_response_code(304);
    exit;                            // тіло не надсилаємо
}

echo $html;
```

## 8. Патерн front controller і маршрутизація

**Front controller** (єдина точка входу) — патерн, за яким **усі** запити до застосунку обробляє один скрипт, зазвичай `public/index.php`. Він виконує спільну підготовку, визначає, який код має обробити запит (**маршрутизація**, routing), викликає його і надсилає відповідь.

Щоб усі адреси потрапляли в `index.php`, вебсервер налаштовують так: «якщо файл існує — віддати його, інакше — передати в `index.php`». Для вбудованого сервера ми зробили це скриптом-маршрутизатором, для Nginx — директивою `try_files`. Для Apache достатньо `.htaccess` у папці `public/`:

```text title="public/.htaccess"
RewriteEngine On
# існуючі файли й папки віддаємо як є
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
# решту — у front controller, зберігаючи рядок параметрів
RewriteRule ^ index.php [QSA,L]
```

Простіша альтернатива з модуля `mod_dir` — один рядок `FallbackResource /index.php`.

### Простий маршрутизатор

Маршрут — це пара «метод + шаблон шляху» і обробник. Параметри в шляху (`{id}`) перетворюємо на регулярний вираз.

```php title="src/Router.php"
<?php
declare(strict_types=1);

namespace App;

final class Router
{
    /** @var array<int, array{string, string, callable}> */
    private array $routes = [];

    public function get(string $pattern, callable $h): void  { $this->routes[] = ['GET', $pattern, $h]; }
    public function post(string $pattern, callable $h): void { $this->routes[] = ['POST', $pattern, $h]; }

    public function dispatch(string $method, string $path): void
    {
        $allowed = [];

        foreach ($this->routes as [$routeMethod, $pattern, $handler]) {
            // "/posts/{id}" → "#^/posts/(?P<id>[^/]+)$#"
            $regex = '#^' . preg_replace('#\{(\w+)\}#', '(?P<$1>[^/]+)', $pattern) . '$#';

            if (!preg_match($regex, $path, $matches)) {
                continue;
            }
            if ($routeMethod !== $method) {
                $allowed[] = $routeMethod;     // шлях збігся, метод — ні
                continue;
            }

            $params = array_filter($matches, 'is_string', ARRAY_FILTER_USE_KEY);
            $handler(...$params);              // іменовані аргументи: id: "5"
            return;
        }

        if ($allowed) {
            http_response_code(405);
            header('Allow: ' . implode(', ', array_unique($allowed)));
            echo 'Метод не підтримується';
            return;
        }

        http_response_code(404);
        echo 'Сторінку не знайдено';
    }
}
```

Розпакування `...$params` з рядковими ключами передає параметри як **іменовані аргументи** (лекція 3): масив `['id' => '5']` стає викликом `$handler(id: '5')`.

### Опис маршрутів

```php title="src/routes.php"
<?php
declare(strict_types=1);

$posts = new App\Controller\PostController($postRepository, $view);
$auth  = new App\Controller\AuthController($userRepository, $view);

$router->get('/', [$posts, 'index']);
$router->get('/posts/{id}', fn (string $id) => $posts->show((int) $id));
$router->get('/posts/new', [$posts, 'create']);
$router->post('/posts', [$posts, 'store']);
$router->get('/login', [$auth, 'showLogin']);
$router->post('/login', [$auth, 'login']);
$router->post('/logout', [$auth, 'logout']);
```

:::caution[Порядок маршрутів]
Маршрутизатор перевіряє маршрути по черзі і зупиняється на першому збігу. У прикладі вище адреса `/posts/new` збігається з шаблоном `/posts/{id}` (`id = "new"`), тому сторінка створення ніколи не відкриється. Конкретні маршрути розміщують **перед** маршрутами з параметрами або обмежують параметр регулярним виразом (лише цифри).
:::

**Контролер** (controller) — клас, методи якого обробляють запити: беруть дані запиту, звертаються до репозиторію (лекція 11), обирають шаблон і код статусу. Наприклад, `PostController::show(int $id)` шукає пост, а якщо його немає — встановлює `http_response_code(404)` і рендерить шаблон `errors/404`.

### Front controller

```php title="public/index.php"
<?php
declare(strict_types=1);

if (php_sapi_name() === 'cli-server') {
    $file = __DIR__ . parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
    if (is_file($file)) {
        return false;
    }
}

require __DIR__ . '/../vendor/autoload.php';
$config = require __DIR__ . '/../config/config.php';

session_start();
header_remove('X-Powered-By');
header('X-Content-Type-Options: nosniff');

$pdo = App\Database::connect($config['db']);
$postRepository = new App\PostRepository($pdo);
$userRepository = new App\UserRepository($pdo);
$view = new App\View(__DIR__ . '/../templates');

$router = new App\Router();
require __DIR__ . '/../src/routes.php';

$path = rawurldecode(parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH));
$router->dispatch($_SERVER['REQUEST_METHOD'], $path);
```

Тепер сесія, підключення до БД і заголовки безпеки налаштовуються в **одному** місці, а будь-яка адреса, для якої немає маршруту, автоматично отримує 404.

## 9. Структура папок вебзастосунку

Сучасний PHP-проєкт, побудований за принципом front controller, має приблизно таку структуру:

```text
blog/
├── public/                  ← DOCUMENT ROOT: єдина папка, доступна з вебу
│   ├── index.php            ← front controller
│   ├── .htaccess            ← переписування URL для Apache
│   └── assets/              ← style.css, app.js, зображення
├── src/                     ← класи застосунку (простір імен App\)
│   ├── Controller/          ← PostController.php, AuthController.php
│   ├── Database.php, PostRepository.php, Router.php, View.php
│   └── routes.php
├── templates/               ← layout.php, posts/show.php, errors/404.php, errors/500.php
├── config/                  ← config.php і config.local.php (секрети, НЕ в git)
├── storage/logs/            ← журнали, кеш, завантажені файли (запис дозволено)
├── tests/                   ← автоматичні тести
├── vendor/                  ← залежності Composer, НЕ в git
├── composer.json
└── .gitignore
```

| Папка | Що містить | Доступна з вебу |
|---|---|---|
| `public/` | Front controller, CSS, JS, зображення | **Так** |
| `src/` | Логіка: контролери, репозиторії, сервіси | Ні |
| `templates/` | Представлення (view) | Ні |
| `config/` | Налаштування, секрети | Ні |
| `storage/` | Дані, які застосунок записує під час роботи | Ні |
| `vendor/` | Сторонні бібліотеки | Ні |

Головна ідея: **корінь документів вказує на `public/`**. Навіть якщо `.htaccess` не спрацює, файл `config/config.local.php` фізично лежить поза коренем сайту і не має URL. Це надійніше за будь-які правила заборони.

Такий поділ реалізує ідею **MVC** (Model — View — Controller): модель (репозиторії й дані, `src/`) не знає про HTML, представлення (`templates/`) не звертається до БД, а контролер поєднує їх.

### Автозавантаження через Composer

Замість власного автозавантажувача з практичної 12 у реальних проєктах використовують **Composer** — менеджер залежностей PHP. Відповідність простору імен і папки описують у `composer.json`:

```json title="composer.json"
{
    "name": "student/blog",
    "require": {
        "php": ">=8.2"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

Команда `composer dump-autoload` генерує `vendor/autoload.php`. Після цього `require __DIR__ . '/../vendor/autoload.php'` у front controller підключає і ваші класи, і всі бібліотеки, встановлені командою `composer require`.

:::tip[Так влаштовані фреймворки]
Laravel і Symfony — найпопулярніші PHP-фреймворки — мають ту саму основу: папку `public/` з `index.php`, маршрути, контролери, шаблони й конфігурацію поза коренем сайту. Розібравшись із власним маленьким front controller, ви легко зорієнтуєтеся в структурі будь-якого фреймворку.
:::

## 10. Обробка помилок на рівні застосунку

Єдина точка входу дає змогу перехоплювати **всі** неперехоплені винятки в одному місці: записати подробиці в журнал, а користувачу показати акуратну сторінку з кодом 500 (без шляхів до файлів і SQL-запитів).

```php title="src/bootstrap-errors.php"
<?php
declare(strict_types=1);

set_exception_handler(function (Throwable $e) use ($config): void {
    error_log((string) $e);              // повний стек — у журнал

    if (!headers_sent()) {
        http_response_code(500);
    }

    if ($config['debug']) {
        echo '<pre>' . htmlspecialchars((string) $e) . '</pre>';   // лише локально!
    } else {
        require __DIR__ . '/../templates/errors/500.php';
    }
});
```

Підключіть цей файл у `public/index.php` одразу після завантаження конфігурації. Режим `debug` береться з `config.local.php` (П14): на вашому комп'ютері — `true`, на хостингу — `false`.

### Повний цикл запит–відповідь

Підсумуємо, що відбувається з запитом `GET /posts/5` у застосунку з front controller на Nginx + PHP-FPM:

1. Браузер надсилає запит; Nginx перевіряє, чи є файл `public/posts/5` — немає, тому `try_files` передає запит у `/index.php`.
2. Nginx через FastCGI передає запит вільному worker PHP-FPM разом зі змінними (`REQUEST_METHOD`, `REQUEST_URI`, `SCRIPT_FILENAME`…).
3. PHP заповнює `$_SERVER`, `$_GET`, `$_COOKIE`; бере байт-код `index.php` з OPcache.
4. Front controller підключає автозавантажувач, конфігурацію, обробник помилок, стартує сесію.
5. Router зіставляє `GET /posts/5` з маршрутом `/posts/{id}` і викликає `PostController::show(5)`.
6. Контролер отримує пост з репозиторію, рендерить шаблон у буфер, задає код статусу.
7. PHP передає FPM заголовки й тіло; FPM — Nginx; Nginx — браузеру.
8. Скрипт завершено, стан обнулено, worker готовий до наступного запиту.

## Підсумки

- Зв'язок PHP з вебсервером забезпечує **SAPI**: `cli-server` (вбудований сервер), `apache2handler` (mod_php, XAMPP), `fpm-fcgi` (PHP-FPM).
- **PHP-FPM** тримає пул робочих процесів, які отримують запити від Apache або Nginx за протоколом **FastCGI**. Кожен worker обробляє один запит за раз, а стан скрипту після запиту обнуляється.
- Вбудований сервер з ключем `-t public` і скриптом-маршрутизатором імітує роботу front controller під час розробки.
- `$_SERVER` містить метод, URI, шляхи до скрипту, а також **заголовки клієнта** (`HTTP_*`), яким не можна довіряти. Тіло JSON читається з `php://input`.
- Заголовки й код статусу задаються **до** виводу тіла (`header()`, `http_response_code()`); буферизація (`ob_start()`) дає змогу сформувати сторінку повністю перед відправкою.
- Після обробки форми — `303` і `exit`; кешування керується `Cache-Control`, а умовні запити з `ETag` дають `304 Not Modified`.
- **Front controller** — одна точка входу `public/index.php` для всіх запитів: спільна ініціалізація, маршрутизація, обробка помилок.
- Корінь документів вказує на `public/`; код (`src/`), шаблони, конфігурація і залежності лежать поза ним.

## Контрольні питання

1. Що таке SAPI? Які значення може повернути `php_sapi_name()` і в яких ситуаціях?
2. Чим FastCGI відрізняється від CGI? Як PHP-FPM обробляє запити і що означає параметр `pm.max_children`?
3. Чому принцип share-nothing зберігається, хоча процеси PHP-FPM не завершуються після запиту?
4. Для чого потрібні ключ `-t` і скрипт-маршрутизатор у вбудованому сервері? Що означає `return false` у маршрутизаторі?
5. Яка різниця між `REQUEST_URI`, `SCRIPT_NAME` і `SCRIPT_FILENAME`? Як отримати шлях без рядка параметрів?
6. Яким ключам `$_SERVER` не можна довіряти і чому? Наведіть приклад атаки.
7. Чому дані JSON-запиту не потрапляють у `$_POST`? Як їх отримати?
8. Що означає попередження «headers already sent»? Назвіть три причини і способи їх усунення.
9. Чим відрізняються коди перенаправлення 301, 302, 303 і 307? Навіщо `exit` після `header('Location: ...')`?
10. Як працюють заголовки `ETag` і `If-None-Match`? Коли сервер повертає 304?
11. Що таке патерн front controller? Які проблеми підходу «файл = сторінка» він розв'язує?
12. Чому корінь документів має вказувати на `public/`? Які папки типового проєкту не повинні бути доступні з вебу?

## Домашнє завдання

1. Створіть сторінку `request-info.php` і запустіть її через вбудований сервер. Виведіть таблицею: `php_sapi_name()`, метод, `REQUEST_URI`, шлях без параметрів, `QUERY_STRING`, `SCRIPT_FILENAME`, `DOCUMENT_ROOT`, `REMOTE_ADDR` і всі заголовки з `getallheaders()` (екрануйте значення!). Відкрийте сторінку в браузері і через `curl -i -H "Accept: application/json" "http://localhost:8000/request-info.php?x=1"` — порівняйте результати.
2. Відтворіть помилку «headers already sent» (пробіл перед `<?php` і `header('Location: /')`), зробіть скриншот повідомлення, потім виправте її двома способами: усуненням виводу і за допомогою `ob_start()`. Поясніть письмово, чому перший спосіб кращий.
3. Створіть мінімальний проєкт зі структурою `public/`, `src/`, `templates/`: front controller, клас `Router` з лекції і три маршрути (`/`, `/about`, `/hello/{name}`). Для неіснуючої адреси має повертатися 404, для `POST /about` — 405 із заголовком `Allow`. Перевірте коди через `curl -i`.
4. Подумайте і запишіть (5–7 речень): які файли «Міні-блогу» потрапили б у `public/`, `src/`, `templates/` і `config/`, якщо перебудувати його за схемою з лекції?

**Що здати:** архів або посилання на репозиторій з проєктом із завдання 3, скриншоти виводу `curl -i` для кодів 200, 404 і 405, відповіді на завдання 2 і 4.
