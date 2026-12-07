---
title: "App Router Next.js: layouts, вкладені маршрути, loading та error"
description: "Студент будує застосунок «Онлайн-курси коледжу» на App Router: спеціальні файли page, layout, loading, error і not-found, динамічні сегменти, пре-рендеринг і навігацію."
type: self
topic: 9
---

## Мета роботи

- **Освітня (навчальна):** вивчити принципи файлової маршрутизації App Router у Next.js 15: спеціальні файли `page`, `layout`, `loading`, `error`, `not-found`, динамічні сегменти, групи маршрутів і навігацію.
- **Дослідна (розвиваюча):** розвивати вміння проєктувати структуру маршрутів застосунку та обробляти стани завантаження й помилок.
- **Виховна (патріотична):** виховувати турботу про користувача через зрозумілі повідомлення про помилки та стан завантаження, повагу до українськомовного інтерфейсу.

:::note[Обсяг і звітність]
**4 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом, `README.md` зі схемою маршрутів і скриншотами станів (завантаження, помилка, 404), за можливості — посилання на розгортання у Vercel.
:::

## Короткі теоретичні відомості

**App Router** — система маршрутизації Next.js (з версії 13), заснована на файловій структурі каталогу `app` та React Server Components. Кожна папка — сегмент URL, а файл `page.tsx` робить маршрут публічно доступним.

### Спеціальні файли

| Файл | Призначення |
|---|---|
| `layout.tsx` | спільна обгортка для сегмента і вкладених маршрутів; **зберігає стан** при навігації |
| `page.tsx` | унікальний вміст маршруту |
| `loading.tsx` | інтерфейс завантаження (автоматично обгортає сторінку в `<Suspense>`) |
| `error.tsx` | межа помилок (Error Boundary) для сегмента; **обов'язково** `'use client'` |
| `not-found.tsx` | сторінка 404 при виклику `notFound()` |
| `template.tsx` | як layout, але перестворюється при кожній навігації |
| `global-error.tsx` | обробляє помилки в кореневому layout |

Кореневий `app/layout.tsx` обов'язковий і містить теги `<html>` та `<body>`. Вкладені layout автоматично вкладаються один в одного відповідно до ієрархії папок:

```text
RootLayout
└── CoursesLayout
    └── <Suspense fallback={<Loading />}>
        └── <ErrorBoundary fallback={<Error />}>
            └── Page
```

### Динамічні сегменти й групи

- `app/blog/[slug]/page.tsx` — динамічний сегмент;
- `[...slug]` — catch-all, `[[...slug]]` — необов'язковий catch-all;
- `(folder)` — група маршрутів, що організовує код без впливу на URL;
- `generateStaticParams` — пре-рендеринг динамічних сторінок під час збирання.

### Навігація

Компонент `<Link>` з `next/link` (з передзавантаженням) або програмно — хук `useRouter()` з `next/navigation` у клієнтських компонентах. Хук `usePathname()` повертає поточний шлях.

### Params як Promise

У Next.js 15+ `params` і `searchParams` — це **Promise**, тому їх отримують через `await` в асинхронному компоненті:

```tsx title="app/courses/[id]/page.tsx"
import { notFound } from 'next/navigation';

type Props = { params: Promise<{ id: string }> };

export default async function CoursePage({ params }: Props) {
  const { id } = await params;
  const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
  if (res.status === 404) notFound();
  if (!res.ok) throw new Error('Не вдалося завантажити курс');
  const course: { title: string; body: string } = await res.json();

  return (
    <article>
      <h1>{course.title}</h1>
      <p>{course.body}</p>
    </article>
  );
}
```

`error.tsx` отримує пропси `error` та `reset`; виклик `reset()` повторно рендерить сегмент.

## Завдання

### Завдання 1. Структура маршрутів

1. Створіть застосунок «Онлайн-курси коледжу» зі сторінками: `/`, `/about`, `/courses`, `/courses/[id]`.
2. Налаштуйте кореневий layout зі шапкою, навігацією через `<Link>` і підвалом.
3. Виділіть активний пункт меню за допомогою `usePathname()` в окремому клієнтському компоненті `NavLink`.
4. Намалюйте в README схему дерева папок і відповідних URL.

```tsx title="components/NavLink.tsx"
'use client';
import Link from 'next/link';
import { usePathname } from 'next/navigation';

export default function NavLink({ href, children }: { href: string; children: React.ReactNode }) {
  const pathname = usePathname();
  const active = href === '/' ? pathname === '/' : pathname.startsWith(href);
  return (
    <Link href={href} className={active ? 'active' : ''} aria-current={active ? 'page' : undefined}>
      {children}
    </Link>
  );
}
```

### Завдання 2. Динамічні сегменти та дані

1. Реалізуйте сторінку `/courses`, що отримує список з `https://jsonplaceholder.typicode.com/posts` (перші 10 записів).
2. Реалізуйте `/courses/[id]` за прикладом із теорії.
3. Додайте `generateMetadata` (заголовок сторінки з назви курсу) та `generateStaticParams` (пре-рендеринг перших 5 курсів).
4. Перевірте у звіті `next build`, які сторінки згенеровано статично.

```tsx
export async function generateStaticParams() {
  return [1, 2, 3, 4, 5].map(id => ({ id: String(id) }));
}

export async function generateMetadata({ params }: Props) {
  const { id } = await params;
  const course = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`).then(r => r.json());
  return { title: `${course.title} | Онлайн-курси коледжу` };
}
```

Очікуваний фрагмент звіту:

```text
├ ● /courses/[id]
├   ├ /courses/1
├   ├ /courses/2
├   └ [+3 more paths]
●  (SSG)  prerendered as static HTML (uses generateStaticParams)
```

### Завдання 3. Стан завантаження

1. Додайте `app/courses/loading.tsx` зі **скелетоном** списку карток. Імітуйте затримку 2 с у сторінці.
2. На сторінці деталей розділіть контент на дві частини: опис курсу і коментарі (`/posts/[id]/comments`). Обгорніть коментарі в `<Suspense>`, щоб опис відображався одразу.
3. Поясніть у README різницю між `loading.tsx` і ручним `<Suspense>`.

```tsx
<article>
  <h1>{course.title}</h1>
  <p>{course.body}</p>
  <Suspense fallback={<p>Завантаження коментарів…</p>}>
    <Comments id={id} />  {/* async-компонент із власним fetch */}
  </Suspense>
</article>
```

### Завдання 4. Обробка помилок і 404

1. Створіть `app/courses/error.tsx` з повідомленням українською та кнопкою «Спробувати ще раз».
2. Створіть `app/courses/[id]/not-found.tsx` і глобальний `app/not-found.tsx`.
3. Перевірте: неіснуючий id (наприклад, 9999) показує not-found, а штучна помилка (`throw new Error`) — `error.tsx`, при цьому шапка й навігація layout **залишаються робочими**.

```tsx title="app/courses/error.tsx"
'use client';

export default function Error({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  return (
    <div role="alert">
      <h2>Щось пішло не так</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>Спробувати ще раз</button>
    </div>
  );
}
```

:::tip[Завдання підвищеної складності]
Додайте розділ `/admin` у групі маршрутів `(dashboard)` з окремим layout (бічне меню) і перевірте, що група не впливає на URL.
:::

## Методичні рекомендації

- Опрацюйте розділи «Getting Started: Layouts and Pages», «Linking and Navigating», «Error Handling» та «Loading UI and Streaming» документації Next.js. Створіть проєкт: `npx create-next-app@latest` з TypeScript та App Router.
- У Next.js 15+ `params` і `searchParams` є Promise — отримуйте їх через `await` в асинхронному компоненті.
- `error.tsx` обов'язково має бути клієнтським компонентом (`'use client'` на першому рядку). Для імітації повільного завантаження: `await new Promise(r => setTimeout(r, 2000))`.
- Після кожного завдання перевіряйте поведінку в браузері: як змінюється URL, що відображається під час завантаження, які частини сторінки перемальовуються при навігації.
- **Не використовуйте Pages Router** (папку `pages`) — вся робота виконується в каталозі `app`.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Усі маршрути й спеціальні файли працюють, активне меню, `generateMetadata` і `generateStaticParams` підтверджені звітом, скелетон і Suspense, коректні error/not-found зі збереженням layout, схема маршрутів; для 12 балів — група `(dashboard)` |
| 7–9 | Достатній | Виконано 3–4 завдання, є недоліки (немає пре-рендерингу, неповні стани) |
| 4–6 | Середній | Створено маршрути без станів завантаження чи обробки помилок |
| 1–3 | Початковий | Застосунок не запускається або використано Pages Router |

## Контрольні питання

1. Який файл робить маршрут доступним за URL?
2. Як позначається динамічний сегмент?
3. Чому `error.tsx` має бути клієнтським компонентом?
4. Яка функція викликає відображення сторінки 404?
5. Чим `layout.tsx` відрізняється від `template.tsx`?
6. Як `loading.tsx` пов'язаний з React Suspense і потоковим рендерингом?
7. Чому в Next.js 15 `params` є Promise?

## Рекомендована література

1. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
2. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
3. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
4. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
