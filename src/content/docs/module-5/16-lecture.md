---
title: "Context API. Передача даних без пропдрилінгу"
description: "Як Context API розв'язує проблему prop drilling: createContext, провайдер у синтаксисі React 19, useContext і use, оновлення контексту знизу, власний провайдер і хук, кілька контекстів, продуктивність і межі застосування контексту."
type: lecture
pair: 16
topic: 94
---

## Мета заняття

- Пригадати проблему prop drilling (пропдрилінгу) і зрозуміти, коли вона справді виникає.
- Засвоїти три кроки роботи з контекстом (context): створення, надання значення, читання.
- Навчитися змінювати значення контексту з вкладених компонентів.
- Опанувати патерн «власний провайдер + власний хук» і об'єднання контексту з редюсером.
- Розуміти, як контекст впливає на продуктивність, і знати способи уникнути зайвих перерендерів.
- Вміти обирати між пропсами, композицією, контекстом і бібліотеками керування станом.

## План лекції

1. Prop drilling: нагадування.
2. Context API: три кроки.
3. Значення за замовчуванням і вкладені провайдери.
4. Оновлення контексту з вкладених компонентів.
5. Власний провайдер і власний хук.
6. Контекст і редюсер.
7. Кілька контекстів і їх організація.
8. Продуктивність контексту.
9. Коли контекст не потрібен.

Приклад для лекції — новинний портал коледжу «Коледж Медіа»: тема оформлення (світла/темна), мова інтерфейсу, поточний користувач і спливні сповіщення (toasts).

:::note[Зв'язок з практичною]
На практичній 13 ми вже переносили кошик «Міні-магазину» в `CartContext`. Сьогодні розбираємо механізм контексту системно: як він працює всередині, де межі його застосування і як не зробити застосунок повільним.
:::

## 1. Prop drilling: нагадування

Структура порталу:

```text
App                     ← тут зберігається user і theme
└── Layout
    ├── Header
    │   ├── Logo
    │   ├── ThemeToggle      ← потрібен theme і функція зміни
    │   └── UserMenu         ← потрібен user
    └── Main
        └── ArticlePage
            ├── Article          ← потрібен theme
            └── CommentForm      ← потрібен user
```

Без контексту `App` передає `user` і `theme` у `Layout`, той — у `Header` і `Main`, ті — далі. Проміжні компоненти (`Layout`, `Main`, `ArticlePage`) самі ці дані не використовують, а лише «прокидають». Це і є **prop drilling** (пропдрилінг) — «свердління» дерева пропсами.

Ознаки проблеми:

- компонент приймає пропси лише для того, щоб передати їх далі;
- додавання нового поля вимагає змін у п'яти файлах;
- проміжний компонент неможливо використати в іншому місці без цих пропсів.

:::tip[Спочатку — композиція]
Перш ніж додавати контекст, перевірте, чи не можна передати проміжному компоненту **готовий елемент** через `children` або проп-слот (лекція 4). Контекст потрібен, коли дані читає **багато** компонентів на **різних** рівнях.
:::

## 2. Context API: три кроки

**Контекст** — механізм, що дозволяє компоненту надати значення **всім нащадкам** у дереві, незалежно від глибини, без передачі через пропси.

### Крок 1. Створити контекст

```jsx title="src/context/ThemeContext.js"
import { createContext } from 'react';

export const ThemeContext = createContext('light');
```

`createContext(defaultValue)` повертає об'єкт контексту. Сам контекст **не зберігає** даних — це лише «канал», через який значення передається від провайдера до споживачів. Аргумент — значення за замовчуванням (детальніше в розділі 3).

Контексти зазвичай створюють в окремих файлах на верхньому рівні модуля, а не всередині компонентів.

### Крок 2. Надати значення

Обгортаємо частину дерева в провайдер (provider) і передаємо `value`:

```jsx title="src/App.jsx"
import { useState } from 'react';
import { ThemeContext } from './context/ThemeContext';
import Layout from './components/Layout';

export default function App() {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext value={theme}>
      <Layout />
    </ThemeContext>
  );
}
```

:::note[Синтаксис React 19]
Починаючи з React 19, сам об'єкт контексту можна використовувати як провайдер: `<ThemeContext value={...}>`. Раніше писали `<ThemeContext.Provider value={...}>` — цей запис ще працює, але офіційно застарів і в майбутніх версіях буде видалений. У старих статтях і бібліотеках ви побачите обидва варіанти.
:::

### Крок 3. Прочитати значення

Будь-який нащадок, хоч на десятому рівні, читає значення хуком `useContext`:

```jsx title="src/components/Article.jsx"
import { useContext } from 'react';
import { ThemeContext } from '../context/ThemeContext';

export default function Article({ article }) {
  const theme = useContext(ThemeContext);

  return (
    <article className={`article article--${theme}`}>
      <h1>{article.title}</h1>
      <p>{article.body}</p>
    </article>
  );
}
```

`Layout`, `Main` і `ArticlePage` тепер нічого не знають про тему.

### Як React знаходить значення

`useContext` шукає **найближчий провайдер вище** за деревом від компонента, що його викликав. Провайдер у тому самому компоненті не враховується — лише предки.

```text
<ThemeContext value="dark">          ← знайдено
  <Layout>
    <Main>
      <Article />                    ← useContext(ThemeContext) → "dark"
```

Коли `value` провайдера змінюється, React **перерендерює всі компоненти**, що читають цей контекст, навіть якщо проміжні компоненти обгорнуті в `memo`. Порівняння відбувається через `Object.is`.

### Хук `use`

У React 19 з'явилася функція `use`, яка теж читає контекст:

```jsx
import { use } from 'react';

function Badge({ isNew }) {
  if (!isNew) return null;
  const theme = use(ThemeContext); // ✅ use можна викликати після умови
  return <span className={`badge badge--${theme}`}>Нове</span>;
}
```

Відмінність: на `use` **не поширюється** правило «лише на верхньому рівні» — його можна викликати в умовах і циклах (але не в звичайних функціях поза компонентом). У решті випадків `useContext` і `use(Context)` поводяться однаково.

## 3. Значення за замовчуванням і вкладені провайдери

### Коли спрацьовує значення за замовчуванням

Значення з `createContext(defaultValue)` використовується **лише тоді**, коли вище за деревом **немає жодного провайдера**. Воно не підставляється, якщо провайдер є, але передав `undefined`.

```jsx
const LocaleContext = createContext('uk');

function Footer() {
  const locale = useContext(LocaleContext);
  return <footer>{locale === 'uk' ? 'Усі права захищено' : 'All rights reserved'}</footer>;
}

// Провайдера немає → locale === 'uk'
<Footer />
```

Значення за замовчуванням корисне для:

- тестів і Storybook — компонент працює без обгортки;
- простих контекстів, де розумне значення очевидне (тема, мова).

Для контекстів на кшталт «поточний користувач» розумного значення немає. Тоді передають `null` і перевіряють наявність провайдера (розділ 5).

### Вкладені провайдери перевизначають значення

Провайдер можна вкласти всередину іншого — нащадки отримають найближче значення:

```jsx
<ThemeContext value="light">
  <Header />
  <main>...</main>
  <ThemeContext value="dark">
    <Footer />          {/* футер завжди темний */}
  </ThemeContext>
</ThemeContext>
```

Корисний прийом — контекст, що **накопичує** значення. Наприклад, рівень вкладеності заголовків:

```jsx
const LevelContext = createContext(1);

function Section({ children }) {
  const level = useContext(LevelContext);
  return (
    <section>
      <LevelContext value={level + 1}>{children}</LevelContext>
    </section>
  );
}

function Heading({ children }) {
  const level = useContext(LevelContext);
  const Tag = `h${Math.min(level, 6)}`;
  return <Tag>{children}</Tag>;
}
```

```jsx
<Section>
  <Heading>Новини коледжу</Heading>          {/* h2 */}
  <Section>
    <Heading>Спорт</Heading>                 {/* h3 */}
  </Section>
</Section>
```

Компонент `Heading` сам визначає свій рівень за місцем у дереві.

## 4. Оновлення контексту з вкладених компонентів

Контекст передає значення лише **вниз**. Щоб нащадок міг змінити тему, разом зі значенням передаємо **функцію оновлення**:

```jsx title="src/App.jsx"
export default function App() {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext value={{ theme, setTheme }}>
      <Layout />
    </ThemeContext>
  );
}
```

```jsx title="src/components/ThemeToggle.jsx"
export default function ThemeToggle() {
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <button
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
      aria-pressed={theme === 'dark'}
    >
      {theme === 'light' ? '🌙 Темна тема' : '☀️ Світла тема'}
    </button>
  );
}
```

Потік даних залишається передбачуваним: **стан** живе в `App`, контекст лише дає до нього доступ. `ThemeToggle` викликає `setTheme` → `App` перерендерюється з новим `theme` → провайдер отримує нове значення → оновлюються всі споживачі.

:::caution[Об'єкт у value створюється на кожен рендер]
`value={{ theme, setTheme }}` — новий об'єкт при кожному рендері `App`. Навіть якщо `theme` не змінився, а `App` перерендерився з іншої причини, усі споживачі контексту теж перерендеряться. Як це виправити — у розділі 8.
:::

## 5. Власний провайдер і власний хук

Тримати стан теми в `App` незручно: `App` розростається, а логіка теми (збереження в `localStorage`, клас на `<html>`) розкидана. Стандартний патерн — **винести провайдер в окремий компонент** і додати **власний хук** для читання.

```jsx title="src/context/ThemeContext.jsx"
import { createContext, useContext, useEffect, useState } from 'react';

const ThemeContext = createContext(null);

function getInitialTheme() {
  const saved = localStorage.getItem('theme');
  if (saved === 'light' || saved === 'dark') return saved;
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
}

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(getInitialTheme);

  useEffect(() => {
    document.documentElement.dataset.theme = theme;
    localStorage.setItem('theme', theme);
  }, [theme]);

  function toggleTheme() {
    setTheme(t => (t === 'light' ? 'dark' : 'light'));
  }

  return (
    <ThemeContext value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (context === null) {
    throw new Error('useTheme потрібно викликати всередині <ThemeProvider>');
  }
  return context;
}
```

Використання:

```jsx title="src/main.jsx"
createRoot(document.getElementById('root')).render(
  <StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </StrictMode>
);
```

```jsx title="src/components/ThemeToggle.jsx"
import { useTheme } from '../context/ThemeContext';

export default function ThemeToggle() {
  const { theme, toggleTheme } = useTheme();
  return <button onClick={toggleTheme}>{theme === 'light' ? '🌙' : '☀️'}</button>;
}
```

Переваги патерну:

| Перевага | Пояснення |
|---|---|
| Інкапсуляція | Сам об'єкт `ThemeContext` не експортується; ззовні доступні лише `ThemeProvider` і `useTheme` |
| Зрозуміла помилка | Забули провайдер — отримуєте повідомлення з назвою, а не `Cannot read properties of null` |
| Обмежений API | Споживачі бачать `toggleTheme`, а не довільний `setTheme` |
| Легко змінити реалізацію | Можна замінити `useState` на редюсер чи бібліотеку — компоненти не зміняться |

:::note[Vite і Fast Refresh]
Плагін `eslint-plugin-react-refresh` у шаблоні Vite може попереджати, що файл експортує одночасно компонент (`ThemeProvider`) і не-компонент (`useTheme`). Це впливає лише на гаряче перезавантаження під час розробки. Якщо попередження заважає — винесіть хук і контекст в окремі файли.
:::

## 6. Контекст і редюсер

Для складнішого стану з кількома операціями поєднують контекст із `useReducer`. Приклад — спливні сповіщення порталу («Коментар опубліковано», «Помилка мережі»):

```jsx title="src/context/ToastContext.jsx"
import { createContext, useContext, useReducer } from 'react';

const ToastStateContext = createContext(null);
const ToastDispatchContext = createContext(null);

function toastReducer(toasts, action) {
  switch (action.type) {
    case 'added':
      return [...toasts, { id: crypto.randomUUID(), text: action.text, kind: action.kind }];
    case 'dismissed':
      return toasts.filter(t => t.id !== action.id);
    case 'cleared':
      return [];
    default:
      throw new Error(`Невідома дія: ${action.type}`);
  }
}

export function ToastProvider({ children }) {
  const [toasts, dispatch] = useReducer(toastReducer, []);

  return (
    <ToastStateContext value={toasts}>
      <ToastDispatchContext value={dispatch}>
        {children}
      </ToastDispatchContext>
    </ToastStateContext>
  );
}

export function useToasts() {
  const toasts = useContext(ToastStateContext);
  if (toasts === null) throw new Error('useToasts поза <ToastProvider>');
  return toasts;
}

export function useToastActions() {
  const dispatch = useContext(ToastDispatchContext);
  if (dispatch === null) throw new Error('useToastActions поза <ToastProvider>');

  return {
    notify: (text, kind = 'info') => dispatch({ type: 'added', text, kind }),
    dismiss: (id) => dispatch({ type: 'dismissed', id }),
  };
}
```

Чому **два** контексти:

- `dispatch` від `useReducer` **стабільний** — він не змінюється між рендерами;
- компоненти, яким потрібно лише **надіслати** сповіщення (`CommentForm`), читають `ToastDispatchContext` і **не перерендерюються**, коли список сповіщень змінюється;
- перерендерюється лише `ToastList`, що читає стан.

```jsx title="src/components/CommentForm.jsx"
export default function CommentForm({ articleId }) {
  const { notify } = useToastActions();

  async function handleSubmit(e) {
    e.preventDefault();
    const form = e.currentTarget; // зберігаємо до await
    try {
      await postComment(articleId, new FormData(form).get('text'));
      notify('Коментар опубліковано', 'success');
      form.reset();
    } catch {
      notify('Не вдалося надіслати коментар', 'error');
    }
  }
  // ...
}
```

```jsx title="src/components/ToastList.jsx"
export default function ToastList() {
  const toasts = useToasts();
  const { dismiss } = useToastActions();

  return (
    <div className="toasts" role="status" aria-live="polite">
      {toasts.map(t => (
        <div key={t.id} className={`toast toast--${t.kind}`}>
          {t.text}
          <button onClick={() => dismiss(t.id)} aria-label="Закрити">×</button>
        </div>
      ))}
    </div>
  );
}
```

:::caution[e.currentTarget після await]
Зверніть увагу на `const form = e.currentTarget` **до** `await`. Після завершення синхронної частини обробника `currentTarget` події стає `null`, тож виклик `e.currentTarget.reset()` після `await` спричинив би помилку.
:::

## 7. Кілька контекстів і їх організація

Реальний застосунок має кілька незалежних контекстів. Головне правило — **один контекст на одну відповідальність**:

| Контекст | Значення | Як часто змінюється |
|---|---|---|
| `ThemeContext` | `theme`, `toggleTheme` | Рідко |
| `LocaleContext` | `locale`, `t(key)`, `setLocale` | Рідко |
| `AuthContext` | `user`, `login`, `logout` | При вході/виході |
| `ToastContext` | список сповіщень, `notify` | Часто |

Не об'єднуйте їх в один `AppContext`: зміна будь-якого поля перерендерить **усіх** споживачів.

### Композиція провайдерів

```jsx title="src/main.jsx"
createRoot(document.getElementById('root')).render(
  <StrictMode>
    <ThemeProvider>
      <LocaleProvider>
        <AuthProvider>
          <ToastProvider>
            <App />
          </ToastProvider>
        </AuthProvider>
      </LocaleProvider>
    </ThemeProvider>
  </StrictMode>
);
```

Таку «піраміду» інколи збирають в один компонент `AppProviders`, щоб `main.jsx` лишався коротким. Порядок важливий, якщо один провайдер використовує інший: наприклад, `AuthProvider` може викликати `useToastActions()` для повідомлення «Ви увійшли» — тоді `ToastProvider` має бути **зовні**.

### Провайдер не обов'язково на корені

Розміщуйте провайдер **якомога нижче**, але вище всіх споживачів. Якщо стан фільтрів потрібен лише сторінці архіву новин — провайдер обгортає лише цю сторінку:

```jsx
<Route
  path="/archive"
  element={
    <ArchiveFiltersProvider>
      <ArchivePage />
    </ArchiveFiltersProvider>
  }
/>
```

Перевага: при переході на іншу сторінку стан фільтрів автоматично скидається, а решта застосунку не перерендерюється при зміні фільтрів.

## 8. Продуктивність контексту

### Що спричиняє перерендер

1. Змінилося `value` провайдера (за `Object.is`) → перерендерюються **всі** споживачі цього контексту.
2. `memo` на проміжних компонентах цьому **не заважає**: споживач оновиться, навіть якщо його батько пропустив рендер.
3. Споживач перерендерюється цілком, навіть якщо використовує лише одне поле з об'єкта.

### Мемоізація значення

Щоб `value` не змінювався без потреби, об'єкт і функції мемоізують:

```jsx
import { useCallback, useMemo, useState } from 'react';

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = useCallback(async (email, password) => {
    const profile = await api.login(email, password);
    setUser(profile);
  }, []);

  const logout = useCallback(() => setUser(null), []);

  const value = useMemo(() => ({ user, login, logout }), [user, login, logout]);

  return <AuthContext value={value}>{children}</AuthContext>;
}
```

Тепер `value` зміниться лише тоді, коли зміниться `user`. Детально `useMemo` і `useCallback` розберемо на наступній лекції.

:::tip[React Compiler]
React Compiler (стабільна версія 1.0 вийшла в 2025 р.) автоматично мемоізує значення і функції в компонентах. У проєктах, де він увімкнений, ручні `useMemo`/`useCallback` для `value` зазвичай не потрібні. Але розуміти, **чому** об'єкт у `value` спричиняє перерендери, все одно необхідно.
:::

### Розділення контекстів

| Прийом | Коли допомагає |
|---|---|
| Окремі контексти для стану і функцій (як `ToastStateContext` / `ToastDispatchContext`) | Багато компонентів лише викликають дії |
| Окремі контексти для даних з різною частотою змін | Тема змінюється рідко, сповіщення — часто |
| Провайдер нижче в дереві | Стан потрібен лише одній сторінці |
| Передача `children` у провайдер | `children` створено батьком провайдера, тому вони не перерендерюються разом зі зміною стану провайдера — лише споживачі |

### Чого контекст не вміє

Контекст не підходить для **дуже часто** змінюваних даних, які читає багато компонентів (позиція курсора, таймер з мілісекундами, текст у полі пошуку на кожне натискання). Він не має «селекторів» — не можна підписатися лише на одне поле. Для таких випадків використовують бібліотеки керування станом.

## 9. Коли контекст не потрібен

| Ситуація | Рішення |
|---|---|
| Дані потрібні дитині на 1–2 рівні нижче | Звичайні пропси |
| Проміжні компоненти лише «прокидають» розмітку | Композиція: `children`, пропси-слоти |
| Дані з сервера (список новин, профіль) з кешуванням, повторними запитами | TanStack Query, SWR або завантажувачі React Router |
| Великий глобальний клієнтський стан, часті оновлення, потрібні селектори | Zustand, Redux Toolkit, Jotai |
| Стан, що має зберігатися в адресі (фільтри, сторінка, пошук) | `useSearchParams` (лекція 8) |
| Глобальні налаштування: тема, мова, автентифікація | **Контекст** — ідеальний випадок |

:::note[Бібліотеки теж використовують контекст]
React Router, TanStack Query, бібліотеки інтернаціоналізації (react-i18next) і UI-кіти побудовані на контексті. Коли ви пишете `<BrowserRouter>` або `<QueryClientProvider>`, ви додаєте в дерево провайдер, а `useNavigate()` чи `useQuery()` читають його значення.
:::

### Типові помилки

1. **Забули провайдер** — споживач отримує значення за замовчуванням (часто `null`) і падає. Рішення: власний хук з перевіркою.
2. **Провайдер нижче за споживача** — `useContext` у тому самому компоненті, де рендериться провайдер, не бачить його значення.
3. **Два різні об'єкти контексту** — контекст створено всередині компонента або імпортовано з різних копій файлу; провайдер і споживач «не бачать» один одного.
4. **Один гігантський контекст** на все — зайві перерендери і заплутані залежності.
5. **Контекст замість пропсів** скрізь — компоненти стають залежними від глобального стану і важче перевикористовуються.

## Підсумки

- **Prop drilling** — передача пропсів через рівні, яким вони не потрібні. Спершу пробуйте композицію, потім — контекст.
- Три кроки: `createContext(default)` → `<MyContext value={...}>` (React 19) → `useContext(MyContext)` або `use(MyContext)`.
- Значення за замовчуванням діє лише за **відсутності** провайдера. Вкладені провайдери перевизначають значення.
- Щоб нащадки змінювали контекст, разом зі значенням передають функції оновлення; стан живе у провайдері.
- Стандартний патерн — **власний провайдер + власний хук** з перевіркою на `null`.
- Контекст + `useReducer` — зручне рішення для складнішого стану; `dispatch` стабільний, його можна винести в окремий контекст.
- Зміна `value` перерендерює **всіх** споживачів. Мемоізуйте значення, розділяйте контексти, ставте провайдер нижче.
- Контекст — для рідко змінюваних глобальних даних; для серверних даних і складного стану є спеціалізовані бібліотеки.

## Контрольні питання

1. Що таке prop drilling? Які його ознаки? Як його усунути без контексту?
2. Опишіть три кроки роботи з контекстом. Як змінився синтаксис провайдера в React 19?
3. Коли використовується значення за замовчуванням з `createContext`? Чи спрацює воно, якщо провайдер передав `undefined`?
4. Як React знаходить значення для `useContext`? Що буде, якщо вкласти два провайдери одного контексту?
5. Чим `use(Context)` відрізняється від `useContext(Context)`?
6. Як дочірній компонент може змінити значення контексту?
7. Навіщо обгортати контекст у власний провайдер і власний хук? Що має робити хук, якщо провайдера немає?
8. Чому `value={{ user, logout }}` може спричиняти зайві перерендери? Як це виправити?
9. Навіщо розділяти стан і `dispatch` на два контексти?
10. Наведіть три ситуації, коли контекст — не найкращий вибір, і запропонуйте альтернативу.

## Домашнє завдання

1. Створіть Vite-проєкт «Коледж Медіа» з 3–4 компонентами різної вкладеності (шапка, стрічка новин, картка новини, футер). Реалізуйте `ThemeProvider` і хук `useTheme` з перевіркою провайдера. Тема має зберігатися в `localStorage` і застосовуватися через `data-theme` на `<html>`.
2. Додайте `LocaleProvider` з мовами `uk` і `en`: об'єкт перекладів `{ uk: {...}, en: {...} }` і функцію `t(key)`. Перемикач мови в шапці має змінювати всі тексти інтерфейсу.
3. Реалізуйте `ToastProvider` з двома контекстами (стан і дії), як у розділі 6. Додайте кнопку «Підписатися на новини», що показує сповіщення; сповіщення зникає через 3 секунди (таймер у компоненті сповіщення з очищенням у `useEffect`).
4. За допомогою React Developer Tools (вкладка Profiler, опція «Highlight updates when components render») перевірте, які компоненти перерендерюються при показі сповіщення. Кнопка «Підписатися» не повинна підсвічуватися.

**Що здати:** посилання на репозиторій і скриншот профайлера для завдання 4 з коротким поясненням, які компоненти перерендерилися і чому.
