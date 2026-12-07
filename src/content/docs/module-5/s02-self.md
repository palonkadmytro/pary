---
title: "Робота з REST API у React"
description: "Студент завантажує дані в useEffect зі скасуванням запитів, виносить логіку в хук useFetch, реалізує CRUD з оптимістичним оновленням, переходить на TanStack Query і будує каталог із пошуком та пагінацією."
type: self
topic: 11
---

## Мета роботи

- **Освітня (навчальна):** сформувати навички отримання та зміни даних через REST API у React-застосунку: завантаження в `useEffect`, обробка станів завантаження й помилок, скасування запитів, оптимістичне оновлення інтерфейсу, використання бібліотеки TanStack Query.
- **Дослідна (розвиваюча):** розвивати вміння проєктувати шар роботи з даними, аналізувати мережеву взаємодію та стани інтерфейсу, порівнювати різні підходи до керування серверним станом.
- **Виховна (патріотична):** виховувати відповідальність за зручність і надійність сервісів для користувачів, повагу до відкритих даних і праці розробників API.

:::note[Обсяг і звітність]
**4 год. самостійної роботи, 4 семестр.**

Створіть у GitHub репозиторій із проєктом (без `node_modules` — перевірте `.gitignore`). У `README.md` опишіть структуру проєкту, команди запуску (`npm install`, `npm run dev`) і додайте скриншоти інтерфейсу, вкладки Network і React Query Devtools. До репозиторію додайте `db.json` і `.env.example` зі змінною `VITE_API_URL`. За бажанням розгорніть застосунок і вкажіть посилання. Посилання на репозиторій надішліть викладачу через систему дистанційного навчання.
:::

## Короткі теоретичні відомості

### REST API

Ресурси ідентифікуються URL, дії над ними — HTTP-методами:

| Операція CRUD | Метод | Приклад |
| --- | --- | --- |
| Create | `POST` | `POST /products` |
| Read | `GET` | `GET /products`, `GET /products/5` |
| Update | `PUT` / `PATCH` | `PATCH /products/5` |
| Delete | `DELETE` | `DELETE /products/5` |

### Завантаження в `useEffect` і стан гонитви

Запит, пов'язаний із показом компонента, виконують в `useEffect`, який залежить від параметрів запиту (`id`, рядок пошуку). Якщо параметр змінився до завершення попереднього запиту, стара відповідь може прийти **пізніше** нової і перезаписати її — це **стан гонитви** (race condition). Рішення — скасовувати застарілий запит у функції очищення.

```jsx
import { useEffect, useState } from 'react';

export function useFetch(url) {
  const [state, setState] = useState({ data: null, isLoading: true, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState(s => ({ ...s, isLoading: true, error: null }));
    fetch(url, { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then(data => setState({ data, isLoading: false, error: null }))
      .catch(error => {
        if (error.name !== 'AbortError') setState({ data: null, isLoading: false, error });
      });
    return () => controller.abort();
  }, [url]);

  return state;
}
```

:::note[StrictMode]
У режимі розробки `<StrictMode>` навмисно монтує компонент двічі, тож ефект виконується двічі. У Network ви побачите один скасований і один успішний запит — це ознака, що очищення працює правильно.
:::

### Чотири стани екрана

Для кожного екрана з даними передбачте: **завантаження** (скелетон чи індикатор), **помилку** (повідомлення + «Спробувати знову»), **порожній результат** і **успіх**.

### Оновлення після зміни даних

Після `POST`/`PATCH`/`DELETE` інтерфейс оновлюють повторним завантаженням або локальною зміною стану. **Оптимістичне оновлення** змінює інтерфейс до відповіді сервера і відкочує зміну при помилці. У React 19 для цього є хук `useOptimistic`.

### TanStack Query

Бібліотека для керування **серверним станом**: кешування, повторні спроби, фонове оновлення, пагінація.

```jsx
const { data, isPending, error } = useQuery({
  queryKey: ['products', { page }],
  queryFn: () => api.getProducts({ page }),
});

const queryClient = useQueryClient();
const removeMutation = useMutation({
  mutationFn: api.deleteProduct,
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['products'] }),
});
```

`queryKey` — масив, що однозначно описує дані. Зміна ключа спричиняє новий запит, однакові ключі в різних компонентах ділять кеш.

### Змінні середовища Vite

Змінні з префіксом `VITE_` доступні через `import.meta.env`:

```bash
# .env
VITE_API_URL=http://localhost:3000
```

:::caution[Не зберігайте секрети у VITE_-змінних]
Усі такі значення потрапляють у клієнтський бандл і видні будь-кому в DevTools.
:::

## Завдання

Підготовка:

```bash
npm create vite@latest products-app -- --template react
cd products-app && npm install
npx json-server db.json --port 3000
```

Функції запитів розміщуйте в `src/api/products.js` — компоненти не викликають `fetch` напряму.

### Завдання 1. Завантаження даних у useEffect зі скасуванням запиту

1. Створіть `db.json` з ресурсом `products` — щонайменше 20 товарів українських виробників (`id`, `name`, `category`, `price`, `description`, `inStock`).
2. Створіть модуль API:

```js
const BASE = import.meta.env.VITE_API_URL;

async function request(path, options = {}) {
  const res = await fetch(`${BASE}${path}`, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.status === 204 ? null : res.json();
}

export const getProducts = (params = {}, signal) =>
  request(`/products?${new URLSearchParams(params)}`, { signal });
export const getProduct = (id, signal) => request(`/products/${id}`, { signal });
```

3. Компонент `ProductList` завантажує й відображає список у `useEffect` з `AbortController`.
4. Компонент `ProductDetails` завантажує товар за `id` при виборі зі списку (або за маршрутом `/products/:id`, якщо підключено React Router).
5. Реалізуйте стани завантаження, помилки й порожнього списку.

**Очікуваний результат:** при швидкому перемиканні між товарами на екрані завжди деталі **останнього** вибраного; у Network попередні запити — `(canceled)`.

### Завдання 2. Кастомний хук useFetch та стани інтерфейсу

1. Винесіть логіку в `useFetch(url)` (див. теорію) і додайте функцію `refetch`. Підказка: тримайте лічильник `const [reloadKey, setReloadKey] = useState(0)` і додайте його в залежності ефекту.
2. Кнопка «Спробувати знову» на екрані помилки викликає `refetch`.
3. Додайте поле пошуку за назвою (параметр `q` або `name_like` залежно від версії json-server) і застосуйте `useDebounce` з попередньої роботи:

```jsx
const [query, setQuery] = useState('');
const debouncedQuery = useDebounce(query, 400);
const { data, isLoading, error, refetch } = useFetch(
  `${BASE}/products?${new URLSearchParams({ q: debouncedQuery })}`,
);
```

**Очікуваний результат:** під час швидкого введення запит іде лише після паузи; якщо запит усе ж «застарів», він скасовується.

### Завдання 3. Створення, оновлення та видалення даних (CRUD)

1. Форма `ProductForm` для створення і редагування: контрольовані поля, валідація (назва обов'язкова, ціна — додатне число), повідомлення про помилки біля полів.
2. Під час запиту блокуйте форму (`<fieldset disabled={isSaving}>`).
3. Кнопка «Видалити» з `confirm` → `DELETE /products/:id`.
4. Перемикач «В наявності» → `PATCH` з `{ inStock }` і **оптимістичне оновлення**:

```jsx
async function toggleStock(product) {
  const previous = products;
  setProducts(list => list.map(p => (p.id === product.id ? { ...p, inStock: !p.inStock } : p)));
  try {
    await api.updateProduct(product.id, { inStock: !product.inStock });
  } catch {
    setProducts(previous);                 // відкат
    alert('Не вдалося зберегти зміну');
  }
}
```

5. Перевірте відкат: зупиніть json-server і клацніть перемикач.

**Очікуваний результат:** перемикач реагує миттєво; при вимкненому сервері повертається в попередній стан з повідомленням.

### Завдання 4. Керування серверним станом за допомогою TanStack Query

1. Встановіть бібліотеку і devtools:

```bash
npm install @tanstack/react-query @tanstack/react-query-devtools
```

2. Огорніть застосунок у `QueryClientProvider`:

```jsx
const queryClient = new QueryClient();
createRoot(document.getElementById('root')).render(
  <QueryClientProvider client={queryClient}>
    <App />
    <ReactQueryDevtools />
  </QueryClientProvider>,
);
```

3. Перепишіть завантаження списку і деталей на `useQuery` (`queryKey: ['products']`, `['products', id]`).
4. Створення, редагування й видалення — на `useMutation` з `invalidateQueries({ queryKey: ['products'] })`.
5. У README порівняйте обсяг і читабельність коду з власною реалізацією (кількість рядків, що зникли).

**Очікуваний результат:** при поверненні до вже відкритого товару дані з'являються миттєво з кешу; у Devtools видно ключі запитів і їхній стан (`fresh`, `stale`).

### Завдання 5. Застосунок-каталог з пошуком і пагінацією

1. Об'єднайте все в єдиний каталог: пошук (з debounce), фільтр за категорією і пагінацію.
2. Пагінацію реалізуйте параметрами `_page` і `_per_page` (json-server 1.x) або `_page` і `_limit` (0.17), номер сторінки — частина ключа:

```jsx
const { data, isPending, isPlaceholderData } = useQuery({
  queryKey: ['products', { page, q: debouncedQuery, category }],
  queryFn: () => api.getProducts({ _page: page, _per_page: 6, q: debouncedQuery, category }),
  placeholderData: keepPreviousData,
});
```

3. Кнопки «Попередня» / «Наступна» блокуються на першій та останній сторінках; під час завантаження нової сторінки попередня лишається на екрані з напівпрозорістю (`isPlaceholderData`).
4. При зміні пошуку чи категорії скидайте `page` на 1.

**Очікуваний результат:** перехід на вже переглянуту сторінку не робить нового запиту; інтерфейс не «блимає» під час пагінації.

:::tip[Зв'язок із «Міні-магазином»]
«Міні-магазин» завантажує товари з DummyJSON. Перенесіть його каталог на TanStack Query: ключ `['products', { skip, limit, q }]`, параметри `skip`/`limit` DummyJSON для пагінації — і кеш з повторними спробами з'являться без додаткового коду.
:::

:::tip[Для охочих: третій рівень]
Розробіть React-застосунок «Курси валют НБУ» з вибором дати, таблицею курсів, пошуком валюти і графіком зміни курсу обраної валюти за тиждень, використовуючи відкритий API НБУ і TanStack Query.
:::

## Методичні рекомендації

- Опрацюйте розділи документації React «Synchronizing with Effects» і «You Might Not Need an Effect», а також документацію TanStack Query (Queries, Mutations, Query Invalidation). Пригадайте роботу з Fetch API.
- Сервер — json-server: він виконує всі CRUD-операції і зберігає зміни. Адресу API винесіть у `VITE_API_URL`.
- Функції запитів — у `src/api/`; компоненти не викликають `fetch` напряму.
- Переконайтеся, що ефекти коректно скасовують запити (StrictMode допоможе це виявити).
- Для кожного екрана передбачте чотири стани: завантаження, помилка, порожньо, успіх.
- Стежте за Network і React Query Devtools; скриншоти додайте до звіту.

## Критерії оцінювання

| Бали | Рівень виконання |
| --- | --- |
| 1–3 | Список завантажується, але без станів помилки і скасування запиту. |
| 4–6 | Виконано завдання 1–2; є `useFetch` з `refetch`, пошук з debounce. |
| 7–9 | Виконано завдання 1–3; CRUD з валідацією, оптимістичне оновлення з відкатом. |
| 10–11 | Виконано всі завдання; TanStack Query з інвалідуванням кешу, пагінація без «блимання»; README з порівнянням і скриншотами. |
| 12 | Усе зазначене вище, застосунок розгорнуто; виконано завдання третього рівня (курси валют НБУ). |

## Контрольні питання

1. Які HTTP-методи відповідають операціям CRUD?
2. Для чого у функції очищення `useEffect` викликають `controller.abort()`?
3. Що таке стан гонитви під час завантаження даних і як його уникнути?
4. Які чотири стани має екран із завантаженням даних?
5. Поясніть ідею оптимістичного оновлення, його переваги та ризики.
6. Що таке `queryKey` у TanStack Query? Що станеться при його зміні?
7. Які переваги дає TanStack Query порівняно із завантаженням даних вручну в `useEffect`?
8. З якого префікса мають починатися змінні середовища Vite, доступні в клієнтському коді? Чому в них не можна зберігати секрети?

## Рекомендована література

1. [React Documentation](https://uk.react.dev/) [Електронний ресурс].
2. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
3. Яскевич В. О. JavaScript-бібліотека React: навчальний посібник. Київ: Київський університет імені Бориса Грінченка, 2023. 63 с.
4. Полупан Ю. В. Реактивне програмування. Лабораторний практикум: навчальний посібник. Київ: КПІ ім. Ігоря Сікорського, 2024. 253 с.
