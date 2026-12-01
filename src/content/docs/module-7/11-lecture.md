---
title: "Route Handlers, Middleware, робота з API"
description: "Як створити власний HTTP API в Next.js за допомогою Route Handlers (route.ts), як обробляти запит і формувати відповідь, як працює кешування GET-обробників, що таке Middleware і як захистити ним розділ сайту, а також правила роботи із зовнішніми API: змінні середовища, server-only, обробка помилок і тайм-аути."
type: lecture
pair: 11
topic: 122
---

## Мета заняття

- Розуміти, де в Next.js-застосунку може виконуватися серверний код і коли обирати Server Components, Server Actions, Route Handlers або Middleware.
- Навчитися створювати **Route Handlers** — файли `route.ts`, що обробляють HTTP-запити методами `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- Вміти читати параметри запиту, тіло, заголовки і cookies та формувати відповідь з потрібним статус-кодом.
- Знати, як кешуються Route Handlers і як налаштувати CORS.
- Зрозуміти призначення **Middleware**, вміти задавати `matcher`, виконувати перенаправлення, переписування і роботу з cookies.
- Засвоїти правила безпечної роботи із зовнішніми API: змінні середовища, `server-only`, обробка помилок, тайм-аути, перевірка відповіді.

## План лекції

1. Серверний код у Next.js: чотири інструменти.
2. Route Handlers: файл `route.ts` і HTTP-методи.
3. Читання запиту і формування відповіді.
4. Динамічні сегменти в API-маршрутах.
5. Кешування Route Handlers. CORS.
6. Middleware: перехоплення запитів.
7. Захист розділу сайту через Middleware.
8. Робота із зовнішніми API.
9. Тестування API.

Приклад для лекції — API блог-платформи DevNotes поверх DummyJSON і захист адмін-розділу `/admin`.

## 1. Серверний код у Next.js: чотири інструменти

На попередніх заняттях серверний код жив у серверних компонентах (читання даних) і серверних діях (мутації з форм). Сьогодні додаємо ще два інструменти.

| Інструмент | Файл | Коли виконується | Для чого |
|---|---|---|---|
| **Server Component** | `page.tsx`, `layout.tsx`, компоненти | Під час рендеру сторінки | Читання даних для відображення |
| **Server Action** | функція з `"use server"` | Коли форма/кнопка вашого UI викликає дію | Мутації з власного інтерфейсу |
| **Route Handler** | `app/**/route.ts` | Коли хтось робить HTTP-запит на адресу | Публічний API: мобільний застосунок, інші сайти, вебхуки |
| **Middleware** | `middleware.ts` у корені або в `src/` | **До** обробки будь-якого підходящого запиту | Перенаправлення, перевірка cookies, заголовки |

```text
Запит браузера / мобільного застосунку
        │
        ▼
   Middleware ──► redirect / rewrite / next()
        │
        ▼
 ┌──────────────┬──────────────────┐
 │ /posts/1     │ /api/posts       │
 │ page.tsx     │ route.ts         │
 │ (Server      │ (Route Handler)  │
 │ Components,  │ → JSON           │
 │ Actions)     │                  │
 │ → HTML/RSC   │                  │
 └──────────────┴──────────────────┘
```

Аналогія з Angular (модуль 6): там фронтенд звертався до окремого бекенду через `HttpClient`. У Next.js «маленький бекенд» можна тримати в тому самому проєкті — це підхід **BFF** (Backend for Frontend, бекенд для фронтенду).

## 2. Route Handlers: файл `route.ts` і HTTP-методи

**Route Handler** (обробник маршруту) — файл `route.ts` (або `route.js`) у теці `app/`, який експортує функції з назвами HTTP-методів. Адреса визначається так само, як для сторінок: шляхом до теки.

```text
src/app/
├── api/
│   ├── hello/
│   │   └── route.ts          → /api/hello
│   └── posts/
│       ├── route.ts          → /api/posts
│       └── [id]/
│           └── route.ts      → /api/posts/1, /api/posts/42
└── posts/
    └── page.tsx              → /posts (сторінка)
```

Найпростіший обробник:

```ts title="src/app/api/hello/route.ts"
export async function GET() {
  return Response.json({ message: 'Привіт від DevNotes API', time: new Date().toISOString() });
}
```

Відкрийте `http://localhost:3000/api/hello` — браузер покаже JSON.

### Підтримувані методи

Можна експортувати функції `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`. Якщо клієнт надішле метод, для якого функції немає, Next.js відповість статусом **405 Method Not Allowed**. Для `OPTIONS` Next.js формує відповідь автоматично, якщо ви її не визначили.

:::caution[route.ts і page.tsx не можуть бути в одній теці]
На одному сегменті маршруту може бути **або** сторінка, **або** обробник. `app/posts/page.tsx` і `app/posts/route.ts` одночасно — помилка. Тому API-маршрути зазвичай групують у теці `app/api/`.
:::

### Web API: Request і Response

Route Handlers побудовані на стандартних класах [Request](https://developer.mozilla.org/uk/docs/Web/API/Request) і [Response](https://developer.mozilla.org/uk/docs/Web/API/Response) — тих самих, що й у `fetch`. Next.js додає розширення `NextRequest` і `NextResponse` (з `next/server`) з кількома зручностями:

| Що | Стандартний Web API | Розширення Next.js |
|---|---|---|
| Параметри рядка запиту | `new URL(request.url).searchParams` | `request.nextUrl.searchParams` |
| Cookies запиту | вручну розбирати заголовок `Cookie` | `request.cookies.get('name')` |
| JSON-відповідь | `Response.json(data, { status })` | `NextResponse.json(data, { status })` |
| Встановити cookie у відповіді | заголовок `Set-Cookie` | `response.cookies.set('name', 'value')` |
| Перенаправлення | `Response.redirect(url)` | `NextResponse.redirect(url)` |

Для простих випадків достатньо `Response.json`; `NextResponse` зручний, коли потрібні cookies чи перенаправлення.

## 3. Читання запиту і формування відповіді

### Параметри рядка запиту (query string)

```ts title="src/app/api/posts/route.ts"
import { type NextRequest } from 'next/server';

const API_URL = 'https://dummyjson.com';

// GET /api/posts?q=love&limit=5
export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const q = searchParams.get('q')?.trim() ?? '';
  const limit = Number(searchParams.get('limit') ?? 10);

  if (!Number.isInteger(limit) || limit < 1 || limit > 50) {
    return Response.json({ error: 'limit має бути цілим числом від 1 до 50' }, { status: 400 });
  }

  const url = q
    ? `${API_URL}/posts/search?q=${encodeURIComponent(q)}&limit=${limit}`
    : `${API_URL}/posts?limit=${limit}`;

  const res = await fetch(url);
  if (!res.ok) {
    return Response.json({ error: 'Зовнішній API недоступний' }, { status: 502 });
  }

  const data = await res.json();
  return Response.json({ posts: data.posts, total: data.total });
}
```

Зверніть увагу:

- значення з `searchParams` — завжди **рядки** або `null`; числа перетворюємо і перевіряємо;
- пошуковий рядок кодуємо через `encodeURIComponent`, щоб пробіли і `&` не зламали URL;
- обробник повертає **лише потрібні поля** (`posts`, `total`), а не все, що відповів зовнішній API.

### Тіло запиту

```ts title="src/app/api/posts/route.ts (продовження)"
import { z } from 'zod';

const newPostSchema = z.object({
  title: z.string().trim().min(5).max(120),
  body: z.string().trim().min(20),
  userId: z.number().int().positive(),
  tags: z.array(z.string()).max(5).default([]),
});

// POST /api/posts  { "title": "...", "body": "...", "userId": 1 }
export async function POST(request: NextRequest) {
  let json: unknown;
  try {
    json = await request.json();
  } catch {
    return Response.json({ error: 'Тіло запиту має бути коректним JSON' }, { status: 400 });
  }

  const result = newPostSchema.safeParse(json);
  if (!result.success) {
    return Response.json(
      { error: 'Помилка валідації', details: z.flattenError(result.error).fieldErrors },
      { status: 422 },
    );
  }

  const res = await fetch(`${API_URL}/posts/add`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(result.data),
  });
  const created = await res.json();

  return Response.json(created, { status: 201 });
}
```

Способи прочитати тіло — стандартні методи `Request`:

| Метод | Формат тіла |
|---|---|
| `await request.json()` | `application/json` |
| `await request.formData()` | `multipart/form-data`, `application/x-www-form-urlencoded` |
| `await request.text()` | Довільний текст (наприклад, для перевірки підпису вебхука) |

Тіло можна прочитати **лише один раз**: повторний виклик `request.json()` кине помилку.

### Статус-коди

Добрий API повідомляє результат не лише текстом, а й статус-кодом:

| Код | Значення | Коли повертати |
|---|---|---|
| `200 OK` | Успіх | Типова відповідь `GET` |
| `201 Created` | Створено | Успішний `POST` |
| `204 No Content` | Успіх без тіла | Успішний `DELETE`: `new Response(null, { status: 204 })` |
| `400 Bad Request` | Некоректний запит | Зламаний JSON, неправильні параметри |
| `401 Unauthorized` | Не автентифіковано | Немає токена чи сесії |
| `403 Forbidden` | Немає прав | Користувач є, але дія йому заборонена |
| `404 Not Found` | Не знайдено | Ресурсу з таким `id` немає |
| `422 Unprocessable Content` | Дані не пройшли валідацію | Помилки zod |
| `500` / `502` | Помилка сервера / зовнішнього сервісу | Неочікувана помилка / впав DummyJSON |

### Заголовки і cookies

```ts
import { cookies, headers } from 'next/headers';

export async function GET() {
  const headerList = await headers();
  const userAgent = headerList.get('user-agent');

  const cookieStore = await cookies();
  const theme = cookieStore.get('theme')?.value ?? 'light';

  return Response.json(
    { userAgent, theme },
    { headers: { 'Cache-Control': 'no-store', 'X-Powered-By-Team': 'DevNotes' } },
  );
}
```

`headers()` і `cookies()` у Next.js 15+ асинхронні — як і в серверних компонентах. У Route Handler можна ще й **встановлювати** cookies через `cookieStore.set(...)`.

## 4. Динамічні сегменти в API-маршрутах

Тека `[id]` працює так само, як для сторінок. Параметри приходять другим аргументом обробника у властивості `params`, яка в Next.js 15+ є **Promise**:

```ts title="src/app/api/posts/[id]/route.ts"
type Context = { params: Promise<{ id: string }> };

// GET /api/posts/5
export async function GET(_request: Request, { params }: Context) {
  const { id } = await params;

  if (!/^\d+$/.test(id)) {
    return Response.json({ error: 'id має бути числом' }, { status: 400 });
  }

  const res = await fetch(`https://dummyjson.com/posts/${id}`);
  if (res.status === 404) {
    return Response.json({ error: `Пост ${id} не знайдено` }, { status: 404 });
  }

  return Response.json(await res.json());
}

// DELETE /api/posts/5
export async function DELETE(_request: Request, { params }: Context) {
  const { id } = await params;
  await fetch(`https://dummyjson.com/posts/${id}`, { method: 'DELETE' });
  return new Response(null, { status: 204 });
}
```

:::tip[Тип RouteContext]
Починаючи з Next.js 15.5, після `next dev` або `next build` генерується глобальний тип-помічник `RouteContext`, що виводить параметри зі шляху: `ctx: RouteContext<'/api/posts/[id]'>`. Явний тип `{ params: Promise<{ id: string }> }` працює в усіх версіях 15+.
:::

## 5. Кешування Route Handlers. CORS

### Кешування

У Next.js 15+ обробники **не кешуються за замовчуванням**: `GET` виконується при кожному запиті. Якщо відповідь однакова для всіх і змінюється рідко, кешування вмикають явно:

```ts title="src/app/api/tags/route.ts"
export const dynamic = 'force-static'; // результат обчислюється під час збирання
export const revalidate = 3600;        // і оновлюється не частіше, ніж раз на годину

export async function GET() {
  const res = await fetch('https://dummyjson.com/posts/tag-list');
  return Response.json(await res.json());
}
```

Методи `POST`, `PUT`, `PATCH`, `DELETE` не кешуються ніколи. Обробник, що читає `cookies()`, `headers()` чи параметри запиту, за своєю природою динамічний.

:::note[Next.js 14 і раніше]
У Next.js 14 `GET`-обробники кешувалися за замовчуванням. Якщо в старому туторіалі ви бачите `export const dynamic = 'force-dynamic'` у кожному API-файлі — це було потрібно саме тоді. У Next.js 15+ така поведінка типова.
:::

### Не викликайте власний API із серверних компонентів

Поширена помилка — у серверному компоненті робити `fetch('http://localhost:3000/api/posts')`. Це зайвий HTTP-запит до самого себе, до того ж під час збирання сервера ще немає. Серверний компонент і Route Handler виконуються на тому самому сервері, тому спільну логіку виносять у функцію (наприклад, `getPosts` у `lib/api.ts`) і викликають її напряму з обох місць.

### CORS

Браузер за замовчуванням блокує запити JavaScript з **іншого домену** (політика same-origin). Щоб ваш API могли викликати, наприклад, з `https://devnotes-mobile.example`, сервер має повернути заголовки **CORS** (Cross-Origin Resource Sharing), а на попередній запит `OPTIONS` (preflight) — дозволені методи:

```ts
const corsHeaders = {
  'Access-Control-Allow-Origin': 'https://devnotes-mobile.example',
  'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
};

export async function OPTIONS() {
  return new Response(null, { status: 204, headers: corsHeaders });
}

export async function GET() {
  return Response.json({ ok: true }, { headers: corsHeaders });
}
```

`'Access-Control-Allow-Origin': '*'` дозволяє всім доменам — допустимо лише для публічних даних без автентифікації. Для запитів з вашого ж сайту CORS не потрібен.

## 6. Middleware: перехоплення запитів

**Middleware** (проміжне ПЗ) — функція, яка виконується **до** того, як Next.js обробить запит: до рендеру сторінки, до Route Handler і навіть до віддачі закешованого результату. Вона може пропустити запит далі, перенаправити, переписати адресу або змінити заголовки й cookies.

Файл `middleware.ts` розміщується в корені проєкту або в `src/` (на одному рівні з `app/`). У проєкті може бути лише **один** такий файл.

```ts title="src/middleware.ts"
import { NextResponse, type NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  console.log('→', request.method, request.nextUrl.pathname);
  return NextResponse.next(); // пропустити запит далі без змін
}

export const config = {
  matcher: ['/posts/:path*', '/admin/:path*'],
};
```

:::note[Next.js 16: middleware → proxy]
У Next.js 16 файл перейменовано на `proxy.ts`, а функцію — на `proxy`; за замовчуванням вона виконується в середовищі Node.js. Файл `middleware.ts` ще підтримується, але позначений застарілим. Логіка, `NextResponse` і `config.matcher` — ті самі, тож усе, що розглянуто нижче, стосується обох варіантів. Для перейменування є кодмод: `npx @next/codemod@canary middleware-to-proxy .`.
:::

### matcher: для яких адрес запускати

Без `config.matcher` Middleware виконується для **кожного** запиту, включно зі статичними файлами й зображеннями. Тому шляхи майже завжди обмежують:

| Шаблон | Що відповідає |
|---|---|
| `'/admin'` | Лише `/admin` |
| `'/admin/:path*'` | `/admin` і все вкладене: `/admin/posts/1` |
| `'/api/:path*'` | Усі API-маршрути |
| `['/admin/:path*', '/account']` | Кілька шаблонів масивом |

Шаблони мають бути **статичними** константами — Next.js аналізує їх під час збирання.

### Що може повернути Middleware

| Виклик | Результат |
|---|---|
| `NextResponse.next()` | Пропустити запит далі |
| `NextResponse.redirect(new URL('/login', request.url))` | Перенаправлення: адреса в браузері змінюється (307) |
| `NextResponse.rewrite(new URL('/maintenance', request.url))` | Переписування: показати іншу сторінку, адреса в браузері **не** змінюється |
| `Response.json({ error: '...' }, { status: 401 })` | Відповісти одразу, не пускаючи далі |

Наприклад, стару адресу `/blog/...` можна перенаправити на `/posts/...` через `NextResponse.redirect(...)`, а до відповіді додати заголовок: `const response = NextResponse.next(); response.headers.set('X-DevNotes-Version', '1.0'); return response;`.

### Обмеження Middleware

- Middleware має бути **швидким**: він виконується на кожен підходящий запит і затримує відповідь. Важкі запити до бази в ньому — погана ідея.
- Він не має доступу до React-дерева: не рендерить компоненти і не передає дані сторінці напряму (лише через заголовки, cookies або rewrite).
- У Next.js 15 Middleware за замовчуванням виконується в обмеженому середовищі **Edge Runtime** (без частини модулів Node.js, наприклад `fs`); з версії 15.5 можна обрати Node.js (`runtime: 'nodejs'` у `config`).

## 7. Захист розділу сайту через Middleware

Типова задача — не пускати в `/admin` користувачів без сесії. Найпростіша схема: після входу сервер встановлює cookie, а Middleware перевіряє її наявність.

```ts title="src/middleware.ts"
import { NextResponse, type NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const session = request.cookies.get('devnotes_session')?.value;

  if (!session) {
    const loginUrl = new URL('/login', request.url);
    // Запам'ятовуємо, куди хотів потрапити користувач
    loginUrl.searchParams.set('from', request.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/admin/:path*'],
};
```

А встановити cookie може серверна дія форми входу:

```ts title="src/app/login/actions.ts"
'use server';

import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';

export async function login(formData: FormData) {
  const password = formData.get('password');
  if (password !== process.env.ADMIN_PASSWORD) {
    redirect('/login?error=1');
  }

  const cookieStore = await cookies();
  cookieStore.set('devnotes_session', crypto.randomUUID(), {
    httpOnly: true,                                  // недоступна з JavaScript у браузері
    secure: process.env.NODE_ENV === 'production',   // лише HTTPS у production
    sameSite: 'lax',
    path: '/',
    maxAge: 60 * 60 * 8,                             // 8 годин
  });

  const from = String(formData.get('from') ?? '/admin');
  redirect(from.startsWith('/') ? from : '/admin'); // лише внутрішні адреси
}
```

Параметри cookie — частина захисту: `httpOnly` не дає скрипту на сторінці (зокрема зловмисному, при XSS) прочитати сесію; `secure` забороняє передачу через HTTP; перевірка `from.startsWith('/')` не дозволяє перенаправити користувача на чужий сайт (open redirect).

:::danger[Middleware — не єдина лінія захисту]
Перевірка в Middleware — це «охорона на вході», а не замок на кожних дверях. У березні 2025 року в Next.js було виявлено вразливість (CVE-2025-29927), яка за певних умов дозволяла обійти Middleware спеціальним заголовком запиту; її виправлено в оновленнях. Висновки:

- оновлюйте Next.js;
- **повторно перевіряйте сесію і права** там, де читаються або змінюються дані: у серверному компоненті сторінки `/admin`, у кожній серверній дії і в кожному Route Handler;
- наявність cookie — не автентифікація. У реальних проєктах значення сесії перевіряють (підписаний токен або запис у базі), наприклад за допомогою бібліотек Auth.js або Better Auth.
:::

## 8. Робота із зовнішніми API

### Змінні середовища

Ключі доступу до сторонніх API не можна писати в коді. Їх зберігають у файлі `.env.local` у корені проєкту:

```bash title=".env.local"
WEATHER_API_KEY=abc123secret
ADMIN_PASSWORD=change-me
NEXT_PUBLIC_SITE_NAME=DevNotes
```

| Змінна | Де доступна | Приклад |
|---|---|---|
| Без префікса | **Лише на сервері**: серверні компоненти, дії, Route Handlers, Middleware | `process.env.WEATHER_API_KEY` |
| З префіксом `NEXT_PUBLIC_` | І на сервері, і в браузері — значення **вбудовується в JS-бандл** під час збирання | `process.env.NEXT_PUBLIC_SITE_NAME` |

- `.env.local` уже є в `.gitignore` шаблону `create-next-app` — не комітьте його. Для команди створюють `.env.example` з назвами змінних без значень.
- Після зміни `.env.local` перезапустіть `npm run dev`.
- На Vercel змінні задаються в налаштуваннях проєкту (лекція 13).

:::caution[NEXT_PUBLIC_ — це публічно]
Ніколи не додавайте префікс `NEXT_PUBLIC_` до секретних ключів: будь-хто побачить їх у вихідному коді сторінки. Якщо API вимагає ключ, а дані потрібні в браузері — робіть запит через свій Route Handler (проксі), який додає ключ на сервері.
:::

### Пакет `server-only`

Щоб модуль із секретами випадково не імпортували в клієнтський компонент, позначте його:

```bash
npm install server-only
```

```ts title="src/lib/weather.ts"
import 'server-only';

export async function getWeather(city: string) {
  const res = await fetch(
    `https://api.example-weather.com/v1/current?city=${encodeURIComponent(city)}`,
    { headers: { Authorization: `Bearer ${process.env.WEATHER_API_KEY}` } },
  );
  // ...
}
```

Якщо такий модуль потрапить у клієнтський бандл, збирання завершиться помилкою — проблему буде видно одразу, а не після витоку ключа.

### Надійний запит до зовнішнього API

Зовнішній сервіс може відповідати повільно, повертати помилку або змінити формат. Хороша функція-обгортка враховує всі три випадки:

```ts title="src/lib/http.ts"
import 'server-only';
import { z } from 'zod';

export class ApiError extends Error {
  constructor(public status: number, message: string) {
    super(message);
  }
}

export async function fetchJson<T>(url: string, schema: z.ZodType<T>, init?: RequestInit): Promise<T> {
  let res: Response;
  try {
    res = await fetch(url, {
      ...init,
      signal: AbortSignal.timeout(5000), // не чекаємо довше 5 секунд
    });
  } catch {
    throw new ApiError(504, `Немає відповіді від ${new URL(url).host}`);
  }

  if (!res.ok) {
    throw new ApiError(res.status, `Зовнішній API відповів ${res.status}`);
  }

  // Перевіряємо, що відповідь має очікувану форму
  return schema.parse(await res.json());
}
```

```ts
const postSchema = z.object({ id: z.number(), title: z.string(), body: z.string() });

const post = await fetchJson('https://dummyjson.com/posts/1', postSchema);
// тип post виведено зі схеми: { id: number; title: string; body: string }
```

- **`AbortSignal.timeout(ms)`** — стандартний спосіб обмежити час запиту; після тайм-ауту `fetch` кидає помилку.
- **Перевірка `res.ok`** — `fetch` не кидає виняток на статуси 404 чи 500, їх треба перевіряти самому.
- **Валідація відповіді zod** — тип у TypeScript (`as Post`) лише «обіцяє» форму даних, а схема її перевіряє під час виконання.

### Route Handler як проксі

```ts title="src/app/api/weather/route.ts"
import { type NextRequest } from 'next/server';
import { getWeather } from '@/lib/weather';

export async function GET(request: NextRequest) {
  const city = request.nextUrl.searchParams.get('city') ?? 'Kyiv';
  try {
    const weather = await getWeather(city);
    return Response.json(weather, { headers: { 'Cache-Control': 'public, max-age=600' } });
  } catch {
    return Response.json({ error: 'Сервіс погоди недоступний' }, { status: 502 });
  }
}
```

Клієнтський віджет звертається до `/api/weather?city=Lviv`: ключ залишається на сервері, а відповідь кешується браузером на 10 хвилин.

## 9. Тестування API

Для `GET` достатньо браузера; для інших методів — `curl`, розширення VS Code (REST Client, Thunder Client) або програми Postman, Insomnia, Bruno. Запити самого сайту видно в DevTools → Network.

```bash
# GET з параметрами
curl "http://localhost:3000/api/posts?q=love&limit=3"

# POST з JSON-тілом; -i показує статус і заголовки відповіді
curl -i -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Мій перший пост","body":"Текст поста, довший за двадцять символів","userId":1}'

# Перевірка Middleware: без cookie має бути перенаправлення 307 на /login
curl -i http://localhost:3000/admin

# З cookie
curl -i --cookie "devnotes_session=test" http://localhost:3000/admin
```

Перевіряйте не лише «щасливий шлях», а й помилки: зламаний JSON, відсутні поля, неіснуючий `id`, неправильний метод (`curl -X PUT` на маршрут без `PUT` має дати 405).

## Підсумки

- У Next.js чотири місця для серверного коду: **Server Components** (читання), **Server Actions** (мутації з власного UI), **Route Handlers** (публічний HTTP API), **Middleware** (обробка до маршрутизації).
- **Route Handler** — файл `route.ts`, що експортує функції `GET`, `POST`, `PUT`, `PATCH`, `DELETE` тощо; побудований на стандартних `Request`/`Response`, Next.js додає `NextRequest`/`NextResponse`.
- Параметри запиту читають через `request.nextUrl.searchParams`, тіло — `request.json()`/`formData()`, динамічні сегменти — `await params`. Відповідь має містити доречний статус-код.
- У Next.js 15+ `GET`-обробники не кешуються за замовчуванням; кешування вмикають `dynamic = 'force-static'` і `revalidate`.
- Не викликайте власні Route Handlers із серверних компонентів — виносьте логіку в спільні функції.
- **Middleware** (`middleware.ts`, у Next.js 16 — `proxy.ts`) з `config.matcher` виконує `next()`, `redirect()`, `rewrite()` і працює з cookies. Він підходить для швидких перевірок, але не замінює перевірки прав біля даних.
- Секрети — у змінних середовища без префікса `NEXT_PUBLIC_`; модулі з ними позначають `server-only`. Запити до зовнішніх API обмежують тайм-аутом, перевіряють `res.ok` і валідують відповідь.

## Контрольні питання

1. Чим Route Handler відрізняється від Server Action? Наведіть по два сценарії для кожного.
2. Як визначається адреса Route Handler? Чому `page.tsx` і `route.ts` не можуть бути в одній теці?
3. Що поверне Next.js, якщо надіслати `PUT` на маршрут, де експортовано лише `GET` і `POST`?
4. Як отримати в Route Handler параметр `?q=` і значення динамічного сегмента `[id]`?
5. Які статус-коди доречно повертати при успішному створенні ресурсу, помилці валідації та недоступності зовнішнього API?
6. Чи кешуються `GET`-обробники в Next.js 15+? Як увімкнути кешування?
7. Чому не варто робити `fetch('/api/posts')` із серверного компонента?
8. Що таке CORS і коли його потрібно налаштовувати?
9. Для чого потрібен `config.matcher` у Middleware? Чим `redirect` відрізняється від `rewrite`?
10. Чому перевірки cookie в Middleware недостатньо для захисту адмін-розділу?
11. Чим відрізняються змінні середовища з префіксом `NEXT_PUBLIC_` і без нього? Що робить пакет `server-only`?

## Домашнє завдання

1. Спроєктуйте (у вигляді таблиці «метод — адреса — параметри — відповідь — статус-коди») API DevNotes з п'яти маршрутів: список постів з фільтром за тегом і пошуком, один пост, коментарі поста, створення поста, видалення поста. Ця таблиця стане планом практичної 12.
2. Напишіть Middleware, який для всіх адрес `/posts/:path*` додає у відповідь заголовок `X-Request-Time` з поточним часом, а адреси `/blog/...` перенаправляє на `/posts/...`. Перевірте за допомогою `curl -i`.
3. Знайдіть безкоштовне стороннє API без ключа або з безкоштовним ключем (наприклад, курси валют НБУ `https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json`). Запишіть, які дані з нього можна показати в DevNotes і чи потрібен для цього проксі-маршрут.

**Що здати:** таблицю API, код `middleware.ts` зі скриншотом виводу `curl -i` і відповідь на завдання 3.
