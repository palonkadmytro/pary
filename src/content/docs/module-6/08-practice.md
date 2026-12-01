---
title: "Робота з сервісами та HTTP-запитами"
description: "Переносимо дані TaskFlow із компонента в TaskService з HttpClient: завантажуємо завдання з DummyJSON, створюємо, оновлюємо й видаляємо їх запитами POST/PUT/DELETE, показуємо стани завантаження і помилки, використовуємо toSignal і takeUntilDestroyed та пишемо інтерцептор для логування запитів."
type: practice
pair: 8
topic: 105
---

## Мета роботи

- Підключити `HttpClient` до standalone-застосунку через `provideHttpClient(withFetch())`.
- Створити сервіс `TaskService` (`providedIn: 'root'`, `inject(HttpClient)`) і перенести в нього стан завдань на сигналах.
- Описати типи відповіді API (DTO) і перетворювати їх на модель застосунку.
- Виконувати запити GET, POST, PUT, DELETE до DummyJSON і оновлювати локальний стан після успішної відповіді.
- Показувати користувачу стани **завантаження**, **помилки** і **порожнього списку**, давати можливість повторити запит.
- Застосувати `subscribe` + `takeUntilDestroyed` для дій користувача і `toSignal` для даних шаблону.
- Написати функціональний інтерцептор, що логує кожен запит, його статус і тривалість.

## Що потрібно

| Що | Навіщо |
|---|---|
| Проєкт `taskflow` після практичної 6 | Стартовий стан (див. нижче) |
| Node.js LTS, Angular CLI, VS Code | Розробка |
| Доступ до інтернету | Запити до `https://dummyjson.com` |
| DevTools браузера: вкладки **Network** і **Console** | Перегляд запитів, відповідей і логів інтерцептора |
| Документація | [angular.dev: HTTP client](https://angular.dev/guide/http), [Interceptors](https://angular.dev/guide/http/interceptors), [RxJS interop](https://angular.dev/ecosystem/rxjs-interop), [DummyJSON: Todos](https://dummyjson.com/docs/todos) |

### Стартовий стан проєкту (після практичних 2, 4 і 6)

```text
taskflow/src/app/
├── app.ts, app.html, app.config.ts   ← App: <app-header /> + <main><app-task-list /></main>
├── models/task.ts                    ← Task, Priority, TaskDraft
├── data/mock-tasks.ts                ← статичний масив MOCK_TASKS
├── utils/date.ts                     ← todayIso(), toIsoDate()
├── validators/not-in-past.ts
├── pipes/priority-label-pipe.ts
├── directives/highlight-overdue.ts
└── components/
    ├── header/                       ← логотип і слоган
    ├── task-card/                    ← input task; output toggle, edit, remove
    ├── task-form/                    ← реактивна форма; input task; output save, cancel
    └── task-list/                    ← сигнали tasks, filter, editing, query; onSave, onRemove
```

Зараз **усі дані живуть у `TaskList`**: сигнал `tasks` ініціалізується масивом `MOCK_TASKS`, а методи `toggle`, `onSave`, `onRemove` змінюють його локально. Після перезавантаження сторінки зміни зникають, а шапка не знає, скільки завдань у списку. Сьогодні ми це виправимо.

## Короткі теоретичні відомості

### Архітектура після цієї роботи

```text
 Header ─────────┐                ┌──────── TaskList ── TaskForm, TaskCard × N
  activeCount()  │                │  tasks(), loading(), error()
  user (toSignal)│                │  create / update / toggle / remove
                 ▼                ▼
        UserService          TaskService   (providedIn: 'root', сигнали стану)
                 └──────┬─────────┘
                        ▼
                   HttpClient ──► loggingInterceptor ──► https://dummyjson.com
```

- **Компоненти** лише читають сигнали сервісу й викликають його методи.
- **`TaskService`** — єдине джерело правди про завдання: зберігає стан і знає, як говорити з API.
- **Інтерцептор** бачить кожен запит застосунку — ідеальне місце для логування.

### API DummyJSON для завдань

| Дія | Запит | Відповідь |
|---|---|---|
| Список | `GET /todos?limit=12&skip=0` | `{ todos: Todo[], total, skip, limit }` |
| Одне завдання | `GET /todos/1` | `Todo` |
| Створити | `POST /todos/add`, тіло `{ todo, completed, userId }` | Новий `Todo` з `id` |
| Оновити | `PUT /todos/1`, тіло `{ completed: true }` | Оновлений `Todo` |
| Видалити | `DELETE /todos/1` | `Todo` + `isDeleted: true`, `deletedOn` |

:::caution[DummyJSON — «фейковий» API]
DummyJSON **імітує** запис: POST, PUT і DELETE повертають правдоподібну відповідь, але **нічого не зберігають** на сервері. Тому:
- після перезавантаження сторінки ми знову отримаємо вихідний список;
- `POST /todos/add` щоразу повертає той самий `id` (наступний після останнього в базі), а `PUT`/`DELETE` для такого `id` повернуть **404** — сервер про нього не знає.

Для навчання це навіть корисно: ми навчимося працювати з реальними обмеженнями API. Створені локально завдання отримають власний `id`, а запити для них сервіс просто не відправлятиме.
:::

### Песимістичне оновлення

Ми оновлюватимемо локальний стан **після** успішної відповіді сервера (pessimistic update). Це просто і надійно: якщо запит не вдався, інтерфейс не показує неправдивих даних. Альтернатива — **оптимістичне** оновлення (optimistic update): змінити інтерфейс одразу, а при помилці відкотити. Воно дає швидший відгук, але складніше в реалізації — спробуєте в самостійному завданні 5.

## Хід роботи

### Крок 1. Досліджуємо API в браузері

Перш ніж писати код, подивіться на справжні відповіді. Відкрийте в браузері:

```text
https://dummyjson.com/todos?limit=3
```

```json title="Відповідь (скорочено)"
{
  "todos": [
    { "id": 1, "todo": "Do something nice for someone you care about", "completed": false, "userId": 152 },
    { "id": 2, "todo": "Memorize a poem", "completed": true, "userId": 13 },
    { "id": 3, "todo": "Watch a classic movie", "completed": true, "userId": 68 }
  ],
  "total": 254,
  "skip": 0,
  "limit": 3
}
```

Тексти завдань англійською, поля `priority` і `dueDate` відсутні — їх ми додаємо локально. Тепер спробуйте POST прямо з консолі DevTools (на будь-якій вкладці):

```js
await fetch('https://dummyjson.com/todos/add', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ todo: 'Вивчити HttpClient', completed: false, userId: 1 }),
}).then((r) => r.json());
// { id: 255, todo: 'Вивчити HttpClient', completed: false, userId: 1 }
```

Виконайте цей запит двічі — `id` буде однаковим. Тепер `fetch('https://dummyjson.com/todos/255').then(r => r.status)` — `404`. Саме про це попереджала виноска вище.

### Крок 2. Підключаємо HttpClient

Відкрийте `app.config.ts` і додайте `provideHttpClient`:

```ts title="src/app/app.config.ts" {2,9}
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideHttpClient, withFetch } from '@angular/common/http';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideHttpClient(withFetch()),
    provideRouter(routes),
  ],
};
```

Якщо у вашому файлі є `provideZonelessChangeDetection()`, залиште його. `withFetch()` вмикає реалізацію на основі `fetch()` API. Інтерцептор додамо сюди на кроці 10.

### Крок 3. Типи відповіді API і перетворення в модель

Те, що повертає сервер, і те, з чим працює застосунок, — **різні речі**. Об'єкт, що передається мережею, називають **DTO** (Data Transfer Object). Опишемо його окремо від `Task`:

```ts title="src/app/models/todo-dto.ts"
import { Priority, Task } from './task';
import { addDays, todayIso } from '../utils/date';

/** Завдання у форматі DummyJSON (https://dummyjson.com/todos). */
export interface TodoDto {
  id: number;
  todo: string;
  completed: boolean;
  userId: number;
}

/** Обгортка списку з пагінацією. */
export interface TodosResponse {
  todos: TodoDto[];
  total: number;
  skip: number;
  limit: number;
}

const PRIORITIES: Priority[] = ['low', 'medium', 'high'];

/**
 * Перетворює DTO на модель застосунку.
 * Сервер не знає про priority і dueDate, тож генеруємо їх детерміновано з id:
 * одне й те саме завдання завжди отримає однакові значення.
 */
export function toTask(dto: TodoDto): Task {
  return {
    id: dto.id,
    todo: dto.todo,
    completed: dto.completed,
    userId: dto.userId,
    priority: PRIORITIES[dto.id % 3],
    // кожне четверте — без дедлайну, решта — від 3 днів тому до 5 днів уперед
    dueDate: dto.id % 4 === 0 ? undefined : addDays(todayIso(), (dto.id % 9) - 3),
  };
}
```

Чому **явно** перелічуємо поля, а не пишемо `{ ...dto, priority, dueDate }`? Якщо сервер колись додасть у відповідь нові поля, spread непомітно занесе їх у нашу модель. Явне перетворення — це «митний контроль» на межі застосунку.

Деякі дедлайни в минулому — це навмисно: директива `HighlightOverdue` з практичної 4 має що підсвітити.

Додайте в `utils/date.ts` функцію `addDays`:

```ts title="src/app/utils/date.ts (додати в кінець)"
/** Додає до дати 'YYYY-MM-DD' вказану кількість днів (може бути від'ємною). */
export function addDays(isoDate: string, days: number): string {
  const [y, m, d] = isoDate.split('-').map(Number);
  // Date сам переносить переповнення: 32 січня → 1 лютого
  return toIsoDate(new Date(y, m - 1, d + days));
}
```

### Крок 4. Зрозумілі повідомлення про помилки

Користувачу не потрібен текст `Http failure response for https://...: 404 OK`. Створіть допоміжну функцію, що перетворює помилку на людську мову:

```ts title="src/app/utils/http-error.ts"
import { HttpErrorResponse } from '@angular/common/http';

export function toErrorMessage(err: unknown): string {
  if (err instanceof HttpErrorResponse) {
    if (err.status === 0) {
      return 'Немає з’єднання з сервером. Перевірте інтернет і спробуйте ще раз.';
    }
    if (err.status === 404) {
      return 'Завдання не знайдено на сервері.';
    }
    if (err.status >= 500) {
      return 'Сервер тимчасово недоступний. Спробуйте пізніше.';
    }
    return err.error?.message ?? `Помилка запиту (${err.status}).`;
  }
  return err instanceof Error ? err.message : 'Невідома помилка.';
}
```

`status === 0` означає, що відповіді від сервера взагалі не було: немає мережі, запит заблоковано CORS або скасовано.

### Крок 5. Генеруємо TaskService

```bash
ng generate service services/task-service
```

CLI створить `src/app/services/task-service.ts` з класом `TaskService` і файл тестів `task-service.spec.ts` (він знадобиться на практичній 14). Повністю замініть вміст сервісу:

```ts title="src/app/services/task-service.ts"
import { HttpClient, HttpParams } from '@angular/common/http';
import { Injectable, computed, inject, signal } from '@angular/core';
import { Observable, catchError, finalize, map, of, tap, throwError } from 'rxjs';
import { Task, TaskDraft } from '../models/task';
import { TodoDto, TodosResponse, toTask } from '../models/todo-dto';
import { toErrorMessage } from '../utils/http-error';

const API_URL = 'https://dummyjson.com/todos';

@Injectable({ providedIn: 'root' })
export class TaskService {
  private readonly http = inject(HttpClient);

  // ---- Стан: записувані сигнали приватні, назовні — лише читання ----
  private readonly _tasks = signal<Task[]>([]);
  private readonly _loading = signal(false);
  private readonly _error = signal<string | null>(null);

  readonly tasks = this._tasks.asReadonly();
  readonly loading = this._loading.asReadonly();
  readonly error = this._error.asReadonly();

  readonly activeCount = computed(() => this._tasks().filter((t) => !t.completed).length);
  readonly completedCount = computed(() => this._tasks().length - this.activeCount());

  /** id завдань, створених у цьому сеансі: DummyJSON про них не знає. */
  private readonly localIds = new Set<number>();

  // ---- GET: завантаження списку ----
  load(limit = 12): Observable<Task[]> {
    this._loading.set(true);
    this._error.set(null);

    const params = new HttpParams().set('limit', limit);

    return this.http.get<TodosResponse>(API_URL, { params }).pipe(
      map((res) => res.todos.map(toTask)),
      tap((tasks) => this._tasks.set(tasks)),
      catchError((err) => {
        this._error.set(toErrorMessage(err));
        return of([]);
      }),
      finalize(() => this._loading.set(false)),
    );
  }

  // ---- POST: створення ----
  create(draft: TaskDraft): Observable<Task> {
    const body = { todo: draft.todo, completed: false, userId: 1 };

    return this.http.post<TodoDto>(`${API_URL}/add`, body).pipe(
      map((dto) => ({
        ...toTask(dto),
        id: this.nextLocalId(), // сервер повертає той самий id — генеруємо власний
        priority: draft.priority,
        dueDate: draft.dueDate,
      })),
      tap((task) => {
        this.localIds.add(task.id);
        this._tasks.update((list) => [task, ...list]);
      }),
    );
  }

  // ---- PUT: оновлення ----
  update(task: Task): Observable<Task> {
    const request$ = this.localIds.has(task.id)
      ? of(task) // локальне завдання — сервер його не знає, запит не потрібен
      : this.http
          .put<TodoDto>(`${API_URL}/${task.id}`, { todo: task.todo, completed: task.completed })
          .pipe(map(() => task)); // priority і dueDate сервер не зберігає — беремо наші

    return request$.pipe(
      tap((updated) =>
        this._tasks.update((list) => list.map((t) => (t.id === updated.id ? updated : t))),
      ),
    );
  }

  toggle(id: number): Observable<Task> {
    const task = this._tasks().find((t) => t.id === id);
    if (!task) {
      return throwError(() => new Error(`Завдання #${id} не знайдено.`));
    }
    return this.update({ ...task, completed: !task.completed });
  }

  // ---- DELETE: видалення ----
  remove(id: number): Observable<void> {
    const request$ = this.localIds.has(id)
      ? of(undefined)
      : this.http.delete(`${API_URL}/${id}`).pipe(map(() => undefined));

    return request$.pipe(
      tap(() => {
        this.localIds.delete(id);
        this._tasks.update((list) => list.filter((t) => t.id !== id));
      }),
    );
  }

  private nextLocalId(): number {
    // Локальні id починаються з 10 001, щоб не перетинатися з id сервера (1…254)
    return Math.max(10_000, ...this._tasks().map((t) => t.id)) + 1;
  }
}
```

Розберімо рішення:

- **Методи повертають `Observable`**, а не підписуються самі. Рішення «коли запускати і як реагувати на результат» залишається за тим, хто викликає. Нагадування: без `subscribe` запит не піде!
- **`tap`** оновлює стан лише після успішної відповіді — це і є песимістичне оновлення. Якщо запит упаде, `tap` не виконається, а помилка дійде до підписника.
- **`load` сам обробляє помилку** через `catchError` і записує її в сигнал `error`: помилку завантаження показуємо на місці списку. А помилки дій (створити, видалити) сервіс **не ховає** — їх покаже компонент.
- **`finalize`** знімає прапорець завантаження і при успіху, і при помилці — як `finally`.
- **`toggle`** перевикористовує `update`; якщо завдання немає, повертає потік-помилку `throwError(...)`, щоб підписник обробив її так само, як HTTP-помилку.
- Записувані сигнали **приватні**: змінити список можна лише методами сервісу.

### Крок 6. TaskList: беремо дані із сервісу

Тепер `TaskList` не зберігає завдання сам — він читає сигнали сервісу. Повністю замініть `task-list.ts`:

```ts title="src/app/components/task-list/task-list.ts"
import { Component, DestroyRef, computed, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { FormsModule } from '@angular/forms';
import { Observable, finalize } from 'rxjs';
import { Task, TaskDraft } from '../../models/task';
import { TaskService } from '../../services/task-service';
import { toErrorMessage } from '../../utils/http-error';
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
  private readonly taskService = inject(TaskService);
  private readonly destroyRef = inject(DestroyRef);

  // Стан із сервісу (лише читання)
  readonly tasks = this.taskService.tasks;
  readonly loading = this.taskService.loading;
  readonly loadError = this.taskService.error;

  // Локальний стан інтерфейсу — лишається в компоненті
  readonly filter = signal<TaskFilter>('all');
  readonly editing = signal<Task | null>(null);
  readonly query = signal('');
  readonly saving = signal(false);
  readonly actionError = signal<string | null>(null);

  readonly visibleTasks = computed(() => {
    const f = this.filter();
    const q = this.query().trim().toLowerCase();

    return this.tasks()
      .filter((t) => (f === 'all' ? true : f === 'active' ? !t.completed : t.completed))
      .filter((t) => q.length < 2 || t.todo.toLowerCase().includes(q));
  });

  constructor() {
    this.reload();
  }

  reload() {
    this.taskService.load().pipe(takeUntilDestroyed(this.destroyRef)).subscribe();
  }

  toggle(id: number) {
    this.run(this.taskService.toggle(id));
  }

  onSave(draft: TaskDraft) {
    const current = this.editing();
    const request$ = current
      ? this.taskService.update({ ...current, ...draft })
      : this.taskService.create(draft);

    this.run(request$, () => this.editing.set(null));
  }

  onEdit(task: Task) {
    this.editing.set(task);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  onRemove(id: number) {
    const task = this.tasks().find((t) => t.id === id);
    if (!task || !confirm(`Видалити завдання «${task.todo}»?`)) {
      return;
    }
    this.run(this.taskService.remove(id), () => {
      if (this.editing()?.id === id) {
        this.editing.set(null);
      }
    });
  }

  /** Виконує дію із сервером: прапорець saving, обробка помилки, автоматична відписка. */
  private run<T>(request$: Observable<T>, onSuccess?: () => void) {
    this.saving.set(true);
    this.actionError.set(null);

    request$
      .pipe(
        finalize(() => this.saving.set(false)),
        takeUntilDestroyed(this.destroyRef),
      )
      .subscribe({
        next: () => onSuccess?.(),
        error: (err) => this.actionError.set(toErrorMessage(err)),
      });
  }
}
```

Що змінилося порівняно з практичною 6:

- Імпорт `MOCK_TASKS` зник: дані приходять із сервера. Файл `data/mock-tasks.ts` не видаляйте — він знадобиться для тестів на практичній 14.
- **Стан даних** (`tasks`, `loading`, `loadError`) — у сервісі; **стан інтерфейсу** (`filter`, `editing`, `query`, `saving`) — у компоненті. Фільтр і пошук потрібні лише цьому екрану, тому їм не місце в глобальному сервісі.
- **`takeUntilDestroyed(this.destroyRef)`**: метод `run` викликається з обробників кліків, тобто **поза** контекстом впровадження, тому `DestroyRef` передаємо явно. Якщо компонент знищиться до відповіді, запит буде скасовано.
- Метод `run<T>` усуває дублювання: три дії (перемкнути, зберегти, видалити) обробляються однаково.
- `filter`, `query` і `visibleTasks` не змінилися — `computed` просто читає тепер сигнал сервісу.

:::tip[Чому не subscribe в сервісі?]
Можна було б підписуватися всередині сервісу, і компонент просто викликав би `taskService.load()`. Але тоді компонент не дізнався б, коли дія завершилася і чи вдалася вона, — а нам треба закрити форму редагування лише після успішного збереження. Повертаючи Observable, сервіс залишає це рішення компоненту.
:::

### Крок 7. TaskList: шаблон зі станами

Шаблон тепер має показати чотири стани: завантаження, помилку завантаження, порожній список і дані. Повністю замініть `task-list.html`:

```html title="src/app/components/task-list/task-list.html"
<app-task-form
  [task]="editing()"
  (save)="onSave($event)"
  (cancel)="editing.set(null)"
/>

@if (actionError(); as message) {
  <div class="alert alert--error" role="alert">
    <span>{{ message }}</span>
    <button type="button" class="alert__close" (click)="actionError.set(null)" aria-label="Закрити">✕</button>
  </div>
}

<section class="task-list" [attr.aria-busy]="loading() || saving()">
  <div class="task-list__head">
    <h1 class="task-list__title">Мої завдання</h1>
    <p class="task-list__count">
      Показано: {{ visibleTasks().length }} з {{ tasks().length }}
      @if (saving()) {
        <span class="task-list__saving">· зберігаємо…</span>
      }
    </p>
  </div>

  <div class="task-list__toolbar">
    <div class="filters" role="group" aria-label="Фільтр завдань">
      <button type="button" [class.active]="filter() === 'all'" (click)="filter.set('all')">Усі</button>
      <button type="button" [class.active]="filter() === 'active'" (click)="filter.set('active')">Активні</button>
      <button type="button" [class.active]="filter() === 'completed'" (click)="filter.set('completed')">Виконані</button>
    </div>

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

  @if (loading()) {
    <!-- 1. Завантаження: «скелетони» замість карток -->
    <div class="task-list__grid">
      @for (i of [1, 2, 3, 4, 5, 6]; track i) {
        <div class="skeleton" aria-hidden="true"></div>
      }
    </div>
    <p class="visually-hidden">Завантаження завдань…</p>
  } @else if (loadError(); as message) {
    <!-- 2. Помилка завантаження з кнопкою повтору -->
    <div class="state state--error" role="alert">
      <p>😕 {{ message }}</p>
      <button type="button" class="btn btn--primary" (click)="reload()">Спробувати ще раз</button>
    </div>
  } @else {
    <!-- 3–4. Дані або порожній стан -->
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
  }
</section>
```

- `@if (loadError(); as message)` — **псевдонім** результату виразу: всередині блоку значення доступне як `message` з уже звуженим типом `string` (без `null`).
- `@for (i of [1, 2, 3, 4, 5, 6]; ...)` — літерал масиву прямо в шаблоні, щоб намалювати шість «скелетонів».
- `aria-busy` повідомляє допоміжним технологіям, що вміст оновлюється; прихований текст `visually-hidden` озвучить стан завантаження.

### Крок 8. Стилі станів

Додайте в `task-list.scss`:

```scss title="src/app/components/task-list/task-list.scss (додати)"
.task-list__saving {
  color: var(--color-primary);
  font-weight: 600;
}

// Скелетон — сірий блок з «відблиском», що біжить
.skeleton {
  height: 132px;
  border-radius: var(--radius);
  background: linear-gradient(90deg, #eceff4 25%, #f6f7fa 37%, #eceff4 63%);
  background-size: 400% 100%;
  animation: shimmer 1.4s ease infinite;
}

@keyframes shimmer {
  0% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0 50%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton {
    animation: none;
  }
}

.state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 40px 16px;
  border: 1px dashed var(--color-border);
  border-radius: var(--radius);
  text-align: center;

  &--error {
    border-color: #fecaca;
    background-color: #fef2f2;
    color: #991b1b;
  }
}

.alert {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 16px;
  padding: 12px 16px;
  border-radius: 8px;

  &--error {
    border: 1px solid #fecaca;
    background-color: #fef2f2;
    color: #991b1b;
  }

  &__close {
    border: none;
    background: none;
    color: inherit;
  }
}

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}
```

Запустіть `ng serve`. На мить з'являться скелетони, потім — 12 завдань із DummyJSON англійською, з різними пріоритетами й дедлайнами; прострочені підсвічені вашою директивою.

Перевірте всі дії і подивіться у вкладку **Network** (фільтр **Fetch/XHR**):

| Дія | Що бачимо в Network | Що в інтерфейсі |
|---|---|---|
| Відкрити сторінку | `GET todos?limit=12` → 200 | Скелетони → список |
| Перемкнути статус завдання з сервера | `PUT todos/3` → 200 | Статус змінився |
| Додати завдання | `POST todos/add` → 200/201 | Нове завдання першим |
| Перемкнути статус **нового** завдання | Запиту немає | Статус змінився (локально) |
| Редагувати завдання з сервера | `PUT todos/N` → 200 | Картка оновилася, форма закрилася |
| Видалити завдання | `DELETE todos/N` → 200 | Картка зникла |

Клацніть на запит у Network і подивіться вкладки **Headers** (метод, статус, `Content-Type: application/json`), **Payload** (тіло POST/PUT) і **Response**.

### Крок 9. Шапка: спільний стан і toSignal

Тепер покажемо силу сервісу-одиночки: шапка виведе лічильники завдань, хоча **жодних** `input()` між `Header` і `TaskList` немає. Заразом виведемо ім'я користувача з `GET /users/1` через `toSignal`.

Створіть невеликий сервіс користувачів:

```bash
ng generate service services/user-service
```

```ts title="src/app/services/user-service.ts"
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';

export interface User {
  id: number;
  firstName: string;
  lastName: string;
  image: string;
}

@Injectable({ providedIn: 'root' })
export class UserService {
  private readonly http = inject(HttpClient);

  getUser(id: number): Observable<User> {
    return this.http.get<User>(`https://dummyjson.com/users/${id}`);
  }
}
```

DummyJSON повертає про користувача значно більше полів (адреса, компанія, банківська картка — усе вигадане), але в інтерфейсі `User` ми описуємо лише ті, що використовуємо. TypeScript-інтерфейс не «обрізає» об'єкт, він лише каже компілятору, до яких полів ми звертаємося.

Оновіть `Header`:

```ts title="src/app/components/header/header.ts"
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, of } from 'rxjs';
import { TaskService } from '../../services/task-service';
import { UserService } from '../../services/user-service';

@Component({
  selector: 'app-header',
  templateUrl: './header.html',
  styleUrl: './header.scss',
})
export class Header {
  private readonly taskService = inject(TaskService);
  private readonly userService = inject(UserService);

  protected readonly appName = 'TaskFlow';
  protected readonly slogan = 'Трекер завдань студента';

  // Той самий екземпляр TaskService, що й у TaskList, — ті самі сигнали
  protected readonly activeCount = this.taskService.activeCount;
  protected readonly completedCount = this.taskService.completedCount;

  // Observable → сигнал; при помилці показуємо шапку без користувача
  protected readonly user = toSignal(
    this.userService.getUser(1).pipe(catchError(() => of(null))),
    { initialValue: null },
  );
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

    <div class="header__stats" aria-live="polite">
      <span class="header__stat">Активних: <b>{{ activeCount() }}</b></span>
      <span class="header__stat">Виконано: <b>{{ completedCount() }}</b></span>
    </div>

    @if (user(); as u) {
      <div class="header__user">
        <img [src]="u.image" [alt]="u.firstName" width="32" height="32" />
        <span>{{ u.firstName }} {{ u.lastName }}</span>
      </div>
    }
  </div>
</header>
```

```scss title="src/app/components/header/header.scss (додати всередину блоку .header)"
  &__stats {
    display: flex;
    gap: 12px;
    margin-left: auto;
    font-size: 0.9rem;
  }

  &__stat b {
    color: var(--color-primary);
  }

  &__user {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.9rem;

    img {
      border-radius: 50%;
      background-color: var(--color-bg);
    }
  }
```

Перемкніть статус кількох завдань — лічильники в шапці змінюються миттєво. Між компонентами немає жодного зв'язку через шаблон: обидва просто читають сигнали одного екземпляра `TaskService`.

:::note[Чому тут toSignal, а в TaskList — subscribe]
Користувача ми завантажуємо **один раз** і просто показуємо — це ідеальний випадок для `toSignal`: він сам підпишеться і сам відпишеться. А в `TaskList` дії запускаються **кліками** і після них потрібно щось зробити (закрити форму, показати помилку) — там зручніший `subscribe` із `takeUntilDestroyed`.
:::

### Крок 10. Інтерцептор для логування

Інтерцептор бачить **усі** запити застосунку: і завдань, і користувача. Згенеруйте його:

```bash
ng generate interceptor interceptors/logging
```

CLI створить файл `logging-interceptor.ts` (у старіших версіях — `logging.interceptor.ts`) з функцією `loggingInterceptor`. Замініть вміст:

```ts title="src/app/interceptors/logging-interceptor.ts"
import { HttpErrorResponse, HttpInterceptorFn, HttpResponse } from '@angular/common/http';
import { finalize, tap } from 'rxjs';

/** Логує кожен HTTP-запит: метод, URL, статус і тривалість. */
export const loggingInterceptor: HttpInterceptorFn = (req, next) => {
  const startedAt = performance.now();
  let status: number | 'cancelled' = 'cancelled';

  return next(req).pipe(
    tap({
      next: (event) => {
        // Через інтерцептор проходять різні події; нас цікавить лише відповідь
        if (event instanceof HttpResponse) {
          status = event.status;
        }
      },
      error: (err: HttpErrorResponse) => {
        status = err.status;
      },
    }),
    finalize(() => {
      const ms = Math.round(performance.now() - startedAt);
      const ok = typeof status === 'number' && status >= 200 && status < 400;
      console.log(
        `%c[HTTP] ${req.method} ${req.urlWithParams} → ${status} (${ms} мс)`,
        `color: ${ok ? '#16a34a' : '#dc2626'}`,
      );
    }),
  );
};
```

- `next(req)` передає запит далі і повертає потік відповіді; ми лише «підглядаємо» в нього через `tap`, нічого не змінюючи.
- `HttpResponse` — фінальна подія з відповіддю. Крім неї, потік може містити службові події (наприклад, `HttpSentEvent`), тому перевіряємо тип через `instanceof`.
- `finalize` спрацює в усіх випадках: успіх, помилка, скасування (`takeUntilDestroyed`). Якщо запит скасовано, статус залишиться `'cancelled'`.
- `%c` у `console.log` — CSS-стилі для тексту в консолі: успішні запити зелені, невдалі — червоні.

Зареєструйте інтерцептор:

```ts title="src/app/app.config.ts" {2-3,10}
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { loggingInterceptor } from './interceptors/logging-interceptor';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideHttpClient(withFetch(), withInterceptors([loggingInterceptor])),
    provideRouter(routes),
  ],
};
```

Перезавантажте сторінку і відкрийте **Console**:

```text
[HTTP] GET https://dummyjson.com/users/1 → 200 (184 мс)
[HTTP] GET https://dummyjson.com/todos?limit=12 → 200 (211 мс)
```

Виконайте кілька дій і переконайтеся, що кожен запит з'являється в журналі.

### Крок 11. Перевіряємо обробку помилок

Добре написаний застосунок має гідно поводитися, коли щось іде не так. Змоделюйте три ситуації.

**1. Неправильна адреса (404).** Тимчасово змініть у сервісі `API_URL` на `'https://dummyjson.com/todoss'` і збережіть. На місці списку з'явиться «Завдання не знайдено на сервері.» і кнопка «Спробувати ще раз», а в консолі — червоний рядок з `→ 404`. Поверніть правильну адресу і натисніть кнопку — список завантажиться.

**2. Немає мережі (статус 0).** DevTools → **Network** → випадний список **No throttling** → **Offline**. Натисніть ✏️ на будь-якому завданні з сервера і збережіть — над списком з'явиться «Немає з'єднання з сервером…», а форма залишиться в режимі редагування, бо `onSuccess` не викликався. Поверніть **No throttling**.

**3. Повільна мережа.** Оберіть **Slow 4G** (або **3G**) і перезавантажте сторінку: скелетони тепер видно кілька секунд. Перемкніть статус завдання — біля лічильника з'явиться «· зберігаємо…». Поверніть **No throttling**.

:::caution[Типові помилки]
- **`NullInjectorError: No provider for _HttpClient`** — не додано `provideHttpClient()` в `app.config.ts`.
- **Запит не з'являється в Network** — на Observable ніхто не підписався. Перевірте, що після виклику методу сервісу є `.subscribe()` (або `toSignal`).
- **Запит відправляється двічі** — ви підписалися двічі на той самий потік (наприклад, і `subscribe`, і `toSignal`). Кожна підписка на HTTP-Observable — окремий запит.
- **`NG0203: inject() must be called from an injection context`** — `inject()` викликано в методі, а не в полі класу чи конструкторі.
- **Шапка показує `0`, а список порожній без помилки** — перевірте, що в `toTask` поля називаються як в API (`todo`, а не `title`).
:::

### Крок 12. Коміт результату

```bash
git add .
git commit -m "P8: TaskService with HttpClient, CRUD to DummyJSON, loading/error states, logging interceptor"
```

**Результат роботи:** TaskFlow завантажує завдання з DummyJSON, створює, редагує, перемикає й видаляє їх через HTTP-запити, показує стани завантаження і помилок, а шапка відображає лічильники зі спільного сервісу та ім'я користувача. Кожен запит логується інтерцептором. Нові файли:

```text
src/app/
├── interceptors/logging-interceptor.ts
├── models/todo-dto.ts
├── services/
│   ├── task-service.ts
│   ├── task-service.spec.ts
│   ├── user-service.ts
│   └── user-service.spec.ts
└── utils/http-error.ts
```

## Завдання для самостійного виконання

1. ★ Додайте під списком кнопку «Завантажити ще», яка підвантажує наступні 12 завдань (`skip`). Додайте в сервіс метод `loadMore()`, що **дописує** завдання в кінець списку, і сигнал `hasMore` (порівняйте кількість завантажених з `total`).
2. ★ Додайте в `loggingInterceptor` лічильник запитів за сеанс і виводьте його номер у кожному рядку логу: `[HTTP #3] GET ...`.
3. ★★ Зараз у режимі створення `TaskForm` очищається одразу після `emit`, навіть якщо сервер повернув помилку, і користувач втрачає введений текст. Виправте: нехай форма скидається лише після успіху (підказка: додайте у `TaskForm` публічний метод `reset()` і викличте його з `TaskList` через `viewChild(TaskForm)` в `onSuccess`).
4. ★★ Напишіть другий інтерцептор `retryInterceptor`, що повторює **GET**-запити до 2 разів із затримкою 1 с у разі помилки зі статусом 0 або 5xx (`retry({ count: 2, delay: ... })`). Інші методи не повторюйте — чому повторювати POST небезпечно?
5. ★★★ Реалізуйте **оптимістичне** перемикання статусу: у `toggle` змініть сигнал одразу, а якщо запит завершився помилкою, поверніть попередній стан (`catchError` → відкат → `throwError`). Перевірте в режимі **Offline**.

## Контрольні питання

1. Навіщо переносити дані з `TaskList` у `TaskService`? Що дає `providedIn: 'root'`?
2. Що робить `provideHttpClient(withFetch())` і що станеться без нього?
3. Що таке DTO? Навіщо функція `toTask` і чому поля в ній перелічені явно?
4. Чому методи `TaskService` повертають `Observable`, а не підписуються самі?
5. Що таке песимістичне оновлення? У якому операторі ми оновлюємо стан і чому саме там?
6. Чому записувані сигнали в сервісі приватні, а назовні — `asReadonly()`?
7. Яку проблему DummyJSON розв'язує множина `localIds`?
8. Навіщо `takeUntilDestroyed(this.destroyRef)` у методі `run`? Чому тут не можна написати `takeUntilDestroyed()` без аргументу?
9. Чим `toSignal` у шапці відрізняється від `subscribe` у `TaskList`? Коли що обирати?
10. Як шапка дізнається про зміну кількості активних завдань без жодних `input()`?
11. Що таке інтерцептор? Чому для логування статусу використано `tap` і `finalize`?
12. Що означає статус `0` у `HttpErrorResponse`? Як змоделювати таку помилку?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–12 і переконайтеся, що всі дії з таблиці кроку 8 працюють, а сценарії кроку 11 обробляються без «білого екрана».
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Подумайте і запишіть (3–5 речень): зараз увесь застосунок — одна сторінка. Як би ви показали окрему сторінку одного завдання з адресою `/tasks/5`? Який метод сервісу для цього знадобиться і що робити, якщо завдання з таким `id` немає? Повернемося до цього на лекції 9 про маршрутизацію.

## Що здати

- Посилання на репозиторій `taskflow` з комітом цієї роботи.
- Скриншот застосунку зі списком із DummyJSON і лічильниками в шапці.
- Скриншот вкладки **Network** із запитами GET, POST, PUT і DELETE та скриншот **Console** з логами інтерцептора.
- Скриншот стану помилки (сценарій 1 або 2 кроку 11).
- Відповіді на контрольні питання.
