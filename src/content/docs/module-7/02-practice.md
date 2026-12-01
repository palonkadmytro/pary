---
title: "Створення проєкту Next.js, структура App Router"
description: "Створюємо блог-платформу DevNotes через create-next-app (TypeScript, ESLint, App Router, src/), розбираємо структуру проєкту і конфігураційні файли, описуємо типи даних DummyJSON, готуємо статичні пости, пишемо кореневий layout із шапкою і футером та головну сторінку зі списком карток."
type: practice
pair: 2
topic: 113
---

## Мета роботи

- Створити проєкт `devnotes` на Next.js за допомогою `create-next-app` з TypeScript, ESLint, App Router і папкою `src/`.
- Розібратися в структурі проєкту, npm-скриптах і конфігураційних файлах (`next.config.ts`, `tsconfig.json`).
- Зрозуміти роль кореневого `layout.tsx` і `page.tsx` в App Router.
- Описати TypeScript-типи для постів DummyJSON і підготувати статичні дані.
- Створити компоненти `Header`, `Footer`, `PostCard` зі стилями на CSS Modules.

## Що потрібно

| Програма | Призначення | Де взяти |
|---|---|---|
| **Node.js LTS** (20.9 або новіша, рекомендовано актуальну LTS) | Запуск Next.js і npm | [nodejs.org](https://nodejs.org) |
| **VS Code** | Редактор коду | [code.visualstudio.com](https://code.visualstudio.com) |
| **Git** | Контроль версій | [git-scm.com](https://git-scm.com) |
| **React Developer Tools** | Налагодження клієнтських компонентів | Магазин розширень браузера |
| Сучасний браузер | Chrome, Edge або Firefox | — |

**Стан проєкту:** це перша практична модуля, проєкт створюємо з нуля. Знадобляться знання React (модуль 5) і TypeScript (модуль 6).

## Короткі теоретичні відомості

**create-next-app** — офіційна утиліта для створення проєкту Next.js. Вона генерує структуру, встановлює залежності (`next`, `react`, `react-dom`, TypeScript, ESLint) і налаштовує конфігурацію.

У App Router вміст сайту визначається папкою `app/`:

| Файл | Роль |
|---|---|
| `app/layout.tsx` | **Кореневий макет** (root layout). Обов'язковий. Містить теги `<html>` і `<body>`, обгортає всі сторінки |
| `app/page.tsx` | Сторінка за адресою `/` |
| `app/globals.css` | Глобальні стилі, імпортуються в кореневий макет |
| `app/favicon.ico` | Іконка сайту (Next.js сам додасть `<link rel="icon">`) |

Як Next.js збирає відповідь на запит `/`:

```text
GET /  ──►  RootLayout({ children: <HomePage /> })  ──►  HTML
              <html><body>
                <Header />
                <main>{children}</main>   ← сюди підставляється page.tsx
                <Footer />
              </body></html>
```

На відміну від Vite-проєкту, тут **немає** `index.html` і `main.tsx` з `createRoot`: HTML-документ генерує сам Next.js з кореневого макета, а компоненти за замовчуванням є **серверними** — рендеряться в HTML на сервері.

**CSS Modules** — файли `*.module.css`, у яких назви класів автоматично стають унікальними (`card` → `PostCard_card__x7f2a`). Це вбудований у Next.js спосіб ізолювати стилі компонентів — аналог BEM, але без ручного дописування префіксів.

## Хід роботи

### Крок 1. Перевірка інструментів

```bash
node -v
npm -v
git --version
```

Next.js 16 потребує Node.js версії **20.9 або новішої**. Якщо `node -v` показує `v18…`, встановіть актуальну LTS.

### Крок 2. Створення проєкту

Перейдіть у папку з навчальними проєктами і виконайте:

```bash
npx create-next-app@latest devnotes
```

Утиліта поставить кілька запитань. Набір і формулювання питань залежать від версії; якщо з'явиться пропозиція використати рекомендовані налаштування (*recommended defaults*), оберіть **власне налаштування** (*customize*), бо нам не потрібен Tailwind. Відповідайте так:

| Питання | Відповідь | Пояснення |
|---|---|---|
| TypeScript? | **Yes** | Типізація пропсів і даних API |
| Linter? / ESLint? | **ESLint** | Перевірка коду за правилами Next.js |
| React Compiler? | **No** | Автоматична мемоізація; для навчання не вмикаємо |
| Tailwind CSS? | **No** | Стилі пишемо на CSS Modules |
| `src/` directory? | **Yes** | Код окремо від конфігурації |
| App Router? | **Yes** | Сучасний маршрутизатор |
| Turbopack? | **Yes** (якщо питають) | Швидкий збирач, у Next.js 16 — за замовчуванням |
| Customize import alias? | **No** | Залишаємо стандартний `@/*` |

Те саме — прапорцями без питань:

```bash
npx create-next-app@latest devnotes --ts --eslint --app --src-dir --no-tailwind --import-alias "@/*" --use-npm
```

Запустіть проєкт:

```bash
cd devnotes
npm run dev
```

```text
   ▲ Next.js 16.x.x (Turbopack)
   - Local:        http://localhost:3000
 ✓ Starting...
 ✓ Ready in 900ms
```

Відкрийте `http://localhost:3000` — з'явиться стартова сторінка з логотипом Next.js. Відкрийте проєкт у VS Code (`code .`).

### Крок 3. Структура проєкту

```text
devnotes/
├── .next/                 # результат dev-сервера і збірки (не комітимо)
├── node_modules/
├── public/                # статичні файли «як є»: /next.svg, /vercel.svg …
├── src/
│   └── app/
│       ├── favicon.ico
│       ├── globals.css    # глобальні стилі
│       ├── layout.tsx     # кореневий макет
│       ├── page.module.css
│       └── page.tsx       # головна сторінка (/)
├── .gitignore
├── eslint.config.mjs      # налаштування ESLint (flat config)
├── next-env.d.ts          # типи Next.js для TypeScript (генерується, не редагуємо)
├── next.config.ts         # налаштування Next.js
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

Порівняйте з `mini-shop` з модуля 5:

| Vite + React | Next.js App Router |
|---|---|
| `index.html` у корені | Немає — HTML генерується з `app/layout.tsx` |
| `src/main.jsx` з `createRoot` | Немає — точку входу створює Next.js |
| `src/App.jsx` | `src/app/page.tsx` (сторінка) + `layout.tsx` (обгортка) |
| Маршрути в коді (React Router) | Папки всередині `src/app/` |
| `dist/`, порт 5173 | `.next/`, порт 3000 |

Відкрийте згенерований `src/app/layout.tsx`. У ньому три важливі речі, які ми збережемо: об'єкт `metadata` (з нього Next.js формує `<title>` і `<meta name="description">`, детально — пара 13), підключення шрифтів Geist через `next/font/google` (шрифти завантажуються під час збирання і віддаються з вашого домену) і функція `RootLayout`, яка отримує проп `children` — сторінку поточного маршруту.

### Крок 4. npm-скрипти і конфігурація

```json title="package.json (фрагмент)"
{
  "name": "devnotes",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "next": "16.x.x",
    "react": "19.x.x",
    "react-dom": "19.x.x"
  },
  "devDependencies": {
    "eslint-config-next": "16.x.x",
    "typescript": "..."
  }
}
```

| Скрипт | Призначення |
|---|---|
| `npm run dev` | Dev-сервер з Fast Refresh на `localhost:3000` |
| `npm run build` | Production-збірка в `.next/`, генерація статичних сторінок |
| `npm run start` | Запуск зібраного застосунку (спочатку потрібен `build`) |
| `npm run lint` | Перевірка ESLint |

:::note
У старіших версіях скрипт `lint` виглядав як `next lint`. У Next.js 16 цю команду прибрано, ESLint запускається напряму. Якщо у вашому `package.json` інакше — залиште як згенерувалося.
:::

Файл `next.config.ts` поки що містить порожній об'єкт `nextConfig: NextConfig` — налаштування додаватимемо на наступних заняттях (наприклад, дозволені домени зображень на парі 14).

У `tsconfig.json` зверніть увагу на псевдонім шляху `"@/*": ["./src/*"]`: завдяки йому замість `../../components/PostCard` пишемо `@/components/PostCard` з будь-якого файлу.

### Крок 5. Очищення шаблону і глобальні стилі

Видаліть SVG-файли з `public/` — вони не знадобляться. Повністю замініть `src/app/globals.css`:

```css title="src/app/globals.css"
:root {
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-text: #0f172a;
  --color-muted: #64748b;
  --color-border: #e2e8f0;
  --color-primary: #2563eb;
  --color-primary-dark: #1d4ed8;
  --color-accent: #db2777;
  --color-tag-bg: #eff6ff;
  --radius: 12px;
  --shadow: 0 1px 3px rgb(15 23 42 / 0.08), 0 4px 12px rgb(15 23 42 / 0.04);
  --header-height: 64px;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  margin: 0;
  font-family: var(--font-geist-sans), system-ui, -apple-system, 'Segoe UI', sans-serif;
  line-height: 1.6;
  color: var(--color-text);
  background-color: var(--color-bg);
}

h1,
h2,
h3,
p {
  margin: 0;
}

a {
  color: var(--color-primary);
}

/* Обгортка для вирівнювання вмісту по центру */
.container {
  width: 100%;
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 16px;
}

/* Основний вміст займає весь вільний простір — футер притиснутий донизу */
.main {
  flex: 1;
  padding-top: 32px;
  padding-bottom: 48px;
}

.muted {
  color: var(--color-muted);
}

/* Загальні кнопки й кнопки-посилання */
.btn {
  display: inline-block;
  padding: 10px 18px;
  border: 1px solid transparent;
  border-radius: 8px;
  font: inherit;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
}

.btn--primary {
  background-color: var(--color-primary);
  color: #fff;
}

.btn--secondary {
  border-color: var(--color-border);
  background-color: var(--color-surface);
  color: var(--color-text);
}
```

Змінні `--font-geist-sans` і `--font-geist-mono` створює `next/font` у кореневому макеті — ми використовуємо їх у `font-family`.

### Крок 6. Типи даних DummyJSON

Дані постів ми братимемо з [DummyJSON](https://dummyjson.com/docs/posts). Відкрийте в браузері `https://dummyjson.com/posts/1` і подивіться на структуру відповіді:

```json
{
  "id": 1,
  "title": "His mother had always taught him",
  "body": "His mother had always taught him not to ever think of himself as better than others...",
  "tags": ["history", "american", "crime"],
  "reactions": { "likes": 192, "dislikes": 25 },
  "views": 305,
  "userId": 121
}
```

А `https://dummyjson.com/posts?limit=2` повертає список з інформацією для пагінації: `{ "posts": [...], "total": 251, "skip": 0, "limit": 2 }`.

Опишемо це типами. Створіть папку `src/lib/` і файл:

```ts title="src/lib/types.ts"
// Типи відповідей DummyJSON (https://dummyjson.com/docs/posts).
// Використовуються в усьому проєкті DevNotes.

export interface Reactions {
  likes: number;
  dislikes: number;
}

export interface Post {
  id: number;
  title: string;
  body: string;
  tags: string[];
  reactions: Reactions;
  views: number;
  userId: number;
}

/** Відповідь зі списком: /posts, /posts/search, /posts/tag/{tag} */
export interface PostsResponse {
  posts: Post[];
  total: number;
  skip: number;
  limit: number;
}

```

Типи для автора (`User`) і коментарів (`Comment`) додамо на практичній 8, коли почнемо працювати з API.

### Крок 7. Статичні дані

До практичної 8 працюємо зі статичними даними **у форматі API**, а потім замінимо їх на запити до DummyJSON. Створіть `src/data/posts.ts`:

```ts title="src/data/posts.ts"
import type { Post } from '@/lib/types';

// Статичні дані у форматі DummyJSON (https://dummyjson.com/posts).
// Тексти скорочено. На практичній 8 замінимо їх на запити до API.
export const posts: Post[] = [
  {
    id: 1, title: 'His mother had always taught him',
    body: 'His mother had always taught him not to ever think of himself as better than others. He\'d tried to live by this motto. He never looked down on those who were less fortunate.',
    tags: ['history', 'american', 'crime'],
    reactions: { likes: 192, dislikes: 25 }, views: 305, userId: 121,
  },
  {
    id: 2, title: 'He was an expert but not in a discipline',
    body: 'He was an expert but not in a discipline that anyone could fully appreciate. He knew how to hold the cone just right so that the soft server ice-cream fell into it at the precise angle.',
    tags: ['french', 'fiction', 'english'],
    reactions: { likes: 859, dislikes: 32 }, views: 4884, userId: 91,
  },
  {
    id: 3, title: 'Dave watched as the forest burned up on the hill.',
    body: 'Dave watched as the forest burned up on the hill, only a few miles from her house. The car had been hastily packed and Marta was inside trying to round up the last of the pets.',
    tags: ['magical', 'history', 'french'],
    reactions: { likes: 1448, dislikes: 39 }, views: 4152, userId: 16,
  },
  {
    id: 4, title: 'All he wanted was a candy bar.',
    body: 'All he wanted was a candy bar. It didn\'t seem like a difficult request to comprehend, but the clerk remained frozen and didn\'t seem to want to honor the request.',
    tags: ['mystery', 'english', 'american'],
    reactions: { likes: 359, dislikes: 18 }, views: 4548, userId: 47,
  },
  {
    id: 5, title: 'Hopes and dreams were dashed that day.',
    body: 'Hopes and dreams were dashed that day. It should have been expected, but it still came as a shock. The warning signs had been ignored in favor of the possibility.',
    tags: ['crime', 'mystery', 'love'],
    reactions: { likes: 119, dislikes: 30 }, views: 626, userId: 131,
  },
  {
    id: 6, title: 'Dave wasn\'t exactly sure how he had ended up',
    body: 'Dave wasn\'t exactly sure how he had ended up in this predicament. He ran through all the events that had lead to this current situation and it still didn\'t make sense.',
    tags: ['english', 'classic', 'american'],
    reactions: { likes: 15, dislikes: 8 }, views: 38, userId: 98,
  },
];
```

:::note
Числа `reactions` і `views` в API з часом можуть відрізнятися від наведених — для статичних даних це неважливо. Головне — **структура** збігається з типом `Post`, тож TypeScript підкаже, якщо ви помилитеся в назві поля.
:::

### Крок 8. Компоненти Header і Footer

Створіть папку `src/components/`. Домовленість проєкту DevNotes: **кожен компонент — файл `.tsx` і поруч однойменний `.module.css`**.

```tsx title="src/components/Header.tsx"
import Link from 'next/link';
import styles from './Header.module.css';

const navItems = [
  { href: '/', label: 'Головна' },
  { href: '/posts', label: 'Пости' },
  { href: '/about', label: 'Про проєкт' },
];

export default function Header() {
  return (
    <header className={styles.header}>
      <div className={`container ${styles.inner}`}>
        <Link href="/" className={styles.logo}>
          {'</>'} DevNotes
        </Link>

        <nav aria-label="Головне меню">
          <ul className={styles.nav}>
            {navItems.map((item) => (
              <li key={item.href}>
                <Link href={item.href} className={styles.link}>
                  {item.label}
                </Link>
              </li>
            ))}
          </ul>
        </nav>
      </div>
    </header>
  );
}
```

- шапка — **серверний** компонент: у ній немає стану й обробників. Підсвічування активного пункту меню додамо на практичній 4 окремим клієнтським компонентом `NavLink`;
- `Link` з `next/link` — аналог `<a>`, але перехід відбувається **без перезавантаження сторінки**, а сторінки, на які ведуть видимі посилання, Next.js завантажує заздалегідь (prefetch) у production;
- `styles.header` — назва класу з CSS Module; глобальний клас `container` пишемо рядком;
- `{'</>'}` — символи `<` і `>` у JSX потрібно передавати як рядок.

```css title="src/components/Header.module.css"
.header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-height: var(--header-height);
}

.logo {
  font-family: var(--font-geist-mono), monospace;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-text);
  text-decoration: none;
}

.nav {
  display: flex;
  gap: 4px;
  margin: 0;
  padding: 0;
  list-style: none;
}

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
```

```tsx title="src/components/Footer.tsx"
import styles from './Footer.module.css';

export default function Footer() {
  return (
    <footer className={styles.footer}>
      <div className="container">
        © {new Date().getFullYear()} DevNotes · Дані:{' '}
        <a href="https://dummyjson.com" target="_blank" rel="noreferrer">DummyJSON</a>
      </div>
    </footer>
  );
}
```

```css title="src/components/Footer.module.css"
.footer {
  padding: 20px 0;
  border-top: 1px solid var(--color-border);
  background-color: var(--color-surface);
  color: var(--color-muted);
  font-size: 0.875rem;
}
```

Зовнішнє посилання на DummyJSON — звичайний `<a>`: `Link` потрібен лише для переходів **усередині** застосунку.

### Крок 9. Кореневий layout

Повністю замініть `src/app/layout.tsx`:

```tsx title="src/app/layout.tsx"
import type { Metadata } from 'next';
import { Geist, Geist_Mono } from 'next/font/google';
import Header from '@/components/Header';
import Footer from '@/components/Footer';
import './globals.css';

const geistSans = Geist({
  variable: '--font-geist-sans',
  subsets: ['latin', 'cyrillic'],
});

const geistMono = Geist_Mono({
  variable: '--font-geist-mono',
  subsets: ['latin'],
});

export const metadata: Metadata = {
  title: {
    default: 'DevNotes — блог для розробників',
    template: '%s | DevNotes',
  },
  description: 'Навчальна блог-платформа на Next.js і DummyJSON.',
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="uk">
      <body className={`${geistSans.variable} ${geistMono.variable}`}>
        <Header />
        <main className="container main">{children}</main>
        <Footer />
      </body>
    </html>
  );
}
```

Що змінилося:

- `lang="uk"` — мова документа для браузера, скрінрідерів і пошукових систем;
- `subsets: ['latin', 'cyrillic']` — щоб українські літери теж відображалися шрифтом Geist. Якщо під час збирання з'явиться помилка, що набір `cyrillic` недоступний для цього шрифту, залиште лише `'latin'` — кирилиця відобразиться резервним системним шрифтом;
- `title.template` — дочірні сторінки задаватимуть лише свою частину заголовка, а `| DevNotes` додасться автоматично (знадобиться на практичній 4);
- шапка і футер тепер є на **кожній** сторінці сайту, а `children` — змінна частина.

:::caution
Кореневий макет — єдине місце, де пишуть `<html>` і `<body>`. Не додавайте їх у сторінки чи вкладені макети, і не створюйте вручну `<head>` для `<title>` — для цього є `metadata`.
:::

### Крок 10. Компонент PostCard

```tsx title="src/components/PostCard.tsx"
import Link from 'next/link';
import type { Post } from '@/lib/types';
import styles from './PostCard.module.css';

interface PostCardProps {
  post: Post;
}

export default function PostCard({ post }: PostCardProps) {
  const { id, title, body, tags, reactions, views } = post;

  return (
    <article className={styles.card}>
      <ul className={styles.tags} aria-label="Теги">
        {tags.map((tag) => (
          <li key={tag} className={styles.tag}>
            #{tag}
          </li>
        ))}
      </ul>

      <h2 className={styles.title}>
        <Link href={`/posts/${id}`}>{title}</Link>
      </h2>

      <p className={styles.excerpt}>{body}</p>

      <footer className={styles.meta}>
        <span title="Подобається">👍 {reactions.likes}</span>
        <span title="Не подобається">👎 {reactions.dislikes}</span>
        <span title="Перегляди">👁 {views}</span>
      </footer>
    </article>
  );
}
```

- Тип пропсів `PostCardProps` описано інтерфейсом — TypeScript не дозволить передати об'єкт без `title` чи з полем `likes` замість `reactions.likes`;
- посилання веде на `/posts/1`, `/posts/2`… Таких сторінок ще немає — створимо на практичній 4.

```css title="src/components/PostCard.module.css"
.card {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.tag {
  padding: 2px 8px;
  border-radius: 999px;
  background-color: var(--color-tag-bg);
  color: var(--color-primary);
  font-size: 0.75rem;
  font-weight: 600;
}

.title {
  font-size: 1.15rem;
  line-height: 1.35;
}

.title a {
  color: var(--color-text);
  text-decoration: none;
}

.title a:hover {
  color: var(--color-primary);
}

.excerpt {
  display: -webkit-box;
  overflow: hidden;
  -webkit-line-clamp: 3; /* не більше трьох рядків тексту */
  -webkit-box-orient: vertical;
  color: var(--color-muted);
  font-size: 0.95rem;
}

.meta {
  display: flex;
  gap: 16px;
  margin-top: auto; /* притискає рядок статистики до низу картки */
  color: var(--color-muted);
  font-size: 0.85rem;
}
```

### Крок 11. Головна сторінка

Повністю замініть `src/app/page.tsx`:

```tsx title="src/app/page.tsx"
import Link from 'next/link';
import PostCard from '@/components/PostCard';
import { posts } from '@/data/posts';
import styles from './page.module.css';

export default function HomePage() {
  // Три останні пости: більший id — новіший пост
  const latest = posts.toSorted((a, b) => b.id - a.id).slice(0, 3);

  return (
    <>
      <section className={styles.hero}>
        <h1 className={styles.heroTitle}>Нотатки розробників</h1>
        <p className={styles.heroText}>
          Короткі історії, поради та думки. Навчальний проєкт на Next.js App Router.
        </p>
        <Link href="/posts" className="btn btn--secondary">
          Усі пости →
        </Link>
      </section>

      <section>
        <h2 className={styles.sectionTitle}>Останні пости</h2>
        <div className={styles.grid}>
          {latest.map((post) => (
            <PostCard key={post.id} post={post} />
          ))}
        </div>
      </section>
    </>
  );
}
```

Повністю замініть вміст `src/app/page.module.css` — це стилі лише головної сторінки:

```css title="src/app/page.module.css"
.hero {
  margin-bottom: 40px;
  padding: 40px 32px;
  border-radius: var(--radius);
  background: linear-gradient(135deg, #1e3a8a, var(--color-primary));
  color: #fff;
}

.heroTitle {
  margin-bottom: 12px;
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  line-height: 1.2;
}

.heroText {
  max-width: 560px;
  margin-bottom: 24px;
  opacity: 0.9;
}

.sectionTitle {
  margin-bottom: 16px;
  font-size: 1.5rem;
}

/* Адаптивна сітка: стільки колонок по 280px+, скільки влізе */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}
```

Збережіть усі файли. На `http://localhost:3000` мають бути шапка з логотипом і меню, синій банер, три картки останніх постів (id 6, 5, 4) і футер унизу.

`toSorted` повертає **новий** масив і не змінює вихідний `posts` — пам'ятаємо правило незмінності даних з модуля 5.

:::caution[Якщо щось не працює]
- **`Module not found: Can't resolve '@/components/PostCard'`** — перевірте назву і регістр файлу та те, що папка `components` лежить у `src/`, а не в корені.
- **`Property 'xxx' does not exist on type`** — ви звернулися до поля, якого немає в типі `Post` (наприклад, `post.likes` замість `post.reactions.likes`).
- **Помилка про `<html>` або `<body>`** — ці теги мають бути лише в `src/app/layout.tsx`.
- **Клік по «Пости» або картці показує 404** — це очікувано: сторінок `/posts` і `/about` ще немає.
:::

### Крок 12. Серверний компонент: що потрапило в браузер

Відкрийте DevTools → **Network**, оновіть сторінку і клацніть на перший запит (документ `localhost`). На вкладці **Response** (або **Preview**) видно **готовий HTML** з назвами постів — на відміну від `<div id="root"></div>` у Vite-проєкті.

Серверний компонент `HomePage` виконався на сервері, і в браузер прийшов уже готовий результат. Як перевірити, де саме виконується компонент, з'ясуємо на практичній 6.

### Крок 13. Production-збірка

Зупиніть dev-сервер (`Ctrl+C`) і виконайте:

```bash
npm run build
```

```text
   ▲ Next.js 16.x.x (Turbopack)
   Creating an optimized production build ...
 ✓ Compiled successfully
 ✓ Generating static pages (4/4)

Route (app)
┌ ○ /
└ ○ /_not-found

○  (Static)  prerendered as static content
```

Позначка `○` біля `/` — головна сторінка **згенерована статично** (SSG) під час збирання: вона не читає cookies чи параметри запиту, а дані беруться з файлу. Маршрут `/_not-found` — стандартна сторінка 404.

Запустіть зібрану версію командою `npm run start` і відкрийте `http://localhost:3000`: сторінка та сама, але її HTML уже готовий і віддається без рендеру. Наостанок перевірте код: `npm run lint`.

### Крок 14. Коміт результату

`create-next-app` уже ініціалізував Git-репозиторій і створив `.gitignore` (з `.next`, `node_modules`, `.env*`). Зробіть коміт:

```bash
git add .
git commit -m "P2: Next.js project, root layout, header/footer, PostCard, home page"
```

За бажанням створіть репозиторій `devnotes` на GitHub і виконайте `git remote add origin ...` та `git push -u origin main` — на парі 14 він знадобиться для деплою на Vercel.

**Результат роботи:** проєкт `devnotes` запускається командою `npm run dev` і показує головну сторінку з шапкою, банером, трьома картками постів і футером. Структура `src/`:

```text
src/
├── app/
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   ├── page.module.css
│   └── page.tsx
├── components/
│   ├── PostCard.module.css
│   ├── PostCard.tsx
│   ├── Footer.module.css
│   ├── Footer.tsx
│   ├── Header.module.css
│   └── Header.tsx
├── data/
│   └── posts.ts
└── lib/
    └── types.ts
```

## Завдання для самостійного виконання

1. ★ Додайте в `src/data/posts.ts` ще два пости з API (`https://dummyjson.com/posts/7`, `.../posts/8`), скоротивши `body`. Переконайтеся, що TypeScript не показує помилок.
2. ★ Під банером на головній виведіть рядок статистики: «Постів: N · Переглядів: M», де M — сума `views` усіх постів (`reduce`). Відформатуйте число через `new Intl.NumberFormat('uk-UA')`, щоб отримати «14 553», а не «14553».
3. ★★ Створіть компонент `TagBadge` (`src/components/TagBadge.tsx` + `.module.css`) з пропсом `tag: string` і використайте його в `PostCard` замість `<li className={styles.tag}>`.
4. ★★ На головній під «Останні пости» додайте секцію «Популярне»: два пости з найбільшою кількістю `reactions.likes`. Подумайте, як не дублювати розмітку сітки (до цього питання повернемося на практичній 6).
5. ★★★ Замініть у `metadata` кореневого макета `description` і подивіться в DevTools → Elements, як змінився `<head>`. Потім додайте в `src/app/` файл `icon.svg` з власною іконкою (наприклад, символи `</>`) і з'ясуйте з документації, як Next.js підключає іконки за назвою файлу (File-based Metadata).

## Контрольні питання

1. Які файли в App Router обов'язкові? Чому в проєкті немає `index.html`?
2. Що таке кореневий макет? Які теги можуть бути лише в ньому?
3. Що означає `children` у `RootLayout` і що туди підставляє Next.js?
4. Для чого псевдонім `@/*` у `tsconfig.json`?
5. Чим `npm run dev` відрізняється від `npm run build` + `npm run start`?
6. Чим CSS Modules відрізняються від глобальних стилів? Як підключити клас з модуля і глобальний клас одночасно?
7. Чому для внутрішніх посилань використовують `Link`, а не `<a>`? Коли `<a>` все ж доречний?
8. Чому `console.log` у компоненті `HomePage` виводиться в терміналі?
9. Що означає позначка `○` біля маршруту `/` у виводі `next build`?
10. Навіщо описувати типи `Post` і `PostsResponse` ще до того, як ми почали робити запити до API?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–14 і переконайтеся, що `npm run build` і `npm run lint` проходять без помилок.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Подумайте і запишіть: які сторінки знадобляться блогу (`/posts`, сторінка поста, «Про проєкт» тощо)? Намалюйте текстом дерево папок `src/app/` для них — перевіримо на лекції 3.

## Що здати

- Посилання на GitHub-репозиторій `devnotes` (або архів без `node_modules` і `.next`) з комітом цієї роботи.
- Скриншот головної сторінки в браузері.
- Скриншот виводу `npm run build` з таблицею маршрутів.
- Відповіді на контрольні питання.
