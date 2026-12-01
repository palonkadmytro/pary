---
title: "Завантаження даних: fetch, caching, revalidate"
description: "Як отримувати дані в серверних компонентах Next.js, як працює розширений fetch з опціями cache і next.revalidate, які шари кешування існують, чим статичний рендеринг відрізняється від динамічного, як працюють ISR, generateStaticParams, revalidatePath/revalidateTag, паралельні запити, React cache і потокова передача через Suspense."
type: lecture
pair: 7
topic: 118
---

## Мета заняття

- Навчитися отримувати дані в серверних компонентах через `async`/`await` і розуміти, чому тут не потрібен `useEffect`.
- Знати розширені опції `fetch` у Next.js: `cache`, `next.revalidate`, `next.tags`, і поведінку за замовчуванням у Next.js 15+.
- Розрізняти шари кешування: мемоїзація запитів, Data Cache, Full Route Cache, Router Cache.
- Розуміти статичний і динамічний рендеринг та знати, що робить маршрут динамічним.
- Застосовувати інкрементальну статичну регенерацію (ISR), `generateStaticParams` і `dynamicParams`.
- Знати способи ревалідації на вимогу: `revalidatePath` і `revalidateTag`.
- Уникати водоспадів запитів: паралельні запити, `Promise.all`, потокова передача через `Suspense`.
- Використовувати `cache` з React для дедуплікації запитів, що не є `fetch`.
- Мати уявлення про нову модель Cache Components (`"use cache"`) у Next.js 16.

## План лекції

1. Дані в серверних компонентах.
2. Розширений `fetch`: опції кешування.
3. Шари кешування Next.js.
4. Статичний і динамічний рендеринг.
5. ISR: ревалідація за часом, `generateStaticParams`.
6. Ревалідація на вимогу: `revalidatePath`, `revalidateTag`.
7. Послідовні та паралельні запити.
8. Потокова передача: `loading.tsx` і `Suspense`.
9. `cache` з React і запити не через `fetch`.
10. Помилки і відсутні дані.
11. Коли дані потрібні в браузері.
12. Огляд: Cache Components у Next.js 16.

Приклад для лекції — каталог інтернет-магазину на [DummyJSON Products](https://dummyjson.com/docs/products): список товарів, сторінка товару, категорії, пошук.

## 1. Дані в серверних компонентах

### Як було в SPA

У модулі 5 дані завантажувалися в браузері:

```jsx
function ProductsPage() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let ignore = false;
    fetch('https://dummyjson.com/products')
      .then((res) => res.json())
      .then((data) => { if (!ignore) setProducts(data.products); })
      .catch((err) => { if (!ignore) setError(err); })
      .finally(() => { if (!ignore) setLoading(false); });
    return () => { ignore = true; };
  }, []);
  // ...
}
```

Три стани, прапорець проти гонки, ручна обробка помилок — і все одно спочатку користувач бачить спінер.

### Як у Next.js

```tsx title="app/products/page.tsx"
type Product = { id: number; title: string; price: number; thumbnail: string };

export default async function ProductsPage() {
  const res = await fetch('https://dummyjson.com/products?limit=20');
  if (!res.ok) throw new Error('Не вдалося завантажити товари');
  const data: { products: Product[]; total: number } = await res.json();

  return (
    <ul>
      {data.products.map((p) => (
        <li key={p.id}>{p.title} — ${p.price}</li>
      ))}
    </ul>
  );
}
```

| Задача | SPA (`useEffect`) | Серверний компонент |
|---|---|---|
| Стан завантаження | `useState` + умовний рендер | `loading.tsx` або `Suspense` |
| Обробка помилок | `try/catch` + стан `error` | `throw` → найближчий `error.tsx` |
| Гонка запитів | Прапорець `ignore` / `AbortController` | Немає: рендер виконується один раз |
| Секретні ключі | Не можна | Можна (`process.env.API_KEY`) |
| Кешування | Окрема бібліотека | Вбудоване в `fetch` і рендер |

### Де тримати функції запитів

Запити до API зручно зібрати в окремий модуль (`lib/api.ts`), позначений `server-only`. Сторінки викликають функції на кшталт `getProducts()`, а не пишуть `fetch` щоразу. Так легше змінювати адресу API, кешування і обробку помилок в одному місці.

## 2. Розширений `fetch`: опції кешування

Next.js розширює стандартний [Fetch API](https://developer.mozilla.org/uk/docs/Web/API/Fetch_API) на сервері додатковими опціями:

```ts
// 1. Кешувати безстроково (до ревалідації або нового деплою)
fetch(url, { cache: 'force-cache' });

// 2. Не кешувати: щоразу свіжий запит
fetch(url, { cache: 'no-store' });

// 3. Кешувати, але оновлювати не частіше ніж раз на 3600 секунд
fetch(url, { next: { revalidate: 3600 } });

// 4. Позначити дані тегами для ревалідації на вимогу
fetch(url, { next: { revalidate: 3600, tags: ['products'] } });
```

| Опція | Значення | Що робить |
|---|---|---|
| `cache` | `'force-cache'` | Відповідь береться з Data Cache, якщо є; інакше — запит і збереження |
| `cache` | `'no-store'` | Щоразу новий запит; маршрут стає динамічним |
| `next.revalidate` | `false` | Кешувати безстроково |
| `next.revalidate` | `0` | Не кешувати (аналог `no-store`) |
| `next.revalidate` | число, с | Кешувати на вказаний час, потім оновити |
| `next.tags` | масив рядків | Мітки для `revalidateTag` |

### Поведінка за замовчуванням у Next.js 15+

:::caution[Змінилося порівняно з Next.js 14]
У Next.js 13–14 `fetch` на сервері кешувався **за замовчуванням**, що часто дивувало розробників. Починаючи з Next.js 15, запити `fetch` **не кешуються в Data Cache за замовчуванням**. Кешування треба вмикати явно: `cache: 'force-cache'` або `next: { revalidate }`. У старих статтях і відповідях на форумах можна зустріти протилежне твердження — перевіряйте версію.
:::

Важливий нюанс: навіть якщо `fetch` без опцій не кешується, **маршрут може бути статичним**. Якщо на сторінці немає динамічних API (розділ 4), Next.js під час `next build` виконає запит один раз і збереже готовий HTML. Тобто дані «заморозяться» до наступного збирання. Щоб оновлювати такі дані, задайте `revalidate`.

### Мемоїзація запитів

У межах **одного рендеру** однакові `GET`-запити `fetch` (та сама адреса й опції) виконуються лише раз. Тому можна сміливо викликати `getProduct(id)` і в `generateMetadata`, і в сторінці, і в дочірньому компоненті — запит до API буде один.

```text
generateMetadata ──getProduct(1)──┐
page.tsx         ──getProduct(1)──┼──► один запит до dummyjson.com
ProductGallery   ──getProduct(1)──┘
```

## 3. Шари кешування Next.js

| Шар | Що зберігає | Де | Скільки живе | Як скинути |
|---|---|---|---|---|
| **Мемоїзація запитів** (Request Memoization) | Результати `fetch` | Сервер, пам'ять | Один рендер | Автоматично після рендеру |
| **Data Cache** | Відповіді `fetch` з `force-cache` / `revalidate` | Сервер, постійне сховище | Між запитами і деплоями | `revalidate`, `revalidatePath`, `revalidateTag` |
| **Full Route Cache** | HTML і RSC Payload статичних маршрутів | Сервер | До ревалідації або нового збирання | Ревалідація даних маршруту, новий деплой |
| **Router Cache** | RSC Payload відвіданих сторінок | Браузер, пам'ять | Сесія користувача, обмежений час | `router.refresh()`, Server Actions з ревалідацією |

```text
Запит користувача
      │
      ▼
[Router Cache] (браузер) ── є свіжа сторінка? ── так ──► показати
      │ ні
      ▼
[Full Route Cache] (сервер) ── маршрут статичний і є в кеші? ── так ──► HTML / RSC Payload
      │ ні
      ▼
Рендер серверних компонентів
      │ fetch(...)
      ▼
[Request Memoization] ──► [Data Cache] ──► зовнішнє API
```

:::tip
Не намагайтеся одразу запам'ятати всі шари. На практиці достатньо двох питань: «Як часто змінюються ці дані?» (обираємо `revalidate`) і «Чи залежить сторінка від конкретного користувача чи запиту?» (статична чи динамічна).
:::

## 4. Статичний і динамічний рендеринг

### Статичний рендеринг

**Статичний** (static) маршрут рендериться **під час збирання** (або у фоні під час ревалідації). Результат зберігається і віддається всім користувачам однаковим — як SSG з лекції 1. Це найшвидший варіант: сервер нічого не обчислює на запит, а CDN може роздавати сторінку з найближчої точки.

### Динамічний рендеринг

**Динамічний** (dynamic) маршрут рендериться **на кожен запит** — це SSR. Він потрібен, коли вміст залежить від запиту: cookie користувача, параметрів пошуку, заголовків.

Маршрут автоматично стає динамічним, якщо під час рендеру використано **динамічні API**:

| Що використано | Чому динамічний |
|---|---|
| `await cookies()` | Cookie в кожного користувача свої |
| `await headers()` | Заголовки кожного запиту різні |
| Проп `searchParams` сторінки | `?q=...&page=2` відомі лише під час запиту |
| `await connection()` (з `next/server`) | Явна вимога рендерити на запит |
| `fetch(..., { cache: 'no-store' })` | Дані мають бути свіжими на кожен запит |
| `draftMode()` | Режим попереднього перегляду |

```tsx title="app/search/page.tsx"
type SearchPageProps = {
  searchParams: Promise<{ q?: string }>;
};

export default async function SearchPage({ searchParams }: SearchPageProps) {
  const { q = '' } = await searchParams; // ← маршрут стає динамічним
  const res = await fetch(`https://dummyjson.com/products/search?q=${encodeURIComponent(q)}`);
  const data = await res.json();
  return <p>Знайдено: {data.total}</p>;
}
```

:::note[Асинхронні params і searchParams]
У Next.js 15+ `params`, `searchParams`, `cookies()` і `headers()` — **асинхронні**: їх потрібно дочекатися через `await`. У Next.js 16 синхронний доступ (залишений у 15-й версії для сумісності) остаточно прибрано.
:::

### Як дізнатися, який маршрут вийшов

Після `npm run build` Next.js виводить таблицю маршрутів з позначками:

```text
Route (app)
┌ ○ /
├ ○ /about
├ ƒ /search
├ ● /products/[id]
│ ├ /products/1
│ ├ /products/2
│ └ [+28 more paths]
└ ○ /products

○  (Static)   prerendered as static content
●  (SSG)      prerendered as static HTML (uses generateStaticParams)
ƒ  (Dynamic)  server-rendered on demand
```

### Конфігурація сегмента маршруту

Поведінку маршруту можна задати явно експортами з `page.tsx` або `layout.tsx` (Route Segment Config):

```tsx
// Ревалідувати сторінку не частіше ніж раз на годину (ISR)
export const revalidate = 3600;

// 'auto' (за замовчуванням) | 'force-dynamic' | 'force-static' | 'error'
export const dynamic = 'auto';

// Що робити з id, яких немає в generateStaticParams (розділ 5)
export const dynamicParams = true;
```

- `dynamic = 'force-dynamic'` — завжди рендерити на запит;
- `dynamic = 'force-static'` — завжди статично (динамічні API повертатимуть порожні значення);
- `dynamic = 'error'` — помилка збирання, якщо маршрут виявиться динамічним (корисно як «запобіжник»).

Значення `revalidate` сегмента має бути статичним числом (не обчислюватися виразом), бо Next.js аналізує його під час збирання.

## 5. ISR: ревалідація за часом, `generateStaticParams`

### Інкрементальна статична регенерація

**ISR** (Incremental Static Regeneration) — статична сторінка, яка **оновлюється у фоні** через заданий час. Поведінка відома як «stale-while-revalidate»:

```text
t = 0       збирання: сторінка згенерована, revalidate = 60
t = 30 с    запит → кеш свіжий → віддаємо збережену версію
t = 90 с    запит → кеш застарів → віддаємо СТАРУ версію і запускаємо регенерацію у фоні
t = 91 с    регенерація успішна → кеш оновлено
t = 95 с    запит → віддаємо НОВУ версію
```

Користувач ніколи не чекає на регенерацію: перший запит після закінчення терміну ще отримує стару сторінку. Якщо регенерація завершиться помилкою, лишається остання вдала версія.

Задати ISR можна двома способами — на рівні запиту або сегмента:

```tsx
// Для конкретного запиту
const res = await fetch('https://dummyjson.com/products', { next: { revalidate: 600 } });

// Для всієї сторінки
export const revalidate = 600;
```

Якщо на сторінці кілька запитів з різним `revalidate`, сторінка ревалідується за **найменшим** значенням.

### Динамічні сегменти і `generateStaticParams`

Сторінка `/products/[id]` має тисячі можливих адрес. Щоб згенерувати частину з них під час збирання, експортують функцію `generateStaticParams`, яка повертає масив параметрів:

```tsx title="app/products/[id]/page.tsx"
export async function generateStaticParams() {
  const res = await fetch('https://dummyjson.com/products?limit=30&select=id');
  const data: { products: { id: number }[] } = await res.json();

  // Значення параметрів — завжди рядки, як у назві сегмента [id]
  return data.products.map((p) => ({ id: String(p.id) }));
}

export const revalidate = 3600;
export const dynamicParams = true;

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await fetch(`https://dummyjson.com/products/${id}`, {
    next: { revalidate: 3600 },
  }).then((r) => r.json());

  return <h1>{product.title}</h1>;
}
```

| `dynamicParams` | Запит на `/products/150` (немає в списку) |
|---|---|
| `true` (за замовчуванням) | Сторінка генерується при першому запиті й далі кешується |
| `false` | 404 |

Генерувати під час збирання **всі** сторінки не обов'язково: поширена стратегія — згенерувати найпопулярніші, а решту — за першим запитом.

:::tip[Параметр select у DummyJSON]
`?select=id` просить API повернути лише поле `id` (і службові поля). Для `generateStaticParams` інші дані не потрібні — менше трафіку і швидше збирання.
:::

## 6. Ревалідація на вимогу: `revalidatePath`, `revalidateTag`

Ревалідація за часом не підходить, коли дані змінюються **через наш застосунок**: адміністратор оновив ціну, користувач додав коментар. Чекати годину, поки сторінка оновиться, — погано. Тут застосовують **ревалідацію на вимогу** (on-demand revalidation). Її викликають у Server Actions (лекція 9) або Route Handlers (лекція 11).

### `revalidatePath`

Скидає кеш для певної адреси:

```ts
import { revalidatePath } from 'next/cache';

revalidatePath('/products');               // конкретна сторінка
revalidatePath('/products/[id]', 'page');  // усі сторінки за шаблоном динамічного маршруту
revalidatePath('/', 'layout');             // увесь сайт (layout і все під ним)
```

### `revalidateTag`

Скидає всі записи Data Cache, позначені тегом, — незалежно від того, на яких сторінках ці дані використано:

```ts
// Запит позначено тегами
fetch('https://dummyjson.com/products/1', { next: { tags: ['products', 'product-1'] } });
```

```ts
import { revalidateTag } from 'next/cache';

revalidateTag('product-1', 'max'); // лише дані товару 1
revalidateTag('products', 'max');  // усі товари
```

:::note[Другий аргумент revalidateTag]
У Next.js 16 рекомендовано передавати другим аргументом профіль кешування, найчастіше `'max'`: позначені дані вважаються застарілими і оновлюються за принципом stale-while-revalidate. Виклик з одним аргументом `revalidateTag('products')` (як у Next.js 15) позначено застарілим. Для Server Actions, де користувач має одразу побачити свою зміну, Next.js 16 додає функцію `updateTag(tag)`. Детальніше — на лекції 9.
:::

| | `revalidatePath` | `revalidateTag` |
|---|---|---|
| Що скидає | Кеш конкретного маршруту | Дані з певним тегом на всіх маршрутах |
| Коли зручно | Змінилася одна сторінка | Ті самі дані показано на багатьох сторінках |
| Що треба підготувати | Нічого | Позначити `fetch` тегами |

## 7. Послідовні та паралельні запити

### Водоспад

```tsx
// ❌ Послідовно: другий запит чекає на перший, хоча вони незалежні
const product = await getProduct(id);   // 300 мс
const reviews = await getReviews(id);   // 400 мс
const related = await getRelated(id);   // 300 мс
// разом ≈ 1000 мс
```

Послідовні запити виправдані лише тоді, коли другий **залежить** від результату першого: наприклад, спочатку отримуємо пост, а з нього — `userId`, щоб завантажити автора.

### Паралельно через `Promise.all`

```tsx
// ✅ Незалежні запити стартують одночасно
const [product, reviews, related] = await Promise.all([
  getProduct(id),
  getReviews(id),
  getRelated(id),
]);
// разом ≈ 400 мс — час найповільнішого
```

Якщо падіння одного запиту не має ламати всю сторінку, використовуйте `Promise.allSettled` і перевіряйте `status` кожного результату.

### Паралельні layout і сторінки

Next.js рендерить layout і сторінку маршруту **паралельно**, тому запити в `layout.tsx` і `page.tsx` не утворюють водоспаду. Але вкладені компоненти, кожен з яких робить `await`, — утворюють: дочірній компонент починає рендер лише після того, як батьківський отримав свої дані.

## 8. Потокова передача: `loading.tsx` і `Suspense`

### Проблема

Динамічна сторінка не відправляє жодного байта, доки не виконаються **всі** запити. Якщо відгуки на товар завантажуються 2 секунди, користувач 2 секунди дивиться на білий екран, хоча назва і ціна були готові за 200 мс.

### Потокова передача (streaming)

Next.js може відправляти HTML **частинами**: спочатку готове, потім — решту, щойно вона з'явиться. Межі частин задаються компонентом `Suspense`:

```tsx title="app/products/[id]/page.tsx"
import { Suspense } from 'react';
import Reviews from './Reviews';

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id); // швидкий запит

  return (
    <article>
      <h1>{product.title}</h1>
      <p>${product.price}</p>

      <Suspense fallback={<p>Завантаження відгуків…</p>}>
        <Reviews productId={id} /> {/* повільний async-компонент */}
      </Suspense>
    </article>
  );
}
```

```tsx title="app/products/[id]/Reviews.tsx"
export default async function Reviews({ productId }: { productId: string }) {
  const reviews = await getReviews(productId); // 2 секунди
  return <ul>{reviews.map((r) => <li key={r.id}>{r.comment}</li>)}</ul>;
}
```

```text
0 мс     ─► HTML: заголовок, ціна, «Завантаження відгуків…»   (користувач уже читає)
2000 мс  ─► дописаний фрагмент HTML зі списком відгуків         (React вставляє на місце fallback)
```

### `loading.tsx` — це `Suspense` для всієї сторінки

Файл `loading.tsx` (лекція 3) Next.js автоматично перетворює на `<Suspense fallback={<Loading />}>` навколо `page.tsx`. Він показує «скелетон» усієї сторінки, а `Suspense` всередині сторінки дозволяє показати частину одразу. Їх часто поєднують.

| | `loading.tsx` | `<Suspense>` у коді |
|---|---|---|
| Що охоплює | Усю сторінку сегмента | Довільну частину сторінки |
| Скільки на сторінці | Одна на сегмент | Скільки завгодно |
| Коли зручно | Уся сторінка залежить від одного запиту | Сторінка має повільні незалежні частини |

:::tip[Скелетони замість спінерів]
`fallback` краще робити схожим за розміром на майбутній вміст (сірі прямокутники на місці тексту). Так сторінка не «стрибає» після завантаження і менше страждає метрика CLS.
:::

## 9. `cache` з React і запити не через `fetch`

Мемоїзація з розділу 2 працює лише для `fetch`. Якщо дані беруться з бази даних, ORM або SDK, однакові виклики в одному рендері виконаються кілька разів. Для дедуплікації використовують функцію `cache` з React:

```ts title="lib/products.ts"
import 'server-only';
import { cache } from 'react';
import { db } from '@/lib/db';

export const getProduct = cache(async (id: number) => {
  console.log('DB query for product', id);
  return db.product.findUnique({ where: { id } });
});
```

Тепер `getProduct(1)` у `generateMetadata`, сторінці й дочірньому компоненті звернеться до бази **один раз за запит**. `cache` діє лише в межах одного серверного рендеру і не зберігає дані між запитами різних користувачів — для цього потрібен Data Cache або Cache Components (розділ 12).

| Інструмент | Звідки | Обсяг дії |
|---|---|---|
| Мемоїзація `fetch` | Next.js, автоматично | Один рендер, лише `fetch` |
| `cache(fn)` | `react` | Один рендер, будь-яка функція |
| `next.revalidate` / `force-cache` | Next.js, опції `fetch` | Між запитами (Data Cache) |
| `"use cache"` | Next.js 16, Cache Components | Між запитами, будь-яка функція чи компонент |

## 10. Помилки і відсутні дані

`fetch` **не кидає** помилку на відповіді 404 чи 500 — лише на мережеві збої. Тому `res.ok` треба перевіряти завжди:

```ts title="lib/products.ts"
import { notFound } from 'next/navigation';

export async function getProduct(id: string) {
  const res = await fetch(`https://dummyjson.com/products/${id}`, { next: { revalidate: 3600 } });

  if (res.status === 404) notFound();               // → найближчий not-found.tsx
  if (!res.ok) throw new Error(`API error ${res.status}`); // → найближчий error.tsx

  return res.json() as Promise<Product>;
}
```

- `notFound()` перериває рендер і показує `not-found.tsx` з кодом відповіді 404.
- Кинута помилка перехоплюється найближчим `error.tsx`; у production користувач бачить загальне повідомлення без деталей (з міркувань безпеки).
- Помилки, що виникли під час фонової ISR-регенерації, не ламають сайт: лишається остання вдала версія сторінки.

## 11. Коли дані потрібні в браузері

Серверне завантаження — основний підхід, але не єдиний. Дані на клієнті потрібні, коли вони:

- змінюються в реальному часі (чат, біржові курси) — опитування або WebSocket;
- залежать від дій користувача без зміни адреси (автодоповнення під час введення);
- приватні й не повинні кешуватися на сервері.

Для таких випадків у клієнтських компонентах використовують бібліотеки **SWR** або **TanStack Query** (кеш, повторні запити, стани завантаження), а дані беруть з власних Route Handlers (`app/api/.../route.ts`, лекція 11) або зовнішнього API. Інший варіант із розділу 7 лекції 5 — почати запит на сервері й передати Promise у клієнтський компонент, який розпакує його хуком `use`.

## 12. Огляд: Cache Components у Next.js 16

Описана вище модель (`fetch` з `revalidate`, конфігурація сегмента) повністю підтримується в Next.js 15 і 16 і використовується в більшості проєктів. Next.js 16 додав нову **опційну** модель — **Cache Components**. Її вмикають у конфігурації:

```ts title="next.config.ts"
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

Ідея: усе динамічне за замовчуванням, а кешується явно — директивою `"use cache"` на рівні функції, компонента чи файлу:

```tsx
import { cacheLife, cacheTag } from 'next/cache';

export async function getProducts() {
  'use cache';
  cacheLife('hours'); // готовий профіль часу життя кешу
  cacheTag('products');

  const res = await fetch('https://dummyjson.com/products');
  return res.json();
}
```

У цьому режимі статичні та динамічні частини можуть поєднуватися на **одній сторінці** (Partial Prerendering): кешована «оболонка» віддається миттєво, а динамічні частини в `Suspense` доходять потоком. Експорти `revalidate` і `dynamic` у цьому режимі не використовуються.

:::note
На практичних цього модуля ми працюємо з класичною моделлю: вона стабільна, найпоширеніша в документації й наявних проєктах і краще показує, як працюють шари кешування. Перейти на Cache Components можна пізніше, коли розумієте основи.
:::

## Підсумки

- Дані в App Router отримують у **серверних компонентах** через `async`/`await`; стан завантаження і помилки обробляють `loading.tsx`, `Suspense`, `error.tsx`.
- `fetch` на сервері має опції `cache` (`'force-cache'`, `'no-store'`) і `next` (`revalidate`, `tags`). У Next.js 15+ він **не кешується за замовчуванням**, але статичний маршрут однаково буде згенеровано під час збирання.
- Однакові `fetch` в одному рендері **мемоїзуються**; для інших функцій — `cache` з React.
- Шари кешування: мемоїзація запитів, Data Cache, Full Route Cache, Router Cache.
- Маршрут **статичний**, доки не використано динамічні API: `cookies()`, `headers()`, `searchParams`, `connection()`, `no-store`.
- **ISR** — статична сторінка з фоновим оновленням через `revalidate` секунд. `generateStaticParams` генерує сторінки динамічних сегментів під час збирання, `dynamicParams` визначає долю решти.
- **Ревалідація на вимогу**: `revalidatePath` (за адресою) і `revalidateTag` (за тегом даних).
- Незалежні запити запускають **паралельно** (`Promise.all`); повільні частини загортають у **`Suspense`** для потокової передачі.
- Завжди перевіряйте `res.ok`; для відсутніх даних викликайте `notFound()`.
- Next.js 16 пропонує опційну модель **Cache Components** з директивою `"use cache"`.

## Контрольні питання

1. Чому в серверних компонентах не потрібні `useEffect` і стан для завантаження даних?
2. Які опції `fetch` додає Next.js? Чим `cache: 'force-cache'` відрізняється від `next: { revalidate: 60 }`?
3. Як поводиться `fetch` без опцій у Next.js 15+? Чому сторінка з таким запитом все одно може бути статичною?
4. Що таке мемоїзація запитів? Чому можна викликати `getProduct(id)` у `generateMetadata` і сторінці без зайвих запитів?
5. Назвіть шари кешування Next.js і де кожен із них зберігається.
6. Що робить маршрут динамічним? Як дізнатися після збирання, статичний маршрут чи динамічний?
7. Поясніть принцип stale-while-revalidate на прикладі сторінки з `revalidate = 60`.
8. Для чого `generateStaticParams`? Що станеться із запитом на id, якого немає в списку, при `dynamicParams = true` і `false`?
9. Чим `revalidatePath` відрізняється від `revalidateTag`? Де їх викликають?
10. Що таке водоспад запитів і як його уникнути?
11. Як працює потокова передача через `Suspense`? Чим `loading.tsx` відрізняється від `Suspense` у коді?
12. Навіщо функція `cache` з React, якщо `fetch` уже мемоїзується?
13. Чому `fetch` потрібно перевіряти через `res.ok`? Що роблять `notFound()` і кинута помилка?

## Домашнє завдання

1. Створіть у навчальному проєкті Next.js дві сторінки: `/time-static` і `/time-dynamic`. Обидві показують поточний час сервера і результат `fetch('https://dummyjson.com/quotes/random')`. Першу зробіть ISR з `revalidate = 30`, другу — динамічною. Виконайте `npm run build` і `npm start`, оновлюйте сторінки й запишіть, як змінюється час і цитата. Збережіть фрагмент виводу `next build` з позначками маршрутів.
2. Для сторінки поста DevNotes розпишіть (текстом), які запити до DummyJSON знадобляться (`/posts/{id}`, `/users/{id}`, `/posts/{id}/comments`), які з них залежать один від одного, які можна виконати паралельно, а яку частину варто винести в `Suspense`. Для кожного запиту запропонуйте значення `revalidate` і поясніть вибір.
3. Прочитайте розділ [Caching](https://nextjs.org/docs/app/guides/caching) документації Next.js і запишіть одне питання, яке залишилося незрозумілим, — розберемо на практичній 8.

**Що здати:** код сторінок (завдання 1) з виводом збирання і спостереженнями, текстовий план запитів (завдання 2) і питання (завдання 3).
