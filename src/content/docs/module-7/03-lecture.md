---
title: "Маршрутизація App Router: layouts, loading, error"
description: "Як App Router перетворює папки на URL, як працюють вкладені layouts і template, динамічні сегменти й асинхронні params, групи маршрутів і приватні папки, спеціальні файли loading.tsx, error.tsx і not-found.tsx, а також навігація через Link, useRouter, usePathname і redirect."
type: lecture
pair: 3
topic: 114
---

## Мета заняття

- Зрозуміти, як App Router будує маршрути з папок і файлів, що таке сегмент маршруту.
- Вміти створювати вкладені макети (layouts) і розуміти, чому вони не перемонтовуються при навігації.
- Працювати з динамічними сегментами `[id]`, catch-all сегментами та асинхронними `params` і `searchParams`.
- Організовувати код через групи маршрутів `(group)`, приватні папки `_folder` і колокацію.
- Знати призначення спеціальних файлів `loading.tsx`, `error.tsx`, `not-found.tsx` та їхнє місце в ієрархії.
- Використовувати засоби навігації: `Link`, `useRouter`, `usePathname`, `useSearchParams`, `redirect`, `notFound`.

## План лекції

1. Сегменти і файлова маршрутизація.
2. Сторінки і макети (layouts). Вкладені layouts. Template.
3. Динамічні сегменти. Асинхронні `params` і `searchParams`.
4. Організація проєкту: групи маршрутів, приватні папки, колокація.
5. `loading.tsx` і потоковий рендеринг.
6. `error.tsx` і `global-error.tsx`.
7. `not-found.tsx` і функція `notFound()`.
8. Ієрархія спеціальних файлів.
9. Навігація: `Link`, хуки маршрутизатора, `redirect`.
10. Огляд: паралельні та перехоплювальні маршрути.

Приклад для лекції — інтернет-книгарня «Книжкова полиця» з лекції 1.

## 1. Сегменти і файлова маршрутизація

URL складається з **сегментів** (segments), розділених `/`. У App Router кожному сегменту відповідає **папка** в `app/`:

```text
URL:      /   catalog   /   fiction   /   42
          │      │              │          │
Папки:   app/ catalog/      fiction/     [id]/
         (корінь)  (статичний)  (статичний)  (динамічний)
```

Щоб сегмент став **доступним за адресою**, у папці має бути файл `page.tsx`. Папка без `page.tsx` лише формує шлях для вкладених маршрутів:

```text
app/
├── page.tsx                  → /
├── catalog/
│   ├── page.tsx              → /catalog
│   └── [genre]/
│       └── page.tsx          → /catalog/fiction, /catalog/poetry …
├── account/                  ← немає page.tsx: /account дасть 404
│   ├── orders/page.tsx       → /account/orders
│   └── settings/page.tsx     → /account/settings
└── about/page.tsx            → /about
```

Порівняння з тим, що ми бачили раніше:

| | React Router (модуль 5) | Angular Router (модуль 6) | Next.js App Router |
|---|---|---|---|
| Де описано маршрути | `createBrowserRouter([...])` у коді | Масив `Routes` у `app.routes.ts` | Структура папок у `app/` |
| Вкладені маршрути | `children` + `<Outlet />` | `children` + `<router-outlet>` | Вкладені папки + `layout.tsx` з `children` |
| Параметр | `:id`, `useParams()` | `:id`, `input()` / `ActivatedRoute` | Папка `[id]`, проп `params` |
| Сторінка 404 | Маршрут `*` | Маршрут `**` | `not-found.tsx` |

Правило «одна папка — один сегмент» робить структуру сайту видимою прямо в дереві файлів: відкрив `app/` — побачив карту сайту.

:::note[Які файли стають маршрутом]
Публічно доступним є лише вміст, який повертають `page.tsx` або `route.ts`. Решта файлів у папці (компоненти, стилі, тести, утиліти) **не** стає маршрутом, навіть якщо лежить в `app/`. Тому компоненти, потрібні лише одній сторінці, можна тримати поруч із нею.
:::

## 2. Сторінки і макети (layouts). Вкладені layouts. Template

### Сторінка

`page.tsx` експортує за замовчуванням компонент, який відображає унікальний вміст маршруту:

```tsx title="app/about/page.tsx"
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Про нас',
};

export default function AboutPage() {
  return <h1>Про книгарню</h1>;
}
```

### Макет

**Макет** (layout) — спільна обгортка для сегмента і **всіх вкладених** у нього маршрутів. Він отримує проп `children` — це вкладений макет або сторінка.

```tsx title="app/account/layout.tsx"
import Link from 'next/link';

export default function AccountLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="account">
      <aside>
        <h2>Особистий кабінет</h2>
        <nav>
          <Link href="/account/orders">Замовлення</Link>
          <Link href="/account/settings">Налаштування</Link>
        </nav>
      </aside>
      <section>{children}</section>
    </div>
  );
}
```

Тепер `/account/orders` і `/account/settings` мають спільне бокове меню, а `layout.tsx` кореня — спільну шапку і футер для всього сайту. Макети **вкладаються** один в один:

```text
/account/orders

RootLayout (app/layout.tsx)            ← <html>, <body>, шапка, футер
└── AccountLayout (app/account/layout.tsx)   ← бокове меню кабінету
    └── OrdersPage (app/account/orders/page.tsx)
```

### Макети зберігають стан

Ключова властивість: під час переходу між сторінками **всередині** макета сам макет **не перемонтовується** і не рендериться заново. Next.js оновлює лише змінену частину дерева.

```text
Перехід /account/orders → /account/settings

RootLayout       — не змінюється
AccountLayout    — не змінюється (стан клієнтських компонентів усередині зберігається)
OrdersPage  ──►  SettingsPage   — замінюється
```

Наслідки:

- якщо в макеті є поле пошуку або відкрите бокове меню — його стан збережеться;
- макет **не отримує** поточний `pathname`; щоб підсвітити активний пункт меню, використовують клієнтський компонент з `usePathname` (розділ 9);
- макет не має доступу до `searchParams` — вони потрібні сторінці, а не обгортці.

### Кореневий макет

`app/layout.tsx` обов'язковий і єдиний містить `<html>` і `<body>`. Next.js не створює `index.html` — документ будується саме з кореневого макета.

### Template

Іноді потрібно, щоб обгортка **перемонтовувалася** при кожному переході: анімація появи сторінки, скидання стану форми, логування переглядів. Для цього замість (або разом з) `layout.tsx` створюють `template.tsx` з тим самим API:

```tsx title="app/catalog/template.tsx"
export default function CatalogTemplate({ children }: { children: React.ReactNode }) {
  return <div className="fade-in">{children}</div>;
}
```

На відміну від макета, стан і ефекти всередині template скидаються при кожному переході. На практиці `template.tsx` потрібен рідко.

## 3. Динамічні сегменти. Асинхронні `params` і `searchParams`

### Динамічний сегмент

Коли частина URL заздалегідь невідома (id книги, slug статті), назву папки беруть у квадратні дужки:

```text
app/books/[id]/page.tsx   →  /books/1, /books/42, /books/abc
```

Значення сегмента сторінка отримує через проп `params`. Починаючи з Next.js 15 це **Promise**:

```tsx title="app/books/[id]/page.tsx"
type BookPageProps = {
  params: Promise<{ id: string }>;
};

export default async function BookPage({ params }: BookPageProps) {
  const { id } = await params;
  return <h1>Книга #{id}</h1>;
}
```

- Значення параметра — **завжди рядок**: `'42'`, а не `42`. Для пошуку за числовим id використовуйте `Number(id)`.
- Назва в дужках стає ключем: папка `[slug]` → `params.slug`.
- `params` отримують також `layout.tsx`, `template.tsx`, `generateMetadata` (пара 13) і Route Handlers (пара 11).

:::tip[Типи-помічники PageProps і LayoutProps]
У свіжих версіях Next.js під час `next dev` або `next build` генеруються глобальні типи `PageProps<'/books/[id]'>` і `LayoutProps<'/account'>`, які знають, які параметри має маршрут. Запис `export default async function BookPage(props: PageProps<'/books/[id]'>)` еквівалентний ручному типу вище. У курсі ми пишемо типи вручну — так зрозуміліше, звідки беруться дані.
:::

### Чому params — Promise

Асинхронні `params` дозволяють Next.js почати рендер усього, що **не залежить** від параметрів (макети, статичні частини), не чекаючи на їх обчислення. Це основа потокового рендерингу і частково статичних сторінок. Синхронний доступ `params.id` у Next.js 16 не працює.

У **клієнтському** компоненті `async` використовувати не можна. Там є два способи:

```tsx
'use client';

import { use } from 'react';
import { useParams } from 'next/navigation';

// 1) Розгорнути Promise з пропсів хуком use()
function BookClient({ params }: { params: Promise<{ id: string }> }) {
  const { id } = use(params);
  return <p>Клієнтський компонент, книга {id}</p>;
}

// 2) Прочитати параметри поточного URL хуком useParams()
function BackToBook() {
  const { id } = useParams<{ id: string }>();
  return <a href={`/books/${id}`}>Назад до книги</a>;
}
```

### Catch-all і необов'язкові catch-all сегменти

| Папка | Збігається з | `params` |
|---|---|---|
| `app/books/[id]/` | `/books/42` | `{ id: '42' }` |
| `app/docs/[...slug]/` | `/docs/a`, `/docs/a/b/c` (але не `/docs`) | `{ slug: ['a', 'b', 'c'] }` |
| `app/shop/[[...filters]]/` | `/shop`, `/shop/fiction/new` | `{}` або `{ filters: ['fiction', 'new'] }` |

Catch-all (`[...slug]`) зручний для документації чи вкладених категорій довільної глибини.

### searchParams

Параметри рядка запиту (`/catalog?genre=fiction&page=2`) **сторінка** отримує пропом `searchParams` — теж Promise:

```tsx title="app/catalog/page.tsx"
type CatalogPageProps = {
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function CatalogPage({ searchParams }: CatalogPageProps) {
  const { genre, page = '1' } = await searchParams;
  return (
    <h1>
      Каталог: {genre ?? 'усі жанри'}, сторінка {page}
    </h1>
  );
}
```

:::caution[searchParams робить сторінку динамічною]
Значення параметрів запиту невідомі під час збирання, тому сторінка, яка читає `searchParams`, рендериться **на кожен запит** (позначка `ƒ` у `next build`). Не читайте їх «про всяк випадок» там, де можна обійтися статикою. Пошук і пагінацію через `searchParams` ми зробимо на практичній 8.
:::

## 4. Організація проєкту: групи маршрутів, приватні папки, колокація

### Групи маршрутів `(name)`

Папка з назвою в **круглих дужках** не додає сегмент до URL. Її використовують, щоб згрупувати маршрути або дати групі власний макет:

```text
app/
├── (shop)/
│   ├── layout.tsx            ← макет магазину: шапка з кошиком
│   ├── page.tsx              → /
│   └── books/[id]/page.tsx   → /books/42
└── (auth)/
    ├── layout.tsx            ← мінімальний макет: лише логотип по центру
    ├── login/page.tsx        → /login
    └── register/page.tsx     → /register
```

`/login` не має шапки магазину, хоча обидві групи лежать в одному `app/`. Важливо, щоб дві групи не містили сторінок з однаковим кінцевим URL — це помилка збирання.

### Приватні папки `_name`

Папка, що починається з підкреслення, **повністю виключається** з маршрутизації, навіть якщо в ній є `page.tsx`. Так позначають службовий код усередині `app/`:

```text
app/books/
├── _components/
│   ├── BookGallery.tsx
│   └── PriceTag.tsx
├── [id]/page.tsx
└── page.tsx
```

### Колокація і папка src

| Стратегія | Як виглядає | Коли зручно |
|---|---|---|
| Усе спільне поза `app/` | `src/components/`, `src/lib/`, `src/app/` лише маршрути | Невеликі та середні проєкти (наш DevNotes) |
| Колокація за функцією | Компоненти сторінки в `app/books/_components/` | Великі проєкти, де кожен розділ має багато своїх компонентів |
| Змішана | Спільне — у `src/components/`, специфічне — поруч зі сторінкою | Найпоширеніший варіант |

Next.js не нав'язує жодного варіанта — головне, щоб у команді була єдина домовленість.

## 5. `loading.tsx` і потоковий рендеринг

Серверний компонент сторінки може чекати на дані (запит до API триває 1–2 секунди). Щоб користувач не дивився на «завислу» сторінку, у папку сегмента додають `loading.tsx`:

```tsx title="app/books/[id]/loading.tsx"
export default function BookLoading() {
  return (
    <div className="skeleton" aria-busy="true" aria-live="polite">
      <div className="skeleton__cover" />
      <div className="skeleton__line" />
      <div className="skeleton__line skeleton__line--short" />
    </div>
  );
}
```

Next.js автоматично обгортає сторінку сегмента в `<Suspense>` з цим компонентом як `fallback`:

```tsx
// Що Next.js будує «під капотом»
<BooksLayout>
  <Suspense fallback={<BookLoading />}>
    <BookPage />
  </Suspense>
</BooksLayout>
```

Як це виглядає для користувача:

```text
0 мс     сервер одразу надсилає: шапка + макет + скелетон (loading.tsx)
         ── користувач бачить структуру сторінки і може клікати меню
1200 мс  дані готові → сервер дописує в ту саму відповідь HTML книги
         ── скелетон замінюється вмістом без перезавантаження
```

Важливі деталі:

- `loading.tsx` закриває сторінку і вкладені сегменти, але **не** `layout.tsx` того самого рівня: макет показується одразу.
- При клієнтській навігації (`Link`) скелетон показується миттєво, а макет не перерендерюється.
- Скелетон краще за спінер: він повторює форму майбутнього вмісту, і сторінка менше «стрибає».
- Для більш точного контролю (наприклад, показати пост одразу, а коментарі — пізніше) використовують власні `<Suspense>` усередині сторінки. Це тема лекції 7.

:::note
Якщо сторінка статична (згенерована під час `next build`), дані вже готові, і `loading.tsx` у production ви майже не побачите. Він потрібен для динамічних сторінок і для клієнтських переходів, поки завантажується вміст наступної сторінки.
:::

## 6. `error.tsx` і `global-error.tsx`

### Межа помилок для сегмента

Якщо під час рендеру сталася помилка (API повернуло 500, `JSON.parse` упав), без обробки користувач побачить стандартну сторінку помилки. Файл `error.tsx` створює **межу помилок** (Error Boundary) для сегмента: падає лише частина сторінки, а макети і навігація лишаються робочими.

```tsx title="app/books/error.tsx"
'use client'; // обов'язково: межі помилок у React — клієнтські

import { useEffect } from 'react';

export default function BooksError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Тут можна надіслати помилку в сервіс моніторингу
    console.error(error);
  }, [error]);

  return (
    <div role="alert">
      <h2>Не вдалося завантажити книги</h2>
      <p>Спробуйте ще раз через кілька секунд.</p>
      <button onClick={() => reset()}>Спробувати ще раз</button>
    </div>
  );
}
```

| Проп | Що містить |
|---|---|
| `error` | Об'єкт помилки. У production для помилок із серверних компонентів `message` замінюється загальним текстом, щоб не розкрити деталі сервера |
| `error.digest` | Хеш помилки, за яким її можна знайти в серверних логах |
| `reset` | Функція, що повторно рендерить сегмент — корисно для тимчасових збоїв мережі |

```tsx
// Що Next.js будує «під капотом»
<BooksLayout>
  <ErrorBoundary fallback={<BooksError />}>
    <Suspense fallback={<BooksLoading />}>
      <BooksPage />
    </Suspense>
  </ErrorBoundary>
</BooksLayout>
```

:::caution[error.tsx не ловить помилки свого layout]
Межа помилок знаходиться **всередині** макета того самого сегмента. Якщо помилка сталася в `app/books/layout.tsx`, її обробить `error.tsx` **батьківського** сегмента (наприклад, `app/error.tsx`).
:::

### Очікувані й неочікувані помилки

| Тип | Приклад | Як обробляти |
|---|---|---|
| **Очікувані** | Книги з таким id немає, форма заповнена неправильно | Явно в коді: `notFound()`, повідомлення валідації, повернення стану з Server Action (пара 9) |
| **Неочікувані** | Впав сервер API, помилка в коді | Кинути виняток, його перехопить `error.tsx` |

`error.tsx` — не заміна перевіркам: не варто кидати виняток, коли користувач просто ввів неправильний email.

### global-error.tsx

Помилку в **кореневому** макеті перехопити `app/error.tsx` не може (він усередині макета). Для цього існує `app/global-error.tsx` — він замінює весь документ, тому має містити власні `<html>` і `<body>`. Як і `error.tsx`, він має директиву `'use client'` і отримує `error` та `reset`. Цей файл спрацьовує вкрай рідко, але без нього користувач у такій ситуації побачить стандартну сторінку помилки.

## 7. `not-found.tsx` і функція `notFound()`

### Глобальна 404

Файл `app/not-found.tsx` показується для **будь-якої** адреси, якій не відповідає жоден маршрут (`/abrakadabra`). Відповідь матиме HTTP-статус **404**.

```tsx title="app/not-found.tsx"
import Link from 'next/link';

export default function NotFound() {
  return (
    <main>
      <h1>404 — сторінку не знайдено</h1>
      <p>Можливо, книгу вже прибрали з каталогу.</p>
      <Link href="/">На головну</Link>
    </main>
  );
}
```

### notFound() для неіснуючих даних

Маршрут `/books/[id]` збігається з **будь-яким** id, навіть `/books/999999`. Що книги немає, знає лише код сторінки. Для цього викликають `notFound()` з `next/navigation`:

```tsx title="app/books/[id]/page.tsx"
import { notFound } from 'next/navigation';

export default async function BookPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const book = await getBook(id); // повертає null, якщо не знайдено

  if (!book) {
    notFound(); // далі код не виконується
  }

  return <h1>{book.title}</h1>; // TypeScript знає: тут book не null
}
```

`notFound()` кидає спеціальний виняток, рендер переривається, і Next.js показує **найближчий** `not-found.tsx` угору по дереву — наприклад, `app/books/[id]/not-found.tsx` з текстом «Книгу не знайдено» і посиланням на каталог. Якщо його немає — кореневий `app/not-found.tsx`.

Тип повернення `notFound()` — `never`, тому TypeScript розуміє, що після перевірки `book` вже не `null`.

## 8. Ієрархія спеціальних файлів

У межах одного сегмента спеціальні файли вкладаються в чітко визначеному порядку:

```tsx
<Layout>                         {/* layout.tsx */}
  <Template>                     {/* template.tsx */}
    <ErrorBoundary fallback={<Error />}>          {/* error.tsx */}
      <Suspense fallback={<Loading />}>           {/* loading.tsx */}
        <NotFoundBoundary fallback={<NotFound />}> {/* not-found.tsx */}
          <Page />               {/* page.tsx */}
        </NotFoundBoundary>
      </Suspense>
    </ErrorBoundary>
  </Template>
</Layout>
```

Для вкладеного сегмента вся ця структура повторюється на місці `children` батьківського макета:

```text
app/
├── layout.tsx
├── error.tsx           ← ловить помилки в /books/** (крім app/layout.tsx)
├── not-found.tsx       ← 404 для невідомих URL
└── books/
    ├── layout.tsx
    ├── loading.tsx     ← скелетон списку книг і вкладених сторінок
    ├── error.tsx       ← ловить помилки в /books/** (крім books/layout.tsx)
    └── [id]/
        ├── page.tsx
        └── not-found.tsx   ← «Книгу не знайдено» для notFound() у [id]/page.tsx
```

Правило: **найближчий** файл угору по дереву обробляє ситуацію. Якщо у вкладеному сегменті немає свого `loading.tsx` чи `error.tsx`, діє файл батьківського сегмента.

## 9. Навігація: `Link`, хуки маршрутизатора, `redirect`

### Компонент Link

`Link` з `next/link` — основний спосіб переходу між сторінками:

```tsx
import Link from 'next/link';

<Link href="/books/42">Кобзар</Link>
<Link href={{ pathname: '/catalog', query: { genre: 'poetry' } }}>Поезія</Link>
<Link href="/cart" replace>Кошик</Link>          {/* замінити запис в історії */}
<Link href="/terms" prefetch={false}>Умови</Link> {/* не завантажувати заздалегідь */}
<Link href="/catalog#new" scroll={false}>Новинки</Link>
```

Що дає `Link` порівняно з `<a>`:

- **клієнтська навігація**: без перезавантаження документа, макети і стан зберігаються;
- **попереднє завантаження** (prefetch): у production посилання, що з'явилися в області видимості, завантажуються заздалегідь, тому перехід здається миттєвим;
- у результаті все одно рендериться звичайний `<a href>` — посилання працює і без JS, його бачать пошукові роботи, можна відкрити в новій вкладці.

### Хуки з `next/navigation`

Хуки працюють **лише в клієнтських компонентах** (`"use client"`):

| Хук | Повертає | Приклад використання |
|---|---|---|
| `usePathname()` | Поточний шлях: `'/books/42'` | Підсвічування активного пункту меню |
| `useSearchParams()` | `URLSearchParams` поточного URL (лише читання) | Поле пошуку, що показує поточний `?q=` |
| `useParams()` | Динамічні параметри: `{ id: '42' }` | Клієнтський компонент глибоко в дереві |
| `useRouter()` | Об'єкт з методами `push`, `replace`, `back`, `forward`, `refresh`, `prefetch` | Перехід після події: вибір у `<select>`, кнопка «Назад» |

Активне посилання — типова задача:

```tsx title="components/NavLink.tsx"
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';

export default function NavLink({ href, children }: { href: string; children: React.ReactNode }) {
  const pathname = usePathname();
  const isActive = href === '/' ? pathname === '/' : pathname.startsWith(href);

  return (
    <Link href={href} className={isActive ? 'nav-link active' : 'nav-link'}
          aria-current={isActive ? 'page' : undefined}>
      {children}
    </Link>
  );
}
```

Шапка, у якій використано `NavLink`, може залишатися серверним компонентом — клієнтським стає лише сам `NavLink`.

Програмна навігація потрібна, коли перехід викликає не клік по посиланню, а подія: `router.push('/catalog?genre=poetry')` у обробнику `onChange` списку жанрів або `router.back()` для кнопки «Назад».

`router.refresh()` заслуговує окремої згадки: він повторно запитує серверні компоненти поточної сторінки, не скидаючи клієнтський стан. Знадобиться, коли дані на сервері змінилися.

### redirect і permanentRedirect

На сервері (серверний компонент, Server Action, Route Handler) перенаправлення виконують функціями:

```tsx title="app/account/page.tsx"
import { redirect } from 'next/navigation';

export default function AccountPage() {
  // /account не має власного вмісту — ведемо на замовлення
  redirect('/account/orders');
}
```

| Функція | Статус | Коли |
|---|---|---|
| `redirect(url)` | 307 (тимчасове) | Після входу, після відправлення форми, «порожній» розділ |
| `permanentRedirect(url)` | 308 (постійне) | Сторінка назавжди переїхала, наприклад змінився slug |

Для перенаправлень, відомих заздалегідь (стара адреса → нова), є також `redirects` у `next.config.ts`, а для перевірок до рендеру — проміжний шар перед маршрутами (пара 11).

## 10. Огляд складних маршрутів: паралельні та перехоплювальні

**Паралельні маршрути** (parallel routes) — папки-слоти зі знаком `@` (`app/dashboard/@sales/page.tsx`), які макет отримує як додаткові пропси поруч із `children`; кожен слот має власні `loading` і `error`. **Перехоплювальні маршрути** (intercepting routes) — папки з префіксом `(.)`, `(..)`, що дозволяють при клієнтському переході показати сторінку в модальному вікні поверх поточної, а при прямому відкритті URL — як звичайну сторінку (класичний приклад — фото в стрічці соцмережі). У DevNotes вони не потрібні; деталі — у розділі *Routing* документації Next.js.

## Підсумки

- Кожна папка в `app/` — **сегмент** URL; маршрутом стає лише папка з `page.tsx` (або `route.ts`).
- `layout.tsx` — спільна обгортка сегмента; макети **вкладаються** і **не перемонтовуються** при навігації. `template.tsx` — обгортка, що створюється заново.
- Динамічні сегменти `[id]`, `[...slug]`, `[[...slug]]`; `params` і `searchParams` — **Promise**, їх дочікуються через `await` (у клієнті — `use()` або `useParams()`).
- Групи `(name)` не впливають на URL і дозволяють різні макети; приватні папки `_name` виключаються з маршрутизації.
- `loading.tsx` = автоматичний `<Suspense>`; показується, поки сторінка чекає на дані.
- `error.tsx` — клієнтська межа помилок з `error` і `reset`; не ловить помилки свого `layout`. Для кореневого макета — `global-error.tsx`.
- `not-found.tsx` + `notFound()` — сторінка 404 для невідомих URL і неіснуючих даних.
- Навігація: `Link` (prefetch, клієнтські переходи), хуки `usePathname`, `useSearchParams`, `useParams`, `useRouter` з `next/navigation` (лише в клієнтських компонентах), `redirect`/`permanentRedirect` на сервері.

## Контрольні питання

1. Як App Router визначає, які папки стають маршрутами? Чи стане маршрутом файл `app/books/BookCard.tsx`?
2. Чим `layout.tsx` відрізняється від `template.tsx`? Наведіть приклад, коли потрібен саме template.
3. Що відбувається з макетом при переході між двома дочірніми сторінками?
4. Як отримати значення динамічного сегмента в серверному компоненті? А в клієнтському?
5. Чому `params` у Next.js 15+ є Promise? Якого типу значення `id` і чому?
6. Чим відрізняються `[...slug]` і `[[...slug]]`?
7. Для чого використовують групи маршрутів `(name)` і приватні папки `_name`?
8. Як `loading.tsx` пов'язаний з `<Suspense>`? Чи закриває він `layout.tsx` того самого сегмента?
9. Чому `error.tsx` обов'язково клієнтський? Що роблять пропси `error.digest` і `reset`?
10. Коли показується `not-found.tsx`? Як показати 404 для `/books/999999`, якщо маршрут `[id]` існує?
11. Які переваги має `Link` над `<a>`? Чому `useRouter` не можна імпортувати з `next/router`?
12. Чим `redirect()` відрізняється від `permanentRedirect()`?

## Домашнє завдання

1. Для інтернет-книгарні з лекції намалюйте текстом повне дерево папок `app/` з усіма сторінками, макетами, `loading.tsx`, `error.tsx`, `not-found.tsx`. Використайте щонайменше одну групу маршрутів і один динамічний сегмент.
2. Поверніться до дерева папок DevNotes, яке ви склали вдома після практичної 2. Доповніть його: де буде вкладений макет розділу постів, де — скелетон, обробка помилок і 404 для неіснуючого поста? Перевіримо на практичній 4.
3. Напишіть (на папері або в редакторі) компонент `Breadcrumbs` («хлібні крихти»), який за `usePathname()` будує ланцюжок посилань: `/catalog/poetry/42` → «Головна / catalog / poetry / 42». Подумайте, серверним чи клієнтським він має бути і чому.

**Що здати:** текстові дерева папок (пункти 1–2) і код компонента `Breadcrumbs`.
