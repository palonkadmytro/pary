---
title: "Реалізація маршрутизації в SPA"
description: "Перетворюємо TaskFlow на багатосторінковий SPA: маршрути /tasks, /tasks/:id, /tasks/new, /about і сторінка 404, навігація через routerLink і routerLinkActive, параметри маршруту через input() і withComponentInputBinding, лінива сторінка статистики через loadComponent і функціональний гард canDeactivate для незбереженої форми."
type: practice
pair: 10
topic: 107
---

## Мета роботи

- Підключити маршрутизатор до проєкту TaskFlow і розбити застосунок на сторінки (page components).
- Налаштувати маршрути `/tasks`, `/tasks/:id`, `/tasks/new`, `/tasks/:id/edit`, `/about`, `/stats` і сторінку 404 (`**`).
- Зробити навігацію в шапці через `routerLink` і `routerLinkActive`, посилання з картки завдання на сторінку деталей.
- Отримувати параметр `:id` через `input()` з `withComponentInputBinding()` і правильно реагувати на його зміну.
- Перенести стан списку завдань у `TaskService`, щоб дані не губилися під час переходів між сторінками.
- Винести сторінку статистики в окремий чанк через `loadComponent` і перевірити ліниве завантаження.
- Написати функціональний гард `canDeactivate`, що попереджає про незбережені зміни у формі.

## Що потрібно

**Стартовий стан проєкту** — `taskflow` після практичної 8:

- `src/app/models/task.ts` — інтерфейс `Task` (`id`, `todo`, `completed`, `userId` з DummyJSON і локальні `priority: 'low' | 'medium' | 'high'`, `dueDate`);
- компоненти `Header`, `TaskCard` (`task = input.required<Task>()`, події через `output()`), `TaskList` (отримує масив завдань, має фільтр «усі / активні / виконані» на сигналах і передає події карток угору);
- `PriorityLabelPipe`, директива `HighlightOverdue`, реактивна форма додавання завдання з власним валідатором «дата не в минулому» (практична 6) і пошук з `ngModel`;
- `TaskService` (`providedIn: 'root'`, `inject(HttpClient)`) з GET/POST/PUT/DELETE до `https://dummyjson.com/todos`, станом завантаження й помилки та інтерцептор логування запитів;
- усе це відображається **на одній сторінці** в `App`, а масив у `app.routes.ts` поки порожній.

| Програма | Призначення | Де взяти |
|---|---|---|
| **Node.js LTS** | Виконання npm і Angular CLI | [nodejs.org](https://nodejs.org) |
| **Angular CLI** | `ng serve`, `ng generate`, `ng build` | `npm i -g @angular/cli` |
| **VS Code** + **Angular Language Service** | Редактор, підказки в шаблонах | [code.visualstudio.com](https://code.visualstudio.com) |
| **Angular DevTools** | Розширення браузера: дерево компонентів і маршрутів | Chrome Web Store / Firefox Add-ons |
| Сучасний браузер | Chrome, Edge або Firefox | — |

:::note[Якщо ваші назви відрізняються]
У прикладах використано такі шляхи: `src/app/components/header/header.ts`, `src/app/components/task-list/task-list.ts`, `src/app/services/task.service.ts`, `src/app/validators/not-in-past.ts`, `src/app/interceptors/logging.interceptor.ts`. Якщо у вашому проєкті файли, класи чи назви подій інші (наприклад, `TaskFormComponent` або подія `deleted` замість `remove`), підставляйте свої — суть кроків від цього не зміниться.
:::

## Короткі теоретичні відомості

Маршрутизатор Angular (`@angular/router`) зіставляє адресу в рядку браузера з масивом маршрутів і рендерить компонент знайденого маршруту в `<router-outlet>`. Перехід відбувається без перезавантаження сторінки: сервіси (зокрема `TaskService`) продовжують жити, а компоненти сторінок створюються і знищуються.

| Що потрібно | Інструмент |
|---|---|
| Описати маршрути | Масив `Routes` у `app.routes.ts` |
| Підключити маршрутизатор | `provideRouter(routes, ...features)` в `app.config.ts` |
| Місце для сторінки | `<router-outlet />` |
| Посилання | `routerLink="/tasks"`, `[routerLink]="['/tasks', id]"` |
| Активний пункт меню | `routerLinkActive="active"`, `[routerLinkActiveOptions]="{ exact: true }"` |
| Параметр `:id` | `id = input.required(...)` + `withComponentInputBinding()` |
| Перехід з коду | `inject(Router).navigate([...])` |
| Окремий чанк | `loadComponent: () => import(...)` |
| Перевірка перед виходом | `canDeactivate: [guardFn]`, тип `CanDeactivateFn<T>` |

Карта застосунку, яку ми побудуємо:

```text
/                    → перенаправлення на /tasks
/tasks               → TasksPage        (список, фільтр, пошук)
/tasks/new           → TaskFormPage     (створення)          canDeactivate
/tasks/:id           → TaskDetailsPage  (деталі завдання)
/tasks/:id/edit      → TaskFormPage     (редагування)        canDeactivate
/stats               → StatsPage        (lazy, loadComponent)
/about               → AboutPage
/**                  → NotFoundPage     (404)
```

## Хід роботи

### Крок 1. Перевірка стартового стану

Відкрийте проєкт і запустіть dev-сервер:

```bash
cd taskflow
ng serve -o
```

Переконайтеся, що список завдань завантажується з DummyJSON, форма додає завдання, а в консолі браузера видно повідомлення інтерцептора логування. Закомітьте поточний стан, якщо ще не зробили цього:

```bash
git add .
git commit -m "P8: TaskService, HttpClient, interceptor"
```

Відкрийте `src/app/app.routes.ts` — CLI створив його під час `ng new`:

```ts title="src/app/app.routes.ts"
import { Routes } from '@angular/router';

export const routes: Routes = [];
```

а в `src/app/app.config.ts` уже є `provideRouter(routes)`. Тобто маршрутизатор підключений, просто маршрутів немає.

### Крок 2. Генерація сторінок

Створіть компоненти сторінок у папці `pages/`:

```bash
ng generate component pages/tasks-page
ng generate component pages/task-details-page
ng generate component pages/task-form-page
ng generate component pages/stats-page
ng generate component pages/about-page
ng generate component pages/not-found-page
```

Кожна команда створить у `src/app/pages/` папку з файлами `.ts`, `.html`, `.scss` і `.spec.ts`, а клас отримає назву без суфікса: `TasksPage`, `TaskDetailsPage`, `TaskFormPage`, `StatsPage`, `AboutPage`, `NotFoundPage`.

Домовленість: компоненти з `pages/` знають про маршрутизатор і сервіси, а компоненти з `components/` отримують дані лише через `input()` і повідомляють про події через `output()`.

### Крок 3. Стан списку — у сервісі

Поки все жило на одній сторінці, список завдань міг зберігатися в `App`. Тепер сторінки створюються і знищуються при кожному переході: якщо тримати масив у `TasksPage`, після переходу на `/tasks/new` і назад він завантажиться з сервера заново, а щойно створене завдання зникне (DummyJSON лише імітує збереження — див. нижче).

Сервіс з `providedIn: 'root'` — один на весь застосунок і живе, доки відкрита вкладка. Тому **стан списку переносимо в сервіс**. Порівняйте свій `TaskService` з кодом нижче: HTTP-запити з практичної 8 залишаються, а додаються сигнал `tasks`, метод `load()` і метод `getById()`.

```ts title="src/app/services/task.service.ts"
import { HttpClient } from '@angular/common/http';
import { Injectable, inject, signal } from '@angular/core';
import { Observable, map, of, tap } from 'rxjs';
import { Task } from '../models/task';

// Формат даних DummyJSON
interface TodoDto {
  id: number;
  todo: string;
  completed: boolean;
  userId: number;
}

interface TodosResponse {
  todos: TodoDto[];
  total: number;
  skip: number;
  limit: number;
}

export type NewTask = Omit<Task, 'id'>;
export type TaskChanges = Partial<NewTask>;

// DummyJSON не має priority і dueDate — додаємо значення за замовчуванням
function toTask(dto: TodoDto): Task {
  return { ...dto, priority: 'medium', dueDate: null };
}

@Injectable({ providedIn: 'root' })
export class TaskService {
  private http = inject(HttpClient);
  private apiUrl = 'https://dummyjson.com/todos';

  /** Список завдань — спільний для всіх сторінок */
  readonly tasks = signal<Task[]>([]);
  readonly loading = signal(false);
  readonly error = signal<string | null>(null);

  private loaded = false;
  /** id завдань, створених у цій сесії (на сервері їх немає) */
  private localIds = new Set<number>();

  /** Завантажує список один раз; повторні виклики нічого не роблять */
  load(): void {
    if (this.loaded || this.loading()) return;

    this.loading.set(true);
    this.error.set(null);

    this.http
      .get<TodosResponse>(`${this.apiUrl}?limit=20`)
      .pipe(map((res) => res.todos.map(toTask)))
      .subscribe({
        next: (tasks) => {
          this.tasks.set(tasks);
          this.loaded = true;
          this.loading.set(false);
        },
        error: () => {
          this.error.set('Не вдалося завантажити завдання. Перевірте з’єднання.');
          this.loading.set(false);
        },
      });
  }

  /** Одне завдання: спершу шукаємо в списку, інакше — запит до API */
  getById(id: number): Observable<Task> {
    const cached = this.tasks().find((t) => t.id === id);
    if (cached) return of(cached);

    return this.http.get<TodoDto>(`${this.apiUrl}/${id}`).pipe(map(toTask));
  }

  create(data: NewTask): Observable<Task> {
    return this.http
      .post<TodoDto>(`${this.apiUrl}/add`, {
        todo: data.todo,
        completed: data.completed,
        userId: data.userId,
      })
      .pipe(
        // DummyJSON щоразу повертає той самий id, тому даємо власний унікальний
        map((dto): Task => ({ ...toTask(dto), ...data, id: Date.now() })),
        tap((task) => {
          this.localIds.add(task.id);
          this.tasks.update((list) => [task, ...list]);
        }),
      );
  }

  update(id: number, changes: TaskChanges): Observable<void> {
    // Локальні завдання сервер не знає — запит не надсилаємо
    const request$: Observable<unknown> = this.localIds.has(id)
      ? of(null)
      : this.http.put(`${this.apiUrl}/${id}`, {
          ...(changes.todo !== undefined && { todo: changes.todo }),
          ...(changes.completed !== undefined && { completed: changes.completed }),
        });

    return request$.pipe(
      tap(() =>
        // Новий масив і новий об'єкт — незмінне оновлення
        this.tasks.update((list) => list.map((t) => (t.id === id ? { ...t, ...changes } : t))),
      ),
      map(() => undefined),
    );
  }

  remove(id: number): Observable<void> {
    const request$: Observable<unknown> = this.localIds.has(id)
      ? of(null)
      : this.http.delete(`${this.apiUrl}/${id}`);

    return request$.pipe(
      tap(() => this.tasks.update((list) => list.filter((t) => t.id !== id))),
      map(() => undefined),
    );
  }
}
```

:::caution[DummyJSON — тестовий API]
DummyJSON відповідає на POST, PUT і DELETE так, ніби все збережено, але **насправді нічого не змінює** на сервері. Для нового завдання він щоразу повертає однаковий `id`, а запит `GET /todos/<цей id>` дасть 404. Тому ми зберігаємо зміни в сигналі `tasks` і самі генеруємо `id` для нових завдань. Після оновлення сторінки (F5) усі зміни зникнуть — для навчального проєкту це нормально.
:::

Якщо у вашій версії з практичної 8 стан завантаження зберігався в компоненті, а не в сервісі, — після цього кроку його можна прибрати з компонента: сторінки читатимуть `taskService.loading()` і `taskService.error()`.

### Крок 4. Маршрути і конфігурація

Опишіть маршрути. Зверніть увагу на порядок: `tasks/new` стоїть **вище** за `tasks/:id`, інакше рядок `new` сприймався б як `id`, а `**` — останній.

```ts title="src/app/app.routes.ts"
import { Routes } from '@angular/router';
import { TasksPage } from './pages/tasks-page/tasks-page';
import { TaskDetailsPage } from './pages/task-details-page/task-details-page';
import { TaskFormPage } from './pages/task-form-page/task-form-page';
import { AboutPage } from './pages/about-page/about-page';
import { NotFoundPage } from './pages/not-found-page/not-found-page';
import { unsavedChangesGuard } from './guards/unsaved-changes.guard';

export const routes: Routes = [
  { path: '', redirectTo: 'tasks', pathMatch: 'full' },

  { path: 'tasks', component: TasksPage, title: 'Завдання · TaskFlow' },
  {
    path: 'tasks/new',
    component: TaskFormPage,
    title: 'Нове завдання · TaskFlow',
    canDeactivate: [unsavedChangesGuard],
  },
  { path: 'tasks/:id', component: TaskDetailsPage, title: 'Завдання · TaskFlow' },
  {
    path: 'tasks/:id/edit',
    component: TaskFormPage,
    title: 'Редагування · TaskFlow',
    canDeactivate: [unsavedChangesGuard],
  },

  {
    path: 'stats',
    title: 'Статистика · TaskFlow',
    // Лінива сторінка: окремий чанк, завантажується при першому переході
    loadComponent: () => import('./pages/stats-page/stats-page').then((m) => m.StatsPage),
  },

  { path: 'about', component: AboutPage, title: 'Про TaskFlow' },

  { path: '**', component: NotFoundPage, title: 'Сторінку не знайдено · TaskFlow' },
];
```

Файлу гарду ще немає — створимо його на кроці 10. Щоб проєкт збирався вже зараз, створіть заготовку:

```ts title="src/app/guards/unsaved-changes.guard.ts"
import { CanDeactivateFn } from '@angular/router';

// Тимчасова заготовка — повну версію напишемо на кроці 10
export const unsavedChangesGuard: CanDeactivateFn<unknown> = () => true;
```

Тепер увімкніть передачу параметрів маршруту у входи компонентів. Відкрийте `app.config.ts` і змініть лише рядок з `provideRouter` (інші провайдери, які згенерував CLI, наприклад `provideBrowserGlobalErrorListeners()`, залиште як є):

```ts title="src/app/app.config.ts"
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter, withComponentInputBinding, withInMemoryScrolling } from '@angular/router';
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { routes } from './app.routes';
import { loggingInterceptor } from './interceptors/logging.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(
      routes,
      withComponentInputBinding(),
      // при переході — нагору сторінки, при «Назад» — до попередньої позиції
      withInMemoryScrolling({ scrollPositionRestoration: 'enabled' }),
    ),
    provideHttpClient(withFetch(), withInterceptors([loggingInterceptor])),
  ],
};
```

### Крок 5. Каркас застосунку і навігація

Кореневий компонент тепер — лише «рамка»: шапка і місце для сторінки. Перенесіть увесь вміст, що був у `app.html` (список, форму, пошук), — він знадобиться на кроках 6 і 9, — і замініть шаблон:

```html title="src/app/app.html"
<app-header />

<main class="container page">
  <router-outlet />
</main>
```

```ts title="src/app/app.ts"
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { Header } from './components/header/header';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, Header],
  templateUrl: './app.html',
  styleUrl: './app.scss',
})
export class App {}
```

Логіку з класу `App` (виклики сервісу, обробники подій) теж приберіть — її перебере `TasksPage`.

Додайте навігацію в шапку. За замовчуванням `routerLinkActive` вважає посилання активним, якщо поточна адреса **починається** з нього. Для «Завдань» (`/tasks`) це означало б підсвічування і на `/tasks/new` разом із «+ Нове», тому для цього пункту вмикаємо `exact: true`:

```html title="src/app/components/header/header.html"
<header class="header">
  <div class="container header__inner">
    <a routerLink="/tasks" class="header__logo">✅ TaskFlow</a>

    <nav class="header__nav" aria-label="Головне меню">
      <a routerLink="/tasks" routerLinkActive="active"
         [routerLinkActiveOptions]="{ exact: true }" ariaCurrentWhenActive="page">Завдання</a>
      <a routerLink="/tasks/new" routerLinkActive="active" ariaCurrentWhenActive="page">+ Нове</a>
      <a routerLink="/stats" routerLinkActive="active" ariaCurrentWhenActive="page">Статистика</a>
      <a routerLink="/about" routerLinkActive="active" ariaCurrentWhenActive="page">Про застосунок</a>
    </nav>
  </div>
</header>
```

:::tip[exact для «Завдань»]
Спробуйте прибрати `[routerLinkActiveOptions]` і відкрити «+ Нове» — підсвітяться обидва пункти. Ціна `exact: true`: на сторінці деталей `/tasks/5` пункт «Завдання» теж не підсвічується. Як зробити краще — самостійне завдання 3.
:::

У класі `Header` додайте `imports: [RouterLink, RouterLinkActive]` (обидві директиви — з `@angular/router`).

```scss title="src/app/components/header/header.scss (доповнення)"
.header__nav {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;

  a {
    padding: 8px 12px;
    border-radius: 8px;
    color: var(--color-muted);
    font-weight: 500;
    text-decoration: none;
    transition: background-color 0.15s, color 0.15s;

    &:hover {
      background-color: var(--color-bg);
      color: var(--color-text);
    }

    &.active {
      background-color: var(--color-primary);
      color: #fff;
    }
  }
}
```

Додайте у глобальні стилі відступ для сторінок:

```scss title="src/styles.scss (доповнення)"
.page {
  padding-block: 24px 48px;
}

.page-head {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 20px;
}

.back-link {
  display: inline-block;
  margin-bottom: 16px;
  color: var(--color-muted);
}
```

Якщо назви CSS-змінних у вашому проєкті інші (`--color-primary`, `--color-muted`, `--color-bg`), підставте свої.

Збережіть файли. Сторінка поки порожня під шапкою — компоненти сторінок містять лише текст-заготовку «tasks-page works!». Поклацайте посилання: адреса змінюється, текст заготовки змінюється, сторінка не перезавантажується. Відкрийте `/` — вас перенаправить на `/tasks`.

### Крок 6. Сторінка списку TasksPage

Перенесіть сюди те, що раніше було в `App`: пошук і список. Фільтр «усі / активні / виконані» залишається всередині `TaskList`, як було на практичній 4.

```ts title="src/app/pages/tasks-page/tasks-page.ts"
import { Component, computed, inject, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { RouterLink } from '@angular/router';
import { TaskList } from '../../components/task-list/task-list';
import { Task } from '../../models/task';
import { TaskService } from '../../services/task.service';

@Component({
  selector: 'app-tasks-page',
  imports: [FormsModule, RouterLink, TaskList],
  templateUrl: './tasks-page.html',
  styleUrl: './tasks-page.scss',
})
export class TasksPage {
  protected taskService = inject(TaskService);

  protected search = signal('');

  protected foundTasks = computed(() => {
    const query = this.search().trim().toLowerCase();
    const tasks = this.taskService.tasks();
    return query ? tasks.filter((t) => t.todo.toLowerCase().includes(query)) : tasks;
  });

  constructor() {
    // Завантаження лише при першому відкритті; далі дані беруться з сервісу
    this.taskService.load();
  }

  protected onToggle(task: Task): void {
    this.taskService.update(task.id, { completed: !task.completed }).subscribe();
  }

  protected onRemove(task: Task): void {
    if (confirm(`Видалити «${task.todo}»?`)) {
      this.taskService.remove(task.id).subscribe();
    }
  }
}
```

```html title="src/app/pages/tasks-page/tasks-page.html"
<div class="page-head">
  <h1>Мої завдання</h1>
  <a routerLink="/tasks/new" class="btn btn--primary">+ Нове завдання</a>
</div>

<input
  class="search"
  type="search"
  placeholder="Пошук завдання…"
  [(ngModel)]="search"
  aria-label="Пошук завдання"
/>

@if (taskService.loading()) {
  <p class="status">Завантаження…</p>
} @else if (taskService.error(); as error) {
  <p class="status status--error">{{ error }}</p>
} @else {
  <app-task-list [tasks]="foundTasks()" (toggle)="onToggle($event)" (remove)="onRemove($event)" />
}
```

Стилі поля пошуку перенесіть у `tasks-page.scss` з того місця, де вони були на практичній 6; для `.status--error` використайте червоний колір.

`[(ngModel)]="search"` працює із сигналом напряму: Angular сам викликає `search()` для читання і `search.set(...)` при введенні.

Відкрийте `/tasks`: список має з'явитися, як раніше. У консолі інтерцептор покаже **один** запит `GET /todos`. Перейдіть на «Про застосунок» і поверніться — нового запиту немає, бо дані вже в сервісі.

### Крок 7. Посилання з картки на сторінку деталей

У шаблоні `TaskCard` зробіть назву завдання посиланням. Використовуємо масив сегментів, щоб Angular сам побудував `/tasks/5`:

```html title="src/app/components/task-card/task-card.html (фрагмент)"
<h3 class="task-card__title">
  <a [routerLink]="['/tasks', task().id]">{{ task().todo }}</a>
</h3>
```

```ts title="src/app/components/task-card/task-card.ts (фрагмент)"
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-task-card',
  imports: [RouterLink, PriorityLabelPipe, HighlightOverdue /* ...ваші імпорти */],
  // ...
})
export class TaskCard { /* без змін */ }
```

За бажанням приберіть підкреслення посилання і додайте `:hover` з кольором `var(--color-primary)` у `task-card.scss`.

:::note[Чи порушує це «презентаційність» картки?]
Картка тепер знає адресу сторінки деталей. Це звичний компроміс: `routerLink` — декларативне посилання, а не робота з сервісами. Якщо картку треба використовувати поза маршрутизацією, адресу можна передавати через `input()`.
:::

Наведіть курсор на назву: у рядку стану браузера видно справжню адресу `/tasks/5`. Клацання коліщатком миші відкриває деталі в новій вкладці — бо `routerLink` проставив коректний `href`.

### Крок 8. Сторінка деталей TaskDetailsPage

Параметр `:id` потрапляє у вхід `id` завдяки `withComponentInputBinding()`. Параметри маршруту — завжди **рядки**, тому перетворюємо на число через `numberAttribute`.

Окремо обробляємо три стани: завантаження, помилка (наприклад, `/tasks/99999` — сервер поверне 404) і готові дані.

```ts title="src/app/pages/task-details-page/task-details-page.ts"
import { Component, computed, inject, input, numberAttribute } from '@angular/core';
import { DatePipe } from '@angular/common';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { Router, RouterLink } from '@angular/router';
import { catchError, map, of, startWith, switchMap } from 'rxjs';
import { Task } from '../../models/task';
import { TaskService } from '../../services/task.service';
import { PriorityLabelPipe } from '../../pipes/priority-label-pipe';

type DetailsState =
  | { status: 'loading' }
  | { status: 'error' }
  | { status: 'ready'; task: Task };

@Component({
  selector: 'app-task-details-page',
  imports: [RouterLink, DatePipe, PriorityLabelPipe],
  templateUrl: './task-details-page.html',
  styleUrl: './task-details-page.scss',
})
export class TaskDetailsPage {
  private taskService = inject(TaskService);
  private router = inject(Router);

  /** :id з адреси /tasks/:id */
  readonly id = input.required({ transform: numberAttribute });

  // Компонент НЕ перестворюється при переході /tasks/1 → /tasks/2,
  // тому реагуємо на кожну зміну id; switchMap скасує застарілий запит
  private state = toSignal(
    toObservable(this.id).pipe(
      switchMap((id) =>
        this.taskService.getById(id).pipe(
          map((task): DetailsState => ({ status: 'ready', task })),
          catchError(() => of<DetailsState>({ status: 'error' })),
          startWith<DetailsState>({ status: 'loading' }),
        ),
      ),
    ),
    { initialValue: { status: 'loading' } as DetailsState },
  );

  protected loading = computed(() => this.state().status === 'loading');
  protected task = computed(() => {
    const s = this.state();
    return s.status === 'ready' ? s.task : null;
  });

  protected remove(task: Task): void {
    if (!confirm(`Видалити «${task.todo}»?`)) return;

    this.taskService.remove(task.id).subscribe(() => {
      // Програмна навігація: після видалення сторінки деталей уже не існує
      this.router.navigate(['/tasks']);
    });
  }
}
```

```html title="src/app/pages/task-details-page/task-details-page.html"
<a routerLink="/tasks" class="back-link">← До списку</a>

@if (loading()) {
  <p>Завантаження…</p>
} @else if (task(); as task) {
  <article class="details" [class.details--done]="task.completed">
    <p class="details__id">Завдання #{{ task.id }}</p>
    <h1 class="details__title">{{ task.todo }}</h1>

    <dl class="details__props">
      <dt>Статус</dt>
      <dd>{{ task.completed ? 'Виконано' : 'Активне' }}</dd>

      <dt>Пріоритет</dt>
      <dd>{{ task.priority | priorityLabel }}</dd>

      <dt>Дедлайн</dt>
      <dd>{{ task.dueDate ? (task.dueDate | date: 'd MMMM y') : 'не задано' }}</dd>

      <dt>Користувач</dt>
      <dd>#{{ task.userId }}</dd>
    </dl>

    <div class="details__actions">
      <a [routerLink]="['/tasks', task.id, 'edit']" class="btn btn--primary">Редагувати</a>
      <button type="button" class="btn btn--secondary" (click)="remove(task)">Видалити</button>
    </div>
  </article>
} @else {
  <section class="details details--missing">
    <h1>Завдання не знайдено</h1>
    <p>Можливо, його видалили або адреса неправильна.</p>
    <a routerLink="/tasks">Повернутися до списку</a>
  </section>
}
```

```scss title="src/app/pages/task-details-page/task-details-page.scss"
.details {
  max-width: 640px;
  padding: 24px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius, 12px);

  &--done .details__title {
    color: var(--color-muted);
    text-decoration: line-through;
  }
}

.details__props {
  display: grid;
  grid-template-columns: max-content 1fr;
  gap: 8px 24px;

  dd {
    margin: 0;
    font-weight: 500;
  }
}

.details__actions {
  display: flex;
  gap: 8px;
}
```

Назва пайпа в шаблоні (`priorityLabel`) і шлях до файлу пайпа мають збігатися з вашими з практичної 4; для українських назв місяців у пайпі `date` має бути зареєстрована локаль `uk` (якщо ви робили це на практичній 4) — інакше назви будуть англійською, це не помилка.

Перевірте:

1. Клацніть на назву завдання у списку — відкриється сторінка деталей. Запиту до API немає: завдання взяли з сигналу `tasks`.
2. Введіть вручну адресу `/tasks/150` і натисніть Enter — сторінка перезавантажиться, список ще не завантажений, тому в консолі буде запит `GET /todos/150`.
3. Відкрийте `/tasks/99999` — DummyJSON поверне 404, і ви побачите «Завдання не знайдено».
4. Відкрийте `/tasks/abc` — `numberAttribute` перетворить рядок на `NaN`, запит теж завершиться помилкою. Подумайте, як краще обробляти такі адреси (контрольне питання 6).

:::caution[Чому не можна завантажити завдання один раз]
Якби ми написали `ngOnInit() { this.taskService.getById(this.id()).subscribe(...) }`, сторінка працювала б лише до першого переходу між двома завданнями без виходу зі сторінки (наприклад, посиланням «Наступне завдання» — самостійне завдання 4). Router повторно використовує той самий екземпляр компонента і лише оновлює `id`, тож дані залишилися б старими.
:::

### Крок 9. Сторінка форми TaskFormPage

Одна сторінка обслуговує два маршрути: `/tasks/new` (параметра `id` немає — створення) і `/tasks/:id/edit` (редагування). Перенесіть сюди реактивну форму з практичної 6 — нижче наведено повний код для звірки.

Якщо ваш валідатор «дата не в минулому» називається або лежить інакше, підставте свій імпорт. Нагадування, як він виглядає:

```ts title="src/app/validators/not-in-past.ts"
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function notInPast(control: AbstractControl<string>): ValidationErrors | null {
  if (!control.value) return null; // поле необов'язкове

  const today = new Date();
  today.setHours(0, 0, 0, 0);
  return new Date(control.value) < today ? { inPast: true } : null;
}
```

```ts title="src/app/pages/task-form-page/task-form-page.ts"
import { Component, computed, inject, input, signal } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { takeUntilDestroyed, toObservable } from '@angular/core/rxjs-interop';
import { Router, RouterLink } from '@angular/router';
import { filter, switchMap } from 'rxjs';
import { Priority } from '../../models/task';
import { TaskService } from '../../services/task.service';
import { notInPast } from '../../validators/not-in-past';
import { HasUnsavedChanges } from '../../guards/unsaved-changes.guard';

@Component({
  selector: 'app-task-form-page',
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './task-form-page.html',
  styleUrl: './task-form-page.scss',
})
export class TaskFormPage implements HasUnsavedChanges {
  private fb = inject(NonNullableFormBuilder);
  private taskService = inject(TaskService);
  private router = inject(Router);

  /** :id є лише на маршруті /tasks/:id/edit; на /tasks/new — undefined */
  readonly id = input<string>();

  protected taskId = computed(() => {
    const raw = this.id();
    return raw === undefined ? null : Number(raw);
  });
  protected isEdit = computed(() => this.taskId() !== null);

  protected saving = signal(false);
  protected saveError = signal<string | null>(null);
  private saved = false;

  protected readonly priorities: { value: Priority; label: string }[] = [
    { value: 'low', label: 'Низький' },
    { value: 'medium', label: 'Середній' },
    { value: 'high', label: 'Високий' },
  ];

  protected form = this.fb.group({
    todo: ['', [Validators.required, Validators.minLength(3)]],
    priority: ['medium' as Priority],
    dueDate: ['', notInPast],
  });

  constructor() {
    // У режимі редагування заповнюємо форму даними завдання
    toObservable(this.taskId)
      .pipe(
        filter((id): id is number => id !== null),
        switchMap((id) => this.taskService.getById(id)),
        takeUntilDestroyed(),
      )
      .subscribe((task) => {
        // reset, а не patchValue: форма стає «чистою» (pristine),
        // і гард не вважатиме завантажені дані незбереженими змінами
        this.form.reset({
          todo: task.todo,
          priority: task.priority,
          dueDate: task.dueDate ?? '',
        });
      });
  }

  hasUnsavedChanges(): boolean {
    return this.form.dirty && !this.saved;
  }

  protected save(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    const value = this.form.getRawValue();
    const data = {
      todo: value.todo.trim(),
      priority: value.priority,
      dueDate: value.dueDate || null,
    };

    const done = {
      next: () => {
        this.saved = true; // інакше гард спитає про незбережені зміни
        this.router.navigate(['/tasks']);
      },
      error: () => {
        this.saving.set(false);
        this.saveError.set('Не вдалося зберегти. Спробуйте ще раз.');
      },
    };

    this.saving.set(true);
    this.saveError.set(null);

    const id = this.taskId();
    if (id === null) {
      this.taskService.create({ ...data, completed: false, userId: 1 }).subscribe(done);
    } else {
      this.taskService.update(id, data).subscribe(done);
    }
  }
}
```

```html title="src/app/pages/task-form-page/task-form-page.html"
<a [routerLink]="isEdit() ? ['/tasks', taskId()] : ['/tasks']" class="back-link">← Назад</a>

<h1>{{ isEdit() ? 'Редагування завдання' : 'Нове завдання' }}</h1>

<form class="task-form" [formGroup]="form" (ngSubmit)="save()" novalidate>
  <label class="task-form__field">
    <span>Що потрібно зробити *</span>
    <input type="text" formControlName="todo" placeholder="Наприклад, підготувати звіт" />
    @if (form.controls.todo.touched && form.controls.todo.errors; as errors) {
      @if (errors['required']) {
        <small class="task-form__error">Введіть назву завдання</small>
      } @else if (errors['minlength']) {
        <small class="task-form__error">
          Щонайменше {{ errors['minlength'].requiredLength }} символи
        </small>
      }
    }
  </label>

  <label class="task-form__field">
    <span>Пріоритет</span>
    <select formControlName="priority">
      @for (p of priorities; track p.value) {
        <option [value]="p.value">{{ p.label }}</option>
      }
    </select>
  </label>

  <label class="task-form__field">
    <span>Дедлайн</span>
    <input type="date" formControlName="dueDate" />
    @if (form.controls.dueDate.touched && form.controls.dueDate.hasError('inPast')) {
      <small class="task-form__error">Дата не може бути в минулому</small>
    }
  </label>

  @if (saveError(); as error) {
    <p class="task-form__error">{{ error }}</p>
  }

  <div class="task-form__actions">
    <button type="submit" class="btn btn--primary" [disabled]="saving()">
      {{ saving() ? 'Збереження…' : 'Зберегти' }}
    </button>
    <a routerLink="/tasks" class="btn btn--secondary">Скасувати</a>
  </div>
</form>
```

```scss title="src/app/pages/task-form-page/task-form-page.scss"
.task-form {
  display: grid;
  gap: 16px;
  max-width: 520px;
}

.task-form__field {
  display: grid;
  gap: 6px;

  input.ng-invalid.ng-touched {
    border-color: var(--color-danger, #dc2626);
  }
}

.task-form__error {
  color: var(--color-danger, #dc2626);
  font-size: 0.85rem;
}

.task-form__actions {
  display: flex;
  gap: 8px;
}
```

Стилі полів `input` і `select` залиште з практичної 6.

Тепер стару форму з практичної 6 (якщо вона була окремим компонентом у `components/`) можна видалити — вона більше ніде не використовується. Або залиште її для порівняння, але не підключайте в шаблонах.

Перевірте обидва режими:

1. «+ Нове» → заповніть форму → «Зберегти». Вас поверне на `/tasks`, нове завдання — першим у списку. Відкрийте його деталі: `id` має вигляд великого числа (`Date.now()`).
2. На сторінці деталей будь-якого завдання → «Редагувати». Адреса `/tasks/3/edit`, форма заповнена даними завдання. Змініть пріоритет і збережіть — у списку і в деталях видно новий пріоритет.

### Крок 10. Гард canDeactivate

Користувач заповнив половину форми і випадково клацнув «Статистика» — усе введене зникне. Замініть заготовку гарду повною версією:

```ts title="src/app/guards/unsaved-changes.guard.ts"
import { CanDeactivateFn } from '@angular/router';

/** Контракт для сторінок, які можуть мати незбережені зміни */
export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (
  component,
  currentRoute,
  currentState,
  nextState,
) => {
  if (!component.hasUnsavedChanges()) {
    return true;
  }

  console.log(`[guard] спроба піти з ${currentState.url} на ${nextState.url}`);
  return confirm('У формі є незбережені зміни. Залишити сторінку без збереження?');
};
```

Як це працює:

- Router викликає гард **перед** тим, як залишити маршрут, і передає першим аргументом екземпляр компонента сторінки — тому гард може запитати в нього `hasUnsavedChanges()`;
- тип `CanDeactivateFn<HasUnsavedChanges>` гарантує, що гард можна повісити лише на маршрут, компонент якого реалізує інтерфейс, — у `TaskFormPage` ми вже написали `implements HasUnsavedChanges`;
- `confirm` повертає `true` («OK» — перехід дозволено) або `false` («Скасувати» — користувач залишається на формі);
- після успішного збереження `saved = true`, тому гард не заважає програмній навігації на `/tasks`.

Гард уже підключений до маршрутів `tasks/new` і `tasks/:id/edit` (крок 4). Перевірте сценарії:

| Дія | Очікуваний результат |
|---|---|
| Відкрити «+ Нове» і одразу перейти на «Статистика» | Переходить без питань — форма «чиста» |
| Ввести текст у поле і клацнути «Статистика» | Діалог підтвердження; «Скасувати» — залишаємося, текст на місці |
| Те саме, але натиснути «OK» | Перехід на `/stats`, введене втрачено |
| Ввести текст і натиснути кнопку браузера «Назад» | Теж діалог — гард спрацьовує на будь-яку навігацію Router |
| Заповнити форму правильно і «Зберегти» | Без діалогу — перехід на `/tasks` |
| Відкрити редагування і нічого не змінювати | Без діалогу — форма після `reset` «чиста» |
| Ввести текст і натиснути F5 | Діалогу гарду **немає** — це не навігація Router (самостійне завдання 5) |

### Крок 11. Сторінки «Про застосунок» і 404

```html title="src/app/pages/about-page/about-page.html"
<h1>Про TaskFlow</h1>

<p>
  TaskFlow — навчальний трекер завдань, який ми будуємо на практичних модуля «Angular».
  Дані завантажуються з тестового API <a href="https://dummyjson.com/docs/todos" target="_blank" rel="noopener">DummyJSON</a>,
  а пріоритет і дедлайн зберігаються локально.
</p>

<h2>Що вже вміє застосунок</h2>
<ul>
  <li>список завдань з фільтром і пошуком;</li>
  <li>створення, редагування і видалення завдань із валідацією форми;</li>
  <li>сторінка деталей і статистика;</li>
  <li>попередження про незбережені зміни.</li>
</ul>

<p>Автор: <strong>ваше прізвище та ім'я</strong>, група ____.</p>
```

Тут звичайний `href` доречний: це **зовнішнє** посилання, яке має відкрити інший сайт.

```html title="src/app/pages/not-found-page/not-found-page.html"
<section class="not-found">
  <p class="not-found__code">404</p>
  <h1>Сторінку не знайдено</h1>
  <p>Схоже, такої адреси в TaskFlow немає.</p>
  <a routerLink="/tasks" class="btn btn--primary">До списку завдань</a>
</section>
```

У класі `NotFoundPage` додайте `imports: [RouterLink]` — інакше посилання не працюватиме.

Оформлення сторінки 404 (центрування, великий код «404») зробіть на свій смак у `not-found-page.scss`.

Відкрийте `/abracadabra` і `/tasks/5/something` — обидві адреси не відповідають жодному маршруту, тому спрацює `**`. А `/tasks/99999` — це **правильна** адреса маршруту `tasks/:id`, тому 404 від сервера обробляє сама сторінка деталей (крок 8).

### Крок 12. Лінива сторінка статистики

Сторінка статистики потрібна не кожному користувачеві, тому вона завантажується ліниво — маршрут ми вже описали через `loadComponent`. Головне правило: **ніде** в застосунку не повинно бути статичного `import { StatsPage } ...`, інакше збирач покладе її в початковий бандл.

```ts title="src/app/pages/stats-page/stats-page.ts"
import { Component, computed, inject } from '@angular/core';
import { DecimalPipe } from '@angular/common';
import { Priority } from '../../models/task';
import { TaskService } from '../../services/task.service';

@Component({
  selector: 'app-stats-page',
  imports: [DecimalPipe],
  templateUrl: './stats-page.html',
  styleUrl: './stats-page.scss',
})
export class StatsPage {
  protected taskService = inject(TaskService);

  protected total = computed(() => this.taskService.tasks().length);
  protected done = computed(() => this.taskService.tasks().filter((t) => t.completed).length);
  protected active = computed(() => this.total() - this.done());
  protected percent = computed(() => (this.total() ? (this.done() / this.total()) * 100 : 0));

  protected byPriority = computed(() => {
    const counts: Record<Priority, number> = { high: 0, medium: 0, low: 0 };
    for (const task of this.taskService.tasks()) counts[task.priority]++;
    return [
      { label: 'Високий', count: counts.high, modifier: 'high' },
      { label: 'Середній', count: counts.medium, modifier: 'medium' },
      { label: 'Низький', count: counts.low, modifier: 'low' },
    ];
  });

  constructor() {
    // Якщо користувач відкрив /stats напряму, список ще не завантажено
    this.taskService.load();
    console.log('[stats] StatsPage створено — чанк завантажено');
  }
}
```

```html title="src/app/pages/stats-page/stats-page.html"
<h1>Статистика</h1>

@if (taskService.loading()) {
  <p>Завантаження…</p>
} @else {
  <div class="stats">
    <div class="stats__tile"><span>{{ total() }}</span>усього</div>
    <div class="stats__tile"><span>{{ active() }}</span>активних</div>
    <div class="stats__tile"><span>{{ done() }}</span>виконано</div>
  </div>

  <h2>Виконано {{ percent() | number: '1.0-0' }}%</h2>
  <div class="progress" role="progressbar" [attr.aria-valuenow]="percent()" aria-valuemin="0" aria-valuemax="100">
    <div class="progress__bar" [style.width.%]="percent()"></div>
  </div>

  <h2>За пріоритетом</h2>
  <ul class="priorities">
    @for (item of byPriority(); track item.modifier) {
      <li [class]="'priorities__item priorities__item--' + item.modifier">
        {{ item.label }}: <strong>{{ item.count }}</strong>
      </li>
    }
  </ul>
}
```

```scss title="src/app/pages/stats-page/stats-page.scss"
.stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 16px;
  margin: 16px 0 32px;
}

.stats__tile {
  padding: 20px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius, 12px);

  span {
    display: block;
    font-size: 2rem;
    font-weight: 700;
  }
}

.progress {
  height: 12px;
  overflow: hidden;
  background-color: var(--color-border);
  border-radius: 999px;
}

.progress__bar {
  height: 100%;
  background-color: var(--color-success, #16a34a);
  transition: width 0.3s;
}

.priorities {
  display: flex;
  gap: 8px;
  padding: 0;
  list-style: none;
}

.priorities__item {
  padding: 6px 12px;
  border-radius: 999px;

  &--high { background-color: #fee2e2; }
  &--medium { background-color: #fef3c7; }
  &--low { background-color: #dcfce7; }
}
```

**Перевірка в браузері.** Відкрийте DevTools → вкладка **Network**, фільтр **JS**. Перезавантажте сторінку на `/tasks` — запам'ятайте список файлів. Тепер клацніть «Статистика»: у списку з'явиться **новий** файл `chunk-....js` (у режимі `ng serve` назва може містити `stats-page`), а в консолі — `[stats] StatsPage створено`. Поверніться на список і знову відкрийте статистику — файл повторно не завантажується, браузер уже має модуль.

**Перевірка збіркою.** Зупиніть сервер (`Ctrl+C`) або відкрийте другий термінал:

```bash
ng build
```

```text
Initial chunk files   | Names         |  Raw size | Estimated transfer size
main-XXXXXXXX.js      | main          | 2XX.XX kB |                 XX.XX kB
styles-XXXXXXXX.css   | styles        |   X.XX kB |                  X.XX kB

Lazy chunk files      | Names         |  Raw size | Estimated transfer size
chunk-XXXXXXXX.js     | stats-page    |   X.XX kB |                  X.XX kB
```

Сторінка `stats-page` має бути в розділі **Lazy chunk files**. Розміри у вас будуть інші.

:::tip[Експеримент]
Тимчасово додайте в `app.routes.ts` рядок `import { StatsPage } from './pages/stats-page/stats-page';` і замініть `loadComponent` на `component: StatsPage`. Виконайте `ng build` — розділ «Lazy chunk files» зникне, а `main` збільшиться. Поверніть ліниве завантаження.
:::

### Крок 13. Підсумкова перевірка

Пройдіть усі сценарії і переконайтеся, що в консолі немає помилок:

| Адреса / дія | Очікуваний результат |
|---|---|
| `/` | Перенаправлення на `/tasks`, вкладка «Завдання · TaskFlow» |
| `/tasks` | Список, пошук, фільтр; пункт меню «Завдання» підсвічений |
| Клік на назву завдання | `/tasks/:id`, деталі, «← До списку» працює |
| «Редагувати» → зміни → «Зберегти» | Зміни видно у списку і деталях |
| «+ Нове» → «Зберегти» | Нове завдання на початку списку |
| Незбережені зміни + клік у меню | Діалог гарду |
| «Видалити» на сторінці деталей | Перехід на `/tasks`, завдання зникло |
| `/stats` | Окремий чанк у Network, правильні числа |
| `/about` | Сторінка «Про TaskFlow» |
| `/abracadabra` | Сторінка 404 |
| `/tasks/99999` | «Завдання не знайдено» на сторінці деталей |
| Кнопки браузера «Назад» / «Вперед» | Переходи між відвіданими сторінками без перезавантаження |
| F5 на `/tasks/3` | Сторінка деталей відкривається (`ng serve` віддає `index.html` для будь-якої адреси) |

Відкрийте **Angular DevTools** → вкладка **Components**: у дереві видно `App` → `Header`, `RouterOutlet` і поруч компонент поточної сторінки. Переходьте між сторінками і спостерігайте, як компонент сторінки змінюється, а `Header` залишається тим самим.

### Крок 14. Коміт результату

```bash
git add .
git commit -m "P10: routing, details/form pages, lazy stats, canDeactivate guard"
```

**Результат роботи:** TaskFlow — багатосторінковий SPA з навігацією в шапці, сторінками списку, деталей, створення й редагування завдання, лінивою сторінкою статистики, сторінкою «Про застосунок» і 404. Форма захищена від випадкової втрати даних гардом. Нові файли — шість компонентів у `pages/` і гард у `guards/`; змінено `app.routes.ts`, `app.config.ts`, `app.html`, `Header`, `TaskCard` і `TaskService`.

## Завдання для самостійного виконання

1. ★ Додайте в шапку лічильник активних завдань біля пункту «Завдання» (наприклад, «Завдання 12»). Підказка: `computed` у `Header` на основі `TaskService.tasks()`.
2. ★ Задайте заголовок вкладки на сторінці деталей з назвою завдання: інжектуйте сервіс `Title` з `@angular/platform-browser` і викликайте `title.setTitle(...)`, коли дані завантажилися. Або (★★) напишіть для цього `ResolveFn<string>` і передайте його у властивість маршруту `title`.
3. ★★ Зробіть так, щоб пункт «Завдання» в меню підсвічувався на `/tasks` і `/tasks/:id`, але **не** на `/tasks/new`. Підказка: замість `exact: true` використайте об'єкт `IsActiveMatchOptions` або окреме посилання на `/tasks/new` винесіть з меню у вигляді кнопки.
4. ★★ На сторінці деталей додайте посилання «← Попереднє» і «Наступне →» між завданнями списку. Переконайтеся, що при переході між ними дані змінюються (компонент не перестворюється — допомагає `toObservable(this.id)`).
5. ★★ Допишіть до `TaskFormPage` попередження і при закритті вкладки або F5, якщо є незбережені зміни: слухайте подію `window:beforeunload` через властивість `host` у декораторі `@Component` і викликайте `event.preventDefault()`.
6. ★★★ Перенесіть фільтр «усі / активні / виконані» в параметр запиту: `/tasks?filter=active`. Кнопки фільтра — посилання `routerLink="/tasks" [queryParams]="{ filter: 'active' }"`, а `TasksPage` отримує `filter = input<string>()` і передає його в `TaskList`. Пам'ятайте: без параметра вхід буде `undefined`, тож значення за замовчуванням обчисліть через `computed`. Перевага: відфільтрований список можна надіслати посиланням.
7. ★★★ Увімкніть попереднє завантаження `withPreloading(PreloadAllModules)` в `app.config.ts`. Подивіться у Network, коли тепер завантажується чанк статистики.

## Контрольні питання

1. Навіщо в `app.html` залишилися лише `<app-header />` і `<router-outlet />`? Де Angular розміщує компонент сторінки?
2. Чому маршрут `tasks/new` має стояти вище за `tasks/:id`? Що станеться, якщо поміняти їх місцями?
3. Для чого в маршруті `''` потрібно `pathMatch: 'full'`?
4. Чому список завдань ми перенесли в `TaskService`? Що відбувається з компонентами сторінок і з сервісом при переходах?
5. Що робить `withComponentInputBinding()`? Чому для `id` використано `transform: numberAttribute`?
6. Що станеться при відкритті `/tasks/abc`? Як можна було б обробити таку адресу краще?
7. Чому на сторінці деталей ми використали `toObservable(this.id)` і `switchMap`, а не одноразовий запит у конструкторі?
8. Чим `[routerLink]="['/tasks', id]"` кращий за `href="/tasks/{{ id }}"`?
9. Як перевірити, що сторінка статистики справді завантажується ліниво? Що зламає ліниве завантаження?
10. Як працює гард `unsavedChangesGuard`? Звідки він бере екземпляр компонента? Чому після збереження діалог не з'являється?
11. Чому у формі редагування використано `form.reset(...)`, а не `patchValue(...)`?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–14 і переконайтеся, що `ng build` проходить без помилок, а сторінка `stats-page` є в розділі «Lazy chunk files».
2. Виконайте самостійні завдання 1 і 2 та щонайменше одне завдання ★★.
3. Підготуйтеся до лекції 11: подумайте і запишіть (3–5 речень), у який момент створюється і знищується компонент `TaskDetailsPage`, коли користувач переходить `/tasks` → `/tasks/1` → `/tasks/2` → `/about`. Які з цих переходів створюють новий екземпляр компонента?

## Що здати

- Посилання на GitHub-репозиторій `taskflow` (або архів без `node_modules`) з комітом цієї роботи.
- Скриншоти: сторінка деталей завдання, форма редагування з діалогом гарду, сторінка 404.
- Скриншот вкладки **Network** з лінивим чанком статистики або фрагмент виводу `ng build` з розділом «Lazy chunk files».
- Відповіді на контрольні питання.
