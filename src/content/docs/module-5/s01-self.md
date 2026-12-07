---
title: "Кастомні хуки та композиція компонентів"
description: "Студент виносить повторювану логіку у власні хуки (useToggle, useCounter, useLocalStorage, useWindowSize, useDebounce), будує компоненти через children і слоти, складений компонент Tabs і збирає з них власну бібліотеку."
type: self
topic: 10
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про створення власних (кастомних) хуків у React 19 та прийоми композиції компонентів (children, props-компоненти, compound components), навчити виносити повторювану логіку з компонентів.
- **Дослідна (розвиваюча):** розвивати вміння проєктувати повторно використовувані модулі, аналізувати відповідальність компонентів і усувати дублювання коду.
- **Виховна (патріотична):** виховувати прагнення до створення якісного, зрозумілого коду, яким можна ділитися з командою та спільнотою розробників.

:::note[Обсяг і звітність]
**4 год. самостійної роботи, 4 семестр.**

Створіть у GitHub репозиторій із проєктом (каталог `node_modules` не додавайте — перевірте `.gitignore`). У `README.md` опишіть структуру проєкту, команди запуску (`npm install`, `npm run dev`) і додайте скриншоти інтерфейсу. За бажанням розгорніть застосунок на GitHub Pages, Netlify чи Vercel і вкажіть посилання. Посилання на репозиторій надішліть викладачу через систему дистанційного навчання.
:::

## Короткі теоретичні відомості

### Що таке кастомний хук

Кастомний хук — звичайна функція, назва якої починається з `use` і яка всередині викликає інші хуки (`useState`, `useEffect`, `useRef`, `useContext`...). Хук дає змогу повторно використовувати **логіку зі станом**, а не сам стан: кожен компонент, що викликає хук, отримує власну незалежну копію.

### Правила хуків

1. Викликайте хуки лише на **верхньому рівні** компонента чи іншого хука — не в умовах, циклах, вкладених функціях.
2. Викликайте хуки лише з **функціональних компонентів** або інших хуків.

React зберігає стан хуків за **порядком викликів**. Якщо хук викликається умовно, порядок зсувається, і стан «переплутується». Плагін `eslint-plugin-react-hooks` (є в шаблоні Vite) ловить такі помилки.

### Приклад: `useLocalStorage`

```jsx
import { useState, useEffect } from 'react';

/**
 * Стан, що зберігається в localStorage.
 * @param {string} key ключ у сховищі
 * @param {*} initialValue значення, якщо в сховищі нічого немає
 * @returns {[any, Function]} значення і функція оновлення
 */
export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const saved = localStorage.getItem(key);
      return saved !== null ? JSON.parse(saved) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
// const [theme, setTheme] = useLocalStorage('theme', 'light');
```

Типові кандидати на хук: `useToggle`, `useLocalStorage`, `useWindowSize`, `useDebounce`, `useFetch`, `useForm`.

### Функція очищення

Якщо хук підписується на подію чи запускає таймер, `useEffect` має повернути функцію, яка це скасовує:

```jsx
useEffect(() => {
  const onResize = () => setSize({ width: window.innerWidth, height: window.innerHeight });
  window.addEventListener('resize', onResize);
  return () => window.removeEventListener('resize', onResize);
}, []);
```

### Композиція: children і слоти

Композиція — основний спосіб повторного використання в React замість наслідування.

```jsx
function Card({ title, footer, children }) {
  return (
    <section className="card">
      <h2>{title}</h2>
      <div className="card__body">{children}</div>
      {footer && <footer>{footer}</footer>}
    </section>
  );
}

<Card title="Профіль" footer={<button>Редагувати</button>}>
  <p>Студентка групи ІСТ-21</p>
</Card>
```

`children` — основний «слот», а `title`, `footer`, `header`, `sidebar` — додаткові іменовані слоти.

### Складені компоненти (compound components)

Набір компонентів, які працюють разом і ділять стан через контекст: `Tabs`, `Tabs.List`, `Tabs.Tab`, `Tabs.Panel`. У React 19 провайдер записують коротко: `<TabsContext value={...}>`.

### `useId`, `useCallback`, `useMemo`

- `useId()` генерує стабільний унікальний id для зв'язування `label`/`input` і `aria-*`-атрибутів — важливо, коли компонент рендериться на сторінці кілька разів.
- `useCallback` мемоізує функцію, `useMemo` — обчислене значення. React Compiler може робити це автоматично, тому вручну — лише за потреби.

## Завдання

Створіть проєкт: `npm create vite@latest hooks-lab -- --template react`. Хуки — у `src/hooks/`, компоненти — у `src/components/`.

### Завдання 1. Правила хуків і створення першого кастомного хука

1. Реалізуйте `useToggle(initial = false)`, що повертає `[value, toggle, setValue]`:

```jsx
export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue(v => !v);
  return [value, toggle, setValue];
}
```

2. Реалізуйте `useCounter({ min = 0, max = Infinity, step = 1 } = {})`, що повертає `{ count, increment, decrement, reset }` і не виходить за межі `min`/`max`.
3. Використайте кожен хук щонайменше у **двох різних** компонентах:
   - `useToggle` — перемикач теми і кнопка «Показати більше»;
   - `useCounter` — кількість товару (1–10) і кількість гостей (1–6, крок 1).
4. Навмисно викличте хук усередині `if` і зафіксуйте попередження ESLint (скриншот), потім виправте.

**Очікуваний результат:** зміна одного лічильника не впливає на інший — стан незалежний.

### Завдання 2. Хуки для роботи з localStorage та подіями браузера

1. Скопіюйте `useLocalStorage` з теорії. Збережіть між перезавантаженнями вибрану тему та ім'я користувача.
2. Реалізуйте `useWindowSize()` з видаленням обробника `resize` у функції очищення. Покажіть список карток **сіткою** на ширині ≥ 768 px і **списком** на вужчому екрані.
3. Реалізуйте `useDebounce(value, delay)`:

```jsx
export function useDebounce(value, delay = 400) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

4. Додайте поле пошуку: фільтрація списку відбувається через 400 мс після останнього введення (виведіть у консоль момент фільтрації, щоб це довести).

**Очікуваний результат:** після перезавантаження тема та ім'я збережені; при зміні ширини вікна розкладка перемикається; у консолі фільтрація спрацьовує один раз після паузи у введенні.

### Завдання 3. Композиція через children і слоти

1. Створіть універсальні компоненти:
   - `Card` — пропси `title`, `footer`, `children`;
   - `Modal` — пропси `isOpen`, `onClose`, `title`, `children`; закриття клавішею `Escape` і кліком на фон;
   - `Layout` — пропси `header`, `sidebar`, `children`.
2. Зв'яжіть заголовок модального вікна з `aria-labelledby` через `useId`:

```jsx
function Modal({ isOpen, onClose, title, children }) {
  const titleId = useId();
  useEffect(() => {
    if (!isOpen) return;
    const onKey = (e) => e.key === 'Escape' && onClose();
    document.addEventListener('keydown', onKey);
    return () => document.removeEventListener('keydown', onKey);
  }, [isOpen, onClose]);
  if (!isOpen) return null;
  return (
    <div className="backdrop" onClick={onClose}>
      <div role="dialog" aria-modal="true" aria-labelledby={titleId} onClick={e => e.stopPropagation()}>
        <h2 id={titleId}>{title}</h2>
        {children}
      </div>
    </div>
  );
}
```

3. Побудуйте з них сторінку-профіль студента коледжу (шапка, бічне меню, картки «Особисті дані», «Успішність», «Розклад», модальне вікно редагування) без дублювання розмітки.

**Очікуваний результат:** розмітка карток описана один раз у `Card`; модальне вікно закривається `Escape` і кліком на фон, але не кліком усередині.

### Завдання 4. Складені компоненти (compound components) з контекстом

1. Реалізуйте `Tabs` з дочірніми `Tabs.List`, `Tabs.Tab`, `Tabs.Panel`, що ділять активну вкладку через контекст:

```jsx
const TabsContext = createContext(null);

export function Tabs({ defaultValue, children }) {
  const [active, setActive] = useState(defaultValue);
  return <TabsContext value={{ active, setActive }}>{children}</TabsContext>;
}

Tabs.Tab = function Tab({ value, children }) {
  const { active, setActive } = useContext(TabsContext);
  return (
    <button role="tab" aria-selected={active === value} tabIndex={active === value ? 0 : -1}
      onClick={() => setActive(value)}>
      {children}
    </button>
  );
};
// Tabs.List — role="tablist" і обробка стрілок; Tabs.Panel — role="tabpanel"
```

2. У `Tabs.List` обробіть `ArrowLeft`/`ArrowRight`: перемикання на сусідню вкладку з переведенням фокусу.
3. Використайте компонент для сторінки «Розклад» з вкладками за днями тижня:

```jsx
<Tabs defaultValue="mon">
  <Tabs.List>
    <Tabs.Tab value="mon">Понеділок</Tabs.Tab>
    <Tabs.Tab value="tue">Вівторок</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel value="mon">Пари понеділка</Tabs.Panel>
  <Tabs.Panel value="tue">Пари вівторка</Tabs.Panel>
</Tabs>
```

**Очікуваний результат:** вкладки перемикаються мишею і стрілками; у DevTools → Accessibility видно ролі `tablist`, `tab`, `tabpanel`.

### Завдання 5. Бібліотека власних хуків і компонентів

1. Створіть «точки входу» `src/hooks/index.js` і `src/components/index.js`, які реекспортують усе створене:

```js
export { useToggle } from './useToggle';
export { useCounter } from './useCounter';
export { useLocalStorage } from './useLocalStorage';
export { useWindowSize } from './useWindowSize';
export { useDebounce } from './useDebounce';
```

2. Додайте до кожного хука коментар JSDoc (параметри і значення, що повертається).
3. Створіть сторінку-«вітрину» `Showcase.jsx`, де кожен хук і компонент продемонстровано окремим блоком із коротким описом.
4. Переконайтеся, що `npm run lint` не показує попереджень.

**Очікуваний результат:** будь-який компонент імпортує все одним рядком: `import { useToggle, useDebounce } from './hooks';`.

:::tip[Зв'язок із «Міні-магазином»]
У «Міні-магазині» кошик уже живе в контексті з кастомними хуками. Перенесіть туди `useLocalStorage` (кошик переживе перезавантаження), `useDebounce` (пошук товарів) і `Modal` (підтвердження замовлення).
:::

:::tip[Для охочих: третій рівень]
Розробіть хук `useForm(initialValues, validate)`, що керує значеннями полів, помилками, станом «торкнуто» і надсиланням, та застосуйте його до двох різних форм застосунку.
:::

## Методичні рекомендації

- Опрацюйте розділи документації React «Reusing Logic with Custom Hooks», «Passing Props to a Component» (children) і «Passing Data Deeply with Context».
- Назва кожного кастомного хука починається з `use`. Хук повертає лише те, що потрібно компоненту.
- У хуках з `useEffect` обов'язково повертайте функцію очищення і правильно вказуйте масив залежностей. Перевіряйте консоль та ESLint.
- Віддавайте перевагу передаванню компонентів через `children` і пропси перед глибоким «прокиданням» даних. Контекст — для тісно пов'язаних компонентів (як вкладки).

## Критерії оцінювання

| Бали | Рівень виконання |
| --- | --- |
| 1–3 | Створено один-два хуки; правила хуків порушено або стан спільний між компонентами. |
| 4–6 | Виконано завдання 1–2; хуки працюють, але немає функцій очищення або JSDoc. |
| 7–9 | Виконано завдання 1–3; компоненти-обгортки без дублювання, модальне вікно доступне. |
| 10–11 | Виконано всі завдання; Tabs з керуванням з клавіатури, бібліотека з вітриною, ESLint без попереджень; README зі скриншотами. |
| 12 | Усе зазначене вище, застосунок розгорнуто; виконано завдання третього рівня (`useForm`). |

## Контрольні питання

1. З якого слова має починатися назва кастомного хука і чому?
2. Чи ділять стан два компоненти, що викликають один і той самий кастомний хук?
3. Сформулюйте правила хуків і поясніть, чому їх порушення призводить до помилок.
4. Для чого використовують проп `children`? Що таке «слоти»?
5. Що повертає хук `useId` і навіщо він потрібен?
6. Чому в хуках з `useEffect` важливо повертати функцію очищення?
7. Порівняйте композицію через `children` і передавання даних через контекст. Коли доцільний кожен підхід?
8. Що таке складені компоненти і яку роль у них відіграє контекст?

## Рекомендована література

1. [React Documentation](https://uk.react.dev/) [Електронний ресурс].
2. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
3. Яскевич В. О. JavaScript-бібліотека React: навчальний посібник. Київ: Київський університет імені Бориса Грінченка, 2023. 63 с.
4. Полупан Ю. В. Реактивне програмування. Лабораторний практикум: навчальний посібник. Київ: КПІ ім. Ігоря Сікорського, 2024. 253 с.
