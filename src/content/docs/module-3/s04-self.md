---
title: "Використання Fetch API для взаємодії із сервером"
description: "Студент отримує, створює, оновлює й видаляє дані через Fetch API, обробляє помилки та стани завантаження, реалізує пагінацію зі скасуванням запитів і власний модуль-клієнт REST API."
type: self
topic: 4
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про асинхронні HTTP-запити з використанням Fetch API, promise та async/await, навчити отримувати, надсилати й оновлювати дані на сервері та обробляти помилки.
- **Дослідна (розвиваюча):** розвивати вміння аналізувати мережеву взаємодію клієнта й сервера засобами DevTools, читати документацію API та проєктувати стійкі до збоїв інтерфейси.
- **Виховна (патріотична):** виховувати відповідальне ставлення до даних користувачів і кібербезпеки, усвідомлення важливості захищених онлайн-сервісів для держави.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 4 семестр.**

Створіть у GitHub репозиторій (або окрему теку в репозиторії самостійних робіт) з назвою роботи. Розмістіть у ньому файли з розв'язками кожного завдання і файл `README.md` з описом виконаного та скриншотами (сторінка в браузері, вивід у консолі та вкладка **Network** DevTools). Посилання на репозиторій надішліть викладачу через систему дистанційного навчання до визначеного терміну.
:::

## Короткі теоретичні відомості

### Запит і відповідь

`fetch(url, options)` повертає проміс, який виконується об'єктом `Response`, щойно сервер надіслав заголовки.

| Що є в `Response` | Призначення |
| --- | --- |
| `status`, `statusText` | код і текст відповіді (`200 OK`, `404 Not Found`) |
| `ok` | `true` для статусів 200–299 |
| `headers` | заголовки відповіді |
| `json()`, `text()`, `blob()` | читання тіла; кожен повертає проміс, тіло читається **один раз** |

:::caution[fetch не вважає 404 і 500 помилкою]
Проміс відхиляється лише при мережевій помилці (немає зв'язку, CORS, скасування). Відповідь 404 чи 500 — «успішна», тому завжди перевіряйте `response.ok` і кидайте помилку самі.
:::

### Методи HTTP і коди відповідей

| Метод | Дія | Типовий код успіху |
| --- | --- | --- |
| `GET` | отримати | 200 |
| `POST` | створити | 201 |
| `PUT` / `PATCH` | замінити / частково оновити | 200 |
| `DELETE` | видалити | 200 або 204 |

Коди помилок: 400 — некоректний запит, 404 — не знайдено, 500 — помилка сервера.

### Надсилання даних

```js
await fetch('/posts', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: 'Новина', body: 'Текст' }),
});
```

Об'єкт `FormData` можна передати в `body` без заголовка `Content-Type` — браузер сформує його сам.

### async/await, паралельні запити, скасування

```js
const [user, posts] = await Promise.all([
  request('/users/1'),
  request('/posts?userId=1'),
]); // відхиляється за першої помилки

const results = await Promise.allSettled([request('/a'), request('/b')]);
// [{ status: 'fulfilled', value }, { status: 'rejected', reason }]

const controller = new AbortController();
fetch(url, { signal: controller.signal });
controller.abort();                       // запит переривається з AbortError
fetch(url, { signal: AbortSignal.timeout(8000) }); // тайм-аут 8 с
```

### Спільна функція запиту

```js
// api.js
const BASE = 'https://jsonplaceholder.typicode.com';

export async function request(path, options = {}) {
  const response = await fetch(`${BASE}${path}`, {
    headers: { 'Content-Type': 'application/json' },
    signal: AbortSignal.timeout(8000),
    ...options,
  });
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }
  return response.status === 204 ? null : response.json();
}
// const posts = await request('/posts?_limit=5');
// await request('/posts', { method: 'POST', body: JSON.stringify({ title: 'Новина' }) });
```

### CORS

Браузер блокує запити до інших доменів, якщо сервер явно не дозволив їх заголовком `Access-Control-Allow-Origin`. Це механізм безпеки браузера, а не помилка у вашому коді, — тому той самий запит у Postman працює.

## Завдання

Структура проєкту: `index.html`, `api.js` (робота з сервером), `ui.js` (відображення), `main.js` (зв'язок між ними). Запускайте через Live Server або `npx serve`.

### Завдання 1. Отримання даних методом GET та відображення на сторінці

1. Під час завантаження сторінки отримайте `GET /users`.
2. Відобразіть користувачів картками: ім'я, email, місто (`address.city`), компанія (`company.name`).
3. Поки запит триває, показуйте «Завантаження...».

```js
// main.js
import { request } from './api.js';
import { renderUsers, showStatus } from './ui.js';

async function init() {
  showStatus('Завантаження...');
  try {
    const users = await request('/users');
    renderUsers(users);
    showStatus('');
  } catch (error) {
    showStatus(`Не вдалося завантажити дані: ${error.message}`);
  }
}
init();
```

**Очікуваний результат:** 10 карток користувачів; у Network — один запит `users` зі статусом 200.

### Завдання 2. Обробка помилок і станів завантаження

1. Перевірте обробку помилок: змініть шлях на `/userss` (отримаєте 404) і окремо ввімкніть у DevTools → Network режим **Offline**. В обох випадках має з'явитись зрозуміле повідомлення і кнопка «Спробувати знову».
2. Додайте до картки кнопку «Публікації». Після натискання завантажуйте `GET /posts?userId=ID` і виводьте пости під карткою; на час запиту кнопка `disabled` і має текст «Завантаження...».
3. Отримані пости кешуйте в `Map`: повторне натискання лише ховає/показує список без нового запиту.

```js
const cache = new Map();
async function togglePosts(userId, container) {
  if (cache.has(userId)) {
    container.hidden = !container.hidden;
    return;
  }
  const posts = await request(`/posts?userId=${userId}`);
  cache.set(userId, posts);
  renderPosts(posts, container);
}
```

4. Реалізуйте завантаження профілю (`/users/ID`) і постів **паралельно** через `Promise.all` та **послідовно** двома `await`. Порівняйте час на вкладці Network (водоспад запитів) і додайте скриншот.

**Очікуваний результат:** при паралельному варіанті два запити стартують одночасно, і загальний час ≈ найдовшому з них.

### Завдання 3. Надсилання даних методами POST, PUT/PATCH, DELETE

1. Встановіть локальний json-server і створіть `db.json`:

```json
{
  "posts": [
    { "id": "1", "title": "Перший пост", "body": "Текст" }
  ]
}
```

```bash
npx json-server db.json --port 3000
```

2. Змініть `BASE` на `http://localhost:3000`.
3. Форма «Новий пост» (заголовок, текст): на `submit` — `POST /posts` з JSON-тілом; об'єкт з відповіді додайте на **початок** списку.
4. Для кожного поста кнопки:
   - «Редагувати» — `prompt` нового заголовка і `PATCH /posts/ID` з `{ title }`;
   - «Видалити» — `confirm('Видалити пост?')` і `DELETE /posts/ID`.
5. Під час запиту блокуйте відповідну кнопку.

**Очікуваний результат:** після перезавантаження сторінки зміни зберігаються — їх видно і у файлі `db.json`.

### Завдання 4. Параметри запиту, пагінація та скасування запитів (AbortController)

1. Додайте поле пошуку за заголовком і кнопки «Попередня» / «Наступна».
2. Параметри формуйте через `URLSearchParams`: `_page`, `_limit` (або `_start`, `_limit`) і рядок пошуку (`q` / `title_like` залежно від версії json-server).
3. Запит відправляйте через 400 мс після останнього введення (debounce).
4. Якщо користувач вводить новий текст до завершення попереднього запиту — скасуйте попередній:

```js
let controller;
let timer;
searchInput.addEventListener('input', () => {
  clearTimeout(timer);
  timer = setTimeout(async () => {
    controller?.abort();
    controller = new AbortController();
    const params = new URLSearchParams({ q: searchInput.value, _page: page, _limit: 10 });
    try {
      const posts = await request(`/posts?${params}`, { signal: controller.signal });
      renderPosts(posts);
    } catch (error) {
      if (error.name !== 'AbortError') showStatus(error.message);
    }
  }, 400);
});
```

**Очікуваний результат:** при швидкому введенні в Network застарілі запити позначені як `(canceled)`, а помилка `AbortError` на сторінці не з'являється.

### Завдання 5. Клієнт для роботи з REST API

1. Розширте `api.js` функціями на основі `request`:

```js
export const getAll = (resource, params = {}) =>
  request(`/${resource}?${new URLSearchParams(params)}`);
export const getById = (resource, id) => request(`/${resource}/${id}`);
export const create = (resource, data) =>
  request(`/${resource}`, { method: 'POST', body: JSON.stringify(data) });
export const update = (resource, id, data) =>
  request(`/${resource}/${id}`, { method: 'PATCH', body: JSON.stringify(data) });
export const remove = (resource, id) => request(`/${resource}/${id}`, { method: 'DELETE' });
```

2. Додайте в `request` тайм-аут (`AbortSignal.timeout`) і **повторну спробу** (до 2 разів) лише у разі мережевої помилки (`TypeError`), але не для 4xx/5xx.
3. Уніфікуйте повідомлення про помилки: «Немає з'єднання з сервером», «Сервер не відповідає», «Ресурс не знайдено (404)» тощо.
4. Продемонструйте модуль на двох ресурсах — `posts` і `todos` (додайте `todos` у `db.json`).

**Очікуваний результат:** `main.js` не містить жодного прямого виклику `fetch`.

:::tip[Зв'язок із «Трекером витрат»]
У «Трекері витрат» ви вже завантажуєте початкові витрати з JSON і курси валют НБУ. Перенесіть ці запити на функцію `request` з цієї роботи — обробка помилок і тайм-аут з'являться «безкоштовно».
:::

:::tip[Для охочих: третій рівень]
Створіть сторінку «Курси валют», що отримує дані з відкритого API НБУ (`https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json`), показує таблицю курсів із пошуком і конвертером валют та коректно обробляє помилки мережі.
:::

## Методичні рекомендації

- Опрацюйте розділи «Проміси, async/await» та «Fetch» на javascript.info і статтю MDN «Using the Fetch API». Пригадайте HTTP-методи та коди 200, 201, 204, 400, 404, 500.
- Як сервер використовуйте `https://jsonplaceholder.typicode.com` (імітує відповіді, але не зберігає зміни) або локальний json-server, який справді записує зміни у файл.
- Запускайте сторінку через локальний сервер, а не з диска, — інакше можливі обмеження CORS і модулів.
- Завжди перевіряйте `response.ok`.
- Тримайте вкладку Network відкритою: метод, заголовки, тіло запиту й відповіді. Скриншоти додайте до звіту.
- Функції роботи з сервером — у `api.js`, відображення — в `ui.js`.

## Критерії оцінювання

| Бали | Рівень виконання |
| --- | --- |
| 1–3 | Дані отримуються, але без обробки помилок і стану завантаження. |
| 4–6 | Виконано завдання 1–2; помилки 404 і Offline обробляються. |
| 7–9 | Виконано завдання 1–3; CRUD працює з json-server, кнопки блокуються під час запиту. |
| 10–11 | Виконано всі завдання; пошук з debounce і скасуванням, модуль-клієнт з тайм-аутом і повторами; README зі скриншотами Network. |
| 12 | Усе зазначене вище, чіткий поділ на модулі; виконано завдання третього рівня (курси валют НБУ). |

## Контрольні питання

1. Що повертає функція `fetch`?
2. Яке значення має `response.ok` для статусу 404? Чому `fetch` не генерує помилку для відповіді 500?
3. Який заголовок потрібно вказати під час надсилання JSON? Коли його вказувати не треба?
4. Порівняйте `Promise.all` і `Promise.allSettled` та наведіть приклади доречного використання кожного.
5. Для чого використовують `AbortController`? Як відрізнити скасування від інших помилок?
6. Що таке debounce і навіщо він потрібен у полі пошуку?
7. Що таке CORS і чому запит, який працює в Postman, може блокуватися в браузері?

## Рекомендована література

1. [Сучасний підручник з JavaScript](https://uk.javascript.info/) [Електронний ресурс].
2. [MDN Web Docs](https://developer.mozilla.org/uk/) [Електронний ресурс].
3. Nixon R. Learning PHP, MySQL & JavaScript. 7th ed. Sebastopol: O'Reilly Media, 2025. 654 p.
4. Босько В. В., Константинова Л. В., Марченко К. М., Улічев О. С. Web-програмування. Частина 1 (frontend): навчальний посібник. Кропивницький: ЦНТУ, 2022. 208 с.
