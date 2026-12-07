---
title: "Розробка та оптимізація React-застосунку з використанням TypeScript"
description: "Студент створює типізований React-каталог на TypeScript з пошуком, фільтрами й кошиком на контексті та useReducer, а потім вимірює і оптимізує його продуктивність мемоізацією й лінивим завантаженням."
type: self
topic: 16
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про типізацію React-компонентів, пропсів, стану, подій і власних хуків у TypeScript; навчити оптимізувати React-застосунок за допомогою мемоізації, лінивого завантаження та аналізу продуктивності.
- **Дослідна (розвиваюча):** розвивати вміння проєктувати типізовану архітектуру застосунку, вимірювати продуктивність, знаходити вузькі місця і обґрунтовувати вибір методів оптимізації на основі вимірювань.
- **Виховна (патріотична):** виховувати прагнення до професійної досконалості, ощадливе ставлення до ресурсів користувачів (трафіку, заряду батареї, часу) і відповідальність за створення доступних вебсервісів для всіх громадян України.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 4 семестр.**

Здайте: посилання на репозиторій GitHub з проєктом (без `node_modules` і `dist`) і на розгорнутий застосунок (GitHub Pages, Netlify або Vercel); `README.md` з описом функцій і таблицею вимірювань «до/після»; скриншоти помилки компіляції (завдання 1), вкладки Profiler до і після оптимізації, аналізу розміру збірки, звіту Lighthouse; письмові відповіді на контрольні питання.
:::

## Короткі теоретичні відомості

Шаблон Vite `react-ts` уже містить TypeScript у суворому режимі і типи React. Файли з JSX мають розширення **`.tsx`**.

### Типізація компонентів і пропсів

```tsx
import type { ReactNode } from 'react';

interface LayoutProps {
  title: string;
  children: ReactNode;      // будь-який вміст, який може відрендерити React
}

export function Layout({ title, children }: LayoutProps) {
  return (
    <>
      <header><h1>{title}</h1></header>
      <main>{children}</main>
    </>
  );
}
```

У React 19 тип пропсів вказують у параметрі функції, а не через `React.FC`. Колбеки описують як функції: `onSelect: (id: number) => void`.

### Події, стан і useReducer

```tsx
import { useState, type ChangeEvent, type FormEvent } from 'react';

const [query, setQuery] = useState('');                 // string — виведено
const [items, setItems] = useState<Product[]>([]);      // порожній масив — явно
const [selected, setSelected] = useState<Product | null>(null);

function handleChange(e: ChangeEvent<HTMLInputElement>) {
  setQuery(e.target.value);
}
function handleSubmit(e: FormEvent<HTMLFormElement>) {
  e.preventDefault();
}
```

Дії для `useReducer` зручно описувати **розрізнюваним об'єднанням** з полем `type`: у кожній гілці `switch` TypeScript знає, які поля має дія.

### Контекст і власні хуки

```tsx
import { createContext, useContext } from 'react';

interface CartContextValue {
  items: CartItem[];
  dispatch: React.Dispatch<CartAction>;
}

const CartContext = createContext<CartContextValue | null>(null);

export function useCart(): CartContextValue {
  const ctx = useContext(CartContext);
  if (!ctx) throw new Error('useCart слід використовувати всередині <CartProvider>');
  return ctx;
}
```

Узагальнений хук `useFetch<T>(url)` повертає `{ data: T | null; loading: boolean; error: string | null }`.

### Мемоізація і ліниве завантаження

- `memo(Component)` — пропускає рендер, якщо пропси не змінилися (порівняння `Object.is`).
- `useMemo` — кешує результат обчислення; `useCallback` — стабільне посилання на функцію.
- `lazy(() => import('./pages/Stats'))` + `<Suspense fallback={...}>` — окремий файл бандла, що завантажується при першому показі.
- React Compiler автоматизує частину мемоізації, але розуміння механізму потрібне для аналізу.

```tsx
import { memo, useMemo, useState } from 'react';

export const MovieCard = memo(function MovieCard({ movie, onSelect }: MovieCardProps) {
  return (
    <button type="button" onClick={() => onSelect(movie.id)}>
      {movie.title} ({movie.year}) — {movie.rating}
    </button>
  );
});

export function TopMovies({ movies }: { movies: Movie[] }) {
  const [minRating] = useState(7);
  const filtered = useMemo(
    () => movies.filter((m) => m.rating >= minRating),
    [movies, minRating],
  );
  return <p>Знайдено: {filtered.length}</p>;
}
```

:::caution[memo без стабільних пропсів не працює]
Якщо батько на кожному рендері передає нову стрілкову функцію `onAdd={() => ...}` чи новий об'єкт, `memo` щоразу бачить «нові» пропси. Стабілізуйте їх через `useCallback` / `useMemo`.
:::

## Завдання

### Завдання 1. Створення React-проєкту на TypeScript і типізація компонентів

1. Створіть проєкт (каталог товарів продовжує ідею «Міні-магазину»):

   ```bash
   npm create vite@latest movies-ts -- --template react-ts
   cd movies-ts && npm install && npm run dev
   ```

2. У `src/types.ts` опишіть типи предметної області для `https://dummyjson.com/products`:

   ```ts
   export interface Product {
     id: number;
     title: string;
     price: number;
     rating: number;
     category: string;
     thumbnail: string;
   }

   export interface ProductsResponse {
     products: Product[];
     total: number;
     skip: number;
     limit: number;
   }
   ```

3. Створіть `src/api.ts`:

   ```ts
   import type { ProductsResponse } from './types';

   export async function fetchProducts(limit = 30): Promise<ProductsResponse> {
     const res = await fetch(`https://dummyjson.com/products?limit=${limit}`);
     if (!res.ok) throw new Error(`HTTP ${res.status}`);
     return res.json() as Promise<ProductsResponse>;
   }
   ```

4. Створіть типізовані компоненти `Header` (`title: string`), `Layout` (`children: ReactNode`), `ProductCard` і `ProductList`:

   ```tsx
   interface ProductCardProps {
     product: Product;
     onAddToCart: (id: number) => void;
   }

   export function ProductCard({ product, onAddToCart }: ProductCardProps) {
     return (
       <article className="card">
         <img src={product.thumbnail} alt={product.title} width={200} height={200} loading="lazy" />
         <h3>{product.title}</h3>
         <p>{product.price} $ · ★ {product.rating}</p>
         <button type="button" onClick={() => onAddToCart(product.id)}>До кошика</button>
       </article>
     );
   }
   ```

5. Виведіть каталог у `App.tsx`.
6. Спробуйте передати неіснуючий проп (`<Header title="Каталог" subtitle="x" />`) або проп неправильного типу (`title={42}`) — зробіть скриншот помилки в редакторі або `npm run build`, потім виправте.

**Очікуваний результат:** сітка карток товарів; `npm run build` виконується без помилок.

### Завдання 2. Типізація стану, подій, контексту і власних хуків

1. Напишіть узагальнений хук `src/hooks/useFetch.ts`:

   ```ts
   import { useEffect, useState } from 'react';

   interface FetchState<T> { data: T | null; loading: boolean; error: string | null; }

   export function useFetch<T>(url: string): FetchState<T> {
     const [state, setState] = useState<FetchState<T>>({ data: null, loading: true, error: null });

     useEffect(() => {
       const controller = new AbortController();
       setState((s) => ({ ...s, loading: true, error: null }));
       fetch(url, { signal: controller.signal })
         .then((res) => {
           if (!res.ok) throw new Error(`HTTP ${res.status}`);
           return res.json() as Promise<T>;
         })
         .then((data) => setState({ data, loading: false, error: null }))
         .catch((err: unknown) => {
           if (err instanceof DOMException && err.name === 'AbortError') return;
           setState({ data: null, loading: false, error: err instanceof Error ? err.message : 'Помилка' });
         });
       return () => controller.abort();
     }, [url]);

     return state;
   }
   ```

2. Додайте пошук за назвою (`ChangeEvent<HTMLInputElement>`), фільтр за категорією (`ChangeEvent<HTMLSelectElement>`) і сортування з типом:

   ```ts
   type SortOrder = 'price-asc' | 'price-desc' | 'rating';
   ```

3. Реалізуйте кошик через `useReducer` і контекст:

   ```ts
   export interface CartItem { product: Product; qty: number; }

   export type CartAction =
     | { type: 'add'; product: Product }
     | { type: 'remove'; id: number }
     | { type: 'clear' };

   export function cartReducer(state: CartItem[], action: CartAction): CartItem[] {
     switch (action.type) {
       case 'add': {
         const existing = state.find((i) => i.product.id === action.product.id);
         return existing
           ? state.map((i) => i.product.id === action.product.id ? { ...i, qty: i.qty + 1 } : i)
           : [...state, { product: action.product, qty: 1 }];
       }
       case 'remove':
         return state.filter((item) => item.product.id !== action.id);
       case 'clear':
         return [];
     }
   }
   ```

4. Створіть `CartProvider`, що ініціалізує стан з `localStorage` (третій аргумент `useReducer`) і зберігає його в `useEffect`, та хук `useCart()`, який кидає помилку поза провайдером.
5. У `Header` виведіть кількість товарів і загальну суму: `items.reduce((s, i) => s + i.product.price * i.qty, 0)`.

**Очікуваний результат:** пошук, фільтр і сортування працюють разом; кошик зберігається після перезавантаження; спроба `dispatch({ type: 'add' })` без `product` дає помилку компіляції.

### Завдання 3. Оптимізація застосунку: мемоізація, ліниве завантаження, аналіз збірки

1. Завантажте щонайменше 100 товарів (`?limit=100`).
2. **Вимірювання «до».** У React Developer Tools → Profiler запишіть профіль під час введення тексту в пошук і додавання товару в кошик. Заповніть таблицю:

   | Сценарій | Рендерів `ProductCard` | Тривалість коміту, мс (до) | (після) |
   | --- | --- | --- | --- |
   | Введення 5 символів у пошук | | | |
   | Додавання товару в кошик | | | |

3. Застосуйте оптимізації і поясніть у README, навіщо кожна:

   ```tsx
   export const ProductCard = memo(function ProductCard(props: ProductCardProps) { /* ... */ });

   const handleAdd = useCallback(
     (id: number) => {
       const product = products.find((p) => p.id === id);
       if (product) dispatch({ type: 'add', product });
     },
     [products, dispatch],
   );

   const debouncedQuery = useDebounce(query, 300);
   const visible = useMemo(
     () => sortProducts(filterProducts(products, debouncedQuery, category), sort),
     [products, debouncedQuery, category, sort],
   );
   ```

   ```ts
   // src/hooks/useDebounce.ts
   import { useEffect, useState } from 'react';

   export function useDebounce<T>(value: T, delay: number): T {
     const [debounced, setDebounced] = useState(value);
     useEffect(() => {
       const id = setTimeout(() => setDebounced(value), delay);
       return () => clearTimeout(id);
     }, [value, delay]);
     return debounced;
   }
   ```

4. Додайте сторінку статистики за категоріями (таблиця або графік) і завантажте її ліниво:

   ```tsx
   const Stats = lazy(() => import('./pages/Stats'));

   <Suspense fallback={<p>Завантаження статистики...</p>}>
     {showStats && <Stats products={products} />}
   </Suspense>
   ```

5. Порівняйте розміри файлів у `dist/assets` після `npm run build` до і після лінивого завантаження (за потреби підключіть `rollup-plugin-visualizer`).
6. Зберіть, перевірте (`npm run preview`) і проведіть аудит Lighthouse у режимі інкогніто.
7. Заповніть таблицю «після» і зробіть висновок, які оптимізації дали найбільший ефект. Розгорніть застосунок.

**Очікуваний результат:** під час додавання в кошик перерендерюється лише змінена частина інтерфейсу; у `dist/assets` з'явився окремий файл для сторінки статистики; Lighthouse Performance ≥ 90.

## Методичні рекомендації

- Повторіть основи TypeScript із самостійної роботи «Основи TypeScript» і опрацюйте розділ «Using TypeScript» документації React, а також розділи про `memo`, `useMemo`, `useCallback` і `lazy`.
- Не вимикайте суворий режим і не використовуйте `any`: для невідомих даних — `unknown` і перевірки. Перед кожним комітом перевіряйте `npm run build`.
- Типи предметної області тримайте в одному файлі `src/types.ts` і імпортуйте через `import type`.
- Оптимізуйте лише на основі вимірювань: профіль «до» → зміна → профіль «після» в тих самих умовах. Не загортайте в `memo` і `useCallback` усе підряд.
- Розмір збірки аналізуйте плагіном `rollup-plugin-visualizer` або порівнянням файлів у `dist`.
- Перед розгортанням на GitHub Pages вкажіть `base: '/назва-репозиторію/'` у `vite.config.ts`.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
| --- | --- | --- |
| 1–3 | Початковий | Створено проєкт `react-ts`, частина компонентів типізована; є `any` або помилки компіляції. |
| 4–6 | Середній | Завдання 1 виконано, у завданні 2 реалізовано пошук і фільтр, але кошик без контексту/`useReducer` або без збереження. |
| 7–9 | Достатній | Виконано завдання 1–2 повністю, оптимізацію застосовано без вимірювань «до/після» або без лінивого завантаження. |
| 10–12 | Високий | Усі завдання виконано, таблиця вимірювань заповнена й проаналізована, ліниве завантаження підтверджено розміром збірки, Lighthouse ≥ 90, застосунок розгорнуто, ґрунтовні відповіді; виконано завдання третього рівня. |

## Контрольні питання

1. Яке розширення мають файли React-компонентів на TypeScript? Якою командою створити такий проєкт у Vite?
2. Як описати тип пропсів компонента і тип пропа `children`?
3. Як явно вказати тип стану в `useState`, якщо початкове значення — `null`?
4. Як типізувати обробник зміни поля введення і надсилання форми?
5. Чому дії для `useReducer` зручно описувати об'єднанням типів з полем `type`?
6. Чому `memo` не дає ефекту, якщо компоненту передається новостворена функція або об'єкт? Як це виправити?
7. Як працює ліниве завантаження через `lazy` і `Suspense`? Для яких частин застосунку воно доцільне?
8. Навіщо власний хук доступу до контексту кидає помилку, якщо значення `null`?

:::tip[Завдання третього рівня (за бажанням)]
1. Додайте маршрутизацію (React Router) з типізованими параметрами маршруту для сторінки товару і ліниво завантажуйте кожну сторінку; проаналізуйте зміну розміру початкового бандла.
2. Увімкніть React Compiler, повторіть вимірювання без ручної мемоізації і порівняйте результати з ручною оптимізацією.
:::

## Рекомендована література

1. [React Documentation](https://uk.react.dev/) [Електронний ресурс].
2. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
3. Яскевич В. О. JavaScript-бібліотека React: навчальний посібник. Київ: Київський університет імені Бориса Грінченка, 2023. 63 с.
4. [TypeScript Documentation](https://www.typescriptlang.org/docs/) [Електронний ресурс].
