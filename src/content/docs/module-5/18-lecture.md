---
title: "Підсумок по модулю, розбір практичних завдань"
description: "Узагальнення модуля React: зведена таблиця тем від JSX до мемоізації, типові помилки з практичних робіт у парах «неправильно / правильно», розбір розв'язків завдань «Міні-магазину», production-збірка з Vite, змінні оточення, деплой SPA і підготовка до модульного контролю."
type: lecture
pair: 18
topic: 97
---

## Мета заняття

- Узагальнити знання модуля і побачити, як теми пов'язані між собою в одному застосунку.
- Розібрати типові помилки, які траплялися в практичних роботах, і навчитися їх розпізнавати.
- Пройти повні розв'язки кількох завдань із практичних, звертаючи увагу на хід міркувань, а не лише на код.
- Зрозуміти, що відбувається під час production-збірки у Vite, як працюють змінні оточення і як розгорнути статичний SPA.
- Підготуватися до модульного контролю: знати формат, ключові питання і план повторення.

## План лекції

1. Карта модуля: від JSX до мемоізації.
2. Як теми складаються в «Міні-магазин».
3. Типові помилки: JSX, компоненти, стан.
4. Типові помилки: форми, списки, події.
5. Типові помилки: ефекти, API, маршрутизація, контекст.
6. Розбір завдання: «Скинути фільтри» (практична 9).
7. Розбір завдання: «Інші товари цієї категорії» (практична 12).
8. Розбір завдань: ThemeContext і прогрес безкоштовної доставки (практичні 13–14).
9. Production-збірка у Vite, змінні оточення і деплой.
10. Підготовка до модульного контролю.

Приклад для лекції — наш наскрізний проєкт «Міні-магазин» на даних DummyJSON у тому вигляді, який він має після практичної 14.

## 1. Карта модуля: від JSX до мемоізації

| № | Тема | Ключові поняття | Де розбирали |
|---|---|---|---|
| 1 | JSX | Вирази в `{}`, один корінь, `className`, `style={{}}`, фрагменти | Лекція 2, практична 3 |
| 2 | Компоненти | Функція, що повертає JSX; назва з великої літери; чистота | Лекція 2, практичні 3, 9 |
| 3 | Пропси | Дані згори вниз, лише для читання, `children`, колбеки | Лекція 4, практична 9 |
| 4 | `useState` | Стан — знімок, функціональне оновлення, незмінність, підйом стану | Практична 5 |
| 5 | Події, списки, ключі | `onClick={fn}`, `preventDefault`, `map` + стабільний `key` | Лекція 15, практична 10 |
| 6 | Форми | Керовані поля, один об'єкт стану, валідація як похідне значення | Лекція 6, практична 10 |
| 7 | `useEffect` | Синхронізація із зовнішнім світом, залежності, очищення | Лекція 7, практична 11 |
| 8 | React Router | `Routes`/`Route`, `Outlet`, `NavLink`, `useParams`, `useSearchParams` | Лекція 8, практична 12 |
| 9 | Робота з API | `fetch`, три стани, `res.ok`, `AbortController`, debounce | Лекція 7, практична 11 |
| 10 | Context | `createContext`, `<Ctx value>`, `useContext`/`use`, провайдер + хук | Лекція 16, практична 13 |
| 11 | Власні хуки | `useЩось`, ділиться логікою, а не станом; `useFetch`, `useLocalStorage` | Лекція 17, практична 13 |
| 12 | `memo`, `useMemo`, `useCallback` | Посилальна рівність, вимірювання в Profiler, React Compiler | Лекція 17 |

### Три головні ідеї модуля

1. **UI = f(state).** Інтерфейс — функція від стану. Ми не змінюємо DOM вручну, а змінюємо стан, і React сам приводить сторінку у відповідність.
2. **Мінімальний стан.** Зберігаємо лише те, що не можна обчислити. Відфільтрований список, сума кошика, помилки форми — **похідні** значення, які рахуються під час рендеру.
3. **Дані течуть униз, події — вгору.** Стан живе в найближчому спільному предку; нащадки отримують його через пропси (або контекст) і повідомляють про зміни через колбеки.

:::tip[Як користуватися таблицею]
Перед модульним контролем пройдіться по рядках і для кожної теми спробуйте без підглядання написати 5–10 рядків коду з «Міні-магазину». Тема, на якій ви зупинилися, — перша в плані повторення.
:::

## 2. Як теми складаються в «Міні-магазин»

```text
main.jsx
└── <BrowserRouter>                       ← React Router (практична 12)
    └── <CartProvider>                    ← Context + useReducer (практична 13)
        └── <FavoritesProvider>           ← Context (практична 14)
            └── App
                └── <Routes>
                    └── <Route element={<Layout />}>   ← Outlet, NavLink
                        ├── /              HomePage      ← useSearchParams, useFetch, useDebounce
                        ├── /product/:id   ProductPage   ← useParams, useFetch, key
                        ├── /cart          CartPage      ← CheckoutForm (керовані поля)
                        ├── /favorites     FavoritesPage
                        └── *              NotFoundPage
```

| Дані | Де зберігаються | Чому саме там |
|---|---|---|
| Товари каталогу | Сервер DummyJSON → `useFetch` у `HomePage` | Серверні дані, потрібні одній сторінці |
| Пошук, категорія, сортування, сторінка | URL (`?q=…&category=…&page=…`) | Посиланням можна поділитися, працює «Назад» |
| Кошик | `CartContext` + `useLocalStorage` | Потрібен у шапці, каталозі, кошику; має переживати F5 |
| Значення полів форми | `useState` у `CheckoutForm` | Локальний стан однієї форми |
| Помилки форми, сума кошика | Ніде — обчислюються | Похідні значення |

Якщо ви можете пояснити кожен рядок цієї таблиці — ви розумієте архітектуру React-застосунку.

## 3. Типові помилки: JSX, компоненти, стан

### Виклик функції замість передачі

```jsx
// ❌ addItem викликається під час рендеру → setState у рендері → нескінченний цикл
<button onClick={addItem(product)}>До кошика</button>

// ✅ передаємо функцію, яку React викличе при кліку
<button onClick={() => addItem(product)}>До кошика</button>
```

### `&&` з числом

```jsx
// ❌ при порожньому кошику на сторінці з'явиться «0»
{totalCount && <span className="badge">{totalCount}</span>}

// ✅ умова має бути булевою
{totalCount > 0 && <span className="badge">{totalCount}</span>}
```

### Мутація стану

```jsx
// ❌ той самий масив → Object.is(старий, новий) === true → React не оновить екран
function handleAdd(product) {
  cart.push({ ...product, qty: 1 });
  setCart(cart);
}

// ✅ новий масив
function handleAdd(product) {
  setCart(prev => [...prev, { ...product, qty: 1 }]);
}
```

Те саме з об'єктами: `item.qty++` всередині `map` змінює **старий** об'єкт, навіть якщо масив новий. Правильно — `{ ...item, qty: item.qty + 1 }`.

### Похідне значення в стані

```jsx
// ❌ два джерела правди, які легко розсинхронізувати
const [cart, setCart] = useState([]);
const [total, setTotal] = useState(0);
useEffect(() => {
  setTotal(cart.reduce((s, i) => s + i.price * i.qty, 0));
}, [cart]);

// ✅ обчислюємо під час рендеру
const [cart, setCart] = useState([]);
const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
```

### Стан «одразу після» `setState`

```jsx
// ❌ count — знімок цього рендеру; обидва виклики дадуть count + 1
setCount(count + 1);
setCount(count + 1);
console.log(count); // старе значення

// ✅ функціональне оновлення бачить актуальне значення в черзі
setCount(c => c + 1);
setCount(c => c + 1);
```

### Компонент усередині компонента

```jsx
// ❌ новий тип Row на кожен рендер → React перемонтовує рядки і губить їхній стан
function CartSummary({ items }) {
  function Row({ item }) { return <li>{item.title}</li>; }
  return <ul>{items.map(i => <Row key={i.id} item={i} />)}</ul>;
}

// ✅ оголошуємо на верхньому рівні модуля
function CartRow({ item }) { return <li>{item.title}</li>; }

function CartSummary({ items }) {
  return <ul>{items.map(i => <CartRow key={i.id} item={i} />)}</ul>;
}
```

## 4. Типові помилки: форми, списки, події

### Поле без `onChange` або з `undefined`

```jsx
// ❌ value без onChange — поле «застигло»; value={undefined} — поле некероване,
// а потім стає керованим → попередження в консолі
<input value={values.city} />
<input value={user.middleName} onChange={handleChange} />

// ✅
<input name="city" value={values.city} onChange={handleChange} />
<input name="middleName" value={user.middleName ?? ''} onChange={handleChange} />
```

### Забутий `preventDefault`

```jsx
// ❌ браузер відправляє форму і перезавантажує сторінку — стан зникає
function handleSubmit() {
  onSubmit(values);
}

// ✅
function handleSubmit(event) {
  event.preventDefault();
  onSubmit(values);
}
```

### Індекс як ключ у змінному списку

```jsx
// ❌ при видаленні першої позиції React зіставить старий стан з іншим товаром
{items.map((item, index) => <CartRow key={index} item={item} />)}

// ❌ новий ключ щоразу → кожен рендер перемонтовує всі рядки
{items.map(item => <CartRow key={Math.random()} item={item} />)}

// ✅ стабільний ідентифікатор з даних
{items.map(item => <CartRow key={item.id} item={item} />)}
```

### Checkbox через `value`

```jsx
// ❌ для checkbox event.target.value завжди 'on'
setValues(prev => ({ ...prev, [name]: value }));

// ✅ враховуємо тип поля
const { name, value, type, checked } = event.target;
setValues(prev => ({ ...prev, [name]: type === 'checkbox' ? checked : value }));
```

:::note[Чому валідація — не стан]
У практичній 10 об'єкт `errors` обчислювався функцією `validate(values)` під час рендеру. Багато хто зберігав його в окремому `useState` і оновлював у `onChange` — тоді помилки «відставали» на один символ. Похідне значення не може відстати, бо рахується з поточного стану.
:::

## 5. Типові помилки: ефекти, API, маршрутизація, контекст

### Неповні залежності і зайвий ефект

```jsx
// ❌ category використовується, але не вказана → при зміні категорії запиту немає
useEffect(() => {
  fetchJson(buildProductsUrl({ query, category })).then(d => setProducts(d.products));
}, [query]);

// ✅ усі реактивні значення з тіла ефекту — у залежностях
useEffect(() => {
  // ...
}, [query, category]);
```

### Без очищення: гонка запитів

```jsx
// ❌ відповідь на старий запит може прийти пізніше за новий і перезаписати дані
useEffect(() => {
  fetchJson(url).then(setData);
}, [url]);

// ✅ скасовуємо попередній запит
useEffect(() => {
  const controller = new AbortController();
  fetchJson(url, { signal: controller.signal })
    .then(setData)
    .catch(err => { if (err.name !== 'AbortError') setError(err); });
  return () => controller.abort();
}, [url]);
```

### `fetch` і код 404

```jsx
// ❌ fetch не відхиляє проміс при 404/500 — «помилка» потрапить у data
const res = await fetch(`${API_URL}/products/${id}`);
const product = await res.json();

// ✅ перевіряємо res.ok (саме це робить наша fetchJson)
if (!res.ok) throw new Error(`Сервер повернув помилку ${res.status}`);
```

### `<a href>` замість `Link`

```jsx
// ❌ повне перезавантаження сторінки: скидається стан, повторно вантажиться JS
<a href={`/product/${product.id}`}>{product.title}</a>

// ✅ навігація всередині SPA
<Link to={`/product/${product.id}`}>{product.title}</Link>
```

### `useParams` повертає рядок

```jsx
const { id } = useParams();
// ❌ '5' === 5 → false
const isCurrent = product.id === id;
// ✅
const isCurrent = product.id === Number(id);
```

### Контекст без провайдера або новий `value` щоразу

```jsx
// ❌ споживач поза <CartProvider> отримає null і впаде в іншому місці
// ✅ власний хук з перевіркою (практична 13)
export function useCart() {
  const context = useContext(CartContext);
  if (context === null) {
    throw new Error('useCart() потрібно викликати всередині <CartProvider>');
  }
  return context;
}
```

Також згадаймо `value={{ items, addItem }}` без `useMemo`: новий об'єкт на кожен рендер провайдера перерендерює всіх споживачів (лекція 16).

:::caution[Хуки в умові]
`if (!id) return null;` **перед** викликом `useFetch(...)` порушує правила хуків: на одному рендері хук викликається, на іншому — ні. Ранній `return` ставимо **після** всіх хуків, а «не завантажувати» передаємо параметром: `useFetch(id ? url : null)`.
:::

## 6. Розбір завдання: «Скинути фільтри» (практична 9)

**Умова (★★).** Додати кнопку «Скинути фільтри», яка показується лише тоді, коли обрано категорію або нестандартне сортування, і повертає обидва значення до початкових.

**Міркування.**

1. Чи потрібен новий стан для «показувати кнопку»? Ні — це **похідне** значення від `category` і `sort`.
2. Де живе обробник? Там, де стан, — у `App`. У панель передаємо колбек.
3. Як уникнути «магічних рядків»? Початкові значення — у константах.

```jsx title="src/App.jsx (фрагмент)"
const DEFAULT_CATEGORY = 'all';
const DEFAULT_SORT = 'default';

export default function App() {
  const [category, setCategory] = useState(DEFAULT_CATEGORY);
  const [sort, setSort] = useState(DEFAULT_SORT);

  // Похідне значення — не стан
  const hasFilters = category !== DEFAULT_CATEGORY || sort !== DEFAULT_SORT;

  function handleReset() {
    setCategory(DEFAULT_CATEGORY);
    setSort(DEFAULT_SORT);
  }

  const visible = sortProducts(filterByCategory(products, category), sort);

  return (
    <div className="toolbar">
      <CategoryFilter value={category} onChange={setCategory} />
      <SortSelect value={sort} onChange={setSort} />
      {hasFilters && (
        <button type="button" onClick={handleReset}>Скинути фільтри</button>
      )}
    </div>
  );
}
```

Два виклики `setState` в одному обробнику React **групує** (batching) — буде один рендер, а не два.

:::tip[Та сама задача після практичної 12]
Коли фільтри переїхали в URL, скидання стало ще простішим: `setSearchParams({})` прибирає всі параметри, а `hasFilters` обчислюється як `searchParams.size > 0`. Принцип не змінився: стан — в одному місці, умова показу — похідна.
:::

## 7. Розбір завдання: «Інші товари цієї категорії» (практична 12)

**Умова (★★).** На сторінці товару завантажити `/products/category/{slug}?limit=5`, виключити поточний товар і показати картки з посиланнями. Перехід на інший товар з цього блоку має оновлювати сторінку.

**Міркування.**

1. Категорію ми дізнаємося лише після завантаження товару — другий запит **залежить** від першого.
2. Поки товару немає, другий запит робити не треба → передаємо `null` у `useFetch` (хук усе одно викликається безумовно).
3. «Виключити поточний» — похідне значення, `filter` під час рендеру.
4. При переході `/product/5` → `/product/12` компонент **не** перемонтовується, змінюється лише `id`. Оскільки `url` у `useFetch` залежить від `id`, ефект перезапуститься.

```jsx title="src/components/RelatedProducts.jsx"
import { Link } from 'react-router';
import { useFetch } from '../hooks/useFetch';
import { API_URL } from '../utils/api';
import { formatPrice } from '../utils/format';

export default function RelatedProducts({ category, currentId }) {
  const url = category
    ? `${API_URL}/products/category/${encodeURIComponent(category)}?limit=5`
    : null;
  const { data, loading, error } = useFetch(url);

  if (loading) return <p>Завантажуємо схожі товари…</p>;
  if (error || !data) return null; // блок другорядний — без нього сторінка працює

  const related = data.products.filter(p => p.id !== currentId).slice(0, 4);
  if (related.length === 0) return null;

  return (
    <section aria-labelledby="related-title">
      <h2 id="related-title">Інші товари цієї категорії</h2>
      <ul className="related">
        {related.map(p => (
          <li key={p.id}>
            <Link to={`/product/${p.id}`}>
              <img src={p.thumbnail} alt="" width="80" height="80" />
              <span>{p.title}</span>
              <span>{formatPrice(p.price)}</span>
            </Link>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

```jsx title="src/pages/ProductPage.jsx (фрагмент)"
const { id } = useParams();
const { data: product, loading, error } = useFetch(`${API_URL}/products/${id}`);

// ... перевірки loading / error

return (
  <article>
    {/* ... опис товару */}
    <RelatedProducts category={product.category} currentId={product.id} />
  </article>
);
```

Типова помилка в цьому завданні — завантаження в `useEffect(..., [])` з порожнім масивом залежностей: перший раз усе працює, а при кліку на схожий товар URL змінюється, але сторінка показує старий товар.

## 8. Розбір завдань: ThemeContext і прогрес безкоштовної доставки (практичні 13–14)

### ThemeContext (практична 13, ★★)

**Міркування.** Тема потрібна в `Header` (перемикач) і впливає на весь документ — класичний випадок для контексту. Зберігати між перезавантаженнями — через уже написаний `useLocalStorage`. Застосовувати до DOM — у ефекті, бо `document.documentElement` — зовнішня система.

```jsx title="src/context/ThemeContext.jsx"
import { createContext, useContext, useEffect, useMemo } from 'react';
import { useLocalStorage } from '../hooks/useLocalStorage';

const ThemeContext = createContext(null);

function getInitialTheme() {
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
}

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useLocalStorage('mini-shop:theme', getInitialTheme);

  useEffect(() => {
    document.documentElement.dataset.theme = theme;
  }, [theme]);

  const value = useMemo(
    () => ({
      theme,
      toggleTheme: () => setTheme(t => (t === 'light' ? 'dark' : 'light')),
    }),
    [theme, setTheme]
  );

  return <ThemeContext value={value}>{children}</ThemeContext>;
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (context === null) {
    throw new Error('useTheme() потрібно викликати всередині <ThemeProvider>');
  }
  return context;
}
```

```jsx title="src/components/ThemeToggle.jsx"
import { useTheme } from '../context/ThemeContext';

export default function ThemeToggle() {
  const { theme, toggleTheme } = useTheme();
  const isDark = theme === 'dark';

  return (
    <button
      type="button"
      onClick={toggleTheme}
      aria-label={isDark ? 'Увімкнути світлу тему' : 'Увімкнути темну тему'}
    >
      {isDark ? '☀️' : '🌙'}
    </button>
  );
}
```

```css title="src/index.css (фрагмент)"
:root {
  --color-bg: #f7f7f8;
  --color-text: #1d1d1f;
  --color-card: #ffffff;
}

[data-theme='dark'] {
  --color-bg: #121214;
  --color-text: #ececf1;
  --color-card: #1e1e22;
}

body {
  background: var(--color-bg);
  color: var(--color-text);
}
```

:::note[Функція як початкове значення]
Ми передали `getInitialTheme` **без дужок**. Якщо `useLocalStorage` передає початкове значення в `useState`, React викличе функцію лише на першому рендері (lazy initialization). Перевірте свою реалізацію хука: якщо вона робить `JSON.parse(stored) ?? initialValue`, підтримайте і функцію: `typeof initialValue === 'function' ? initialValue() : initialValue`.
:::

### Прогрес до безкоштовної доставки (практична 14, ★)

**Міркування.** Усе, що потрібно, — `totalPrice` з `useCart()`. Решта — похідні значення. Нового стану немає.

```jsx title="src/components/FreeShippingBar.jsx"
import { useCart } from '../context/CartContext';
import { formatPrice } from '../utils/format';

const FREE_SHIPPING_FROM = 100;

export default function FreeShippingBar() {
  const { totalPrice } = useCart();
  const left = Math.max(0, FREE_SHIPPING_FROM - totalPrice);
  const percent = Math.min(100, Math.round((totalPrice / FREE_SHIPPING_FROM) * 100));

  return (
    <div className="shipping">
      <p>
        {left > 0
          ? `До безкоштовної доставки залишилось ${formatPrice(left)}`
          : 'Доставка безкоштовна 🎉'}
      </p>
      <progress value={percent} max="100" aria-label="Прогрес до безкоштовної доставки">
        {percent}%
      </progress>
    </div>
  );
}
```

Нативний `<progress>` доступний для зчитувачів екрана без додаткових ARIA-ролей, а `Math.min`/`Math.max` захищають від значень понад 100 % і від від'ємного залишку.

## 9. Production-збірка у Vite, змінні оточення і деплой

### `dev`, `build`, `preview`

| Команда | Що відбувається | Для чого |
|---|---|---|
| `npm run dev` | Сервер Vite перетворює модулі «на льоту», Fast Refresh, повні повідомлення React, StrictMode рендерить двічі | Розробка |
| `npm run build` | Rollup/Rolldown збирає застосунок у `dist/`: дерево залежностей, tree-shaking, мініфікація, хеші в назвах | Публікація |
| `npm run preview` | Статичний сервер для готового `dist/` на `http://localhost:4173` | Перевірка «як на хостингу» |

```text
dist/
├── index.html
├── favicon.svg              ← скопійовано з public/
├── _redirects               ← скопійовано з public/
└── assets/
    ├── index-B3k9xQ.js      ← весь JS застосунку + React
    └── index-Dp41aZ.css
```

Хеш у назві змінюється лише тоді, коли змінюється вміст файлу. Тому хостинг може кешувати `assets/` «назавжди», а `index.html` — ні: він завжди посилається на актуальні файли.

### Змінні оточення

Адресу API ми записали в `api.js` константою. У реальних проєктах вона різна для розробки і production, тому її виносять у **змінні оточення** (environment variables).

```bash title=".env"
VITE_API_URL=https://dummyjson.com
```

```bash title=".env.production"
VITE_API_URL=https://api.mini-shop.example
```

```js title="src/utils/api.js"
export const API_URL = import.meta.env.VITE_API_URL ?? 'https://dummyjson.com';
```

| Правило | Пояснення |
|---|---|
| Префікс `VITE_` | У клієнтський код потрапляють **лише** змінні з цим префіксом — захист від випадкового витоку |
| `import.meta.env`, а не `process.env` | Vite підставляє значення **під час збирання** як рядки |
| `.env` → `.env.[mode]` → `.env.local` | Файли для конкретного режиму і локальні файли перекривають загальний; `*.local` додають у `.gitignore` |
| Вбудовані змінні | `import.meta.env.MODE`, `DEV`, `PROD`, `BASE_URL` |

```jsx
if (import.meta.env.DEV) {
  console.log('Запит:', url); // у production-збірку цей код не потрапить
}
```

:::caution[Секретів у фронтенді не буває]
Усе, що з'являється в `import.meta.env.VITE_*`, вбудовується у файл `assets/index-….js` і доступне будь-кому через DevTools. Не кладіть у змінні `VITE_` приватні ключі API, паролі від бази даних чи токени платіжних систем. Такі ключі зберігаються лише на сервері (бекенді), а фронтенд звертається до нього.
:::

Після зміни `.env` перезапустіть `npm run dev` — значення читаються під час старту. На Netlify і Vercel змінні задаються в налаштуваннях проєкту (*Environment variables*) і підставляються під час збирання на їхньому сервері.

### Деплой статичного SPA

`dist/` — набір статичних файлів, тому підходить будь-який статичний хостинг: Netlify, Vercel, Cloudflare Pages, GitHub Pages. Два моменти, про які варто пам'ятати:

1. **SPA-fallback.** Запит `/product/12` хостинг має переписати на `index.html` зі статусом 200 (`public/_redirects` для Netlify, `vercel.json` для Vercel — практична 14). Без цього F5 на будь-якій сторінці, крім головної, дає 404.
2. **Базовий шлях.** Якщо сайт розміщено не в корені домену, а, наприклад, на `https://user.github.io/mini-shop/`, Vite і роутер мають знати префікс.

```js title="vite.config.js"
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  base: '/mini-shop/', // для кореня домену — '/' (значення за замовчуванням)
});
```

```jsx title="src/main.jsx (фрагмент)"
<BrowserRouter basename={import.meta.env.BASE_URL}>
  <App />
</BrowserRouter>
```

:::tip[Чекліст перед здачею мініпроєкту]
`npm run lint` без помилок → `npm run build` без попереджень → `npm run preview` і основний сценарій → деплой → F5 на сторінці товару → пряме посилання з параметрами `?category=…&page=2` → неіснуюча адреса показує **вашу** сторінку 404 → перевірка на телефоні.
:::

## 10. Підготовка до модульного контролю

### Формат

Модульний контроль складається з двох частин, максимальна оцінка — 12 балів:

| Частина | Зміст | Бали |
|---|---|---|
| 1. Тестові завдання | 20 питань з однією правильною відповіддю: механізми стану, рендеру, ефектів, ключів, «що виведе компонент» | 20 × 0,3 = 6 |
| 2. Практичне завдання | невеликий застосунок або доопрацювання «Міні-магазину» за варіантом | 6 |

### Приклад практичного завдання

> Створіть сторінку `/orders` зі списком замовлень з `https://dummyjson.com/carts?limit=10`. Покажіть стан завантаження і помилки, фільтр «Сума понад $500» (checkbox), що зберігається в URL, і посилання на сторінку замовлення `/orders/:id`.

Перевірте себе, чи знаєте, що тут знадобиться: маршрут з динамічним сегментом, `useFetch` (або ефект з `AbortController`), `useSearchParams`, похідне значення для фільтра, `key` у списку, `Link`.

### Що варто вміти пояснити

- Чим стан відрізняється від пропсів і від звичайної змінної.
- Чому не можна мутувати стан і як правильно оновити елемент масиву.
- Коли виконується ефект, що таке очищення і чому в dev ефект запускається двічі.
- Навіщо ключі і чому індекс — поганий ключ для змінного списку.
- Як працює SPA-маршрутизація і чому на хостингу потрібен fallback.
- Коли потрібен контекст, а коли достатньо пропсів чи композиції.
- Що таке власний хук і чим він відрізняється від утиліти.
- Коли `memo`/`useCallback` допомагають, а коли — ні.

### План повторення

1. Пройдіть таблицю з розділу 1 і позначте слабкі теми.
2. Для кожної слабкої теми перечитайте лекцію і **заново** напишіть відповідний крок практичної, не копіюючи код.
3. Виконайте 2–3 завдання ★★ з різних практичних, які ви пропустили.
4. Відповідайте вголос на контрольні питання лекцій 7, 8, 16 і 17 — саме там найбільше «підступних» питань.

:::note[Офіційна документація]
Найкращий довідник під час підготовки — [react.dev/learn](https://react.dev/learn) (розділи «Describing the UI», «Adding Interactivity», «Managing State», «Escape Hatches») і [reactrouter.com](https://reactrouter.com). Інтерактивні вправи в кінці кожного розділу react.dev добре тренують саме ті помилки, які ми сьогодні розбирали.
:::

## Підсумки

- Модуль охоплює повний шлях SPA: JSX і компоненти → пропси і стан → події, списки, форми → ефекти і API → маршрутизація → контекст і власні хуки → мемоізація → збирання і деплой.
- Головні принципи: **UI = f(state)**, **мінімальний стан** (похідні значення обчислюються) і **дані вниз, події вгору**.
- Більшість помилок у практичних — це мутація стану, похідні значення в стані, виклик функції замість передачі, нестабільні ключі, неповні залежності ефектів і запити без скасування.
- У розборах завдань ключове питання завжди одне: **де живе стан і що з нього можна обчислити**.
- `npm run build` створює статичний `dist/` з хешованими файлами; `npm run preview` перевіряє його локально.
- Змінні оточення у Vite мають префікс `VITE_`, читаються через `import.meta.env` і вбудовуються в збірку — тому секретів у них бути не може.
- Для деплою SPA потрібні SPA-fallback на хостингу і, за потреби, `base` у Vite та `basename` у роутері.

## Контрольні питання

1. Сформулюйте принцип UI = f(state). Як він змінює підхід до роботи з DOM порівняно з «ванільним» JavaScript?
2. Які дані «Міні-магазину» зберігаються в стані, в URL, у контексті, а які обчислюються? Обґрунтуйте вибір для кожного.
3. Чому `{count && <Badge />}` може вивести на сторінку «0»? Як це виправити?
4. Наведіть приклад мутації стану масиву і два правильні способи оновити один елемент.
5. Чому помилки валідації форми краще обчислювати під час рендеру, а не зберігати в `useState`?
6. Що станеться, якщо у списку позицій кошика використати індекс як ключ, а потім видалити перший товар?
7. Як виникає гонка запитів в ефекті і як `AbortController` її усуває?
8. Чому при переході з `/product/5` на `/product/12` сторінка може показувати старий товар? Як це виправити?
9. Чому `if (!id) return null;` перед викликом хука — помилка? Як правильно відкласти запит?
10. Чим відрізняються `npm run dev`, `npm run build` і `npm run preview`? Що містить папка `dist/`?
11. Як працюють змінні оточення у Vite? Чому не можна зберігати у `VITE_`-змінних секретні ключі?
12. Що таке SPA-fallback і `base`/`basename`? Що станеться без них після деплою?

## Домашнє завдання

1. Перевірте свій «Міні-магазин» за списком типових помилок з розділів 3–5. Знайдіть і виправте щонайменше три з них (або обґрунтуйте, що їх немає), описавши кожну у форматі «було → стало → чому».
2. Винесіть адресу API у змінну оточення `VITE_API_URL` (файли `.env` і `.env.example`), додайте `.env.local` у `.gitignore`. Переконайтеся, що збірка на хостингу працює зі змінною з налаштувань проєкту.
3. Виконайте одне завдання ★★ або ★★★ з практичних 11–14, яке ви ще не робили.
4. Розв'яжіть приклад практичного завдання з розділу 10 (сторінка `/orders`) у новій гілці Git, обмеживши себе в часі 80 хвилинами.

**Що здати:** посилання на репозиторій і задеплоєний сайт, файл `FIXES.md` з описом виправлених помилок (п. 1) і посилання на гілку з розв'язком п. 4.
