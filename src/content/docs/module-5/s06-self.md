---
title: "Основи тестування веб-застосунків"
description: "Студент пише модульні тести функцій з Vitest, компонентні тести React з React Testing Library, складає чек-лист ручного тестування і звіти про дефекти для власного проєкту."
type: self
topic: 15
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про види і рівні тестування веб-застосунків, піраміду тестування; навчити писати модульні тести з Vitest і компонентні тести React-компонентів з React Testing Library.
- **Дослідна (розвиваюча):** розвивати аналітичне мислення, уміння передбачати граничні та помилкові ситуації, формулювати очікувану поведінку програми і досліджувати причини помилок за результатами тестів.
- **Виховна (патріотична):** виховувати відповідальне ставлення до якості програмного продукту, сумлінність і повагу до користувачів, для яких помилки в програмах можуть мати серйозні наслідки.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 4 семестр.**

Здайте: посилання на репозиторій GitHub з проєктом і тестами (без `node_modules`), скриншоти успішного запуску тестів і звіту покриття, заповнений чек-лист ручного тестування і звіти про дефекти (у `README.md` або окремому документі), письмові відповіді на контрольні питання.
:::

## Короткі теоретичні відомості

**Тестування** — перевірка відповідності програми вимогам і пошук дефектів. Буває **ручним** (людина проходить сценарії) і **автоматизованим** (сценарії записані кодом і запускаються командою).

### Піраміда тестування

```text
          ▲  E2E (Playwright, Cypress)      — мало, повільні, дорогі
         ▲▲▲  інтеграційні / компонентні    — помірно
      ▲▲▲▲▲▲▲  модульні (unit)              — багато, швидкі, дешеві
```

Модульні тести перевіряють окремі функції, компонентні — взаємодію частин інтерфейсу, наскрізні (E2E) імітують користувача в справжньому браузері.

### Vitest

Vitest інтегрований з Vite, підтримує ES-модулі й TypeScript, має Jest-сумісний API.

```js
// src/utils/cart.js
export function cartTotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.qty, 0);
}
```

```js
// src/utils/cart.test.js
import { describe, test, expect } from 'vitest';
import { cartTotal } from './cart';

describe('cartTotal', () => {
  test('повертає 0 для порожнього кошика', () => {
    expect(cartTotal([])).toBe(0);
  });

  test('враховує кількість кожного товару', () => {
    // Arrange
    const items = [{ price: 100, qty: 2 }, { price: 50, qty: 1 }];
    // Act
    const total = cartTotal(items);
    // Assert
    expect(total).toBe(250);
  });
});
```

Основні матчери: `toBe` (строга рівність), `toEqual` (глибока рівність об'єктів), `toContain`, `toThrow`, `toHaveBeenCalledWith`.

### Заглушки (mocks)

```js
import { vi } from 'vitest';

const onSave = vi.fn();                 // функція-шпигун
onSave('ok');
expect(onSave).toHaveBeenCalledWith('ok');

vi.spyOn(globalThis, 'fetch').mockResolvedValue(
  new Response(JSON.stringify([{ id: 1, name: 'Олена' }]))
);

vi.useFakeTimers();
vi.setSystemTime(new Date('2026-12-01'));
```

### React Testing Library

| Запит | Коли використовувати |
| --- | --- |
| `getBy...` | елемент має бути — інакше тест падає |
| `queryBy...` | перевірка **відсутності** (повертає `null`) |
| `findBy...` | очікування асинхронної появи (повертає проміс) |

Пріоритет пошуку: `getByRole` → `getByLabelText` → `getByText` → `getByTestId`. Бібліотека `user-event` імітує реальні дії: клацання, введення, клавіші.

### Звіт про дефект

Заголовок · кроки відтворення · очікуваний результат · фактичний результат · середовище (браузер, ОС, розмір екрана) · серйозність · скриншот.

:::tip[Тестуйте поведінку, а не реалізацію]
Тест не повинен знати назви внутрішніх змінних стану чи CSS-класи. Він перевіряє те, що бачить і робить користувач: текст, ролі, підписи полів.
:::

## Завдання

### Завдання 1. Модульне тестування функцій з Vitest

1. Створіть проєкт і встановіть залежності:

   ```bash
   npm create vite@latest testing-lab -- --template react
   cd testing-lab && npm install
   npm install -D vitest jsdom @testing-library/react @testing-library/user-event @testing-library/jest-dom @vitest/coverage-v8
   ```

2. Налаштуйте `vite.config.js` і створіть `src/setupTests.js`:

   ```js
   import { defineConfig } from 'vite';
   import react from '@vitejs/plugin-react';

   export default defineConfig({
     plugins: [react()],
     test: {
       environment: 'jsdom',
       globals: true,
       setupFiles: './src/setupTests.js',
     },
   });
   ```

   ```js
   // src/setupTests.js
   import '@testing-library/jest-dom/vitest';
   ```

3. Додайте в `package.json` скрипти `"test": "vitest"` і `"coverage": "vitest run --coverage"`.
4. Реалізуйте `src/utils/validation.js`:

   ```js
   export function isValidEmail(email) {
     return typeof email === 'string' && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
   }

   export function isStrongPassword(password) {
     return typeof password === 'string' && password.length >= 8
       && /\d/.test(password) && /[A-ZА-ЯІЇЄҐ]/.test(password);
   }

   export function formatPhone(digits) {
     const m = /^38(0\d{2})(\d{3})(\d{2})(\d{2})$/.exec(digits ?? '');
     if (!m) throw new Error('Некоректний номер');
     return `+38 (${m[1]}) ${m[2]}-${m[3]}-${m[4]}`;
   }

   export function calcDiscount(total, promoCode) {
     if (typeof total !== 'number' || total < 0) throw new RangeError('Некоректна сума');
     const rates = { STUDENT: 0.1, TEACHER: 0.15 };
     if (!(promoCode in rates)) throw new Error(`Невідомий промокод: ${promoCode}`);
     return Math.round(total * rates[promoCode] * 100) / 100;
   }
   ```

5. Напишіть `src/utils/validation.test.js` — щонайменше 4 тести на кожну функцію, зокрема граничні й некоректні значення (порожній рядок, `null`, від'ємна сума). Використайте `test.each`:

   ```js
   import { describe, test, expect } from 'vitest';
   import { isStrongPassword, formatPhone, calcDiscount } from './validation';

   describe('isStrongPassword', () => {
     test.each([
       ['Qwerty12', true],
       ['qwerty12', false], // немає великої літери
       ['Qwertyui', false], // немає цифри
       ['Qw1', false],      // закороткий
       ['', false],
     ])('%s → %s', (password, expected) => {
       expect(isStrongPassword(password)).toBe(expected);
     });
   });

   describe('formatPhone', () => {
     test('форматує український номер', () => {
       expect(formatPhone('380671234567')).toBe('+38 (067) 123-45-67');
     });
     test('кидає помилку для null', () => {
       expect(() => formatPhone(null)).toThrow('Некоректний номер');
     });
   });

   describe('calcDiscount', () => {
     test('STUDENT дає 10 %', () => expect(calcDiscount(1000, 'STUDENT')).toBe(100));
     test('невідомий промокод кидає помилку', () => {
       expect(() => calcDiscount(1000, 'XXX')).toThrow();
     });
     test('від\'ємна сума кидає RangeError', () => {
       expect(() => calcDiscount(-5, 'STUDENT')).toThrow(RangeError);
     });
   });
   ```

6. Запустіть `npm test`, потім `npm run coverage`. Досягніть покриття не менше **90 %** для `validation.js`.

**Очікуваний результат:** у терміналі всі тести зелені, у таблиці покриття для `validation.js` — `% Stmts` ≥ 90.

### Завдання 2. Компонентне тестування React з React Testing Library

1. Створіть компонент `src/components/TodoList.jsx`: поле з підписом «Нова задача», кнопка «Додати», список задач з чекбоксом і кнопкою «Видалити», лічильник «Залишилось: N». Порожню або з пробілів задачу додавати не можна.

   ```jsx
   import { useState } from 'react';

   export default function TodoList() {
     const [text, setText] = useState('');
     const [todos, setTodos] = useState([]);

     function add(e) {
       e.preventDefault();
       if (!text.trim()) return;
       setTodos([...todos, { id: crypto.randomUUID(), title: text.trim(), done: false }]);
       setText('');
     }

     const left = todos.filter((t) => !t.done).length;

     return (
       <form onSubmit={add}>
         <label>Нова задача <input value={text} onChange={(e) => setText(e.target.value)} /></label>
         <button type="submit">Додати</button>
         <ul>
           {todos.map((t) => (
             <li key={t.id}>
               <label>
                 <input type="checkbox" checked={t.done}
                   onChange={() => setTodos(todos.map((x) => x.id === t.id ? { ...x, done: !x.done } : x))} />
                 {t.title}
               </label>
               <button type="button" onClick={() => setTodos(todos.filter((x) => x.id !== t.id))}>
                 Видалити
               </button>
             </li>
           ))}
         </ul>
         <p>Залишилось: {left}</p>
       </form>
     );
   }
   ```

2. Напишіть щонайменше **6 тестів** у `TodoList.test.jsx`: початковий порожній стан; додавання задачі; заборона порожньої задачі; позначення виконаною і зміна лічильника; видалення; очищення поля після додавання.

   ```jsx
   import { render, screen } from '@testing-library/react';
   import userEvent from '@testing-library/user-event';
   import TodoList from './TodoList';

   test('додає нову задачу', async () => {
     const user = userEvent.setup();
     render(<TodoList />);
     await user.type(screen.getByLabelText('Нова задача'), 'Підготувати звіт');
     await user.click(screen.getByRole('button', { name: 'Додати' }));
     expect(screen.getByText('Підготувати звіт')).toBeInTheDocument();
     expect(screen.getByText('Залишилось: 1')).toBeInTheDocument();
   });

   test('не додає задачу з пробілів', async () => {
     const user = userEvent.setup();
     render(<TodoList />);
     await user.type(screen.getByLabelText('Нова задача'), '   ');
     await user.click(screen.getByRole('button', { name: 'Додати' }));
     expect(screen.queryAllByRole('listitem')).toHaveLength(0);
   });
   ```

3. Створіть компонент `UserList`, що завантажує користувачів з `https://jsonplaceholder.typicode.com/users`, і протестуйте його з підміною `fetch`:

   ```jsx
   import { vi, afterEach } from 'vitest';

   afterEach(() => vi.restoreAllMocks());

   test('показує користувачів після завантаження', async () => {
     vi.spyOn(globalThis, 'fetch').mockResolvedValue(
       new Response(JSON.stringify([{ id: 1, name: 'Олена Петренко' }]))
     );
     render(<UserList />);
     expect(screen.getByText(/завантаження/i)).toBeInTheDocument();
     expect(await screen.findByText('Олена Петренко')).toBeInTheDocument();
   });
   ```

**Очікуваний результат:** `npm test` показує щонайменше 7 успішних компонентних тестів; тести не звертаються до справжньої мережі.

:::tip[Зв'язок із «Міні-магазином»]
Функція підрахунку суми кошика з вашого «Міні-магазину» — ідеальний кандидат для модульного тесту, а компонент картки товару з кнопкою «Додати в кошик» — для компонентного.
:::

### Завдання 3. Ручне тестування і звіт про дефект

1. Оберіть власний вебзастосунок із попередніх робіт (портфоліо, React-застосунок або PHP-проєкт).
2. Складіть чек-лист (не менше **15 пунктів**) за групами:

   | № | Група | Перевірка | Результат |
   | --- | --- | --- | --- |
   | 1 | Функціональні | Усі пункти меню ведуть на правильні сторінки | ✅ |
   | 2 | Валідація | Форма не надсилається з порожнім email | ❌ |
   | 3 | Адаптивність | Немає горизонтальної прокрутки на 360 px | ✅ |
   | 4 | Доступність | Усі елементи досяжні клавішею Tab | ... |
   | 5 | Кросбраузерність | Сторінка коректна у Firefox | ... |

   Охопіть: форми, навігацію й посилання; порожні поля, некоректні значення, дуже довгий текст; ширини 360, 768 і 1440 px (режим пристроїв DevTools); Tab-навігацію, контраст, атрибути `alt`, аудит Lighthouse; два різні браузери.
3. Пройдіть чек-лист і позначте результат кожного пункту.
4. Оформіть щонайменше **3 звіти про дефекти**:

   ```md
   **Заголовок:** Форма зворотного зв'язку надсилається з порожнім email
   **Кроки:** 1. Відкрити /contacts  2. Заповнити лише «Ім'я»  3. Натиснути «Надіслати»
   **Очікувано:** повідомлення «Введіть email», форма не надсилається
   **Фактично:** показано «Дякуємо!», дані надіслано
   **Середовище:** Chrome 131, Windows 11, 1440×900
   **Серйозність:** висока
   **Скриншот:** img/bug-1.png
   ```

5. Для одного дефекту напишіть автоматичний тест, який його відтворює (тест має **впасти**), виправте помилку і переконайтеся, що тест проходить.

**Очікуваний результат:** заповнений чек-лист, 3 звіти, пара «червоний → зелений» тест для виправленого дефекту.

## Методичні рекомендації

- Опрацюйте розділи «Getting Started» і «Mocking» документації Vitest, «Queries» документації Testing Library та розділ про тестування документації React. Принцип Testing Library: тестувати поведінку, яку бачить користувач.
- Будуйте тести за схемою **AAA**: Arrange — Act — Assert. Назва тесту описує очікувану поведінку («повертає 0 для порожнього кошика»), а не назву функції.
- Обов'язково тестуйте граничні та некоректні дані — саме там найчастіше ховаються помилки.
- Шукайте елементи передусім за роллю і доступною назвою (`getByRole('button', { name: 'Додати' })`), потім за підписом (`getByLabelText`). Якщо елемент не знаходиться за роллю — проблема доступності розмітки.
- Під час ручного тестування записуйте кроки відтворення так, щоб інша людина повторила помилку без пояснень.
- Запускайте `vitest` у режимі спостереження: тести перезапускаються при кожному збереженні файлу.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
| --- | --- | --- |
| 1–3 | Початковий | Налаштовано Vitest, написано кілька простих тестів; немає тестів граничних випадків. |
| 4–6 | Середній | Завдання 1 виконано, покриття нижче 90 %; компонентні тести частково, ручне тестування не проведено. |
| 7–9 | Достатній | Виконано завдання 1–2 (покриття ≥ 90 %, 6 компонентних тестів), чек-лист і звіти неповні. |
| 10–12 | Високий | Усі завдання виконано повністю: табличні тести, підміна `fetch`, чек-лист із 15+ пунктів, 3 якісні звіти, тест для виправленого дефекту, ґрунтовні відповіді; виконано завдання третього рівня. |

## Контрольні питання

1. Що таке модульний тест? Чим він відрізняється від E2E-тесту?
2. Яке призначення функцій `describe`, `test` і `expect`?
3. Назвіть три матчери Vitest і поясніть, для чого вони використовуються.
4. Чим відрізняються запити `getByText`, `queryByText` і `findByText`?
5. Поясніть піраміду тестування. Чому модульних тестів має бути більше, ніж E2E?
6. Навіщо використовують заглушки (mocks)? Наведіть приклад, коли тест без заглушки стає ненадійним.
7. Чому React Testing Library рекомендує шукати елементи за роллю, а не за CSS-класом? Як це пов'язано з доступністю?
8. Які поля має містити якісний звіт про дефект?

:::tip[Завдання третього рівня (за бажанням)]
1. За підходом TDD спочатку напишіть тести для `pluralize(n, ['задача', 'задачі', 'задач'])` (1, 2, 5, 11, 21, 112), а потім реалізуйте функцію.
2. Встановіть Playwright, напишіть E2E-тест «відкрити сайт → заповнити форму зворотного зв'язку → перевірити повідомлення про успіх» і запустіть його в трьох браузерних рушіях.
:::

## Рекомендована література

1. [React Documentation](https://uk.react.dev/) [Електронний ресурс].
2. [MDN Web Docs](https://developer.mozilla.org/uk/) [Електронний ресурс].
3. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
4. [Сучасний підручник з JavaScript](https://uk.javascript.info/) [Електронний ресурс].
