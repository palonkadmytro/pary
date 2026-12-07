---
title: "CI/CD для фронтенд-проєктів"
description: "Студент створює конвеєр GitHub Actions з лінтингом, тестами Jest і Playwright та збиранням на кількох версіях Node.js, налаштовує автоматичне розгортання і захист гілки main."
type: self
topic: 18
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про принципи безперервної інтеграції та доставки (CI/CD) і вміння створювати конвеєри GitHub Actions для перевірки, тестування та розгортання фронтенд-проєкту.
- **Дослідна (розвиваюча):** розвивати навички автоматизації рутинних процесів, аналізу журналів виконання та пошуку причин помилок у конвеєрі.
- **Виховна (патріотична):** виховувати культуру командної розробки, дисципліну та відповідальність за стабільність спільного коду.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з файлами workflow, посилання на розгорнутий застосунок, скриншоти вкладки Actions (успішний і неуспішний запуски) та заблокованого pull request.
:::

## Короткі теоретичні відомості

**Безперервна інтеграція** (Continuous Integration, CI) — практика частого злиття змін у спільну гілку з автоматичною перевіркою кожної зміни: збиранням, статичним аналізом і тестуванням. **Безперервна доставка** (Continuous Delivery) і **розгортання** (Continuous Deployment) передбачають автоматичну підготовку та публікацію застосунку після успішних перевірок.

```text
push / PR ─► CI: install → lint → test → build ─► e2e ─► CD: deploy (лише main)
                         ✗ будь-який крок упав → злиття заблоковано
```

### GitHub Actions

Робочий процес (**workflow**) описується YAML-файлом у каталозі `.github/workflows` і запускається подіями (`on: push`, `pull_request`, `workflow_dispatch`, `schedule`).

| Поняття | Призначення |
|---|---|
| `jobs` | завдання, що виконуються на віртуальних машинах (`runs-on: ubuntu-latest`) |
| `steps` | кроки завдання: `run` (команда оболонки) або `uses` (готова дія) |
| `strategy.matrix` | перевірка на кількох версіях Node.js |
| `needs` | залежність одного завдання від іншого |
| `actions/upload-artifact` | збереження звітів і результатів збирання |
| `${{ secrets.NAME }}` | підстановка секрету |

Дії `actions/checkout` отримують код, `actions/setup-node` встановлює Node.js; параметр `cache: npm` прискорює повторні запуски.

**Правила захисту гілок** (branch protection rules) дозволяють вимагати успішного проходження перевірок CI та рев'ю перед злиттям pull request.

```yaml title=".github/workflows/ci.yml"
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --ci
      - run: npm run build
```

:::note[Версії]
Нові мажорні версії дій (`actions/checkout@v5`, `actions/setup-node@v5`) працюють так само — можна використовувати їх. У Next.js 16 команду `next lint` вилучено: скрипт `lint` у `package.json` має викликати ESLint напряму (`"lint": "eslint ."`).
:::

## Завдання

### Завдання 1. Конвеєр безперервної інтеграції

1. Переконайтеся, що локально без помилок виконуються `npm run lint`, `npm test` і `npm run build`.
2. Створіть `.github/workflows/ci.yml`, що запускається на `push` у `main` та на кожен `pull_request` і виконує: `npm ci`, лінтинг, модульні тести Jest, збірку на **Node.js 20 і 22** (matrix).
3. Додайте окреме завдання `e2e` (`needs: build`), яке запускає тести Playwright і зберігає HTML-звіт як артефакт.
4. Додайте бейдж статусу workflow у `README.md`.

```yaml
  e2e:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
```

```md title="README.md"
![CI](https://github.com/<користувач>/<репозиторій>/actions/workflows/ci.yml/badge.svg)
```

### Завдання 2. Автоматичне розгортання та захист гілки

1. Налаштуйте автоматичне розгортання після успішного CI у `main` одним зі способів:
   - **Vercel** — інтеграція з GitHub: preview-розгортання для кожного pull request і продакшн для `main`;
   - **GitHub Pages** — статичний експорт (`output: 'export'` у `next.config.ts`) і дії `actions/upload-pages-artifact` та `actions/deploy-pages`.
2. Увімкніть для `main` правило захисту (**Settings → Branches** або **Rules → Rulesets**) з обов'язковим проходженням перевірок `build` і `e2e`.
3. Створіть pull request із навмисною помилкою в тесті, зафіксуйте **блокування злиття**, виправте помилку та виконайте злиття.

```yaml title=".github/workflows/deploy.yml (GitHub Pages)"
name: Deploy
on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci && npm run build      # next.config.ts: output: 'export'
      - uses: actions/upload-pages-artifact@v3
        with: { path: out }
      - id: deployment
        uses: actions/deploy-pages@v4
```

:::caution[Секрети]
Токени й ключі (наприклад, `VERCEL_TOKEN`) зберігайте лише в **Settings → Secrets and variables → Actions** і підставляйте через `${{ secrets.NAME }}`. Ніколи не записуйте їх у код чи YAML-файли.
:::

:::tip[Завдання підвищеної складності]
Доповніть конвеєр автоматичною перевіркою продуктивності сторінки (наприклад, Lighthouse CI) з порогом оцінки не менше 90 балів і опишіть, як команда має реагувати на падіння показника.
:::

## Методичні рекомендації

- Опрацюйте документацію GitHub Actions («Understanding GitHub Actions», «Workflow syntax»), розділ про гілки в книзі Pro Git та розділ «Deploying» документації Next.js.
- Використайте проєкт Next.js з попередніх робіт, у якому вже налаштовано тести. Якщо команди не проходять локально, конвеєр також завершиться з помилкою.
- Встановлюйте залежності командою `npm ci`, а не `npm install`: вона суворо дотримується `package-lock.json` і гарантує відтворюваність. Для E2E додайте окреме завдання та встановлення браузерів `npx playwright install --with-deps`.
- Для розгортання можна використати Vercel або GitHub Pages для статичного експорту. Секрети — лише в налаштуваннях репозиторію.
- Для перевірки налаштуйте захист гілки `main` і створіть pull request з навмисно зламаним тестом — переконайтеся, що злиття заблоковано.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Workflow з matrix, лінтингом, тестами, збиранням і окремим e2e з артефактом, бейдж, автоматичне розгортання, захист гілки підтверджено заблокованим PR; для 12 балів — Lighthouse CI з порогом |
| 7–9 | Достатній | CI і розгортання працюють, але немає e2e-завдання, бейджа чи демонстрації блокування |
| 4–6 | Середній | Налаштовано лише базовий CI без розгортання |
| 1–3 | Початковий | Workflow не запускається або завершується з помилкою |

## Контрольні питання

1. Розшифруйте абревіатури CI і CD.
2. У якому каталозі зберігаються файли workflow GitHub Actions?
3. Чим команда `npm ci` відрізняється від `npm install`?
4. Як у workflow отримати значення секрету?
5. Поясніть призначення стратегії `matrix` та ключа `needs`.
6. Чому секрети не можна зберігати у файлах репозиторію, навіть приватного?
7. Які переваги дають preview-розгортання для кожного pull request?

## Рекомендована література

1. Pro Git (українською) [Електронний ресурс]. – Режим доступу: https://git-scm.com/book/uk/v2.
2. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
3. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
