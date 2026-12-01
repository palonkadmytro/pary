---
title: "SEO, метадані, оптимізація зображень, деплой"
description: "Як Next.js допомагає пошуковим системам і соцмережам: Metadata API, generateMetadata, Open Graph, sitemap і robots, структуровані дані; оптимізація зображень через next/image і шрифтів через next/font; Core Web Vitals, Lighthouse і деплой застосунку на Vercel та інші платформи."
type: lecture
pair: 13
topic: 124
---

## Мета заняття

- Зрозуміти, як пошукові системи і соцмережі «читають» сторінку і чому серверний рендеринг важливий для SEO.
- Опанувати Metadata API: статичний об'єкт `metadata`, функцію `generateMetadata`, шаблони заголовків, `metadataBase`, `viewport`.
- Знати файлові конвенції метаданих: `icon`, `opengraph-image`, `sitemap.ts`, `robots.ts`, `manifest.ts`.
- Навчитися додавати структуровані дані (JSON-LD).
- Розуміти, як працюють компоненти `next/image` і `next/font` і які проблеми продуктивності вони розв'язують.
- Знати метрики Core Web Vitals (LCP, INP, CLS) і вміти інтерпретувати звіт Lighthouse.
- Розуміти процес деплою Next.js-застосунку на Vercel і альтернативи (Docker, статичний експорт).

## План лекції

1. SEO і рендеринг: що бачить пошуковий робот.
2. Metadata API: `metadata` і `generateMetadata`.
3. Open Graph і картки для соцмереж.
4. Файлові метадані: іконки, `sitemap.ts`, `robots.ts`, `manifest.ts`.
5. Структуровані дані JSON-LD.
6. Продуктивність: Core Web Vitals.
7. Оптимізація зображень: `next/image`.
8. Оптимізація шрифтів: `next/font`.
9. Інші оптимізації: скрипти, ліниве завантаження, аналіз збірки.
10. Деплой: Vercel і альтернативи.
11. Lighthouse і вимірювання.

Приклад для лекції — блог DevNotes, який ми будуємо на практичних.

## 1. SEO і рендеринг: що бачить пошуковий робот

**SEO** (Search Engine Optimization, пошукова оптимізація) — комплекс заходів, щоб сторінки сайту правильно потрапляли в індекс пошукових систем і показувалися вище в результатах пошуку.

Пошуковий робот (crawler) — програма, яка завантажує сторінку, аналізує HTML і переходить за посиланнями. Порівняймо, що він отримує від різних видів застосунків:

```html
<!-- SPA з клієнтським рендерингом (CSR): робот отримує «порожню оболонку» -->
<body>
  <div id="root"></div>
  <script src="/assets/index-a1b2.js"></script>
</body>

<!-- Next.js (SSR/SSG): робот одразу бачить вміст -->
<head>
  <title>History of love | DevNotes</title>
  <meta name="description" content="Short story about..." />
</head>
<body>
  <article><h1>History of love</h1><p>...</p></article>
</body>
```

Google вміє виконувати JavaScript, але робить це з затримкою і не завжди повністю; багато інших роботів (соцмережі, месенджери, частина пошукових систем) JavaScript не виконують узагалі. Тому **серверний рендеринг і статична генерація** — головна SEO-перевага Next.js.

На позиції сторінки впливають технічне SEO (коректний HTML, `<title>`, `description`, канонічні адреси, sitemap, швидкість), вміст (унікальний текст, заголовки, `alt`), користувацький досвід (Core Web Vitals, адаптивність, HTTPS) і зовнішні сигнали (посилання з інших сайтів). Next.js допомагає насамперед з технічною частиною і швидкістю.

## 2. Metadata API: `metadata` і `generateMetadata`

У App Router теги `<head>` не пишуть вручну. Замість цього файли `layout.tsx` і `page.tsx` **експортують** метадані, а Next.js сам формує `<title>`, `<meta>` і `<link>`. Metadata API працює **лише в серверних компонентах**.

### Статичні метадані

```tsx title="src/app/layout.tsx"
import type { Metadata } from 'next';

export const metadata: Metadata = {
  metadataBase: new URL('https://devnotes.vercel.app'),
  title: {
    default: 'DevNotes — нотатки розробника',
    template: '%s | DevNotes',
  },
  description: 'Блог-платформа з нотатками про веброзробку.',
  applicationName: 'DevNotes',
  keywords: ['Next.js', 'React', 'блог'],
  authors: [{ name: 'Студент групи ...' }],
};
```

- `metadataBase` — базова адреса сайту. Завдяки їй відносні шляхи (`/posts/1`, `/og.png`) у метаданих перетворюються на абсолютні URL, яких вимагають Open Graph і канонічні посилання.
- `title.template` — шаблон для дочірніх сторінок: якщо сторінка задасть `title: 'Про проєкт'`, у вкладці буде «Про проєкт | DevNotes».
- `title.default` — заголовок для сторінок, які власного не задали.

```tsx title="src/app/about/page.tsx"
export const metadata = {
  title: 'Про проєкт', // → «Про проєкт | DevNotes»
  description: 'Хто і навіщо створив DevNotes.',
};
```

Метадані **об'єднуються** від кореня до сторінки: вкладені сегменти перекривають однойменні поля батьківських. Якщо сторінці потрібен заголовок без шаблону, використовують `title: { absolute: '...' }`.

### Динамічні метадані: `generateMetadata`

Для сторінки поста заголовок залежить від даних. Тоді експортують асинхронну функцію:

```tsx title="src/app/posts/[id]/page.tsx"
import type { Metadata } from 'next';
import { getPostById } from '@/lib/api';

type Props = { params: Promise<{ id: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params;
  const post = await getPostById(Number(id)); // для неіснуючого id — notFound()

  return {
    title: post.title,
    description: post.body.slice(0, 155),
    alternates: { canonical: `/posts/${id}` },
  };
}

export default async function PostPage({ params }: Props) {
  const { id } = await params;
  const post = await getPostById(Number(id)); // повторний виклик — але не повторний запит
  return <article>{/* ... */}</article>;
}
```

:::tip[Чому немає подвійного запиту]
`getPostById` викликається двічі: у `generateMetadata` і в самій сторінці. Next.js **мемоізує** (memoizes) однакові `GET`-запити `fetch` у межах одного рендеру, тому до DummyJSON піде лише один запит. Якщо дані беруться не через `fetch` (наприклад, з бази даних через ORM), обгорніть функцію в `cache` з React: `export const getPostById = cache(async (id: number) => { ... })`.
:::

Найважливіші поля об'єкта `Metadata`:

| Поле | Що генерує | Призначення |
|---|---|---|
| `title`, `description` | `<title>`, `<meta name="description">` | Заголовок і опис у результатах пошуку |
| `alternates.canonical` | `<link rel="canonical">` | «Головна» адреса сторінки, якщо вміст доступний за кількома URL (`?page=1`, `?utm=...`) |
| `alternates.languages` | `<link rel="alternate" hreflang>` | Мовні версії сторінки |
| `robots` | `<meta name="robots">` | `index`/`noindex`, `follow`/`nofollow` для окремої сторінки |
| `openGraph` | `<meta property="og:...">` | Картки у Facebook, LinkedIn, Telegram, Viber |
| `twitter` | `<meta name="twitter:...">` | Картки в X (Twitter) |
| `icons` | `<link rel="icon">` | Іконки (зазвичай краще файлами — розділ 4) |
| `verification` | `<meta name="google-site-verification">` | Підтвердження власності в Google Search Console |

Приклад: сторінки адмін-панелі не повинні потрапляти в пошук:

```tsx title="src/app/admin/layout.tsx"
export const metadata = { robots: { index: false, follow: false } };
```

### `viewport` — окремо

Налаштування області перегляду і кольору теми винесено з `metadata` в окремий експорт `viewport` (або функцію `generateViewport`):

```tsx title="src/app/layout.tsx"
import type { Viewport } from 'next';

export const viewport: Viewport = {
  themeColor: [
    { media: '(prefers-color-scheme: light)', color: '#ffffff' },
    { media: '(prefers-color-scheme: dark)', color: '#0b0f19' },
  ],
};
```

Тег `<meta name="viewport" content="width=device-width, initial-scale=1">` Next.js додає автоматично.

## 3. Open Graph і картки для соцмереж

Коли посилання вставляють у Telegram, Facebook чи LinkedIn, сервіс завантажує сторінку і шукає теги **Open Graph** — протоколу, запропонованого Facebook. З них формується картка: картинка, заголовок, опис.

```tsx
return {
  title: post.title,
  description,
  openGraph: {
    type: 'article',
    title: post.title,
    description,
    url: `/posts/${id}`,
    siteName: 'DevNotes',
    locale: 'uk_UA',
    tags: post.tags,
  },
  twitter: {
    card: 'summary_large_image',
    title: post.title,
    description,
  },
};
```

Рекомендований розмір OG-зображення — **1200×630** пікселів. Його можна вказати в `openGraph.images`, але зручніше — файловою конвенцією.

### Генерування OG-зображень: `opengraph-image.tsx`

Файл `opengraph-image.tsx` у теці маршруту генерує картинку «на льоту» з JSX за допомогою `ImageResponse` з пакета `next/og`. Next.js сам додасть відповідні `<meta property="og:image">`.

```tsx title="src/app/posts/[id]/opengraph-image.tsx"
import { ImageResponse } from 'next/og';
import { findPostById } from '@/lib/api';

export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';
export const alt = 'Обкладинка поста DevNotes';

export default async function Image({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const post = await findPostById(Number(id)); // Post або null

  return new ImageResponse(
    (
      <div
        style={{
          width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
          justifyContent: 'center', padding: 80, background: '#0b0f19', color: '#fff',
        }}
      >
        <div style={{ fontSize: 32, opacity: 0.7 }}>DevNotes</div>
        <div style={{ fontSize: 64, fontWeight: 700 }}>{post?.title ?? 'DevNotes'}</div>
      </div>
    ),
    size,
  );
}
```

Обмеження `ImageResponse`: підтримується лише flexbox-розкладка і підмножина CSS, стилі — тільки інлайнові (`style`). Вбудований шрифт містить латиницю; для кирилиці потрібно передати власний шрифт через опцію `fonts`.

Перевірити картку до публікації допомагають сервіси на кшталт opengraph.xyz, Facebook Sharing Debugger, LinkedIn Post Inspector.

## 4. Файлові метадані: іконки, `sitemap.ts`, `robots.ts`, `manifest.ts`

Частину метаданих Next.js бере зі **спеціальних файлів** у теці `app/`:

| Файл | Що робить |
|---|---|
| `favicon.ico` | Іконка вкладки (лише в корені `app/`) |
| `icon.png` / `icon.svg` / `icon.tsx` | Іконка сайту (можна згенерувати з JSX) |
| `apple-icon.png` | Іконка для iOS («На початковий екран») |
| `opengraph-image.png` / `.tsx` | OG-зображення для сегмента і вкладених сторінок |
| `twitter-image.png` / `.tsx` | Зображення для X |
| `sitemap.ts` | Генерує `/sitemap.xml` |
| `robots.ts` | Генерує `/robots.txt` |
| `manifest.ts` | Генерує `/manifest.webmanifest` (для встановлення як PWA) |

### Карта сайту

**Sitemap** — XML-файл з переліком сторінок сайту, який допомагає пошуковій системі знайти всі сторінки, навіть ті, на які мало посилань.

```ts title="src/app/sitemap.ts"
import type { MetadataRoute } from 'next';

const SITE = 'https://devnotes.vercel.app';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const res = await fetch('https://dummyjson.com/posts?limit=0&select=id');
  const { posts } = (await res.json()) as { posts: { id: number }[] };

  return [
    { url: SITE, changeFrequency: 'daily', priority: 1 },
    { url: `${SITE}/posts`, changeFrequency: 'daily', priority: 0.8 },
    { url: `${SITE}/about`, changeFrequency: 'yearly', priority: 0.3 },
    ...posts.map((p) => ({
      url: `${SITE}/posts/${p.id}`,
      changeFrequency: 'weekly' as const,
      priority: 0.6,
    })),
  ];
}
```

Для дуже великих сайтів (понад 50 000 адрес) карту ділять на частини функцією `generateSitemaps`.

### robots.txt

Файл `robots.txt` повідомляє роботам, які розділи сканувати не треба, і де лежить карта сайту:

```ts title="src/app/robots.ts"
import type { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: '*', allow: '/', disallow: ['/admin', '/api/', '/login'] }],
    sitemap: 'https://devnotes.vercel.app/sitemap.xml',
  };
}
```

:::caution[robots.txt — не захист]
`Disallow` — лише прохання до сумлінних роботів. Будь-хто може відкрити `/admin` напряму. Захист — це перевірка доступу на сервері (практична 12). Крім того, сторінка, заборонена в `robots.txt`, усе одно може потрапити в індекс, якщо на неї ведуть посилання; щоб гарантовано прибрати її з пошуку, використовують `noindex`.
:::

## 5. Структуровані дані JSON-LD

**Структуровані дані** (structured data) описують зміст сторінки у формалізованому вигляді за словником schema.org. Завдяки їм Google може показати розширений результат (rich result): дату, автора, рейтинг, хлібні крихти. Рекомендований формат — **JSON-LD**, який вставляють у тег `<script type="application/ld+json">`:

```tsx title="src/app/posts/[id]/page.tsx (фрагмент)"
const jsonLd = {
  '@context': 'https://schema.org',
  '@type': 'BlogPosting',
  headline: post.title,
  articleBody: post.body,
  keywords: post.tags.join(', '),
  author: { '@type': 'Person', name: `${author.firstName} ${author.lastName}` },
};

return (
  <article>
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{
        __html: JSON.stringify(jsonLd).replace(/</g, '\\u003c'),
      }}
    />
    <h1>{post.title}</h1>
    {/* ... */}
  </article>
);
```

Заміна `<` на `<` — рекомендація документації Next.js: вона не дає «закрити» тег `</script>` зсередини даних (захист від XSS). Перевірити розмітку можна в Google Rich Results Test і Schema Markup Validator.

## 6. Продуктивність: Core Web Vitals

Google враховує швидкість і стабільність сторінки через набір метрик **Core Web Vitals**:

| Метрика | Що вимірює | Добре | Типові причини поганого значення |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | Час появи найбільшого елемента в області перегляду (головне зображення, заголовок) | ≤ 2,5 с | Важкі зображення, повільний сервер, блокувальні шрифти і CSS |
| **INP** (Interaction to Next Paint) | Затримка реакції на дії користувача (кліки, натискання клавіш) | ≤ 200 мс | Великі JS-бандли, довгі задачі в головному потоці |
| **CLS** (Cumulative Layout Shift) | Наскільки «стрибає» вміст під час завантаження | ≤ 0,1 | Зображення без розмірів, підміна шрифтів, реклама, що вставляється згори |

Додаткові лабораторні метрики: **FCP** (First Contentful Paint — перший вміст), **TTFB** (Time to First Byte — час до першого байта відповіді сервера), **TBT** (Total Blocking Time — сумарний час блокування головного потоку).

Як Next.js допомагає з кожною метрикою:

| Метрика | Інструменти Next.js |
|---|---|
| LCP | SSG/ISR і кешування (швидкий TTFB), `next/image` з `preload`, `next/font` |
| INP | Server Components (менше JS у браузері), розбиття коду, `next/dynamic` |
| CLS | Обов'язкові розміри в `next/image`, `size-adjust` у `next/font` |

## 7. Оптимізація зображень: `next/image`

Зображення — найчастіша причина повільного LCP і стрибків CLS. Компонент `Image` з `next/image` розширює `<img>`:

- **розміри** — обов'язкові `width`/`height` (або `fill`), тож браузер резервує місце заздалегідь (немає CLS);
- **сучасні формати** — сервер оптимізації перетворює зображення у WebP (або AVIF, якщо увімкнути) відповідно до заголовка `Accept` браузера;
- **адаптивність** — генерується `srcset` з кількома розмірами, браузер обирає найменший достатній;
- **ліниве завантаження** — `loading="lazy"` за замовчуванням: картинки за межами екрана не завантажуються;
- **кешування** — оптимізовані версії кешуються на сервері/CDN.

### Локальні зображення

```tsx
import Image from 'next/image';
import hero from '@/assets/hero.jpg'; // статичний імпорт

<Image src={hero} alt="Робоче місце розробника" placeholder="blur" preload />
```

При статичному імпорті Next.js сам знає `width` і `height` та генерує крихітне розмите превʼю для `placeholder="blur"`.

### Віддалені зображення

Для зображень з інших доменів розміри треба вказати явно, а домен — дозволити в конфігурації (інакше будь-хто міг би використовувати ваш сервер для оптимізації чужих картинок):

```ts title="next.config.ts"
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'dummyjson.com', pathname: '/icon/**' },
    ],
    formats: ['image/avif', 'image/webp'],
  },
};

export default nextConfig;
```

```tsx
<Image src={user.image} alt={`Аватар ${user.firstName}`} width={64} height={64} />
```

Старий параметр `images.domains` застарів — використовуйте `remotePatterns`.

### Ключові пропси

| Проп | Призначення |
|---|---|
| `alt` | Обов'язковий опис (доступність і SEO); для декоративних — `alt=""` |
| `width`, `height` | Внутрішні розміри в пікселях; визначають пропорції |
| `fill` | Зображення заповнює батьківський елемент (`position: relative`); разом з CSS `object-fit` |
| `sizes` | Підказка браузеру, яку ширину займе зображення: `"(max-width: 768px) 100vw, 50vw"`. Без неї з `fill` браузер вважатиме ширину 100vw і завантажить завелику картинку |
| `preload` | Завантажити якомога раніше — для LCP-зображення над згином (above the fold). У Next.js 15 і раніше цю роль виконував проп `priority`, у Next.js 16 його позначено як застарілий |
| `quality` | Якість стиснення (за замовчуванням 75) |
| `placeholder` | `"blur"` або `"empty"` — що показувати до завантаження |

:::tip[Правило одного preload]
`preload` ставлять лише на 1–2 зображення, які точно видно одразу після завантаження (банер, обкладинка поста). Якщо позначити всі картинки, браузер завантажуватиме їх паралельно й LCP погіршиться.
:::

## 8. Оптимізація шрифтів: `next/font`

Звичайне підключення Google Fonts через `<link>` має дві проблеми: додатковий запит до стороннього домену (затримка, а також передача IP-адреси відвідувача третій стороні) і «стрибок» тексту при заміні запасного шрифту на завантажений (CLS).

`next/font` розв'язує обидві:

- шрифти **завантажуються під час збирання** і віддаються з вашого домену (self-hosting) — жодних запитів до Google з браузера;
- автоматично додається `<link rel="preload">` для файлів шрифту;
- для запасного системного шрифту обчислюється `size-adjust`, щоб його метрики збігалися з основним — текст не «стрибає».

```tsx title="src/app/layout.tsx"
import { Inter, JetBrains_Mono } from 'next/font/google';

const inter = Inter({
  subsets: ['latin', 'cyrillic'],
  display: 'swap',
  variable: '--font-sans',
});

const mono = JetBrains_Mono({
  subsets: ['latin', 'cyrillic'],
  variable: '--font-mono',
});

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="uk" className={`${inter.variable} ${mono.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

```css title="src/app/globals.css"
body { font-family: var(--font-sans), system-ui, sans-serif; }
code, pre { font-family: var(--font-mono), ui-monospace, monospace; }
```

- `subsets` — які набори символів включити. Для українського сайту **обов'язково** `cyrillic`, інакше кирилиця відображатиметься запасним шрифтом.
- `variable` — створює CSS-змінну; так шрифт легко використати в CSS або Tailwind.
- Змінні шрифти (variable fonts), як Inter, не потребують переліку `weight` — усі накреслення в одному файлі.

Власні файли шрифтів підключають через `next/font/local`: `localFont({ src: './fonts/MyFont.woff2', variable: '--font-brand' })`.

## 9. Інші оптимізації

### Сторонні скрипти: `next/script`

Аналітика, віджети чатів, карти можуть суттєво сповільнити сторінку. Компонент `Script` керує моментом завантаження:

| `strategy` | Коли завантажується | Для чого |
|---|---|---|
| `beforeInteractive` | До гідратації (лише в кореневому layout) | Критичні скрипти: перевірка ботів, згода на cookies |
| `afterInteractive` (за замовчуванням) | Одразу після гідратації | Аналітика, менеджери тегів |
| `lazyOnload` | Коли браузер вільний | Чати підтримки, віджети соцмереж |

```tsx
import Script from 'next/script';

<Script src="https://example.com/widget.js" strategy="lazyOnload" />
```

### Ліниве завантаження компонентів

Важкий клієнтський компонент (редактор Markdown, графіки), який потрібен не одразу, можна винести в окремий фрагмент бандла:

```tsx
'use client';
import dynamic from 'next/dynamic';

const MarkdownEditor = dynamic(() => import('@/components/MarkdownEditor'), {
  loading: () => <p>Завантаження редактора…</p>,
});
```

### Аналіз результату збірки

Команда `next build` виводить таблицю маршрутів з позначками:

```text
Route (app)                    Size   First Load JS
┌ ○ /                          1.2 kB   105 kB
├ ○ /about                     0.9 kB   104 kB
├ ƒ /api/posts                    0 B      0 B
├ ● /posts/[id]                2.1 kB   110 kB
│   ├ /posts/1
│   └ [+18 more paths]
└ ƒ /posts                     1.8 kB   109 kB

○  (Static)   попередньо згенерований статичний вміст
●  (SSG)      статичний HTML з generateStaticParams
ƒ  (Dynamic)  рендериться на сервері при кожному запиті
```

Чим більше маршрутів позначено `○` або `●`, тим швидше вони віддаються (з CDN, без виконання коду). Колонка **First Load JS** показує, скільки JavaScript завантажить браузер — чим менше клієнтських компонентів, тим менше це число. Точний вигляд таблиці залежить від версії Next.js.

## 10. Деплой: Vercel і альтернативи

### Vercel

**Vercel** — платформа від розробників Next.js, яка підтримує всі його можливості без налаштувань: статичні сторінки йдуть у CDN, серверний рендеринг і route handlers — у serverless-функції, `revalidate` і `revalidatePath` працюють «з коробки».

Типовий процес — **Git-інтеграція**:

```text
git push (main) ──► Vercel: npm install → next build ──► Production  https://devnotes.vercel.app
git push (feature) ──► те саме ─────────────────────────► Preview     https://devnotes-git-feature-....vercel.app
```

- кожен push у головну гілку створює **production-деплой**;
- кожна інша гілка або pull request отримує **preview-деплой** з окремою адресою — зручно показувати зміни до злиття;
- будь-який попередній деплой можна миттєво повернути (Instant Rollback).

**Змінні середовища** задаються в налаштуваннях проєкту (Settings → Environment Variables) окремо для Production, Preview і Development. Важливо:

- змінні без `NEXT_PUBLIC_` доступні лише на сервері (секрети: токени, ключі);
- змінні з `NEXT_PUBLIC_` **вбудовуються в код під час збирання** — після їх зміни потрібен повторний деплой;
- Vercel автоматично задає системні змінні, наприклад `VERCEL_ENV` (`production`/`preview`/`development`) і `VERCEL_PROJECT_PRODUCTION_URL` (домен production-версії).

Безкоштовний тариф Hobby призначений для особистих некомерційних проєктів — для навчання його достатньо.

### Альтернативи

| Спосіб | Як | Що працює |
|---|---|---|
| **Node.js-сервер** | `next build` → `next start` на VPS | Усі можливості; кешування — на диску сервера |
| **Docker** | `output: 'standalone'` у `next.config.ts` → мінімальна тека `.next/standalone` для образу | Усі можливості; підходить для будь-якої хмари |
| **Статичний експорт** | `output: 'export'` → тека `out/` з HTML | Лише статичні сторінки: без SSR, route handlers з динамікою, middleware, Server Actions, оптимізації зображень за замовчуванням |
| **Інші платформи** | Netlify, Cloudflare (через OpenNext-адаптери), AWS Amplify, Railway, Render | Залежить від адаптера — перевіряйте документацію |

## 11. Lighthouse і вимірювання

**Lighthouse** — інструмент Google (вбудований у Chrome DevTools), який перевіряє сторінку і виставляє оцінки 0–100 у чотирьох категоріях:

| Категорія | Що перевіряє |
|---|---|
| **Performance** | Лабораторні метрики: FCP, LCP, TBT, CLS, Speed Index |
| **Accessibility** | Контраст, `alt`, підписи полів форм, порядок заголовків, ARIA |
| **Best Practices** | HTTPS, відсутність помилок у консолі, безпечні бібліотеки, правильні пропорції зображень |
| **SEO** | `<title>`, `description`, коректні посилання, `robots`, `hreflang`, мобільна адаптація |

Правила коректного вимірювання:

1. Перевіряйте **production-збірку** (`npm run build && npm start` або деплой), а не `npm run dev`: у режимі розробки код не мінімізований, і оцінка буде заниженою.
2. Використовуйте вікно **інкогніто** — розширення браузера впливають на результат.
3. Тестуйте в режимі **Mobile**: він імітує повільний процесор і мережу, і саме мобільні дані важливі для Google.
4. Запускайте 2–3 рази — результати коливаються на кілька балів.

**Лабораторні дані** (lab data, Lighthouse) отримуються в контрольованих умовах на вашому комп'ютері. **Польові дані** (field data) — від реальних користувачів Chrome (звіт CrUX), їх показує PageSpeed Insights для популярних сайтів. Для власного застосунку польові дані можна збирати хуком `useReportWebVitals` з `next/web-vitals` або сервісом Vercel Speed Insights.

Lighthouse можна запускати й з командного рядка — зручно для автоматизації:

```bash
npx lighthouse https://devnotes.vercel.app --view --form-factor=mobile
```

## Підсумки

- Серверний рендеринг і SSG дають роботам готовий HTML — головна SEO-перевага Next.js над SPA.
- Метадані задають експортом `metadata` (статичні) або `generateMetadata` (залежать від даних) лише в серверних компонентах; `metadataBase` робить URL абсолютними, `title.template` — уніфікує заголовки.
- Open Graph і Twitter-картки керують виглядом посилань у соцмережах; `opengraph-image.tsx` генерує зображення 1200×630 з JSX.
- Файли `sitemap.ts`, `robots.ts`, `manifest.ts`, `icon.*` генерують відповідні ресурси автоматично. `robots.txt` — не захист.
- JSON-LD за словником schema.org дає пошуковикам структуровані дані для розширених результатів.
- Core Web Vitals: LCP ≤ 2,5 с, INP ≤ 200 мс, CLS ≤ 0,1.
- `next/image` дає правильні розміри, сучасні формати, `srcset` і ліниве завантаження; LCP-зображенню — `preload`, віддалені домени — у `remotePatterns`.
- `next/font` розміщує шрифти на вашому домені й усуває стрибки тексту; для українського сайту — підмножина `cyrillic`.
- Vercel розгортає Next.js з Git без налаштувань: production і preview-деплої, змінні середовища за оточеннями. Альтернативи — Node.js-сервер, Docker (`standalone`), статичний експорт.
- Lighthouse вимірюють на production-збірці, в інкогніто, у мобільному режимі.

## Контрольні питання

1. Чому SPA з клієнтським рендерингом гірше індексуються, ніж сторінки Next.js?
2. Чим відрізняються `metadata` і `generateMetadata`? Чому їх не можна використовувати в клієнтських компонентах?
3. Для чого потрібні `metadataBase` і `title.template`?
4. Чому виклик `getPostById` у `generateMetadata` і в сторінці не призводить до двох запитів? Коли потрібна функція `cache`?
5. Що таке канонічна адреса і коли вона потрібна?
6. Які теги Open Graph формують картку посилання? Який рекомендований розмір OG-зображення?
7. Що генерують файли `sitemap.ts` і `robots.ts`? Чому `Disallow` у robots.txt не захищає сторінку?
8. Що таке JSON-LD і навіщо замінювати `<` на `<` при вставці?
9. Назвіть три метрики Core Web Vitals, їхні порогові значення і типові причини поганих результатів.
10. Які проблеми розв'язує `next/image`? Навіщо проп `sizes` і коли використовувати `preload`?
11. Чому для віддалених зображень потрібно налаштовувати `remotePatterns`?
12. Які переваги `next/font` порівняно з `<link>` на Google Fonts? Що буде, якщо не вказати підмножину `cyrillic`?
13. Чим production-деплой відрізняється від preview на Vercel? Чому після зміни `NEXT_PUBLIC_`-змінної потрібен повторний деплой?
14. Які обмеження має статичний експорт (`output: 'export'`)?
15. Чому Lighthouse не варто запускати на `npm run dev`? Чим лабораторні дані відрізняються від польових?

## Домашнє завдання

1. Відкрийте будь-який популярний сайт новин або блог і перегляньте його `<head>` (DevTools → Elements). Випишіть, які теги Open Graph, Twitter і JSON-LD там використано. Перевірте його `/robots.txt` і знайдіть посилання на sitemap.
2. Запустіть Lighthouse (Mobile) для цього сайту і для свого `devnotes` (`npm run build && npm start`). Порівняйте оцінки й випишіть по три найважливіші рекомендації для кожного.
3. Зареєструйтеся на [vercel.com](https://vercel.com) через свій GitHub-акаунт — на практичній 14 ми розгорнемо DevNotes.
4. Підготуйте тексти: опис сайту (до 160 символів) і короткі описи для сторінок `/posts` і `/about` — вони знадобляться для метаданих.

**Що здати:** таблицю з порівнянням оцінок Lighthouse двох сайтів і перелік знайдених метатегів.
