---
title: "Дослідження життєвого циклу компонентів"
description: "Досліджуємо життєвий цикл компонентів на проєкті TaskFlow: журнал хуків у консолі, годинник і таймер дедлайну з ngOnInit/ngOnDestroy та DestroyRef, ngOnChanges у TaskCard, afterNextRender для автофокусу у формі та порівняння класичних хуків з effect і computed."
type: practice
pair: 12
topic: 109
---

## Мета роботи

- На власні очі побачити порядок виклику хуків життєвого циклу (lifecycle hooks) Angular і зрозуміти, що запускає кожен із них.
- Навчитися запускати і правильно зупиняти таймери: `ngOnInit` / `ngOnDestroy`, `DestroyRef`, `toSignal` з RxJS.
- Відтворити і виправити витік пам'яті (memory leak) через незупинений `setInterval`.
- Створити компонент `DeadlineTimer`, що показує, скільки часу залишилося до дедлайну завдання.
- Використати `ngOnChanges` у `TaskCard`, щоб реагувати на зміну вхідних даних, і побачити, чому важлива незмінність (immutability) об'єктів.
- Застосувати `afterNextRender` для роботи з DOM після рендеру (автофокус у формі).
- Порівняти класичні хуки з реактивним підходом на сигналах: `computed`, `effect`.

## Що потрібно

- Проєкт `taskflow` у стані після практичної 10. Коротко про стартовий стан:
  - маршрути `/tasks`, `/tasks/:id`, `/tasks/new`, `/about`, `/stats` (lazy loading через `loadComponent`) і `**` (сторінка 404) у `app.routes.ts`; у `app.config.ts` — `provideRouter(routes, withComponentInputBinding())` і `provideHttpClient(withFetch(), withInterceptors([...]))`;
  - `TaskService` (`providedIn: 'root'`) працює з `https://dummyjson.com/todos` через `HttpClient` і зберігає список у сигналі; до кожного завдання локально додаються поля `priority` і `dueDate`;
  - сторінка `/tasks/new` містить реактивну форму (`FormBuilder`, валідатори, власний валідатор «дата не в минулому») і захищена гардом `canDeactivate`;
  - компонент `TaskCard` отримує завдання через `input.required<Task>()` і повідомляє про дії через `output()`; у шаблоні використовуються `PriorityLabelPipe` і директива `HighlightOverdue`;
  - `TaskList` має фільтр «усі / активні / виконані» на сигналах.
- Node.js LTS, Angular CLI, VS Code з розширенням **Angular Language Service**.
- Розширення браузера **Angular DevTools** (Chrome Web Store / Firefox Add-ons).
- Конспект лекції 11 «Життєвий цикл компонентів».

:::note[Якщо ваші назви відрізняються]
У прикладах використано такі шляхи: `src/app/components/task-card/task-card.ts`, `src/app/components/task-form/task-form.ts`, `src/app/services/task.service.ts`. Якщо у вас файли або класи названі інакше (наприклад, `TaskFormComponent` або окрема сторінка-обгортка для `/tasks/new`), просто підставляйте свої назви — суть кроків від цього не зміниться.
:::

## Короткі теоретичні відомості

Кожен компонент Angular проходить шлях від створення до знищення. На ключових етапах фреймворк викликає **хуки життєвого циклу** — методи з визначеними назвами, які ви можете реалізувати в класі.

| Хук | Коли викликається | Типове застосування |
|---|---|---|
| `constructor` | Створення екземпляра класу (це не хук Angular, а звичайний конструктор TS) | `inject()`, створення сигналів, `effect`, `afterNextRender` |
| `ngOnChanges(changes)` | Перед `ngOnInit` і щоразу, коли змінилося значення вхідної властивості, прив'язаної в шаблоні батька | Реакція на зміну конкретного input з доступом до попереднього значення |
| `ngOnInit` | Один раз, після першого `ngOnChanges` | Початкове налаштування, що залежить від input; запуск таймерів, підписок |
| `ngDoCheck` | Під час кожної перевірки змін (change detection) цього компонента | Власна перевірка змін (рідко потрібна) |
| `ngAfterContentInit` / `ngAfterContentChecked` | Після першої / кожної перевірки спроєктованого вмісту (`<ng-content>`) | Доступ до `contentChild` |
| `ngAfterViewInit` / `ngAfterViewChecked` | Після першої / кожної перевірки власного шаблону та дочірніх компонентів | Доступ до `viewChild`, сторонні DOM-бібліотеки |
| `ngOnDestroy` | Безпосередньо перед знищенням компонента | Звільнення ресурсів: таймери, підписки, обробники подій |

Окремо від хуків компонента існують **функції рендеру** `afterNextRender` і `afterEveryRender` (раніше `afterRender`): вони виконуються після того, як Angular оновив DOM **усього застосунку**, і лише в браузері (не на сервері під час SSR).

Сучасний Angular усе частіше замінює хуки сигналами: `computed` замість перерахунку в `ngOnChanges`, `effect` для побічних ефектів, `DestroyRef` замість `ngOnDestroy`. Але хуки нікуди не зникли — ви зустрінете їх у будь-якому реальному проєкті, тож розуміти їх обов'язково.

## Хід роботи

### Крок 1. Підготовка

Переконайтеся, що проєкт запускається і робочий каталог чистий:

```bash
cd taskflow
git status
ng serve -o
```

Відкрийте застосунок, перейдіть на `/tasks`, переконайтеся, що список завантажується з DummyJSON. Відкрийте DevTools (F12) → **Console** — протягом усієї роботи ми будемо стежити за консоллю.

Створіть окрему гілку для цієї роботи:

```bash
git switch -c p12-lifecycle
```

### Крок 2. Утиліта журналу хуків

Щоб розрізняти повідомлення від різних компонентів, напишемо маленьку функцію, яка виводить у консоль час, джерело і назву хука різними кольорами.

```ts title="src/app/utils/log-hook.ts"
/** Глобальний вимикач: поставте false, щоб прибрати журнал з консолі. */
export const LOG_HOOKS = true;

const colors: Record<string, string> = {
  constructor: '#6b7280',
  ngOnChanges: '#d97706',
  ngOnInit: '#16a34a',
  ngDoCheck: '#9ca3af',
  ngAfterContentInit: '#0891b2',
  ngAfterContentChecked: '#67e8f9',
  ngAfterViewInit: '#4f46e5',
  ngAfterViewChecked: '#a5b4fc',
  ngOnDestroy: '#dc2626',
};

/**
 * Виводить у консоль рядок на кшталт:
 * [14:05:31.207] LifecycleDemo → ngOnInit
 */
export function logHook(source: string, hook: string, details?: unknown): void {
  if (!LOG_HOOKS) return;

  const now = new Date();
  const time =
    now.toLocaleTimeString('uk-UA', { hour12: false }) +
    '.' +
    String(now.getMilliseconds()).padStart(3, '0');
  const color = colors[hook] ?? '#e11d48';

  console.log(`%c[${time}] ${source} → ${hook}`, `color: ${color}; font-weight: 600`, details ?? '');
}
```

- `%c` у рядку `console.log` означає «застосувати CSS із наступного аргументу» — так повідомлення стають кольоровими;
- `details` — довільні додаткові дані (об'єкт `SimpleChanges`, значення сигналу тощо).

### Крок 3. Компонент-«лабораторія» з усіма хуками

Створимо навчальний компонент, який реалізує **всі** хуки і нічого корисного не робить — лише пише журнал.

```bash
ng generate component components/lifecycle-demo
```

```ts title="src/app/components/lifecycle-demo/lifecycle-demo.ts"
import {
  AfterContentChecked,
  AfterContentInit,
  AfterViewChecked,
  AfterViewInit,
  Component,
  DoCheck,
  OnChanges,
  OnDestroy,
  OnInit,
  SimpleChanges,
  input,
} from '@angular/core';
import { logHook } from '../../utils/log-hook';

@Component({
  selector: 'app-lifecycle-demo',
  templateUrl: './lifecycle-demo.html',
  styleUrl: './lifecycle-demo.scss',
})
export class LifecycleDemo
  implements
    OnChanges,
    OnInit,
    DoCheck,
    AfterContentInit,
    AfterContentChecked,
    AfterViewInit,
    AfterViewChecked,
    OnDestroy
{
  readonly count = input(0);
  readonly label = input('demo');

  constructor() {
    // Input ще не встановлено батьком — побачимо значення за замовчуванням
    logHook(this.name, 'constructor', `count() = ${this.count()}`);
  }

  private get name(): string {
    return `LifecycleDemo(${this.label()})`;
  }

  ngOnChanges(changes: SimpleChanges): void {
    logHook(this.name, 'ngOnChanges', changes);
  }

  ngOnInit(): void {
    logHook(this.name, 'ngOnInit', `count() = ${this.count()}`);
  }

  ngDoCheck(): void {
    logHook(this.name, 'ngDoCheck');
  }

  ngAfterContentInit(): void {
    logHook(this.name, 'ngAfterContentInit');
  }

  ngAfterContentChecked(): void {
    logHook(this.name, 'ngAfterContentChecked');
  }

  ngAfterViewInit(): void {
    logHook(this.name, 'ngAfterViewInit');
  }

  ngAfterViewChecked(): void {
    logHook(this.name, 'ngAfterViewChecked');
  }

  ngOnDestroy(): void {
    logHook(this.name, 'ngOnDestroy');
  }
}
```

Зверніть увагу: інтерфейси `OnInit`, `OnDestroy` тощо **не обов'язкові** — Angular викличе метод `ngOnInit` і без `implements OnInit`. Але інтерфейси дають перевірку TypeScript: якщо помилитися в назві (`ngOninit`), компілятор це підкаже.

```html title="src/app/components/lifecycle-demo/lifecycle-demo.html"
<div class="demo">
  <p class="demo__title">Компонент «{{ label() }}»</p>
  <p>Лічильник, отриманий від батька: <strong>{{ count() }}</strong></p>

  <div class="demo__content">
    <!-- Сюди потрапить вміст між тегами <app-lifecycle-demo>...</app-lifecycle-demo> -->
    <ng-content />
  </div>
</div>
```

```scss title="src/app/components/lifecycle-demo/lifecycle-demo.scss"
.demo {
  padding: 16px;
  border: 2px dashed var(--color-primary, #4f46e5);
  border-radius: 12px;

  &__title {
    margin: 0 0 8px;
    font-weight: 700;
  }

  &__content {
    margin-top: 12px;
    padding: 8px 12px;
    border-radius: 8px;
    background-color: #eef2ff;
  }
}
```

### Крок 4. Сторінка /lab і перші спостереження

Створіть сторінку, яка керує демо-компонентом:

```bash
ng generate component pages/lifecycle-lab
```

```ts title="src/app/pages/lifecycle-lab/lifecycle-lab.ts"
import { Component, signal } from '@angular/core';
import { LifecycleDemo } from '../../components/lifecycle-demo/lifecycle-demo';

@Component({
  selector: 'app-lifecycle-lab',
  imports: [LifecycleDemo],
  templateUrl: './lifecycle-lab.html',
  styleUrl: './lifecycle-lab.scss',
})
export class LifecycleLab {
  protected readonly count = signal(0);
  protected readonly visible = signal(true);

  protected increment(): void {
    this.count.update((c) => c + 1);
  }

  protected toggle(): void {
    this.visible.update((v) => !v);
  }

  /** Подія, яка нічого не змінює, але все одно запускає перевірку змін */
  protected noop(): void {}
}
```

```html title="src/app/pages/lifecycle-lab/lifecycle-lab.html"
<section class="lab">
  <h1>Лабораторія життєвого циклу</h1>
  <p class="lab__hint">Відкрийте консоль (F12) і натискайте кнопки по черзі.</p>

  <div class="lab__controls">
    <button type="button" class="btn btn--primary" (click)="increment()">count + 1</button>
    <button type="button" class="btn btn--secondary" (click)="toggle()">
      {{ visible() ? 'Знищити компонент' : 'Створити компонент' }}
    </button>
    <button type="button" class="btn btn--secondary" (click)="noop()">Подія без змін</button>
  </div>

  @if (visible()) {
    <app-lifecycle-demo [count]="count()" label="A">
      <p>Це спроєктований вміст (content projection).</p>
    </app-lifecycle-demo>
  }
</section>
```

```scss title="src/app/pages/lifecycle-lab/lifecycle-lab.scss"
.lab {
  display: grid;
  gap: 16px;
  padding: 24px 0;

  &__hint {
    color: var(--color-muted, #6b7280);
  }

  &__controls {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
}
```

Додайте lazy-маршрут перед маршрутом `**` (він має бути останнім):

```ts title="src/app/app.routes.ts (фрагмент)"
{
  path: 'lab',
  title: 'Лабораторія хуків',
  loadComponent: () =>
    import('./pages/lifecycle-lab/lifecycle-lab').then((m) => m.LifecycleLab),
},
{ path: '**', component: NotFoundPage },
```

І посилання в навігації шапки:

```html title="src/app/components/header/header.html (фрагмент)"
<a routerLink="/lab" routerLinkActive="active">Хуки</a>
```

Перейдіть на `/lab`, **очистіть консоль** (іконка 🚫 або `Ctrl+L`) і оновіть сторінку. Ви маєте побачити приблизно таку послідовність:

```text
[14:05:31.200] LifecycleDemo(demo) → constructor   count() = 0
[14:05:31.201] LifecycleDemo(A) → ngOnChanges      {count: SimpleChange, label: SimpleChange}
[14:05:31.201] LifecycleDemo(A) → ngOnInit         count() = 0
[14:05:31.201] LifecycleDemo(A) → ngDoCheck
[14:05:31.202] LifecycleDemo(A) → ngAfterContentInit
[14:05:31.202] LifecycleDemo(A) → ngAfterContentChecked
[14:05:31.203] LifecycleDemo(A) → ngAfterViewInit
[14:05:31.203] LifecycleDemo(A) → ngAfterViewChecked
```

Проаналізуйте:

1. У **конструкторі** `label()` ще дорівнює `'demo'`, тобто значенню за замовчуванням: батько ще не передав `label="A"`. Тому код, що залежить від input, у конструкторі писати не можна.
2. `ngOnChanges` викликається **до** `ngOnInit`. Розгорніть об'єкт `SimpleChanges` у консолі: для кожного input є `previousValue` (`undefined`), `currentValue` і `firstChange: true`.
3. Хуки `...Content...` йдуть раніше за `...View...`: спочатку Angular обробляє вміст, який передав батько, потім — власний шаблон компонента.

:::tip[Чому деякі рядки можуть повторюватися]
У режимі розробки Angular іноді виконує додаткові цикли перевірки змін (наприклад, після завантаження даних або навігації). Тому `ngDoCheck` / `ngAfter...Checked` можуть з'явитися кілька разів поспіль — це нормально. Важливий **порядок**, а не кількість.
:::

### Крок 5. Експерименти з лабораторією

Виконайте три експерименти й заповніть у зошиті таблицю «Дія → які хуки викликались».

**Експеримент А.** Натисніть **count + 1**:

```text
LifecycleDemo(A) → ngOnChanges       {count: SimpleChange}
LifecycleDemo(A) → ngDoCheck
LifecycleDemo(A) → ngAfterContentChecked
LifecycleDemo(A) → ngAfterViewChecked
```

`ngOnChanges` спрацював, бо змінилося значення, прив'язане через `[count]`. У `SimpleChanges` є лише `count` (`label` не змінився), а `firstChange` тепер `false`. Хуки `...Init` **не повторюються** — вони одноразові.

**Експеримент Б.** Натисніть **Подія без змін**:

```text
LifecycleDemo(A) → ngDoCheck
LifecycleDemo(A) → ngAfterContentChecked
LifecycleDemo(A) → ngAfterViewChecked
```

Обробник `(click)` у шаблоні змусив Angular перевірити компоненти, але жоден input не змінився — тому `ngOnChanges` не викликано. Висновок: `ngDoCheck` і `...Checked` викликаються **часто**, тому важкий код у них писати не можна.

**Експеримент В.** Натисніть **Знищити компонент**, потім **Створити компонент**:

```text
LifecycleDemo(A) → ngOnDestroy
LifecycleDemo(demo) → constructor   count() = 0
LifecycleDemo(A) → ngOnChanges      {count: SimpleChange, label: SimpleChange}
LifecycleDemo(A) → ngOnInit         count() = 5
...
```

Блок `@if` повністю знищує компонент і створює **новий екземпляр** — знову з конструктором і всіма `...Init`-хуками. Якщо перед знищенням лічильник був 5, новий компонент у `ngOnInit` одразу має `count() = 5` (значення зберігає і передає батько), але все, що компонент зберігав усередині себе, втрачено.

:::note[Angular DevTools]
Відкрийте вкладку **Angular** у DevTools. У дереві компонентів (**Components**) видно `LifecycleLab` → `LifecycleDemo`; виділіть його — праворуч з'являться значення inputs. Натисніть кілька разів «Знищити / Створити» — вузол зникатиме і з'являтиметься в дереві. На вкладці **Profiler** натисніть запис і клацніть **count + 1**: профайлер покаже цикл перевірки змін і час, витрачений на кожен компонент і хук.
:::

### Крок 6. Компонент Clock: ngOnInit і ngOnDestroy

Тепер корисний компонент — годинник у шапці TaskFlow.

```bash
ng generate component components/clock
```

```ts title="src/app/components/clock/clock.ts"
import { Component, OnDestroy, OnInit, signal } from '@angular/core';
import { DatePipe } from '@angular/common';
import { logHook } from '../../utils/log-hook';

@Component({
  selector: 'app-clock',
  imports: [DatePipe],
  template: `
    <time class="clock" [attr.datetime]="now().toISOString()">
      {{ now() | date: 'HH:mm:ss' }}
    </time>
  `,
  styles: `
    .clock {
      font-variant-numeric: tabular-nums; /* цифри однакової ширини — текст не «стрибає» */
      color: var(--color-muted, #6b7280);
    }
  `,
})
export class Clock implements OnInit, OnDestroy {
  protected readonly now = signal(new Date());
  private intervalId?: ReturnType<typeof setInterval>;

  ngOnInit(): void {
    logHook('Clock', 'ngOnInit', 'запускаємо setInterval');
    this.intervalId = setInterval(() => {
      this.now.set(new Date());
      logHook('Clock', 'tick');
    }, 1000);
  }

  ngOnDestroy(): void {
    logHook('Clock', 'ngOnDestroy', 'зупиняємо setInterval');
    clearInterval(this.intervalId);
  }
}
```

- `ReturnType<typeof setInterval>` — тип ідентифікатора таймера; так код однаково компілюється і з типами браузера, і з типами Node.js.
- Значення зберігаємо в сигналі `now`, тому шаблон оновлюється автоматично щосекунди — і в застосунку із zone.js, і в zoneless-застосунку.

Додайте годинник у шапку (не забудьте `imports: [..., Clock]` у класі `Header`):

```html title="src/app/components/header/header.html (фрагмент)"
<app-clock />
```

А також — на сторінку лабораторії всередину `@if`, щоб його можна було знищувати:

```html title="src/app/pages/lifecycle-lab/lifecycle-lab.html (фрагмент)"
@if (visible()) {
  <app-lifecycle-demo [count]="count()" label="A">
    <p>Це спроєктований вміст (content projection).</p>
    <app-clock />
  </app-lifecycle-demo>
}
```

(додайте `Clock` до `imports` компонента `LifecycleLab`).

Перевірте: у консолі щосекунди з'являються два рядки `Clock → tick` (один годинник у шапці, другий — у лабораторії). Натисніть «Знищити компонент» — залишиться лише один `tick` на секунду.

### Крок 7. Відтворюємо витік пам'яті

Тимчасово закоментуйте зупинку таймера:

```ts title="src/app/components/clock/clock.ts (тимчасово!)"
ngOnDestroy(): void {
  logHook('Clock', 'ngOnDestroy', 'зупиняємо setInterval');
  // clearInterval(this.intervalId);
}
```

Тепер на сторінці `/lab` натисніть «Знищити / Створити» 5 разів поспіль. Подивіться в консоль: замість двох рядків `tick` на секунду їх стало сім і більше. Компоненти давно знищені й не видні на сторінці, але їхні таймери працюють, тримають у пам'яті екземпляри класів і змінюють сигнали, які вже ніхто не показує. Це і є **витік пам'яті**.

Перейдіть на `/tasks` — «осиротілі» таймери все одно тікають: навігація теж знищує компоненти сторінки, але не зупиняє чужі `setInterval`.

:::danger[Правило]
Усе, що компонент запустив (таймер, підписку, обробник на `window` чи `document`, WebSocket), він зобов'язаний зупинити під час знищення. Angular автоматично прибирає лише те, що створено в шаблоні: прив'язки, обробники `(click)`, дочірні компоненти.
:::

Поверніть `clearInterval` і переконайтеся, що після кількох «Знищити / Створити» знову лише два `tick` на секунду. Оновіть сторінку, щоб зупинити старі таймери.

### Крок 8. Те саме через DestroyRef і RxJS

Сучасний Angular пропонує спосіб прибирати ресурси без `ngOnDestroy` — сервіс `DestroyRef`. Його можна отримати через `inject()` у конструкторі, а функцію очищення зареєструвати поруч із кодом, що створює ресурс:

```ts title="src/app/components/clock/clock.ts (версія 2)"
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { DatePipe } from '@angular/common';
import { logHook } from '../../utils/log-hook';

@Component({
  selector: 'app-clock',
  imports: [DatePipe],
  template: `
    <time class="clock" [attr.datetime]="now().toISOString()">
      {{ now() | date: 'HH:mm:ss' }}
    </time>
  `,
  styles: `
    .clock {
      font-variant-numeric: tabular-nums;
      color: var(--color-muted, #6b7280);
    }
  `,
})
export class Clock {
  protected readonly now = signal(new Date());

  constructor() {
    const id = setInterval(() => this.now.set(new Date()), 1000);

    // Запуск і зупинка — в одному місці коду
    inject(DestroyRef).onDestroy(() => {
      clearInterval(id);
      logHook('Clock', 'onDestroy (DestroyRef)');
    });
  }
}
```

Переваги: створення і звільнення ресурсу стоять поруч, тому про `clearInterval` важко забути; такий код легко винести в окрему функцію і використати в кількох компонентах. Годиннику не потрібні inputs, тому таймер можна запускати прямо в конструкторі.

Третій варіант — потік RxJS `interval`, перетворений на сигнал. `toSignal` сам відпишеться, коли компонент буде знищено:

```ts title="src/app/components/clock/clock.ts (версія 3, фрагмент)"
import { toSignal } from '@angular/core/rxjs-interop';
import { interval, map } from 'rxjs';

export class Clock {
  protected readonly now = toSignal(interval(1000).pipe(map(() => new Date())), {
    initialValue: new Date(),
  });
}
```

Для підписок, які ви робите вручну через `.subscribe()`, є оператор `takeUntilDestroyed()` (ви вже використовували його на практичній 8). Порівняйте три підходи:

| Підхід | Де запускаємо | Де зупиняємо | Коли зручно |
|---|---|---|---|
| `ngOnInit` + `ngOnDestroy` | `ngOnInit` | `ngOnDestroy` | Класичний код, потрібні inputs під час запуску |
| `DestroyRef.onDestroy` | Конструктор (або будь-де в injection context) | Колбек поруч із запуском | Таймери, обробники подій, сторонні бібліотеки |
| `toSignal` / `takeUntilDestroyed` | Конструктор | Автоматично | Потоки RxJS, `HttpClient` |

Залиште в проєкті версію 2 або 3 — на ваш вибір.

### Крок 9. Таймер дедлайну DeadlineTimer

Тепер застосуємо знання в TaskFlow: у картці завдання покажемо, скільки часу лишилося до дедлайну. Спочатку — чиста функція форматування тривалості (її легко буде протестувати на практичній 14):

```ts title="src/app/utils/format-duration.ts"
const MINUTE = 60_000;
const HOUR = 60 * MINUTE;
const DAY = 24 * HOUR;

/**
 * Перетворює кількість мілісекунд на людський текст.
 * formatDuration(3 * DAY + 5 * HOUR) → «3 д 5 год»
 * formatDuration(2 * HOUR + 15 * MINUTE + 9000) → «02:15:09»
 */
export function formatDuration(ms: number): string {
  const abs = Math.abs(ms);

  if (abs >= DAY) {
    const days = Math.floor(abs / DAY);
    const hours = Math.floor((abs % DAY) / HOUR);
    return hours > 0 ? `${days} д ${hours} год` : `${days} д`;
  }

  const h = Math.floor(abs / HOUR);
  const m = Math.floor((abs % HOUR) / MINUTE);
  const s = Math.floor((abs % MINUTE) / 1000);
  return [h, m, s].map((n) => String(n).padStart(2, '0')).join(':');
}

export { DAY };
```

```bash
ng generate component components/deadline-timer
```

```ts title="src/app/components/deadline-timer/deadline-timer.ts"
import {
  ChangeDetectionStrategy,
  Component,
  DestroyRef,
  OnInit,
  computed,
  inject,
  input,
  signal,
} from '@angular/core';
import { DAY, formatDuration } from '../../utils/format-duration';
import { logHook } from '../../utils/log-hook';

@Component({
  selector: 'app-deadline-timer',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <span
      class="deadline"
      [class.deadline--soon]="soon()"
      [class.deadline--overdue]="overdue()"
      [attr.title]="'Дедлайн: ' + deadline()"
    >
      ⏱ {{ label() }}
    </span>
  `,
  styleUrl: './deadline-timer.scss',
})
export class DeadlineTimer implements OnInit {
  /** Дата у форматі YYYY-MM-DD (так її зберігає форма TaskFlow) */
  readonly deadline = input.required<string>();

  private readonly destroyRef = inject(DestroyRef);
  private readonly now = signal(Date.now());

  /** Дедлайн — кінець указаного дня за місцевим часом */
  private readonly msLeft = computed(
    () => new Date(`${this.deadline()}T23:59:59`).getTime() - this.now(),
  );

  readonly overdue = computed(() => this.msLeft() < 0);
  readonly soon = computed(() => !this.overdue() && this.msLeft() < DAY);
  readonly label = computed(() =>
    this.overdue()
      ? `прострочено на ${formatDuration(this.msLeft())}`
      : `залишилось ${formatDuration(this.msLeft())}`,
  );

  ngOnInit(): void {
    // Тут input уже встановлено — можна, наприклад, не запускати таймер для далеких дат
    logHook('DeadlineTimer', 'ngOnInit', this.deadline());

    const id = setInterval(() => this.now.set(Date.now()), 1000);
    this.destroyRef.onDestroy(() => clearInterval(id));
  }
}
```

Зверніть увагу на поєднання підходів:

- **сигнали** `now`, `msLeft`, `label` описують, *що* показувати; `computed` перераховується сам, коли змінюється `deadline()` або `now()` — ніякого `ngOnChanges` для цього не потрібно;
- **хук** `ngOnInit` використано там, де потрібно прочитати input один раз під час запуску;
- **`DestroyRef`** гарантує зупинку таймера;
- `OnPush` — компонент перевіряється лише тоді, коли змінюються його inputs або сигнали, які читає шаблон. Для компонента, що тікає щосекунди, це суттєва економія.

```scss title="src/app/components/deadline-timer/deadline-timer.scss"
.deadline {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 999px;
  background-color: #f3f4f6;
  color: #374151;
  font-size: 0.8rem;
  font-variant-numeric: tabular-nums;

  &--soon {
    background-color: #fef3c7;
    color: #92400e;
  }

  &--overdue {
    background-color: #fee2e2;
    color: #b91c1c;
  }
}
```

Підключіть таймер у шаблоні `TaskCard` (і додайте `DeadlineTimer` до `imports` картки). Показуємо його лише для невиконаних завдань із дедлайном:

```html title="src/app/components/task-card/task-card.html (фрагмент)"
@if (task().dueDate && !task().completed) {
  <app-deadline-timer [deadline]="task().dueDate!" />
}
```

Оператор `!` після `dueDate` повідомляє TypeScript, що значення точно не `undefined` — ми щойно перевірили це в `@if`.

Перевірте на сторінці `/tasks`: у завдань із дедлайном сьогодні відлік іде щосекунди (`залишилось 07:42:13`), у майбутніх — `залишилось 3 д 7 год`, у прострочених — червона мітка. Позначте завдання виконаним — таймер зникне, а в консолі видно, що компонент `DeadlineTimer` знищено (можете додати `logHook` в колбек `onDestroy`).

:::tip[Немає завдань із дедлайном?]
Дані з DummyJSON не містять дедлайнів — ми додаємо їх локально. Створіть кілька завдань через форму `/tasks/new` з датами «сьогодні», «через 3 дні» і (тимчасово вимкнувши валідатор) «вчора», або в `TaskService` під час перетворення відповіді API задавайте `dueDate` для перших завдань випадково.
:::

### Крок 10. ngOnChanges у TaskCard

Хочемо, щоб картка ненадовго «підсвічувалася» зеленим, коли завдання **щойно** стало виконаним. Для цього потрібне попереднє значення — саме його дає `SimpleChanges`.

```ts title="src/app/components/task-card/task-card.ts (зміни)"
import { Component, OnChanges, SimpleChanges, input, output, signal } from '@angular/core';
import { logHook } from '../../utils/log-hook';
// ... інші імпорти без змін

export class TaskCard implements OnChanges {
  readonly task = input.required<Task>();
  readonly toggle = output<number>();
  readonly remove = output<number>();

  protected readonly justCompleted = signal(false);
  private flashTimer?: ReturnType<typeof setTimeout>;

  ngOnChanges(changes: SimpleChanges): void {
    const change = changes['task'];
    if (!change) return;

    logHook(`TaskCard #${this.task().id}`, 'ngOnChanges', {
      firstChange: change.firstChange,
      previous: change.previousValue,
      current: change.currentValue,
    });

    const wasDone = change.previousValue?.completed;
    const isDone = change.currentValue.completed;

    if (!change.firstChange && !wasDone && isDone) {
      this.justCompleted.set(true);
      clearTimeout(this.flashTimer);
      this.flashTimer = setTimeout(() => this.justCompleted.set(false), 1200);
    }
  }
}
```

- `ngOnChanges` працює і з сигнальними `input()`, і з класичними `@Input()`; ключ у `changes` — назва властивості;
- `firstChange` дозволяє не «блимати» картками під час першого рендеру списку;
- `clearTimeout` перед новим `setTimeout` — на випадок швидких повторних кліків.

У шаблоні додайте клас-модифікатор на кореневий елемент картки:

```html title="src/app/components/task-card/task-card.html (фрагмент)"
<article
  class="task-card"
  [class.done]="task().completed"
  [class.task-card--just-completed]="justCompleted()"
>
  <!-- ... -->
</article>
```

```scss title="src/app/components/task-card/task-card.scss (додати)"
.task-card--just-completed {
  animation: just-completed 1.2s ease-out;
}

@keyframes just-completed {
  0% {
    box-shadow: 0 0 0 0 rgb(22 163 74 / 0.6);
    background-color: #dcfce7;
  }
  100% {
    box-shadow: 0 0 0 12px rgb(22 163 74 / 0);
  }
}
```

Перевірте: позначте завдання виконаним — картка блимне зеленим, а в консолі з'явиться `TaskCard #… → ngOnChanges` з попереднім і поточним об'єктом.

### Крок 11. Чому ngOnChanges іноді «мовчить»

Angular порівнює inputs **за посиланням** (`===`). Якщо змінити властивість наявного об'єкта, посилання залишиться тим самим — і `ngOnChanges` не спрацює (а сигнал не повідомить про зміну). Знайдіть у `TaskService` (або в `TaskList`) код, що перемикає `completed`, і переконайтеся, що він створює **новий** об'єкт:

```ts title="src/app/services/task.service.ts (фрагмент)"
// ✅ ПРАВИЛЬНО: новий масив і новий об'єкт для зміненого завдання
toggle(id: number): void {
  this.tasks.update((list) =>
    list.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t)),
  );
}
```

Для експерименту тимчасово замініть на мутацію:

```ts title="❌ тимчасовий експеримент"
toggle(id: number): void {
  const task = this.tasks().find((t) => t.id === id);
  if (task) task.completed = !task.completed; // мутуємо об'єкт «на місці»
}
```

Клацніть на чекбокс: анімації немає, `ngOnChanges` у консолі немає, а закреслення може не з'явитися взагалі — інтерфейс розсинхронізувався з даними. Поверніть правильний варіант. Висновок той самий, що й у React: **дані в стані змінюємо лише незмінним способом**.

### Крок 12. Та сама логіка через effect

Логіку «щойно виконано» можна написати і без хука — через `effect`, який автоматично перезапускається, коли змінюється прочитаний у ньому сигнал:

```ts title="src/app/components/task-card/task-card.ts (альтернатива, для порівняння)"
import { effect } from '@angular/core';

export class TaskCard {
  readonly task = input.required<Task>();
  protected readonly justCompleted = signal(false);
  private prevCompleted?: boolean;

  constructor() {
    effect((onCleanup) => {
      const isDone = this.task().completed; // ← залежність effect
      if (this.prevCompleted === false && isDone) {
        this.justCompleted.set(true);
        const id = setTimeout(() => this.justCompleted.set(false), 1200);
        onCleanup(() => clearTimeout(id)); // виконається перед наступним запуском або при знищенні
      }
      this.prevCompleted = isDone;
    });
  }
}
```

Спробуйте обидва варіанти, а в проєкті залиште той, що здається вам зрозумілішим. Зведемо відмінності:

| | `ngOnChanges` | `effect` | `computed` |
|---|---|---|---|
| Реагує на | Зміну input з шаблону батька | Зміну будь-якого прочитаного сигналу | Зміну будь-якого прочитаного сигналу |
| Попереднє значення | Є (`previousValue`) | Потрібно зберігати самому | Немає |
| Повертає значення | Ні | Ні | Так — новий сигнал |
| Очищення | Окремо в `ngOnDestroy` | `onCleanup` всередині ефекту | Не потрібне |
| Типове використання | Старий код, потрібне попереднє значення | Побічні ефекти: `localStorage`, логування, сторонні бібліотеки | Похідні дані для шаблону |

:::caution[Не зловживайте effect]
Якщо вам потрібне **значення**, що обчислюється з інших сигналів (відфільтрований список, мітка дедлайну), — використовуйте `computed`. `effect`, який записує в один сигнал результат обчислення з іншого, — ознака того, що мав бути `computed`.
:::

### Крок 13. effect для збереження фільтра

Ось хороший приклад побічного ефекту: запам'ятаємо вибраний фільтр списку в `localStorage`, щоб після перезавантаження сторінки він залишався тим самим.

```ts title="src/app/components/task-list/task-list.ts (зміни)"
import { effect, signal } from '@angular/core';

const FILTER_KEY = 'taskflow.filter';

function readFilter(): TaskFilter {
  try {
    const saved = localStorage.getItem(FILTER_KEY);
    return saved === 'active' || saved === 'completed' ? saved : 'all';
  } catch {
    return 'all'; // приватний режим браузера або заборонене сховище
  }
}

export class TaskList {
  readonly filter = signal<TaskFilter>(readFilter());

  constructor() {
    effect(() => {
      const value = this.filter(); // залежність
      try {
        localStorage.setItem(FILTER_KEY, value);
      } catch {
        /* ігноруємо — це лише зручність */
      }
    });
  }
}
```

(`TaskFilter` — тип `'all' | 'active' | 'completed'` з практичної 4; у вас він може називатися інакше.)

Перевірте: виберіть «Виконані», оновіть сторінку — фільтр залишився. У DevTools → **Application → Local Storage** видно ключ `taskflow.filter`.

### Крок 14. afterNextRender: автофокус у формі

Коли користувач відкриває `/tasks/new`, курсор має одразу стояти в полі назви. Для цього потрібен доступ до DOM-елемента **після** того, як Angular його створив.

Позначте поле в шаблоні змінною `#titleInput`:

```html title="src/app/components/task-form/task-form.html (фрагмент)"
<input
  #titleInput
  id="todo"
  type="text"
  formControlName="todo"
  placeholder="Що потрібно зробити?"
/>
```

```ts title="src/app/components/task-form/task-form.ts (зміни)"
import { ElementRef, afterNextRender, viewChild } from '@angular/core';
import { logHook } from '../../utils/log-hook';

export class TaskForm {
  private readonly titleInput = viewChild.required<ElementRef<HTMLInputElement>>('titleInput');

  constructor() {
    // ... наявний код конструктора, якщо він є

    afterNextRender(() => {
      this.titleInput().nativeElement.focus();
      logHook('TaskForm', 'afterNextRender', 'фокус у полі назви');
    });
  }
}
```

- `viewChild.required(...)` — сигнальний запит до шаблону; значення доступне після створення view;
- `afterNextRender` реєструється в конструкторі (injection context) і виконується **один раз** після найближчого рендеру; є також `afterEveryRender` — після кожного;
- на сервері (SSR) функції рендеру не виконуються, тому всередині можна безпечно звертатися до `window`, `document`, `focus()`, вимірювати розміри елементів.

Порівняйте з класичним варіантом через хук:

```ts
ngAfterViewInit(): void {
  this.titleInput().nativeElement.focus();
}
```

У клієнтському застосунку обидва варіанти працюють. Різниця: `ngAfterViewInit` викликається після створення view **цього компонента** (і на сервері теж), а `afterNextRender` — після того, як DOM усього застосунку оновлено, і лише в браузері. Для роботи з DOM рекомендовано `afterNextRender`.

Перевірте: перейдіть на `/tasks/new` через навігацію — курсор одразу в полі назви, можна друкувати без кліку.

### Крок 15. Підсумкова перевірка і коміт

1. Перейдіть кілька разів між `/tasks`, `/about`, `/lab`, `/tasks/new`. У консолі має бути видно `ngOnDestroy` / `onDestroy` компонентів, що зникають, і не повинно накопичуватися зайвих `tick`.
2. Поставте `LOG_HOOKS = false` у `log-hook.ts` — консоль має стати чистою. Журнал знадобиться для налагодження, тож файл не видаляйте.
3. Виконайте збірку, щоб переконатися у відсутності помилок типів:

```bash
ng build
```

4. Зробіть коміт:

```bash
git add .
git commit -m "P12: lifecycle lab, Clock, DeadlineTimer, ngOnChanges, afterNextRender, effect"
```

**Результат роботи:** у TaskFlow є годинник у шапці, таймер дедлайну в картках, анімація «щойно виконано», автофокус у формі та збереження фільтра. Нові файли:

```text
src/app/
├── components/
│   ├── clock/clock.ts
│   ├── deadline-timer/
│   │   ├── deadline-timer.ts
│   │   └── deadline-timer.scss
│   └── lifecycle-demo/
│       ├── lifecycle-demo.ts
│       ├── lifecycle-demo.html
│       └── lifecycle-demo.scss
├── pages/
│   └── lifecycle-lab/
│       ├── lifecycle-lab.ts
│       ├── lifecycle-lab.html
│       └── lifecycle-lab.scss
└── utils/
    ├── format-duration.ts
    └── log-hook.ts
```

## Завдання для самостійного виконання

1. ★ Додайте в `LifecycleLab` другий екземпляр `<app-lifecycle-demo label="B" />` без прив'язки `[count]`. Натисніть «count + 1»: які хуки викликаються в компонента B і чому в нього немає `ngOnChanges`?
2. ★ На сторінці `/tasks/:id` (деталі завдання) теж виведіть `DeadlineTimer` — великим шрифтом під заголовком.
3. ★★ Зараз кожен `DeadlineTimer` створює власний `setInterval`. Для 30 карток це 30 таймерів. Створіть сервіс `NowService` (`providedIn: 'root'`) з одним сигналом `now`, який оновлюється раз на секунду, і використайте його в `DeadlineTimer` та `Clock` замість власних таймерів.
4. ★★ Додайте в шапку індикатор «онлайн / офлайн»: підпишіться на події `online` і `offline` об'єкта `window` у конструкторі компонента і зніміть обробники через `DestroyRef`. Перевірте у DevTools → **Network → Offline**.
5. ★★★ Створіть директиву `appAutoResize` для `<textarea>` (поле опису завдання), яка після кожного введення та після першого рендеру (`afterNextRender`) підлаштовує висоту поля під вміст (`el.style.height = el.scrollHeight + 'px'`).

## Контрольні питання

1. Назвіть хуки життєвого циклу компонента в порядку їх першого виклику.
2. Чому в конструкторі не можна покладатися на значення inputs? Що ви побачили в журналі лабораторії?
3. Коли викликається `ngOnChanges`, а коли ні? Що містить об'єкт `SimpleChanges`?
4. Чому `ngDoCheck` і `ngAfterViewChecked` небезпечно використовувати для важких обчислень?
5. Що станеться, якщо не зупинити `setInterval` у компоненті, який знищується? Як ви це перевірили?
6. Які три способи звільнення ресурсів ви використали на цій роботі? Чим `DestroyRef` зручніший за `ngOnDestroy`?
7. Чому зміна властивості об'єкта «на місці» (`task.completed = true`) не викликає `ngOnChanges`?
8. Чим `afterNextRender` відрізняється від `ngAfterViewInit`?
9. У яких випадках варто використати `computed`, а в яких — `effect`?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–15 і переконайтеся, що `ng build` проходить без помилок.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Складіть таблицю «Дія користувача → викликані хуки» для трьох експериментів кроку 5 і для переходу між сторінками `/tasks` → `/about`. Додайте скриншот консолі для кожного рядка таблиці.
4. Підготуйтеся до лекції 13: перегляньте файли `*.spec.ts`, які створив Angular CLI у вашому проєкті, і запишіть, які з них ви ніколи не відкривали.

## Що здати

- Посилання на GitHub-репозиторій `taskflow` з комітом цієї роботи (гілка `p12-lifecycle` або злита в `main`).
- Скриншоти консолі з журналом хуків для експериментів А, Б і В.
- Скриншот консолі, що демонструє витік пам'яті (крок 7), і скриншот після виправлення.
- Скриншот сторінки `/tasks` з таймерами дедлайнів (звичайний, «скоро», прострочений).
- Відповіді на контрольні питання.
