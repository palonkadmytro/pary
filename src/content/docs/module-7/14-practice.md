---
title: "Деплой і перевірка SEO / продуктивності"
description: "Підсумкова робота модуля: доводимо DevNotes до production — метадані і generateMetadata, Open Graph з генерованими зображеннями, JSON-LD, sitemap і robots, next/image і next/font, перевірка production-збірки, деплой на Vercel зі змінними середовища та звіт Lighthouse."
type: practice
pair: 14
topic: 125
---

## Мета роботи

- Налаштувати глобальні метадані застосунку: `metadataBase`, шаблон заголовків, опис, Open Graph, `viewport`.
- Реалізувати `generateMetadata` для сторінки поста і закрити від індексації службові сторінки.
- Згенерувати OG-зображення через `opengraph-image.tsx` і додати структуровані дані JSON-LD.
- Створити `sitemap.ts` і `robots.ts`.
- Замінити `<img>` на `next/image` і підключити шрифти через `next/font` з підтримкою кирилиці.
- Перевірити production-збірку локально, розгорнути DevNotes на Vercel і налаштувати змінні середовища.
- Провести аудит Lighthouse, виправити знайдені проблеми та оформити звіт.
- Перевірити, що в підсумковому проєкті працюють усі можливості, створені впродовж модуля.

## Що потрібно

| Програма / сервіс | Призначення |
|---|---|
| Node.js LTS, VS Code, Git | Як і на попередніх роботах |
| Акаунт **GitHub** з репозиторієм `devnotes` | Джерело коду для Vercel |
| Акаунт **Vercel** (тариф Hobby, вхід через GitHub) | Хостинг застосунку |
| Google Chrome | Lighthouse у DevTools |
| Проєкт `devnotes` після практичної 12 | Основа для цієї роботи |

**Стан проєкту після практичної 12.** DevNotes має сторінки `/`, `/posts` (пошук і пагінація), `/posts/[id]` (пост, автор, коментарі в `Suspense`, форма коментаря через Server Action), `/about` (з блоком `TechStack` зі зірками GitHub), `/login` і захищену `/admin`. Дані беруться з DummyJSON через серверний модуль `src/lib/api.ts` (`apiFetch`, `getPosts`, `getLatestPosts`, `getPostById`, `getUser`, `getPostComments`, `createComment`, а з практичної 12 — `findPosts`, `findPostById`, `createPost`); власний API — `src/app/api/posts/route.ts` і `src/app/api/posts/[id]/route.ts`; захист `/admin` — у `src/middleware.ts` (у Next.js 16 — `src/proxy.ts`); секрети — у `.env.local` (`ADMIN_PASSWORD`, `GITHUB_TOKEN`). Шрифти Geist і базовий `metadata` з шаблоном заголовка є в `src/app/layout.tsx` з практичної 2.

:::note
Це підсумкова робота модуля. Якщо якась із попередніх практичних не завершена, спершу доведіть її до робочого стану: на захисті перевірятиметься весь проєкт (див. чек-лист у кроці 11).
:::

## Короткі теоретичні відомості

Робота складається з трьох частин:

```text
1. SEO і метадані      metadata, generateMetadata, Open Graph, JSON-LD, sitemap, robots
2. Продуктивність      next/image, next/font, preload LCP-зображення
3. Production          next build → next start → Lighthouse → Vercel → Lighthouse ще раз
```

Нагадування з лекції 13:

| Інструмент | Де | Результат |
|---|---|---|
| `export const metadata` | `layout.tsx`, `page.tsx` (серверні) | `<title>`, `<meta>` |
| `export async function generateMetadata` | Динамічні сторінки | Метадані з даних |
| `opengraph-image.tsx` | Тека маршруту | PNG 1200×630 і `og:image` |
| `sitemap.ts`, `robots.ts` | Корінь `app/` | `/sitemap.xml`, `/robots.txt` |
| `next/image` | Будь-який компонент | Оптимізоване зображення без CLS |
| `next/font` | Кореневий layout | Шрифти з власного домену без стрибків тексту |

Цільові показники для цієї роботи: **Lighthouse ≥ 90** у категоріях Performance, Accessibility, Best Practices і **100** у SEO (мобільний режим, production-версія).

## Хід роботи

### Крок 1. Базова адреса сайту

Метаданим, sitemap і robots потрібна абсолютна адреса сайту. Локально це `http://localhost:3000`, на Vercel — домен production. Винесемо її в один модуль:

```ts title="src/lib/site.ts"
export const SITE_NAME = 'DevNotes';
export const SITE_DESCRIPTION =
  'DevNotes — блог-платформа з короткими нотатками розробників про технології, історію і життя.';

/**
 * Адреса сайту:
 * 1) NEXT_PUBLIC_SITE_URL — задаємо вручну (власний домен);
 * 2) VERCEL_PROJECT_PRODUCTION_URL — Vercel задає автоматично (без https://);
 * 3) localhost — під час розробки.
 */
export const SITE_URL =
  process.env.NEXT_PUBLIC_SITE_URL ??
  (process.env.VERCEL_PROJECT_PRODUCTION_URL
    ? `https://${process.env.VERCEL_PROJECT_PRODUCTION_URL}`
    : 'http://localhost:3000');

/** Обрізає текст до maxLength символів по межі слова — для description */
export function excerpt(text: string, maxLength = 155): string {
  if (text.length <= maxLength) return text;
  return text.slice(0, text.lastIndexOf(' ', maxLength)) + '…';
}
```

Опис до 155–160 символів — оптимальна довжина: довший текст пошуковик обріже у видачі.

### Крок 2. Шрифти через next/font

Шрифти Geist уже підключені через `next/font/google` (практична 2). Перевіримо, що вони налаштовані оптимально. Відкрийте `src/app/layout.tsx`:

```tsx title="src/app/layout.tsx (шрифти)"
import { Geist, Geist_Mono } from 'next/font/google';

const geistSans = Geist({
  variable: '--font-geist-sans',
  subsets: ['latin', 'cyrillic'],
  display: 'swap', // текст видно одразу, навіть поки шрифт завантажується
});

const geistMono = Geist_Mono({
  variable: '--font-geist-mono',
  subsets: ['latin', 'cyrillic'],
  display: 'swap',
});
```

- `display: 'swap'` — додає `font-display: swap`: браузер спершу показує текст запасним шрифтом, а `next/font` підбирає для нього `size-adjust`, тож заміна майже не зсуває текст (CLS).
- Якщо `next build` повідомляє, що набір `cyrillic` для шрифту недоступний, замініть його на шрифт з гарантованою кирилицею — `Inter` і `JetBrains_Mono` з того самого `next/font/google` (назви CSS-змінних залиште `--font-geist-sans` і `--font-geist-mono`, тоді `globals.css` змінювати не доведеться).

Перевірте: DevTools → **Network**, фільтр **Font** — файли `.woff2` завантажуються з `localhost:3000/_next/static/media/...`, а не з `fonts.gstatic.com`. Наведіть курсор на український текст і в **Elements → Computed → Rendered Fonts** переконайтеся, що кирилиця відображається шрифтом Geist (або Inter), а не системним.

### Крок 3. Глобальні метадані

Розширте об'єкт `metadata` з практичної 2 і додайте експорт `viewport`:

```tsx title="src/app/layout.tsx (метадані)"
import type { Metadata, Viewport } from 'next';
import { SITE_DESCRIPTION, SITE_NAME, SITE_URL } from '@/lib/site';

export const metadata: Metadata = {
  metadataBase: new URL(SITE_URL),
  title: {
    default: `${SITE_NAME} — нотатки розробників`,
    template: `%s | ${SITE_NAME}`,
  },
  description: SITE_DESCRIPTION,
  applicationName: SITE_NAME,
  openGraph: {
    type: 'website',
    siteName: SITE_NAME,
    locale: 'uk_UA',
    title: SITE_NAME,
    description: SITE_DESCRIPTION,
  },
  twitter: { card: 'summary_large_image' },
};

export const viewport: Viewport = {
  themeColor: [
    { media: '(prefers-color-scheme: light)', color: '#ffffff' },
    { media: '(prefers-color-scheme: dark)', color: '#0b0f19' },
  ],
};
```

:::caution[Не задавайте canonical у кореневому layout]
Метадані успадковуються всіма вкладеними сторінками. Якщо в кореневому layout написати `alternates: { canonical: '/' }`, то кожна сторінка без власного canonical «скаже» пошуковику, що вона — копія головної. Тому canonical і `openGraph.url` задаємо на рівні конкретних сторінок. Для головної додайте в `src/app/page.tsx`: `export const metadata = { alternates: { canonical: '/' } };`.
:::

Тепер задайте метадані статичних сторінок. Завдяки шаблону достатньо короткого заголовка:

```tsx title="src/app/posts/page.tsx (додати)"
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Усі пости',
  description: 'Стрічка нотаток DevNotes: пошук за текстом, теги, пагінація.',
  alternates: { canonical: '/posts' },
};
```

```tsx title="src/app/about/page.tsx (додати)"
export const metadata = {
  title: 'Про проєкт',
  description: 'Навчальний проєкт DevNotes на Next.js: технології, архітектура, автор.',
  alternates: { canonical: '/about' },
};
```

:::caution[Сторінка зі searchParams]
`/posts?page=2&q=love` — це та сама сторінка з іншими параметрами. Канонічна адреса `/posts` підказує пошуковику, яку версію вважати основною, і не дає «розпорошити» рейтинг між десятками URL.
:::

Службові сторінки закриємо від індексації. Створіть layout для адмінки (і додайте такий самий експорт у `src/app/login/page.tsx`):

```tsx title="src/app/admin/layout.tsx"
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Адмін-панель',
  robots: { index: false, follow: false },
};

export default function AdminLayout({ children }: { children: React.ReactNode }) {
  return children;
}
```

Відкрийте `/about` і перегляньте **Elements → `<head>`**: має бути `<title>Про проєкт | DevNotes</title>`, `<meta name="description">`, `<link rel="canonical" href="http://localhost:3000/about">` і теги `og:*`.

### Крок 4. generateMetadata для поста

Відкрийте `src/app/posts/[id]/page.tsx` і додайте функцію над компонентом сторінки:

```tsx title="src/app/posts/[id]/page.tsx (додати)"
import type { Metadata } from 'next';
import { getPostById } from '@/lib/api';
import { SITE_NAME, excerpt } from '@/lib/site';

// тип Props зі сторінки: { params: Promise<{ id: string }> }

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params;
  // Для неіснуючого id getPostById викликає notFound() — покажеться not-found.tsx
  const post = await getPostById(Number(id));

  const description = excerpt(post.body);

  return {
    title: post.title,
    description,
    keywords: post.tags,
    alternates: { canonical: `/posts/${id}` },
    openGraph: {
      type: 'article',
      url: `/posts/${id}`,
      siteName: SITE_NAME,
      title: post.title,
      description,
      tags: post.tags,
    },
    twitter: { card: 'summary_large_image', title: post.title, description },
  };
}
```

`getPostById` тепер викликається і тут, і в компоненті сторінки. Переконайтеся в журналі запитів у терміналі (`logging.fetches` з практичної 8), що до DummyJSON іде **один** запит на пост — Next.js мемоізує однакові `fetch` у межах рендеру.

:::tip[Якщо функція не використовує fetch]
Мемоізація стосується лише `fetch`. Якщо ваша функція отримує дані інакше (наприклад, через SDK чи ORM), обгорніть її: `import { cache } from 'react'; export const getPostById = cache(async (id: number) => { ... });`
:::

Перевірте заголовки вкладок на кількох постах (`/posts/1`, `/posts/15`) і на неіснуючому `/posts/99999` — там сторінка 404, для якої Next.js сам додає `<meta name="robots" content="noindex">`.

### Крок 5. Генеровані OG-зображення

Спершу — загальне зображення для всього сайту. Файл у корені `app/` застосовується до всіх сторінок, які не мають власного:

```tsx title="src/app/opengraph-image.tsx"
import { ImageResponse } from 'next/og';

export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';
export const alt = 'DevNotes — notes for developers';

export default function Image() {
  return new ImageResponse(
    (
      <div
        style={{
          width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
          justifyContent: 'center', alignItems: 'center',
          background: 'linear-gradient(135deg, #0b0f19 0%, #312e81 100%)', color: '#fff',
        }}
      >
        <div style={{ fontSize: 96, fontWeight: 800 }}>DevNotes</div>
        <div style={{ fontSize: 36, opacity: 0.8 }}>Short notes for curious developers</div>
      </div>
    ),
    size,
  );
}
```

Тепер — окреме зображення для кожного поста:

```tsx title="src/app/posts/[id]/opengraph-image.tsx"
import { ImageResponse } from 'next/og';
import { findPostById } from '@/lib/api';

export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';
export const alt = 'DevNotes post cover';

export default async function Image({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const post = await findPostById(Number(id)); // Post або null, без notFound()

  return new ImageResponse(
    (
      <div
        style={{
          width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
          justifyContent: 'space-between', padding: 80, background: '#0b0f19', color: '#fff',
        }}
      >
        <div style={{ fontSize: 32, color: '#a5b4fc' }}>DevNotes · post #{id}</div>
        <div style={{ fontSize: 68, fontWeight: 700, lineHeight: 1.15 }}>
          {post?.title ?? 'Post not found'}
        </div>
        <div style={{ display: 'flex', gap: 16, fontSize: 28 }}>
          {(post?.tags ?? []).map((tag) => (
            <span key={tag} style={{ padding: '6px 18px', borderRadius: 999, background: '#312e81' }}>
              #{tag}
            </span>
          ))}
          <span style={{ marginLeft: 'auto' }}>♥ {post?.reactions.likes ?? 0}</span>
        </div>
      </div>
    ),
    size,
  );
}
```

Відкрийте в браузері `http://localhost:3000/opengraph-image` і `http://localhost:3000/posts/1/opengraph-image` — побачите PNG-картинки. У `<head>` сторінки `/posts/1` з'явилися `og:image`, `og:image:width`, `og:image:height`, `og:image:alt` і такі самі `twitter:image`.

:::caution[Кирилиця в ImageResponse]
Вбудований шрифт `ImageResponse` підтримує лише латиницю, тому тексти на зображеннях — англійською (заголовки постів DummyJSON теж англійські). Для українських написів потрібно завантажити файл шрифту з кирилицею (`.ttf` або `.woff`) і передати його через опцію `fonts` другого аргументу — це самостійне завдання 4.
:::

### Крок 6. Структуровані дані JSON-LD

Створіть невеликий універсальний компонент:

```tsx title="src/components/JsonLd.tsx"
type Props = { data: Record<string, unknown> };

/** Вставляє структуровані дані schema.org у сторінку */
export default function JsonLd({ data }: Props) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data).replace(/</g, '\\u003c') }}
    />
  );
}
```

Використайте його на сторінці поста (у компоненті `PostPage`, після отримання `post` і автора):

```tsx title="src/app/posts/[id]/page.tsx (фрагмент)"
import JsonLd from '@/components/JsonLd';
import { SITE_NAME, SITE_URL } from '@/lib/site';

// ...усередині PostPage:
const author = await getUser(post.userId); // User або null

return (
  <article className="post">
    <JsonLd
      data={{
        '@context': 'https://schema.org',
        '@type': 'BlogPosting',
        headline: post.title,
        articleBody: post.body,
        keywords: post.tags.join(', '),
        url: `${SITE_URL}/posts/${post.id}`,
        image: `${SITE_URL}/posts/${post.id}/opengraph-image`,
        author: author
          ? { '@type': 'Person', name: `${author.firstName} ${author.lastName}` }
          : undefined,
        publisher: { '@type': 'Organization', name: SITE_NAME },
      }}
    />
    {/* заголовок, текст, LikeButton, коментарі — як раніше */}
  </article>
);
```

Автор уже завантажується для `AuthorCard` (практична 8), тож повторний виклик `getUser` не створить другого запиту — його також мемоізує `fetch`.

### Крок 7. next/image: аватар автора і банер

Дозвольте домен DummyJSON для оптимізації зображень. Відкрийте `next.config.ts` і додайте розділ `images` поруч із `logging` з практичної 8:

```ts title="next.config.ts"
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  logging: { fetches: { fullUrl: true } },
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'dummyjson.com', pathname: '/icon/**' },
      { protocol: 'https', hostname: 'dummyjson.com', pathname: '/image/**' },
    ],
    formats: ['image/avif', 'image/webp'],
  },
};

export default nextConfig;
```

Після зміни `next.config.ts` перезапустіть dev-сервер.

Тепер замініть звичайний `<img>` у компоненті `AuthorCard` з практичної 8 на `Image`. Поле `image` автора DummyJSON має вигляд `https://dummyjson.com/icon/emilys/128`:

```tsx title="src/components/AuthorCard.tsx"
import Image from 'next/image';
import type { User } from '@/lib/types';
import styles from './AuthorCard.module.css';

export default function AuthorCard({ author }: { author: User }) {
  const fullName = `${author.firstName} ${author.lastName}`;

  return (
    <div className={styles.author}>
      {/* alt="" — ім'я вже є текстом поруч */}
      <Image src={author.image} alt="" width={40} height={40} className={styles.avatar} />
      <div>
        <p className={styles.name}>{fullName}</p>
        <p className="muted">@{author.username}</p>
      </div>
    </div>
  );
}
```

Стилі `AuthorCard.module.css` залишаються без змін, а попередження ESLint про `<img>` зникло.

Тепер банер головної сторінки — найбільший елемент над згином, тобто кандидат на **LCP**. DummyJSON уміє генерувати картинки-заглушки потрібного розміру:

```tsx title="src/app/page.tsx (фрагмент)"
import Image from 'next/image';
import styles from './page.module.css';

<section className={styles.hero}>
  <Image
    src="https://dummyjson.com/image/1200x400/312e81/ffffff?text=DevNotes&fontSize=72"
    alt="Банер DevNotes"
    width={1200}
    height={400}
    sizes="(max-width: 1200px) 100vw, 1200px"
    preload
    className={styles.heroImage}
  />
  <h1>Нотатки розробників</h1>
</section>
```

```css title="src/app/page.module.css (додати)"
.heroImage {
  width: 100%;
  height: auto;
  border-radius: 16px;
}
```

:::caution[Версія Next.js]
Проп `preload` з'явився в Next.js 16 і замінив `priority`. Якщо `npm ls next` показує 15.x, пишіть `priority` замість `preload`.
:::

Перевірте в DevTools → **Network**, фільтр **Img**:

- адреси зображень мають вигляд `/_next/image?url=...&w=1200&q=75` — це сервер оптимізації Next.js;
- у колонці **Type** — `avif` або `webp`, а не `png`;
- звузьте вікно до мобільного розміру і перезавантажте сторінку — параметр `w=` у запиті банера зменшиться (працюють `srcset` і `sizes`);
- у `<head>` з'явився `<link rel="preload" as="image" ...>` для банера.

:::note
Якщо аватар не відображається і в терміналі є помилка про невідомий формат або SVG, додайте до цього `Image` проп `unoptimized` — зображення відобразиться без перетворення. Решта оптимізацій (розміри, ліниве завантаження) збережуться.
:::

### Крок 8. sitemap.ts і robots.ts

Спершу додайте в `src/lib/api.ts` функцію за зразком `getPopularPostIds` з практичної 8:

```ts title="src/lib/api.ts (додати)"
/** id усіх постів: limit=0 — без обмеження, select=id — лише потрібне поле */
export async function getAllPostIds() {
  const data = await apiFetch<{ posts: { id: number }[] }>('/posts?limit=0&select=id', {
    revalidate: 24 * HOUR,
    tags: ['posts'],
  });
  return data?.posts.map((p) => p.id) ?? [];
}
```

```ts title="src/app/sitemap.ts"
import type { MetadataRoute } from 'next';
import { getAllPostIds } from '@/lib/api';
import { SITE_URL } from '@/lib/site';

export const revalidate = 86400; // перегенеровувати раз на добу

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const ids = await getAllPostIds();

  const staticPages: MetadataRoute.Sitemap = [
    { url: SITE_URL, changeFrequency: 'daily', priority: 1 },
    { url: `${SITE_URL}/posts`, changeFrequency: 'daily', priority: 0.8 },
    { url: `${SITE_URL}/about`, changeFrequency: 'yearly', priority: 0.3 },
  ];

  const postPages: MetadataRoute.Sitemap = ids.map((id) => ({
    url: `${SITE_URL}/posts/${id}`,
    changeFrequency: 'weekly',
    priority: 0.6,
  }));

  return [...staticPages, ...postPages];
}
```

```ts title="src/app/robots.ts"
import type { MetadataRoute } from 'next';
import { SITE_URL } from '@/lib/site';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: '*',
        allow: '/',
        disallow: ['/admin', '/login', '/api/'],
      },
    ],
    sitemap: `${SITE_URL}/sitemap.xml`,
  };
}
```

Відкрийте `http://localhost:3000/sitemap.xml` (понад 250 адрес `<url>`) і `http://localhost:3000/robots.txt`:

```text
User-Agent: *
Allow: /
Disallow: /admin
Disallow: /login
Disallow: /api/

Sitemap: http://localhost:3000/sitemap.xml
```

### Крок 9. Production-збірка і локальний Lighthouse

Зупиніть dev-сервер і зберіть production-версію:

```bash
npm run lint
npm run build
npm start
```

У виводі `next build` зверніть увагу на позначки маршрутів: `/`, `/about`, `/robots.txt`, `/sitemap.xml` мають бути статичними (`○`), `/posts/[id]` — SSG (`●`) з переліком згенерованих шляхів, `/posts` і API — динамічними (`ƒ`). Запишіть значення **First Load JS** для `/` і `/posts/[id]`.

Відкрийте `http://localhost:3000` у вікні **інкогніто** → DevTools → вкладка **Lighthouse**:

1. **Mode:** Navigation; **Device:** Mobile; **Categories:** усі чотири.
2. Натисніть **Analyze page load**.
3. Повторіть для `/posts` і `/posts/1`.

Типові зауваження і як їх виправити:

| Зауваження Lighthouse | Причина | Виправлення |
|---|---|---|
| *Largest Contentful Paint image was lazily loaded* | LCP-зображення без `preload` | Додати `preload` (або `priority` у Next.js 15) |
| *Image elements do not have explicit width and height* | Звичайний `<img>` | Замінити на `next/image` |
| *Background and foreground colors do not have a sufficient contrast ratio* | Світло-сірий текст | Темніший колір; контраст ≥ 4.5:1 |
| *Form elements do not have associated labels* | `input` без `label` або `aria-label` | Додати `<label htmlFor>` або `aria-label` |
| *Links do not have a discernible name* | Посилання-іконка без тексту | `aria-label` на посиланні |
| *Heading elements are not in a sequentially-descending order* | `h1` → `h3` без `h2` | Виправити рівні заголовків |
| *Document does not have a meta description* | Немає `description` | Перевірити `metadata` сторінки |
| *Browser errors were logged to the console* | Помилки гідратації, 404 ресурсів | Відкрити Console і виправити |

Виправте знайдені проблеми, знову виконайте `npm run build && npm start` і повторіть аудит. Збережіть звіти: у Lighthouse меню **⋮ → Save as HTML**.

### Крок 10. Деплой на Vercel

**1. Підготовка репозиторію.** Переконайтеся, що `.env.local` не потрапив у Git, і відправте код:

```bash
git status            # .env.local не повинен бути в списку
git add .
git commit -m "P14: metadata, OG images, sitemap, robots, next/image, next/font"
git push origin main
```

**2. Імпорт проєкту.** На [vercel.com](https://vercel.com) → **Add New… → Project** → оберіть репозиторій `devnotes` → **Import**. Vercel сам визначить фреймворк Next.js, команду збирання (`next build`) і теку результату — нічого не змінюйте.

**3. Змінні середовища.** До натискання **Deploy** розгорніть **Environment Variables** і додайте:

| Назва | Значення | Примітка |
|---|---|---|
| `ADMIN_PASSWORD` | Новий довгий секрет (не той, що в `.env.local`) | Обов'язково, інакше вхід в адмінку не працюватиме |
| `GITHUB_TOKEN` | Ваш токен GitHub | Необов'язково |

`NEXT_PUBLIC_SITE_URL` поки не задавайте: доки немає власного домену, адресу дасть системна змінна `VERCEL_PROJECT_PRODUCTION_URL`.

**4. Деплой.** Натисніть **Deploy** і стежте за логом збирання — він такий самий, як у вашому терміналі. Через 1–2 хвилини отримаєте адресу на кшталт `https://devnotes-<ім'я>.vercel.app`.

:::tip[Деплой з командного рядка]
Альтернатива — Vercel CLI: `npm i -g vercel`, потім `vercel` (preview-деплой) і `vercel --prod` (production). Змінні можна додати командою `vercel env add ADMIN_PASSWORD`, а завантажити їх локально — `vercel env pull .env.local`.
:::

**5. Перевірка production.** На розгорнутому сайті перевірте:

- головну, `/posts` з пошуком і пагінацією, `/posts/1` з коментарями, `/about` зі зірками GitHub;
- `/admin` в інкогніто → редирект на `/login`; вхід з новим `ADMIN_PASSWORD`;
- `/robots.txt` і `/sitemap.xml` — адреси вже з доменом `vercel.app`, а не `localhost`;
- `/api/posts?q=love&limit=2` повертає JSON;
- вставте посилання на пост у сервіс перевірки Open Graph (наприклад, opengraph.xyz) або надішліть його собі в Telegram — має з'явитися картка з генерованим зображенням.

**6. Preview-деплой.** Створіть гілку, змініть текст на головній і відправте її:

```bash
git switch -c feature/hero-text
# змініть заголовок у src/app/page.tsx
git commit -am "Change hero text"
git push -u origin feature/hero-text
```

У Vercel → **Deployments** з'явиться preview-деплой з окремою адресою, а production не зміниться. Створіть pull request на GitHub — бот Vercel додасть до нього посилання на preview. Злийте PR, і production оновиться автоматично.

:::danger[Секрети в production]
Ніколи не використовуйте в production той самий `ADMIN_PASSWORD`, що лежить у локальному файлі, і не публікуйте його в README чи скриншотах. Якщо секрет випадково потрапив у Git, недостатньо видалити його наступним комітом — він залишився в історії. Згенеруйте новий секрет і замініть його у Vercel.
:::

**7. Lighthouse на production.** Запустіть аудит для розгорнутих `/`, `/posts` і `/posts/1` (інкогніто, Mobile) або через [PageSpeed Insights](https://pagespeed.web.dev). Заповніть таблицю звіту:

| Сторінка | Performance | Accessibility | Best Practices | SEO | LCP | CLS | TBT |
|---|---|---|---|---|---|---|---|
| `/` (локально, до виправлень) | | | | | | | |
| `/` (production) | | | | | | | |
| `/posts` (production) | | | | | | | |
| `/posts/1` (production) | | | | | | | |

Під таблицею коротко (3–5 речень) поясніть: що саме ви виправили між першим і останнім аудитом і яка зміна дала найбільший ефект.

### Крок 11. Підсумковий чек-лист модуля

Перед захистом пройдіться по всьому проєкту. Кожен пункт має працювати на **production-адресі**:

| № | Можливість | Практична |
|---|---|---|
| 1 | Проєкт на App Router з TypeScript, кореневий layout із шапкою | 2 |
| 2 | Сторінки `/`, `/posts`, `/posts/[id]`, `/about`; вкладений layout `/posts`; активне посилання в навігації | 4 |
| 3 | `loading.tsx`, `error.tsx`, `not-found.tsx` (перевірте `/posts/99999`) | 4 |
| 4 | Серверний список постів; клієнтські `LikeButton` і `ThemeToggle` | 6 |
| 5 | Дані з DummyJSON, `generateStaticParams`, `revalidate`, пошук і пагінація через `searchParams`, коментарі в `Suspense` | 8 |
| 6 | Форма коментаря: Server Action, zod, `useActionState`, `useFormStatus`, `revalidatePath` | 10 |
| 7 | `GET`/`POST /api/posts`, `GET /api/posts/[id]`, живий пошук, захист `/admin`, GitHub API | 12 |
| 8 | Метадані і `generateMetadata`, OG-зображення, JSON-LD, sitemap, robots | 14 |
| 9 | `next/image`, `next/font`, Lighthouse ≥ 90 / SEO 100 | 14 |
| 10 | Деплой на Vercel, змінні середовища, preview-деплой | 14 |

Оновіть `README.md` репозиторію: опис проєкту, посилання на production, перелік технологій, команди запуску (`npm install`, `npm run dev`), перелік потрібних змінних середовища (лише **назви**, без значень) і скриншот головної сторінки.

**Результат роботи.** Нові файли: `src/lib/site.ts`, `src/app/opengraph-image.tsx`, `src/app/posts/[id]/opengraph-image.tsx`, `src/app/sitemap.ts`, `src/app/robots.ts`, `src/app/admin/layout.tsx`, `src/components/JsonLd.tsx`; змінено `src/app/layout.tsx`, `next.config.ts`, `src/lib/api.ts` (`getAllPostIds`), `src/components/AuthorCard.tsx`, `src/app/page.tsx` і `page.module.css`, сторінки `/posts`, `/posts/[id]`, `/about`, `/login`.

## Завдання для самостійного виконання

1. ★ Створіть `src/app/icon.tsx`, який генерує іконку сайту 32×32 (літера «D» на кольоровому тлі) через `ImageResponse`, а також `src/app/apple-icon.tsx` розміром 180×180. Видаліть стандартний `favicon.ico` і перевірте вкладку браузера.
2. ★ Додайте `src/app/manifest.ts` (назва, кольори, `display: 'standalone'`, іконки). Перевірте в DevTools → **Application → Manifest**.
3. ★★ Додайте на сторінку поста хлібні крихти (Головна → Пости → Назва поста) — і візуально, і як JSON-LD типу `BreadcrumbList`. Перевірте розмітку в Google Rich Results Test.
4. ★★ Підключіть шрифт з кирилицею до `opengraph-image.tsx`: завантажте файл `.ttf` у `src/assets/fonts/`, прочитайте його (`readFile` з `node:fs/promises` разом з `process.cwd()`) і передайте в `ImageResponse` через опцію `fonts`. Додайте на зображення український підпис «Нотатки розробників».
5. ★★ Підключіть Vercel Speed Insights (`npm i @vercel/speed-insights`, компонент `<SpeedInsights />` у кореневому layout) і через добу після кількох відвідувань перегляньте польові дані в панелі Vercel. Порівняйте їх з лабораторними даними Lighthouse.
6. ★★★ Налаштуйте автоматичну перевірку якості: GitHub Actions workflow, який на кожен pull request виконує `npm ci`, `npm run lint`, `npm run build`. Додайте бейдж статусу workflow у `README.md`.

## Контрольні питання

1. Навіщо потрібна `metadataBase` і звідки в нашому проєкті береться адреса сайту в різних оточеннях?
2. Як працює `title.template`? Що побачить користувач у вкладці на сторінці `/posts/1`?
3. Чому `getPostById`, викликаний у `generateMetadata` і в сторінці, не створює двох запитів?
4. Навіщо сторінці `/posts` канонічна адреса? Як закрити сторінку від індексації?
5. Як Next.js дізнається про OG-зображення з `opengraph-image.tsx` і які теги він додає?
6. Що таке JSON-LD і навіщо в `JsonLd` замінювати символ `<`?
7. Які адреси потрапляють у наш sitemap? Чому `robots.txt` не захищає `/admin`?
8. Які зміни в мережевих запитах видно після переходу на `next/image`? Для чого `sizes` і `preload` у банера?
9. Звідки браузер завантажує шрифти, підключені через `next/font`? Чому це краще для продуктивності й приватності?
10. Чому Lighthouse запускають на production-збірці в режимі інкогніто? Які показники ви покращили і як?
11. Чим production-деплой відрізняється від preview на Vercel? Як вони пов'язані з гілками Git?
12. Які змінні середовища ви задали у Vercel і чому `ADMIN_PASSWORD` не має префікса `NEXT_PUBLIC_`?

## Домашнє завдання

1. Завершіть кроки 1–11. Production-версія має відповідати всім пунктам чек-листа.
2. Виконайте самостійні завдання 1, 2 і щонайменше одне завдання ★★.
3. Підготуйте до захисту коротку презентацію проєкту (5 хвилин): архітектура (дерево маршрутів, серверні і клієнтські компоненти), як завантажуються і кешуються дані, як влаштований власний API, результати Lighthouse.
4. Напишіть рефлексію (5–7 речень): чим розробка на Next.js відрізнялася від SPA на React (модуль 5) і від Angular (модуль 6); що з вивченого ви використали б у власному проєкті.

## Що здати

- Посилання на **production-деплой** DevNotes на Vercel і на GitHub-репозиторій (з оновленим `README.md`, без секретів).
- Посилання на preview-деплой і злитий pull request.
- HTML-звіти Lighthouse (до і після виправлень) та заповнену таблицю з кроку 10 з поясненням.
- Скриншоти: картка посилання на пост у соцмережі або сервісі перевірки Open Graph; `/sitemap.xml`; `<head>` сторінки `/posts/1` з метатегами; вкладка Network з оптимізованими зображеннями (`avif`/`webp`).
- Заповнений чек-лист модуля (крок 11) з позначками «працює / не працює».
- Відповіді на контрольні питання і рефлексію.

**Критерії оцінювання підсумкової роботи:**

| Критерій | Бали |
|---|---|
| Функціональність DevNotes за чек-листом (пункти 1–7) | 40 |
| SEO: метадані, OG-зображення, JSON-LD, sitemap, robots | 20 |
| Продуктивність: `next/image`, `next/font`, результати Lighthouse | 15 |
| Деплой: production, змінні середовища, preview-деплой | 15 |
| Якість коду, README, відповіді на контрольні питання і захист | 10 |
| **Разом** | **100** |
