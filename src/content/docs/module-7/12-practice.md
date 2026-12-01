---
title: "Route Handlers, підключення до API"
description: "Додаємо в DevNotes власний API: Route Handlers для списку постів (GET з фільтрами і валідацією zod, POST), динамічний обробник /api/posts/[id] з агрегацією даних, живий пошук у клієнтському компоненті, захист /admin через cookie в middleware і підключення стороннього GitHub API з секретним токеном."
type: practice
pair: 12
topic: 123
---

## Мета роботи

- Створити Route Handlers (`app/api/.../route.ts`) і перевірити їх через браузер і `curl`.
- Реалізувати `GET /api/posts` з фільтрами `q`, `tag`, `limit`, `skip` і валідацією параметрів через zod.
- Реалізувати `POST /api/posts` з перевіркою тіла запиту, коректними HTTP-статусами та перевіркою доступу.
- Написати динамічний обробник `GET /api/posts/[id]`, який паралельно збирає пост, автора й коментарі (патерн BFF — Backend for Frontend).
- Використати власний API з клієнтського компонента (живий пошук з `AbortController`).
- Захистити розділ `/admin` за допомогою middleware (`src/middleware.ts`; у Next.js 16 — `src/proxy.ts`) і cookie.
- Підключити сторонній API (GitHub REST API) так, щоб секретний токен ніколи не потрапив у браузер.

## Що потрібно

| Програма | Призначення |
|---|---|
| Node.js LTS, VS Code, Git | Як і на попередніх роботах |
| Проєкт `devnotes` після практичної 10 | Основа для цієї роботи |
| `curl` (вбудований у Windows 10+, macOS, Linux) | Ручне тестування API з термінала |
| Розширення **Thunder Client** або **REST Client** для VS Code (необов'язково) | Зручне тестування POST-запитів |

**Стан проєкту після практичної 10.** Застосунок `devnotes` (Next.js, App Router, TypeScript, тека `src/`) має:

- кореневий `src/app/layout.tsx` із шапкою `Header` (активне посилання — клієнтський `NavLink`, перемикач теми — `ThemeToggle`);
- сторінки `/`, `/about`, `/posts` (пошук через `searchParams`, пагінація), `/posts/[id]` (`generateStaticParams`, `revalidate`, `AuthorCard`, коментарі в `Suspense`), вкладений `src/app/posts/layout.tsx`, а також `loading.tsx`, `error.tsx`, `not-found.tsx`;
- серверний модуль `src/lib/api.ts` (з `import 'server-only'`): константа `API_URL`, внутрішня обгортка `apiFetch` (повертає `null` для 404), функції `getPosts`, `getLatestPosts`, `getPostById`, `getUser`, `getPostComments`, `getRelatedPosts`, `createComment`; типи в `src/lib/types.ts` (`Post`, `PostsResponse`, `Comment`, `CommentsResponse`, `User`);
- компоненти `PostCard`, `PostList`, `LikeButton`, `Pagination`, `SearchForm`, `Comments`, `CommentForm`, `SubmitButton` у `src/components/` зі стилями CSS Modules;
- Server Action `addComment` у `src/app/posts/[id]/actions.ts` і схема `commentSchema` у `src/lib/schemas.ts` (zod 4).

:::note
Якщо якісь ваші файли або функції названі інакше — підставляйте свої назви. Код цієї роботи розраховує лише на `API_URL` і `apiFetch` у `src/lib/api.ts` та на типи `Post`, `PostsResponse`, `User`.
:::

## Короткі теоретичні відомості

**Route Handler** — файл `route.ts` у теці `app/`, який замість сторінки віддає довільну HTTP-відповідь (JSON, текст, файл, редирект). Функції з назвами HTTP-методів (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`) обробляють відповідні запити. Вони працюють на основі стандартних Web API `Request` і `Response`; Next.js додає зручні розширення `NextRequest` (`nextUrl`, `cookies`) і `NextResponse` (`json`, `redirect`, `rewrite`).

| Що потрібно | Чим робимо в Next.js |
|---|---|
| Прочитати дані для сторінки | Серверний компонент викликає функцію з `lib/` напряму |
| Змінити дані з форми на своєму сайті | Server Action |
| Дати дані **клієнтському** коду (`fetch` з браузера), мобільному застосунку, вебхуку, іншому сервісу | **Route Handler** |
| Перевірити кожен запит до того, як він дійде до сторінки (редирект, заголовки) | **Middleware** |

Правила, які варто пам'ятати:
- `route.ts` і `page.tsx` **не можуть** лежати в одній теці — тому API розміщують у `app/api/...`;
- обробники `GET` за замовчуванням **не кешуються** (з Next.js 15) — кожен запит виконує функцію;
- параметри динамічного сегмента (`[id]`) приходять як **Promise** у другому аргументі: `{ params }: { params: Promise<{ id: string }> }`;
- серверний компонент **не повинен** викликати `fetch('/api/...')` власного застосунку — це зайвий HTTP-запит до самого себе. Спільну логіку тримаємо в `lib/`, а route handler і сторінка викликають її однаково.

**Middleware** виконується **перед** маршрутизацією для кожного запиту, що відповідає `matcher` (лекція 11). У Next.js 16 файл `middleware.ts` перейменовано на **`proxy.ts`**, а функцію — на `proxy`; стара назва ще працює, але позначена як застаріла (deprecated). Логіка і API (`NextRequest`, `NextResponse`, `config.matcher`) однакові.

## Хід роботи

### Крок 1. Змінні середовища

Створіть у корені проєкту файл `.env.local` (він уже є в `.gitignore` шаблону create-next-app):

```bash title=".env.local"
# Пароль адміністратора (придумайте свій, 20+ символів)
ADMIN_PASSWORD=devnotes-super-secret-2026

# Необов'язково: персональний токен GitHub (тільки читання публічних даних)
GITHUB_TOKEN=
```

Змінні **без** префікса `NEXT_PUBLIC_` доступні лише на сервері: у серверних компонентах, Server Actions, route handlers і middleware. У клієнтський бандл вони не потрапляють. Після зміни `.env.local` перезапустіть `npm run dev`.

Модуль `src/lib/api.ts` уже починається з `import 'server-only'` (практична 6), тому всі функції, які ми додамо в нього, гарантовано не потраплять у клієнтський бандл.

### Крок 2. Схеми zod для API

Параметри рядка запиту завжди приходять **рядками** (`"10"`, а не `10`), а тіло POST — довільним JSON від невідомого клієнта. Тому все, що приходить ззовні, перевіряємо. Додайте нові схеми в кінець файлу зі схемою коментаря (практична 10) — імпорт `z` там уже є:

```ts title="src/lib/schemas.ts (додати)"
// Параметри GET /api/posts?q=&tag=&limit=&skip=
export const postsQuerySchema = z.object({
  q: z.string().trim().max(100).optional(),
  tag: z
    .string()
    .trim()
    .regex(/^[a-z-]+$/, 'Тег може містити лише малі латинські літери і дефіс')
    .optional(),
  limit: z.coerce.number().int().min(1).max(50).default(10),
  skip: z.coerce.number().int().min(0).default(0),
});

// Тіло POST /api/posts
export const newPostSchema = z.object({
  title: z.string().trim().min(5, 'Заголовок — щонайменше 5 символів').max(120),
  body: z.string().trim().min(20, 'Текст — щонайменше 20 символів').max(5000),
  tags: z.array(z.string().trim().min(1)).max(5).default([]),
  userId: z.number().int().positive().default(1),
});

export type PostsQuery = z.infer<typeof postsQuerySchema>;
export type NewPost = z.infer<typeof newPostSchema>;
```

- `z.coerce.number()` перетворює рядок `"10"` на число перед перевіркою;
- `.default(10)` підставляє значення, якщо параметр відсутній;
- `z.infer` автоматично виводить TypeScript-тип зі схеми — не треба описувати тип двічі.

### Крок 3. GET /api/posts з фільтрами

DummyJSON має три різні адреси для списку постів: `/posts`, `/posts/search?q=` і `/posts/tag/{tag}`. Наш обробник приховає цю різницю від клієнта: він приймає один уніфікований запит і сам вирішує, куди звернутися. Заодно він «зменшує» відповідь — віддає лише потрібні поля.

Спершу додайте в `src/lib/api.ts` функцію, яку використовуватимуть і route handler, і (за бажанням) сторінки:

```ts title="src/lib/api.ts (додати)"
import type { PostsQuery } from './schemas'; // імпорти — вгору файлу

export async function findPosts({ q, tag, limit, skip }: PostsQuery): Promise<PostsResponse> {
  const params = new URLSearchParams({ limit: String(limit), skip: String(skip) });

  let path = '/posts';
  if (q) {
    path = '/posts/search';
    params.set('q', q);
  } else if (tag) {
    path = `/posts/tag/${encodeURIComponent(tag)}`;
  }

  // apiFetch з практичної 8: адреса API, кешування, перевірка статусу
  const data = await apiFetch<PostsResponse>(`${path}?${params}`, {
    revalidate: 60,
    tags: ['posts'],
  });
  return data ?? { posts: [], total: 0, skip, limit };
}

/** Пост або null — для API, де замість сторінки 404 потрібен JSON */
export async function findPostById(id: number) {
  return apiFetch<Post>(`/posts/${id}`, { tags: ['posts', `post-${id}`] });
}

/** Створення поста в DummyJSON (за зразком createComment) */
export async function createPost(input: NewPost): Promise<Post> {
  const res = await fetch(`${API_URL}/posts/add`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  });
  if (!res.ok) throw new Error(`DummyJSON відповів статусом ${res.status}`);
  return res.json();
}
```

Імпортуйте також тип `NewPost` з `./schemas`. Функція `getPost` з практичної 8 повертає `null`, а сторінка поста сама викликає `notFound()`. Route handler має повертати JSON з кодом 404, тому для API потрібна окрема `findPostById`. А для сторінок і метаданих (практична 14) додайте поруч зручну обгортку, яка одразу показує сторінку 404:

```ts title="src/lib/api.ts"
import { notFound } from 'next/navigation';

/** Пост для сторінок: якщо його немає — одразу not-found.tsx */
export async function getPostById(id: number) {
  const post = await getPost(id);
  if (!post) notFound();
  return post;
}
```

Тепер сам обробник:

```ts title="src/app/api/posts/route.ts"
import { NextResponse, type NextRequest } from 'next/server';
import { z } from 'zod';
import { findPosts } from '@/lib/api';
import { postsQuerySchema } from '@/lib/schemas';

export async function GET(request: NextRequest) {
  // URLSearchParams → звичайний об'єкт { q: '...', limit: '5' }
  const raw = Object.fromEntries(request.nextUrl.searchParams);
  const parsed = postsQuerySchema.safeParse(raw);

  if (!parsed.success) {
    return NextResponse.json(
      { error: 'Некоректні параметри', details: z.flattenError(parsed.error).fieldErrors },
      { status: 400 },
    );
  }

  try {
    const data = await findPosts(parsed.data);

    // Віддаємо лише те, що потрібно клієнту
    const posts = data.posts.map(({ id, title, tags, reactions, views }) => ({
      id,
      title,
      tags,
      likes: reactions.likes,
      views,
    }));

    return NextResponse.json(
      { posts, total: data.total, skip: data.skip, limit: data.limit },
      { headers: { 'Cache-Control': 'public, max-age=30' } },
    );
  } catch (error) {
    console.error('[GET /api/posts]', error);
    return NextResponse.json({ error: 'Зовнішній API недоступний' }, { status: 502 });
  }
}
```

Розберемо ключові рішення:

- `request.nextUrl.searchParams` — `NextRequest` уже містить розібраний URL;
- `safeParse` не кидає виняток, а повертає `{ success, data | error }`; `z.flattenError(...).fieldErrors` дає помилки у вигляді `{ limit: ['...'] }` (API zod 4);
- `400` — помилка клієнта, `502` (Bad Gateway) — ми працюємо, але «сервер за нами» відповів помилкою;
- `Cache-Control` дозволяє браузеру повторно використати відповідь 30 с.

Відкрийте `http://localhost:3000/api/posts?limit=3` у браузері, а потім перевірте різні варіанти з термінала (`-i` показує статус і заголовки відповіді):

:::tip[Windows PowerShell]
У PowerShell `curl` може бути псевдонімом `Invoke-WebRequest`. Пишіть `curl.exe` замість `curl` — тоді всі приклади працюватимуть без змін.
:::

```bash
curl "http://localhost:3000/api/posts?limit=3"
curl "http://localhost:3000/api/posts?q=love&limit=2"
curl "http://localhost:3000/api/posts?tag=history&limit=2&skip=2"
curl -i "http://localhost:3000/api/posts?limit=500"
curl -i "http://localhost:3000/api/posts?tag=Hello%20World"
```

Останні два запити мають повернути `400` з описом помилок:

```json
{ "error": "Некоректні параметри", "details": { "limit": ["Too big: expected number to be <=50"] } }
```

:::caution[Пошук і тег одночасно]
DummyJSON не фільтрує одночасно за текстом і тегом, тому наш обробник у такому разі використовує лише `q` (задокументуйте це коментарем над `findPosts`). Комбінований фільтр — самостійне завдання 3.
:::

### Крок 4. POST /api/posts з перевіркою доступу

Створювати пости може лише адміністратор. Спершу опишемо спільні для всього застосунку правила доступу:

```ts title="src/lib/auth.ts"
// Назва cookie сесії адміністратора (як у лекції 11)
export const SESSION_COOKIE = 'devnotes_session';

/** Чи збігається передане значення з паролем із .env.local */
export function isValidAdminSecret(value: string | undefined): boolean {
  const secret = process.env.ADMIN_PASSWORD;
  return Boolean(secret) && value === secret;
}
```

Функція навмисно «чиста»: вона не читає cookies сама, тому її можна викликати і з middleware, і з route handler, і з Server Action.

Додайте в `src/app/api/posts/route.ts` обробник `POST` (під функцією `GET`) та нові імпорти:

```ts title="src/app/api/posts/route.ts (додати)"
// Нові імпорти об'єднайте з наявними вгорі файлу
import { createPost } from '@/lib/api';
import { SESSION_COOKIE, isValidAdminSecret } from '@/lib/auth';
import { newPostSchema } from '@/lib/schemas';

export async function POST(request: NextRequest) {
  // 1. Авторизація
  if (!isValidAdminSecret(request.cookies.get(SESSION_COOKIE)?.value)) {
    return NextResponse.json({ error: 'Потрібен вхід адміністратора' }, { status: 401 });
  }

  // 2. Тіло запиту має бути JSON
  let json: unknown;
  try {
    json = await request.json();
  } catch {
    return NextResponse.json({ error: 'Тіло запиту має бути JSON' }, { status: 400 });
  }

  // 3. Валідація
  const parsed = newPostSchema.safeParse(json);
  if (!parsed.success) {
    return NextResponse.json(
      { error: 'Помилка валідації', details: z.flattenError(parsed.error).fieldErrors },
      { status: 422 },
    );
  }

  // 4. Передаємо дані в DummyJSON
  let created;
  try {
    created = await createPost(parsed.data);
  } catch {
    return NextResponse.json({ error: 'Не вдалося створити пост' }, { status: 502 });
  }

  return NextResponse.json(created, {
    status: 201,
    headers: { Location: `/posts/${created.id}` },
  });
}
```

Порядок перевірок — від найдешевшої до найдорожчої: спочатку доступ, потім формат, потім валідація, і лише після цього — запит до зовнішнього сервісу.

Коди відповіді: `201 Created` (заголовок `Location` вказує, де новий ресурс), `400` — тіло не JSON, `401 Unauthorized` — немає cookie сесії або вона неправильна, `422 Unprocessable Content` — JSON коректний, але дані не проходять правила, `502` — зовнішній API повернув помилку.

Надішліть запит із cookie, переданою вручну (підставте свій `ADMIN_PASSWORD`). Потім повторіть його без рядка `-H "Cookie: ..."` — має бути `401`:

```bash
curl -i -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -H "Cookie: devnotes_session=devnotes-super-secret-2026" \
  -d '{"title":"Мій перший пост","body":"Текст поста, довший за двадцять символів.","tags":["nextjs"]}'
```

```text
HTTP/1.1 201 Created
location: /posts/252
...
{"id":252,"title":"Мій перший пост","body":"Текст поста, ...","tags":["nextjs"],"userId":1}
```

Спробуйте також надіслати `{"title":"Ой"}` — отримаєте `422` з поясненнями для полів `title` і `body`.

:::note
DummyJSON — тестовий API: він повертає створений об'єкт з новим `id`, але **не зберігає** його. Запит `GET /posts/252` поверне 404. Для навчального проєкту цього достатньо: ми відпрацьовуємо протокол, а не базу даних.
:::

### Крок 5. Динамічний обробник GET /api/posts/[id]

Клієнту (наприклад, мобільному застосунку) часто потрібен пост разом з автором і коментарями. Замість трьох запитів з телефона він зробить один запит до нашого сервера, а сервер паралельно збере дані. Такий підхід називають **BFF** (Backend for Frontend).

```ts title="src/app/api/posts/[id]/route.ts"
import { NextResponse, type NextRequest } from 'next/server';
import { findPostById, getUser, getPostComments } from '@/lib/api';

type Context = { params: Promise<{ id: string }> };

export async function GET(request: NextRequest, { params }: Context) {
  const { id } = await params;

  if (!/^\d+$/.test(id)) {
    return NextResponse.json({ error: 'id має бути числом' }, { status: 400 });
  }

  const post = await findPostById(Number(id));
  if (!post) {
    return NextResponse.json({ error: `Пост ${id} не знайдено` }, { status: 404 });
  }

  // ?include=comments — додати коментарі (необов'язково)
  const withComments = request.nextUrl.searchParams.get('include') === 'comments';

  // Автор і коментарі не залежать один від одного → запитуємо паралельно
  const [author, comments] = await Promise.all([
    getUser(post.userId),
    withComments ? getPostComments(post.id) : Promise.resolve(null),
  ]);

  return NextResponse.json({
    ...post,
    author: author && {
      id: author.id,
      name: `${author.firstName} ${author.lastName}`,
      image: author.image,
    },
    ...(comments && { comments }),
  });
}
```


Перевірте:

```bash
curl "http://localhost:3000/api/posts/1"
curl "http://localhost:3000/api/posts/1?include=comments"
curl -i "http://localhost:3000/api/posts/99999"
curl -i "http://localhost:3000/api/posts/abc"
```

### Крок 6. Живий пошук: клієнт використовує наш API

Ось де route handler справді потрібен: клієнтський компонент у браузері не може викликати `findPosts` напряму (вона серверна), але може зробити `fetch('/api/posts?q=...')`. Створимо поле пошуку з підказками в шапці.

```tsx title="src/components/LiveSearch.tsx"
'use client';

import Link from 'next/link';
import { useEffect, useState } from 'react';
import styles from './LiveSearch.module.css';

type Hit = { id: number; title: string; likes: number };

export default function LiveSearch() {
  const [query, setQuery] = useState('');
  const [hits, setHits] = useState<Hit[]>([]);
  const [status, setStatus] = useState<'idle' | 'loading' | 'error'>('idle');

  useEffect(() => {
    const q = query.trim();
    if (q.length < 2) return; // короткий запит — список і так не показуємо

    const controller = new AbortController();

    // debounce: чекаємо 300 мс після останнього натискання клавіші
    const timer = setTimeout(async () => {
      setStatus('loading');
      try {
        const res = await fetch(`/api/posts?q=${encodeURIComponent(q)}&limit=5`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error(String(res.status));
        const data: { posts: Hit[] } = await res.json();
        setHits(data.posts);
        setStatus('idle');
      } catch (error) {
        if ((error as Error).name !== 'AbortError') setStatus('error');
      }
    }, 300);

    // Новий символ → скасовуємо таймер і незавершений запит
    return () => {
      clearTimeout(timer);
      controller.abort();
    };
  }, [query]);

  return (
    <div className={styles.root}>
      <input
        type="search"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Швидкий пошук…"
        aria-label="Швидкий пошук постів"
        className={styles.input}
      />

      {query.trim().length >= 2 && (
        <ul className={styles.list}>
          {status === 'loading' && <li className={styles.muted}>Шукаємо…</li>}
          {status === 'error' && <li className={styles.muted}>Помилка пошуку</li>}
          {status === 'idle' && hits.length === 0 && (
            <li className={styles.muted}>Нічого не знайдено</li>
          )}
          {hits.map((hit) => (
            <li key={hit.id}>
              <Link href={`/posts/${hit.id}`} onClick={() => setQuery('')}>
                {hit.title} <span className={styles.muted}>♥ {hit.likes}</span>
              </Link>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

Стилі — у CSS-модулі поруч, як і для інших компонентів проєкту (змінні кольорів — з `globals.css` практичної 2):

```css title="src/components/LiveSearch.module.css"
.root { position: relative; width: min(280px, 100%); }
.input { width: 100%; padding: 6px 10px; border: 1px solid var(--color-border); border-radius: 8px; font: inherit; }
.list {
  position: absolute; inset: calc(100% + 4px) 0 auto; z-index: 20;
  margin: 0; padding: 4px; list-style: none;
  border: 1px solid var(--color-border); border-radius: 8px;
  background: var(--color-surface); box-shadow: 0 8px 24px rgb(0 0 0 / 0.12);
}
.list a { display: block; padding: 6px 8px; border-radius: 6px; color: inherit; text-decoration: none; }
.list a:hover { background: var(--color-bg); }
.muted { padding: 6px 8px; color: var(--color-muted); font-size: 0.875em; }
```

Вставте `<LiveSearch />` у `Header` поруч із навігацією. `Header` залишається серверним компонентом — клієнтський острівець усередині нього цілком допустимий (патерн з практичної 6).

Відкрийте DevTools → **Network**, фільтр **Fetch/XHR**, і швидко надрукуйте `history`. Переконайтеся, що:

- запит іде лише після паузи, а не на кожну літеру;
- скасовані запити позначені як `(canceled)`;
- у відповіді лише поля `id`, `title`, `tags`, `likes`, `views`.

### Крок 7. Сторінки входу і адмін-панелі

Створимо простий вхід за паролем. Схема та сама, що в лекції 11, але дія повертає стан для `useActionState` (як у практичній 10), а не робить редирект з `?error=1`. Server Action записує **httpOnly**-cookie: JavaScript у браузері не може її прочитати, тож її не вкраде XSS-скрипт.

```ts title="src/app/login/actions.ts"
'use server';

import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';
import { SESSION_COOKIE, isValidAdminSecret } from '@/lib/auth';

export type LoginState = { error?: string };

export async function login(_prev: LoginState, formData: FormData): Promise<LoginState> {
  const password = String(formData.get('password') ?? '');
  const from = String(formData.get('from') ?? '/admin');

  if (!isValidAdminSecret(password)) {
    return { error: 'Невірний пароль' };
  }

  const cookieStore = await cookies();
  // Спрощення: у cookie кладемо сам секрет (див. примітку в кроці 8)
  cookieStore.set(SESSION_COOKIE, password, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    path: '/',
    maxAge: 60 * 60 * 8, // 8 годин
  });

  // Дозволяємо лише внутрішні адреси — захист від open redirect
  const safeFrom = from.startsWith('/') && !from.startsWith('//') ? from : '/admin';
  redirect(safeFrom);
}

export async function logout() {
  const cookieStore = await cookies();
  cookieStore.delete(SESSION_COOKIE);
  redirect('/');
}
```

Форма входу — клієнтський компонент з `useActionState`:

```tsx title="src/components/LoginForm.tsx"
'use client';

import { useActionState } from 'react';
import { login, type LoginState } from '@/app/login/actions';

export default function LoginForm({ from }: { from: string }) {
  const [state, formAction, pending] = useActionState<LoginState, FormData>(login, {});

  return (
    <form action={formAction} className="comment-form">
      <input type="hidden" name="from" value={from} />
      <label htmlFor="password">Пароль адміністратора</label>
      <input id="password" name="password" type="password" required autoComplete="current-password" />
      {state.error && <p className="comment-form__error">{state.error}</p>}
      <button type="submit" className="btn btn--primary" disabled={pending}>
        {pending ? 'Перевіряємо…' : 'Увійти'}
      </button>
    </form>
  );
}
```

```tsx title="src/app/login/page.tsx"
import LoginForm from '@/components/LoginForm';

type Props = { searchParams: Promise<{ from?: string }> };

export default async function LoginPage({ searchParams }: Props) {
  const { from = '/admin' } = await searchParams;

  return (
    <section className="page">
      <h1>Вхід для адміністратора</h1>
      <LoginForm from={from} />
    </section>
  );
}
```

Адмін-сторінка — серверний компонент, який напряму викликає функції з `lib/` (не власний API!):

```tsx title="src/app/admin/page.tsx"
import { findPosts } from '@/lib/api';
import NewPostForm from '@/components/NewPostForm';
import { logout } from '@/app/login/actions';

export default async function AdminPage() {
  const { total } = await findPosts({ limit: 1, skip: 0 });

  return (
    <section className="page">
      <h1>Адмін-панель</h1>
      <p>Усього постів у DummyJSON: {total}</p>

      <h2>Новий пост</h2>
      <NewPostForm />

      <form action={logout}>
        <button type="submit" className="btn btn--secondary">Вийти</button>
      </form>
    </section>
  );
}
```

Класи `comment-form`, `comment-form__error`, `btn` — глобальні стилі з практичних 2 і 10, тож нові форми виглядатимуть так само, як форма коментаря.

Форма нового поста надсилає JSON на `POST /api/posts`. Cookie браузер додає до запиту на той самий домен автоматично:

```tsx title="src/components/NewPostForm.tsx"
'use client';

import { useState, type FormEvent } from 'react';

type Result =
  | { kind: 'ok'; id: number }
  | { kind: 'error'; message: string; details?: Record<string, string[]> };

export default function NewPostForm() {
  const [result, setResult] = useState<Result | null>(null);
  const [pending, setPending] = useState(false);

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const form = new FormData(event.currentTarget);
    setPending(true);

    const res = await fetch('/api/posts', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        title: form.get('title'),
        body: form.get('body'),
        tags: String(form.get('tags') ?? '').split(',').map((t) => t.trim()).filter(Boolean),
      }),
    });
    const data = await res.json();
    setPending(false);

    setResult(
      res.ok
        ? { kind: 'ok', id: data.id }
        : { kind: 'error', message: data.error, details: data.details },
    );
  }

  return (
    <form onSubmit={handleSubmit} className="comment-form">
      <label htmlFor="title">Заголовок</label>
      <input id="title" name="title" required />

      <label htmlFor="body">Текст</label>
      <textarea id="body" name="body" rows={6} required />

      <label htmlFor="tags">Теги через кому</label>
      <input id="tags" name="tags" placeholder="nextjs, react" />

      <button type="submit" className="btn btn--primary" disabled={pending}>
        {pending ? 'Зберігаємо…' : 'Створити'}
      </button>

      {result?.kind === 'ok' && <p>Пост створено з id {result.id} (DummyJSON його не зберігає).</p>}
      {result?.kind === 'error' && (
        <p className="comment-form__error">
          {result.message}
          {result.details && `: ${Object.values(result.details).flat().join('; ')}`}
        </p>
      )}
    </form>
  );
}
```

:::note[Чому тут не Server Action?]
Для форми на власному сайті Server Action був би простішим. Ми свідомо використовуємо `fetch` до route handler, щоб побачити повний HTTP-цикл: заголовки, статуси, JSON-помилки. Той самий `POST /api/posts` може використовувати й інший клієнт — мобільний застосунок чи скрипт.
:::

Поки що `/admin` відкривається будь-кому (хоча POST без cookie й поверне 401). Закриємо сам розділ.

### Крок 8. Middleware: захист /admin

Створіть файл у теці `src/` — **поруч** з `app/`, а не всередині неї:

```ts title="src/middleware.ts"
import { NextResponse, type NextRequest } from 'next/server';
import { SESSION_COOKIE, isValidAdminSecret } from '@/lib/auth';

export function middleware(request: NextRequest) {
  const token = request.cookies.get(SESSION_COOKIE)?.value;

  if (!isValidAdminSecret(token)) {
    const loginUrl = new URL('/login', request.url);
    loginUrl.searchParams.set('from', request.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next(); // доступ дозволено — запит іде далі
}

// Middleware запускається лише для цих шляхів
export const config = { matcher: ['/admin/:path*'] };
```

:::caution[Next.js 16: proxy.ts]
Якщо `npm ls next` показує версію 16.x, назвіть файл `src/proxy.ts`, а функцію — `proxy`; решта коду не змінюється. Стара назва в Next.js 16 теж працює, але в терміналі з'явиться попередження про застарілість. Для перейменування є кодмод `npx @next/codemod@canary middleware-to-proxy .`.
:::

Перевірте сценарій повністю:

1. Відкрийте вікно в режимі інкогніто і перейдіть на `http://localhost:3000/admin` — вас перенаправить на `/login?from=%2Fadmin`.
2. Введіть неправильний пароль — побачите повідомлення про помилку.
3. Введіть правильний пароль — потрапите на `/admin`. У DevTools → **Application → Cookies** знайдіть `devnotes_session`: прапорець **HttpOnly** увімкнено.
4. Створіть пост через форму — отримаєте `id` 252.
5. Натисніть «Вийти» і знову спробуйте відкрити `/admin`.

:::danger[Middleware — не єдиний захист]
Middleware зручний для перенаправлень, але **не повинен бути єдиним місцем перевірки доступу**: matcher можна помилково налаштувати, а у 2025 році в Next.js знаходили вразливість, що дозволяла обійти middleware. Тому `POST /api/posts` (крок 4) **сам** перевіряє cookie. Правило: перевіряйте доступ якомога ближче до даних — у route handler, Server Action або функції доступу до даних.
:::

Наш вхід — спрощена навчальна схема: у cookie зберігається сам секрет, і cookie не можна відкликати окремо від зміни пароля. На відміну від прикладу з лекції 11, ми перевіряємо **значення** cookie, а не лише її наявність, — інакше будь-хто міг би створити `devnotes_session=123` у DevTools. У реальних проєктах використовують сесії з підписаними cookie та бібліотеки автентифікації (Auth.js, Better Auth, Clerk тощо).

### Крок 9. Сторонній API з секретом: GitHub

Додамо на сторінку `/about` блок «Технології проєкту» з кількістю зірок репозиторіїв на GitHub. GitHub REST API працює і без токена (60 запитів на годину з однієї IP-адреси), а з токеном — 5000 на годину. Токен — секрет, тому запит робимо лише на сервері.

```ts title="src/lib/github.ts"
import 'server-only';

export type RepoInfo = {
  fullName: string;
  description: string | null;
  stars: number;
  url: string;
};

export async function getRepo(fullName: string): Promise<RepoInfo | null> {
  const headers: Record<string, string> = {
    Accept: 'application/vnd.github+json',
    'X-GitHub-Api-Version': '2022-11-28',
  };
  if (process.env.GITHUB_TOKEN) {
    headers.Authorization = `Bearer ${process.env.GITHUB_TOKEN}`;
  }

  try {
    const res = await fetch(`https://api.github.com/repos/${fullName}`, {
      headers,
      next: { revalidate: 3600 }, // зірки рахуємо раз на годину — і ліміт не вичерпаємо
    });
    if (!res.ok) return null;
    const data = await res.json();
    return { fullName: data.full_name, description: data.description, stars: data.stargazers_count, url: data.html_url };
  } catch {
    return null; // недоступність стороннього сервісу не повинна ламати сторінку
  }
}
```

Компонент для сторінки «Про проєкт»:

```tsx title="src/components/TechStack.tsx"
import { getRepo } from '@/lib/github';

const REPOS = ['vercel/next.js', 'facebook/react', 'colinhacks/zod'];
const formatter = new Intl.NumberFormat('uk-UA');

export default async function TechStack() {
  const repos = await Promise.all(REPOS.map(getRepo));

  return (
    <ul className="tech-stack">
      {REPOS.map((name, i) => {
        const repo = repos[i];
        return (
          <li key={name}>
            <a href={`https://github.com/${name}`} target="_blank" rel="noreferrer">
              {name}
            </a>
            {repo ? ` — ★ ${formatter.format(repo.stars)}` : ' — дані тимчасово недоступні'}
          </li>
        );
      })}
    </ul>
  );
}
```

Додайте в `src/app/about/page.tsx` розділ:

```tsx title="src/app/about/page.tsx (фрагмент)"
<h2>Технології проєкту</h2>
<TechStack />
```

Перевірте, що токен не «витік»: у DevTools → Network на сторінці `/about` немає жодного запиту до `api.github.com`, а пошук (Ctrl+Shift+F у Sources) за початком токена нічого не знаходить. Усе відбувається на сервері.

:::tip[Як отримати токен GitHub]
GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens**. Для публічних репозиторіїв дозволи не потрібні. Токен вставте в `.env.local` і нікому не показуйте. Без токена все працює, лише з меншим лімітом.
:::

### Крок 10. Перевірка та коміт

```bash
npm run lint
npm run build
```

У виводі `next build` знайдіть нові маршрути: `/api/posts`, `/api/posts/[id]` позначені як динамічні (`ƒ`), а також з'явився рядок про `Middleware` (або `Proxy` у Next.js 16). Виправте помилки типів, якщо є, і зробіть коміт:

```bash
git add .
git commit -m "P12: route handlers, admin middleware, live search, GitHub API"
```

**Результат роботи.** Нові файли: `src/app/api/posts/route.ts` (GET + POST), `src/app/api/posts/[id]/route.ts`, `src/app/login/{actions.ts,page.tsx}`, `src/app/admin/page.tsx`, `src/components/{LiveSearch,LoginForm,NewPostForm,TechStack}.tsx`, `src/lib/{auth,github}.ts`, `src/middleware.ts` (у Next.js 16 — `src/proxy.ts`); змінено `src/lib/api.ts` (`findPosts`, `findPostById`, `createPost`) і `src/lib/schemas.ts`.

## Завдання для самостійного виконання

1. ★ Додайте в `GET /api/posts` параметр `sortBy` (`title`, `views`, `id`) і `order` (`asc`, `desc`). DummyJSON підтримує їх нативно: `/posts?sortBy=title&order=asc`. Опишіть обидва параметри в `postsQuerySchema` через `z.enum`.
2. ★ Створіть `GET /api/tags`, який повертає список тегів з `https://dummyjson.com/posts/tag-list`. Оскільки теги майже не змінюються, зробіть обробник статичним: `export const dynamic = 'force-static'` і `export const revalidate = 86400`. Перевірте в `next build`, що маршрут позначено як статичний (`○`).
3. ★★ Реалізуйте одночасну фільтрацію за `q` і `tag`: запитуйте пошук у DummyJSON, а потім фільтруйте результат за тегом на своєму сервері. Подумайте, чому при цьому `total` у відповіді стане неточним, і як це задокументувати.
4. ★★ Додайте в `src/middleware.ts` обробку маршрутів `/api/admin/:path*`: для них замість редиректу повертайте JSON `{ error: 'Unauthorized' }` зі статусом 401 (`NextResponse.json(...)`). Створіть `GET /api/admin/stats` (загальна кількість постів, коментарів і користувачів — три паралельні запити до DummyJSON з `limit=1`).
5. ★★★ Реалізуйте простий ліміт запитів (rate limit) для `POST /api/posts`: не більше 5 запитів за хвилину з однієї IP-адреси (заголовок `x-forwarded-for`). Зберігайте лічильники в `Map` у пам'яті модуля і повертайте `429 Too Many Requests` із заголовком `Retry-After`. Поясніть, чому на Vercel таке рішення ненадійне (кілька серверних інстансів) і що використовують натомість.

## Контрольні питання

1. Що таке Route Handler? Де лежить файл і як називаються експортовані функції?
2. Чому `route.ts` і `page.tsx` не можуть бути в одній теці?
3. Чи кешуються `GET`-обробники в Next.js 15+ за замовчуванням? Як зробити обробник статичним?
4. Як отримати параметри рядка запиту і параметр динамічного сегмента `[id]` у route handler?
5. Чому серверний компонент не повинен викликати `fetch('/api/posts')` власного застосунку? Як правильно повторно використати логіку?
6. Навіщо валідувати параметри запиту через zod, якщо TypeScript і так перевіряє типи?
7. Які HTTP-статуси ви повертали в цій роботі і в яких ситуаціях?
8. Що таке BFF? Які переваги дає агрегація кількох запитів на сервері?
9. Для чого потрібен `AbortController` у живому пошуку?
10. Де розміщується файл middleware у проєкті з текою `src/`? Що робить `config.matcher`?
11. Чому middleware не можна вважати єдиним захистом? Де ще ви перевіряєте доступ?
12. Як гарантувати, що секретний токен стороннього API не потрапить у браузер?

## Домашнє завдання

1. Завершіть кроки 1–10, переконайтеся, що `npm run build` проходить без помилок.
2. Виконайте самостійні завдання 1, 2 і щонайменше одне завдання ★★.
3. Створіть у корені проєкту файл `API.md` з документацією вашого API: для кожного маршруту — метод, адреса, параметри, приклад відповіді і можливі коди помилок.
4. Підготуйтеся до лекції 13: подивіться, що показує вкладка **Elements → head** на сторінці `/posts/1` (який там `<title>`, чи є `<meta name="description">`). Запишіть, чого, на вашу думку, не вистачає для пошукових систем і соцмереж.

## Що здати

- Посилання на репозиторій з комітом «P12: …» (без `.env.local`!).
- Скриншоти виконання `curl` для: успішного `GET /api/posts?q=...`, `400` при `limit=500`, `401` і `201` для `POST /api/posts`, `404` для `/api/posts/99999`.
- Скриншот живого пошуку з відкритою вкладкою Network (видно скасовані запити).
- Скриншот редиректу з `/admin` на `/login` в режимі інкогніто та cookie `devnotes_session` з позначкою HttpOnly.
- Файл `API.md` і відповіді на контрольні питання.
