---
title: "Сторінки, layouts, навігація"
description: "Додаємо в DevNotes сторінки /posts, /posts/[id] і /about, вкладений layout розділу постів з боковою панеллю тегів, скелетон loading.tsx, межу помилок error.tsx, сторінки 404 через not-found.tsx і notFound(), а також активне посилання в меню на клієнтському компоненті NavLink з usePathname."
type: practice
pair: 4
topic: 115
---

## Мета роботи

- Створити статичні та динамічні сторінки App Router: `/posts`, `/posts/[id]`, `/about`.
- Отримувати параметр динамічного сегмента через асинхронний `params`.
- Створити вкладений макет для розділу `/posts` і переконатися, що він не перемонтовується при навігації.
- Додати спеціальні файли `loading.tsx`, `error.tsx`, `not-found.tsx` і використати функцію `notFound()`.
- Реалізувати активне посилання в меню через клієнтський компонент з `usePathname`.
- Перевірити у виводі `next build`, які маршрути статичні, а які динамічні.

## Що потрібно

| Програма | Призначення |
|---|---|
| Node.js LTS, VS Code, Git | Як і на практичній 2 |
| Браузер з DevTools і React Developer Tools | Перевірка навігації, мережевих запитів, компонентів |
| Проєкт `devnotes` після практичної 2 | Основа для цієї роботи |

**Стан проєкту після практичної 2.** Застосунок `devnotes` (Next.js 16, App Router, TypeScript, папка `src/`, CSS Modules) має:

- кореневий макет `src/app/layout.tsx` з компонентами `Header` і `Footer` та `<main className="container main">`;
- глобальні стилі `src/app/globals.css` (CSS-змінні, класи `.container`, `.main`, `.muted`, `.btn`);
- головну сторінку `src/app/page.tsx` з банером і трьома останніми постами;
- компоненти `Header`, `Footer`, `PostCard` у `src/components/` (кожен з `.module.css`);
- статичні дані `src/data/posts.ts` (масив `posts` у форматі DummyJSON) і типи `Post`, `PostsResponse` у `src/lib/types.ts`.

Посилання «Пости», «Про проєкт» і заголовки карток поки що ведуть на сторінку 404 — сьогодні ми це виправимо.

## Короткі теоретичні відомості

Структура, яку ми побудуємо:

```text
src/app/
├── layout.tsx              ← RootLayout: Header, main, Footer
├── page.tsx                → /
├── not-found.tsx           ← 404 для невідомих URL
├── about/
│   └── page.tsx            → /about
└── posts/
    ├── layout.tsx          ← PostsLayout: бокова панель з тегами
    ├── page.tsx            → /posts
    ├── loading.tsx         ← скелетон, поки сторінка готується
    ├── error.tsx           ← 'use client', межа помилок розділу
    └── [id]/
        ├── page.tsx        → /posts/1, /posts/2 …
        ├── page.module.css
        └── not-found.tsx   ← «Пост не знайдено»
```

Як вкладаються компоненти для адреси `/posts/3`:

```text
RootLayout                       (app/layout.tsx)
└── PostsLayout                  (app/posts/layout.tsx)
    └── ErrorBoundary → PostsError       (app/posts/error.tsx)
        └── Suspense → PostsLoading      (app/posts/loading.tsx)
            └── PostPage                 (app/posts/[id]/page.tsx)
```

Нагадування з лекції 3:

| Що | Як |
|---|---|
| Параметр динамічного сегмента | `params: Promise<{ id: string }>`, `const { id } = await params` — значення завжди рядок |
| Показати 404 для неіснуючих даних | `notFound()` з `next/navigation` |
| Активне посилання | Хук `usePathname()` — лише в клієнтському компоненті (`'use client'`) |
| `error.tsx` | Обов'язково `'use client'`, пропси `error` і `reset` |

## Хід роботи

### Крок 1. Сторінка «Про проєкт»

Запустіть dev-сервер (`npm run dev`) і створіть папку `src/app/about/` з файлом:

```tsx title="src/app/about/page.tsx"
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Про проєкт',
  description: 'Що таке DevNotes і на яких технологіях він побудований.',
};

const stack = [
  { name: 'Next.js 16', role: 'фреймворк: маршрутизація, рендеринг, серверний код' },
  { name: 'React 19', role: 'компоненти і хуки' },
  { name: 'TypeScript', role: 'типізація даних і пропсів' },
  { name: 'CSS Modules', role: 'ізольовані стилі компонентів' },
  { name: 'DummyJSON', role: 'тестовий API з постами, коментарями і користувачами' },
];

export default function AboutPage() {
  return (
    <article>
      <h1>Про проєкт</h1>
      <p className="muted">
        DevNotes — навчальна блог-платформа, яку ми будуємо в модулі «Next.js».
      </p>

      <h2>Технології</h2>
      <ul>
        {stack.map((item) => (
          <li key={item.name}>
            <strong>{item.name}</strong> — {item.role}
          </li>
        ))}
      </ul>
    </article>
  );
}
```

Відкрийте `http://localhost:3000/about`. Зверніть увагу на заголовок вкладки браузера: **«Про проєкт | DevNotes»**. Сторінка задала лише `title: 'Про проєкт'`, а суфікс додав шаблон `template: '%s | DevNotes'` з кореневого макета.

Щоб маршрут з'явився, не довелося нічого реєструвати: достатньо папки `about` з файлом `page.tsx`.

### Крок 2. Список постів

Створіть папку `src/app/posts/` і сторінку списку:

```tsx title="src/app/posts/page.tsx"
import type { Metadata } from 'next';
import PostCard from '@/components/PostCard';
import { posts } from '@/data/posts';
import styles from './page.module.css';

export const metadata: Metadata = {
  title: 'Усі пости',
};

export default function PostsPage() {
  // Нові пости (з більшим id) — першими
  const sorted = posts.toSorted((a, b) => b.id - a.id);

  return (
    <section>
      <h1>Усі пости</h1>
      <p className="muted">Знайдено: {sorted.length}</p>

      <div className={styles.grid}>
        {sorted.map((post) => (
          <PostCard key={post.id} post={post} />
        ))}
      </div>
    </section>
  );
}
```

```css title="src/app/posts/page.module.css"
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 16px;
}
```

Відкрийте `/posts` — шість карток. Клікніть «Пости» в шапці на головній: перехід відбувається без перезавантаження (вкладка браузера не показує індикатор завантаження сторінки), бо в `Header` використано `Link`.

### Крок 3. Вкладений макет розділу постів

Усі сторінки розділу (`/posts` і `/posts/[id]`) матимуть спільну бокову панель з тегами. Створіть:

```tsx title="src/app/posts/layout.tsx"
import { posts } from '@/data/posts';
import styles from './layout.module.css';

/** Підраховує, скільки постів має кожен тег, і сортує за спаданням. */
function countTags() {
  const counts = new Map<string, number>();
  for (const post of posts) {
    for (const tag of post.tags) {
      counts.set(tag, (counts.get(tag) ?? 0) + 1);
    }
  }
  return [...counts].toSorted((a, b) => b[1] - a[1]);
}

export default function PostsLayout({ children }: { children: React.ReactNode }) {
  const tags = countTags();

  return (
    <div className={styles.layout}>
      <aside className={styles.sidebar}>
        <h2 className={styles.sidebarTitle}>Теги</h2>
        <ul className={styles.tags}>
          {tags.map(([tag, count]) => (
            <li key={tag}>
              #{tag} <span className="muted">({count})</span>
            </li>
          ))}
        </ul>
        <p className={`muted ${styles.hint}`}>Фільтр за тегами з'явиться на практичній 8.</p>
      </aside>

      <div className={styles.content}>{children}</div>
    </div>
  );
}
```

```css title="src/app/posts/layout.module.css"
.layout {
  display: grid;
  grid-template-columns: 220px 1fr;
  align-items: start;
  gap: 32px;
}

.sidebar {
  position: sticky;
  top: calc(var(--header-height) + 16px);
  padding: 16px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  background-color: var(--color-surface);
}

.sidebarTitle {
  margin-bottom: 8px;
  font-size: 1rem;
}

.tags {
  display: grid;
  gap: 4px;
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: 0.9rem;
}

.hint {
  margin-top: 12px;
  font-size: 0.8rem;
}

.content {
  min-width: 0; /* не дає довгим словам розширювати колонку сітки */
}

/* На вузьких екранах панель переходить над вміст */
@media (max-width: 768px) {
  .layout {
    grid-template-columns: 1fr;
  }

  .sidebar {
    position: static;
  }
}
```

Оновіть `/posts`: зліва з'явилася панель тегів, справа — список. Відкрийте головну: панелі там немає — макет `posts/layout.tsx` діє лише на свій сегмент і вкладені.

`countTags()` виконується на сервері під час рендеру: у браузер потрапляє лише готовий список `<li>`.

### Крок 4. Сторінка поста: динамічний сегмент

Створіть папку `src/app/posts/[id]/` (саме з квадратними дужками) і файл сторінки:

```tsx title="src/app/posts/[id]/page.tsx"
import Link from 'next/link';
import { notFound } from 'next/navigation';
import { posts } from '@/data/posts';
import styles from './page.module.css';

type PostPageProps = {
  params: Promise<{ id: string }>;
};

export default async function PostPage({ params }: PostPageProps) {
  const { id } = await params;
  // id — рядок ('3'), а в даних — число, тому перетворюємо
  const post = posts.find((p) => p.id === Number(id));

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
        <span>👍 {post.reactions.likes}</span>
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

```css title="src/app/posts/[id]/page.module.css"
.post {
  max-width: 760px;
}

.back {
  display: inline-block;
  margin-bottom: 16px;
  text-decoration: none;
}

.meta {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin: 16px 0 24px;
  color: var(--color-muted);
}

.body {
  font-size: 1.125rem;
  line-height: 1.7;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 24px 0;
  padding: 0;
  list-style: none;
  color: var(--color-primary);
}
```

Перевірте:

1. На `/posts` клікніть на заголовок будь-якої картки — відкриється сторінка поста. Бокова панель тегів **на місці**: сторінка поста теж лежить у сегменті `posts`.
2. Змініть в адресному рядку id на `/posts/2`, `/posts/5` — відображаються різні пости.
3. Відкрийте `/posts/999` і `/posts/abc` — з'явиться стандартна сторінка 404 Next.js (власну зробимо на кроці 8).

Що тут важливо:

- `params` — **Promise**, тому компонент `async`, а значення отримуємо через `await params`;
- `Number('abc')` дає `NaN`, а `NaN` не дорівнює жодному id, тож неправильні адреси теж ведуть на 404;
- після `if (!post) notFound();` TypeScript знає, що `post` вже не `undefined`: тип повернення `notFound()` — `never`.

:::caution[Типова помилка]
Якщо написати `params.id` без `await`, TypeScript покаже помилку `Property 'id' does not exist on type 'Promise<...>'`. Так виглядає код зі старих статей для Next.js 14 — у Next.js 16 він не працює.
:::

### Крок 5. Активне посилання: клієнтський компонент NavLink

Зараз у меню не видно, на якій сторінці ми перебуваємо. Шапку `Header` хочеться залишити серверною, а «знати» поточну адресу може лише клієнтський компонент з хуком `usePathname`. Тому виносимо в клієнтський компонент **лише посилання**:

```tsx title="src/components/NavLink.tsx"
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';
import styles from './NavLink.module.css';

type NavLinkProps = {
  href: string;
  children: React.ReactNode;
};

export default function NavLink({ href, children }: NavLinkProps) {
  const pathname = usePathname();

  // Головна активна лише на «/», розділи — на своїй адресі та вкладених
  const isActive =
    href === '/' ? pathname === '/' : pathname === href || pathname.startsWith(`${href}/`);

  return (
    <Link
      href={href}
      className={isActive ? `${styles.link} ${styles.active}` : styles.link}
      aria-current={isActive ? 'page' : undefined}
    >
      {children}
    </Link>
  );
}
```

```css title="src/components/NavLink.module.css"
.link {
  display: block;
  padding: 6px 12px;
  border-radius: 8px;
  color: var(--color-muted);
  font-weight: 500;
  text-decoration: none;
}

.link:hover {
  background-color: var(--color-tag-bg);
  color: var(--color-primary);
}

.active {
  background-color: var(--color-tag-bg);
  color: var(--color-primary);
  font-weight: 600;
}
```

- `'use client'` — **перший рядок** файлу, до імпортів;
- перевірка `pathname.startsWith(`${href}/`)` робить пункт «Пости» активним і на `/posts/3`, але не на гіпотетичній `/postscript`;
- `aria-current="page"` повідомляє скрінрідерам, що це поточна сторінка.

Оновіть шапку: замість масиву з `<ul>` використовуємо `NavLink`:

```tsx title="src/components/Header.tsx"
import Link from 'next/link';
import NavLink from '@/components/NavLink';
import styles from './Header.module.css';

export default function Header() {
  return (
    <header className={styles.header}>
      <div className={`container ${styles.inner}`}>
        <Link href="/" className={styles.logo}>
          {'</>'} DevNotes
        </Link>

        <nav className={styles.nav} aria-label="Головне меню">
          <NavLink href="/">Головна</NavLink>
          <NavLink href="/posts">Пости</NavLink>
          <NavLink href="/about">Про проєкт</NavLink>
        </nav>
      </div>
    </header>
  );
}
```

У `Header.module.css` видаліть правила `.link` і `.link:hover` (тепер вони в `NavLink.module.css`), а `.nav` замініть на:

```css title="src/components/Header.module.css (фрагмент)"
.nav {
  display: flex;
  gap: 4px;
}
```

Перейдіть між сторінками — підсвічується відповідний пункт меню. Відкрийте **⚛ Components** у React DevTools: у дереві є три `NavLink` — це клієнтські компоненти, їхній код завантажено в браузер. `Header` при цьому лишився серверним: серверний компонент **може** рендерити клієнтський, передаючи йому пропси й `children`.

:::note[Чому не зробити клієнтським увесь Header?]
Можна, але тоді в бандл потрапить код усієї шапки, а при додаванні в неї, скажімо, серверних даних доведеться все переписувати. Правило: робіть клієнтськими якомога **менші** «листки» дерева. Детально — на лекції 5.
:::

### Крок 6. Скелетон завантаження: loading.tsx

Статичні дані віддаються миттєво, тому, щоб побачити `loading.tsx` у дії, тимчасово «сповільнимо» сторінку списку. Створіть спочатку сам скелетон:

```tsx title="src/app/posts/loading.tsx"
import styles from './loading.module.css';

export default function PostsLoading() {
  return (
    <div aria-busy="true" aria-live="polite">
      <p className="muted">Завантаження постів…</p>
      <div className={styles.grid}>
        {Array.from({ length: 6 }, (_, i) => (
          <div key={i} className={styles.card}>
            <div className={`${styles.line} ${styles.short}`} />
            <div className={`${styles.line} ${styles.title}`} />
            <div className={styles.line} />
            <div className={styles.line} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

```css title="src/app/posts/loading.module.css"
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 16px;
}

.card {
  display: grid;
  gap: 12px;
  padding: 20px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  background-color: var(--color-surface);
}

.line {
  height: 12px;
  border-radius: 6px;
  background: linear-gradient(90deg, var(--color-border), var(--color-bg), var(--color-border));
  background-size: 200% 100%;
  animation: shimmer 1.2s infinite linear;
}

.title {
  height: 20px;
}

.short {
  width: 40%;
}

@keyframes shimmer {
  from {
    background-position: 200% 0;
  }
  to {
    background-position: -200% 0;
  }
}
```

Тепер **тимчасово** зробіть `PostsPage` асинхронною і додайте затримку:

```tsx title="src/app/posts/page.tsx (тимчасово)"
export default async function PostsPage() {
  await new Promise((resolve) => setTimeout(resolve, 1500)); // імітація повільного API
  const sorted = posts.toSorted((a, b) => b.id - a.id);
  // ...решта без змін
}
```

Перейдіть із головної на «Пости» через меню. Що відбувається:

1. Шапка й **бокова панель тегів з'являються одразу** — `loading.tsx` не закриває `layout.tsx` свого сегмента.
2. Замість списку 1,5 секунди показується скелетон.
3. Потім скелетон замінюється картками.

Перевірте також пряме відкриття `/posts` (F5) — скелетон приходить у першій частині HTML-відповіді, а список «дописується» в ту саму відповідь пізніше (потоковий рендеринг).

Відкрийте пост і поверніться назад: на сторінці поста скелетон теж з'являється на мить при переході, бо `loading.tsx` діє і на вкладений сегмент `[id]`.

Приберіть затримку і `async` з `PostsPage` — `loading.tsx` залишається в проєкті: на практичній 8 запити до DummyJSON займатимуть реальний час.

### Крок 7. Межа помилок: error.tsx

```tsx title="src/app/posts/error.tsx"
'use client';

import { useEffect } from 'react';
import styles from './error.module.css';

type PostsErrorProps = {
  error: Error & { digest?: string };
  reset: () => void;
};

export default function PostsError({ error, reset }: PostsErrorProps) {
  useEffect(() => {
    // У реальному проєкті тут надсилають помилку в сервіс моніторингу
    console.error('[PostsError]', error);
  }, [error]);

  return (
    <div className={styles.box} role="alert">
      <h2>Не вдалося завантажити пости</h2>
      <p className="muted">Можливо, сервер тимчасово недоступний.</p>
      {error.digest && <p className="muted">Код помилки: {error.digest}</p>}
      <button type="button" className="btn btn--primary" onClick={() => reset()}>
        Спробувати ще
      </button>
    </div>
  );
}
```

```css title="src/app/posts/error.module.css"
.box {
  display: grid;
  justify-items: start;
  gap: 12px;
  padding: 24px;
  border: 1px solid #fecaca;
  border-radius: var(--radius);
  background-color: #fef2f2;
}
```

Перевірте: **тимчасово** додайте першим рядком у тіло `PostsPage`:

```tsx
throw new Error('Тестова помилка API');
```

Відкрийте `/posts`. У dev-режимі Next.js спочатку покаже **оверлей з помилкою** (Dev Overlay) зі стеком — закрийте його (кнопка ✕ або `Esc`). Під ним видно ваш компонент `PostsError`, а шапка, меню і **бокова панель тегів продовжують працювати**: впав лише вміст сегмента.

Зверніть увагу:

- бокова панель на місці, бо `error.tsx` знаходиться **всередині** `posts/layout.tsx`. Якби помилка сталася в самому макеті, її мав би ловити `error.tsx` рівнем вище (`src/app/error.tsx`);
- головна і «Про проєкт» працюють — помилка ізольована розділом постів.

Приберіть `throw` і натисніть «Спробувати ще» — `reset()` повторно відрендерить сегмент, і список з'явиться.

:::tip[Як помилка виглядає в production]
Виконайте `npm run build && npm run start` з тимчасовим `throw`. Оверлею не буде, а замість тексту помилки з'явиться лише `digest` — Next.js приховує деталі серверних помилок від користувача. Сам текст і стек видно в терміналі сервера. Не забудьте прибрати `throw` і повернутися до `npm run dev`.
:::

### Крок 8. Сторінки 404: not-found.tsx

Спочатку — загальна сторінка для будь-якої невідомої адреси:

```tsx title="src/app/not-found.tsx"
import Link from 'next/link';

export default function NotFound() {
  return (
    <section className="not-found">
      <p className="not-found__code">404</p>
      <h1>Сторінку не знайдено</h1>
      <p className="muted">Адреса неправильна або сторінку видалено.</p>
      <Link href="/" className="btn btn--primary">
        На головну
      </Link>
    </section>
  );
}
```

Додайте стилі в кінець `globals.css` (сторінка 404 — одна на сайт, тож окремий модуль не потрібен):

```css title="src/app/globals.css (додати)"
.not-found {
  display: grid;
  justify-items: center;
  gap: 12px;
  padding: 48px 0;
  text-align: center;
}

.not-found__code {
  font-family: var(--font-geist-mono), monospace;
  font-size: 4rem;
  font-weight: 700;
  line-height: 1;
  color: var(--color-primary);
}
```

Відкрийте `/abrakadabra` — з'явиться ваша сторінка з шапкою і футером (вона рендериться всередині кореневого макета).

Тепер — окремий текст для неіснуючого поста. Функція `notFound()` показує **найближчий** `not-found.tsx` угору по дереву, тож створимо його в папці `[id]`:

```tsx title="src/app/posts/[id]/not-found.tsx"
import Link from 'next/link';

export default function PostNotFound() {
  return (
    <section className="not-found">
      <p className="not-found__code">404</p>
      <h1>Пост не знайдено</h1>
      <p className="muted">Можливо, його видалив автор або в адресі помилка.</p>
      <Link href="/posts" className="btn btn--secondary">
        До всіх постів
      </Link>
    </section>
  );
}
```

Перевірте `/posts/999`: тепер текст «Пост не знайдено», а **бокова панель тегів на місці** — сторінка 404 рендериться всередині `posts/layout.tsx`. `/abrakadabra` і далі показує загальну сторінку.

Перевірте статус відповіді: DevTools → **Network** → оновіть `/abrakadabra` → у колонці **Status** має бути `404`. Це важливо для пошукових систем: вони не індексуватимуть неіснуючі сторінки.

:::note[Статус 404 і потоковий рендеринг]
Для `/posts/999` статус може виявитися `200`: у сегменті `posts` є `loading.tsx`, і якщо сервер уже почав надсилати відповідь (заголовки зі статусом ідуть першими), змінити статус неможливо. У такому разі Next.js додає в `<head>` тег `<meta name="robots" content="noindex">` — знайдіть його у вкладці **Elements**. Для пошукових систем результат той самий: сторінку не буде проіндексовано.
:::

### Крок 9. Перевірка навігації

Пройдіться сценарієм і переконайтеся, що все працює:

| Дія | Очікуваний результат |
|---|---|
| Головна → «Пости» в меню | Пункт «Пости» підсвічено, бокова панель тегів |
| Клік по заголовку картки | Сторінка поста, «Пости» в меню лишається підсвіченим |
| «← До всіх постів» | Повернення до списку без перезавантаження |
| Кнопки браузера «Назад»/«Вперед» | Працюють, як на звичайному сайті |
| `/about` | Підсвічено «Про проєкт», заголовок вкладки «Про проєкт \| DevNotes» |
| `/posts/999`, `/posts/abc` | «Пост не знайдено» всередині розділу |
| `/abrakadabra` | Загальна сторінка 404 |
| Клік по посиланню з `Ctrl` (`Cmd`) | Сторінка відкривається в новій вкладці — `Link` рендерить звичайний `<a href>` |

Відкрийте DevTools → **Network**, фільтр **Fetch/XHR**, і перейдіть між сторінками через меню. Замість завантаження нового HTML-документа ви побачите запити з параметром `_rsc` — це **RSC Payload**: компактний опис дерева серверних компонентів нової сторінки, який React застосовує без перезавантаження.

:::caution[Якщо щось не працює]
- **`You're importing a component that needs usePathname. This React Hook only works in a Client Component`** — у `NavLink.tsx` немає `'use client'` або директива стоїть не першим рядком.
- **`Property 'id' does not exist on type 'Promise<...>'`** — забули `await params`.
- **Сторінка поста завжди показує 404** — порівнюєте рядок із числом (`p.id === id`); потрібно `Number(id)`.
- **Папка `[id]` не працює як маршрут** — перевірте, що назва саме `[id]`, без пробілів, і всередині лежить `page.tsx`.
- **`error.tsx` не спрацьовує** — у файлі немає `'use client'` (Next.js покаже про це помилку) або помилка сталася в `layout.tsx` того самого сегмента.
:::

### Крок 10. Production-збірка і типи маршрутів

```bash
npm run build
```

```text
Route (app)
┌ ○ /
├ ○ /_not-found
├ ○ /about
├ ○ /posts
└ ƒ /posts/[id]

○  (Static)   prerendered as static content
ƒ  (Dynamic)  server-rendered on demand
```

- `/`, `/about`, `/posts` — **статичні** (`○`): вони не залежать від запиту і згенеровані під час збирання.
- `/posts/[id]` — **динамічний** (`ƒ`): Next.js не знає заздалегідь, які id існують, тому рендерить сторінку на кожен запит. На практичній 8 ми перелічимо id через `generateStaticParams`, і маршрут стане статичним (`●`).

Запустіть `npm run start` і ще раз пройдіться сценарієм з кроку 9. У production посилання, видимі на екрані, завантажуються **заздалегідь** (prefetch) — у вкладці Network видно запити `_rsc` ще до кліку, а сам перехід здається миттєвим.

Перевірте лінтер (`npm run lint`) і зробіть коміт:

```bash
git add .
git commit -m "P4: posts pages, nested layout, loading/error/not-found, NavLink"
```

**Результат роботи:** у DevNotes працюють сторінки `/`, `/posts`, `/posts/[id]`, `/about`, вкладений макет розділу постів, скелетон, межа помилок, дві сторінки 404 і меню з активним пунктом. Структура `src/`:

```text
src/
├── app/
│   ├── about/
│   │   └── page.tsx
│   ├── posts/
│   │   ├── [id]/
│   │   │   ├── not-found.tsx
│   │   │   ├── page.module.css
│   │   │   └── page.tsx
│   │   ├── error.module.css
│   │   ├── error.tsx
│   │   ├── layout.module.css
│   │   ├── layout.tsx
│   │   ├── loading.module.css
│   │   ├── loading.tsx
│   │   ├── page.module.css
│   │   └── page.tsx
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   ├── not-found.tsx
│   ├── page.module.css
│   └── page.tsx
├── components/
│   ├── Footer.module.css
│   ├── Footer.tsx
│   ├── Header.module.css
│   ├── Header.tsx
│   ├── NavLink.module.css
│   ├── NavLink.tsx
│   ├── PostCard.module.css
│   └── PostCard.tsx
├── data/
│   └── posts.ts
└── lib/
    └── types.ts
```

## Завдання для самостійного виконання

1. ★ Додайте на сторінку поста навігацію «← Попередній пост / Наступний пост →» за сусідніми елементами масиву `posts`. На першому й останньому пості відповідне посилання не показуйте.
2. ★ Створіть сторінку `/contacts` з формою-заглушкою (без обробки) і додайте пункт меню через `NavLink`. Переконайтеся, що підсвічування працює.
3. ★★ Додайте файл `src/app/posts/[id]/loading.tsx` зі скелетоном **сторінки поста** (заголовок, рядок статистики, кілька рядків тексту). Перевірте з тимчасовою затримкою, що при переході на пост показується саме він, а не скелетон списку.
4. ★★ Створіть `src/app/posts/template.tsx` з обгорткою `<div className="fade-in">` і CSS-анімацією появи (`@keyframes` з `opacity` і `translateY`). Порівняйте з поведінкою, якби ту саму обгортку додали в `layout.tsx`: у якому випадку анімація повторюється при кожному переході між постами і чому?
5. ★★★ Створіть клієнтський компонент `Breadcrumbs` («хлібні крихти»), що за `usePathname()` будує ланцюжок: «Головна / Пости / 3». Для сегмента `posts` виводьте «Пости», для числового id — «Пост #3». Розмістіть його в `posts/layout.tsx` над `children`. Чому `Breadcrumbs` має бути клієнтським, а макет — ні?

## Контрольні питання

1. Що потрібно зробити, щоб у застосунку з'явилася сторінка `/about`? Як змінився заголовок вкладки і чому?
2. Як працює вкладений макет `posts/layout.tsx`? Чому бокової панелі немає на головній?
3. Чому параметр `id` потрібно перетворювати через `Number()`? Що станеться з адресою `/posts/abc`?
4. Навіщо компонент `PostPage` позначено `async`?
5. Чому `NavLink` — клієнтський компонент, а `Header` — ні? Що станеться без `'use client'` у `NavLink.tsx`?
6. Чому під час завантаження бокова панель тегів видна, а список — ні?
7. Які пропси отримує `error.tsx`? Чому межа помилок не закриває `layout.tsx` того самого сегмента?
8. Чим відрізняється поведінка `/abrakadabra` і `/posts/999`? Який файл обробляє кожен випадок?
9. Які позначки отримали маршрути у виводі `next build` і чому `/posts/[id]` — динамічний?
10. Що таке запити з параметром `_rsc` у вкладці Network?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–10; `npm run build` і `npm run lint` мають проходити без помилок.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Підготуйтеся до лекції 5: перелічіть усі компоненти DevNotes і для кожного запишіть, чи використовує він стан, обробники подій або хуки браузера. Які з них, на вашу думку, мають бути клієнтськими? Де в майбутньому знадобляться кнопка «Подобається» і перемикач теми?

## Що здати

- Посилання на GitHub-репозиторій `devnotes` з комітом цієї роботи (або архів без `node_modules` і `.next`).
- Скриншоти: сторінка поста з підсвіченим пунктом «Пости»; скелетон `loading.tsx`; компонент `PostsError`; сторінка «Пост не знайдено»; вкладка Network зі статусом 404 для `/abrakadabra`.
- Скриншот виводу `npm run build` з таблицею маршрутів.
- Відповіді на контрольні питання.
