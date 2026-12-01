---
title: "Налаштування середовища Angular, створення першого застосунку"
description: "Встановлюємо Angular CLI, створюємо проєкт «TaskFlow» командою ng new, розбираємо структуру проєкту і конфігураційні файли, генеруємо компоненти Header, TaskCard і TaskList, описуємо інтерфейс Task і виводимо статичний список завдань. Знайомимося з Angular DevTools."
type: practice
pair: 2
topic: 99
---

## Мета роботи

- Встановити Angular CLI і перевірити середовище розробки.
- Створити проєкт `taskflow` командою `ng new` (SCSS, без SSR) і запустити dev-сервер.
- Розібратися в структурі Angular-проєкту: `angular.json`, `tsconfig.*.json`, `main.ts`, `app.config.ts`, кореневий компонент `App`.
- Навчитися генерувати компоненти командою `ng generate component`.
- Описати модель даних — інтерфейс `Task` — і підготувати статичні дані у форматі DummyJSON.
- Створити компоненти `Header`, `TaskCard`, `TaskList` і вивести список завдань.
- Переглянути дерево компонентів у Angular DevTools.

## Що потрібно

| Програма | Призначення | Де взяти |
|---|---|---|
| **Node.js LTS** (актуальна LTS-версія) | Виконання npm і Angular CLI | [nodejs.org](https://nodejs.org) |
| **Angular CLI** | Створення, запуск, збирання і генерація коду | `npm install -g @angular/cli` |
| **VS Code** | Редактор коду | [code.visualstudio.com](https://code.visualstudio.com) |
| **Git** | Контроль версій | [git-scm.com](https://git-scm.com) |
| **Angular DevTools** | Розширення браузера для налагодження Angular | Chrome Web Store / Firefox Add-ons |
| Сучасний браузер | Chrome, Edge або Firefox | — |

:::tip[Корисні розширення VS Code]
- **Angular Language Service** (офіційне) — автодоповнення і перевірка помилок **у шаблонах**: підказує поля компонента, підсвічує невідомі елементи, дозволяє переходити від шаблону до коду (F12). Без нього HTML-шаблони Angular для редактора — просто HTML.
- **Prettier** — автоформатування коду.
- **EditorConfig for VS Code** — враховує налаштування з файла `.editorconfig`, який створює Angular CLI.
:::

## Короткі теоретичні відомості

**Angular CLI** (Command Line Interface) — офіційний інструмент командного рядка, через який виконується майже вся робота з проєктом. Команда — `ng`.

| Команда | Скорочення | Призначення |
|---|---|---|
| `ng new <назва>` | — | Створити новий проєкт |
| `ng serve` | — | Запустити dev-сервер з автоматичним перезбиранням (`http://localhost:4200`) |
| `ng generate <тип> <назва>` | `ng g` | Згенерувати компонент, сервіс, пайп, директиву, інтерфейс тощо |
| `ng build` | — | Production-збірка в папку `dist/` |
| `ng test` | — | Запустити unit-тести |
| `ng update` | — | Оновити Angular і виконати міграції коду |
| `ng add <пакет>` | — | Встановити бібліотеку і автоматично налаштувати її (наприклад, Angular Material) |
| `ng version` | `ng v` | Показати версії Angular, CLI, Node.js |

Під капотом CLI для збирання використовує **esbuild** (компіляція TypeScript і бандлінг), а dev-сервер побудовано на **Vite** — тому старт і перезбирання дуже швидкі. Сам Vite ви не налаштовуєте: уся конфігурація проєкту зосереджена у файлі `angular.json`.

Шаблони Angular компілюються **заздалегідь** (AOT, Ahead-of-Time compilation): компілятор Angular перетворює HTML-шаблони на інструкції JavaScript ще під час збирання. Тому помилки в шаблоні (невідомий елемент, неіснуюче поле) ви бачите в терміналі, а не лише в браузері.

```text
src/**/*.ts + *.html + *.scss
        │
        ▼
Компілятор Angular (AOT) ──► TypeScript → JavaScript ──► esbuild (бандли)
        │                                                     │
   помилки шаблонів                              ng serve: Vite dev-server :4200
   і типів у терміналі                           ng build: dist/taskflow/browser/
```

## Хід роботи

### Крок 1. Перевірка інструментів і встановлення CLI

Відкрийте термінал і перевірте версії:

```bash
node -v
npm -v
git --version
```

Сучасний Angular підтримує лише **актуальні LTS-версії Node.js** (парні: 20, 22, 24…). Якщо версія застаріла, CLI відмовиться працювати з повідомленням `Node.js version ... is not supported`. Тоді встановіть актуальну LTS.

Встановіть Angular CLI **глобально** — щоб команда `ng` була доступна в будь-якій папці:

```bash
npm install -g @angular/cli
```

Перевірте встановлення:

```bash
ng version
```

```text
Angular CLI       : 21.x.x
Node.js           : 22.x.x
Package Manager   : npm 10.x.x
Operating System  : win32 x64
...
```

:::caution[Типові проблеми встановлення]
- **Windows, PowerShell: `ng : File ... cannot be loaded because running scripts is disabled`.** Виконайте в PowerShell `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` або використовуйте термінал **Command Prompt** / **Git Bash**.
- **macOS/Linux: `EACCES: permission denied`.** Не використовуйте `sudo npm install -g`. Краще встановити Node.js через менеджер версій (nvm, fnm) — тоді глобальні пакети ставляться у вашу домашню папку.
- **У комп'ютерному класі немає прав на глобальне встановлення.** Можна обійтися без нього: `npx @angular/cli@latest new taskflow`, а далі в папці проєкту — `npx ng serve` (локальний CLI уже буде в `node_modules`).
:::

Під час першого запуску CLI може запитати, чи дозволяєте ви збирати анонімну статистику використання (`Would you like to share pseudonymous usage data...`). Відповідь не впливає на роботу; можна відповісти `N`.

### Крок 2. Створення проєкту

Перейдіть у папку з навчальними проєктами і виконайте:

```bash
ng new taskflow --style=scss --ssr=false
```

- `taskflow` — назва проєкту і папки;
- `--style=scss` — стилі компонентів у форматі **SCSS** (препроцесор Sass з синтаксисом, сумісним із CSS);
- `--ssr=false` — без серверного рендерингу (SSR): ми робимо звичайний клієнтський SPA.

Залежно від версії CLI може поставити ще кілька запитань. Рекомендовані відповіді:

| Запитання | Відповідь |
|---|---|
| `Which stylesheet system would you like to use?` (якщо не передали `--style`) | **SCSS** |
| `Do you want to enable Server-Side Rendering (SSR) and Static Site Generation?` | **No** |
| `Do you want to create a 'zoneless' application without zone.js?` (Angular 20) | **Yes** |
| `Which AI tools do you want to configure with Angular best practices?` | **None** (або на ваш розсуд) |

CLI створить файли, встановить залежності (`npm install`) і **ініціалізує Git-репозиторій** з першим комітом. Це займе хвилину-дві.

Запустіть dev-сервер:

```bash
cd taskflow
ng serve -o
```

Прапорець `-o` (`--open`) відкриє браузер автоматично. У терміналі ви побачите:

```text
Initial chunk files | Names         |  Raw size
main.js             | main          |  xx.xx kB |
styles.css          | styles        |  xx bytes |

                    | Initial total |  xx.xx kB

Application bundle generation complete. [1.234 seconds]

Watch mode enabled. Watching for file changes...
  ➜  Local:   http://localhost:4200/
  ➜  press h + enter to show help
```

На сторінці `http://localhost:4200` з'явиться стартовий екран Angular з написом «Hello, taskflow» і посиланнями на документацію. Відкрийте проєкт у VS Code (`code .`).

:::note[Порт зайнятий]
Якщо порт 4200 уже використовує інший процес (наприклад, незакритий сервер з минулої пари), CLI запропонує інший порт. Можна вказати його явно: `ng serve --port 4300`.
:::

### Крок 3. Структура проєкту

```text
taskflow/
├── .vscode/                 # рекомендовані розширення і налаштування запуску для VS Code
├── node_modules/            # встановлені пакети (не редагуємо, не комітимо)
├── public/
│   └── favicon.ico          # статичні файли, копіюються в збірку «як є»
├── src/
│   ├── app/
│   │   ├── app.config.ts    # конфігурація застосунку: провайдери (router, http...)
│   │   ├── app.html         # шаблон кореневого компонента
│   │   ├── app.routes.ts    # маршрути (поки порожній масив)
│   │   ├── app.scss         # стилі кореневого компонента
│   │   ├── app.spec.ts      # unit-тест кореневого компонента
│   │   └── app.ts           # клас кореневого компонента App
│   ├── index.html           # єдиний HTML-документ SPA
│   ├── main.ts              # точка входу: bootstrapApplication
│   └── styles.scss          # глобальні стилі
├── .editorconfig            # відступи, кодування, кінці рядків
├── .gitignore
├── angular.json             # конфігурація робочого простору й збирання
├── package.json
├── package-lock.json
├── README.md
├── tsconfig.json            # базові налаштування TypeScript
├── tsconfig.app.json        # налаштування для коду застосунку
└── tsconfig.spec.json       # налаштування для тестів
```

:::note[Назви файлів у старих версіях]
У проєктах на Angular 19 і раніше ви побачите `app.component.ts`, `app.component.html` і клас `AppComponent`. З версії 20 стиль-гайд прибрав суфікси `.component` / `Component` з нових файлів — тепер це `app.ts` і клас `App`. Логіка однакова.
:::

Розгляньмо ключові файли.

```html title="src/index.html"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Taskflow</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

- `<app-root>` — місце, куди Angular виведе кореневий компонент (його `selector` — `app-root`);
- `<base href="/">` — базова адреса для маршрутизатора (знадобиться на практичній 10);
- тегів `<script>` немає: CLI сам додасть зібрані файли під час збирання.

```ts title="src/main.ts"
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

```ts title="src/app/app.config.ts"
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';

import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes)
  ]
};
```

Залежно від версії тут може бути ще рядок `provideZonelessChangeDetection()` — він вмикає режим без Zone.js. Залиште його, якщо він є.

```ts title="src/app/app.ts"
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.scss'
})
export class App {
  protected readonly title = signal('taskflow');
}
```

Це саме та анатомія компонента, яку ми розбирали на лекції: декоратор `@Component` з селектором, імпортами, шаблоном і стилями та клас зі станом-сигналом `title`.

### Крок 4. Конфігураційні файли і npm-скрипти

```json title="package.json (фрагмент)"
{
  "name": "taskflow",
  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  },
  "dependencies": {
    "@angular/common": "^21.x.x",
    "@angular/compiler": "^21.x.x",
    "@angular/core": "^21.x.x",
    "@angular/forms": "^21.x.x",
    "@angular/platform-browser": "^21.x.x",
    "@angular/router": "^21.x.x",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  },
  "devDependencies": {
    "@angular/build": "^21.x.x",
    "@angular/cli": "^21.x.x",
    "@angular/compiler-cli": "^21.x.x",
    "typescript": "~5.x.x",
    "vitest": "..."
  }
}
```

- Angular складається з кількох пакетів `@angular/*` — **версії всіх мають збігатися**. Тому їх оновлюють разом через `ng update`, а не по одному через `npm install`.
- `rxjs` — бібліотека реактивного програмування; на ній побудовані `HttpClient` і маршрутизатор.
- `npm start` і `ng serve` — те саме. CLI, встановлений у проєкт (`devDependencies`), гарантує, що всі розробники команди використовують однакову версію.

```json title="angular.json (фрагмент)"
{
  "projects": {
    "taskflow": {
      "projectType": "application",
      "schematics": {
        "@schematics/angular:component": { "style": "scss" }
      },
      "prefix": "app",
      "sourceRoot": "src",
      "architect": {
        "build": {
          "builder": "@angular/build:application",
          "options": {
            "browser": "src/main.ts",
            "tsConfig": "tsconfig.app.json",
            "inlineStyleLanguage": "scss",
            "assets": [{ "glob": "**/*", "input": "public" }],
            "styles": ["src/styles.scss"]
          },
          "configurations": {
            "production": { "budgets": ["..."], "outputHashing": "all" },
            "development": { "optimization": false, "sourceMap": true }
          },
          "defaultConfiguration": "production"
        },
        "serve": { "builder": "@angular/build:dev-server" },
        "test": { "builder": "@angular/build:unit-test" }
      }
    }
  }
}
```

| Параметр | Значення |
|---|---|
| `prefix: "app"` | Префікс селекторів компонентів, які генерує CLI: `app-header`, `app-task-card` |
| `schematics` | Налаштування генератора: нові компоненти одразу зі стилями SCSS |
| `browser` | Точка входу застосунку |
| `styles` | Глобальні стилі, що підключаються до всієї сторінки |
| `assets` | Звідки копіювати статичні файли (папка `public/`) |
| `configurations` | Режими збирання: `production` (мінімізація, хеші, бюджети розміру) і `development` |

`tsconfig.json` містить налаштування TypeScript. Зверніть увагу на `"strict": true` і `angularCompilerOptions.strictTemplates: true` — **суворий режим** перевіряє типи і в коді, і в шаблонах. Не вимикайте його: він ловить більшість помилок ще до запуску.

Спробуйте production-збірку (dev-сервер можна залишити працювати, відкривши другий термінал):

```bash
ng build
```

```text
Initial chunk files   | Names         |  Raw size | Estimated transfer size
main-XXXXXXXX.js      | main          | xxx.xx kB |              xx.xx kB
styles-XXXXXXXX.css   | styles        |   0 bytes |               0 bytes

Application bundle generation complete. [3.456 seconds]

Output location: .../taskflow/dist/taskflow
```

Готові файли лежать у `dist/taskflow/browser/`: `index.html`, JS і CSS з хешами в назвах. Саме цю папку завантажують на хостинг.

### Крок 5. Очищення шаблону і глобальні стилі

Стартовий `app.html` містить кілька сотень рядків демонстраційної розмітки. **Повністю видаліть** його вміст і поки що напишіть:

```html title="src/app/app.html"
<h1>TaskFlow</h1>
<p>Тут буде список завдань.</p>
```

Збережіть — сторінка в браузері оновиться автоматично.

Змініть `src/index.html`: мову документа і назву вкладки:

```html title="src/index.html"
<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <title>TaskFlow — трекер завдань</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

Заповніть глобальні стилі. Тут — CSS-змінні (custom properties), скидання стилів і загальні класи:

```scss title="src/styles.scss"
:root {
  --color-bg: #f4f6fb;
  --color-surface: #ffffff;
  --color-text: #1e2330;
  --color-muted: #6b7280;
  --color-border: #e3e6ee;
  --color-primary: #dd0031;      // фірмовий червоний Angular
  --color-primary-dark: #b8002a;
  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-low: #0ea5e9;
  --color-medium: #d97706;
  --color-high: #dc2626;
  --radius: 12px;
  --shadow: 0 1px 3px rgb(0 0 0 / 0.08), 0 4px 12px rgb(0 0 0 / 0.04);

  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  line-height: 1.5;
  color: var(--color-text);
  background-color: var(--color-bg);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
}

h1,
h2,
h3,
p {
  margin: 0;
}

button {
  font: inherit;
  cursor: pointer;
}

// Обгортка для вирівнювання вмісту по центру
.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 16px;
}

// Загальні кнопки — знадобляться в наступних практичних
.btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  background-color: var(--color-surface);
  color: var(--color-text);
  font-weight: 600;
  transition: border-color 0.15s, color 0.15s, background-color 0.15s;

  &:hover:not(:disabled) {
    border-color: var(--color-primary);
    color: var(--color-primary);
  }

  &--primary {
    border-color: transparent;
    background-color: var(--color-primary);
    color: #fff;

    &:hover:not(:disabled) {
      background-color: var(--color-primary-dark);
      color: #fff;
    }
  }
}
```

Зверніть увагу на синтаксис **SCSS**: однорядкові коментарі `//` і **вкладеність** (nesting) — `&:hover` усередині `.btn` перетворюється на `.btn:hover`, а `&--primary` — на `.btn--primary`. Браузер отримує звичайний CSS.

Файл `src/app/app.scss` залиште порожнім.

### Крок 6. Модель даних: інтерфейс Task

Дані ми братимемо з [DummyJSON](https://dummyjson.com/docs/todos) — безкоштовного тестового API. Відкрийте в браузері `https://dummyjson.com/todos/1`:

```json
{
  "id": 1,
  "todo": "Do something nice for someone you care about",
  "completed": false,
  "userId": 152
}
```

API повертає чотири поля. Для трекера нам потрібні ще **пріоритет** і **дедлайн** — їх ми зберігатимемо локально. Опишемо форму об'єкта завдання **інтерфейсом TypeScript**. Згенеруйте файл командою CLI:

```bash
ng generate interface models/task
```

CLI створить `src/app/models/task.ts`. Замініть його вміст:

```ts title="src/app/models/task.ts"
/** Пріоритет завдання. Поле не входить до DummyJSON — додаємо локально. */
export type Priority = 'low' | 'medium' | 'high';

/**
 * Завдання трекера TaskFlow.
 * Поля id, todo, completed, userId — як у https://dummyjson.com/todos
 */
export interface Task {
  id: number;
  todo: string;
  completed: boolean;
  userId: number;
  priority: Priority;
  /** Дедлайн у форматі ISO 'YYYY-MM-DD'. Необов'язковий. */
  dueDate?: string;
}
```

- `type Priority` — **тип-об'єднання**: TypeScript не дозволить записати `priority: 'urgent'`;
- `dueDate?:` — знак питання робить поле **необов'язковим** (тип `string | undefined`);
- дату зберігаємо рядком ISO (`'2026-12-05'`): так її повертають більшість API і так її приймає `<input type="date">`.

### Крок 7. Статичні дані

До практичної 8 ми працюватимемо зі статичним масивом, а потім замінимо його на HTTP-запити. Дані — **у тому самому форматі**, що повертає API, плюс наші два поля. Створіть папку `src/app/data/` і файл:

```ts title="src/app/data/mock-tasks.ts"
import { Task } from '../models/task';

// Статичні дані у форматі DummyJSON (https://dummyjson.com/todos)
// + локальні поля priority і dueDate. На практичній 8 замінимо їх на HTTP-запити.
export const MOCK_TASKS: Task[] = [
  {
    id: 1,
    todo: 'Підготувати звіт з практичної роботи',
    completed: false,
    userId: 152,
    priority: 'high',
    dueDate: '2026-12-03',
  },
  {
    id: 2,
    todo: 'Встановити Angular DevTools',
    completed: true,
    userId: 152,
    priority: 'low',
    dueDate: '2026-11-28',
  },
  {
    id: 3,
    todo: 'Прочитати розділ Essentials на angular.dev',
    completed: false,
    userId: 152,
    priority: 'medium',
    dueDate: '2026-12-10',
  },
  {
    id: 4,
    todo: 'Повторити TypeScript: інтерфейси і generics',
    completed: false,
    userId: 152,
    priority: 'medium',
  },
  {
    id: 5,
    todo: 'Здати домашнє завдання з React',
    completed: true,
    userId: 152,
    priority: 'high',
    dueDate: '2026-11-25',
  },
  {
    id: 6,
    todo: 'Оновити резюме на GitHub',
    completed: false,
    userId: 152,
    priority: 'low',
    dueDate: '2026-11-20',
  },
];
```

Зверніть увагу:

- тип `Task[]` після назви константи — TypeScript перевірить **кожен** об'єкт масиву. Спробуйте змінити `priority: 'high'` на `'urgent'` — VS Code і термінал `ng serve` одразу покажуть помилку. Поверніть значення;
- у завдання 4 немає `dueDate` — компонент має це врахувати;
- назва `MOCK_TASKS` великими літерами — домовленість для незмінних констант модуля.

### Крок 8. Генерування компонентів

Створимо три компоненти в папці `src/app/components/`:

```bash
ng generate component components/header
ng generate component components/task-card
ng generate component components/task-list
```

Скорочений запис — `ng g c components/header`. Для кожного компонента CLI створить чотири файли:

```text
CREATE src/app/components/header/header.scss (0 bytes)
CREATE src/app/components/header/header.spec.ts (...)
CREATE src/app/components/header/header.ts (...)
CREATE src/app/components/header/header.html (...)
```

Подивіться на згенерований клас:

```ts title="src/app/components/task-card/task-card.ts (згенеровано)"
import { Component } from '@angular/core';

@Component({
  selector: 'app-task-card',
  imports: [],
  templateUrl: './task-card.html',
  styleUrl: './task-card.scss'
})
export class TaskCard {

}
```

Назва `task-card` у **kebab-case** перетворилася на клас `TaskCard` (PascalCase) і селектор `app-task-card` з префіксом проєкту.

:::tip[Перевірка без створення файлів]
Додайте до команди `--dry-run` (`ng g c components/footer --dry-run`) — CLI покаже, які файли створив би, але нічого не запише на диск. Корисно, щоб перевірити шлях перед генеруванням.
:::

### Крок 9. Компонент Header

```ts title="src/app/components/header/header.ts"
import { Component } from '@angular/core';

@Component({
  selector: 'app-header',
  templateUrl: './header.html',
  styleUrl: './header.scss',
})
export class Header {
  protected readonly appName = 'TaskFlow';
  protected readonly slogan = 'Трекер завдань студента';
}
```

```html title="src/app/components/header/header.html"
<header class="header">
  <div class="container header__inner">
    <a href="/" class="header__logo">
      <span class="header__icon" aria-hidden="true">✓</span>
      {{ appName }}
    </a>
    <p class="header__slogan">{{ slogan }}</p>
  </div>
</header>
```

`{{ appName }}` — **інтерполяція**: Angular підставить значення поля класу. Поля `appName` і `slogan` позначені `protected`, бо використовуються лише в шаблоні.

```scss title="src/app/components/header/header.scss"
.header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: var(--color-surface);
  border-bottom: 1px solid var(--color-border);

  &__inner {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    min-height: 64px;
  }

  &__logo {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--color-text);
    text-decoration: none;
  }

  &__icon {
    display: grid;
    place-items: center;
    width: 32px;
    height: 32px;
    border-radius: 8px;
    background-color: var(--color-primary);
    color: #fff;
  }

  &__slogan {
    color: var(--color-muted);
    font-size: 0.9rem;
  }
}
```

Конструкція `&__inner` усередині `.header` дає клас `.header__inner` — SCSS-вкладеність ідеально поєднується з BEM.

### Крок 10. Компонент TaskCard: вхідні дані через input()

Картка має отримати **одне завдання** від батьківського компонента — як пропс у React. В Angular вхідні дані оголошують функцією `input()`:

```ts title="src/app/components/task-card/task-card.ts"
import { Component, input } from '@angular/core';
import { Task } from '../../models/task';

@Component({
  selector: 'app-task-card',
  templateUrl: './task-card.html',
  styleUrl: './task-card.scss',
})
export class TaskCard {
  /** Завдання для відображення. Обов'язковий вхідний параметр. */
  readonly task = input.required<Task>();
}
```

- `input.required<Task>()` — обов'язковий вхід типу `Task`. Якщо батько не передасть його, компілятор покаже помилку;
- результат — **сигнал** (лише для читання), тому в шаблоні значення читаємо з дужками: `task()`.

```html title="src/app/components/task-card/task-card.html"
<article class="task-card">
  <div class="task-card__top">
    <span class="badge badge--{{ task().priority }}">{{ task().priority }}</span>

    @if (task().completed) {
      <span class="task-card__status task-card__status--done">✓ Виконано</span>
    } @else {
      <span class="task-card__status">В роботі</span>
    }
  </div>

  <h3 class="task-card__title">{{ task().todo }}</h3>

  <p class="task-card__meta">
    @if (task().dueDate) {
      Дедлайн: {{ task().dueDate }}
    } @else {
      Без дедлайну
    }
  </p>
</article>
```

Що тут нового:

- `class="badge badge--{{ task().priority }}"` — інтерполяція **всередині атрибута**: для завдання з високим пріоритетом вийде `class="badge badge--high"`;
- `@if (...) { } @else { }` — **вбудований контроль потоку** (built-in control flow), аналог тернарного оператора або `&&` у JSX. Детально — на лекції 3;
- дата поки показується «як є» (`2026-12-03`) — на практичній 4 відформатуємо її пайпом `date`.

```scss title="src/app/components/task-card/task-card.scss"
.task-card {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 16px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);

  &__top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  &__title {
    font-size: 1rem;
    line-height: 1.35;
  }

  &__meta {
    color: var(--color-muted);
    font-size: 0.85rem;
  }

  &__status {
    color: var(--color-muted);
    font-size: 0.8rem;
    font-weight: 600;

    &--done {
      color: var(--color-success);
    }
  }
}

.badge {
  padding: 2px 10px;
  border-radius: 999px;
  color: #fff;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.03em;

  &--low {
    background-color: var(--color-low);
  }

  &--medium {
    background-color: var(--color-medium);
  }

  &--high {
    background-color: var(--color-high);
  }
}
```

Клас `.badge` описаний у стилях `TaskCard`, тому завдяки **інкапсуляції стилів** він діє лише всередині картки й не конфліктує з іншими компонентами.

### Крок 11. Компонент TaskList: виведення списку через @for

```ts title="src/app/components/task-list/task-list.ts"
import { Component } from '@angular/core';
import { TaskCard } from '../task-card/task-card';
import { MOCK_TASKS } from '../../data/mock-tasks';
import { Task } from '../../models/task';

@Component({
  selector: 'app-task-list',
  imports: [TaskCard],
  templateUrl: './task-list.html',
  styleUrl: './task-list.scss',
})
export class TaskList {
  protected readonly tasks: Task[] = MOCK_TASKS;
}
```

`imports: [TaskCard]` — обов'язково: без цього шаблон `TaskList` «не знає» елемента `<app-task-card>`.

```html title="src/app/components/task-list/task-list.html"
<section class="task-list">
  <div class="task-list__head">
    <h1 class="task-list__title">Мої завдання</h1>
    <p class="task-list__count">Усього: {{ tasks.length }}</p>
  </div>

  <div class="task-list__grid">
    @for (task of tasks; track task.id) {
      <app-task-card [task]="task" />
    } @empty {
      <p class="task-list__empty">Завдань немає. Можна відпочити 🎉</p>
    }
  </div>
</section>
```

- `@for (task of tasks; track task.id)` — цикл по масиву, аналог `tasks.map(...)` у JSX;
- `track task.id` — **обов'язковий** вираз відстеження, аналог `key` у React: за ним Angular розуміє, який DOM-елемент відповідає якому завданню;
- `@empty { }` — блок, що показується, коли масив порожній;
- `[task]="task"` — **прив'язка властивості**: передаємо об'єкт у вхід `task` картки. Квадратні дужки означають «праворуч — вираз TypeScript, а не рядок»;
- `<app-task-card ... />` — самозакривний тег для компонентів дозволено.

```scss title="src/app/components/task-list/task-list.scss"
.task-list {
  padding: 24px 0 48px;

  &__head {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    justify-content: space-between;
    gap: 8px;
    margin-bottom: 20px;
  }

  &__title {
    font-size: 1.75rem;
  }

  &__count {
    color: var(--color-muted);
  }

  // Адаптивна сітка: стільки колонок по 260px+, скільки вміститься
  &__grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 16px;
  }

  &__empty {
    grid-column: 1 / -1;
    padding: 32px;
    text-align: center;
    color: var(--color-muted);
  }
}
```

### Крок 12. Збираємо все в App

Повністю замініть вміст кореневого компонента:

```ts title="src/app/app.ts"
import { Component } from '@angular/core';
import { Header } from './components/header/header';
import { TaskList } from './components/task-list/task-list';

@Component({
  selector: 'app-root',
  imports: [Header, TaskList],
  templateUrl: './app.html',
  styleUrl: './app.scss',
})
export class App {}
```

```html title="src/app/app.html"
<app-header />

<main class="container">
  <app-task-list />
</main>
```

Ми прибрали `RouterOutlet` з імпортів, бо в шаблоні його поки немає — інакше компілятор покаже попередження про невикористаний імпорт. Маршрутизацію повернемо на практичній 10 (файли `app.routes.ts` і `provideRouter` в `app.config.ts` не чіпаємо).

Збережіть усі файли. У браузері мають з'явитися шапка з логотипом, заголовок «Мої завдання», «Усього: 6» і сітка з шести карток з кольоровими бейджами пріоритету.

Дерево компонентів:

```text
App (app-root)
├── Header (app-header)
└── TaskList (app-task-list)       tasks: Task[]
    └── TaskCard × 6 (app-task-card)   [task]="task"
```

:::caution[Якщо щось не працює]
- **`'app-task-card' is not a known element`** — компонент не додано в масив `imports` батьківського компонента, або неправильний шлях імпорту.
- **`Required input 'task' from component TaskCard must be specified`** — ви використали `<app-task-card />` без `[task]="..."`.
- **`Property 'tasks' does not exist on type 'TaskList'`** — помилка в назві поля або поле оголошене `private` (шаблон не бачить `private`-полів, використовуйте `protected`).
- **У картці виводиться `[Input Signal: ...]` або функція** — ви написали `task.todo` замість `task().todo`.
- **Помилки в терміналі `ng serve`** — Angular показує файл і рядок; також помилка з'являється оверлеєм у браузері. Почніть з **першої** помилки у списку.
:::

### Крок 13. Перевірка перезбирання і суворої типізації

Не перезавантажуючи сторінку:

1. Змініть у `header.ts` значення `slogan` на «Трекер завдань | ваше прізвище» і збережіть — сторінка оновиться.
2. Змініть `--color-primary` у `styles.scss` на `#4f46e5` — іконка логотипу перефарбується. Поверніть колір.
3. У `task-card.html` тимчасово напишіть `{{ task().title }}` замість `{{ task().todo }}`. Подивіться на термінал: `Property 'title' does not exist on type 'Task'`. Це суворий режим шаблонів (`strictTemplates`) — Angular перевіряє шаблони так само, як TypeScript-код. Поверніть `todo`.
4. Приберіть `track task.id` з `@for` — отримаєте помилку компіляції: у новому синтаксисі `track` обов'язковий. Поверніть.

### Крок 14. Angular DevTools

1. Встановіть розширення **Angular DevTools** (Chrome Web Store або Firefox Add-ons).
2. Відкрийте `http://localhost:4200`, потім DevTools (F12) і вкладку **Angular**.
3. На вкладці **Components** ви побачите дерево: `app-root` → `app-header`, `app-task-list` → `app-task-card` × 6.
4. Клацніть на будь-який `app-task-card`. Праворуч у розділі **Inputs** ви побачите `task` з усіма полями. Розгорніть об'єкт.
5. Виділіть компонент і перейдіть у вкладку **Console** браузера: змінна `$ng0` посилається на обраний компонент. Виконайте `$ng0.task()` — побачите об'єкт завдання.
6. Іконка **«< >»** (Open component source) відкриває вихідний код компонента на вкладці Sources.
7. Перегляньте вкладку **Profiler** — вона записує цикли виявлення змін і знадобиться на парі про життєвий цикл.

:::note
Angular DevTools працює лише зі збіркою **в режимі розробки** (`ng serve`). На production-збірці (`ng build`) розширення повідомить, що не знайшло застосунку Angular у dev-режимі.
:::

### Крок 15. Коміт результату

`ng new` уже створив репозиторій і перший коміт, а `.gitignore` вже містить `node_modules` і `dist`. Зафіксуйте свою роботу:

```bash
git add .
git commit -m "P2: TaskFlow project, Header, TaskCard, TaskList with static data"
```

За бажанням створіть репозиторій `taskflow` на GitHub і виконайте `git remote add origin ...` та `git push -u origin main`.

:::caution[Про тести]
CLI створив поруч із кожним компонентом файл `*.spec.ts`. Якщо зараз запустити `ng test`, частина тестів впаде: стартовий тест `App` шукає текст «Hello, taskflow», якого вже немає, а тест `TaskCard` не передає обов'язковий вхід `task`. Це нормально — тести ми налаштуємо на практичній 14. Файли `*.spec.ts` не видаляйте.
:::

**Результат роботи:** проєкт `taskflow` запускається командою `ng serve` і показує список із 6 завдань у вигляді адаптивної сітки карток. Структура `src/app/`:

```text
src/app/
├── components/
│   ├── header/
│   │   ├── header.html
│   │   ├── header.scss
│   │   ├── header.spec.ts
│   │   └── header.ts
│   ├── task-card/
│   │   ├── task-card.html
│   │   ├── task-card.scss
│   │   ├── task-card.spec.ts
│   │   └── task-card.ts
│   └── task-list/
│       ├── task-list.html
│       ├── task-list.scss
│       ├── task-list.spec.ts
│       └── task-list.ts
├── data/
│   └── mock-tasks.ts
├── models/
│   └── task.ts
├── app.config.ts
├── app.html
├── app.routes.ts
├── app.scss
├── app.spec.ts
└── app.ts
```

## Завдання для самостійного виконання

1. ★ Додайте в `mock-tasks.ts` ще два завдання (одне без дедлайну). Переконайтеся, що лічильник «Усього» оновився сам.
2. ★ Виведіть у картці номер користувача: «Виконавець: #152» (поле `userId`) невеликим сірим текстом.
3. ★★ Тимчасово замініть у `TaskList` масив на порожній (`protected readonly tasks: Task[] = [];`) і переконайтеся, що показується блок `@empty`. Поверніть дані.
4. ★★ Згенеруйте компонент `Footer` (`ng g c components/footer`) з поточним роком і посиланням на DummyJSON. Рік обчисліть у класі: `protected readonly year = new Date().getFullYear();`. Підключіть футер в `App` і зробіть так, щоб він завжди був унизу сторінки (підказка: `:host { display: flex; flex-direction: column; min-height: 100vh; }` у `app.scss` і `flex: 1` для `main`).
5. ★★★ Додайте в `Header` вхід `taskCount = input(0)` і показуйте праворуч у шапці «Завдань: N». Передайте значення з `App`: для цього імпортуйте `MOCK_TASKS` в `app.ts` і використайте `[taskCount]="tasks.length"`. Подумайте, чому зберігати дані одночасно в `App` і `TaskList` — погана ідея і яку роль тут зіграє сервіс (практична 8).

## Контрольні питання

1. Для чого потрібен Angular CLI? Назвіть п'ять команд і їх призначення.
2. Що означають прапорці `--style=scss` і `--ssr=false` у команді `ng new`?
3. Яку роль виконують файли `index.html`, `main.ts`, `app.config.ts` і `app.ts`? У якому порядку вони «працюють» під час запуску?
4. Що налаштовується у файлі `angular.json`? Що означає `prefix: "app"`?
5. Чому версії всіх пакетів `@angular/*` мають збігатися і як їх правильно оновлювати?
6. Що таке AOT-компіляція і яку перевагу дає `strictTemplates`?
7. Які файли створює команда `ng g c components/task-card`? Як із назви `task-card` утворюються назва класу і селектор?
8. Чим `input.required<Task>()` відрізняється від `input<Task>()`? Чому в шаблоні пишемо `task()`, а не `task`?
9. Для чого в `@for` потрібен `track`? Що є його аналогом у React?
10. Чому поля, які використовуються в шаблоні, позначають `protected`, а не `private`?
11. Які можливості дає Angular DevTools?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–15 і переконайтеся, що `ng build` проходить без помилок і попереджень.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Повторіть синтаксис TypeScript: типи-об'єднання, інтерфейси, необов'язкові поля, generics (`Array<T>`, `signal<T>()`). На лекції 3 ми розбиратимемо прив'язки даних — подумайте, як би ви зробили картку виконаного завдання «перекресленою» засобами CSS.
4. Порівняйте структуру проєкту `taskflow` з проєктом `mini-shop` з модуля 5: які файли мають схоже призначення (`main.ts` ↔ `main.jsx`, `angular.json` ↔ `vite.config.js` тощо)? Запишіть 4–5 пар.

## Що здати

- Посилання на GitHub-репозиторій `taskflow` (або архів без `node_modules`) з комітом цієї роботи.
- Скриншот застосунку в браузері зі списком карток.
- Скриншот вкладки **Angular → Components** в DevTools з виділеним `app-task-card` і розгорнутим входом `task`.
- Відповіді на контрольні питання.
