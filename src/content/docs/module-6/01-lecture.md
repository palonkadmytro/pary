---
title: "Вступ до Angular. Архітектура, компоненти, модулі"
description: "Що таке Angular і чим фреймворк відрізняється від бібліотеки React, з яких будівельних блоків складається застосунок (компоненти, шаблони, сервіси, DI, маршрутизатор), як Angular перейшов від NgModule до standalone-компонентів і що таке сигнали."
type: lecture
pair: 1
topic: 98
---

## Мета заняття

- Зрозуміти, що таке Angular, яке місце він займає серед фронтенд-інструментів і чим фреймворк відрізняється від бібліотеки.
- Порівняти Angular і React за підходами, інструментами та сферою застосування.
- Знати історію Angular: AngularJS, Angular 2+, цикл релізів, ключові зміни останніх версій.
- Розуміти архітектуру Angular-застосунку: компоненти, шаблони, сервіси, впровадження залежностей (DI), маршрутизатор.
- Вміти прочитати код компонента з декоратором `@Component` і пояснити кожне поле метаданих.
- Знати, що таке NgModule, чому від нього відмовилися на користь standalone-компонентів і як виглядає запуск сучасного застосунку.
- Мати загальне уявлення про сигнали (signals) і нову модель виявлення змін.

## План лекції

1. Що таке Angular. Фреймворк проти бібліотеки.
2. Коротка історія: від AngularJS до Angular 20+.
3. Angular і React: порівняння.
4. TypeScript і декоратори — мінімум, потрібний для Angular.
5. Архітектура застосунку: огляд будівельних блоків.
6. Компоненти і шаблони.
7. Сервіси і впровадження залежностей (DI).
8. Маршрутизатор.
9. Модулі: від NgModule до standalone.
10. Запуск застосунку: `main.ts` і `app.config.ts`.
11. Сигнали і виявлення змін — коротко.

Приклад для лекції — невеликий застосунок «Розклад пар»: список занять, картка заняття, сервіс, що зберігає дані.

## 1. Що таке Angular. Фреймворк проти бібліотеки

**Angular** — це фреймворк (framework) з відкритим кодом для створення клієнтських вебзастосунків, насамперед односторінкових (SPA, Single Page Application). Його розробляє і підтримує команда Google; код пишеться мовою **TypeScript**.

Ключова відмінність Angular від React, з яким ми працювали в модулі 5, — **обсяг того, що входить «у коробку»**:

| Задача | React | Angular |
|---|---|---|
| Компоненти й шаблони | ✅ ядро бібліотеки | ✅ ядро фреймворку |
| Маршрутизація | сторонній пакет (React Router) | `@angular/router` — офіційний |
| Форми і валідація | сторонні пакети або вручну | `@angular/forms` — офіційний |
| HTTP-запити | `fetch` / axios | `HttpClient` з `@angular/common/http` |
| Впровадження залежностей | немає (контекст частково замінює) | вбудована система DI |
| Анімації, i18n, тестування | сторонні рішення | офіційні пакети та інструменти |
| Інструмент командного рядка | Vite (загальний збирач) | **Angular CLI** — генерація, збирання, тести, оновлення |

**Бібліотека** (library) — набір функцій, які *ви* викликаєте зі свого коду. Ви самі вирішуєте, як організувати проєкт і що підключити.

**Фреймворк** (framework) — каркас, який *сам* викликає ваш код у потрібні моменти і задає структуру проєкту. Цей принцип називають **інверсією керування** (Inversion of Control): «не дзвоніть нам — ми вам подзвонимо».

```text
Бібліотека:   ваш код ──викликає──► бібліотека
Фреймворк:    фреймворк ──викликає──► ваш код (компоненти, сервіси, хуки життєвого циклу)
```

Тому Angular часто називають **«батарейки в комплекті»** (batteries included) і **«думкою з коробки»** (opinionated): є один рекомендований спосіб зробити більшість речей. Для великої команди це перевага — проєкти схожі один на одного, новий розробник швидко орієнтується. Для маленького прототипу — інколи надмірність.

### Де використовують Angular

- Корпоративні системи: банківські кабінети, CRM, ERP, внутрішні панелі адміністрування.
- Великі застосунки з багатьма формами і складною бізнес-логікою.
- Продукти самої Google (зокрема частини Google Cloud Console, Google Ads тощо).

На українському ринку праці Angular стабільно посідає друге місце після React серед фронтенд-вакансій, причому часто це проєкти для фінансового та корпоративного секторів.

## 2. Коротка історія: від AngularJS до Angular 20+

### AngularJS і Angular — це різні фреймворки

| | AngularJS (1.x) | Angular (2+) |
|---|---|---|
| Рік виходу | 2010 | 2016 |
| Мова | JavaScript | TypeScript |
| Архітектура | MVC, контролери, `$scope` | Компоненти |
| Підтримка | Завершена у 2022 році | Активний розвиток |

У 2016 році команда переписала фреймворк з нуля, і новий продукт назвали просто **Angular** (без «JS»). Сумісності з AngularJS немає. Якщо в статті чи на Stack Overflow ви бачите `$scope`, `ng-controller`, `ng-repeat` — це старий AngularJS, такий код нам не підходить.

### Цикл релізів

Angular використовує **семантичне версіонування** (semver) і випускає **мажорну версію приблизно кожні 6 місяців** (травень і листопад). Кожна мажорна версія отримує 6 місяців активної підтримки і ще 12 місяців довгострокової (LTS). Оновлення між версіями автоматизовано командою:

```bash
ng update @angular/core @angular/cli
```

Вона не лише оновлює пакети, а й запускає **міграції** (schematics), які переписують ваш код під нові API.

### Ключові етапи останніх років

| Версія (рік) | Що змінилося |
|---|---|
| 9 (2020) | Новий компілятор і рушій рендерингу **Ivy** |
| 14 (2022) | Перші **standalone-компоненти** (попередній перегляд), функція `inject()` |
| 16 (2023) | **Сигнали** (signals) у попередньому перегляді |
| 17 (2023) | Новий **вбудований контроль потоку** `@if`, `@for`, `@switch`, відкладене завантаження `@defer`; новий сайт документації [angular.dev](https://angular.dev); standalone — за замовчуванням у нових проєктах; збирач на основі **esbuild і Vite** |
| 19 (2024) | `standalone: true` став значенням за замовчуванням для всіх компонентів |
| 20 (2025) | Стабільні API сигналів (`effect`, `linkedSignal`, `toSignal`); оновлений стиль-гайд: файли `app.ts` замість `app.component.ts`; застарілими оголошено `*ngIf`, `*ngFor`, `*ngSwitch` |
| 21 (2025) | **Zoneless** (без Zone.js) — за замовчуванням у нових проєктах; **Vitest** — тестовий раннер за замовчуванням замість Karma |

:::note[Яку версію ми вивчаємо]
У курсі ми орієнтуємося на Angular 20+ і сучасний стиль: standalone-компоненти, сигнали, новий контроль потоку, функція `inject()`. Код зі старих підручників (NgModule, `*ngIf`, конструкторна ін'єкція) ви також зустрінете на роботі — тому про нього ми теж говоритимемо, але як про історію.
:::

## 3. Angular і React: порівняння

| Критерій | React | Angular |
|---|---|---|
| Тип | Бібліотека для UI | Повноцінний фреймворк |
| Мова | JavaScript або TypeScript | TypeScript (обов'язково) |
| Шаблони | **JSX** — розмітка всередині JavaScript | **HTML-шаблони** з власним синтаксисом (`{{ }}`, `[ ]`, `( )`, `@if`) |
| Компонент | Функція, що повертає JSX | Клас з декоратором `@Component` |
| Стан | `useState`, `useReducer` | Сигнали `signal()`, поля класу |
| Похідні значення | `useMemo` або просто обчислення під час рендеру | `computed()` |
| Побічні ефекти | `useEffect` | `effect()`, хуки життєвого циклу |
| Передача даних у дочірній компонент | Пропси | `input()` |
| Події вгору | Колбек-пропси `onSomething` | `output()` |
| Спільні дані/логіка | Контекст, власні хуки | **Сервіси + DI** |
| Маршрутизація | React Router (сторонній) | `@angular/router` (вбудований) |
| Форми | Керовані компоненти, бібліотеки | Шаблонні та **реактивні форми** (вбудовані) |
| Асинхронність | Promise, `async/await` | Promise і **RxJS** (Observable) |
| Стилі | CSS-файли, CSS Modules, CSS-in-JS | Стилі компонента **ізольовані за замовчуванням** |
| Створення проєкту | `npm create vite@latest` | `ng new` (Angular CLI) |
| Крива навчання | Швидкий старт, далі — вибір бібліотек | Більше понять на старті, далі — передбачувано |

Порівняймо один і той самий компонент. React:

```jsx title="LessonCard.jsx"
export default function LessonCard({ lesson, onSelect }) {
  return (
    <article className="lesson-card">
      <h3>{lesson.title}</h3>
      <p>Аудиторія {lesson.room}</p>
      <button onClick={() => onSelect(lesson.id)}>Детальніше</button>
    </article>
  );
}
```

Angular:

```ts title="src/app/lesson-card/lesson-card.ts"
import { Component, input, output } from '@angular/core';
import { Lesson } from '../models/lesson';

@Component({
  selector: 'app-lesson-card',
  template: `
    <article class="lesson-card">
      <h3>{{ lesson().title }}</h3>
      <p>Аудиторія {{ lesson().room }}</p>
      <button (click)="select.emit(lesson().id)">Детальніше</button>
    </article>
  `,
})
export class LessonCard {
  readonly lesson = input.required<Lesson>();
  readonly select = output<number>();
}
```

Що помітно одразу:

- в Angular розмітка — це **HTML**: атрибут `class`, а не `className`; подія `(click)`, а не `onClick`;
- вхідні дані й події **оголошуються явно** як поля класу (`input`, `output`), а не приходять одним об'єктом пропсів;
- компонент використовується за **селектором**: `<app-lesson-card [lesson]="l" (select)="open($event)" />`.

:::tip[Що переноситься з React]
Мислення компонентами, односпрямований потік даних, «дані вниз — події вгору», незмінність (immutability) масивів і об'єктів, розбиття інтерфейсу на ієрархію — усе це працює і в Angular. Змінюється синтаксис і з'являються нові інструменти: DI, RxJS, вбудовані форми.
:::

## 4. TypeScript і декоратори — мінімум, потрібний для Angular

Angular-проєкт завжди пишеться на **TypeScript** — надмножині JavaScript зі статичною типізацією. Будь-який коректний JS-код є коректним TS-кодом, але TypeScript додає типи, які перевіряються **під час компіляції**, а в браузер потрапляє звичайний JavaScript.

### Типи, інтерфейси, об'єднання

```ts title="src/app/models/lesson.ts"
// Тип-об'єднання (union type): лише одне з перелічених значень
export type LessonKind = 'lecture' | 'practice' | 'lab';

// Інтерфейс описує форму об'єкта
export interface Lesson {
  id: number;
  title: string;
  kind: LessonKind;
  room: string;
  teacher?: string; // необов'язкове поле
}
```

```ts
const l: Lesson = { id: 1, title: 'Angular', kind: 'lecture', room: '305' }; // ✅
const bad: Lesson = { id: 2, title: 'React', kind: 'seminar', room: '101' };  // ❌ 'seminar' не входить у LessonKind
```

### Класи і модифікатори доступу

```ts
class Counter {
  private count = 0;              // доступно лише всередині класу
  protected readonly step = 1;    // доступно в класі та нащадках, не можна перезаписати
  increment(): number {
    this.count += this.step;
    return this.count;
  }
}
```

В Angular-компонентах прийнято позначати `protected` поля, які використовуються **лише в шаблоні**, а `readonly` — поля, які не мають перепризначатися (наприклад, сигнали, `input()`, `output()`).

### Узагальнені типи (generics)

```ts
const ids: Array<number> = [1, 2, 3];
const lessons = signal<Lesson[]>([]);   // сигнал, що зберігає масив Lesson
```

Кутові дужки `<T>` — параметр типу. Ви часто бачитимете їх у `signal<T>()`, `input<T>()`, `output<T>()`, `http.get<T>()`.

### Декоратори

**Декоратор** (decorator) — функція, яка додає до класу (чи його члена) **метадані** або змінює його поведінку. Записується через `@` перед оголошенням:

```ts
@Component({
  selector: 'app-root',
  template: '<h1>Розклад пар</h1>',
})
export class App {}
```

Сам по собі `class App {}` — звичайний клас TypeScript. Декоратор `@Component` повідомляє Angular: «це компонент, ось його селектор і шаблон». Основні декоратори Angular:

| Декоратор | Що позначає |
|---|---|
| `@Component` | Компонент (клас + шаблон + стилі) |
| `@Directive` | Директива — поведінка, яку можна «навісити» на елемент |
| `@Pipe` | Пайп — функція перетворення значень у шаблоні |
| `@Injectable` | Клас, який може бути впроваджений через DI (сервіс) |
| `@NgModule` | Модуль (історичний підхід, див. розділ 9) |

:::note
У старому коді ви побачите також декоратори полів `@Input()`, `@Output()`, `@ViewChild()`, `@HostListener()`. У сучасному Angular їх замінюють функції `input()`, `output()`, `viewChild()` і властивість `host` у метаданих. Обидва варіанти працюють.
:::

## 5. Архітектура застосунку: огляд будівельних блоків

Angular-застосунок складається з небагатьох типів «цеглинок», кожна з яких має чітку відповідальність:

```text
                    ┌──────────────────────────────┐
                    │        main.ts               │  запуск: bootstrapApplication(App, appConfig)
                    └──────────────┬───────────────┘
                                   │
                    ┌──────────────▼───────────────┐
                    │   App (кореневий компонент)  │
                    │   <router-outlet />          │
                    └──────────────┬───────────────┘
                     Маршрутизатор │  /lessons, /lessons/:id, /about
              ┌────────────────────┼─────────────────────┐
     ┌────────▼────────┐  ┌────────▼────────┐   ┌────────▼────────┐
     │ LessonsPage     │  │ LessonDetails   │   │ AboutPage       │  компоненти-сторінки
     └────────┬────────┘  └────────┬────────┘   └─────────────────┘
              │                    │
     ┌────────▼────────┐           │
     │ LessonCard × N  │           │                                презентаційні компоненти
     └─────────────────┘           │
              ▲  inject()          ▲ inject()
              └──────────┬─────────┘
                ┌────────▼────────┐        ┌──────────────┐
                │ ScheduleService │──────► │ HttpClient   │──► сервер / API
                └─────────────────┘        └──────────────┘
```

| Блок | Відповідальність | Аналог у React |
|---|---|---|
| **Компонент** | Частина інтерфейсу: шаблон + логіка + стилі | Функціональний компонент |
| **Шаблон** | HTML з прив'язками даних і контролем потоку | JSX |
| **Директива** | Додаткова поведінка для елемента (класи, стилі, атрибути) | Немає прямого аналога (частково — власні хуки) |
| **Пайп** | Форматування значень у шаблоні (дати, валюти) | Допоміжні функції форматування |
| **Сервіс** | Бізнес-логіка, дані, робота з API — без інтерфейсу | Власні хуки, модулі з функціями |
| **DI (інжектор)** | Створює сервіси і «роздає» їх компонентам | Контекст (частково) |
| **Маршрутизатор** | Відповідність URL ↔ компонент-сторінка | React Router |

Ключова ідея архітектури — **розділення відповідальностей** (separation of concerns): компонент відповідає за *показ* даних і реакцію на дії користувача, а *отримання і зберігання* даних — задача сервісу.

## 6. Компоненти і шаблони

### Анатомія компонента

**Компонент** (component) — основна одиниця інтерфейсу Angular. Він складається з трьох частин:

1. **TypeScript-клас** — дані (стан) і методи-обробники;
2. **шаблон** (template) — HTML, що описує, як компонент виглядає;
3. **стилі** — CSS/SCSS, що застосовуються лише до цього компонента.

Angular CLI створює компонент у вигляді окремих файлів:

```text
src/app/lesson-list/
├── lesson-list.ts        # клас компонента
├── lesson-list.html      # шаблон
├── lesson-list.scss      # стилі
└── lesson-list.spec.ts   # unit-тест
```

```ts title="src/app/lesson-list/lesson-list.ts"
import { Component, signal } from '@angular/core';
import { LessonCard } from '../lesson-card/lesson-card';
import { Lesson } from '../models/lesson';

@Component({
  selector: 'app-lesson-list',        // як використовувати компонент у шаблонах
  imports: [LessonCard],              // які компоненти/директиви/пайпи потрібні шаблону
  templateUrl: './lesson-list.html',  // шлях до шаблону
  styleUrl: './lesson-list.scss',     // шлях до стилів
})
export class LessonList {
  protected readonly lessons = signal<Lesson[]>([
    { id: 1, title: 'Вступ до Angular', kind: 'lecture', room: '305' },
    { id: 2, title: 'Перший застосунок', kind: 'practice', room: '214' },
  ]);

  protected onSelect(id: number): void {
    console.log('Обрано заняття', id);
  }
}
```

```html title="src/app/lesson-list/lesson-list.html"
<h2>Заняття на сьогодні: {{ lessons().length }}</h2>

@for (lesson of lessons(); track lesson.id) {
  <app-lesson-card [lesson]="lesson" (select)="onSelect($event)" />
} @empty {
  <p>Сьогодні пар немає 🎉</p>
}
```

### Метадані `@Component`

| Поле | Призначення |
|---|---|
| `selector` | CSS-селектор, за яким Angular знаходить місце для компонента. За домовленістю — з префіксом `app-` і через дефіс (як у Web Components): `app-lesson-list` |
| `imports` | Перелік компонентів, директив і пайпів, які використовуються **в шаблоні цього компонента** |
| `template` / `templateUrl` | Шаблон усередині файла (рядком) або в окремому `.html` |
| `styles` / `styleUrl` | Стилі рядком або в окремому файлі (`styleUrls` — масив файлів) |
| `changeDetection` | Стратегія виявлення змін (`OnPush` — рекомендована для продуктивності) |
| `host` | Атрибути, класи і обробники подій на самому елементі компонента |

:::caution[Забули додати в imports]
Якщо використати в шаблоні `<app-lesson-card>`, але не додати `LessonCard` у масив `imports`, компілятор видасть помилку на кшталт `'app-lesson-card' is not a known element`. Це найчастіша помилка новачків в Angular.
:::

### Синтаксис шаблонів — перший погляд

Детально ми розберемо його на лекції 3, а зараз — коротка «шпаргалка»:

| Синтаксис | Назва | Приклад |
|---|---|---|
| `{{ вираз }}` | Інтерполяція | `{{ lesson().title }}` |
| `[властивість]="вираз"` | Прив'язка властивості | `[disabled]="isLoading()"` |
| `(подія)="обробник()"` | Прив'язка події | `(click)="save()"` |
| `[(ngModel)]="поле"` | Двостороннє зв'язування | `[(ngModel)]="query"` |
| `@if`, `@for`, `@switch` | Контроль потоку | `@if (user()) { ... }` |
| `{{ x \| date }}` | Пайп | `{{ today \| date:'d MMMM' }}` |
| `#ref` | Шаблонна змінна | `<input #search>` |

### Ізоляція стилів

Стилі компонента за замовчуванням **інкапсульовані** (view encapsulation): Angular додає до елементів компонента унікальні атрибути на кшталт `_ngcontent-abc-c12` і переписує селектори так, щоб вони діяли лише всередині цього компонента.

```scss title="src/app/lesson-card/lesson-card.scss"
h3 {
  color: #4f46e5; // вплине лише на <h3> усередині LessonCard, а не на всій сторінці
}
```

Тому в Angular не потрібні BEM-префікси «для захисту» від конфліктів (хоча BEM-назви класів усе одно корисні для читабельності). Глобальні стилі пишуть у `src/styles.scss`.

### Дерево компонентів

Застосунок — це **дерево компонентів** з коренем `App` (селектор `app-root`). Кореневий компонент вказаний у `index.html`:

```html title="src/index.html"
<body>
  <app-root></app-root>
</body>
```

Angular знаходить `<app-root>` і рендерить у нього шаблон `App`, а той — дочірні компоненти, і так далі вглиб.

## 7. Сервіси і впровадження залежностей (DI)

### Навіщо сервіси

Уявіть, що список занять потрібен у трьох місцях: на головній сторінці, на сторінці «Мій тиждень» і в шапці (лічильник). Якщо кожен компонент зберігатиме свою копію, дані розійдуться. В React ми б «підняли стан» або використали контекст. В Angular для цього є **сервіси** (services).

**Сервіс** — звичайний TypeScript-клас з декоратором `@Injectable`, що інкапсулює дані або логіку, не пов'язану з відображенням: роботу з API, кешування, обчислення, логування.

```ts title="src/app/services/schedule.ts"
import { Injectable, signal } from '@angular/core';
import { Lesson } from '../models/lesson';

@Injectable({ providedIn: 'root' }) // один екземпляр на весь застосунок
export class Schedule {
  private readonly lessons = signal<Lesson[]>([
    { id: 1, title: 'Вступ до Angular', kind: 'lecture', room: '305' },
  ]);

  // Назовні віддаємо лише для читання
  readonly all = this.lessons.asReadonly();

  add(lesson: Lesson): void {
    this.lessons.update(list => [...list, lesson]);
  }
}
```

:::note[Назви сервісів]
Оновлений стиль-гайд Angular (з версії 20) радить не додавати суфікс `Service` до назв класів і файлів: `Schedule` у файлі `schedule.ts`. У багатьох проєктах і підручниках ви побачите класичний варіант `ScheduleService` у файлі `schedule.service.ts` — обидва варіанти правильні, головне — дотримуватися одного стилю в проєкті.
:::

### Впровадження залежностей

**Впровадження залежностей** (Dependency Injection, DI) — патерн, за якого клас **не створює** свої залежності сам (`new Schedule()`), а **отримує** їх ззовні. В Angular цим займається **інжектор** (injector): він знає, як створити кожен сервіс, створює його один раз і видає всім, хто попросить.

```ts title="src/app/lesson-list/lesson-list.ts"
import { Component, inject } from '@angular/core';
import { Schedule } from '../services/schedule';

@Component({ /* ... */ })
export class LessonList {
  private readonly schedule = inject(Schedule); // «дай мені екземпляр Schedule»
  protected readonly lessons = this.schedule.all;
}
```

```text
         Інжектор (root)
        ┌───────────────────────┐
        │ Schedule  ── один екземпляр
        │ HttpClient
        │ Router
        └──────┬─────────┬──────┘
     inject()  │         │  inject()
        ┌──────▼───┐ ┌───▼──────┐
        │LessonList│ │ Header   │   обидва отримують ОДИН І ТОЙ САМИЙ Schedule
        └──────────┘ └──────────┘
```

Переваги DI:

1. **Спільний стан** — усі компоненти працюють з тим самим екземпляром сервісу.
2. **Слабка зв'язаність** — компонент не знає, як створюється сервіс і які в нього власні залежності.
3. **Тестованість** — у тесті можна підставити фальшивий сервіс (mock), не змінюючи компонент.
4. **Заміна реалізації** — наприклад, `LocalStorageSchedule` замість `HttpSchedule` в одному місці конфігурації.

### Два способи ін'єкції

```ts
// Сучасний спосіб — функція inject()
export class LessonList {
  private readonly schedule = inject(Schedule);
}

// Класичний спосіб — через параметр конструктора (у старому коді його більшість)
export class LessonList {
  constructor(private schedule: Schedule) {}
}
```

Обидва працюють однаково. Сучасна документація Angular рекомендує `inject()`: він коротший, краще працює з наслідуванням і може використовуватися у функціях (гардах, інтерцепторах), де конструктора немає.

:::caution[Де можна викликати inject()]
`inject()` працює лише в **контексті ін'єкції**: в ініціалізаторах полів класу, у конструкторі, у фабриках провайдерів і функціональних гардах/інтерцепторах. Виклик усередині звичайного методу (наприклад, обробника кліку) призведе до помилки `NG0203: inject() must be called from an injection context`.
:::

Детально сервіси, DI і `HttpClient` ми розглянемо на лекції 7.

## 8. Маршрутизатор

**Маршрутизатор** (router) — частина фреймворку, що зіставляє **URL** у адресному рядку з **компонентом**, який треба показати. Як і React Router, він працює без перезавантаження сторінки, але входить до складу Angular (`@angular/router`).

Маршрути описують масивом об'єктів:

```ts title="src/app/app.routes.ts"
import { Routes } from '@angular/router';
import { LessonsPage } from './pages/lessons-page/lessons-page';
import { AboutPage } from './pages/about-page/about-page';

export const routes: Routes = [
  { path: '', redirectTo: 'lessons', pathMatch: 'full' },
  { path: 'lessons', component: LessonsPage },
  { path: 'lessons/:id', loadComponent: () => import('./pages/lesson-details/lesson-details').then(m => m.LessonDetails) },
  { path: 'about', component: AboutPage },
  { path: '**', redirectTo: 'lessons' },
];
```

У шаблоні кореневого компонента ставлять «отвір» `<router-outlet />`, куди маршрутизатор підставляє поточну сторінку, а посилання роблять директивою `routerLink`:

```html title="src/app/app.html"
<nav>
  <a routerLink="/lessons" routerLinkActive="active">Розклад</a>
  <a routerLink="/about" routerLinkActive="active">Про застосунок</a>
</nav>

<router-outlet />
```

Зверніть увагу на `loadComponent` — це **ліниве завантаження** (lazy loading): код сторінки деталей завантажиться з сервера лише тоді, коли користувач уперше на неї перейде. Детально — на лекції 9.

## 9. Модулі: від NgModule до standalone

### Що таке NgModule

До версії 14 кожен компонент в Angular мусив **належати модулю** — класу з декоратором `@NgModule`. Модуль групував компоненти, директиви, пайпи та сервіси і визначав, що з них «видно» назовні.

```ts title="src/app/app.module.ts (старий підхід)"
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { LessonListComponent } from './lesson-list/lesson-list.component';
import { LessonCardComponent } from './lesson-card/lesson-card.component';

@NgModule({
  declarations: [AppComponent, LessonListComponent, LessonCardComponent], // компоненти цього модуля
  imports: [BrowserModule, HttpClientModule, AppRoutingModule],           // інші модулі
  providers: [],                                                          // сервіси
  bootstrap: [AppComponent],                                              // кореневий компонент
})
export class AppModule {}
```

```ts title="src/main.ts (старий підхід)"
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

platformBrowserDynamic().bootstrapModule(AppModule);
```

| Поле `@NgModule` | Призначення |
|---|---|
| `declarations` | Компоненти, директиви і пайпи, що **належать** цьому модулю |
| `imports` | Інші модулі, чиї експортовані компоненти потрібні шаблонам цього модуля |
| `exports` | Що з цього модуля доступне модулям, які його імпортують |
| `providers` | Сервіси, доступні через DI |
| `bootstrap` | Кореневий компонент (лише в головному модулі) |

### Проблеми NgModule

- **Подвійна реєстрація.** Компонент треба оголосити і в класі, і в `declarations` модуля. Забули — незрозуміла помилка.
- **Неочевидні залежності.** Дивлячись на компонент, не видно, звідки в його шаблоні береться `<app-lesson-card>` — це знає лише модуль.
- **«Спільні модулі»** (`SharedModule`) розросталися до сотень експортів і тягнули зайвий код у кожну сторінку.
- **Складніше ліниве завантаження** — довелося створювати окремий модуль на кожну ліниво завантажувану частину.
- **Вищий поріг входу**: новачкові треба одразу пояснювати дві паралельні системи — компоненти і модулі.

### Standalone-компоненти

**Standalone-компонент** (автономний компонент) сам оголошує свої залежності в полі `imports` і не потребує модуля. Він з'явився у версії 14, став стабільним у 15, за замовчуванням для нових проєктів — з 17, а з версії 19 прапорець `standalone: true` писати вже не треба: це поведінка за замовчуванням.

```ts
// Angular 14–18: прапорець треба було вказувати явно
@Component({
  standalone: true,
  selector: 'app-lesson-list',
  imports: [LessonCardComponent],
  templateUrl: './lesson-list.component.html',
})
export class LessonListComponent {}

// Angular 19+: standalone за замовчуванням
@Component({
  selector: 'app-lesson-list',
  imports: [LessonCard],
  templateUrl: './lesson-list.html',
})
export class LessonList {}
```

| | NgModule | Standalone |
|---|---|---|
| Де вказано залежності шаблону | У модулі (`declarations`, `imports`) | У самому компоненті (`imports`) |
| Запуск застосунку | `bootstrapModule(AppModule)` | `bootstrapApplication(App, appConfig)` |
| Провайдери глобальних сервісів | `imports: [HttpClientModule]` | `providers: [provideHttpClient()]` |
| Маршрути | `RouterModule.forRoot(routes)` | `provideRouter(routes)` |
| Ліниве завантаження | `loadChildren` → модуль | `loadComponent` → компонент |

:::tip[Чи можна сьогодні зустріти NgModule]
Так, і часто: величезна кількість корпоративних проєктів написана на версіях 8–16. Крім того, деякі бібліотеки досі експортують модулі (наприклад, `FormsModule`, `ReactiveFormsModule`) — їх просто додають в `imports` standalone-компонента. Для переведення старого проєкту є автоматична міграція: `ng generate @angular/core:standalone`.
:::

Отже, у назві теми «модулі» сьогодні означають дві речі: **NgModule** — історичний механізм Angular, і **ES-модулі** (`import`/`export`) — звичайні модулі JavaScript, з яких складається будь-який сучасний проєкт.

## 10. Запуск застосунку: `main.ts` і `app.config.ts`

Сучасний застосунок запускається функцією `bootstrapApplication`, яка отримує кореневий компонент і конфігурацію:

```ts title="src/main.ts"
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

```ts title="src/app/app.config.ts"
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideHttpClient, withFetch } from '@angular/common/http';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),               // глобальна обробка помилок
    provideRouter(routes, withComponentInputBinding()),  // маршрутизатор
    provideHttpClient(withFetch()),                      // HttpClient на основі fetch
  ],
};
```

Функції `provide...()` реєструють у кореневому інжекторі сервіси фреймворку. Додаткові можливості вмикаються функціями `with...()` — це називається **конфігурація через функції** (functional providers) і повністю замінює старі `RouterModule.forRoot()` та `HttpClientModule`.

Послідовність запуску:

```text
index.html (<app-root>)
   └─► main.ts: bootstrapApplication(App, appConfig)
         ├─► створюється кореневий інжектор з providers з appConfig
         ├─► Angular знаходить <app-root> і створює компонент App
         └─► App рендерить свій шаблон → дочірні компоненти → ... → готова сторінка
```

:::note[Залежно від версії]
У проєктах, створених на Angular 20, в `app.config.ts` ви також побачите `provideZonelessChangeDetection()` або `provideZoneChangeDetection({ eventCoalescing: true })` — це вибір механізму виявлення змін (див. наступний розділ). В Angular 21+ режим без Zone.js діє за замовчуванням, тому окремий рядок не потрібен.
:::

## 11. Сигнали і виявлення змін — коротко

### Проблема: як дізнатися, що дані змінилися

Будь-який фреймворк мусить вирішити задачу: дані змінилися — які частини DOM оновити? У React ви явно викликаєте `setState`, і React перерендерює компонент. Angular історично йшов іншим шляхом.

**Zone.js** — бібліотека, яка «перехоплює» всі асинхронні події браузера (кліки, таймери, HTTP-відповіді) і після кожної повідомляє Angular: «щось могло змінитися». Angular тоді **перевіряє все дерево компонентів** (change detection) і оновлює DOM там, де значення відрізняються. Це зручно — можна просто змінити поле класу `this.count++`, — але неефективно у великих застосунках і робить поведінку «магічною».

### Сигнали

**Сигнал** (signal) — обгортка над значенням, яка **сама повідомляє**, коли значення змінюється. Angular точно знає, які шаблони читають сигнал, і оновлює лише їх.

```ts
import { signal, computed, effect } from '@angular/core';

const count = signal(0);                       // записуваний сигнал
const double = computed(() => count() * 2);    // похідний сигнал (лише читання)

effect(() => {                                  // побічний ефект: виконається при кожній зміні count
  console.log(`count = ${count()}, double = ${double()}`);
});

count();                // 0 — щоб прочитати сигнал, його ВИКЛИКАЮТЬ як функцію
count.set(5);           // записати нове значення
count.update(c => c + 1); // обчислити нове значення з попереднього → 6
```

| API | Призначення | Аналог у React |
|---|---|---|
| `signal(initial)` | Стан, який можна змінювати (`set`, `update`) | `useState` |
| `computed(() => ...)` | Значення, що обчислюється з інших сигналів і кешується | `useMemo` |
| `effect(() => ...)` | Код, що виконується при зміні сигналів, які він читає | `useEffect` |
| `input()`, `output()`, `model()` | Вхідні дані, події та двостороннє зв'язування компонента | Пропси, колбеки |

На відміну від `useEffect`, **масив залежностей не потрібен**: Angular сам відстежує, які сигнали прочитано всередині `computed` чи `effect`.

Приклад у компоненті:

```ts title="src/app/counter/counter.ts"
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <p>Відвідано пар: {{ visited() }} з {{ total }}</p>
    <p>Відвідуваність: {{ percent() }}%</p>
    <button (click)="visit()" [disabled]="visited() === total">Я був на парі</button>
  `,
})
export class Counter {
  protected readonly total = 14;
  protected readonly visited = signal(0);
  protected readonly percent = computed(() => Math.round((this.visited() / this.total) * 100));

  protected visit(): void {
    this.visited.update(v => v + 1);
  }
}
```

:::caution[Не забувайте дужки]
У шаблоні треба писати `{{ visited() }}`, а не `{{ visited }}`. Без дужок ви виведете саму функцію-сигнал (у вигляді рядка `[Signal: 0]` або подібного), а не її значення.
:::

### Zoneless — майбутнє (і вже теперішнє)

Завдяки сигналам Angular може працювати **без Zone.js** (zoneless): оновлення DOM запускаються, коли змінюється сигнал, спрацьовує подія в шаблоні або завершується асинхронний пайп. Це дає менший бандл, кращу продуктивність і передбачувану поведінку. З Angular 21 нові проєкти створюються в zoneless-режимі за замовчуванням, тому **стан компонентів ми одразу зберігатимемо в сигналах**.

Як працюють `computed`, `effect`, `linkedSignal`, `toSignal` і як сигнали взаємодіють з RxJS — розберемо поступово протягом модуля.

## Підсумки

- **Angular** — повноцінний фреймворк від Google на TypeScript, що містить «у коробці» маршрутизацію, форми, HTTP-клієнт, DI, інструменти тестування і Angular CLI.
- **AngularJS** (1.x) і **Angular** (2+) — різні, несумісні фреймворки. Нові мажорні версії Angular виходять кожні пів року, оновлення автоматизоване через `ng update`.
- На відміну від React (бібліотека + JSX), Angular використовує **класи з декораторами** і **HTML-шаблони** з власним синтаксисом.
- Архітектура: **компоненти** (інтерфейс), **шаблони** (розмітка з прив'язками), **директиви і пайпи** (поведінка й форматування), **сервіси** (дані й логіка), **DI** (створення і роздача сервісів), **маршрутизатор** (URL ↔ сторінка).
- **NgModule** — історичний механізм групування; сучасні **standalone-компоненти** самі оголошують залежності в `imports`, а застосунок запускається через `bootstrapApplication` з `appConfig`.
- **Сигнали** (`signal`, `computed`, `effect`) — реактивні значення, які точно повідомляють Angular, що змінилося; на них побудовано zoneless-режим.

## Контрольні питання

1. Чим фреймворк відрізняється від бібліотеки? Що таке інверсія керування?
2. Які можливості Angular надає «з коробки», а для яких у React потрібні сторонні пакети?
3. Чим AngularJS відрізняється від Angular? Як розпізнати код для AngularJS?
4. Як часто виходять нові версії Angular і як оновити проєкт до нової версії?
5. Назвіть три поля метаданих `@Component` і поясніть їх призначення.
6. Що станеться, якщо використати дочірній компонент у шаблоні, але не додати його в `imports`?
7. Що таке сервіс і навіщо потрібне впровадження залежностей? Наведіть дві переваги DI.
8. Чим `inject(Schedule)` відрізняється від `new Schedule()`?
9. Які проблеми NgModule розв'язують standalone-компоненти? Яка функція замінила `bootstrapModule`?
10. Що таке сигнал? Як прочитати і як змінити його значення? Чим `computed` відрізняється від `signal`?
11. Що таке Zone.js і чому Angular переходить на zoneless-режим?

## Домашнє завдання

1. Встановіть (або оновіть) **Node.js LTS** і перевірте `node -v`. Встановіть Angular CLI: `npm install -g @angular/cli` і виконайте `ng version`. Скриншот результату принесіть на практичну — на ній ми створимо проєкт «TaskFlow».
2. Перегляньте розділ **Essentials** на [angular.dev](https://angular.dev/essentials) (компоненти, сигнали, шаблони). Запишіть три речі, які вам здалися схожими на React, і три — які відрізняються.
3. Напишіть (на папері або в редакторі) компонент `Greeting` з полем-сигналом `name` і шаблоном, що виводить «Вітаю, {{ name() }}!», та кнопкою, яка змінює ім'я. Порівняйте з аналогічним React-компонентом на `useState`.
4. Знайдіть на GitHub будь-який Angular-проєкт і визначте, чи використовує він NgModule, чи standalone-компоненти. За якими ознаками ви це визначили?

**Що здати:** скриншот `ng version`, письмове порівняння з пункту 2 і код компонента `Greeting`.
