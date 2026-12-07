---
title: "Збірка застосунків (Webpack, Vite, esbuild)"
description: "Студент збирає один і той самий застосунок «Конвертер валют» за допомогою Webpack, Vite та esbuild і порівнює інструменти за часом збирання та розміром результату."
type: self
topic: 17
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про призначення та принципи роботи збирачів модулів і вміння налаштовувати збірку фронтенд-проєкту за допомогою Webpack, Vite та esbuild.
- **Дослідна (розвиваюча):** розвивати дослідницькі навички шляхом порівняльного аналізу швидкодії та розміру результатів збірки різними інструментами.
- **Виховна (патріотична):** виховувати прагнення до ефективного використання ресурсів та повагу до праці розробників відкритого програмного забезпечення, зокрема українських контриб'юторів.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з трьома каталогами (`webpack`, `vite`, `esbuild`), порівняльна таблиця та висновки в `README.md`, скриншоти результатів збирання та візуалізації бандла.
:::

## Короткі теоретичні відомості

**Збирач модулів** (bundler) аналізує граф залежностей проєкту, починаючи з точки входу, та об'єднує модулі JavaScript, стилі й інші ресурси в оптимізовані файли для браузера. Під час збирання виконуються:

- **транспіляція** (TypeScript, JSX);
- **мініфікація**;
- **tree shaking** — видалення невикористаного коду (ефективний для ES-модулів зі статичними `import`/`export`);
- **code splitting** — розбиття коду на частини, що завантажуються за потреби.

### Webpack

Один із найпоширеніших збирачів. Основні поняття:

| Поняття | Призначення |
|---|---|
| `entry` | точка входу |
| `output` | каталог і шаблон імен вихідних файлів |
| `loaders` | перетворення не-JS файлів (CSS, зображення) |
| `plugins` | розширення процесу збирання |
| `mode` | `development` або `production` |

```js title="webpack.config.js"
const path = require('node:path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = (env, argv) => ({
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    clean: true,
  },
  module: {
    rules: [
      { test: /\.css$/i, use: ['style-loader', 'css-loader'] },
      { test: /\.(png|svg|jpg)$/i, type: 'asset/resource' },
    ],
  },
  plugins: [new HtmlWebpackPlugin({ template: './src/index.html' })],
  devtool: argv.mode === 'production' ? 'source-map' : 'eval-source-map',
});
```

`[contenthash]` змінюється лише при зміні вмісту файлу — це дозволяє браузеру довго кешувати незмінні файли.

### Vite

У режимі розробки віддає браузеру вихідні файли як **нативні ES-модулі** та виконує попереднє збирання залежностей за допомогою esbuild. Це забезпечує майже миттєвий запуск і швидке гаряче оновлення модулів (**HMR**). Для продакшн-збірки Vite використовує **Rollup** (у новіших версіях — Rolldown, сумісний з Rollup).

### esbuild

Надшвидкий збирач, написаний мовою **Go**. Підтримує TypeScript і JSX «з коробки», має простий CLI та JavaScript API, але менше можливостей для тонкого налаштування, ніж Webpack. Часто використовується як внутрішній компонент інших інструментів (Vite, Angular CLI).

### Збирання в Next.js

Next.js має власну систему збирання: у версії 15 для режиму розробки доступний **Turbopack** (`next dev --turbopack`), а продакшн-збірка за замовчуванням використовує Webpack. У Next.js 16 Turbopack став типовим і для `next dev`, і для `next build`.

Для аналізу результатів використовують **source maps** і візуалізатори бандлів: `webpack-bundle-analyzer`, `rollup-plugin-visualizer`.

## Завдання

### Завдання 1. Налаштування Webpack вручну

1. Створіть проєкт «Конвертер валют» (гривня, долар, євро):

   ```text
   webpack/
   ├── src/
   │   ├── index.html
   │   ├── index.js       ← точка входу, імпортує ui та стилі
   │   ├── converter.js   ← convert(amount, from, to)
   │   ├── ui.js          ← робота з DOM
   │   ├── style.css
   │   └── logo.svg
   ├── webpack.config.js
   └── package.json
   ```

2. Встановіть пакети:

   ```bash
   npm i -D webpack webpack-cli webpack-dev-server html-webpack-plugin css-loader style-loader
   ```

3. Напишіть `webpack.config.js` (див. теорію) і додайте скрипти:

   ```json
   "scripts": {
     "dev": "webpack serve --mode development --open",
     "build": "webpack --mode production"
   }
   ```

4. Порівняйте розмір файлів у режимах `development` і `production`.

### Завдання 2. Проєкт на Vite

1. Перенесіть той самий застосунок у проєкт Vite: `npm create vite@latest vite -- --template vanilla` (або `vanilla-ts`).
2. Налаштуйте у `vite.config.js` псевдонім `@` для каталогу `src` та порт 5173.
3. Додайте змінну середовища `VITE_API_URL` у файл `.env` і використайте її через `import.meta.env`.
4. Виконайте `npm run build` та `npm run preview`.

```js title="vite.config.js"
import { defineConfig } from 'vite';
import { fileURLToPath, URL } from 'node:url';

export default defineConfig({
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
  server: { port: 5173 },
  build: { sourcemap: true },
});
```

```js title="src/api.js"
const API_URL = import.meta.env.VITE_API_URL; // з файлу .env
export const getRates = () => fetch(`${API_URL}/rates`).then(r => r.json());
```

### Завдання 3. Збірка бібліотеки за допомогою esbuild

1. Виділіть модуль `converter` у бібліотеку на TypeScript (`src/index.ts`).
2. Напишіть скрипт `build.mjs`, що створює дві версії — **ESM** (`dist/index.mjs`) і **CommonJS** (`dist/index.cjs`) — з мініфікацією та source maps.
3. Додайте режим спостереження (watch) через `context()`.

```js title="build.mjs"
import * as esbuild from 'esbuild';

const common = { entryPoints: ['src/index.ts'], bundle: true, minify: true, sourcemap: true };

await esbuild.build({ ...common, format: 'esm', outfile: 'dist/index.mjs' });
await esbuild.build({ ...common, format: 'cjs', platform: 'node', outfile: 'dist/index.cjs' });
console.log('Збірку завершено');

if (process.argv.includes('--watch')) {
  const ctx = await esbuild.context({ ...common, format: 'esm', outfile: 'dist/index.mjs' });
  await ctx.watch();
  console.log('Спостереження за змінами…');
}
```

### Завдання 4. Порівняльний аналіз збирачів

1. Виміряйте для кожного інструменту:
   - час холодного запуску сервера розробки (де застосовно);
   - час продакшн-збірки (`time npm run build` або `Measure-Command { npm run build }` у PowerShell);
   - сумарний розмір вихідних файлів.
2. Підключіть візуалізатор бандла (`webpack-bundle-analyzer` або `rollup-plugin-visualizer`).
3. Оформіть таблицю та письмові висновки (до 1 сторінки): який інструмент і для яких задач доцільно обирати.

| Показник | Webpack | Vite | esbuild |
|---|---|---|---|
| Холодний старт dev-сервера, с | | | — |
| Час продакшн-збірки, с | | | |
| Розмір `dist`, КБ | | | |
| Складність конфігурації | | | |
| HMR | | | — |

:::tip[Завдання підвищеної складності]
Налаштуйте розбиття коду (code splitting) з динамічним імпортом у проєкті Vite так, щоб модуль із графіками курсів валют завантажувався лише під час переходу на відповідну вкладку; продемонструйте результат у вкладці Network.
:::

## Методичні рекомендації

- Опрацюйте розділи «Concepts» документації Webpack, «Guide» документації Vite та «Getting started» документації esbuild, а також розділ про модулі ES у MDN Web Docs.
- Для завдань 1–3 використовуйте **однаковий вихідний код**: невеликий застосунок із кількома модулями JS, файлом CSS і зображенням. Це дозволить коректно порівняти результати.
- У завданні 1 налаштуйте Webpack **без шаблонних генераторів**: самостійно опишіть `entry`, `output`, `module.rules` та `plugins`. Розберіться, для чого потрібні `css-loader`, `style-loader` та `html-webpack-plugin`.
- У завданні 2 зверніть увагу на різницю між режимом розробки (нативні ES-модулі, без збирання) та продакшн-збіркою (Rollup). Змінні середовища, доступні в клієнтському коді, мають префікс `VITE_`.
- У завданні 3 використовуйте JavaScript API esbuild. Для заміру часу користуйтеся `time` (macOS/Linux) або `Measure-Command` (PowerShell); вимірюйте кілька разів.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Три робочі збірки з однаковим кодом, Webpack налаштовано вручну, Vite з alias і env, esbuild з ESM/CJS і watch, коректні вимірювання, візуалізація бандла, обґрунтовані висновки; для 12 балів — code splitting у Vite |
| 7–9 | Достатній | Усі збірки працюють, але вимірювання чи висновки неповні |
| 4–6 | Середній | Налаштовано 1–2 інструменти без порівняльного аналізу |
| 1–3 | Початковий | Збірки не працюють, звіт відсутній |

## Контрольні питання

1. Що таке точка входу (`entry`) у Webpack?
2. Для чого потрібні loaders у Webpack?
3. Який збирач Vite використовує для продакшн-збірки?
4. Якою мовою програмування написано esbuild?
5. Поясніть, чому сервер розробки Vite запускається швидше, ніж webpack-dev-server.
6. Що таке tree shaking і за яких умов він працює ефективно?
7. Для чого в іменах вихідних файлів використовують `[contenthash]`?

## Рекомендована література

1. Босько В. В., Константинова Л. В., Марченко К. М., Улічев О. С. Web-програмування. Частина 1 (frontend): навчальний посібник. Кропивницький: ЦНТУ, 2022. 208 с.
2. MDN Web Docs [Електронний ресурс]. – Режим доступу: https://developer.mozilla.org/uk/.
3. Сучасний підручник з JavaScript [Електронний ресурс]. – Режим доступу: https://uk.javascript.info/.
4. TypeScript Documentation [Електронний ресурс]. – Режим доступу: https://www.typescriptlang.org/docs/.
