---
title: "Форми: створення, валідація"
description: "Додаємо в TaskFlow реактивну форму створення й редагування завдання на FormBuilder з вбудованими валідаторами і власним валідатором «дата не в минулому», показуємо повідомлення про помилки, а також робимо шаблонно-орієнтоване поле пошуку з ngModel."
type: practice
pair: 6
topic: 103
---

## Мета роботи

- Закріпити роботу з реактивними формами: `FormBuilder`, `formControlName`, типізовані `nonNullable`-контроли.
- Застосувати вбудовані валідатори `Validators.required` і `Validators.minLength`.
- Написати власний валідатор `notInPast` («дата не в минулому») і правильно порівнювати дати.
- Показувати повідомлення про помилки лише після взаємодії з полем або спроби відправлення.
- Використати одну форму в двох режимах — **створення** і **редагування** — через `input()`, `output()` і `effect()`.
- Додати в `TaskCard` кнопки «Редагувати» і «Видалити», а в `TaskList` — обробку збереження.
- Зробити шаблонно-орієнтоване поле пошуку з `[(ngModel)]` і порівняти два підходи на практиці.

## Що потрібно

| Що | Навіщо |
|---|---|
| Проєкт `taskflow` після практичної 4 | Стартовий стан (див. нижче) |
| Node.js LTS, Angular CLI, VS Code | Розробка (`ng serve`, `ng generate`) |
| Розширення **Angular Language Service** для VS Code | Підказки і перевірка типів у шаблонах |
| Браузер з DevTools (за бажанням — Angular DevTools) | Перегляд компонентів і їхніх входів/виходів |
| Документація | [angular.dev: Reactive forms](https://angular.dev/guide/forms/reactive-forms), [Validating form input](https://angular.dev/guide/forms/form-validation), [Typed forms](https://angular.dev/guide/forms/typed-forms) |

### Стартовий стан проєкту (після практичних 2 і 4)

```text
taskflow/src/app/
├── app.ts, app.html, app.scss   ← кореневий компонент: <app-header /> і <app-task-list />
├── app.config.ts
├── models/task.ts               ← інтерфейс Task, тип Priority
├── data/mock-tasks.ts           ← статичний масив MOCK_TASKS (6–8 завдань)
├── components/
│   ├── header/                  ← шапка з назвою застосунку
│   ├── task-card/               ← картка: [class.done], PriorityLabelPipe, appHighlightOverdue
│   └── task-list/               ← сигнали tasks, filter, computed visibleTasks, кнопки фільтра
├── pipes/priority-label-pipe.ts
└── directives/highlight-overdue.ts
```

Модель завдання (поля `id`, `todo`, `completed`, `userId` — як у DummyJSON, `priority` і `dueDate` — наші локальні):

```ts title="src/app/models/task.ts"
export type Priority = 'low' | 'medium' | 'high';

export interface Task {
  id: number;
  todo: string;
  completed: boolean;
  userId: number;
  priority: Priority;
  dueDate?: string; // формат 'YYYY-MM-DD'
}
```

Ключові частини `TaskList` і `TaskCard` на цей момент (скорочено):

```ts title="src/app/components/task-list/task-list.ts (стан після П4)"
export type TaskFilter = 'all' | 'active' | 'completed';

export class TaskList {
  readonly tasks = signal<Task[]>(MOCK_TASKS);
  readonly filter = signal<TaskFilter>('all');

  readonly visibleTasks = computed(() => {
    const f = this.filter();
    return this.tasks().filter((t) =>
      f === 'all' ? true : f === 'active' ? !t.completed : t.completed,
    );
  });

  toggle(id: number) {
    this.tasks.update((list) =>
      list.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t)),
    );
  }
}
```

```ts title="src/app/components/task-card/task-card.ts (стан після П4, фрагмент)"
export class TaskCard {
  readonly task = input.required<Task>();
  readonly toggle = output<number>();
}
```

:::note
Якщо у вашому проєкті назви трохи відрізняються (наприклад, `TaskItem` замість `TaskCard`, `title` замість `todo` або папка `src/app/task-card/` без `components/`), спочатку приведіть їх до наведеного вигляду або уважно скоригуйте шляхи імпортів у кроках нижче. Якщо `dueDate` у вас має тип `Date`, перейдіть на рядок `'YYYY-MM-DD'`: саме такий формат повертає `<input type="date">`.
:::

## Короткі теоретичні відомості

### Що ми будуємо

```text
TaskList  (tasks, editing, query)
├── [(ngModel)] поле пошуку                    ← шаблонно-орієнтована форма
├── TaskForm  [task]="editing()"               ← реактивна форма
│     (save)="onSave($event)"   (cancel)="editing.set(null)"
└── TaskCard × N  [task]="task"
      (toggle)  (edit)="editing.set($event)"  (remove)="onRemove($event)"
```

- `TaskForm` — **презентаційний** компонент: він нічого не знає про масив завдань. Отримує завдання для редагування через `input()` і повідомляє результат через `output()`.
- `TaskList` — **контейнер**: зберігає стан і вирішує, що робити із збереженими даними (додати новий елемент або замінити наявний).

### Нагадування: будівельні блоки

| Що | Для чого |
|---|---|
| `inject(NonNullableFormBuilder)` | Будівник форм, усі контроли якого не допускають `null` |
| `fb.group({ поле: [значення, валідатори] })` | Створює `FormGroup` |
| `[formGroup]`, `formControlName` | Прив'язка шаблону до моделі (потрібен `ReactiveFormsModule`) |
| `control.hasError('key')`, `getError('key')` | Перевірка конкретної помилки |
| `form.markAllAsTouched()` | Позначити всі поля «торкнутими», щоб показати помилки |
| `form.reset()`, `form.setValue()` | Скинути / заповнити форму |
| `form.getRawValue()` | Повне типізоване значення форми |

### Валідатор — це функція

```ts
type ValidatorFn = (control: AbstractControl) => ValidationErrors | null;
```

Повертаємо `null`, якщо все гаразд, або об'єкт на кшталт `{ pastDate: true }`. Порожнє значення власний валідатор пропускає — за обов'язковість відповідає `Validators.required`.

## Хід роботи

### Крок 1. Допоміжна функція для дат

Валідатор «дата не в минулому» має порівнювати значення поля з **сьогоднішньою датою**. Поле `<input type="date">` повертає рядок `'YYYY-MM-DD'`. Рядки в такому форматі можна порівнювати звичайними `<`, `>`: лексикографічний порядок збігається з хронологічним.

Здавалося б, сьогоднішню дату легко отримати так: `new Date().toISOString().slice(0, 10)`. Але `toISOString()` повертає дату за **UTC**: о 01:30 за київським часом (UTC+2/+3) це ще «вчора». Тому формуємо рядок з локальних компонентів дати. Створіть папку `src/app/utils/` і файл:

```ts title="src/app/utils/date.ts"
/** Сьогоднішня дата в локальному часовому поясі у форматі 'YYYY-MM-DD'. */
export function todayIso(): string {
  return toIsoDate(new Date());
}

/** Перетворює Date на рядок 'YYYY-MM-DD' (за локальним часом, без зсуву в UTC). */
export function toIsoDate(date: Date): string {
  const y = date.getFullYear();
  const m = String(date.getMonth() + 1).padStart(2, '0');
  const d = String(date.getDate()).padStart(2, '0');
  return `${y}-${m}-${d}`;
}
```

Перевірте в консолі браузера, чим відрізняються два способи (особливо цікаво запустити це після опівночі):

```js
new Date().toISOString().slice(0, 10)
// і порівняйте з локальною датою
new Date().toLocaleDateString('sv-SE') // шведська локаль друкує саме 'YYYY-MM-DD'
```

### Крок 2. Власний валідатор notInPast

Створіть папку `src/app/validators/` і файл валідатора:

```ts title="src/app/validators/not-in-past.ts"
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';
import { todayIso } from '../utils/date';

/**
 * Перевіряє, що дата у форматі 'YYYY-MM-DD' не раніше за сьогодні.
 * Порожнє значення вважається коректним — обов'язковість перевіряє Validators.required.
 */
export const notInPast: ValidatorFn = (control: AbstractControl): ValidationErrors | null => {
  const value = control.value as string | null;
  if (!value) {
    return null;
  }

  const today = todayIso();
  return value < today ? { pastDate: { today, actual: value } } : null;
};
```

- Ключ помилки — `pastDate`. Саме за ним шаблон дізнається, яке повідомлення показати.
- У значенні помилки ми передаємо подробиці (`today`, `actual`) — так роблять і вбудовані валідатори (`minlength` повертає `requiredLength` і `actualLength`). Подробиці можна використати в тексті повідомлення.

Додайте в модель тип для даних форми — він знадобиться і зараз, і на практичній 8, коли дані підуть на сервер:

```ts title="src/app/models/task.ts" {12-13}
export type Priority = 'low' | 'medium' | 'high';

export interface Task {
  id: number;
  todo: string;
  completed: boolean;
  userId: number;
  priority: Priority;
  dueDate?: string; // формат 'YYYY-MM-DD'
}

/** Дані, які користувач вводить у форму завдання. */
export type TaskDraft = Pick<Task, 'todo' | 'priority' | 'dueDate'>;
```

`Pick<Task, ...>` — утилітний тип TypeScript: бере з `Task` лише перелічені поля. Якщо колись змінимо тип `todo` в `Task`, `TaskDraft` зміниться автоматично.

### Крок 3. Генеруємо компонент TaskForm

```bash
ng generate component components/task-form
```

CLI створить чотири файли: `task-form.ts`, `task-form.html`, `task-form.scss` і `task-form.spec.ts`. Клас називатиметься `TaskForm`, селектор — `app-task-form`.

### Крок 4. Клас TaskForm: модель форми

Повністю замініть вміст `task-form.ts`:

```ts title="src/app/components/task-form/task-form.ts"
import { Component, computed, effect, inject, input, output } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Priority, Task, TaskDraft } from '../../models/task';
import { todayIso } from '../../utils/date';
import { notInPast } from '../../validators/not-in-past';

@Component({
  selector: 'app-task-form',
  imports: [ReactiveFormsModule],
  templateUrl: './task-form.html',
  styleUrl: './task-form.scss',
})
export class TaskForm {
  private readonly fb = inject(NonNullableFormBuilder);

  /** Завдання для редагування; null — режим створення нового. */
  readonly task = input<Task | null>(null);

  readonly save = output<TaskDraft>();
  readonly cancel = output<void>();

  readonly isEdit = computed(() => this.task() !== null);
  readonly today = todayIso();

  readonly priorities: { value: Priority; label: string }[] = [
    { value: 'low', label: 'Низький' },
    { value: 'medium', label: 'Середній' },
    { value: 'high', label: 'Високий' },
  ];

  readonly form = this.fb.group({
    todo: ['', [Validators.required, Validators.minLength(3), Validators.maxLength(120)]],
    priority: ['medium' as Priority, Validators.required],
    dueDate: ['', notInPast],
  });

  constructor() {
    // Щоразу, коли батько передає інше завдання (або null), заповнюємо чи скидаємо форму
    effect(() => {
      const task = this.task();
      if (task) {
        this.form.setValue({
          todo: task.todo,
          priority: task.priority,
          dueDate: task.dueDate ?? '',
        });
      } else {
        this.form.reset();
      }
    });
  }

  submit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    const { todo, priority, dueDate } = this.form.getRawValue();
    this.save.emit({
      todo: todo.trim(),
      priority,
      dueDate: dueDate || undefined, // порожній рядок → поле відсутнє
    });

    if (!this.isEdit()) {
      this.form.reset(); // після створення готуємо форму до наступного завдання
    }
  }
}
```

Розберімо важливі рішення:

- **`NonNullableFormBuilder`** — тип значення форми `{ todo: string; priority: Priority; dueDate: string }` без `null`, а `reset()` повертає початкові значення (`''`, `'medium'`, `''`).
- **`'medium' as Priority`** — без приведення TypeScript вивів би тип `string`, і в `priority` можна було б записати будь-який рядок.
- **`notInPast` без дужок** — це вже готова функція-валідатор, а `Validators.minLength(3)` — фабрика, яку треба викликати з параметром.
- **`effect()`** реагує на зміну сигнального входу `task()`: батько клацнув «Редагувати» — форма заповнилася; батько передав `null` — форма скинулася. Ефект виконується також одразу після створення компонента.
- **`setValue`**, а не `patchValue`: ми свідомо передаємо всі поля, і якщо колись додамо нове поле у форму, TypeScript і Angular нагадають оновити цей код.
- **`output<void>()`** — подія без даних; викликається як `this.cancel.emit()`.

### Крок 5. Шаблон форми з повідомленнями про помилки

```html title="src/app/components/task-form/task-form.html"
<form class="task-form" [formGroup]="form" (ngSubmit)="submit()" novalidate>
  <h2 class="task-form__title">
    {{ isEdit() ? 'Редагування завдання' : 'Нове завдання' }}
  </h2>

  <!-- Текст завдання -->
  @let todo = form.controls.todo;
  <div class="field">
    <label for="todo">Що потрібно зробити</label>
    <input
      id="todo"
      type="text"
      formControlName="todo"
      placeholder="Наприклад: підготувати звіт з практичної"
      autocomplete="off"
      [attr.aria-invalid]="todo.invalid && todo.touched"
      aria-describedby="todo-error"
    />
    <div class="field__meta">
      @if (todo.invalid && todo.touched) {
        <p id="todo-error" class="field__error" role="alert">
          @if (todo.hasError('required')) {
            Введіть текст завдання.
          } @else if (todo.hasError('minlength')) {
            Щонайменше {{ todo.getError('minlength').requiredLength }} символи
            (зараз {{ todo.getError('minlength').actualLength }}).
          } @else if (todo.hasError('maxlength')) {
            Не більше {{ todo.getError('maxlength').requiredLength }} символів.
          }
        </p>
      }
      <span class="field__counter">{{ todo.value.length }}/120</span>
    </div>
  </div>

  <div class="task-form__row">
    <!-- Пріоритет -->
    <div class="field">
      <label for="priority">Пріоритет</label>
      <select id="priority" formControlName="priority">
        @for (p of priorities; track p.value) {
          <option [value]="p.value">{{ p.label }}</option>
        }
      </select>
    </div>

    <!-- Дедлайн -->
    @let dueDate = form.controls.dueDate;
    <div class="field">
      <label for="dueDate">Дедлайн <span class="field__optional">(необов'язково)</span></label>
      <input
        id="dueDate"
        type="date"
        formControlName="dueDate"
        [min]="today"
        [attr.aria-invalid]="dueDate.invalid && dueDate.touched"
        aria-describedby="dueDate-error"
      />
      @if (dueDate.hasError('pastDate') && dueDate.touched) {
        <p id="dueDate-error" class="field__error" role="alert">
          Дата не може бути в минулому (сьогодні {{ dueDate.getError('pastDate').today }}).
        </p>
      }
    </div>
  </div>

  <div class="task-form__actions">
    <button type="submit" class="btn btn--primary">
      {{ isEdit() ? 'Зберегти зміни' : 'Додати завдання' }}
    </button>
    @if (isEdit()) {
      <button type="button" class="btn" (click)="cancel.emit()">Скасувати</button>
    }
  </div>
</form>
```

Зверніть увагу:

- **`novalidate`** на `<form>` вимикає вбудовані підказки браузера («Заповніть це поле»), щоб не дублювати наші повідомлення.
- **`@let`** зберігає посилання на контрол у локальній змінній шаблону — замість довгого `form.controls.todo` пишемо `todo`.
- **`@if ... @else if`** показує лише **одну** помилку за раз — найважливішу.
- **`[min]="today"`** — підказка для нативного календаря (минулі дні будуть неактивні). Але `min` — лише атрибут HTML: дату все одно можна ввести з клавіатури, тому справжню перевірку робить наш валідатор.
- Кнопка «Скасувати» має `type="button"` — інакше вона теж відправляла б форму.
- Кнопку «Додати» ми **не блокуємо** через `[disabled]="form.invalid"`: при натисканні на некоректну форму `markAllAsTouched()` покаже всі помилки, і користувач зрозуміє, що виправити.

### Крок 6. Стилі форми

```scss title="src/app/components/task-form/task-form.scss"
:host {
  display: block;
  margin-bottom: 24px;
}

.task-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 20px;
  border: 1px solid var(--color-border, #e5e7eb);
  border-radius: 12px;
  background-color: var(--color-surface, #fff);

  &__title {
    margin: 0;
    font-size: 1.15rem;
  }

  &__row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 16px;
  }

  &__actions {
    display: flex;
    gap: 8px;
  }
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;

  label {
    font-weight: 600;
    font-size: 0.9rem;
  }

  input,
  select {
    padding: 10px 12px;
    border: 1px solid var(--color-border, #d1d5db);
    border-radius: 8px;
    font: inherit;

    &:focus-visible {
      outline: 2px solid var(--color-primary, #4f46e5);
      outline-offset: 1px;
    }
  }

  // Класи стану Angular додає автоматично
  input.ng-invalid.ng-touched {
    border-color: #dc2626;
    background-color: #fef2f2;
  }

  &__meta {
    display: flex;
    justify-content: space-between;
    gap: 8px;
  }

  &__error {
    margin: 0;
    color: #dc2626;
    font-size: 0.85rem;
  }

  &__counter {
    margin-left: auto;
    color: var(--color-muted, #6b7280);
    font-size: 0.8rem;
  }

  &__optional {
    color: var(--color-muted, #6b7280);
    font-weight: 400;
  }
}
```

- `:host` — стилі самого елемента `<app-task-form>`. За замовчуванням користувацький елемент має `display: inline`, тому задаємо `block`.
- Стилі компонента **інкапсульовані**: клас `.field` з цього файлу не вплине на інші компоненти.
- Класи кнопок `.btn` і `.btn--primary` — глобальні, ми створили їх у `src/styles.scss` на практичній 2.

### Крок 7. Кнопки «Редагувати» і «Видалити» в TaskCard

Картка має повідомляти батька про два нові наміри користувача. Додайте виходи в `task-card.ts`:

```ts title="src/app/components/task-card/task-card.ts (фрагмент)" {4-5}
export class TaskCard {
  readonly task = input.required<Task>();
  readonly toggle = output<number>();
  readonly edit = output<Task>();
  readonly remove = output<number>();
}
```

- `edit` передає **весь об'єкт** завдання — формі потрібні всі його поля;
- `remove` передає лише `id` — більше для видалення нічого не потрібно.

У шаблоні картки (`task-card.html`) додайте блок дій поруч із наявним вмістом:

```html title="src/app/components/task-card/task-card.html (фрагмент)"
<div class="task-card__actions">
  <button
    type="button"
    class="icon-btn"
    (click)="edit.emit(task())"
    [attr.aria-label]="'Редагувати: ' + task().todo"
    title="Редагувати"
  >
    ✏️
  </button>
  <button
    type="button"
    class="icon-btn icon-btn--danger"
    (click)="remove.emit(task().id)"
    [attr.aria-label]="'Видалити: ' + task().todo"
    title="Видалити"
  >
    🗑️
  </button>
</div>
```

```scss title="src/app/components/task-card/task-card.scss (додати в кінець)"
.task-card__actions {
  display: flex;
  gap: 4px;
  margin-left: auto;
}

.icon-btn {
  padding: 6px 8px;
  border: 1px solid transparent;
  border-radius: 6px;
  background: none;
  cursor: pointer;
  line-height: 1;

  &:hover {
    border-color: var(--color-border, #e5e7eb);
    background-color: #f9fafb;
  }

  &--danger:hover {
    border-color: #fecaca;
    background-color: #fef2f2;
  }
}
```

:::caution[Клік по картці і клік по кнопці]
Якщо на практичній 4 ви зробили так, що клік по **всій картці** перемикає `completed`, то клік по «✏️» спершу викличе `edit`, а потім подія «спливе» до картки і перемкне статус. Зупиніть спливання: `(click)="edit.emit(task()); $event.stopPropagation()"` (те саме для «🗑️»). Краще ж перемикати статус окремим чекбоксом або кнопкою, а не кліком по всій картці.
:::

`aria-label` потрібен, бо кнопка-емодзі без тексту нічого не скаже екранному зчитувачу. `[attr.aria-label]` — це прив'язка до **атрибута** HTML (лекція 3): ARIA-атрибути задають саме як атрибути, а не як властивості DOM-об'єкта.

### Крок 8. TaskList: підключаємо форму

Тепер навчимо контейнер створювати, оновлювати й видаляти завдання. Додайте в `task-list.ts` стан редагування і обробники:

```ts title="src/app/components/task-list/task-list.ts"
import { Component, computed, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { MOCK_TASKS } from '../../data/mock-tasks';
import { Task, TaskDraft } from '../../models/task';
import { TaskCard } from '../task-card/task-card';
import { TaskForm } from '../task-form/task-form';

export type TaskFilter = 'all' | 'active' | 'completed';

@Component({
  selector: 'app-task-list',
  imports: [TaskCard, TaskForm, FormsModule],
  templateUrl: './task-list.html',
  styleUrl: './task-list.scss',
})
export class TaskList {
  readonly tasks = signal<Task[]>(MOCK_TASKS);
  readonly filter = signal<TaskFilter>('all');
  /** Завдання, яке зараз редагується; null — форма в режимі створення. */
  readonly editing = signal<Task | null>(null);
  /** Рядок пошуку — пов'язаний з полем через [(ngModel)]. */
  readonly query = signal('');

  readonly visibleTasks = computed(() => {
    const f = this.filter();
    const q = this.query().trim().toLowerCase();

    return this.tasks()
      .filter((t) => (f === 'all' ? true : f === 'active' ? !t.completed : t.completed))
      .filter((t) => q.length < 2 || t.todo.toLowerCase().includes(q));
  });

  toggle(id: number) {
    this.tasks.update((list) =>
      list.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t)),
    );
  }

  onSave(draft: TaskDraft) {
    const current = this.editing();

    if (current) {
      // Режим редагування: замінюємо завдання з тим самим id
      this.tasks.update((list) =>
        list.map((t) => (t.id === current.id ? { ...t, ...draft } : t)),
      );
      this.editing.set(null);
    } else {
      // Режим створення: новий id = максимальний + 1
      const nextId = Math.max(0, ...this.tasks().map((t) => t.id)) + 1;
      const task: Task = { id: nextId, completed: false, userId: 1, ...draft };
      this.tasks.update((list) => [task, ...list]);
    }
  }

  onEdit(task: Task) {
    this.editing.set(task);
    window.scrollTo({ top: 0, behavior: 'smooth' }); // форма вгорі сторінки
  }

  onRemove(id: number) {
    const task = this.tasks().find((t) => t.id === id);
    if (!task || !confirm(`Видалити завдання «${task.todo}»?`)) {
      return;
    }
    this.tasks.update((list) => list.filter((t) => t.id !== id));

    // Якщо видалили те, що редагували, — повертаємо форму в режим створення
    if (this.editing()?.id === id) {
      this.editing.set(null);
    }
  }
}
```

Ключові моменти:

- **Незмінність (immutability)**: ми ніколи не змінюємо масив «на місці», а створюємо новий через `map`, `filter`, spread. Сигнал порівнює значення за посиланням, і лише новий масив сповістить `computed` і шаблон про зміни. Це той самий принцип, що й у React.
- `{ ...t, ...draft }` — копія завдання, у якій поля з форми (`todo`, `priority`, `dueDate`) перекривають старі. Поля `id`, `completed`, `userId` зберігаються.
- Коли `dueDate` у `draft` дорівнює `undefined`, spread **запише** `undefined` у результат — дедлайн зникне. Саме цього ми й хочемо, коли користувач очистив поле.
- `confirm()` — найпростіше підтвердження. У реальному застосунку замість нього роблять модальне вікно.

### Крок 9. TaskList: шаблон з формою і пошуком

Оновіть шаблон списку. Заголовок і сітка — з практичної 2; збережіть свою розмітку фільтра з практичної 4, якщо вона відрізняється, — головне додати форму, поле пошуку і нові виходи картки:

```html title="src/app/components/task-list/task-list.html"
<app-task-form
  [task]="editing()"
  (save)="onSave($event)"
  (cancel)="editing.set(null)"
/>

<section class="task-list">
  <div class="task-list__head">
    <h1 class="task-list__title">Мої завдання</h1>
    <p class="task-list__count">Показано: {{ visibleTasks().length }} з {{ tasks().length }}</p>
  </div>

  <div class="task-list__toolbar">
    <div class="filters" role="group" aria-label="Фільтр завдань">
      <button type="button" [class.active]="filter() === 'all'" (click)="filter.set('all')">Усі</button>
      <button type="button" [class.active]="filter() === 'active'" (click)="filter.set('active')">Активні</button>
      <button type="button" [class.active]="filter() === 'completed'" (click)="filter.set('completed')">Виконані</button>
    </div>

    <!-- Шаблонно-орієнтоване поле: модель описана прямо в шаблоні -->
    <div class="search">
      <input
        type="search"
        placeholder="Пошук завдань…"
        aria-label="Пошук завдань"
        [(ngModel)]="query"
        minlength="2"
        #search="ngModel"
      />
      @if (search.invalid && search.dirty) {
        <small class="search__hint">Введіть щонайменше 2 символи</small>
      }
    </div>
  </div>

  <div class="task-list__grid">
    @for (task of visibleTasks(); track task.id) {
      <app-task-card
        [task]="task"
        [class.editing]="editing()?.id === task.id"
        (toggle)="toggle($event)"
        (edit)="onEdit($event)"
        (remove)="onRemove($event)"
      />
    } @empty {
      <p class="task-list__empty">
        @if (query().trim().length >= 2) {
          Нічого не знайдено за запитом «{{ query() }}».
        } @else {
          Завдань немає. Можна відпочити 🎉
        }
      </p>
    }
  </div>
</section>
```

Порівняйте два підходи в одному файлі:

| | Форма завдання | Поле пошуку |
|---|---|---|
| Підхід | Реактивний | Шаблонно-орієнтований |
| Де модель | `form` у класі `TaskForm` | `[(ngModel)]="query"` у шаблоні |
| Валідація | `Validators.minLength(3)` | Атрибут `minlength="2"` |
| Доступ до стану | `form.controls.todo` | Шаблонна змінна `#search="ngModel"` |
| Модуль | `ReactiveFormsModule` | `FormsModule` |

Чому поле пошуку не має атрибута `name`? Атрибут обов'язковий лише тоді, коли `ngModel` стоїть **усередині** `<form>` — щоб зареєструватися в `NgForm`. Наше поле самостійне, без батьківської форми.

`[(ngModel)]="query"` працює безпосередньо із записуваним сигналом: введення в поле викликає `query.set(...)`, а `computed` `visibleTasks` перераховується автоматично.

Додайте стилі панелі інструментів:

```scss title="src/app/components/task-list/task-list.scss (додати)"
.task-list__toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 12px;
}

.search {
  display: flex;
  flex-direction: column;
  gap: 4px;

  input {
    min-width: 240px;
    padding: 8px 12px;
    border: 1px solid var(--color-border, #d1d5db);
    border-radius: 8px;
    font: inherit;
  }

  &__hint {
    color: var(--color-muted, #6b7280);
  }
}

// Картка, яку зараз редагують, — підсвічуємо рамкою
app-task-card.editing {
  display: block;
  outline: 2px dashed var(--color-primary, #4f46e5);
  outline-offset: 2px;
  border-radius: 12px;
}
```

:::note[Чому селектор app-task-card працює]
Інкапсуляція стилів Angular обмежує стилі **елементами шаблону цього компонента**. Тег `<app-task-card>` якраз є в шаблоні `TaskList`, тому стиль до нього застосовується. А от до елементів **всередині** картки стилі `TaskList` не дістануть — і це правильно.
:::

### Крок 10. Перевірка сценаріїв

Запустіть `ng serve` і пройдіть сценарії. Відмітьте в зошиті, що кожен працює.

| № | Дія | Очікуваний результат |
|---|---|---|
| 1 | Відкрити сторінку | Форма «Нове завдання» без жодної червоної помилки |
| 2 | Натиснути «Додати завдання» з порожньою формою | Під полем тексту — «Введіть текст завдання.», поле червоне |
| 3 | Ввести «ab», вийти з поля | «Щонайменше 3 символи (зараз 2).» |
| 4 | Ввести вчорашню дату з клавіатури | «Дата не може бути в минулому…» |
| 5 | Заповнити коректно і додати | Нове завдання з'явилося першим у списку, форма очистилася, пріоритет — «Середній» |
| 6 | Натиснути ✏️ на картці | Заголовок «Редагування завдання», поля заповнені, картка обведена пунктиром |
| 7 | Змінити текст і зберегти | Картка оновилася, форма повернулася в режим створення |
| 8 | ✏️ → «Скасувати» | Форма очистилася, зміни не збережені |
| 9 | 🗑️ → «Скасувати» в діалозі | Завдання на місці |
| 10 | Ввести в пошук «з» | Підказка «щонайменше 2 символи», список не фільтрується |
| 11 | Ввести 2+ символи | Список відфільтровано; фільтр «Активні» і пошук працюють разом |

:::caution[Редагування простроченого завдання]
Спробуйте відредагувати завдання, у якого дедлайн **уже минув** (його підсвічує ваша директива `HighlightOverdue`). Форма не дасть зберегти навіть зміну тексту: валідатор `notInPast` бачить минулу дату. Це реальна бізнес-проблема: чи можна залишити прострочений дедлайн? Один з варіантів розв'язку — у самостійному завданні 3.
:::

### Крок 11. Налагодження: стан форми на екрані

Під час розробки корисно бачити модель форми наживо. Тимчасово додайте в кінець `task-form.html`:

```html title="src/app/components/task-form/task-form.html (тимчасово)"
<pre class="debug">
status: {{ form.status }}
value:  {{ form.getRawValue() | json }}
todo:   touched={{ form.controls.todo.touched }} dirty={{ form.controls.todo.dirty }}
errors: {{ form.controls.todo.errors | json }}
</pre>
```

Для пайпа `json` додайте `JsonPipe` (з `@angular/common`) у масив `imports` компонента. Поекспериментуйте:

1. Клацніть у поле тексту і вийдіть, нічого не ввівши, — `touched` стане `true`, а `dirty` залишиться `false`.
2. Введіть символ — `dirty: true`.
3. Натисніть ✏️ на картці — значення заповнилися з коду, але `dirty` знову `false`: зміни з коду не роблять поле «брудним».
4. Подивіться в DevTools → Elements на клас поля: `ng-untouched ng-pristine ng-valid` змінюються разом зі станом.

Після експериментів **видаліть** блок `<pre>` і `JsonPipe` з імпортів.

### Крок 12. Коміт результату

```bash
git add .
git commit -m "P6: reactive task form with validation, edit/remove, ngModel search"
```

**Результат роботи:** у TaskFlow можна створювати, редагувати й видаляти завдання через реактивну форму з валідацією, а шукати — через шаблонне поле з `ngModel`. Нові файли:

```text
src/app/
├── components/task-form/
│   ├── task-form.ts
│   ├── task-form.html
│   ├── task-form.scss
│   └── task-form.spec.ts
├── utils/date.ts
└── validators/not-in-past.ts
```

## Завдання для самостійного виконання

1. ★ Додайте у форму чекбокс «Виконано» (`completed`), який показується лише в режимі редагування (`@if (isEdit())`). Розширте `TaskDraft` і обробник `onSave`.
2. ★ Під полем дедлайну виведіть підказку «Залишилося N днів», коли дата обрана і коректна. Підказка: різниця в мілісекундах між `new Date(dueDate)` і `new Date(today)`, поділена на `86_400_000`.
3. ★★ Дозвольте зберігати прострочене завдання, якщо дату **не змінювали**: у валідаторі неможливо дізнатися про це, тому в `effect()` у режимі редагування вимикайте валідатор для простроченої дати (`removeValidators(notInPast)`) і повертайте його (`addValidators`) при створенні. Не забудьте `updateValueAndValidity()`.
4. ★★ Напишіть валідатор-фабрику `notBlankWords(min: number)`, що вимагає щонайменше `min` слів у тексті завдання (рядок з самих пробілів — помилка). Замініть ним `Validators.minLength(3)`.
5. ★★★ Додайте у форму `FormArray` «Підзадачі»: кнопка «+ Підзадача», поле тексту з `Validators.required` і кнопка «✕» для кожного рядка. Збережіть підзадачі в завданні (поле `subtasks?: string[]`) і покажіть їхню кількість у картці.

## Контрольні питання

1. Чому для форми завдання ми використали `NonNullableFormBuilder`? Який тип матиме `form.getRawValue()`?
2. Чому власний валідатор `notInPast` повертає `null` для порожнього значення?
3. Чому сьогоднішню дату не можна брати як `new Date().toISOString().slice(0, 10)`?
4. Чому рядки `'YYYY-MM-DD'` можна порівнювати операторами `<` і `>`?
5. Навіщо атрибут `[min]` на полі дати, якщо є валідатор? І навпаки?
6. За якої умови показується повідомлення про помилку і навіщо `markAllAsTouched()` у `submit()`?
7. Як форма дізнається, що треба перейти в режим редагування? Яку роль тут відіграє `effect()`?
8. Чому `onSave` створює новий масив замість `push` чи зміни елемента на місці?
9. Чому поле пошуку з `[(ngModel)]` не потребує атрибута `name`?
10. Порівняйте форму завдання й поле пошуку: де описана модель, як задається валідація, який модуль імпортується?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–12 і переконайтеся, що всі 11 сценаріїв кроку 10 працюють, а `ng build` проходить без помилок.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Подумайте і запишіть (3–5 речень): зараз масив завдань живе в `TaskList`. Що станеться, коли шапці (`Header`) знадобиться кількість активних завдань, а сторінці статистики — увесь список? Де краще зберігати ці дані? Ми розглянемо це на лекції 7 про сервіси.

## Що здати

- Посилання на репозиторій `taskflow` з комітом цієї роботи.
- Скриншот форми з повідомленнями про помилки (сценарії 2–4) і скриншот режиму редагування (сценарій 6).
- Код валідатора `notInPast` з коментарем, як він працює.
- Відповіді на контрольні питання.
