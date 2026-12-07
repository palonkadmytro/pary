---
title: "Оптимізація продуктивності Next.js-застосунків"
description: "Студент вимірює Core Web Vitals неоптимізованого каталогу, оптимізує зображення, шрифти, JavaScript-бандл і завантаження даних засобами Next.js та оформлює звіт «до/після»."
type: self
topic: 14
---

## Мета роботи

- **Освітня (навчальна):** опанувати засоби оптимізації продуктивності в Next.js 15: компоненти `next/image`, `next/font`, `next/script`, динамічний імпорт, потоковий рендеринг, аналіз бандла та метрики Core Web Vitals.
- **Дослідна (розвиваюча):** розвивати вміння вимірювати продуктивність, знаходити вузькі місця й обґрунтовувати технічні рішення на основі даних.
- **Виховна (патріотична):** виховувати прагнення створювати швидкі й доступні сервіси для всіх громадян України, зокрема користувачів мобільного інтернету та слабких пристроїв.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з гілками `before` та `after`, звіт у `README.md` або PDF з таблицею вимірювань, скриншотами Lighthouse і bundle analyzer, за можливості — посилання на розгортання у Vercel.
:::

## Короткі теоретичні відомості

### Метрики

| Метрика | Що вимірює | «Добре» |
|---|---|---|
| **LCP** (Largest Contentful Paint) | час відображення найбільшого елемента | ≤ 2,5 с |
| **INP** (Interaction to Next Paint) | швидкість реакції на дії | ≤ 200 мс |
| **CLS** (Cumulative Layout Shift) | зсуви макета | ≤ 0,1 |

Додатково аналізують TTFB, FCP і TBT. Інструменти: Lighthouse, PageSpeed Insights, панель Performance, хук `useReportWebVitals` з `next/web-vitals`.

### Зображення і шрифти

Компонент **`<Image>`** з `next/image` автоматично генерує зображення потрібного розміру й сучасного формату (WebP/AVIF), застосовує ліниве завантаження та резервує місце (`width`/`height` або `fill` із `sizes`), запобігаючи зсувам макета. Для головного зображення першого екрана — проп `priority` (у Next.js 16 — `preload`).

Модуль **`next/font`** (`next/font/google`, `next/font/local`) завантажує шрифти під час збирання й віддає їх з власного домену, усуваючи зайві запити та зсуви тексту. Для української мови обов'язково `subsets: ['cyrillic']`.

### JavaScript-бандл

Розмір JS зменшують:

- серверними компонентами;
- динамічним імпортом `next/dynamic` (ліниве завантаження важких клієнтських компонентів; `ssr: false` — лише в клієнтських компонентах);
- `optimizePackageImports`;
- компонентом `<Script>` з `next/script` зі стратегіями `afterInteractive` і `lazyOnload` для сторонніх скриптів.

Склад бандла аналізують пакетом `@next/bundle-analyzer`.

### Дані й рендеринг

Статичний рендеринг і кешування; **паралельні запити** (`Promise.all`) замість послідовних «водоспадів»; потоковий рендеринг через `Suspense` та `loading.tsx`. Компонент `<Link>` автоматично передзавантажує маршрути у видимій області. Також варто враховувати CDN/Edge, стиснення відповідей і метадані для SEO.

```tsx
// app/layout.tsx
import { Inter } from 'next/font/google';
const inter = Inter({ subsets: ['latin', 'cyrillic'], display: 'swap' });

// app/places/page.tsx
import Image from 'next/image';
import dynamic from 'next/dynamic';

const PlacesMap = dynamic(() => import('./PlacesMap'), {
  loading: () => <p>Завантаження карти…</p>,
});

export default async function PlacesPage() {
  const [places, weather] = await Promise.all([getPlaces(), getWeather()]);
  return (
    <>
      <Image src="/hero-carpathians.jpg" alt="Карпати" width={1200} height={600} priority
             sizes="100vw" style={{ width: '100%', height: 'auto' }} />
      <PlacesMap places={places} />
    </>
  );
}
```

## Завдання

### Завдання 1. Базове вимірювання

Підготуйте **неоптимізовану** версію застосунку «Туристичні місця України» (гілка `before`):

- щонайменше 12 карток із великими зображеннями (2–5 МБ) через тег `<img>`;
- шрифт через `<link>` до Google Fonts;
- клієнтський компонент з важкою бібліотекою (графік на chart.js або карта на leaflet);
- два **послідовні** запити даних на сторінці.

Зберіть проєкт, зафіксуйте звіт `next build` (First Load JS), результати Lighthouse (Mobile) та метрики LCP, CLS, TBT. Додайте компонент з `useReportWebVitals`:

```tsx title="app/_components/WebVitals.tsx"
'use client';
import { useReportWebVitals } from 'next/web-vitals';

export function WebVitals() {
  useReportWebVitals(metric => console.log(metric.name, Math.round(metric.value)));
  return null;
}
```

### Завдання 2. Зображення і шрифти

1. Замініть усі `<img>` на `<Image>` з правильними `width`/`height` або `fill` та `sizes`; для першого зображення встановіть `priority`.
2. Для зовнішніх зображень налаштуйте `images.remotePatterns` у `next.config.ts`.
3. Підключіть шрифт через `next/font/google` з підмножиною `cyrillic` і застосуйте його через `className` або CSS-змінну.
4. Проаналізуйте в панелі **Network** формат і розмір отриманих зображень, повторіть вимірювання.

```tsx
<div style={{ position: 'relative', aspectRatio: '4 / 3' }}>
  <Image src={place.photo} alt={place.name} fill
         sizes="(max-width: 768px) 100vw, 33vw" style={{ objectFit: 'cover' }} />
</div>
```

### Завдання 3. Зменшення бандла

1. Встановіть і налаштуйте `@next/bundle-analyzer`, визначте найбільші модулі.
2. Перенесіть статичні частини з клієнтських компонентів у серверні.
3. Завантажте важкий компонент (графік/карту) через `next/dynamic` лише після дії користувача або при прокручуванні.
4. Підключіть сторонній скрипт (наприклад, лічильник аналітики) через `<Script strategy="lazyOnload">`.
5. Порівняйте First Load JS до і після.

```ts title="next.config.ts"
import type { NextConfig } from 'next';
import bundleAnalyzer from '@next/bundle-analyzer';

const withBundleAnalyzer = bundleAnalyzer({ enabled: process.env.ANALYZE === 'true' });

const nextConfig: NextConfig = {
  images: { remotePatterns: [{ protocol: 'https', hostname: 'images.unsplash.com' }] },
};

export default withBundleAnalyzer(nextConfig);
// Запуск аналізу: ANALYZE=true npm run build
```

### Завдання 4. Оптимізація даних і рендерингу

1. Замініть послідовні запити на паралельні (`Promise.all`).
2. Обгорніть повільний блок (відгуки, погода) у `<Suspense>` зі скелетоном, щоб основний контент відображався одразу.
3. Налаштуйте кешування (`next: { revalidate }`) для даних, що рідко змінюються, та `generateStaticParams` для сторінок окремих місць.
4. Виміряйте TTFB і LCP та поясніть отримані зміни.

```tsx
// Було: «водоспад» — 2 × 800 мс = 1,6 с
const places = await getPlaces();
const weather = await getWeather();

// Стало: паралельно — ≈ 0,8 с
const [places, weather] = await Promise.all([getPlaces(), getWeather()]);
```

### Завдання 5. Підсумковий звіт

Проведіть фінальний аудит Lighthouse (Mobile і Desktop) та PageSpeed Insights (якщо застосунок розгорнуто на Vercel). Оформіть звіт:

| Прийом оптимізації | Метрика | До | Після | Зміна, % |
|---|---|---|---|---|
| `next/image` + `priority` | LCP | | | |
| `next/font` | CLS | | | |
| `next/dynamic` | First Load JS | | | |
| `Promise.all` + `Suspense` | TTFB | | | |

Додайте скриншоти звітів, висновки щодо найефективніших прийомів (не менше 10 речень) і перелік рекомендацій для подальшого покращення.

:::tip[Завдання підвищеної складності]
1. Оптимізуйте власний курсовий або навчальний проєкт до показника Lighthouse Performance **не нижче 90** на мобільних пристроях та опишіть усі виконані кроки.
2. Порівняйте продуктивність однакової сторінки, реалізованої в Next.js (SSG) та Angular (SSR), за метриками Core Web Vitals.
:::

## Методичні рекомендації

- Опрацюйте розділи «Optimizing» (Images, Fonts, Scripts, Lazy Loading, Package Bundling) документації Next.js, статті web.dev про Core Web Vitals, розділи книги M. Riva «Real-World Next.js» про продуктивність.
- Збережіть неоптимізовану версію в гілці `before`, а оптимізовану — в гілці `after`.
- Усі вимірювання виконуйте на продакшн-збірці (`npm run build && npm start`) у вікні інкогніто з емуляцією мобільного пристрою. Кожне вимірювання повторюйте **тричі** й беріть середнє.
- Після кожної оптимізації фіксуйте зміну показників у таблиці — так можна оцінити внесок кожного прийому окремо.
- Не оптимізуйте «наосліп»: спочатку знайдіть проблему (Lighthouse, Performance, bundle analyzer), а потім виправляйте її.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Усі 5 завдань, дві гілки, вимірювання усереднені, кожен прийом підтверджено цифрами, аналіз бандла, змістовні висновки; для 12 балів — Performance ≥ 90 або порівняння з Angular |
| 7–9 | Достатній | Виконано 4–5 завдань, але вимірювання неповні або висновки поверхові |
| 4–6 | Середній | Виконано 2–3 оптимізації без систематичного вимірювання |
| 1–3 | Початковий | Оптимізацію не підтверджено вимірюваннями, звіт відсутній |

## Контрольні питання

1. Які метрики входять до Core Web Vitals і які їх порогові значення?
2. Яку перевагу дає компонент `next/image` порівняно з тегом `<img>`?
3. Навіщо в `next/font` вказувати `subsets: ['cyrillic']`?
4. Для чого призначений `@next/bundle-analyzer`?
5. Як проп `priority` впливає на метрику LCP?
6. Чому паралельні запити та Suspense покращують швидкість відображення сторінки?
7. У яких випадках доцільно використовувати `next/dynamic`?

## Рекомендована література

1. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
2. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
3. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
4. MDN Web Docs [Електронний ресурс]. – Режим доступу: https://developer.mozilla.org/uk/.
