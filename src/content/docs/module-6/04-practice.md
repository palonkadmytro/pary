---
title: "Практика з директивами та пайпами"
description: "Оживляємо TaskFlow: переводимо список завдань на сигнали, додаємо позначку «виконано» з прив'язкою [class.done], видалення, фільтр «усі/активні/виконані» з model(), прогрес виконання, вбудовані пайпи date, uppercase, percent, i18nPlural з українською локаллю, власний пайп PriorityLabelPipe і власну атрибутну директиву HighlightOverdue."
type: practice
pair: 4
topic: 101
---

## Мета роботи

- Закріпити види зв'язування даних: інтерполяцію, прив'язки властивостей, атрибутів, класів, стилів і подій.
- Перевести стан списку завдань на сигнали (`signal`, `computed`) і змінювати його незмінним (immutable) способом.
- Організувати взаємодію компонентів через `input()`, `output()` і `model()`.
- Застосувати вбудований контроль потоку `@if`, `@for`, `@switch`, `@let`.
- Підключити українську локаль і використати вбудовані пайпи `date`, `uppercase`, `percent`, `i18nPlural`, `json`.
- Створити власний пайп `PriorityLabelPipe` і власну атрибутну директиву `HighlightOverdue`.

## Що потрібно

- Проєкт `taskflow` у стані після практичної 2: компоненти `Header`, `TaskCard`, `TaskList`, інтерфейс `Task` у `src/app/models/task.ts`, статичні дані `MOCK_TASKS`.
- Node.js LTS, Angular CLI, VS Code з розширенням **Angular Language Service**.
- Браузер з **Angular DevTools**.
- Конспект лекції 3 «Зв'язування даних, директиви, пайпи».

:::note[Якщо попередня робота не завершена]
Спершу виконайте кроки практичної 2 до кінця: застосунок має показувати шапку і сітку з шести карток. Усі кроки цієї роботи спираються на ті самі імена файлів і класів.
:::

## Короткі теоретичні відомості

Що ми додамо в застосунок і які інструменти Angular при цьому використаємо:

| Функція TaskFlow | Інструмент Angular |
|---|---|
| Список завдань, що змінюється | `signal<Task[]>()` + `update()` з новим масивом |
| Відфільтрований список і лічильники | `computed()` |
| Позначка «виконано», перекреслення | `[checked]`, `(change)`, `[class.done]` |
| Повідомлення батькові про дії в картці | `output<number>()` |
| Перемикач фільтра з двостороннім зв'язуванням | `model<TaskFilter>()` + `[(value)]` |
| Смуга прогресу | `[style.width.%]`, `[attr.aria-valuenow]` |
| Дата, відсоток, відмінювання | Пайпи `date`, `percent`, `i18nPlural` |
| Назва пріоритету українською | Власний пайп `PriorityLabelPipe` |
| Підсвічування прострочених завдань | Власна атрибутна директива `HighlightOverdue` |

Потік даних після цієї роботи:

```text
TaskList  (tasks = signal, filter = signal, visibleTasks/counts/progress = computed)
 ├── TaskFilters   [(value)]="filter"  [counts]="counts()"
 └── TaskCard × N  [task]="task"  (toggle)="toggleTask($event)"  (remove)="removeTask($event)"
        └── <article [appHighlightOverdue]="t">   ← директива на елементі картки
```

Головне правило роботи зі станом: **сигнал повідомляє про зміну, лише коли отримує нове значення**. Для масивів і об'єктів це означає нове *посилання*: `[...list]`, `list.map(...)`, `list.filter(...)`, `{ ...task, completed: true }` — так само, як `setState` у React.

## Хід роботи

### Крок 1. Підготовка

Відкрийте проєкт і запустіть dev-сервер:

```bash
cd taskflow
ng serve -o
```

Переконайтеся, що застосунок працює і в терміналі немає помилок. Створіть окрему гілку для цієї роботи (необов'язково, але корисно):

```bash
git checkout -b p4-directives-pipes
```

### Крок 2. Українська локаль

Пайпи `date`, `number`, `percent`, `currency` за замовчуванням форматують за правилами `en-US`. Зареєструємо українську локаль глобально. Відкрийте `app.config.ts` і додайте рядки, пов'язані з локаллю (наявні провайдери залиште):

```ts title="src/app/app.config.ts"
import { ApplicationConfig, LOCALE_ID, provideBrowserGlobalErrorListeners } from '@angular/core';
import { registerLocaleData } from '@angular/common';
import localeUk from '@angular/common/locales/uk';
import { provideRouter } from '@angular/router';

import { routes } from './app.routes';

// Реєструємо дані локалі: назви місяців і днів, роздільники, правила відмінювання
registerLocaleData(localeUk);

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    // Локаль за замовчуванням для всіх пайпів застосунку
    { provide: LOCALE_ID, useValue: 'uk' },
  ],
};
```

- `registerLocaleData(localeUk)` завантажує дані локалі (вони не входять у бандл за замовчуванням, щоб не збільшувати його);
- `{ provide: LOCALE_ID, useValue: 'uk' }` — перший приклад **провайдера** DI: ми кажемо інжектору, що значення токена `LOCALE_ID` — рядок `'uk'`. Вбудовані пайпи отримують його через `inject(LOCALE_ID)`.

### Крок 3. Дата в шапці: перший пайп

Додайте в `Header` поточну дату:

```ts title="src/app/components/header/header.ts"
import { Component } from '@angular/core';
import { DatePipe } from '@angular/common';

@Component({
  selector: 'app-header',
  imports: [DatePipe],
  templateUrl: './header.html',
  styleUrl: './header.scss',
})
export class Header {
  protected readonly appName = 'TaskFlow';
  protected readonly slogan = 'Трекер завдань студента';
  protected readonly today = new Date();
}
```

```html title="src/app/components/header/header.html"
<header class="header">
  <div class="container header__inner">
    <a href="/" class="header__logo">
      <span class="header__icon" aria-hidden="true">✓</span>
      {{ appName }}
    </a>
    <p class="header__slogan">
      {{ slogan }} ·
      <time [attr.datetime]="today | date:'yyyy-MM-dd'">{{ today | date:'EEEE, d MMMM' }}</time>
    </p>
  </div>
</header>
```

У шапці з'явиться, наприклад, «Трекер завдань студента · понеділок, 30 листопада».

- `DatePipe` треба додати в `imports` — інакше помилка `No pipe found with name 'date'`;
- `[attr.datetime]` — прив'язка **атрибута**: у тегу `<time>` машиночитна дата для пошукових систем і програм зчитування з екрана;
- у прив'язці атрибута теж можна використовувати пайп.

Тимчасово приберіть рядок `{ provide: LOCALE_ID, useValue: 'uk' }` — дата стане «Monday, November 30». Поверніть рядок.

### Крок 4. Типи для фільтра

Додайте в модель тип фільтра і тип лічильників:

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

/** Варіант фільтра списку завдань. */
export type TaskFilter = 'all' | 'active' | 'completed';

/** Кількість завдань для кожного варіанта фільтра. */
export type TaskCounts = Record<TaskFilter, number>;
```

`Record<TaskFilter, number>` — вбудований тип TypeScript, що означає «об'єкт з ключами `all`, `active`, `completed` і числовими значеннями». Якщо забути один ключ — буде помилка компіляції.

### Крок 5. Стан TaskList на сигналах

Замініть клас `TaskList`. Тепер масив завдань — **записуваний сигнал**, а все, що з нього випливає, — **обчислювані сигнали**:

```ts title="src/app/components/task-list/task-list.ts"
import { Component, computed, signal } from '@angular/core';
import { I18nPluralPipe, PercentPipe } from '@angular/common';
import { TaskCard } from '../task-card/task-card';
import { TaskFilters } from '../task-filters/task-filters';
import { MOCK_TASKS } from '../../data/mock-tasks';
import { Task, TaskCounts, TaskFilter } from '../../models/task';

@Component({
  selector: 'app-task-list',
  imports: [TaskCard, TaskFilters, PercentPipe, I18nPluralPipe],
  templateUrl: './task-list.html',
  styleUrl: './task-list.scss',
})
export class TaskList {
  // --- Стан ---
  protected readonly tasks = signal<Task[]>(MOCK_TASKS);
  protected readonly filter = signal<TaskFilter>('all');

  // --- Похідні значення ---
  protected readonly visibleTasks = computed(() => {
    const list = this.tasks();
    switch (this.filter()) {
      case 'active':
        return list.filter((t) => !t.completed);
      case 'completed':
        return list.filter((t) => t.completed);
      default:
        return list;
    }
  });

  protected readonly counts = computed<TaskCounts>(() => {
    const list = this.tasks();
    const completed = list.filter((t) => t.completed).length;
    return { all: list.length, active: list.length - completed, completed };
  });

  /** Частка виконаних завдань від 0 до 1 — саме такий формат очікує пайп percent. */
  protected readonly progress = computed(() => {
    const { all, completed } = this.counts();
    return all === 0 ? 0 : completed / all;
  });

  /** Форми слова «завдання» для пайпа i18nPlural (правила відмінювання — з локалі uk). */
  protected readonly taskForms: Record<string, string> = {
    '=0': 'немає завдань',
    one: '# завдання',
    few: '# завдання',
    many: '# завдань',
    other: '# завдання',
  };

  // --- Дії ---
  protected toggleTask(id: number): void {
    this.tasks.update((list) =>
      list.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t)),
    );
  }

  protected removeTask(id: number): void {
    this.tasks.update((list) => list.filter((t) => t.id !== id));
  }
}
```

Зверніть увагу:

- `computed` **сам відстежує** залежності: `visibleTasks` перерахується, коли зміниться `tasks` або `filter`; `progress` — коли зміниться `counts`. Масивів залежностей, як у `useMemo`, немає;
- `computed` **кешує** результат: скільки б разів шаблон не викликав `visibleTasks()`, фільтрація виконається один раз на кожну зміну;
- `toggleTask` створює **новий масив** (`map`) і **новий об'єкт** лише для зміненого завдання (`{ ...t, completed: ... }`), решта об'єктів — ті самі. Це важливо і для сигналів, і для `track`, і для чистих пайпів.

Компонента `TaskFilters` ще не існує — термінал покаже помилку імпорту. Виправимо на наступному кроці.

### Крок 6. Компонент TaskFilters з model()

Згенеруйте компонент:

```bash
ng g c components/task-filters
```

```ts title="src/app/components/task-filters/task-filters.ts"
import { Component, input, model } from '@angular/core';
import { TaskCounts, TaskFilter } from '../../models/task';

interface FilterOption {
  value: TaskFilter;
  label: string;
}

@Component({
  selector: 'app-task-filters',
  templateUrl: './task-filters.html',
  styleUrl: './task-filters.scss',
})
export class TaskFilters {
  /** Обраний фільтр. model() — вхід, який компонент може змінювати сам. */
  readonly value = model<TaskFilter>('all');

  /** Лічильники для кожного варіанта. */
  readonly counts = input.required<TaskCounts>();

  protected readonly options: FilterOption[] = [
    { value: 'all', label: 'Усі' },
    { value: 'active', label: 'Активні' },
    { value: 'completed', label: 'Виконані' },
  ];
}
```

```html title="src/app/components/task-filters/task-filters.html"
<div class="filters" role="group" aria-label="Фільтр завдань">
  @for (option of options; track option.value) {
    <button
      type="button"
      class="filters__btn"
      [class.filters__btn--active]="value() === option.value"
      [attr.aria-pressed]="value() === option.value"
      (click)="value.set(option.value)"
    >
      {{ option.label }}
      <span class="filters__count">{{ counts()[option.value] }}</span>
    </button>
  }
</div>
```

- `[class.filters__btn--active]` — клас додається лише до кнопки поточного фільтра;
- `[attr.aria-pressed]` — атрибут доступності для кнопок-перемикачів; `aria-*` не має відповідної властивості DOM, тому потрібен префікс `attr.`;
- `(click)="value.set(option.value)"` — дочірній компонент **сам змінює** `model`, і зміна автоматично потрапляє в батьківський сигнал.

```scss title="src/app/components/task-filters/task-filters.scss"
.filters {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 4px;
  padding: 4px;
  border: 1px solid var(--color-border);
  border-radius: 10px;
  background-color: var(--color-surface);

  &__btn {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 12px;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: var(--color-muted);
    font-weight: 600;
    transition: background-color 0.15s, color 0.15s;

    &:hover {
      color: var(--color-text);
    }

    &--active {
      background-color: var(--color-primary);
      color: #fff;

      &:hover {
        color: #fff;
      }
    }
  }

  &__count {
    min-width: 22px;
    padding: 0 6px;
    border-radius: 999px;
    background-color: rgb(0 0 0 / 0.08);
    font-size: 0.75rem;
    line-height: 20px;
    text-align: center;
  }
}
```

### Крок 7. Шаблон TaskList: фільтр, прогрес, відмінювання

```html title="src/app/components/task-list/task-list.html"
<section class="task-list">
  <div class="task-list__head">
    <h1 class="task-list__title">Мої завдання</h1>
    <p class="task-list__count">В роботі: {{ counts().active | i18nPlural: taskForms }}</p>
  </div>

  <div class="task-list__progress">
    <div
      class="progress"
      role="progressbar"
      aria-label="Прогрес виконання"
      aria-valuemin="0"
      aria-valuemax="100"
      [attr.aria-valuenow]="progress() * 100"
    >
      <div class="progress__bar" [style.width.%]="progress() * 100"></div>
    </div>
    <span class="task-list__percent">Виконано {{ progress() | percent }}</span>
  </div>

  <div class="task-list__toolbar">
    <app-task-filters [(value)]="filter" [counts]="counts()" />
  </div>

  <div class="task-list__grid">
    @for (task of visibleTasks(); track task.id) {
      <app-task-card [task]="task" (toggle)="toggleTask($event)" (remove)="removeTask($event)" />
    } @empty {
      <p class="task-list__empty">
        @switch (filter()) {
          @case ('active') { Усі завдання виконано. Так тримати! 🎉 }
          @case ('completed') { Виконаних завдань поки немає. }
          @default { Список порожній. Додайте перше завдання. }
        }
      </p>
    }
  </div>
</section>
```

Розберімо нове:

- `[(value)]="filter"` — **двостороннє зв'язування** з `model()` дочірнього компонента. Передаємо сам сигнал `filter` (без дужок!) — Angular читатиме й записуватиме його;
- `[counts]="counts()"` — звичайний вхід; тут сигнал **викликаємо**, бо передаємо значення;
- `[style.width.%]="progress() * 100"` — прив'язка стилю з одиницею виміру: при `progress() = 0.33` вийде `width: 33%`;
- `progress() | percent` — пайп множить на 100 і додає знак: `0.333` → «33%» (точний вигляд, зокрема пробіл перед знаком, визначають правила локалі);
- `counts().active | i18nPlural: taskForms` — «1 завдання», «2 завдання», «5 завдань», «немає завдань»;
- `@switch` усередині `@empty` — різні повідомлення для різних фільтрів.

Допишіть стилі в кінець `task-list.scss`:

```scss title="src/app/components/task-list/task-list.scss (додати в кінець)"
.task-list__progress {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.task-list__percent {
  color: var(--color-muted);
  font-size: 0.875rem;
  white-space: nowrap;
}

.task-list__toolbar {
  margin-bottom: 20px;
}

.progress {
  flex: 1;
  height: 8px;
  overflow: hidden;
  border-radius: 999px;
  background-color: var(--color-border);

  &__bar {
    height: 100%;
    border-radius: inherit;
    background-color: var(--color-success);
    transition: width 0.3s ease;
  }
}
```

### Крок 8. TaskCard: виконання, видалення, [class.done]

Додамо в картку дві події і виведемо дату через пайп:

```ts title="src/app/components/task-card/task-card.ts"
import { Component, input, output } from '@angular/core';
import { DatePipe, UpperCasePipe } from '@angular/common';
import { Task } from '../../models/task';

@Component({
  selector: 'app-task-card',
  imports: [DatePipe, UpperCasePipe],
  templateUrl: './task-card.html',
  styleUrl: './task-card.scss',
})
export class TaskCard {
  /** Завдання для відображення. Обов'язковий вхідний параметр. */
  readonly task = input.required<Task>();

  /** Користувач перемкнув позначку «виконано». Передаємо id завдання. */
  readonly toggle = output<number>();

  /** Користувач натиснув «видалити». Передаємо id завдання. */
  readonly remove = output<number>();
}
```

```html title="src/app/components/task-card/task-card.html"
@let t = task();

<article class="task-card" [class.done]="t.completed">
  <div class="task-card__top">
    <span class="badge badge--{{ t.priority }}">{{ t.priority | uppercase }}</span>

    <button
      type="button"
      class="task-card__remove"
      [attr.aria-label]="'Видалити завдання: ' + t.todo"
      (click)="remove.emit(t.id)"
    >✕</button>
  </div>

  <label class="task-card__main">
    <input
      type="checkbox"
      class="task-card__check"
      [checked]="t.completed"
      (change)="toggle.emit(t.id)"
    >
    <span class="task-card__title">{{ t.todo }}</span>
  </label>

  <p class="task-card__meta">
    @if (t.dueDate) {
      Дедлайн:
      <time [attr.datetime]="t.dueDate">{{ t.dueDate | date:'d MMMM y' }}</time>
    } @else {
      Без дедлайну
    }
  </p>
</article>
```

- `@let t = task();` — локальна змінна шаблону, щоб не писати `task()` десятки разів;
- `[class.done]="t.completed"` — клас `done` лише для виконаних завдань; статичний `class="task-card"` при цьому зберігається;
- `[checked]="t.completed"` — прив'язка **властивості** `checked` (а не атрибута), тому прапорець завжди відповідає даним;
- `(change)="toggle.emit(t.id)"` — картка **не змінює** завдання сама (вхідні дані лише для читання), а повідомляє батька. Змінює дані `TaskList`, якому вони належать;
- `t.dueDate | date:'d MMMM y'` — `'2026-12-03'` → «3 грудня 2026»;
- `t.priority | uppercase` — тимчасово: на кроці 10 замінимо на власний пайп.

Повністю замініть стилі картки. Зверніть увагу: з `.badge` прибрано `text-transform: uppercase` і `letter-spacing` — тепер регістр задає пайп. Нові правила — для прапорця, кнопки видалення, станів `done` і `overdue`:

```scss title="src/app/components/task-card/task-card.scss"
.task-card {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 16px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  transition: opacity 0.2s, background-color 0.2s;

  &__top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  &__main {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    cursor: pointer;
  }

  &__check {
    flex-shrink: 0;
    width: 18px;
    height: 18px;
    margin-top: 2px;
    accent-color: var(--color-success);
    cursor: pointer;
  }

  &__title {
    font-size: 1rem;
    font-weight: 600;
    line-height: 1.35;
  }

  &__meta {
    color: var(--color-muted);
    font-size: 0.85rem;
  }

  &__remove {
    width: 28px;
    height: 28px;
    border: none;
    border-radius: 6px;
    background: transparent;
    color: var(--color-muted);

    &:hover {
      background-color: #fee2e2;
      color: var(--color-high);
    }
  }

  // Виконане завдання: приглушене і перекреслене
  &.done {
    opacity: 0.65;

    .task-card__title {
      color: var(--color-muted);
      text-decoration: line-through;
    }
  }

  // Прострочене завдання — клас додає директива HighlightOverdue (крок 11)
  &.overdue {
    border-left: 4px solid;
    background-color: #fff7f7;
  }
}

.badge {
  padding: 2px 10px;
  border-radius: 999px;
  color: #fff;
  font-size: 0.75rem;
  font-weight: 600;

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

`&.done` (без пробілу) у SCSS дає селектор `.task-card.done` — «елемент, що має обидва класи».

Перевірте в браузері:

1. Позначте завдання виконаним — заголовок перекреслиться, лічильники у фільтрах і «В роботі» оновляться, смуга прогресу подовжиться.
2. Перемкніть фільтр на «Активні» — виконане завдання зникне зі списку. Зніміть позначку на вкладці «Виконані» — завдання «переїде» до активних.
3. Видаліть завдання хрестиком. Видаліть усі активні і перевірте повідомлення `@empty` на вкладці «Активні».
4. Оновіть сторінку — дані повернуться: вони поки зберігаються лише в пам'яті. Збереження на сервері — практична 8.

:::caution[Пастка: мутація замість нового масиву]
Тимчасово замініть тіло `toggleTask` на «мутуючий» варіант:

```ts
this.tasks.update((list) => {
  const task = list.find((t) => t.id === id)!;
  task.completed = !task.completed; // змінюємо об'єкт «на місці»
  return list;                      // повертаємо ТОЙ САМИЙ масив
});
```

Клацніть на прапорець: лічильники й прогрес **не оновляться**. Сигнал порівнює старе і нове значення через `Object.is` — посилання на масив не змінилося, отже «змін немає», і `computed` не перераховуються. Поверніть варіант з `map` і `{ ...t }`.
:::

### Крок 9. Налагодження пайпом json

Тимчасово додайте в кінець `task-list.html` блок для налагодження:

```html title="src/app/components/task-list/task-list.html (тимчасово)"
<pre class="debug">filter = {{ filter() }}
counts = {{ counts() | json }}</pre>
```

Пайп `json` — не забудьте додати `JsonPipe` в `imports` компонента. Поклацайте фільтри і прапорці — значення оновлюються «наживо». Також відкрийте **Angular DevTools → Components**, виділіть `app-task-list`: у розділі **Properties** видно сигнали `tasks`, `filter` і обчислювані `counts`, `progress` з поточними значеннями.

Після перевірки **видаліть** блок `<pre>` і `JsonPipe` з `imports` (інакше компілятор попередить про невикористаний імпорт).

### Крок 10. Власний пайп PriorityLabelPipe

Значення `high` / `medium` / `low` — для програміста, а не для користувача. Створимо пайп, що перетворює пріоритет на українську назву з іконкою:

```bash
ng generate pipe pipes/priority-label
```

CLI створить `src/app/pipes/priority-label-pipe.ts` і файл тесту. Замініть вміст:

```ts title="src/app/pipes/priority-label-pipe.ts"
import { Pipe, PipeTransform } from '@angular/core';
import { Priority } from '../models/task';

const LABELS: Record<Priority, string> = {
  low: 'Низький',
  medium: 'Середній',
  high: 'Високий',
};

const ICONS: Record<Priority, string> = {
  low: '▽',
  medium: '◆',
  high: '▲',
};

/**
 * Перетворює код пріоритету на назву українською.
 * Використання: {{ task.priority | priorityLabel }}        → «Високий»
 *               {{ task.priority | priorityLabel:true }}   → «▲ Високий»
 */
@Pipe({ name: 'priorityLabel' })
export class PriorityLabelPipe implements PipeTransform {
  transform(value: Priority, withIcon = false): string {
    const label = LABELS[value] ?? value;
    return withIcon ? `${ICONS[value]} ${label}` : label;
  }
}
```

- `name: 'priorityLabel'` — ім'я для шаблону;
- перший параметр `transform` — значення ліворуч від `|`, другий — необов'язковий параметр після `:`;
- `?? value` — запасний варіант: якщо з сервера прийде невідомий пріоритет, пайп поверне його як є, а не `undefined`;
- пайп **чистий**: для того самого `value` Angular не викликатиме `transform` повторно.

Підключіть пайп у `TaskCard`:

```ts title="src/app/components/task-card/task-card.ts (фрагмент)"
import { PriorityLabelPipe } from '../../pipes/priority-label-pipe';

@Component({
  selector: 'app-task-card',
  imports: [DatePipe, UpperCasePipe, PriorityLabelPipe],
  // ...
})
```

і замініть бейдж у шаблоні — тут **ланцюжок пайпів**:

```html title="src/app/components/task-card/task-card.html (фрагмент)"
<span class="badge badge--{{ t.priority }}">{{ t.priority | priorityLabel:true | uppercase }}</span>
```

Пайпи застосовуються зліва направо: `'high'` → `priorityLabel:true` → «▲ Високий» → `uppercase` → «▲ ВИСОКИЙ». Поекспериментуйте: приберіть `| uppercase`, змініть `true` на `false`.

### Крок 11. Допоміжна функція для дат

Перед директивою винесемо перевірку «дата в минулому» в окрему функцію — вона знадобиться ще й у валідаторі форми на практичній 6:

```ts title="src/app/utils/date.ts"
/**
 * Чи є дата (рядок 'YYYY-MM-DD') раніше за сьогоднішній день.
 * Порівнюємо дати без часу, у локальному часовому поясі.
 */
export function isPastDate(isoDate: string): boolean {
  const today = new Date();
  today.setHours(0, 0, 0, 0);

  // 'T00:00:00' без 'Z' — локальна північ, а не UTC
  const date = new Date(`${isoDate}T00:00:00`);
  return date < today;
}
```

:::note[Чому не new Date('2026-12-03')]
Рядок лише з датою JavaScript трактує як **північ за UTC**. В Україні (UTC+2/UTC+3) це 02:00 або 03:00 того ж дня, а в Америці — ще попередній день. Додавши `T00:00:00` без `Z`, ми отримуємо північ за **місцевим** часом — порівняння стає надійним.
:::

### Крок 12. Власна атрибутна директива HighlightOverdue

Директива підсвічуватиме картку, якщо завдання **не виконане**, а дедлайн уже минув: додасть клас `overdue`, кольорову ліву рамку і підказку.

```bash
ng generate directive directives/highlight-overdue
```

```ts title="src/app/directives/highlight-overdue.ts"
import { Directive, computed, input } from '@angular/core';
import { Task } from '../models/task';
import { isPastDate } from '../utils/date';

/**
 * Підсвічує елемент, якщо завдання прострочене.
 * Використання: <article [appHighlightOverdue]="task">
 *               <article [appHighlightOverdue]="task" overdueColor="orange">
 */
@Directive({
  selector: '[appHighlightOverdue]',
  host: {
    '[class.overdue]': 'isOverdue()',
    '[style.borderLeftColor]': 'isOverdue() ? overdueColor() : null',
    '[attr.title]': 'isOverdue() ? "Термін виконання минув" : null',
  },
})
export class HighlightOverdue {
  /** Завдання, яке перевіряємо. Ім'я входу збігається з селектором директиви. */
  readonly task = input.required<Task>({ alias: 'appHighlightOverdue' });

  /** Колір рамки для простроченого завдання. */
  readonly overdueColor = input('var(--color-high)');

  protected readonly isOverdue = computed(() => {
    const { completed, dueDate } = this.task();
    return !completed && !!dueDate && isPastDate(dueDate);
  });
}
```

Розберімо:

- **`selector: '[appHighlightOverdue]'`** — директива спрацює на будь-якому елементі з таким атрибутом;
- **`alias: 'appHighlightOverdue'`** — завдання передається прямо через назву директиви: `[appHighlightOverdue]="t"`. Усередині класу вхід зручно називається `task`;
- **`host`** — що директива робить з елементом-«господарем»: прив'язка класу `overdue`, інлайн-стилю `border-left-color` і атрибута `title`. Значення `null` прибирає стиль чи атрибут;
- **`isOverdue`** — `computed`: перераховується, лише коли змінюється вхід `task` (наприклад, після позначки «виконано»).

Підключіть директиву в картці:

```ts title="src/app/components/task-card/task-card.ts (фрагмент)"
import { HighlightOverdue } from '../../directives/highlight-overdue';

@Component({
  selector: 'app-task-card',
  imports: [DatePipe, UpperCasePipe, PriorityLabelPipe, HighlightOverdue],
  // ...
})
```

```html title="src/app/components/task-card/task-card.html (фрагмент)"
<article class="task-card" [class.done]="t.completed" [appHighlightOverdue]="t">
```

Стилі для `.overdue` ми вже додали на кроці 8: `border-left: 4px solid` задає товщину рамки, а колір підставляє директива.

Перевірте:

1. Завдання «Оновити резюме на GitHub» (дедлайн `2026-11-20`) має червону ліву рамку і рожеве тло. Наведіть курсор — з'явиться підказка «Термін виконання минув».
2. Позначте його виконаним — підсвічування зникне (виконані завдання не вважаються простроченими).
3. Відкрийте DevTools → **Elements** і подивіться на `<article>`: клас `overdue`, атрибут `title` і `style="border-left-color: ..."` з'являються й зникають автоматично.

:::tip[Дати відносно сьогодні]
Чи «прострочене» завдання, залежить від **поточної** дати. Якщо ви виконуєте роботу пізніше, ніж створено дані, змініть `dueDate` у `mock-tasks.ts` так, щоб одне-два активні завдання мали дату в минулому, а решта — у майбутньому.
:::

Спробуйте параметр кольору — для завдань із низьким пріоритетом робіть рамку помаранчевою:

```html
<article
  class="task-card"
  [class.done]="t.completed"
  [appHighlightOverdue]="t"
  [overdueColor]="t.priority === 'low' ? 'var(--color-warning)' : 'var(--color-high)'"
>
```

### Крок 13. Підсумкова перевірка

Пройдіться чек-листом:

| Перевірка | Очікуваний результат |
|---|---|
| Дата в шапці | Українською: «понеділок, 30 листопада» |
| Дедлайн у картці | «3 грудня 2026», для завдання без дати — «Без дедлайну» |
| Бейдж пріоритету | «▲ ВИСОКИЙ», «◆ СЕРЕДНІЙ», «▽ НИЗЬКИЙ» |
| Прапорець | Перекреслює завдання, оновлює лічильники і прогрес |
| Фільтри | Активна кнопка виділена, числа на кнопках правильні |
| Порожній фільтр | Відповідне повідомлення з `@switch` |
| «В роботі» | Правильне відмінювання: 1 завдання / 3 завдання / 5 завдань |
| Прострочені | Червона рамка лише для невиконаних завдань з минулою датою |
| Термінал `ng serve` | Без помилок і попереджень |

Зберіть production-версію, щоб переконатися, що суворий режим шаблонів не має претензій:

```bash
ng build
```

:::caution[Якщо щось не працює]
- **`No pipe found with name 'priorityLabel'`** — пайп не додано в `imports` компонента, де він використовується.
- **`Can't bind to 'appHighlightOverdue' since it isn't a known property of 'article'`** — директиву не додано в `imports` `TaskCard`.
- **`Can't bind to 'value' since it isn't a known property of 'app-task-filters'`** — у `TaskFilters` немає `value = model(...)` або компонент не імпортовано в `TaskList`.
- **`[(value)]="filter()"` — помилка про присвоєння** — у двосторонньому зв'язуванні передаємо сам сигнал, без дужок: `[(value)]="filter"`.
- **Фільтр перемикається, але лічильники не змінюються** — перевірте, що `toggleTask` повертає новий масив (див. «Пастка» в кроці 8).
- **Дата англійською** — не зареєстровано локаль або немає провайдера `LOCALE_ID` в `app.config.ts`.
:::

### Крок 14. Коміт результату

```bash
git add .
git commit -m "P4: signals state, filters with model(), pipes, PriorityLabelPipe, HighlightOverdue"
```

Якщо працювали в гілці — злийте її в `main`:

```bash
git checkout main
git merge p4-directives-pipes
```

**Результат роботи:** у TaskFlow можна позначати і видаляти завдання, фільтрувати список, бачити прогрес; дати, відсотки й кількість виводяться українською, пріоритети — зрозумілими назвами, а прострочені завдання підсвічуються. Структура `src/app/`:

```text
src/app/
├── components/
│   ├── header/
│   ├── task-card/
│   ├── task-filters/      # новий: перемикач фільтра з model()
│   └── task-list/
├── data/
│   └── mock-tasks.ts
├── directives/
│   └── highlight-overdue.ts
├── models/
│   └── task.ts            # + TaskFilter, TaskCounts
├── pipes/
│   └── priority-label-pipe.ts
├── utils/
│   └── date.ts
├── app.config.ts          # + локаль uk
├── app.html
├── app.routes.ts
└── app.ts
```

## Завдання для самостійного виконання

1. ★ Додайте в картку текст «⚠ Прострочено» поруч із дедлайном для прострочених невиконаних завдань. Використайте функцію `isPastDate` у `computed` всередині `TaskCard`.
2. ★ Виведіть під заголовком списку загальну кількість завдань у форматі «Усього: 6 завдань» з правильним відмінюванням (той самий `taskForms`).
3. ★★ Додайте кнопку «Видалити виконані», яка видаляє всі виконані завдання одним натисканням. Кнопка має бути вимкнена (`[disabled]`), коли виконаних завдань немає.
4. ★★ Створіть пайп `daysLeft`, що для дати повертає «сьогодні», «завтра», «через 3 дні», «прострочено на 2 дні». Для відмінювання слова «день» використайте `Intl.PluralRules('uk')` або власну функцію.
5. ★★★ Додайте сортування: перемикач «за дедлайном / за пріоритетом» (окремий сигнал `sortBy`). Сортуйте в `computed` через `toSorted()` (не `sort()` — він мутує масив). Завдання без дедлайну — в кінці списку.
6. ★★★ Створіть директиву `appConfirmClick`, яка перед подією показує `confirm('Ви впевнені?')` і випромінює власну подію `confirmed` лише після згоди. Застосуйте її до кнопки видалення замість `(click)`.

## Контрольні питання

1. Навіщо реєструвати локаль `uk` і що робить провайдер `{ provide: LOCALE_ID, useValue: 'uk' }`?
2. Чим `signal` відрізняється від `computed`? Чому `counts` і `visibleTasks` оголошено через `computed`, а не як методи?
3. Чому після «мутуючого» `toggleTask` інтерфейс не оновлюється? Як правильно змінити одне завдання в масиві?
4. Чим відрізняються записи `[counts]="counts()"` і `[(value)]="filter"`? Чому в першому є дужки, а в другому — ні?
5. Чому картка не змінює завдання сама, а випромінює подію `toggle`?
6. Для чого використано `[attr.aria-pressed]` і `[attr.datetime]`? Чому тут потрібен префікс `attr.`?
7. Як працює ланцюжок `t.priority | priorityLabel:true | uppercase`? У якому порядку застосовуються пайпи?
8. Що таке чистий пайп? Скільки разів викликається `transform` пайпа `priorityLabel`, якщо користувач перемикає фільтр?
9. Що описує властивість `host` у директиві `HighlightOverdue`? Як директива отримує завдання для перевірки?
10. Чому `new Date('2026-12-03')` може дати неправильний результат при порівнянні дат?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–14; `ng build` має проходити без помилок.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Підготуйтеся до лекції про форми: подумайте, які поля потрібні у формі додавання завдання, які з них обов'язкові та які правила перевірки ви б задали (мінімальна довжина назви, дата не в минулому). Запишіть 4–5 правил.

## Що здати

- Посилання на GitHub-репозиторій `taskflow` з комітом цієї роботи (або архів без `node_modules`).
- Скриншоти: список з фільтром «Активні»; картка простроченого завдання з підказкою; Angular DevTools з виділеним `app-task-list` і значеннями сигналів.
- Код `PriorityLabelPipe` і `HighlightOverdue` з коротким поясненням (2–3 речення), як вони працюють.
- Відповіді на контрольні питання.
