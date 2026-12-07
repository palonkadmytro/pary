---
title: "Тестування Next.js (Jest, Playwright)"
description: "Студент налаштовує Jest і React Testing Library для модульних тестів функцій і компонентів, пише E2E-сценарій форми реєстрації на Playwright і аналізує покриття коду та звіти."
type: self
topic: 16
---

## Мета роботи

- **Освітня (навчальна):** сформувати вміння налаштовувати модульне тестування компонентів Next.js за допомогою Jest і React Testing Library та наскрізне (E2E) тестування за допомогою Playwright.
- **Дослідна (розвиваюча):** розвивати аналітичне мислення через проєктування тестових сценаріїв, пошук граничних випадків та інтерпретацію звітів про покриття коду.
- **Виховна (патріотична):** виховувати сумлінність, відповідальність за якість власного програмного продукту та культуру командної роботи, притаманну провідним українським IT-компаніям.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub із налаштованими тестами, скриншоти успішного виконання `npm test`, звіту про покриття та HTML-звіту Playwright; опис стратегії тестування в `README.md`.
:::

## Короткі теоретичні відомості

### Рівні тестування

```text
        ▲  E2E (Playwright)         — мало, повільні, перевіряють увесь застосунок
       ▲▲▲  Інтеграційні            — взаємодія кількох модулів
    ▲▲▲▲▲▲▲  Модульні (Jest + RTL)  — багато, швидкі, окремі функції й компоненти
```

Співвідношення тестів часто описують **«пірамідою тестування»**: багато швидких модульних тестів і небагато повільних E2E.

### Jest і React Testing Library

**Jest** надає `describe`, `test` (`it`), `expect`, мок-функції `jest.fn()` та `jest.mock()`. Середовище **jsdom** емулює DOM браузера, що дає змогу рендерити React-компоненти.

**React Testing Library** (RTL) рендерить компонент функцією `render` і шукає елементи через `screen` (`getByRole`, `getByLabelText`, `getByText`). `@testing-library/jest-dom` додає матчери `toBeInTheDocument()`, `toBeDisabled()`. Дії користувача моделює `@testing-library/user-event`.

```ts title="jest.config.ts"
import type { Config } from 'jest';
import nextJest from 'next/jest.js';

const createJestConfig = nextJest({ dir: './' });

const config: Config = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  moduleNameMapper: { '^@/(.*)$': '<rootDir>/src/$1' },
};

export default createJestConfig(config);
```

```ts title="jest.setup.ts"
import '@testing-library/jest-dom';
```

### Playwright

Керує браузерами Chromium, Firefox і WebKit. Тест отримує об'єкт `page`: навігація (`page.goto`), локатори (`page.getByRole`), перевірки (`await expect(locator).toBeVisible()`). Перевірки Playwright **автоматично очікують**, поки умова виконається.

| Команда | Призначення |
|---|---|
| `npx playwright test --ui` | інтерактивний перегляд кроків тесту |
| `npx playwright codegen` | запис дій користувача у вигляді коду |
| `npx playwright show-report` | відкрити HTML-звіт |

**Покриття коду** (code coverage) показує частку рядків, гілок і функцій, які виконалися під час тестів. Це допоміжна метрика, а не гарантія відсутності помилок.

## Завдання

### Завдання 1. Налаштування Jest у проєкті Next.js

1. Встановіть пакети:

   ```bash
   npm i -D jest jest-environment-jsdom @testing-library/react @testing-library/jest-dom \
     @testing-library/user-event ts-node @types/jest
   ```

2. Створіть `jest.config.ts` і `jest.setup.ts` (див. теорію).
3. Додайте скрипти в `package.json`:

   ```json
   "scripts": {
     "test": "jest",
     "test:watch": "jest --watch"
   }
   ```

4. Напишіть перший тест, що перевіряє рендер заголовка головної сторінки (клієнтського компонента).

### Завдання 2. Модульні тести функцій і компонентів

1. Створіть утиліти в `src/lib/`:
   - `formatPrice(amount: number): string` — сума у гривнях (`Intl.NumberFormat('uk-UA', { style: 'currency', currency: 'UAH' })`);
   - `validatePhone(phone: string): boolean` — українські номери формату `+380XXXXXXXXX`.
2. Напишіть щонайменше **по 4 тести** для кожної функції, включно з граничними випадками.
3. Створіть клієнтський компонент `Counter` (кнопки «+», «−», мінімальне значення 0) і протестуйте його поведінку за допомогою `user-event`.

```ts title="src/lib/validatePhone.test.ts"
import { validatePhone } from './validatePhone';

describe('validatePhone', () => {
  test.each([
    ['+380671234567', true],
    ['380671234567', false],   // без +
    ['+38067123456', false],   // закороткий
    ['+38067abc4567', false],  // літери
  ])('%s → %s', (input, expected) => {
    expect(validatePhone(input)).toBe(expected);
  });
});
```

```tsx title="src/components/Counter.test.tsx"
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Counter from '@/components/Counter';

test('збільшує значення після кліку', async () => {
  const user = userEvent.setup();
  render(<Counter />);
  await user.click(screen.getByRole('button', { name: '+' }));
  expect(screen.getByText('Значення: 1')).toBeInTheDocument();
});

test('не опускається нижче 0', async () => {
  const user = userEvent.setup();
  render(<Counter />);
  await user.click(screen.getByRole('button', { name: '−' }));
  expect(screen.getByText('Значення: 0')).toBeInTheDocument();
});
```

### Завдання 3. E2E-тестування з Playwright

1. Ініціалізуйте Playwright: `npm init playwright@latest`.
2. Налаштуйте `webServer` у `playwright.config.ts`:

   ```ts title="playwright.config.ts (фрагмент)"
   export default defineConfig({
     use: { baseURL: 'http://localhost:3000', trace: 'on-first-retry' },
     projects: [
       { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
       { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
     ],
     webServer: {
       command: 'npm run build && npm run start',
       url: 'http://localhost:3000',
       reuseExistingServer: !process.env.CI,
     },
   });
   ```

3. Напишіть E2E-сценарій для форми реєстрації: відкриття сторінки, відправлення **некоректних** даних із перевіркою повідомлень про помилки та відправлення **коректних** даних із перевіркою повідомлення про успіх. Тест має проходити в Chromium і Firefox.

```ts title="e2e/register.spec.ts"
import { test, expect } from '@playwright/test';

test('показує помилки для некоректних даних', async ({ page }) => {
  await page.goto('/register');
  await page.getByLabel('Email').fill('не-email');
  await page.getByRole('button', { name: 'Зареєструватися' }).click();
  await expect(page.getByText('Некоректний email')).toBeVisible();
});

test('успішна реєстрація', async ({ page }) => {
  await page.goto('/register');
  await page.getByLabel("Ім'я").fill('Олена');
  await page.getByLabel('Email').fill('olena@example.com');
  await page.getByRole('button', { name: 'Зареєструватися' }).click();
  await expect(page.getByText('Реєстрацію виконано')).toBeVisible();
});
```

### Завдання 4. Аналіз покриття та звітів

1. Запустіть `npx jest --coverage`, проаналізуйте таблицю покриття та допишіть тести так, щоб покриття файлів у `lib/` становило **не менше 80 %** за рядками.
2. Запустіть Playwright у режимі `--ui`, перегляньте трасу (trace) одного з тестів.
3. У README опишіть, які частини застосунку покрито модульними тестами, а які — E2E, і обґрунтуйте такий розподіл.

```text
-------------------|---------|----------|---------|---------|
File               | % Stmts | % Branch | % Funcs | % Lines |
-------------------|---------|----------|---------|---------|
 lib/formatPrice.ts|     100 |      100 |     100 |     100 |
 lib/validatePhone |     100 |      100 |     100 |     100 |
-------------------|---------|----------|---------|---------|
```

:::tip[Завдання підвищеної складності]
Розробіть набір E2E-тестів для сторінки каталогу товарів українського інтернет-магазину: фільтрація, пошук, додавання до кошика, перевірка суми у гривнях.
:::

## Методичні рекомендації

- Опрацюйте розділ «Testing» документації Next.js (підрозділи Jest та Playwright), документацію React Testing Library щодо `getByRole`, `getByLabelText`, а також «Writing tests» документації Playwright.
- Використайте проєкт із попередньої самостійної роботи (форма реєстрації) або створіть новий. Конфігурацію Jest створюйте через `nextJest` з `next/jest` — вона автоматично враховує налаштування Next.js.
- Пишіть тести за схемою **AAA** (Arrange — Act — Assert). Шукайте елементи так, як їх бачить користувач: за роллю, підписом, текстом, а не за класами CSS.
- Асинхронні серверні компоненти Jest наразі не підтримує, тому модульно тестуйте клієнтські компоненти та чисті функції, а сторінки цілком — через Playwright.
- Перед E2E-тестами виконуйте `npm run build`, щоб перевіряти продакшн-збірку. Не прагніть 100 % покриття: важливіше покрити критичну бізнес-логіку та граничні випадки.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Jest і Playwright налаштовано, по 4+ тести утиліт із граничними випадками, тести `Counter` через user-event, E2E-сценарій у двох браузерах, покриття `lib/` ≥ 80 %, обґрунтована стратегія; для 12 балів — E2E каталогу |
| 7–9 | Достатній | Усі завдання виконано, але бракує граничних випадків, одного з браузерів чи опису стратегії |
| 4–6 | Середній | Налаштовано лише Jest або лише Playwright |
| 1–3 | Початковий | Тести не запускаються |

## Контрольні питання

1. Чим модульний тест відрізняється від E2E-тесту?
2. Яка функція допомагає створити конфігурацію Jest для Next.js?
3. Для чого використовується середовище jsdom?
4. Яка команда записує дії користувача у вигляді коду Playwright?
5. Чому в React Testing Library рекомендують шукати елементи за роллю чи підписом, а не за класами CSS?
6. Чому асинхронні серверні компоненти доцільніше тестувати через Playwright?
7. Чи означає 100 % покриття коду відсутність помилок? Обґрунтуйте.

## Рекомендована література

1. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
2. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
3. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
4. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
