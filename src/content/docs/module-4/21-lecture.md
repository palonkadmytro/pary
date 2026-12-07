---
title: "Робота з API у PHP"
description: "Як PHP-застосунок звертається до зовнішніх API: JSON поглиблено (json_decode, json_validate, перевірка структури), HTTP-запити через file_get_contents з контекстом потоку і через cURL, надсилання JSON і форм, три рівні помилок і повторні спроби, автентифікація ключами й токенами, клієнт API як клас, кешування відповідей, безпека (TLS, SSRF) і бібліотеки на кшталт Guzzle."
type: lecture
pair: 21
topic: 74
---

## Мета заняття

- Зрозуміти, навіщо серверному застосунку звертатися до сторонніх сервісів і як виглядає така взаємодія на рівні HTTP.
- Впевнено декодувати й перевіряти JSON: `json_decode()` з винятками, `json_validate()`, перевірка структури даних від чужого сервера.
- Виконувати HTTP-запити двома вбудованими способами: `file_get_contents()` з контекстом потоку і розширенням cURL.
- Надсилати дані: параметри рядка запиту, JSON, форми, файли; використовувати методи `PUT`, `PATCH`, `DELETE`.
- Розрізняти помилки мережі, помилки HTTP і помилки формату даних та обробляти кожну, зокрема з повторними спробами.
- Передавати облікові дані API (ключі, токени) безпечно.
- Інкапсулювати роботу з API в клас-клієнт, кешувати відповіді та знати безпекові пастки.

На П12 ми **створили** власний API, а в лекції 22 розглянемо його теорію. Сьогодні — протилежна сторона: наш PHP-код буде **клієнтом**, який звертається до чужих API.

## План лекції

1. Навіщо серверу звертатися до API.
2. JSON у PHP поглиблено.
3. HTTP-запити через `file_get_contents()`.
4. Розширення cURL.
5. Надсилання даних.
6. Обробка помилок і повторні спроби.
7. Автентифікація в API.
8. Клієнт API як клас.
9. Кешування і ліміти запитів.
10. Безпека та бібліотеки.

## 1. Навіщо серверу звертатися до API

Сучасний вебзастосунок рідко працює ізольовано. Типові задачі, для яких PHP-код звертається до сторонніх сервісів:

| Задача | Приклад сервісу |
|---|---|
| Курси валют | API Національного банку України |
| Погода | Open-Meteo, OpenWeather |
| Доставка: відділення, вартість, відстеження | API служб доставки |
| Онлайн-оплата | API платіжних систем |
| Вхід через Google / GitHub | OAuth 2.0 провайдерів |
| Відправлення листів і SMS | Поштові сервіси, SMS-шлюзи |
| Перевірка капчі, геолокація за IP, переклад | Відповідні сервіси |

Чому запит робить **сервер**, а не JavaScript у браузері:

- **Секрети.** Ключ API платіжної системи не можна віддавати в браузер — його побачить кожен.
- **CORS.** Багато API не дозволяють запити з чужих доменів у браузері (лекція 22), а для сервера цього обмеження немає.
- **Кешування.** Сервер може отримати курс валют раз на годину і показувати його тисячам відвідувачів.
- **Обробка даних.** Сервер поєднує дані API з власною БД і віддає готову сторінку.

Взаємодія завжди однакова — це звичайний HTTP-обмін, лише клієнтом виступає PHP:

```text
PHP-скрипт ──► GET https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json&valcode=USD
               Accept: application/json

           ◄── HTTP/1.1 200 OK
               Content-Type: application/json; charset=utf-8

               [{"r030":840,"txt":"Долар США","rate":41.2345,"cc":"USD","exchangedate":"03.12.2026"}]
```

(Значення курсу в прикладах лекції умовні.)

## 2. JSON у PHP поглиблено

### Декодування

```php
$json = '{"title":"PHP 8.5","tags":["php","release"],"stats":{"views":120}}';

$asArray  = json_decode($json, true);   // асоціативні масиви: $asArray['stats']['views']
$asObject = json_decode($json);         // об'єкти stdClass:    $asObject->stats->views
```

У проєктах зазвичай обирають масиви (`true`): з ними працюють усі функції з лекції 17, і немає плутанини між `->` і `[]`.

Сигнатура: `json_decode(string $json, ?bool $associative = null, int $depth = 512, int $flags = 0)`.

| Прапорець | Дія |
|---|---|
| `JSON_THROW_ON_ERROR` | Кидати `JsonException` при некоректному JSON замість повернення `null` |
| `JSON_BIGINT_AS_STRING` | Дуже великі цілі (ідентифікатори платежів) — рядком, а не `float` з втратою точності |
| `JSON_OBJECT_AS_ARRAY` | Те саме, що `associative: true` |

Без `JSON_THROW_ON_ERROR` неможливо відрізнити помилку від валідного JSON `null`: в обох випадках функція поверне `null`, а причину доведеться шукати через `json_last_error_msg()`. Тому завжди:

```php
try {
    $data = json_decode($body, true, flags: JSON_THROW_ON_ERROR);
} catch (JsonException $e) {
    throw new ApiException('Сервіс повернув некоректний JSON: ' . $e->getMessage(), previous: $e);
}
```

У PHP 8.3 з'явилася функція `json_validate()`: вона лише перевіряє синтаксис, не будуючи масивів у пам'яті. Корисна, коли потрібно лише відповісти «так/ні» (наприклад, перед збереженням JSON у БД).

### Перевірка структури

Валідний JSON — ще не правильні дані. Сторонній сервіс може змінити формат, повернути помилку з кодом 200 або порожній масив. Перед використанням дані **перевіряють так само, як дані з форми** (П7):

```php
function parse_nbu_rate(mixed $data, string $currency): float
{
    if (!is_array($data) || !array_is_list($data) || $data === []) {
        throw new ApiException("НБУ не повернув курс {$currency}");
    }
    $item = $data[0];
    if (!is_array($item) || ($item['cc'] ?? null) !== $currency
        || !is_int($item['rate']) && !is_float($item['rate'])) {
        throw new ApiException('Неочікуваний формат відповіді НБУ');
    }
    return (float) $item['rate'];
}
```

Інакше зміна формату API перетвориться на десятки попереджень `Undefined array key` або, гірше, на неправильні суми в замовленнях.

### Кодування

Для надсилання JSON використовуємо прапорці, знайомі з П12:

```php
$body = json_encode($payload, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR);
```

Порожній PHP-масив `[]` кодується як JSON-масив `[]`. Якщо API очікує порожній **об'єкт** `{}`, передайте `new stdClass()` або використайте прапорець `JSON_FORCE_OBJECT`.

## 3. HTTP-запити через `file_get_contents()`

### Найпростіший GET

Функція `file_get_contents()` (лекція 18) вміє читати не лише файли, а й URL, якщо в `php.ini` увімкнено `allow_url_fopen` (так за замовчуванням):

```php
$url = 'https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?' . http_build_query([
    'valcode' => 'USD',
    'date'    => date('Ymd'),
    'json'    => '',
]);
$body = file_get_contents($url);
$rates = json_decode($body, true, flags: JSON_THROW_ON_ERROR);
```

`http_build_query()` збирає рядок параметрів і кодує значення — ніколи не склеюйте URL вручну з даними користувача.

У такого «голого» виклику є проблеми: немає тайм-ауту (скрипт може чекати до `default_socket_timeout` — 60 секунд), а при відповіді 4xx/5xx функція повертає `false` з попередженням і тіло з поясненням помилки втрачається.

### Контекст потоку

Параметри запиту задаються **контекстом потоку** (stream context):

```php
$context = stream_context_create([
    'http' => [
        'method'        => 'GET',
        'header'        => implode("\r\n", [
            'Accept: application/json',
            'User-Agent: MiniBlog/1.0',
        ]),
        'timeout'       => 5,       // секунд на очікування даних
        'ignore_errors' => true,    // віддавати тіло і для 4xx/5xx
    ],
]);

$body = file_get_contents('https://api.open-meteo.com/v1/forecast?latitude=50.45&longitude=30.52&current=temperature_2m,wind_speed_10m', false, $context);
```

### Код статусу і заголовки відповіді

Код статусу доводиться діставати з першого рядка заголовків відповіді. У PHP 8.4 для цього з'явилася функція `http_get_last_response_headers()` (раніше використовували «магічну» змінну `$http_response_header`, яку в PHP 8.5 позначено застарілою):

```php
$headers = http_get_last_response_headers() ?? [];
// ['HTTP/1.1 200 OK', 'Content-Type: application/json; charset=utf-8', ...]

preg_match('#^HTTP/\S+\s+(\d{3})#', $headers[0] ?? '', $m);
$status = (int) ($m[1] ?? 0);

if ($body === false || $status === 0) {
    throw new ApiException('Сервіс недоступний');
}
if ($status >= 400) {
    throw new ApiException("Сервіс відповів кодом {$status}");
}
```

При перенаправленнях масив містить заголовки **всіх** відповідей підряд, тому для точного результату шукають останній рядок, що починається з `HTTP/`.

`file_get_contents()` підходить для простих GET-запитів і скриптів. Для повноцінної роботи з API — заголовки, точні тайм-аути, детальна діагностика — зручніший cURL.

## 4. Розширення cURL

**cURL** — бібліотека для передавання даних мережевими протоколами (та сама, що й консольна утиліта `curl`, якою ми тестували API в П12). У PHP вона доступна через розширення `curl` (у XAMPP увімкнене за замовчуванням).

### Базовий шаблон

```php
$ch = curl_init('https://api.open-meteo.com/v1/forecast?latitude=50.45&longitude=30.52&current=temperature_2m');

curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,       // повернути тіло рядком, а не вивести
    CURLOPT_CONNECTTIMEOUT => 3,          // тайм-аут на з'єднання
    CURLOPT_TIMEOUT        => 10,         // тайм-аут на весь запит
    CURLOPT_HTTPHEADER     => ['Accept: application/json'],
    CURLOPT_USERAGENT      => 'MiniBlog/1.0',
]);

$body = curl_exec($ch);                   // рядок або false

if ($body === false) {
    throw new ApiException('Помилка мережі: ' . curl_error($ch), curl_errno($ch));
}

$status = curl_getinfo($ch, CURLINFO_RESPONSE_CODE);   // 200, 404, 500...
$type   = curl_getinfo($ch, CURLINFO_CONTENT_TYPE);    // 'application/json; charset=utf-8'
```

Функція `curl_close()` з PHP 8.0 нічого не робить — дескриптор `CurlHandle` звільняється автоматично, коли змінна виходить з області видимості; у PHP 8.5 її позначено застарілою.

### Найважливіші опції

| Опція | Призначення |
|---|---|
| `CURLOPT_RETURNTRANSFER` | Повернути відповідь з `curl_exec()` (майже завжди `true`) |
| `CURLOPT_CONNECTTIMEOUT`, `CURLOPT_TIMEOUT` | Тайм-аути з'єднання і всього запиту, секунди (`_MS` — мілісекунди) |
| `CURLOPT_HTTPHEADER` | Масив заголовків запиту |
| `CURLOPT_POST`, `CURLOPT_POSTFIELDS` | Метод POST і тіло запиту |
| `CURLOPT_CUSTOMREQUEST` | Інший метод: `PUT`, `PATCH`, `DELETE` |
| `CURLOPT_FOLLOWLOCATION`, `CURLOPT_MAXREDIRS` | Переходити за перенаправленнями (обмежено) |
| `CURLOPT_USERPWD` | Логін і пароль для Basic-автентифікації |
| `CURLOPT_HEADERFUNCTION` | Функція, що отримує кожен рядок заголовків відповіді |
| `CURLOPT_SSL_VERIFYPEER`, `CURLOPT_SSL_VERIFYHOST` | Перевірка TLS-сертифіката — **не вимикати** (розділ 10) |

| `curl_getinfo()` | Повертає |
|---|---|
| `CURLINFO_RESPONSE_CODE` | Код статусу HTTP |
| `CURLINFO_CONTENT_TYPE` | Тип вмісту відповіді |
| `CURLINFO_TOTAL_TIME` | Загальний час запиту, секунди |
| `CURLINFO_EFFECTIVE_URL` | Кінцевий URL після перенаправлень |

### Заголовки відповіді

API часто передають важливу інформацію в заголовках: ліміти запитів, `Retry-After`, `ETag`. Їх збирають функцією зворотного виклику:

```php
$responseHeaders = [];
curl_setopt($ch, CURLOPT_HEADERFUNCTION, function ($ch, string $line) use (&$responseHeaders): int {
    if (str_contains($line, ':')) {
        [$name, $value] = explode(':', $line, 2);
        $responseHeaders[strtolower(trim($name))] = trim($value);
    }
    return strlen($line);   // cURL вимагає повернути довжину обробленого рядка
});

// після curl_exec(): $responseHeaders['x-ratelimit-remaining'] ?? null
```

## 5. Надсилання даних

### Параметри рядка запиту

```php
$query = http_build_query(['q' => 'Київ, вул. Хрещатик', 'limit' => 5, 'lang' => 'uk']);
$ch = curl_init("https://api.example.com/v1/geocode?{$query}");
```

### JSON у тілі запиту

```php
$payload = ['title' => 'Пост з іншого сервера', 'body' => 'Створено через cURL'];

curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST           => true,
    CURLOPT_POSTFIELDS     => json_encode($payload, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR),
    CURLOPT_HTTPHEADER     => [
        'Content-Type: application/json',   // без нього сервер не зрозуміє формат
        'Accept: application/json',
    ],
    CURLOPT_TIMEOUT        => 10,
]);
```

### Форма і файли

```php
// application/x-www-form-urlencoded — як звичайна HTML-форма
curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query(['email' => $email, 'name' => $name]));

// multipart/form-data — масив у POSTFIELDS, файл через CURLFile
curl_setopt($ch, CURLOPT_POSTFIELDS, [
    'caption' => 'Аватар',
    'photo'   => new CURLFile(__DIR__ . '/storage/avatars/a1b2.jpg', 'image/jpeg', 'avatar.jpg'),
]);
```

Зверніть увагу: рядок у `CURLOPT_POSTFIELDS` надсилається як є, а **масив** cURL перетворює на `multipart/form-data`.

### Інші методи

```php
curl_setopt_array($ch, [
    CURLOPT_CUSTOMREQUEST => 'PATCH',
    CURLOPT_POSTFIELDS    => json_encode(['title' => 'Нова назва'], JSON_THROW_ON_ERROR),
    CURLOPT_HTTPHEADER    => ['Content-Type: application/json'],
]);

// DELETE без тіла
curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'DELETE');
```

Так можна, наприклад, звернутися з PHP-скрипта до API «Міні-блогу» з П12, якщо передати кукі сесії (`CURLOPT_COOKIE`) або токен.

## 6. Обробка помилок і повторні спроби

### Три рівні помилок

| Рівень | Приклади | Як виявити |
|---|---|---|
| **Мережа** | DNS не знайшов хост, з'єднання відхилено, тайм-аут, помилка TLS | `curl_exec()` повертає `false`, `curl_errno()` ≠ 0 |
| **HTTP** | 400, 401, 404, 422, 429, 500, 503 | `CURLINFO_RESPONSE_CODE` ≥ 400 |
| **Дані** | Некоректний JSON, неочікувана структура, помилка в тілі з кодом 200 | `JsonException`, перевірка структури |

Кожен рівень вимагає своєї реакції:

| Ситуація | Чи повторювати | Реакція |
|---|---|---|
| Тайм-аут, обрив з'єднання | Так, з паузою | Після кількох невдач — показати збережені дані або повідомлення |
| 429 Too Many Requests | Так, після `Retry-After` | Зменшити частоту запитів, кешувати |
| 500, 502, 503, 504 | Так, з паузою | Сервіс тимчасово недоступний |
| 400, 422 | **Ні** | Помилка в нашому запиті — виправити код або дані |
| 401, 403 | **Ні** | Перевірити ключ API, права |
| 404 | **Ні** | Ресурсу немає |

### Власна ієрархія винятків

```php
class ApiException extends RuntimeException {}

final class ApiNetworkException extends ApiException {}      // можна повторити

final class ApiHttpException extends ApiException
{
    public function __construct(public readonly int $status, public readonly string $body)
    {
        parent::__construct("API відповів кодом {$status}", $status);
    }

    public function isRetryable(): bool
    {
        return $this->status === 429 || $this->status >= 500;
    }
}
```

### Повторні спроби з експоненційною затримкою

```php
function with_retries(callable $request, int $maxAttempts = 3): mixed
{
    for ($attempt = 1; ; $attempt++) {
        try {
            return $request();
        } catch (ApiNetworkException | ApiHttpException $e) {
            $retryable = $e instanceof ApiNetworkException || $e->isRetryable();
            if (!$retryable || $attempt >= $maxAttempts) {
                throw $e;
            }
            // 0,5 с, 1 с, 2 с... плюс випадковий «шум», щоб клієнти не повторювали синхронно
            usleep((int) (500_000 * 2 ** ($attempt - 1)) + random_int(0, 200_000));
        }
    }
}
```

:::caution[Повторювати можна не все]
Повторення безпечне для **ідемпотентних** запитів (`GET`, `PUT`, `DELETE` — лекція 22). Повторний `POST` «створити платіж» після тайм-ауту може створити **другий** платіж: запит міг дійти до сервера, а загубилася лише відповідь. Платіжні API для цього приймають **ключ ідемпотентності** — унікальний ідентифікатор операції в заголовку, за яким сервер розпізнає повтор.
:::

### Тайм-аути — обов'язково

Без тайм-ауту зависання стороннього сервісу «підвішує» ваш сайт: кожен запит займає процес PHP-FPM, вільні процеси закінчуються, і сайт перестає відповідати навіть на сторінках, які API не використовують. Правило: **жодного зовнішнього запиту без тайм-ауту**, і він має бути значно меншим за `max_execution_time`.

## 7. Автентифікація в API

| Спосіб | Як передається | Приклад |
|---|---|---|
| Без автентифікації | — | Курси НБУ, Open-Meteo |
| Ключ API в заголовку | `X-Api-Key: abc123` або `Authorization: Bearer abc123` | Більшість комерційних API |
| Ключ у параметрі URL | `?apikey=abc123` | Старі API; ключ потрапляє в журнали серверів — гірше |
| Basic-автентифікація | `Authorization: Basic base64(login:password)` | `CURLOPT_USERPWD => "{$login}:{$password}"` |
| OAuth 2.0 | Спершу отримати **токен доступу**, потім `Authorization: Bearer <token>` | Google, GitHub, платіжні системи |
| Підпис запиту | HMAC від тіла й часу з секретним ключем у заголовку | Платіжні системи, вебхуки |

```php
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    'Accept: application/json',
    'Authorization: Bearer ' . config('weather')['api_key'],
]);
```

Секрети зберігаються так само, як пароль до БД (П14): у `config.local.php` або змінних середовища, **не** в git і **ніколи** не в JavaScript, що потрапляє в браузер. Якщо ключ потрапив у публічний репозиторій — його негайно відкликають у кабінеті сервісу і генерують новий.

### Вебхуки

Багато сервісів (оплата, доставка) не лише відповідають на запити, а й самі надсилають запити **на ваш** сервер, коли щось відбувається: «платіж успішний», «посилку доставлено». Це **вебхуки** (webhooks). Обробник вебхука — звичайний PHP-скрипт, що читає `php://input`. Обов'язково перевіряйте підпис запиту (HMAC зі спільним секретом, `hash_equals()`), інакше будь-хто зможе надіслати «платіж успішний».

## 8. Клієнт API як клас

Розкидані по сторінках виклики `curl_*` важко підтримувати. Як і з репозиторієм (лекція 11), роботу з API інкапсулюють у класи: загальний HTTP-клієнт і клієнт конкретного сервісу.

```php title="src/HttpClient.php"
<?php
declare(strict_types=1);

namespace App;

// Класи ApiException, ApiNetworkException, ApiHttpException з розділу 6
// лежать у src/ з тим самим простором імен App і завантажуються автоматично

final class HttpClient
{
    public function __construct(
        private int $timeout = 10,
        private array $defaultHeaders = ['Accept: application/json', 'User-Agent: MiniBlog/1.0'],
    ) {}

    /** GET-запит; повертає декодований JSON */
    public function getJson(string $url, array $query = [], array $headers = []): mixed
    {
        if ($query !== []) {
            $url .= (str_contains($url, '?') ? '&' : '?') . http_build_query($query);
        }
        return $this->send('GET', $url, null, $headers);
    }

    public function postJson(string $url, array $data, array $headers = []): mixed
    {
        $body = json_encode($data, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR);
        return $this->send('POST', $url, $body, ['Content-Type: application/json', ...$headers]);
    }

    private function send(string $method, string $url, ?string $body, array $headers): mixed
    {
        $ch = curl_init($url);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_CUSTOMREQUEST  => $method,
            CURLOPT_CONNECTTIMEOUT => min(3, $this->timeout),
            CURLOPT_TIMEOUT        => $this->timeout,
            CURLOPT_HTTPHEADER     => [...$this->defaultHeaders, ...$headers],
        ]);
        if ($body !== null) {
            curl_setopt($ch, CURLOPT_POSTFIELDS, $body);
        }

        $response = curl_exec($ch);
        if ($response === false) {
            throw new ApiNetworkException(curl_error($ch), curl_errno($ch));
        }

        $status = curl_getinfo($ch, CURLINFO_RESPONSE_CODE);
        if ($status >= 400) {
            throw new ApiHttpException($status, $response);
        }
        if ($status === 204 || $response === '') {
            return null;
        }

        try {
            return json_decode($response, true, flags: JSON_THROW_ON_ERROR);
        } catch (\JsonException $e) {
            throw new ApiException('Некоректний JSON у відповіді', previous: $e);
        }
    }
}
```

```php title="src/NbuRates.php"
<?php
declare(strict_types=1);

namespace App;

final class NbuRates
{
    private const URL = 'https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange';

    public function __construct(private HttpClient $http) {}

    /** Офіційний курс гривні до валюти на дату */
    public function rate(string $currency, \DateTimeInterface $date = new \DateTimeImmutable()): float
    {
        $data = with_retries(fn() => $this->http->getJson(self::URL, [
            'valcode' => strtoupper($currency),
            'date'    => $date->format('Ymd'),
            'json'    => '',
        ]));
        return parse_nbu_rate($data, strtoupper($currency));
    }
}
```

```php title="Використання на сторінці"
$rates = new App\NbuRates(new App\HttpClient(timeout: 5));
try {
    $usd = $rates->rate('USD');
    echo 'Курс НБУ: 1 USD = ' . number_format($usd, 2, ',', ' ') . ' грн';
} catch (App\ApiException $e) {
    error_log((string) $e);
    echo 'Курс тимчасово недоступний';
}
```

Переваги такої структури:

- сторінка нічого не знає про cURL, URL і формат відповіді НБУ;
- зміна API (нова адреса, інший формат) виправляється в одному класі;
- у тестах `NbuRates` можна передати фальшивий `HttpClient`, що повертає заздалегідь підготовлені дані, — без мережі.

## 9. Кешування і ліміти запитів

Звертатися до API на **кожне** відкриття сторінки — погана ідея:

- кожен відвідувач чекає на відповідь стороннього сервера (сотні мілісекунд);
- більшість API мають **ліміти** (rate limits): наприклад, 1000 запитів на добу; перевищення — 429 або блокування ключа;
- якщо сервіс «упав», разом з ним «падає» ваша сторінка.

Курс валют змінюється раз на день, погода — раз на кілька хвилин. Відповіді кешують, наприклад, функцією `cache_remember()` з лекції 18:

```php
$usd = cache_remember('nbu.usd.' . date('Ymd'), 3600, fn() => $rates->rate('USD'));
```

### Віддавати застарілі дані при помилці

Ще надійніший підхід — **stale-on-error**: якщо оновити кеш не вдалося, показувати останнє збережене значення з позначкою часу:

```php
function cached_with_fallback(string $key, int $ttl, callable $fetch): array
{
    $file = __DIR__ . '/../storage/cache/' . sha1($key) . '.json';
    $cached = is_file($file) ? json_decode(file_get_contents($file), true) : null;

    if ($cached !== null && $cached['fetched_at'] > time() - $ttl) {
        return $cached;                                    // свіжий кеш
    }
    try {
        $fresh = ['value' => $fetch(), 'fetched_at' => time()];
        write_atomic($file, json_encode($fresh));
        return $fresh;
    } catch (ApiException $e) {
        error_log((string) $e);
        if ($cached !== null) {
            return $cached + ['stale' => true];            // застарілі, але є
        }
        throw $e;                                          // немає взагалі нічого
    }
}
```

| Заголовок відповіді API | Значення |
|---|---|
| `X-RateLimit-Limit` / `X-RateLimit-Remaining` | Ліміт і залишок запитів (назви залежать від сервісу) |
| `Retry-After: 30` | Через скільки секунд можна повторити (з 429 або 503) |
| `Cache-Control: max-age=600` | Скільки сервіс дозволяє кешувати відповідь |
| `ETag` | Версія ресурсу для умовного запиту `If-None-Match` → `304 Not Modified` (лекція 15) |

## 10. Безпека та бібліотеки

### Не вимикайте перевірку TLS

На Windows у XAMPP cURL іноді не може перевірити сертифікат сервера: `SSL certificate problem: unable to get local issuer certificate`. В інтернеті часто радять «рішення»:

```php
// ❌ НІКОЛИ так не робіть
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
```

Це вимикає захист HTTPS: будь-хто в мережі між вашим сервером і API (наприклад, у публічній Wi-Fi) зможе підмінити відповідь або прочитати ключ API. Правильне рішення — вказати PHP файл з кореневими сертифікатами: у `php.ini` параметри `curl.cainfo` і `openssl.cafile` мають вказувати на актуальний пакет сертифікатів (файл `cacert.pem` з офіційного сайту проєкту curl). На Linux-хостингах сертифікати вже налаштовано системою.

### SSRF

**SSRF** (Server-Side Request Forgery) — атака, коли зловмисник змушує ваш сервер зробити запит на обрану ним адресу. Типовий випадок — функція «завантажити аватар за URL» або «попередній перегляд посилання»:

```php
// ❌ url=http://127.0.0.1:8080/admin або http://169.254.169.254/ (метадані хмарного сервера)
$image = file_get_contents($_POST['avatar_url']);
```

Сервер має доступ до внутрішньої мережі, локальних сервісів і хмарних метаданих з ключами, яких немає ззовні. Захист: дозволяти лише `https`, перевіряти хост за білим списком або хоча б відкидати приватні й локальні IP-адреси після DNS-розв'язання, заборонити перенаправлення, обмежити розмір і тип відповіді.

### Дані з API — теж «чужі»

Текст, що прийшов з API (назва міста, опис товару, ім'я користувача з OAuth), виводиться через `e()` так само, як дані з форми. Стороння система могла бути зламана або просто містити символи `<` і `&`.

### Бібліотеки

У реальних проєктах для HTTP-запитів використовують бібліотеки, встановлені через Composer:

| Бібліотека | Особливості |
|---|---|
| **Guzzle** (`guzzlehttp/guzzle`) | Найпопулярніша: зручний API, проміжне ПЗ (middleware) для повторів і журналювання, паралельні запити |
| **Symfony HttpClient** (`symfony/http-client`) | Асинхронні запити «з коробки», потокова обробка великих відповідей |
| Офіційні SDK сервісів | Платіжні системи, хмарні провайдери пропонують власні бібліотеки, що вже знають формат API |

```php
// Guzzle: той самий запит до НБУ
$client = new GuzzleHttp\Client(['timeout' => 5]);
$response = $client->get('https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange', [
    'query' => ['valcode' => 'USD', 'json' => ''],
]);
$data = json_decode((string) $response->getBody(), true, flags: JSON_THROW_ON_ERROR);
```

Стандарт **PSR-18** описує спільний інтерфейс HTTP-клієнта, тож код, написаний під PSR-18, може працювати з будь-якою сумісною бібліотекою. Розуміння cURL і HTTP з цієї лекції допоможе розібратися в будь-якій з них.

## Підсумки

- Сервер звертається до API, щоб приховати секрети, обійти CORS, кешувати й поєднувати дані з власною БД.
- `json_decode($json, true, flags: JSON_THROW_ON_ERROR)` — стандартний спосіб декодування; структуру чужих даних перевіряємо як дані з форми; `json_validate()` (PHP 8.3) лише перевіряє синтаксис.
- `file_get_contents()` з контекстом потоку підходить для простих GET-запитів: `timeout`, `ignore_errors`, заголовки; статус — з `http_get_last_response_headers()` (PHP 8.4).
- cURL — повноцінний HTTP-клієнт: `curl_init` → `curl_setopt_array` → `curl_exec` → `curl_getinfo`; обов'язкові `RETURNTRANSFER` і тайм-аути.
- JSON надсилаємо з заголовком `Content-Type: application/json`; рядок у `POSTFIELDS` — тіло як є, масив — `multipart/form-data`.
- Помилки бувають мережеві, HTTP і помилки даних; повторюємо лише тимчасові (тайм-аути, 429, 5xx) і лише ідемпотентні запити, з експоненційною затримкою.
- Ключі API передаємо в заголовках, зберігаємо поза git; вебхуки перевіряємо підписом.
- Роботу з API інкапсулюємо в класи-клієнти з власними винятками; відповіді кешуємо, при недоступності сервісу показуємо збережені дані.
- Ніколи не вимикаємо перевірку TLS, захищаємося від SSRF, екрануємо дані з API при виведенні.

## Контрольні питання

1. Навіщо звертатися до API з сервера, а не з JavaScript у браузері? Наведіть три причини.
2. Чим відрізняються `json_decode($json)` і `json_decode($json, true)`? Навіщо прапорець `JSON_THROW_ON_ERROR`?
3. Чому валідний JSON від стороннього сервісу все одно треба перевіряти? Що може піти не так?
4. Які проблеми має виклик `file_get_contents($url)` без контексту? Які параметри контексту їх розв'язують?
5. Опишіть послідовність викликів cURL для GET-запиту. Навіщо `CURLOPT_RETURNTRANSFER`?
6. Як надіслати JSON методом POST через cURL? Що станеться, якщо забути заголовок `Content-Type`?
7. Чим відрізняється передавання в `CURLOPT_POSTFIELDS` рядка і масиву?
8. Назвіть три рівні помилок при роботі з API і способи виявлення кожного.
9. Які помилки має сенс повторювати, а які — ні? Чому повторний `POST` небезпечний і що таке ключ ідемпотентності?
10. Чому зовнішній запит без тайм-ауту може «покласти» весь сайт?
11. Як безпечно зберігати і передавати ключ API? Що таке вебхук і чому його треба перевіряти?
12. Чому не можна вимикати `CURLOPT_SSL_VERIFYPEER`? Що таке SSRF і як від неї захиститися?

## Домашнє завдання

1. Створіть сторінку `htdocs/hw-21/rates.php`, яка показує офіційні курси USD, EUR і PLN за даними НБУ на сьогодні та на дату, обрану у формі (`<input type="date">`). Використайте класи `HttpClient` і `NbuRates` з лекції, кешування на 1 годину і повідомлення «дані на ...», якщо показуються застарілі значення.
2. Додайте на сторінку калькулятор: сума в гривнях → сума в обраній валюті (і навпаки). Валідація введення — на сервері, як на П7.
3. Додайте в шапку «Міні-блогу» віджет поточної погоди у вашому місті (Open-Meteo, без ключа API). Відповідь кешуйте на 10 хвилин; якщо API недоступний — віджет просто не показується, а сторінка працює. Перевірте це, тимчасово змінивши адресу API на неіснуючу.

**Що здати:** PHP-файли, скриншоти сторінок (зокрема стану з недоступним API) і фрагмент журналу помилок з записом про невдалий запит.
