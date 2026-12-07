---
title: "Кешування та ревалідація даних у Next.js"
description: "Студент порівнює статичні, ISR і динамічні сторінки, налаштовує кешування fetch і ревалідацію за часом, а також оновлює кеш на вимогу через Server Action і теги."
type: self
topic: 12
---

## Мета роботи

- **Освітня (навчальна):** ознайомитися з механізмами кешування в Next.js 15: кешуванням `fetch`, статичним і динамічним рендерингом, ревалідацією за часом (`revalidate`) та на вимогу (`revalidatePath`, `revalidateTag`).
- **Дослідна (розвиваюча):** розвивати вміння обирати стратегію кешування відповідно до частоти оновлення даних і вимог до їх актуальності.
- **Виховна (патріотична):** виховувати відповідальне ставлення до актуальності інформації, що надається користувачам, та до раціонального використання серверних ресурсів.

:::note[Обсяг і звітність]
**1 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом, `README.md` зі звітом `next build`, скриншотами часу генерації сторінок і таблицею вибору стратегій кешування.
:::

## Короткі теоретичні відомості

**Кешування** дозволяє не виконувати повторно дорогі операції (запити до API, бази даних, рендеринг) і віддавати збережений результат. У Next.js кешуються результати запитів (**Data Cache**) та готові сторінки (**Full Route Cache**).

### Опції fetch

У Next.js 15 `fetch` **за замовчуванням не кешується**. Кешування вмикається явно:

| Опція | Поведінка |
|---|---|
| `cache: 'force-cache'` | кешувати (статичні дані) |
| `cache: 'no-store'` | завжди отримувати свіжі дані |
| `next: { revalidate: 60 }` | кешувати й оновлювати не частіше ніж раз на 60 с |
| `next: { tags: ['news'] }` | присвоїти тег для подальшої ревалідації |

### Ревалідація за часом (ISR)

Реалізує стратегію **stale-while-revalidate**: після закінчення інтервалу перший запит ще отримує стару версію, а у фоні генерується нова. Для всього сегмента інтервал задається експортом `export const revalidate = 60`.

```text
0 с   ── генерація ── версія A
30 с  ── запит ────── версія A (кеш свіжий)
65 с  ── запит ────── версія A (застаріла) + у фоні генерується B
66 с  ── запит ────── версія B
```

### Ревалідація на вимогу

Функції `revalidatePath('/news')` та `revalidateTag('news')` з `next/cache` — зазвичай у Server Action або Route Handler після зміни даних.

### Статичний чи динамічний маршрут

Динамічні API (`cookies()`, `headers()`, `searchParams`) роблять маршрут динамічним. Явно це задається через `export const dynamic = 'force-dynamic'` або `'force-static'`. Для кешування не-fetch операцій (запитів до бази) існує `unstable_cache`; у новіших версіях Next.js розвивається директива `'use cache'`.

:::note[Next.js 16]
У Next.js 16 `revalidateTag` приймає другий аргумент — профіль кешу: `revalidateTag('news', 'max')`, а з увімкненим `cacheComponents` рекомендованим способом кешування стає директива `'use cache'` з `cacheLife()` і `cacheTag()`. Якщо ваш проєкт на 16-й версії — орієнтуйтеся на актуальну документацію; суть стратегій не змінюється.
:::

```tsx title="app/news/page.tsx"
import { revalidateTag } from 'next/cache';

export default async function NewsPage() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5', {
    next: { revalidate: 60, tags: ['news'] },
  });
  const news: { id: number; title: string }[] = await res.json();

  async function refresh() {
    'use server';
    revalidateTag('news');
  }

  return (
    <main>
      <p>Згенеровано: {new Date().toLocaleTimeString('uk-UA')}</p>
      <form action={refresh}>
        <button>Оновити новини</button>
      </form>
      <ul>{news.map(n => <li key={n.id}>{n.title}</li>)}</ul>
    </main>
  );
}
```

## Завдання

### Завдання 1. Стратегії кешування

1. Створіть три сторінки з даними з публічного API, що повертає змінні дані (наприклад, `https://www.randomnumberapi.com/api/v1.0/random` або `https://worldtimeapi.org/api/timezone/Europe/Kyiv`):

   | Маршрут | Налаштування fetch |
   |---|---|
   | `/static` | `cache: 'force-cache'` |
   | `/isr` | `next: { revalidate: 30 }` |
   | `/dynamic` | `cache: 'no-store'` |

2. На кожній сторінці виведіть **час генерації** і отримане значення.
3. Зберіть проєкт (`npm run build && npm start`), проаналізуйте звіт `next build` та опишіть поведінку кожної сторінки при оновленні в різні моменти часу.

```tsx title="app/isr/page.tsx"
export default async function IsrPage() {
  const res = await fetch('https://www.randomnumberapi.com/api/v1.0/random', {
    next: { revalidate: 30 },
  });
  const [value] = (await res.json()) as number[];
  return (
    <p>
      Число: {value} · згенеровано {new Date().toLocaleTimeString('uk-UA')}
    </p>
  );
}
```

Очікуваний фрагмент звіту:

```text
├ ○ /static
├ ○ /isr           30s
└ ƒ /dynamic
```

### Завдання 2. Ревалідація на вимогу

1. Створіть сторінку «Оголошення коледжу», що читає дані з локального JSON-файлу (через `fs/promises`) з кешуванням `unstable_cache` і тегом `announcements`.
2. Додайте сторінку `/admin` з формою додавання оголошення: Server Action записує нове оголошення у файл і викликає `revalidateTag('announcements')` та `revalidatePath('/')`.
3. Перевірте, що нове оголошення з'являється **без повторного збирання**.

```ts title="lib/announcements.ts"
import { readFile } from 'node:fs/promises';
import { unstable_cache } from 'next/cache';

export type Announcement = { id: number; text: string; date: string };

export const getAnnouncements = unstable_cache(
  async (): Promise<Announcement[]> =>
    JSON.parse(await readFile('data/announcements.json', 'utf8')),
  ['announcements'],
  { tags: ['announcements'] },
);
```

4. Складіть таблицю:

| Тип даних | Рекомендована стратегія | Обґрунтування |
|---|---|---|
| Курс валют | | |
| Розклад занять | | |
| Новини | | |
| Профіль користувача | | |

:::tip[Завдання підвищеної складності]
Створіть Route Handler `/api/revalidate`, який приймає секретний токен зі змінної середовища та тег і виконує ревалідацію — для виклику із зовнішньої CMS.
:::

## Методичні рекомендації

- Опрацюйте розділи «Caching and Revalidating» та «fetch» документації Next.js. У Next.js 15 запити `fetch` за замовчуванням **не кешуються**; кешування вмикається явно.
- Поведінку кешування перевіряйте **лише в продакшн-режимі** (`npm run build && npm start`): у `next dev` дані оновлюються при кожному запиті.
- Відображайте на сторінці час генерації (`new Date().toLocaleTimeString('uk-UA')`) — так легко побачити, чи сторінка взята з кешу.
- Аналізуйте звіт `next build`: ○ — статичний маршрут, ƒ — динамічний. Фіксуйте, як змінюється тип маршруту після змін у коді.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Три стратегії працюють і задокументовані зі звітом збирання, ревалідація на вимогу оновлює дані без перезбирання, обґрунтована таблиця стратегій; для 12 балів — Route Handler з токеном |
| 7–9 | Достатній | Обидва завдання виконано, але аналіз поведінки чи таблиця неповні |
| 4–6 | Середній | Виконано лише одне завдання або перевірку зроблено в режимі розробки |
| 1–3 | Початковий | Кешування не налаштовано, звіт відсутній |

## Контрольні питання

1. Чи кешується `fetch` за замовчуванням у Next.js 15?
2. Що означає `next: { revalidate: 60 }`?
3. Яка функція виконує ревалідацію за тегом?
4. Чому кешування треба перевіряти в продакшн-режимі?
5. Поясніть принцип stale-while-revalidate на прикладі сторінки новин.
6. Які дії роблять маршрут динамічним?

## Рекомендована література

1. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
2. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
3. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
