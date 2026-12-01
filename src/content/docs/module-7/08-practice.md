---
title: "Завантаження даних і кешування"
description: "Переводимо DevNotes зі статичних даних на DummyJSON: пишемо серверні функції запитів з revalidate і тегами, генеруємо сторінки постів через generateStaticParams, робимо пошук через searchParams і next/form, пагінацію, паралельне завантаження автора і потокову передачу коментарів через Suspense, а потім перевіряємо статичні й динамічні маршрути в production-збірці."
type: practice
pair: 8
topic: 119
---

## Мета роботи

- Замінити статичні дані DevNotes на запити до DummyJSON у серверних компонентах.
- Написати типізовані серверні функції запитів з перевіркою `res.ok`, `next: { revalidate }` і тегами.
- Згенерувати сторінки постів під час збирання через `generateStaticParams` і налаштувати ISR.
- Реалізувати пошук через `searchParams` і компонент `Form` з `next/form`, а також пагінацію посиланнями.
- Завантажувати автора поста і коментарі, уникаючи водоспаду запитів; винести коментарі в `Suspense` зі скелетоном.
- Перевірити обробку 404 і помилок API.
- Проаналізувати вивід `next build`: статичні, SSG- і динамічні маршрути; побачити ISR у дії.

## Що потрібно

| Що | Навіщо |
|---|---|
| Проєкт `devnotes` після практичної 6 | Стартовий стан (див. нижче) |
| Node.js LTS, VS Code | Розробка, `npm run build`, `npm start` |
| Доступ до `https://dummyjson.com` | Джерело даних |
| Документація | [nextjs.org: Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data), [Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating), [generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params), [DummyJSON Posts](https://dummyjson.com/docs/posts) |

### Стартовий стан проєкту (після практичної 6)

```text
devnotes/src/
├── app/
│   ├── layout.tsx              ← Header (з ThemeToggle), Footer, скрипт теми
│   ├── page.tsx                ← async, останні пости через PostList
│   ├── about/page.tsx, not-found.tsx
│   └── posts/
│       ├── layout.tsx          ← бічна панель тегів (поки читає @/data/posts)
│       ├── page.tsx            ← async, getPosts() + PostList
│       ├── loading.tsx, error.tsx
│       └── [id]/
│           ├── page.tsx        ← async, getPost(), LikeButton, Collapsible + RelatedPosts
│           └── not-found.tsx, page.module.css
├── components/
│   ├── Collapsible, LikeButton, NavLink, ThemeToggle          ← 'use client'
│   └── Header, Footer, PostCard, PostList, RelatedPosts       ← серверні
├── data/posts.ts               ← статичний масив (сьогодні перестане бути потрібним)
└── lib/
    ├── api.ts                  ← import 'server-only'; getPosts, getPost, getRelatedPosts
    └── types.ts                ← Reactions, Post, PostsResponse
```

Сьогодні змінюємо переважно `lib/api.ts` і сторінки. Компоненти `PostCard`, `PostList`, `LikeButton` лишаються без змін — у цьому й був сенс винесення доступу до даних в окремий модуль.

## Короткі теоретичні відомості

### Ендпоінти DummyJSON, які знадобляться

| Запит | Що повертає |
|---|---|
| `GET /posts?limit=9&skip=0` | `{ posts: Post[], total, skip, limit }` |
| `GET /posts?limit=30&select=id` | Лише `id` перших 30 постів |
| `GET /posts?sortBy=id&order=desc&limit=3` | Три пости з найбільшими id |
| `GET /posts/search?q=love&limit=9&skip=0` | Те саме, що список, але з фільтром за текстом |
| `GET /posts/{id}` | `Post`; 404, якщо поста немає |
| `GET /posts/tag/{tag}?limit=9&skip=0` | Пости з тегом (та сама форма, що список) |
| `GET /posts/tag-list` | Масив назв усіх тегів |
| `GET /posts/{id}/comments` | `{ comments: Comment[], total, skip, limit }` |
| `GET /users/{id}` | Користувач (багато полів; нам потрібні ім'я, логін, фото) |

### Яка стратегія для якої сторінки

| Сторінка | Від чого залежить | Рендеринг | Чому |
|---|---|---|---|
| `/` | Нічого | Статичний + ISR (1 год) | Однакова для всіх, змінюється рідко |
| `/posts` | `searchParams` (`q`, `page`) | Динамічний | Варіантів параметрів безліч |
| `/posts/[id]` | `params.id` | SSG (`generateStaticParams`) + ISR | Пости читають часто, змінюються рідко |
| Коментарі на сторінці поста | `id` | У складі сторінки, за `Suspense` | Повільна незалежна частина |

## Хід роботи

### Крок 1. Знайомство з API

Відкрийте в браузері (або виконайте в терміналі) і роздивіться відповіді:

```bash
curl "https://dummyjson.com/posts?limit=2"
curl "https://dummyjson.com/posts/1/comments?limit=2"
curl "https://dummyjson.com/users/121?select=firstName,lastName,username,image"
curl -i "https://dummyjson.com/posts/99999"
```

Фрагмент відповіді коментарів (скорочено):

```json
{
  "comments": [
    { "id": 1, "body": "This is some awesome thinking!", "postId": 1, "likes": 3,
      "user": { "id": 105, "username": "emmac", "fullName": "Emma Wilson" } }
  ],
  "total": 3, "skip": 0, "limit": 2
}
```

Останній запит поверне статус `404 Not Found` з повідомленням у JSON. Саме цей випадок ми перетворимо на сторінку 404.

### Крок 2. Типи відповідей API

Типи `Reactions`, `Post` і `PostsResponse` уже є з практичної 2. Додайте в кінець `src/lib/types.ts` типи коментарів і користувача:

```ts title="src/lib/types.ts (додати)"
export interface CommentUser {
  id: number;
  username: string;
  fullName: string;
}

export interface Comment {
  id: number;
  body: string;
  postId: number;
  likes: number;
  user: CommentUser;
}

export interface CommentsResponse {
  comments: Comment[];
  total: number;
  skip: number;
  limit: number;
}

/** Лише ті поля користувача, які ми запитуємо через select */
export interface User {
  id: number;
  firstName: string;
  lastName: string;
  username: string;
  image: string;
}
```

### Крок 3. Журнал запитів у терміналі

Щоб бачити, які запити виконує сервер і чи беруться вони з кешу, увімкніть журналювання `fetch`:

```ts title="next.config.ts"
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  logging: {
    fetches: {
      fullUrl: true,
    },
  },
};

export default nextConfig;
```

Перезапустіть `npm run dev` (зміни конфігурації підхоплюються лише після перезапуску). Тепер під час рендеру в терміналі з'являтимуться рядки з адресою запиту, часом виконання і позначкою кешу (`cache hit` / `cache skip` / `cache miss` тощо).

### Крок 4. Серверні функції запитів

Повністю замініть вміст `src/lib/api.ts`:

```ts title="src/lib/api.ts"
import 'server-only';

import type { CommentsResponse, Post, PostsResponse, User } from '@/lib/types';

export const API_URL = 'https://dummyjson.com';
export const PAGE_SIZE = 9;

const HOUR = 60 * 60; // секунди

type FetchOptions = { revalidate?: number | false; tags?: string[] };

/**
 * Обгортка над fetch: адреса API, кешування, перевірка статусу.
 * Повертає null для 404, кидає помилку для інших невдалих відповідей.
 */
async function apiFetch<T>(path: string, { revalidate = HOUR, tags = [] }: FetchOptions = {}) {
  const res = await fetch(`${API_URL}${path}`, { next: { revalidate, tags } });

  if (res.status === 404) return null;
  if (!res.ok) throw new Error(`DummyJSON: ${res.status} ${res.statusText} (${path})`);

  return (await res.json()) as T;
}

const emptyList: PostsResponse = { posts: [], total: 0, skip: 0, limit: PAGE_SIZE };

type GetPostsParams = { page?: number; query?: string; tag?: string };

/** Сторінка списку: усі пости, результати пошуку (query) або пости з тегом (tag). */
export async function getPosts({ page = 1, query = '', tag = '' }: GetPostsParams = {}) {
  const params = new URLSearchParams({
    limit: String(PAGE_SIZE),
    skip: String((page - 1) * PAGE_SIZE),
  });
  const q = query.trim();
  if (q) params.set('q', q);

  const path = q
    ? `/posts/search?${params}`
    : tag
      ? `/posts/tag/${encodeURIComponent(tag)}?${params}`
      : `/posts?${params}`;
  return (await apiFetch<PostsResponse>(path, { tags: ['posts'] })) ?? emptyList;
}

/** Назви всіх тегів — змінюються рідко. */
export async function getTags() {
  return (await apiFetch<string[]>('/posts/tag-list', { revalidate: 24 * HOUR })) ?? [];
}

/** Найновіші пости для головної сторінки. */
export async function getLatestPosts(limit = 3) {
  const data = await apiFetch<PostsResponse>(`/posts?sortBy=id&order=desc&limit=${limit}`, {
    tags: ['posts'],
  });
  return data?.posts ?? [];
}

/** id постів, які згенеруємо під час збирання. */
export async function getPopularPostIds(limit = 30) {
  const data = await apiFetch<{ posts: { id: number }[] }>(`/posts?limit=${limit}&select=id`);
  return data?.posts.map((p) => p.id) ?? [];
}

/** Один пост або null, якщо його немає (або id некоректний). */
export async function getPost(id: number | string): Promise<Post | null> {
  const num = Number(id);
  if (!Number.isInteger(num) || num <= 0) return null;
  return apiFetch<Post>(`/posts/${num}`, { tags: ['posts', `post-${num}`] });
}

/** Автор поста: лише потрібні поля. */
export async function getUser(userId: number) {
  return apiFetch<User>(`/users/${userId}?select=firstName,lastName,username,image`, {
    revalidate: 24 * HOUR,
    tags: [`user-${userId}`],
  });
}

/** Коментарі до поста — оновлюються частіше. */
export async function getPostComments(postId: number | string): Promise<CommentsResponse> {
  const data = await apiFetch<CommentsResponse>(`/posts/${postId}/comments`, {
    revalidate: 60,
    tags: [`comments-${postId}`],
  });
  return data ?? { comments: [], total: 0, skip: 0, limit: 0 };
}

/** Пости з першим тегом поточного, без нього самого. */
export async function getRelatedPosts(post: Post, limit = 3) {
  const [tag] = post.tags;
  if (!tag) return [];
  const data = await apiFetch<PostsResponse>(
    `/posts/tag/${encodeURIComponent(tag)}?limit=${limit + 1}`,
    { tags: ['posts'] },
  );
  return (data?.posts ?? []).filter((p) => p.id !== post.id).slice(0, limit);
}
```

Розберімо рішення:

- **`apiFetch`** зосереджує адресу API, кешування і обробку помилок. Сторінки не знають ні про `fetch`, ні про DummyJSON. `API_URL` експортуємо: він знадобиться для POST-запитів на практичних 10 і 12.
- **`revalidate`** за замовчуванням — година; для коментарів — хвилина (їх додаватимуть на практичній 10), для авторів — доба.
- **Теги** (`posts`, `post-1`, `comments-1`) знадобляться на практичній 10, коли після додавання коментаря ми скидатимемо кеш.
- **`getPost` повертає `null`**, а не показує 404 сам: рішення, що робити з відсутнім постом, приймає викликач. Сторінка викличе `notFound()`, а Route Handler на практичній 12 поверне JSON зі статусом 404.
- **`?select=`** зменшує обсяг відповіді: об'єкт користувача DummyJSON містить десятки полів, а нам потрібні п'ять.

Статичний масив `src/data/posts.ts` ще читає бічна панель у `posts/layout.tsx` — переведемо її на API на кроці 9 і тоді видалимо файл.

### Крок 5. Головна сторінка

На головній замініть `(await getPosts()).slice(0, 3)` з практичної 6 на `await getLatestPosts(3)` (імпорт з `@/lib/api`) і додайте експорт `export const revalidate = 3600;`. Головна не використовує динамічних API, тому буде статичною й оновлюватиметься раз на годину.

### Крок 6. Пошук: компонент SearchForm

Пошуковий запит зберігатимемо **в адресі** (`/posts?q=love`): таким посиланням можна поділитися, воно працює з кнопками «Назад»/«Вперед» і доступне серверній сторінці через `searchParams`.

Для форми використаємо компонент `Form` з `next/form`. Це звичайна HTML-форма з методом `GET`, але при відправленні Next.js виконує **клієнтський перехід** на `/posts?q=...` (без перезавантаження сторінки) і заздалегідь підвантажує layout і `loading.tsx` цільового маршруту. Без JavaScript форма працює як звичайна.

```tsx title="src/components/SearchForm.tsx"
import Form from 'next/form';
import styles from './SearchForm.module.css';

export default function SearchForm({ defaultQuery = '' }: { defaultQuery?: string }) {
  return (
    <Form action="/posts" className={styles.form} role="search">
      <input
        name="q"
        aria-label="Пошук постів"
        type="search"
        defaultValue={defaultQuery}
        placeholder="Пошук: love, history, magic…"
        className={styles.input}
      />
      <button type="submit" className="btn btn--primary">Знайти</button>
    </Form>
  );
}
```

```css title="src/components/SearchForm.module.css"
.form {
  display: flex;
  gap: 8px;
  margin: 16px 0 24px;
}

.input {
  flex: 1;
  min-width: 0;
  padding: 10px 14px;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  background-color: var(--color-surface);
  color: var(--color-text);
  font: inherit;
}
```

`SearchForm` — серверний компонент: стану в ньому немає, а `Form` з `next/form` сам є клієнтським компонентом. Атрибут `name="q"` визначає назву параметра в адресі.

### Крок 7. Пагінація

```tsx title="src/components/Pagination.tsx"
import Link from 'next/link';
import styles from './Pagination.module.css';

type PaginationProps = {
  page: number;
  totalPages: number;
  /** Інші параметри адреси, які треба зберегти: q, tag */
  filters?: Record<string, string>;
};

function pageHref(page: number, filters: Record<string, string> = {}) {
  const params = new URLSearchParams(filters);
  if (page > 1) params.set('page', String(page));
  const search = params.toString();
  return search ? `/posts?${search}` : '/posts';
}

export default function Pagination({ page, totalPages, filters }: PaginationProps) {
  if (totalPages <= 1) return null;

  return (
    <nav className={styles.pagination} aria-label="Сторінки списку">
      {page > 1 && (
        <Link href={pageHref(page - 1, filters)} className="btn btn--secondary" rel="prev">
          ← Попередня
        </Link>
      )}
      <span className={styles.info}>Сторінка {page} з {totalPages}</span>
      {page < totalPages && (
        <Link href={pageHref(page + 1, filters)} className="btn btn--secondary" rel="next">
          Наступна →
        </Link>
      )}
    </nav>
  );
}
```

```css title="src/components/Pagination.module.css"
.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin: 32px 0;
}

.info {
  color: var(--color-muted);
}
```

Пагінація зроблена **посиланнями**, а не кнопками зі станом: кожна сторінка списку має власну адресу, її може проіндексувати пошукова система, а компонент лишається серверним. Перша сторінка має адресу `/posts` без `?page=1`, щоб не було двох адрес з однаковим вмістом.

### Крок 8. Сторінка списку з searchParams

```tsx title="src/app/posts/page.tsx"
import type { Metadata } from 'next';
import Pagination from '@/components/Pagination';
import PostList from '@/components/PostList';
import SearchForm from '@/components/SearchForm';
import { getPosts, PAGE_SIZE } from '@/lib/api';

export const metadata: Metadata = { title: 'Усі пости' };

type PostsPageProps = {
  searchParams: Promise<{ q?: string; tag?: string; page?: string }>;
};

export default async function PostsPage({ searchParams }: PostsPageProps) {
  const { q = '', tag = '', page: pageParam = '1' } = await searchParams;

  // Захист від ?page=abc, ?page=-5 тощо
  const page = Math.max(1, Number.parseInt(pageParam, 10) || 1);
  const query = q.trim();

  const { posts, total } = await getPosts({ page, query, tag });
  const totalPages = Math.ceil(total / PAGE_SIZE);

  // Параметри, які пагінація має зберегти в посиланнях
  const filters: Record<string, string> = query ? { q: query } : tag ? { tag } : {};
  const heading = query ? `Пошук: «${query}»` : tag ? `Тег #${tag}` : 'Усі пости';

  return (
    <section>
      <h1>{heading}</h1>
      <SearchForm defaultQuery={query} />

      <p className="muted">
        Знайдено: {total}
        {totalPages > 1 && ` · сторінка ${page} з ${totalPages}`}
      </p>

      <PostList posts={posts} emptyText="Нічого не знайдено." />
      <Pagination page={page} totalPages={totalPages} filters={filters} />
    </section>
  );
}
```

Пошук має пріоритет над тегом: якщо в адресі є і `q`, і `tag`, показуємо результати пошуку.

:::note[Тип searchParams]
Строго кажучи, значення параметра може бути масивом: `?q=a&q=b` дасть `q: ['a', 'b']`. Для навчального проєкту ми спрощуємо тип до `string`. У production-коді параметри варто валідувати, наприклад бібліотекою zod (лекція 9).
:::

Перевірте:

1. `/posts` — 9 постів, «Знайдено: 251» (кількість може змінитися, якщо DummyJSON оновить дані), пагінація.
2. Натисніть «Наступна →» — адреса `/posts?page=2`, інші пости. У терміналі видно запит з `skip=9`.
3. Введіть у пошук `love` — адреса `/posts?q=love`, змінилися заголовок і кількість.
4. Пошук за рядком `qwertyzzz` — повідомлення «Нічого не знайдено.», пагінації немає.
5. Відкрийте `/posts?tag=history`, потім `?tag=history&page=2` — пагінація зберігає тег.
6. Відкрийте `/posts?page=abc` — показується перша сторінка, без помилки.

### Крок 9. Бічна панель тегів з API

Вкладений layout з практичної 4 рахував теги зі статичного масиву і обіцяв фільтр. Тепер теги беремо з API, а кожен тег стає посиланням на `/posts?tag=…`. Замініть функцію `countTags` і розмітку списку в `src/app/posts/layout.tsx` (стилі `layout.module.css` лишаються):

```tsx title="src/app/posts/layout.tsx"
import Link from 'next/link';
import { getTags } from '@/lib/api';
import styles from './layout.module.css';

export default async function PostsLayout({ children }: { children: React.ReactNode }) {
  const tags = (await getTags()).slice(0, 20);

  return (
    <div className={styles.layout}>
      <aside className={styles.sidebar}>
        <h2 className={styles.sidebarTitle}>Теги</h2>
        <ul className={styles.tags}>
          {tags.map((tag) => (
            <li key={tag}>
              <Link href={`/posts?tag=${encodeURIComponent(tag)}`}>#{tag}</Link>
            </li>
          ))}
        </ul>
      </aside>

      <div className={styles.content}>{children}</div>
    </div>
  );
}
```

Layout не читає `searchParams` (layout їх і не отримує), тому не робить маршрути розділу динамічними: список тегів кешується на добу і вбудовується в статичні сторінки постів.

Тепер `src/data/posts.ts` ніде не використовується — видаліть його і перевірте пошуком (`Ctrl+Shift+F`), що імпортів `@/data/posts` не лишилося.


### Крок 10. Сторінка поста: generateStaticParams і ISR

Оновіть `src/app/posts/[id]/page.tsx`. Поки що без коментарів — їх додамо на кроці 12:

```tsx title="src/app/posts/[id]/page.tsx"
import Link from 'next/link';
import { notFound } from 'next/navigation';
import AuthorCard from '@/components/AuthorCard';
import Collapsible from '@/components/Collapsible';
import LikeButton from '@/components/LikeButton';
import RelatedPosts from '@/components/RelatedPosts';
import { getPopularPostIds, getPost, getUser } from '@/lib/api';
import styles from './page.module.css';

// ISR: сторінка оновлюється не частіше ніж раз на годину
export const revalidate = 3600;
// Пости поза списком generateStaticParams генеруються при першому запиті
export const dynamicParams = true;

export async function generateStaticParams() {
  const ids = await getPopularPostIds(30);
  return ids.map((id) => ({ id: String(id) }));
}

type PostPageProps = {
  params: Promise<{ id: string }>;
};

export default async function PostPage({ params }: PostPageProps) {
  const { id } = await params;
  const post = await getPost(id);
  if (!post) notFound(); // далі TypeScript знає, що post — це Post

  // Автор залежить від post.userId, тому цей запит — після першого
  const author = await getUser(post.userId);

  return (
    <article className={styles.post}>
      <Link href="/posts" className={styles.back}>← До всіх постів</Link>
      <h1>{post.title}</h1>

      {author && <AuthorCard user={author} />}

      <div className={styles.meta}>
        <LikeButton postId={post.id} initialLikes={post.reactions.likes} />
        <span className="muted">👎 {post.reactions.dislikes}</span>
        <span className="muted">👁 {post.views} переглядів</span>
      </div>

      <p className={styles.body}>{post.body}</p>

      <ul className={styles.tags}>
        {post.tags.map((tag) => (
          <li key={tag}>#{tag}</li>
        ))}
      </ul>

      <Collapsible title="Схожі пости">
        <RelatedPosts post={post} />
      </Collapsible>

      <p className={styles.generated}>
        Сторінку згенеровано: {new Date().toLocaleTimeString('uk-UA')}
      </p>
    </article>
  );
}
```

Рядок «Сторінку згенеровано» — службовий: він покаже, коли сервер востаннє рендерив сторінку (знадобиться на кроці 16). Додайте для нього стиль:

```css title="src/app/posts/[id]/page.module.css (додати)"
.generated {
  margin-top: 40px;
  color: var(--color-muted);
  font-size: 0.8rem;
}
```

`RelatedPosts` з практичної 6 змінювати не потрібно: він викликає `getRelatedPosts(post)`, яка тепер звертається до `/posts/tag/{tag}`. Компонент і далі серверний і вкладений у клієнтський `Collapsible` через `children`.

### Крок 11. Компонент AuthorCard

```tsx title="src/components/AuthorCard.tsx"
import type { User } from '@/lib/types';
import styles from './AuthorCard.module.css';

export default function AuthorCard({ user }: { user: User }) {
  const fullName = `${user.firstName} ${user.lastName}`;

  return (
    <div className={styles.author}>
      {/* next/image підключимо на практичній 14 */}
      <img src={user.image} alt="" width={40} height={40} className={styles.avatar} />
      <div>
        <p className={styles.name}>{fullName}</p>
        <p className="muted">@{user.username}</p>
      </div>
    </div>
  );
}
```

```css title="src/components/AuthorCard.module.css"
.author { display: flex; align-items: center; gap: 12px; margin: 12px 0; }
.avatar { border-radius: 50%; background-color: var(--color-border); }
.name { margin: 0; font-weight: 600; }
```

`alt=""` — бо ім'я автора вже є текстом поруч; програма читання з екрана не повинна читати його двічі. ESLint з конфігурацією Next.js може попередити про `<img>` замість `next/image` — на цьому етапі це очікувано.

Відкрийте `/posts/1`: видно автора, пост, лайки, «Схожі пости». У терміналі — запити до `/posts/1` і `/users/...`.

### Крок 12. Коментарі через Suspense

Коментарі не потрібні для першого показу і не залежать від автора. Завантажимо їх в окремому асинхронному серверному компоненті й загорнемо в `Suspense`, щоб пост показувався, не чекаючи на коментарі.

```tsx title="src/components/Comments.tsx"
import { getPostComments } from '@/lib/api';
import styles from './Comments.module.css';

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export default async function Comments({ postId }: { postId: number }) {
  // Штучна затримка лише в режимі розробки, щоб побачити потокову передачу
  if (process.env.NODE_ENV === 'development') {
    await sleep(1500);
  }

  const { comments } = await getPostComments(postId);

  return (
    <section className={styles.comments} aria-labelledby="comments-title">
      <h2 id="comments-title">Коментарі ({comments.length})</h2>

      {comments.length === 0 ? (
        <p className="muted">Коментарів ще немає. Будьте першим!</p>
      ) : (
        <ul className={styles.list}>
          {comments.map((comment) => (
            <li key={comment.id} className={styles.item}>
              <p className={styles.user}>
                {comment.user.fullName} <span className="muted">@{comment.user.username}</span>
              </p>
              <p>{comment.body}</p>
              <p className="muted">♥ {comment.likes}</p>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}

export function CommentsSkeleton() {
  return (
    <section className={styles.comments} aria-busy="true" aria-label="Завантаження коментарів">
      <div className={`${styles.skeleton} ${styles.skeletonTitle}`} />
      {[1, 2, 3].map((n) => (
        <div key={n} className={`${styles.skeleton} ${styles.skeletonItem}`} />
      ))}
    </section>
  );
}
```

```css title="src/components/Comments.module.css"
.comments {
  margin-top: 40px;
}

.list {
  display: grid;
  gap: 12px;
  margin: 16px 0 0;
  padding: 0;
  list-style: none;
}

.item {
  padding: 14px 16px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  background-color: var(--color-surface);
}

.item p { margin: 4px 0; }
.user { font-weight: 600; }

/* Скелетон: сірі блоки розміром з майбутній вміст */
.skeleton { border-radius: 8px; background-color: var(--color-border); opacity: 0.6; }
.skeletonTitle { width: 180px; height: 28px; margin-bottom: 16px; }
.skeletonItem { height: 84px; margin-bottom: 12px; }
```

Підключіть коментарі на сторінці поста — після `Collapsible`, перед службовим рядком:

```tsx title="src/app/posts/[id]/page.tsx (зміни)"
import { Suspense } from 'react';
import Comments, { CommentsSkeleton } from '@/components/Comments';

// ...
      <Collapsible title="Схожі пости">
        <RelatedPosts post={post} />
      </Collapsible>

      <Suspense fallback={<CommentsSkeleton />}>
        <Comments postId={post.id} />
      </Suspense>
```

Оновіть `/posts/1`: пост з'являється одразу, на місці коментарів ~1,5 с «переливається» скелетон, потім з'являються коментарі. Сторінка не перезавантажується: сервер дописав HTML у ту саму відповідь.

### Крок 13. Водоспад чи ні?

Порядок запитів у терміналі для `/posts/1`: спочатку `/posts/1`, потім `/users/...` (потрібен `userId` з поста), далі паралельно `/posts/tag/...` (`RelatedPosts`) і `/posts/1/comments` (`Comments`).

- Пост → автор — **виправданий** послідовний ланцюжок: без поста не знаємо `userId`.
- Коментарі стартують лише тоді, коли сторінка повернула JSX, тобто **після** поста й автора. Зате сторінка не чекає на коментарі — для цього `Suspense`.

:::tip[Як запустити коментарі раніше]
Викличте `getPostComments(id)` без `await` на самому початку сторінки, ще до `getPost`. Однакові `fetch` в одному рендері мемоїзуються, тож `Comments` отримає вже запущений запит. А якби `userId` був відомий заздалегідь, пост і автора варто завантажити разом: `await Promise.all([getPost(id), getUser(userId)])`.
:::

### Крок 14. Помилки і 404

1. Відкрийте `/posts/99999`. DummyJSON повертає 404 → `apiFetch` повертає `null` → `getPost` повертає `null` → сторінка викликає `notFound()` → показується `posts/[id]/not-found.tsx` з практичної 4. У DevTools → Network статус документа — `404`.
2. Відкрийте `/posts/abc` — так само 404: `getPost` повертає `null` без запиту до API завдяки перевірці `Number.isInteger`.
3. Тимчасово змініть `API_URL` на `'https://dummyjson.com/broken'` і відкрийте `/posts`. API поверне помилку, `apiFetch` кине `Error`, і ви побачите `posts/error.tsx` з кнопкою «Спробувати ще». Поверніть правильну адресу і натисніть кнопку.

### Крок 15. Production-збірка: статичне, SSG і динамічне

Режим розробки рендерить усе на кожен запит, тому кешування перевіряють лише в production-збірці. Зупиніть dev-сервер і виконайте:

```bash
npm run build
```

Під час збирання Next.js звернеться до DummyJSON і згенерує 30 сторінок постів. Подивіться на таблицю маршрутів (вигляд може трохи відрізнятися залежно від версії):

```text
Route (app)                  Revalidate  Expire
┌ ○ /                                1h      1y
├ ○ /_not-found
├ ○ /about
├ ƒ /posts
└ ● /posts/[id]                      1h      1y
  ├ /posts/1                         1h      1y
  ├ /posts/2                         1h      1y
  ├ /posts/3                         1h      1y
  └ [+27 more paths]

○  (Static)   prerendered as static content
●  (SSG)      prerendered as static HTML (uses generateStaticParams)
ƒ  (Dynamic)  server-rendered on demand
```

Поясніть кожен рядок (у звіт):

| Маршрут | Позначка | Чому |
|---|---|---|
| `/` | ○ | Немає динамічних API, `revalidate = 3600` |
| `/about` | ○ | Статичний вміст |
| `/posts` | ƒ | Використовує `searchParams` |
| `/posts/[id]` | ● | `generateStaticParams` + ISR |

Запустіть production-сервер:

```bash
npm start
```

Перевірте поведінку:

1. Відкрийте `/posts/1` і кілька разів оновіть сторінку. Час «Сторінку згенеровано» **не змінюється** — це HTML, створений під час збирання. Коментарі показуються одразу, без скелетона: для заздалегідь згенерованої сторінки вони вже є в HTML.
2. Відкрийте `/posts/150` — цього поста немає серед 30 згенерованих. Перший запит рендерить сторінку на сервері (у терміналі видно запити до API), наступні оновлення віддають збережену версію (`dynamicParams = true`).
3. Відкрийте `/posts?q=love` і оновіть кілька разів — сторінка рендериться на кожен запит.

### Крок 16. ISR у дії

Щоб побачити регенерацію, не чекаючи години, тимчасово зменшіть інтервал на сторінці поста:

```tsx title="src/app/posts/[id]/page.tsx (тимчасово)"
export const revalidate = 20;
```

Виконайте `npm run build && npm start`, відкрийте `/posts/1` і запишіть час генерації. Далі:

1. Оновлюйте сторінку протягом 20 секунд — час не змінюється (кеш свіжий).
2. Зачекайте понад 20 секунд і оновіть — час **ще старий** (віддано застарілу версію, у фоні запущено регенерацію).
3. Оновіть ще раз — час новий.

Це і є stale-while-revalidate з лекції. Поверніть `revalidate = 3600`.

:::caution[Якщо щось не працює]
- **`npm run build` падає з помилкою мережі** — під час збирання потрібен доступ до DummyJSON. Перевірте інтернет або тимчасово зменшіть кількість постів у `getPopularPostIds`.
- **Значення `revalidate` ігнорується** — експорт має бути числовим літералом (`3600`), а не виразом (`60 * 60`), викликом функції чи змінною з іншого модуля: Next.js аналізує його під час збирання.
- **Зміни не видно після `npm start`** — production-сервер віддає результат останнього `npm run build`. Після змін коду збирайте проєкт заново.
- **TypeScript: `post` is possibly `null`** — перевірте, що сторінка викликає `notFound()` одразу після `getPost`, коли пост не знайдено, і що імпорт `notFound` — з `next/navigation`.
:::

### Крок 17. Коміт результату

```bash
git add .
git commit -m "P8: DummyJSON data, generateStaticParams + ISR, search, pagination, streaming comments"
```

**Результат роботи:** DevNotes отримує дані з DummyJSON у серверних компонентах; головна — статична з ISR, сторінки постів генеруються під час збирання й оновлюються раз на годину, список із пошуком і пагінацією рендериться на запит, коментарі передаються потоком за `Suspense`. Нові та змінені файли:

```text
next.config.ts                      ← logging.fetches
src/
├── app/
│   ├── page.tsx                    ← getLatestPosts, revalidate
│   └── posts/
│       ├── layout.tsx              ← теги з API, посилання ?tag=
│       ├── page.tsx                ← searchParams (q, tag, page), SearchForm, Pagination
│       └── [id]/page.tsx           ← generateStaticParams, revalidate, AuthorCard, Suspense
├── components/                     ← нові, кожен з .module.css:
│   └── AuthorCard, Comments (+ CommentsSkeleton), Pagination, SearchForm
├── data/posts.ts                   ← видалено
└── lib/
    ├── api.ts                      ← apiFetch, getPosts, getTags, getLatestPosts, getPopularPostIds,
    │                                  getPost, getUser, getPostComments, getRelatedPosts
    └── types.ts                    ← + CommentUser, Comment, CommentsResponse, User
```

## Завдання для самостійного виконання

1. ★ Зробіть теги в `PostCard` і на сторінці поста посиланнями на `/posts?tag=…`, як у бічній панелі.
2. ★ Покажіть під заголовком сторінки поста кількість коментарів (`total` з відповіді `/posts/{id}/comments`), не дублюючи запит: переконайтеся за журналом у терміналі, що запит до коментарів виконується один раз (мемоїзація).
3. ★★ Створіть `src/app/posts/[id]/loading.tsx` зі скелетоном сторінки поста (заголовок, рядок автора, кілька рядків тексту). Порівняйте, що відбувається при переході на пост із ним і без нього.
4. ★★ Додайте на сторінку списку сортування: випадний список «Найновіші / Найстаріші / За переглядами» (`sortBy=id|views`, `order=asc|desc` у DummyJSON). Параметри мають зберігатися в адресі й поєднуватися з пошуком і пагінацією.
5. ★★★ Підсвітіть активний тег у бічній панелі: винесіть посилання в клієнтський компонент `TagLink`, який читає поточний тег хуком `useSearchParams`. Поясніть, навіщо компонент із `useSearchParams` загортають у `Suspense` і що станеться зі статичними сторінками без нього.

## Контрольні питання

1. Навіщо обгортка `apiFetch`? Які задачі вона розв'язує?
2. Чому для коментарів `revalidate` менший, ніж для постів і авторів?
3. Чому `getPost` повертає `null`, а `notFound()` викликає сторінка? Чому після `if (!post) notFound()` TypeScript вважає `post` не `null`?
4. Чому пошуковий запит і номер сторінки зберігаються в адресі, а не в стані компонента?
5. Чим компонент `Form` з `next/form` відрізняється від звичайного `<form>`?
6. Чому маршрут `/posts` динамічний, а `/posts/[id]` — ні?
7. Що повертає `generateStaticParams` і що станеться з `/posts/150` при `dynamicParams = true`?
8. Чому запит автора виконується після запиту поста, а коментарі — незалежно? Що таке водоспад запитів?
9. Навіщо загортати `Comments` у `Suspense`? Чому в production для згенерованої сторінки скелетон коментарів не з'являється?
10. Поясніть за спостереженнями з кроку 16, як працює ISR.
11. Чому кешування перевіряють у `npm run build` + `npm start`, а не в `npm run dev`?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–17. `npm run build` має проходити без помилок, `npm run lint` — без попереджень, крім попередження про `<img>` в `AuthorCard`.
2. Виконайте обидва завдання ★ і щонайменше одне ★★.
3. Підготуйтеся до лекції 9: подивіться, що повертає `POST https://dummyjson.com/comments/add` (тіло запиту: `{ "body": "...", "postId": 1, "userId": 5 }`, заголовок `Content-Type: application/json`). Виконайте запит через `curl` або Postman і збережіть відповідь. Запишіть, які поля форми коментаря знадобляться і які правила валідації для них доречні.

## Що здати

- Посилання на репозиторій `devnotes` (або архів без `node_modules` і `.next`) з комітом цієї роботи.
- Фрагмент виводу `npm run build` з таблицею маршрутів і таблицю пояснень з кроку 15.
- Скриншоти: список з пошуком і пагінацією; сторінка поста зі скелетоном коментарів (dev-режим) і з завантаженими коментарями.
- Опис спостережень з кроку 16 (час генерації сторінки до і після ревалідації).
- Відповіді на контрольні питання.
