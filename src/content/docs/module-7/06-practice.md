---
title: "Server vs Client Components на практиці"
description: "Розділяємо DevNotes на серверні та клієнтські компоненти: виносимо доступ до даних у серверний модуль із server-only, робимо серверний список постів, клієнтські кнопку «Подобається» і перемикач теми, передаємо дані пропсами і вкладаємо серверний блок «Схожі пости» в клієнтський Collapsible через children."
type: practice
pair: 6
topic: 117
---

## Мета роботи

- Навчитися визначати, де в проєкті серверні, а де клієнтські компоненти, і перевіряти це на практиці.
- Винести доступ до даних в окремий серверний модуль `src/lib/api.ts`, захищений пакетом `server-only`.
- Зробити серверний компонент `PostList` і асинхронні серверні сторінки.
- Створити клієнтський компонент `LikeButton` зі станом і передати йому дані із сервера через пропси.
- Створити клієнтський перемикач теми `ThemeToggle` без помилок гідратації.
- Застосувати патерн `children`: вкласти серверний компонент `RelatedPosts` у клієнтський `Collapsible`.
- Перевірити, який код потрапляє в браузер, і побачити помилку передачі функції через межу клієнта.

## Що потрібно

| Що | Навіщо |
|---|---|
| Проєкт `devnotes` після практичної 4 | Стартовий стан (див. нижче) |
| Node.js LTS, VS Code | Розробка (`npm run dev`) |
| Браузер з DevTools і розширенням React Developer Tools | Перевірка бандла, консолі, дерева компонентів |
| Документація | [nextjs.org: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components), [react.dev: 'use client'](https://react.dev/reference/rsc/use-client) |

### Стартовий стан проєкту (після практичних 2 і 4)

```text
devnotes/src/
├── app/
│   ├── layout.tsx          ← кореневий layout: Header, <main className="container main">, Footer
│   ├── globals.css         ← CSS-змінні, .container, .main, .muted, .btn
│   ├── page.tsx            ← головна: банер і три останні пости
│   ├── not-found.tsx       ← загальна сторінка 404
│   ├── about/page.tsx      ← «Про проєкт»
│   └── posts/
│       ├── layout.tsx      ← вкладений layout: бічна панель з тегами
│       ├── page.tsx        ← список постів (PostCard × N)
│       ├── loading.tsx     ← скелетон списку
│       ├── error.tsx       ← 'use client', кнопка «Спробувати ще»
│       └── [id]/
│           ├── page.tsx    ← сторінка поста, notFound() для неіснуючого id
│           └── not-found.tsx
├── components/
│   ├── Header.tsx, Footer.tsx, PostCard.tsx   (кожен з .module.css)
│   └── NavLink.tsx         ← 'use client', активне посилання через usePathname
├── data/posts.ts           ← статичний масив posts у форматі DummyJSON
└── lib/types.ts            ← типи Reactions, Post, PostsResponse
```

Тип `Post` (практична 2) повторює формат [DummyJSON Posts](https://dummyjson.com/docs/posts): `id`, `title`, `body`, `tags`, `reactions` (`likes`, `dislikes`), `views`, `userId`.

Якщо у вашому проєкті файли називаються інакше, скоригуйте шляхи імпорту. Аліас `@/` вказує на `src/`.

## Короткі теоретичні відомості

### Що ми будуємо

```text
app/layout.tsx (сервер)
├── Header (сервер)
│   ├── NavLink × 3 'use client'
│   └── ThemeToggle 'use client'           ← НОВЕ
└── posts/[id]/page.tsx (сервер, async)
    ├── LikeButton 'use client'            ← НОВЕ: отримує postId, initialLikes
    └── Collapsible 'use client'           ← НОВЕ: обгортка зі станом open
        └── {children} = RelatedPosts      ← НОВЕ: серверний, рендериться на сервері
```

### Нагадування з лекції

| Питання | Відповідь |
|---|---|
| Який компонент за замовчуванням? | Серверний |
| Як зробити клієнтський? | `'use client'` першим рядком файлу |
| Що стає клієнтським? | Файл з директивою і все, що він імпортує |
| Чи рендериться клієнтський на сервері? | Так, для першого HTML; потім гідратується |
| Що можна передати пропсом через межу? | Серіалізовані дані, JSX, Promise, Server Actions |
| Як вкласти серверне в клієнтське? | Через `children` або інший JSX-проп |

## Хід роботи

### Крок 1. Аудит: хто де виконується

Запустіть проєкт:

```bash
cd devnotes
npm run dev
```

Тимчасово додайте `console.log` у два компоненти — серверний `Header` і клієнтський `NavLink`:

```tsx title="src/components/Header.tsx (тимчасово)"
export default function Header() {
  console.log('[Header] render');
  // ...решта коду без змін
}
```

```tsx title="src/components/NavLink.tsx (тимчасово)"
'use client';
// ...імпорти

export default function NavLink({ href, children }: NavLinkProps) {
  console.log('[NavLink] render', href);
  // ...решта коду без змін
}
```

Оновіть сторінку `http://localhost:3000/posts` і подивіться у **два** місця:

| Повідомлення | Термінал (`npm run dev`) | Консоль браузера (F12) |
|---|---|---|
| `[Header] render` | ✅ | ❌ (у dev-режимі Next.js може дублювати серверні логи в консоль браузера з позначкою `Server`) |
| `[NavLink] render` | ✅ (рендер для HTML) | ✅ (гідратація) |

Висновок: серверний компонент виконується **лише** на сервері, а клієнтський — **і** на сервері (для HTML), **і** в браузері.

Тепер перейдіть за посиланням на `/about` у шапці (клієнтський перехід). `[Header] render` знову з'явиться в терміналі, а `NavLink` перерендериться в браузері, бо змінився `pathname`.

Заповніть таблицю для свого проєкту (у звіт):

| Файл | Тип | Чому |
|---|---|---|
| `app/layout.tsx` | Сервер | Немає директиви, лише розмітка |
| `app/posts/error.tsx` | Клієнт | Next.js вимагає: отримує функцію `reset`/обробляє клік |
| `components/NavLink.tsx` | Клієнт | Використовує хук `usePathname` |
| … | … | … |

Видаліть тимчасові `console.log`.

### Крок 2. Серверний модуль доступу до даних

Зараз сторінки імпортують масив `posts` напряму. Винесемо всю роботу з даними в один модуль: на практичній 8 ми замінимо статичні дані на запити до DummyJSON, і змінювати доведеться лише цей файл.

Встановіть пакет `server-only`:

```bash
npm install server-only
```

```ts title="src/lib/api.ts"
import 'server-only';

import { posts } from '@/data/posts';
import type { Post } from '@/lib/types';

/** Усі пости, нові (з більшим id) — першими. */
export async function getPosts(): Promise<Post[]> {
  return posts.toSorted((a, b) => b.id - a.id);
}

/** Один пост або null, якщо такого id немає. id приходить з адреси рядком. */
export async function getPost(id: number | string): Promise<Post | null> {
  return posts.find((post) => post.id === Number(id)) ?? null;
}

/** Пости, що мають хоча б один спільний тег із поточним. */
export async function getRelatedPosts(post: Post, limit = 3): Promise<Post[]> {
  return posts
    .filter((p) => p.id !== post.id && p.tags.some((tag) => post.tags.includes(tag)))
    .slice(0, limit);
}
```

Функції навмисно `async`, хоча зараз працюють із масивом: так їхній «контракт» уже відповідає майбутнім мережевим запитам, і сторінки не доведеться переписувати.

:::tip[Навіщо server-only, якщо секретів немає?]
Зараз модуль безпечний, але на практичних 10–12 тут з'являться ключі та логіка, яка не повинна потрапити в браузер. Рядок `import 'server-only'` гарантує, що випадковий імпорт у клієнтський компонент зупинить збирання з помилкою.
:::

Перевірте захист: тимчасово додайте в `NavLink.tsx` рядок `import { getPosts } from '@/lib/api';` і подивіться на помилку в браузері та терміналі (повідомлення про те, що модуль позначено як `server-only`, а імпортовано з клієнтського компонента). Видаліть рядок.

### Крок 3. Серверний компонент PostList

Список карток використовується на головній і на сторінці `/posts`. Винесемо його в окремий **серверний** компонент:

```tsx title="src/components/PostList.tsx"
import PostCard from '@/components/PostCard';
import type { Post } from '@/lib/types';
import styles from './PostList.module.css';

type PostListProps = {
  posts: Post[];
  emptyText?: string;
};

export default function PostList({ posts, emptyText = 'Постів поки немає.' }: PostListProps) {
  if (posts.length === 0) {
    return <p className={styles.empty}>{emptyText}</p>;
  }

  return (
    <ul className={styles.list}>
      {posts.map((post) => (
        <li key={post.id}>
          <PostCard post={post} />
        </li>
      ))}
    </ul>
  );
}
```

```css title="src/components/PostList.module.css"
.list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.empty {
  padding: 32px;
  border: 1px dashed var(--color-border);
  border-radius: var(--radius);
  color: var(--color-muted);
  text-align: center;
}
```

Оновіть сторінку списку — вона стає асинхронною і бере дані з `lib/api.ts`:

```tsx title="src/app/posts/page.tsx"
import type { Metadata } from 'next';
import PostList from '@/components/PostList';
import { getPosts } from '@/lib/api';

export const metadata: Metadata = { title: 'Усі пости' };

export default async function PostsPage() {
  const posts = await getPosts();

  return (
    <section>
      <h1>Усі пости</h1>
      <p className="muted">Знайдено: {posts.length}</p>
      <PostList posts={posts} />
    </section>
  );
}
```

На головній замініть ручний `map` на `PostList` з першими трьома постами:

```tsx title="src/app/page.tsx (фрагмент)"
import Link from 'next/link';
import PostList from '@/components/PostList';
import { getPosts } from '@/lib/api';

export default async function HomePage() {
  const latest = (await getPosts()).slice(0, 3);

  return (
    <>
      {/* ...банер з практичної 2... */}
      <section>
        <h2>Останні пости</h2>
        <PostList posts={latest} />
        <Link href="/posts" className="btn btn--secondary">Усі пости →</Link>
      </section>
    </>
  );
}
```

Файл `posts/page.module.css` з класом `.grid` тепер не потрібен — сітку задає `PostList`. Видаліть його. Бічна панель у `posts/layout.tsx` поки що читає `@/data/posts` напряму — переведемо її на API на практичній 8.

### Крок 4. Клієнтський компонент LikeButton

Кнопка «Подобається» має стан (натиснута чи ні, кількість) і обробник кліку — отже, вона клієнтська. Дані (`postId`, початкова кількість) прийдуть із сервера пропсами.

```tsx title="src/components/LikeButton.tsx"
'use client';

import { useEffect, useState } from 'react';
import styles from './LikeButton.module.css';

type LikeButtonProps = {
  postId: number;
  initialLikes: number;
};

const storageKey = (postId: number) => `devnotes:liked:${postId}`;

export default function LikeButton({ postId, initialLikes }: LikeButtonProps) {
  // Перший рендер однаковий на сервері й у браузері: «не вподобано»
  const [liked, setLiked] = useState(false);

  // localStorage є лише в браузері — читаємо після гідратації
  useEffect(() => {
    setLiked(localStorage.getItem(storageKey(postId)) === '1');
  }, [postId]);

  function handleClick() {
    const next = !liked;
    setLiked(next);
    if (next) {
      localStorage.setItem(storageKey(postId), '1');
    } else {
      localStorage.removeItem(storageKey(postId));
    }
  }

  const likes = initialLikes + (liked ? 1 : 0);

  return (
    <button
      type="button"
      className={liked ? `${styles.button} ${styles.liked}` : styles.button}
      aria-pressed={liked}
      aria-label={liked ? 'Прибрати вподобання' : 'Подобається'}
      onClick={handleClick}
    >
      <span aria-hidden="true">{liked ? '♥' : '♡'}</span> {likes}
    </button>
  );
}
```

```css title="src/components/LikeButton.module.css"
.button {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border: 1px solid var(--color-border);
  border-radius: 999px;
  background-color: var(--color-surface);
  color: var(--color-text);
  font: inherit;
  cursor: pointer;
  transition: border-color 0.15s, color 0.15s;
}

.button:hover {
  border-color: var(--color-accent);
}

.liked {
  border-color: var(--color-accent);
  color: var(--color-accent);
}
```

Зверніть увагу на кілька рішень:

- кількість лайків **обчислюється** з пропса і стану, а не копіюється в окремий стан — так немає розсинхронізації;
- `localStorage` читається в `useEffect`, а не під час рендеру — інакше серверний HTML (`♡ 192`) не збігся б із клієнтським (`♥ 193`) і виникла б помилка гідратації;
- `aria-pressed` повідомляє програмам читання з екрана, що кнопка є перемикачем.

:::note[Лайк поки локальний]
DummyJSON не зберігає зміни, а серверної логіки в нас ще немає. Тому вподобання зберігається лише в браузері. На практичних 10–12 ви побачите, як надсилати такі дії на сервер через Server Actions і Route Handlers.
:::

### Крок 5. Кнопка в картці і на сторінці поста

`PostCard` — серверний компонент, і він **може** рендерити клієнтський `LikeButton`. Оновіть картку:

```tsx title="src/components/PostCard.tsx"
import Link from 'next/link';
import LikeButton from '@/components/LikeButton';
import type { Post } from '@/lib/types';
import styles from './PostCard.module.css';

export default function PostCard({ post }: { post: Post }) {
  const { id, title, body, tags, reactions, views } = post;

  return (
    <article className={styles.card}>
      <ul className={styles.tags} aria-label="Теги">
        {tags.map((tag) => (
          <li key={tag} className={styles.tag}>#{tag}</li>
        ))}
      </ul>

      <h2 className={styles.title}>
        <Link href={`/posts/${id}`}>{title}</Link>
      </h2>

      <p className={styles.excerpt}>{body}</p>

      <footer className={styles.meta}>
        {/* Клієнтський «листок» усередині серверної картки */}
        <LikeButton postId={id} initialLikes={reactions.likes} />
        <span title="Не подобається">👎 {reactions.dislikes}</span>
        <span title="Перегляди">👁 {views}</span>
      </footer>
    </article>
  );
}
```

Змінився лише рядок статистики: замість `<span>👍 …</span>` — `LikeButton`. Посилання, як і раніше, охоплює лише заголовок, а не всю картку: кнопка всередині `<a>` — некоректний HTML, і клік по ній відкривав би пост. Якщо кнопка не вирівнюється з іншими елементами рядка, додайте в `.meta` правило `align-items: center`.

Відкрийте `/posts`, натисніть «♡» на кількох картках і оновіть сторінку: вподобання збереглися. На мить після оновлення ви можете побачити «♡», що змінюється на «♥» — це момент між показом серверного HTML і виконанням ефекту.

### Крок 6. Експеримент: функція через межу

Перевіримо правило серіалізації. Тимчасово додайте в `LikeButton` необов'язковий проп `onLike?: () => void` і передайте його з картки:

```tsx title="src/components/PostCard.tsx (тимчасово, НЕПРАВИЛЬНО)"
<LikeButton
  postId={post.id}
  initialLikes={post.reactions.likes}
  onLike={() => console.log('liked', post.id)}
/>
```

Сторінка покаже помилку:

```text
Error: Functions cannot be passed directly to Client Components unless you
explicitly expose it by marking it with "use server".
```

Причина: `PostCard` виконується на сервері, і функцію неможливо «перенести» в браузер у RSC Payload. Обробники мають жити **всередині** клієнтського компонента. Поверніть код до кроку 5 і приберіть `onLike` з типів `LikeButton`.

### Крок 7. Сторінка поста: асинхронна, з LikeButton

Оновіть сторінку поста, щоб вона брала дані з `lib/api.ts`:

```tsx title="src/app/posts/[id]/page.tsx"
import Link from 'next/link';
import { notFound } from 'next/navigation';
import LikeButton from '@/components/LikeButton';
import { getPost } from '@/lib/api';
import styles from './page.module.css';

type PostPageProps = {
  params: Promise<{ id: string }>;
};

export default async function PostPage({ params }: PostPageProps) {
  const { id } = await params;
  const post = await getPost(id);

  if (!post) {
    notFound();
  }

  return (
    <article className={styles.post}>
      <Link href="/posts" className={styles.back}>
        ← До всіх постів
      </Link>

      <h1>{post.title}</h1>

      <div className={styles.meta}>
        <LikeButton postId={post.id} initialLikes={post.reactions.likes} />
        <span>👎 {post.reactions.dislikes}</span>
        <span>👁 {post.views} переглядів</span>
      </div>

      <p className={styles.body}>{post.body}</p>

      <ul className={styles.tags}>
        {post.tags.map((tag) => (
          <li key={tag}>#{tag}</li>
        ))}
      </ul>
    </article>
  );
}
```

Стилі `page.module.css` лишаються з практичної 4.

Відкрийте пост, поставте лайк і поверніться до списку: на картці цього поста теж «♥», бо обидві кнопки читають той самий ключ у `localStorage`.

### Крок 8. Темна тема: CSS-змінні

Перемикач теми змінюватиме атрибут `data-theme` на `<html>`. Додайте в кінець `globals.css` значення змінних для темної теми (назви змінних мають збігатися з тими, що задані у вашому `:root`):

```css title="src/app/globals.css (додати)"
:root {
  color-scheme: light;
}

:root[data-theme='dark'] {
  color-scheme: dark;
  --color-bg: #0f1117;
  --color-surface: #181b24;
  --color-text: #e5e7eb;
  --color-muted: #9ca3af;
  --color-border: #2a2f3a;
  --color-primary: #818cf8;
  --color-primary-dark: #6366f1;
  --color-accent: #f472b6;
  --color-tag-bg: #1e293b;
}

body {
  background-color: var(--color-bg);
  color: var(--color-text);
  transition: background-color 0.2s, color 0.2s;
}
```

`color-scheme` підказує браузеру, як малювати смуги прокручування і стандартні поля форм.

### Крок 9. Клієнтський компонент ThemeToggle

```tsx title="src/components/ThemeToggle.tsx"
'use client';

import { useEffect, useState } from 'react';
import styles from './ThemeToggle.module.css';

type Theme = 'light' | 'dark';

export default function ThemeToggle() {
  // null — «ще не знаємо»: на сервері теми користувача не видно
  const [theme, setTheme] = useState<Theme | null>(null);

  useEffect(() => {
    // Скрипт у layout (крок 10) уже виставив атрибут — читаємо його
    setTheme(document.documentElement.dataset.theme === 'dark' ? 'dark' : 'light');
  }, []);

  function toggle() {
    const next: Theme = theme === 'dark' ? 'light' : 'dark';
    setTheme(next);
    document.documentElement.dataset.theme = next;
    localStorage.setItem('devnotes:theme', next);
  }

  return (
    <button
      type="button"
      className={styles.toggle}
      onClick={toggle}
      aria-label={theme === 'dark' ? 'Увімкнути світлу тему' : 'Увімкнути темну тему'}
      title="Перемкнути тему"
    >
      {/* До гідратації показуємо нейтральну іконку */}
      {theme === null ? '◐' : theme === 'dark' ? '☀' : '☾'}
    </button>
  );
}
```

```css title="src/components/ThemeToggle.module.css"
.toggle {
  width: 40px;
  height: 40px;
  border: 1px solid var(--color-border);
  border-radius: 50%;
  background-color: var(--color-surface);
  color: var(--color-text);
  font-size: 1.1rem;
  cursor: pointer;
}

.toggle:hover {
  border-color: var(--color-primary);
}
```

Додайте перемикач у шапку. `Header` **залишається серверним** — він лише рендерить клієнтський компонент:

```tsx title="src/components/Header.tsx (фрагмент)"
import ThemeToggle from '@/components/ThemeToggle';

// ...усередині <div className={`container ${styles.inner}`}>, після <nav>
<nav className={styles.nav} aria-label="Головне меню">
  <NavLink href="/">Головна</NavLink>
  <NavLink href="/posts">Пости</NavLink>
  <NavLink href="/about">Про проєкт</NavLink>
</nav>
<ThemeToggle />
```

### Крок 10. Тема без «спалаху»: скрипт у layout

Якщо користувач обрав темну тему, після оновлення сторінки він на мить побачить світлу: серверний HTML не знає про `localStorage`, а ефект виконується після гідратації. Щоб уникнути «спалаху», виставимо атрибут **до** першого малювання маленьким вбудованим скриптом:

```tsx title="src/app/layout.tsx (фрагмент)"
const themeScript = `
  try {
    var saved = localStorage.getItem('devnotes:theme');
    var dark = saved ? saved === 'dark' : matchMedia('(prefers-color-scheme: dark)').matches;
    document.documentElement.dataset.theme = dark ? 'dark' : 'light';
  } catch (e) {}
`;

// ...імпорти, шрифти і metadata з практичної 2 без змін

export default function RootLayout({ children }: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="uk" suppressHydrationWarning>
      <head>
        <script dangerouslySetInnerHTML={{ __html: themeScript }} />
      </head>
      <body className={`${geistSans.variable} ${geistMono.variable}`}>
        <Header />
        <main className="container main">{children}</main>
        <Footer />
      </body>
    </html>
  );
}
```

- Скрипт виконується синхронно, до того як браузер намалює сторінку; якщо збереженої теми немає, береться системна (`prefers-color-scheme`).
- `suppressHydrationWarning` на `<html>` потрібен, бо скрипт змінює атрибут **до** гідратації, і React побачив би розбіжність з серверним HTML. Прапорець діє лише на атрибути самого `<html>`, а не на весь вміст сторінки.
- `try/catch` — на випадок, коли `localStorage` заблоковано налаштуваннями браузера.

:::caution[Чому не cookie?]
Тему можна зберігати в cookie і читати в кореневому layout через `await cookies()`. Але виклик `cookies()` робить маршрут **динамічним**: кожна сторінка сайту генеруватиметься на кожен запит, і ми втратимо статичну генерацію постів, яку налаштуємо на практичній 8. Про це детально — на лекції 7.
:::

Перевірте: перемкніть тему, оновіть сторінку (F5) — темна тема має з'являтися одразу, без світлого мерехтіння. У консолі не має бути помилок гідратації.

### Крок 11. Патерн children: Collapsible і RelatedPosts

На сторінці поста додамо розкривний блок «Схожі пости». Стан «відкрито/закрито» — клієнтський, а сам список — серверний (він звертається до `lib/api.ts`, який узагалі заборонено імпортувати в клієнт).

Клієнтська обгортка:

```tsx title="src/components/Collapsible.tsx"
'use client';

import { useState, type ReactNode } from 'react';
import styles from './Collapsible.module.css';

type CollapsibleProps = {
  title: string;
  defaultOpen?: boolean;
  children: ReactNode;
};

export default function Collapsible({ title, defaultOpen = false, children }: CollapsibleProps) {
  const [open, setOpen] = useState(defaultOpen);

  return (
    <section className={styles.box}>
      <button
        type="button"
        className={styles.header}
        aria-expanded={open}
        onClick={() => setOpen((value) => !value)}
      >
        <span>{title}</span>
        <span aria-hidden="true">{open ? '−' : '+'}</span>
      </button>
      {open && <div className={styles.content}>{children}</div>}
    </section>
  );
}
```

```css title="src/components/Collapsible.module.css"
.box {
  margin: 32px 0;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  background-color: var(--color-surface);
}

.header {
  display: flex;
  justify-content: space-between;
  width: 100%;
  padding: 14px 18px;
  border: none;
  background: none;
  color: inherit;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}

.content {
  padding: 0 18px 18px;
}
```

Серверний компонент зі списком. Він **асинхронний** і сам отримує дані:

```tsx title="src/components/RelatedPosts.tsx"
import Link from 'next/link';
import { getRelatedPosts } from '@/lib/api';
import type { Post } from '@/lib/types';

export default async function RelatedPosts({ post }: { post: Post }) {
  const related = await getRelatedPosts(post);
  console.log('[RelatedPosts] server render for post', post.id);

  if (related.length === 0) {
    return <p className="muted">Схожих постів не знайдено.</p>;
  }

  return (
    <ul>
      {related.map((p) => (
        <li key={p.id}>
          <Link href={`/posts/${p.id}`}>{p.title}</Link>{' '}
          <span className="muted">({p.tags.join(', ')})</span>
        </li>
      ))}
    </ul>
  );
}
```

Складаємо разом на сторінці поста — серверний компонент передається клієнтському як `children`:

```tsx title="src/app/posts/[id]/page.tsx (додати перед </article>)"
import Collapsible from '@/components/Collapsible';
import RelatedPosts from '@/components/RelatedPosts';

// ...
      <Collapsible title="Схожі пости">
        <RelatedPosts post={post} />
      </Collapsible>
    </article>
```

Відкрийте пост і розгорніть блок. Зверніть увагу:

- повідомлення `[RelatedPosts] server render` з'являється в **терміналі**, а не в консолі браузера (хіба що з позначкою `Server` у dev-режимі);
- при розгортанні блоку нового запиту до сервера немає — `RelatedPosts` уже відрендерено на сервері, `Collapsible` лише показує готовий вміст.

Спробуйте «неправильний» варіант: імпортуйте `RelatedPosts` прямо в `Collapsible.tsx` і відрендеріть його там. Збирання впаде: `RelatedPosts` став би клієнтським, а він імпортує `server-only`-модуль і є `async`-компонентом. Поверніть правильний варіант.

### Крок 12. Перевірка: що потрапило в браузер

1. Відкрийте DevTools → **Sources** (Chrome) і натисніть `Ctrl+Shift+F` (`Cmd+Option+F` на macOS) для пошуку по всіх завантажених файлах.
2. Знайдіть рядок `devnotes:liked` — він є в JS-чанку, бо `LikeButton` клієнтський.
3. Знайдіть рядок `[RelatedPosts] server render` — його **немає** в жодному JS-файлі: код серверного компонента в браузер не надсилається.
4. Відкрийте **Network**, відфільтруйте `Fetch/XHR` і перейдіть на інший пост за посиланням зі «Схожих постів». З'явиться запит з параметром `_rsc` — це RSC Payload нової сторінки. Подивіться вкладку **Response**: там є текст поста, але немає коду компонентів.
5. Відкрийте вкладку **Components** у React DevTools. Знайдіть у дереві `LikeButton` і `Collapsible`: у панелі праворуч видно їхні пропси і стан (`liked`, `open`). Змініть `open` на `true` прямо в DevTools.

:::tip[Якщо щось не працює]
- **«You're importing a component that needs useState…»** — ви забули `'use client'` у файлі, де є хук, або директива стоїть не першим рядком.
- **«async/await is not yet supported in Client Components»** — асинхронний компонент опинився в клієнтській частині: перевірте, чи його не імпортує клієнтський файл.
- **Hydration failed** — під час рендеру клієнтського компонента читається `localStorage`, `window` або `Date`. Перенесіть читання в `useEffect`.
- **Тема «мерехтить»** — перевірте, що скрипт стоїть у `<head>` і ключ `devnotes:theme` однаковий у скрипті й `ThemeToggle`.
:::

### Крок 13. Коміт результату

```bash
git add .
git commit -m "P6: server/client split, LikeButton, ThemeToggle, Collapsible + RelatedPosts"
```

**Результат роботи:** список постів, сторінки і шапка — серверні компоненти; інтерактивні `LikeButton`, `ThemeToggle`, `Collapsible` і `NavLink` — клієнтські «листки»; доступ до даних зосереджено в `src/lib/api.ts`. Нові та змінені файли:

```text
src/
├── app/
│   ├── globals.css               ← темна тема
│   ├── layout.tsx                ← скрипт теми, suppressHydrationWarning
│   ├── page.tsx                  ← async, PostList
│   └── posts/
│       ├── page.tsx              ← async, PostList (page.module.css видалено)
│       └── [id]/page.tsx         ← async, LikeButton, Collapsible + RelatedPosts
├── components/
│   ├── Collapsible.tsx (+ .module.css)   'use client'
│   ├── Header.tsx                        ← + ThemeToggle
│   ├── LikeButton.tsx (+ .module.css)    'use client'
│   ├── PostCard.tsx                      ← + LikeButton
│   ├── PostList.tsx (+ .module.css)
│   ├── RelatedPosts.tsx
│   └── ThemeToggle.tsx (+ .module.css)   'use client'
└── lib/
    └── api.ts                            ← import 'server-only'
```

## Завдання для самостійного виконання

1. ★ Створіть серверний компонент `ReadingTime`, який отримує текст поста і показує орієнтовний час читання («≈ 2 хв», 200 слів за хвилину). Виведіть його в картці і на сторінці поста. Переконайтеся, що компонент не потрапив у JS-бандл.
2. ★ Додайте на сторінку поста клієнтську кнопку `CopyLinkButton`, що копіює адресу сторінки через `navigator.clipboard.writeText(location.href)` і на 2 секунди показує «Скопійовано ✓».
3. ★★ Зробіть кнопку «В закладки». Створіть клієнтський провайдер `BookmarksProvider` з контекстом (масив id, функція `toggle`, збереження в `localStorage`), загорніть ним вміст `<body>` у кореневому layout. Кнопку `BookmarkButton` додайте в `PostCard`, а лічильник закладок `BookmarksCount` — у шапку. Переконайтеся, що сторінки й `Header` залишилися серверними.
4. ★★ Створіть клієнтський компонент `Tabs` з пропсами `tabs: { label: string; content: ReactNode }[]`. На сторінці «Про проєкт» зробіть три вкладки («Мета», «Технології», «Автор»), вміст яких — серверні компоненти.
5. ★★★ Перемикач теми з трьома станами: «світла», «темна», «як у системі». У режимі «як у системі» тема має змінюватися разом із налаштуванням ОС без перезавантаження (підказка: `matchMedia('(prefers-color-scheme: dark)').addEventListener('change', …)` в `useEffect` з прибиранням підписки).

## Контрольні питання

1. Як на практиці перевірити, де виконується компонент — на сервері чи в браузері?
2. Чому `console.log` клієнтського компонента з'являється і в терміналі, і в консолі браузера?
3. Навіщо в `lib/api.ts` рядок `import 'server-only'`? Що станеться при імпорті модуля в клієнтський компонент?
4. Чому `PostCard` може залишатися серверним, хоча всередині нього інтерактивна кнопка?
5. Чому `LikeButton` читає `localStorage` в `useEffect`, а не під час рендеру?
6. Яку помилку ви отримаєте, якщо передасте обробник `onLike` із серверного компонента? Як її уникнути?
7. Як працює патерн `children` у зв'язці `Collapsible` + `RelatedPosts`? Чому не можна імпортувати `RelatedPosts` у `Collapsible`?
8. Для чого вбудований скрипт теми в `<head>` і атрибут `suppressHydrationWarning`?
9. Чому тему не зберігаємо в cookie і не читаємо через `cookies()` у кореневому layout?
10. Як у DevTools переконатися, що код серверного компонента не потрапив у браузер?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–13; `npm run build` має проходити без помилок, а `npm run lint` — без попереджень.
2. Виконайте обидва завдання ★ і щонайменше одне ★★.
3. Підготуйтеся до наступної пари: відкрийте в браузері `https://dummyjson.com/posts?limit=5`, `https://dummyjson.com/posts/1/comments` і `https://dummyjson.com/users/1` і запишіть, які поля повертає кожен запит. Подумайте, які функції з `lib/api.ts` доведеться змінити, щоб брати дані з API.

## Що здати

- Посилання на репозиторій `devnotes` (або архів без `node_modules` і `.next`) з комітом цієї роботи.
- Таблицю з кроку 1 (серверні та клієнтські компоненти проєкту).
- Скриншоти: сторінка поста з лайком і розгорнутими «Схожими постами» у світлій і темній темах; пошук у DevTools Sources, що показує відсутність рядка `[RelatedPosts] server render`.
- Відповіді на контрольні питання.
