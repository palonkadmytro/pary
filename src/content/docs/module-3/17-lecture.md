---
title: "Fetch API, робота з сервером"
description: "Клієнт-серверна взаємодія і REST, повний синтаксис fetch і об'єкт Response, параметри запиту через URL і URLSearchParams, методи POST/PUT/PATCH/DELETE з JSON-тілом, FormData і завантаження файлів, заголовки, класифікація помилок, CORS і cookies, стани інтерфейсу та налагодження запитів у вкладці Network."
type: lecture
pair: 17
topic: 48
---

## Мета заняття

- Систематизувати знання про взаємодію браузера із сервером: HTTP-запит, відповідь, методи, коди стану, REST.
- Знати повний синтаксис `fetch(url, options)` і можливості об'єктів `Request`, `Response`, `Headers`.
- Правильно формувати адреси з параметрами за допомогою `URL` і `URLSearchParams`.
- Надсилати дані на сервер: JSON-тіло, `FormData`, файли; виконувати запити `POST`, `PUT`, `PATCH`, `DELETE`.
- Розрізняти мережеві помилки, HTTP-помилки та помилки розбору даних і обробляти кожну з них.
- Розуміти політику того самого джерела, CORS і передавання cookies.
- Проєктувати стани інтерфейсу під час запиту: завантаження, успіх, помилка, порожній результат.

## План лекції

1. Клієнт і сервер. HTTP і REST.
2. Синтаксис `fetch` і об'єкт `Response`.
3. Читання тіла відповіді.
4. Адреса запиту: `URL` і `URLSearchParams`.
5. Надсилання даних: `POST`, `PUT`, `PATCH`, `DELETE`.
6. `FormData` і завантаження файлів.
7. Заголовки.
8. Обробка помилок і універсальний клієнт.
9. CORS, cookies і безпека.
10. Стани інтерфейсу та налагодження.

## 1. Клієнт і сервер. HTTP і REST

На практичній 11 ми виконали перші запити: завантажили `data/expenses.json` і курси валют НБУ. Обидва запити лише **отримували** дані. Справжні застосунки також **створюють**, **змінюють** і **видаляють** дані на сервері: реєстрація, коментарі, кошик інтернет-магазину. Сьогодні розберемо Fetch API повністю.

```text
  Браузер (клієнт)                                   Сервер
 ┌──────────────────┐   HTTP-запит                ┌──────────────────┐
 │ fetch(url, {...})│ ──────────────────────────► │ обробка, БД      │
 │                  │  метод, URL, заголовки, тіло│                  │
 │                  │ ◄────────────────────────── │                  │
 └──────────────────┘   HTTP-відповідь            └──────────────────┘
                        код стану, заголовки, тіло
```

### Методи HTTP

| Метод | Призначення | Тіло запиту | Ідемпотентний |
|---|---|---|---|
| `GET` | отримати ресурс | немає | так |
| `POST` | створити ресурс, виконати дію | є | ні |
| `PUT` | повністю замінити ресурс | є | так |
| `PATCH` | частково змінити ресурс | є | зазвичай ні |
| `DELETE` | видалити ресурс | зазвичай немає | так |

**Ідемпотентний** означає, що повторне виконання запиту дає той самий результат: два однакові `DELETE /expenses/5` залишать ресурс видаленим, а два `POST /expenses` створять дві витрати.

### REST

**REST** — поширений стиль проєктування API, де кожен ресурс має свою адресу, а дія визначається методом HTTP:

| Запит | Дія | Типова відповідь |
|---|---|---|
| `GET /api/expenses` | список витрат | `200` + масив |
| `GET /api/expenses/7` | одна витрата | `200` + об'єкт або `404` |
| `POST /api/expenses` | створити витрату | `201 Created` + створений об'єкт з `id` |
| `PUT /api/expenses/7` | замінити витрату повністю | `200` + об'єкт |
| `PATCH /api/expenses/7` | змінити окремі поля | `200` + об'єкт |
| `DELETE /api/expenses/7` | видалити | `204 No Content` або `200` |

Для навчальних експериментів зручно використовувати безкоштовний тестовий API **JSONPlaceholder** (`https://jsonplaceholder.typicode.com`): він приймає будь-які запити, відповідає реалістичними даними, але насправді нічого не зберігає.

## 2. Синтаксис `fetch` і об'єкт `Response`

```js
const response = await fetch(resource, options);
```

- `resource` — рядок адреси, об'єкт `URL` або об'єкт `Request`;
- `options` — необов'язковий об'єкт налаштувань;
- результат — проміс об'єкта `Response`, який виконується, щойно прийшли **заголовки** відповіді (тіло може ще завантажуватися).

### Основні параметри запиту

| Параметр | Значення | За замовчуванням |
|---|---|---|
| `method` | `'GET'`, `'POST'`, `'PUT'`, `'PATCH'`, `'DELETE'`... | `'GET'` |
| `headers` | об'єкт або `Headers` з заголовками | — |
| `body` | рядок, `FormData`, `URLSearchParams`, `Blob`, `File` | — (для `GET` заборонено) |
| `signal` | `AbortSignal` для скасування (лекція 12) | — |
| `credentials` | `'omit'`, `'same-origin'`, `'include'` — чи надсилати cookies | `'same-origin'` |
| `cache` | `'default'`, `'no-store'`, `'no-cache'`, `'reload'`... | `'default'` |
| `mode` | `'cors'`, `'same-origin'`, `'no-cors'` | `'cors'` |
| `keepalive` | дозволити запиту завершитися після закриття сторінки | `false` |

### Об'єкт `Response`

| Властивість / метод | Що повертає |
|---|---|
| `response.ok` | `true` для кодів 200–299 |
| `response.status` | код стану: `200`, `201`, `404`, `500`... |
| `response.statusText` | текст стану: `'OK'`, `'Not Found'` (у HTTP/2 часто порожній) |
| `response.headers` | об'єкт `Headers` |
| `response.url` | кінцева адреса (після перенаправлень) |
| `response.redirected` | чи було перенаправлення |
| `response.json()` / `text()` / `blob()` / `formData()` / `arrayBuffer()` | проміс тіла у відповідному форматі |
| `response.clone()` | копія відповіді, щоб прочитати тіло двічі |

```js
const response = await fetch('https://jsonplaceholder.typicode.com/users/1');

console.log(response.status);                       // 200
console.log(response.ok);                           // true
console.log(response.headers.get('Content-Type'));  // 'application/json; charset=utf-8'

const user = await response.json();
console.log(user.name);
```

:::danger[fetch відхиляє проміс лише при мережевій помилці]
Як ми вже бачили на практичній 11, відповіді `404` і `500` — це успішно отримані відповіді. Проміс `fetch` відхиляється лише тоді, коли відповіді немає взагалі: немає з'єднання, помилка DNS, блокування CORS, скасування запиту. Перевірка `response.ok` — обов'язкова.
:::

## 3. Читання тіла відповіді

Тіло відповіді — це **потік** (stream), який можна прочитати **лише один раз** одним із методів:

| Метод | Результат | Для чого |
|---|---|---|
| `json()` | об'єкт / масив (через `JSON.parse`) | API, файли `.json` |
| `text()` | рядок | HTML, CSV, звичайний текст |
| `blob()` | `Blob` — двійкові дані з типом | зображення, PDF, завантаження файлу |
| `formData()` | `FormData` | рідко, відповіді у форматі форми |
| `arrayBuffer()` | `ArrayBuffer` | низькорівнева робота з байтами |

```js
const response = await fetch(url);
const data = await response.json();
const again = await response.text(); // TypeError: Body has already been consumed
```

Якщо тіло потрібне двічі (наприклад, спробувати JSON, а при помилці показати текст), використовують `response.clone()` або спочатку читають `text()` і потім самі викликають `JSON.parse` (лекція 18).

### Відповідь без тіла

Код `204 No Content` означає, що тіла немає. Виклик `response.json()` для такої відповіді завершиться `SyntaxError`. Перевіряйте код стану:

```js
if (response.status === 204) return null;
return response.json();
```

### Зображення з мережі

```js
const response = await fetch('https://picsum.photos/400/200');
const blob = await response.blob();
const img = document.createElement('img');
img.src = URL.createObjectURL(blob); // тимчасова адреса blob:...
document.body.append(img);
```

## 4. Адреса запиту: `URL` і `URLSearchParams`

Параметри `GET`-запиту передаються в **рядку запиту** (query string) після `?`:

```text
https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?valcode=USD&date=20260302&json
└──────────┬───────┘└───────────────────┬───────────────────┘└────────────┬────────────────┘
       джерело                       шлях                           параметри
```

Збирати таку адресу конкатенацією рядків небезпечно: пробіли, `&`, `?`, кирилиця в значеннях мають бути **закодовані**. Об'єкт `URL` робить це автоматично:

```js
const url = new URL('https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange');
url.searchParams.set('valcode', 'USD');
url.searchParams.set('date', '20260302');
url.searchParams.append('json', '');

console.log(url.href);
// 'https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?valcode=USD&date=20260302&json='

const response = await fetch(url); // fetch приймає URL напряму
```

```js
const params = new URLSearchParams({ q: 'кава з молоком', category: 'Їжа' });
params.toString(); // 'q=%D0%BA%D0%B0%D0%B2%D0%B0+%D0%B7+...&category=%D0%87%D0%B6%D0%B0'

fetch(`/api/expenses?${params}`);
```

Корисні методи `URLSearchParams`: `get`, `set`, `append`, `has`, `delete`, `getAll`, перебір через `for...of`. Ті самі методи працюють з параметрами адреси поточної сторінки:

```js
// Сторінка відкрита як index.html?filter=Транспорт
const pageParams = new URLSearchParams(location.search);
const initialFilter = pageParams.get('filter') ?? 'all';
```

Відносні адреси розв'язуються від адреси сторінки: `fetch('data/expenses.json')` на сторінці `http://127.0.0.1:5500/expense-tracker/index.html` звернеться до `http://127.0.0.1:5500/expense-tracker/data/expenses.json`.

## 5. Надсилання даних: `POST`, `PUT`, `PATCH`, `DELETE`

### Створення ресурсу (`POST` з JSON)

```js
const newExpense = { title: 'Кава', amount: 60, category: 'Їжа', date: '2026-03-02' };

const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json', // повідомляємо серверу формат тіла
    Accept: 'application/json',         // і який формат відповіді очікуємо
  },
  body: JSON.stringify(newExpense),     // тіло — рядок, а не об'єкт!
});

if (!response.ok) throw new Error(`HTTP ${response.status}`);

const created = await response.json();
console.log(response.status, created); // 201 { ...newExpense, id: 101 }
```

:::caution[Тіло потрібно серіалізувати]
`body: newExpense` надішле рядок `"[object Object]"`. Для JSON завжди `JSON.stringify(...)` разом із заголовком `Content-Type: application/json`, інакше сервер не зрозуміє формат.
:::

### Зміна і видалення

```js
// Повна заміна
await fetch('/api/expenses/7', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ id: 7, title: 'Таксі', amount: 180, category: 'Транспорт', date: '2026-03-01' }),
});

// Часткова зміна: лише сума
await fetch('/api/expenses/7', {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ amount: 200 }),
});

// Видалення
const response = await fetch('/api/expenses/7', { method: 'DELETE' });
if (!response.ok) throw new Error('Не вдалося видалити');
```

### Оптимістичне оновлення

Щоб інтерфейс реагував миттєво, можна спочатку змінити дані на екрані, а запит виконати у фоні; при помилці — **відкотити** зміну:

```js
async function deleteExpense(id) {
  const previous = expenses;
  setExpenses(expenses.filter((e) => e.id !== id)); // одразу прибираємо з екрана

  try {
    const response = await fetch(`/api/expenses/${id}`, { method: 'DELETE' });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
  } catch (error) {
    setExpenses(previous);                           // відкат
    setStatus('Не вдалося видалити витрату', 'error');
  }
}
```

## 6. `FormData` і завантаження файлів

`FormData` ми використовували на лекції 9, щоб зчитати поля форми. Цей самий об'єкт можна передати в `body` — браузер сам сформує тіло у форматі `multipart/form-data`:

```js
form.addEventListener('submit', async (event) => {
  event.preventDefault();
  const formData = new FormData(form); // усі поля з атрибутом name, разом із файлами

  const response = await fetch('/api/receipts', {
    method: 'POST',
    body: formData, // Content-Type НЕ вказуємо: браузер додасть його з межею (boundary)
  });
  // ...
});
```

```js
// Окремий файл з <input type="file" id="receipt">
const file = receiptInput.files[0];
const data = new FormData();
data.append('receipt', file);
data.append('expenseId', '7');

await fetch('/api/receipts', { method: 'POST', body: data });
```

:::tip[Який формат тіла обрати]
| Формат | `body` | `Content-Type` |
|---|---|---|
| JSON | `JSON.stringify(obj)` | `application/json` — вказати вручну |
| Форма з файлами | `new FormData(form)` | браузер встановлює сам |
| Проста форма без файлів | `new URLSearchParams(new FormData(form))` | `application/x-www-form-urlencoded` — браузер встановлює сам |

Для сучасних API найчастіше використовують JSON, для файлів — `FormData`.
:::

## 7. Заголовки

Заголовки — пари «назва: значення», що передають службову інформацію. Назви нечутливі до регістру.

| Заголовок | Де | Значення |
|---|---|---|
| `Content-Type` | запит / відповідь | формат тіла: `application/json`, `text/html; charset=utf-8` |
| `Accept` | запит | які формати відповіді клієнт приймає |
| `Authorization` | запит | дані автентифікації, наприклад `Bearer <токен>` |
| `Cache-Control` | відповідь | правила кешування |
| `Location` | відповідь | адреса створеного ресурсу (для `201`) або перенаправлення |
| `Access-Control-Allow-Origin` | відповідь | дозвіл CORS (розділ 9) |

```js
const headers = new Headers({ Accept: 'application/json' });
headers.set('Authorization', `Bearer ${token}`);
headers.has('accept'); // true — регістр не має значення

const response = await fetch(url, { headers });

for (const [name, value] of response.headers) {
  console.log(name, value); // доступні лише «безпечні» заголовки та дозволені сервером
}
```

## 8. Обробка помилок і універсальний клієнт

Під час запиту можуть виникнути помилки трьох різних видів:

| Вид | Приклад | Як проявляється | Що показати користувачу |
|---|---|---|---|
| Мережева | немає інтернету, CORS, DNS | `fetch` відхиляється з `TypeError` | «Перевірте з'єднання з інтернетом» |
| HTTP | `404`, `401`, `500` | `response.ok === false` | залежно від коду: «Не знайдено», «Увійдіть», «Сервер недоступний» |
| Формат даних | сервер повернув HTML замість JSON | `response.json()` відхиляється з `SyntaxError` | «Неочікувана відповідь сервера» |
| Скасування / таймаут | `controller.abort()`, `AbortSignal.timeout` | помилка з `name` `'AbortError'` / `'TimeoutError'` | нічого або «Сервер довго не відповідає» |

Розвинемо функцію `fetchJSON` з практичної 13 до універсального клієнта, який підтримує всі методи і зберігає код стану в помилці:

```js
class HttpError extends Error {
  constructor(response, body) {
    super(`HTTP ${response.status} ${response.statusText}`.trim());
    this.name = 'HttpError';
    this.status = response.status;
    this.body = body;
  }
}

async function request(url, { method = 'GET', data, timeout = 10_000, ...options } = {}) {
  const headers = new Headers(options.headers);
  headers.set('Accept', 'application/json');

  let body;
  if (data !== undefined) {
    headers.set('Content-Type', 'application/json');
    body = JSON.stringify(data);
  }

  const response = await fetch(url, {
    ...options,
    method,
    headers,
    body,
    signal: options.signal ?? AbortSignal.timeout(timeout),
  });

  const text = await response.text(); // для 204 буде порожній рядок
  let payload = null;
  if (text) {
    try {
      payload = JSON.parse(text);
    } catch (error) {
      if (response.ok) throw error; // успішна відповідь, але не JSON — SyntaxError
      payload = text;               // сторінка помилки (часто HTML) — збережемо як текст
    }
  }

  if (!response.ok) throw new HttpError(response, payload);
  return payload;
}

// Використання
const users = await request('https://jsonplaceholder.typicode.com/users');
const created = await request('https://jsonplaceholder.typicode.com/posts', {
  method: 'POST',
  data: { title: 'Привіт', body: 'Текст', userId: 1 },
});
```

Обробка з розпізнаванням виду помилки:

```js
try {
  const expenses = await request('/api/expenses');
  render(expenses);
} catch (error) {
  if (error.name === 'TimeoutError') {
    setStatus('Сервер довго не відповідає. Спробуйте пізніше', 'error');
  } else if (error instanceof HttpError && error.status === 404) {
    setStatus('Дані не знайдено', 'error');
  } else if (error instanceof HttpError) {
    setStatus(`Помилка сервера (${error.status})`, 'error');
  } else if (error instanceof SyntaxError) {
    setStatus('Сервер повернув дані в неочікуваному форматі', 'error');
  } else {
    setStatus('Немає з\'єднання з сервером', 'error');
  }
  console.error(error);
}
```

Власні класи помилок, `instanceof` і `error.cause` детальніше розберемо на лекції 19.

## 9. CORS, cookies і безпека

### Політика того самого джерела

**Джерело** (origin) — комбінація протоколу, домену і порту. Сторінки `http://127.0.0.1:5500` і `http://localhost:5500` — **різні** джерела, так само як `https://site.ua` і `https://api.site.ua`.

Браузер дозволяє скрипту **надіслати** запит куди завгодно, але **прочитати відповідь** з іншого джерела — лише якщо сервер дозволив це заголовком `Access-Control-Allow-Origin`. Це механізм **CORS** (Cross-Origin Resource Sharing), який ми коротко згадували на практичній 11.

### Попередній запит (preflight)

Для «непростих» запитів — з методами `PUT`, `PATCH`, `DELETE`, із заголовком `Content-Type: application/json` чи `Authorization` — браузер спочатку автоматично надсилає запит `OPTIONS` і питає сервер, чи дозволено такий запит. У вкладці **Network** ви побачите два запити замість одного.

```text
Браузер                                          api.example.com
   │ OPTIONS /expenses                                  │
   │ Origin: http://127.0.0.1:5500                      │
   │ Access-Control-Request-Method: POST                │
   │ ─────────────────────────────────────────────────► │
   │ ◄───────────────────────────────────────────────── │
   │ 204, Access-Control-Allow-Origin: ...,             │
   │      Access-Control-Allow-Methods: POST            │
   │ POST /expenses  (справжній запит)                  │
   │ ─────────────────────────────────────────────────► │
```

:::note[Помилку CORS не виправити з боку клієнта]
CORS налаштовується **на сервері**. Режим `mode: 'no-cors'` не «вимикає» CORS, а повертає «непрозору» відповідь, з якої неможливо прочитати ні статус, ні тіло. Якщо API не дозволяє звернення з браузера, використовують власний сервер-посередник (proxy).
:::

### Cookies

За замовчуванням (`credentials: 'same-origin'`) cookies надсилаються лише на те саме джерело. Щоб надіслати їх на інший домен, потрібно `credentials: 'include'`, а сервер має відповісти `Access-Control-Allow-Credentials: true` і вказати конкретне джерело (не `*`).

### Безпека

- Ніколи не вбудовуйте секретні ключі API у клієнтський код: будь-хто побачить їх у вкладці **Sources** або **Network**.
- Дані з сервера виводьте через `textContent`, а не `innerHTML`, щоб уникнути XSS.
- Перевіряйте дані на сервері: перевірка у браузері — лише для зручності користувача, її легко обійти.
- Використовуйте HTTPS: сучасні браузери блокують запити `http://` зі сторінок `https://` (змішаний вміст).

## 10. Стани інтерфейсу та налагодження

Кожен запит переводить інтерфейс через кілька станів, і кожен має бути видимим для користувача:

```text
 бездіяльність ──► завантаження ──┬──► успіх (дані) ──► порожньо? «Витрат ще немає»
                                  └──► помилка ──► повідомлення + кнопка «Спробувати ще»
```

```js
async function submitExpense(data) {
  submitBtn.disabled = true;                // захист від подвійного надсилання
  setStatus('Збереження…', 'loading');
  try {
    const created = await request('/api/expenses', { method: 'POST', data });
    setExpenses([...expenses, created]);
    setStatus('Витрату збережено', 'success');
  } catch (error) {
    setStatus('Не вдалося зберегти. Спробуйте ще раз', 'error');
    console.error(error);
  } finally {
    submitBtn.disabled = false;
  }
}
```

### Застарілі відповіді

При живому пошуку відповіді можуть прийти не в тому порядку, в якому надсилалися запити: відповідь на «ка» прийде після відповіді на «кава» і перезапише правильний результат. Розв'язок — скасовувати попередній запит:

```js
let searchController;

async function search(query) {
  searchController?.abort();                // скасувати попередній запит
  searchController = new AbortController();
  try {
    const params = new URLSearchParams({ q: query });
    const results = await request(`/api/expenses?${params}`, { signal: searchController.signal });
    renderResults(results);
  } catch (error) {
    if (error.name !== 'AbortError') setStatus('Помилка пошуку', 'error');
  }
}
```

### Вкладка Network у DevTools

| Що дивитися | Де |
|---|---|
| Метод, адреса, код стану, тривалість | таблиця запитів |
| Заголовки запиту і відповіді | **Headers** |
| Надіслане тіло | **Payload** |
| Тіло відповіді | **Preview** (структуровано) і **Response** (як є) |
| Етапи часу: DNS, з'єднання, очікування | **Timing** |
| Імітація повільної мережі чи офлайн-режиму | випадний список **No throttling** → **Slow 4G** / **Offline** |
| Лише запити `fetch` | фільтр **Fetch/XHR** |

Правою кнопкою на запиті → **Copy → Copy as fetch** — DevTools згенерує готовий код `fetch(...)` для цього запиту.

## Підсумки

- Браузер взаємодіє із сервером через HTTP: метод (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), адреса, заголовки і тіло; у REST-API ресурс визначає адреса, а дію — метод.
- `fetch(url, options)` повертає проміс `Response` після отримання заголовків; тіло читається один раз методами `json()`, `text()`, `blob()`.
- Адреси з параметрами формуємо через `URL` і `URLSearchParams`, які кодують значення автоматично.
- Для надсилання JSON потрібні `JSON.stringify` і `Content-Type: application/json`; для файлів — `FormData` без ручного `Content-Type`.
- Помилки бувають мережеві, HTTP, формату і скасування; `fetch` відхиляє проміс лише в першому і останньому випадках, тому `response.ok` перевіряємо завжди.
- CORS — механізм сервера; клієнт не може його обійти. Секрети не зберігаємо в клієнтському коді.
- Інтерфейс має показувати стани завантаження, успіху, помилки та порожнього результату й захищати від подвійного надсилання і застарілих відповідей.

## Контрольні питання

1. Назвіть основні методи HTTP та їхнє призначення в REST-API. Що означає «ідемпотентний»?
2. Що повертає `fetch` і в який момент виконується його проміс?
3. Які властивості об'єкта `Response` ви знаєте? Чим `ok` відрізняється від `status`?
4. Чому тіло відповіді не можна прочитати двічі? Як бути, якщо це потрібно?
5. Навіщо формувати адресу через `URLSearchParams`, а не конкатенацією рядків?
6. Що потрібно вказати в `fetch`, щоб надіслати на сервер об'єкт у форматі JSON?
7. Чому під час надсилання `FormData` не можна вручну вказувати `Content-Type`?
8. Які види помилок можуть виникнути під час запиту? Як розпізнати кожен з них у `catch`?
9. Що таке CORS і preflight-запит? Чому `mode: 'no-cors'` не розв'язує проблему?
10. Що таке оптимістичне оновлення інтерфейсу і як обробити помилку в ньому?
11. Як уникнути ситуації, коли застаріла відповідь живого пошуку перезаписує актуальну?

## Домашнє завдання

1. Використовуючи JSONPlaceholder, створіть сторінку `lecture-17/index.html` зі списком користувачів (`GET /users`). При кліку на користувача (делегування!) завантажуйте його записи (`GET /posts?userId=…`, адресу збирайте через `URL`). Покажіть стани завантаження і помилки.
2. Додайте на сторінку форму створення запису, що надсилає `POST /posts` у форматі JSON, і виведіть отриману відповідь (зверніть увагу на код `201` і поле `id`). Заблокуйте кнопку на час запиту.
3. Реалізуйте функцію `request` з розділу 8 і перевірте її поведінку для адрес, що повертають `404`, для неіснуючого домену і для таймауту 1 мс. Для кожного випадку запишіть, яку помилку ви отримали (`name`, `message`).
