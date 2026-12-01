---
title: "Сервіси та залежності, HttpClient"
description: "Що таке сервіси і впровадження залежностей (DI) в Angular: @Injectable, inject(), ієрархія інжекторів і провайдери, стан на сигналах у сервісі. Основи RxJS, HTTP-запити через HttpClient, обробка помилок, функціональні інтерцептори та поєднання Observable із сигналами (toSignal, takeUntilDestroyed)."
type: lecture
pair: 7
topic: 104
---

## Мета заняття

- Зрозуміти, навіщо виносити логіку і дані з компонентів у **сервіси** (services).
- Засвоїти принцип **впровадження залежностей** (Dependency Injection, DI) і роботу функції `inject()`.
- Розуміти ієрархію інжекторів, знати, що означає `providedIn: 'root'`, і вміти реєструвати провайдери різних видів.
- Навчитися зберігати спільний стан у сервісі на сигналах.
- Отримати мінімально потрібні знання RxJS: `Observable`, підписка, оператори.
- Виконувати HTTP-запити через `HttpClient`, типізувати відповіді, обробляти помилки.
- Писати функціональні інтерцептори і поєднувати Observable із сигналами (`toSignal`, `takeUntilDestroyed`).

## План лекції

1. Навіщо потрібні сервіси.
2. Створення сервісу. `@Injectable` і `providedIn: 'root'`.
3. Впровадження залежностей. Функція `inject()`.
4. Інжектори та їхня ієрархія.
5. Провайдери: `useClass`, `useValue`, `useFactory`, `InjectionToken`.
6. Стан застосунку в сервісі на сигналах.
7. RxJS-мінімум: Observable і оператори.
8. `HttpClient`: запити, параметри, обробка помилок.
9. Функціональні інтерцептори.
10. Observable і сигнали разом.

Приклад для лекції — блог-платформа, що отримує пости з DummyJSON (`https://dummyjson.com/posts`).

## 1. Навіщо потрібні сервіси

На практичній 6 масив завдань TaskFlow жив у компоненті `TaskList`. Поки компонент один, це зручно. Але уявімо, що:

- шапці потрібна кількість активних завдань;
- сторінці статистики потрібен увесь список;
- дані треба завантажувати із сервера, а не з файлу.

Якщо залишити все в компоненті, доведеться передавати дані через `input()`/`output()` кількома рівнями (той самий prop drilling, що й у React), а код HTTP-запитів буде дублюватися в кожному компоненті, якому потрібні дані.

Angular розв'язує це **сервісами**. Сервіс — це звичайний клас TypeScript з певною відповідальністю, екземпляр якого Angular створює і передає (впроваджує) компонентам, яким він потрібен.

| Відповідальність | Де має бути |
|---|---|
| Відображення даних, реакція на дії користувача | Компонент |
| Отримання і збереження даних (HTTP, `localStorage`) | Сервіс |
| Спільний стан для кількох компонентів | Сервіс |
| Бізнес-логіка, обчислення, перевірки | Сервіс або чиста функція |
| Логування, повідомлення, налаштування | Сервіс |

:::tip[Правило]
Компонент має бути «тонким»: показувати дані й передавати дії користувача сервісу. Усе, що не стосується конкретного шаблону, — кандидат на винесення в сервіс.
:::

## 2. Створення сервісу. @Injectable і providedIn: 'root'

Сервіс генерують командою CLI:

```bash
ng generate service services/post-service
```

CLI створить файл `src/app/services/post-service.ts` (і `post-service.spec.ts` для тестів):

```ts title="src/app/services/post-service.ts"
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class PostService {}
```

:::note[Назви файлів у сучасному Angular]
Починаючи з Angular 20, CLI не додає суфіксів `.service`, `.component` до назв файлів і класів: `ng g service post` створить файл `post.ts` з класом `Post`. Щоб не переплутати сервіс з інтерфейсом моделі `Post`, рекомендовано явно вказувати слово в назві: `post-service` → `PostService`. У старих проєктах ви побачите `post.service.ts` — це той самий сервіс.
:::

### Що означає @Injectable

Декоратор **`@Injectable()`** позначає клас як такий, що бере участь у системі DI: його можна впроваджувати, і він сам може отримувати залежності.

**`providedIn: 'root'`** означає: «зареєструй цей сервіс у кореневому інжекторі застосунку». Наслідки:

- у всьому застосунку існує **один екземпляр** сервісу (singleton) — усі компоненти бачать ті самі дані;
- екземпляр створюється **ліниво** — при першому запиті;
- сервіс **tree-shakable**: якщо його ніхто не використовує, збирач викине його з бандла.

Це варіант за замовчуванням, і в більшості випадків інший не потрібен.

## 3. Впровадження залежностей. Функція inject()

### Ідея DI

Без DI компонент сам створював би все, що йому потрібно:

```ts
export class PostList {
  private service = new PostService(new HttpClient(/* а що сюди? */));
}
```

Проблеми: компонент має знати, як створювати сервіс і всі його залежності; кожен компонент отримує **свій** екземпляр (стан не спільний); у тестах неможливо підмінити сервіс на «фейковий».

**Впровадження залежностей** перевертає відповідальність: компонент лише **оголошує**, що йому потрібно, а Angular (точніше, **інжектор**) знаходить або створює екземпляр і передає його.

```text
Компонент: «Мені потрібен PostService»
     │
     ▼
Інжектор: є екземпляр? ── так ──► віддає наявний
     │ ні
     ▼
створює PostService (а йому потрібен HttpClient → теж знаходить) ──► віддає
```

### Функція inject()

У сучасному Angular залежність отримують функцією **`inject()`**:

```ts title="src/app/components/post-list/post-list.ts"
import { Component, inject } from '@angular/core';
import { PostService } from '../../services/post-service';

@Component({
  selector: 'app-post-list',
  templateUrl: './post-list.html',
})
export class PostList {
  private readonly postService = inject(PostService);
}
```

Старіший спосіб — через параметри конструктора. Він працює і трапляється в багатьох проєктах:

```ts
export class PostList {
  constructor(private readonly postService: PostService) {}
}
```

| | `inject()` | Конструктор |
|---|---|---|
| Синтаксис | Поле класу | Параметр конструктора |
| Працює у функціях (гарди, інтерцептори, валідатори) | Так | Ні — там немає класу |
| Успадкування | Не треба передавати залежності в `super()` | Треба |
| Рекомендація документації | Рекомендовано | Допустимо |

### Контекст впровадження

`inject()` можна викликати лише в **контексті впровадження** (injection context) — коли Angular саме створює об'єкт:

- в ініціалізаторах полів класу (як вище);
- у конструкторі компонента, директиви, пайпа чи сервісу;
- у фабриках провайдерів, функціональних гардах і інтерцепторах.

```ts
export class PostList {
  private readonly postService = inject(PostService); // ✅

  onClick() {
    const service = inject(PostService); // ❌ NG0203: inject() must be called from an injection context
  }
}
```

## 4. Інжектори та їхня ієрархія

**Інжектор** (injector) — об'єкт, що зберігає реєстр «токен → як створити значення» і вже створені екземпляри. В Angular інжектори утворюють дерево:

```text
NullInjector                ← кінець пошуку: помилка «No provider for ...»
   ▲
Platform injector
   ▲
Root injector (environment) ← providedIn: 'root', providers з app.config.ts
   ▲
Element injectors           ← providers: [...] у @Component, для кожного екземпляра
   (AppComponent → PostList → PostCard …)
```

Коли компонент просить залежність, Angular шукає її **знизу вгору**: спочатку в інжекторі самого компонента, потім у батьківських, потім у кореневому. Якщо провайдер не знайдено ніде — помилка `NullInjectorError: No provider for X`.

### Провайдер на рівні компонента

Іноді потрібен **окремий екземпляр** сервісу для кожного компонента — наприклад, стан редактора поста, у якого кілька відкритих вкладок:

```ts
@Component({
  selector: 'app-post-editor',
  providers: [EditorState], // кожен <app-post-editor> отримає власний EditorState
  templateUrl: './post-editor.html',
})
export class PostEditor {
  private readonly state = inject(EditorState);
}
```

Такий екземпляр бачать сам компонент і всі його дочірні компоненти, а знищується він разом із компонентом.

### Модифікатори пошуку

```ts
inject(Logger, { optional: true }); // null, якщо провайдера немає (замість помилки)
inject(EditorState, { self: true }); // шукати лише у власному інжекторі
inject(EditorState, { skipSelf: true }); // почати пошук з батька
```

:::note[Історично: NgModule]
До standalone-компонентів провайдери реєстрували в масиві `providers` класу з декоратором `@NgModule`, а сервіси, оголошені в лінивих модулях, жили в окремих інжекторах модулів. У нових проєктах модулів немає: глобальні залежності — `providedIn: 'root'` або `app.config.ts`, локальні — `providers` компонента чи маршруту.
:::

## 5. Провайдери: useClass, useValue, useFactory, InjectionToken

### Де реєструють глобальні провайдери

У standalone-застосунку глобальна конфігурація лежить у `app.config.ts`:

```ts title="src/app/app.config.ts"
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    // тут з'являться provideHttpClient(...) і наші провайдери
  ],
};
```

Функції `provideXxx()` — це готові набори провайдерів від Angular (маршрутизатор, HTTP, анімації).

### Види провайдерів

Провайдер — це інструкція «для цього **токена** створи значення ось так»:

```ts
providers: [
  // 1. Скорочення: токен = клас, значення = new PostService()
  PostService,

  // 2. useClass — підставити інший клас за тим самим токеном
  { provide: PostService, useClass: MockPostService },

  // 3. useValue — готове значення
  { provide: API_URL, useValue: 'https://dummyjson.com' },

  // 4. useFactory — значення обчислює функція (в ній теж можна inject())
  {
    provide: Logger,
    useFactory: () => (isDevMode() ? new ConsoleLogger() : new SilentLogger()),
  },

  // 5. useExisting — псевдонім для вже зареєстрованого токена
  { provide: AbstractLogger, useExisting: ConsoleLogger },
];
```

`useClass` — основа тестування: у тестах ми підставимо замість справжнього сервісу з HTTP фейковий, а компонент цього не помітить (лекція 13).

### InjectionToken: залежність, що не є класом

Що робити, коли треба впровадити рядок, число чи об'єкт налаштувань? Тип `string` не може бути токеном — таких рядків тисячі. Для цього створюють **`InjectionToken`**:

```ts title="src/app/tokens.ts"
import { InjectionToken } from '@angular/core';

export const API_URL = new InjectionToken<string>('API_URL', {
  providedIn: 'root',
  factory: () => 'https://dummyjson.com', // значення за замовчуванням
});
```

```ts
export class PostService {
  private readonly baseUrl = inject(API_URL); // тип string виводиться автоматично
}
```

Тепер адресу API можна змінити для тестів або іншого середовища одним провайдером `{ provide: API_URL, useValue: 'http://localhost:3000' }`, не чіпаючи код сервісу.

## 6. Стан застосунку в сервісі на сигналах

Сервіс із `providedIn: 'root'` — одиночка, тому він ідеально підходить для **спільного стану**. Сучасний патерн — зберігати стан у сигналах:

```ts title="src/app/services/favorites-service.ts"
import { Injectable, computed, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class FavoritesService {
  // Записуваний сигнал — приватний: змінювати стан можна лише методами сервісу
  private readonly _ids = signal<number[]>([]);

  // Назовні — лише для читання
  readonly ids = this._ids.asReadonly();
  readonly count = computed(() => this._ids().length);

  isFavorite(id: number) {
    return this._ids().includes(id);
  }

  toggle(id: number) {
    this._ids.update((ids) => (ids.includes(id) ? ids.filter((x) => x !== id) : [...ids, id]));
  }
}
```

```ts
// У шапці
export class Header {
  protected readonly favorites = inject(FavoritesService);
}
```

```html
<span class="badge">♥ {{ favorites.count() }}</span>
```

Будь-який компонент, що викличе `favorites.toggle(5)`, автоматично оновить лічильник у шапці: сигнали сповіщають усіх, хто їх читає.

Чому `_ids` приватний, а назовні `asReadonly()`? Якщо віддати записуваний сигнал, будь-який компонент зможе зробити `ids.set([])` в обхід логіки сервісу. Принцип той самий, що й в інкапсуляції ООП: **змінювати стан може лише власник**.

:::note[Порівняння з React]
У React для спільного стану ми використовували підйом стану та Context API. Сервіс з сигналами в Angular виконує роль одночасно і контексту (доступ із будь-якого компонента), і сховища зі станом.
:::

## 7. RxJS-мінімум: Observable і оператори

`HttpClient` повертає не `Promise`, а **`Observable`** з бібліотеки RxJS. Без базових понять RxJS із HTTP в Angular працювати не вийде.

### Observable

**Observable** («спостережуване») — потік значень, що надходять з часом. На нього **підписуються** (subscribe) і отримують сповіщення трьох видів:

```ts
posts$.subscribe({
  next: (value) => console.log('нове значення', value),
  error: (err) => console.error('помилка', err),
  complete: () => console.log('потік завершено'),
});
```

Знак `$` у кінці назви — домовленість: «це Observable».

| | Promise | Observable |
|---|---|---|
| Кількість значень | Одне | Нуль, одне або багато |
| Коли виконується | Одразу при створенні (eager) | Лише після `subscribe` (lazy) |
| Скасування | Немає | `unsubscribe()` |
| Трансформації | `.then()` | Оператори в `.pipe()` |

Для HTTP важливо: запит з `HttpClient` **не відправиться**, доки хтось не підпишеться. HTTP-Observable видає **одне** значення (відповідь) і завершується — тому такі підписки не потребують ручної відписки.

### Оператори

Оператори — функції, що перетворюють потік. Їх передають у метод `pipe()`:

```ts
import { catchError, map, of, retry, tap } from 'rxjs';

this.http.get<PostsResponse>(url).pipe(
  map((res) => res.posts),                      // перетворити значення
  tap((posts) => console.log('отримано', posts.length)), // побічна дія, значення не змінюється
  retry(2),                                     // повторити запит до 2 разів при помилці
  catchError(() => of([])),                     // при помилці — замінити на порожній масив
);
```

| Оператор | Аналог | Що робить |
|---|---|---|
| `map` | `Array.map` | Перетворює кожне значення |
| `filter` | `Array.filter` | Пропускає лише значення, що задовольняють умову |
| `tap` | — | Побічна дія (лог, запис у сигнал), значення не змінює |
| `catchError` | `.catch()` | Перехоплює помилку, повертає запасний потік |
| `finalize` | `.finally()` | Виконується при завершенні або помилці |
| `retry` | — | Повторює підписку при помилці |
| `switchMap` | — | Для кожного значення запускає новий потік, попередній скасовує |
| `debounceTime` | `setTimeout` | Пропускає значення лише після паузи (пошук під час введення) |

Функції `of(...)` і `throwError(() => err)` створюють потоки з готового значення або з помилки.

## 8. HttpClient: запити, параметри, обробка помилок

### Підключення

`HttpClient` реєструють у `app.config.ts` функцією `provideHttpClient()`:

```ts title="src/app/app.config.ts"
import { provideHttpClient, withFetch } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withFetch()),
  ],
};
```

`withFetch()` — використовувати під капотом сучасний `fetch()` API браузера замість старого `XMLHttpRequest`. Це рекомендований варіант, особливо для застосунків із серверним рендерингом. Далі в `provideHttpClient` додаються інші «фічі» — наприклад, `withInterceptors([...])`.

:::note
У найновіших версіях Angular `HttpClient` може бути доступний і без явного `provideHttpClient()`. Але щоб налаштувати його (fetch, інтерцептори), виклик однаково потрібен — тому ми завжди пишемо його явно.
:::

### Типізовані запити

```ts title="src/app/models/post.ts"
export interface Post {
  id: number;
  title: string;
  body: string;
  tags: string[];
  reactions: { likes: number; dislikes: number };
  views: number;
  userId: number;
}

/** Обгортка списку, яку повертає DummyJSON */
export interface PostsResponse {
  posts: Post[];
  total: number;
  skip: number;
  limit: number;
}
```

```ts title="src/app/services/post-service.ts"
import { HttpClient, HttpParams } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable, map } from 'rxjs';
import { Post, PostsResponse } from '../models/post';

const API = 'https://dummyjson.com/posts';

@Injectable({ providedIn: 'root' })
export class PostService {
  private readonly http = inject(HttpClient);

  getAll(limit = 10, skip = 0): Observable<Post[]> {
    const params = new HttpParams().set('limit', limit).set('skip', skip);
    return this.http.get<PostsResponse>(API, { params }).pipe(map((res) => res.posts));
  }

  getById(id: number): Observable<Post> {
    return this.http.get<Post>(`${API}/${id}`);
  }

  create(post: Pick<Post, 'title' | 'body' | 'userId'>): Observable<Post> {
    return this.http.post<Post>(`${API}/add`, post);
  }

  update(id: number, changes: Partial<Post>): Observable<Post> {
    return this.http.put<Post>(`${API}/${id}`, changes);
  }

  remove(id: number): Observable<Post & { isDeleted: boolean }> {
    return this.http.delete<Post & { isDeleted: boolean }>(`${API}/${id}`);
  }
}
```

- Узагальнений параметр `get<PostsResponse>` — це **обіцянка компілятору**, а не перевірка: Angular не перевіряє, що сервер справді повернув такий об'єкт. Тому інтерфейси мають точно відповідати документації API.
- Тіло запиту (`post`, `changes`) Angular сам серіалізує в JSON і додає заголовок `Content-Type: application/json`.
- `HttpParams` — незмінний об'єкт: кожен `.set()` повертає **новий** об'єкт. Можна також передати звичайний об'єкт: `{ params: { limit: 10 } }`.

| Метод | HTTP | Типове призначення |
|---|---|---|
| `get<T>(url, options)` | GET | Отримати дані |
| `post<T>(url, body, options)` | POST | Створити ресурс |
| `put<T>(url, body, options)` | PUT | Замінити/оновити ресурс |
| `patch<T>(url, body, options)` | PATCH | Частково оновити |
| `delete<T>(url, options)` | DELETE | Видалити |

Корисні опції: `headers: { Authorization: 'Bearer ...' }`, `observe: 'response'` (отримати повний `HttpResponse` зі статусом і заголовками), `responseType: 'text'`.

### Обробка помилок

Якщо сервер повернув статус 4xx/5xx або мережа недоступна, Observable завершується **помилкою** типу `HttpErrorResponse`:

| Поле | Значення |
|---|---|
| `status` | HTTP-статус (`404`, `500`); **`0`** — мережа недоступна, CORS або запит скасовано |
| `statusText` | Текст статусу |
| `error` | Тіло відповіді сервера (часто `{ message: '...' }`) |
| `message` | Технічний опис помилки від Angular |

Помилку зручно перетворювати на зрозуміле користувачу повідомлення в одному місці:

```ts
import { HttpErrorResponse } from '@angular/common/http';

export function toErrorMessage(err: unknown): string {
  if (err instanceof HttpErrorResponse) {
    if (err.status === 0) return 'Немає з’єднання з сервером. Перевірте інтернет.';
    if (err.status === 404) return 'Дані не знайдено.';
    if (err.status >= 500) return 'Сервер тимчасово недоступний. Спробуйте пізніше.';
    return err.error?.message ?? `Помилка ${err.status}`;
  }
  return 'Невідома помилка';
}
```

### Підписка в компоненті

```ts
export class PostList {
  private readonly postService = inject(PostService);

  readonly posts = signal<Post[]>([]);
  readonly loading = signal(true);
  readonly error = signal<string | null>(null);

  constructor() {
    this.postService.getAll().subscribe({
      next: (posts) => this.posts.set(posts),
      error: (err) => {
        this.error.set(toErrorMessage(err));
        this.loading.set(false);
      },
      complete: () => this.loading.set(false),
    });
  }
}
```

```html
@if (loading()) {
  <p>Завантаження…</p>
} @else if (error()) {
  <p class="error">{{ error() }}</p>
} @else {
  @for (post of posts(); track post.id) {
    <app-post-card [post]="post" />
  }
}
```

Три стани — **завантаження, помилка, дані** — має кожен екран, що отримує дані із сервера. Не забувайте про перші два!

## 9. Функціональні інтерцептори

**Інтерцептор** (interceptor) — функція, через яку проходить **кожен** HTTP-запит і кожна відповідь застосунку. Це місце для наскрізної логіки: додати токен авторизації, записати лог, показати глобальний індикатор завантаження, обробити помилку 401.

```text
Компонент → Сервіс → HttpClient → інтерцептор 1 → інтерцептор 2 → сервер
                                   ◄──────────── відповідь у зворотному порядку
```

Сучасний інтерцептор — функція типу `HttpInterceptorFn`:

```ts title="src/app/interceptors/auth-interceptor.ts"
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from '../services/auth-service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  if (!token) {
    return next(req); // передати запит далі без змін
  }

  // Запити незмінні: створюємо копію з новим заголовком
  const authReq = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  return next(authReq);
};
```

- `req` — об'єкт `HttpRequest`; він **незмінний**, тому змінюємо через `req.clone({...})`;
- `next(req)` передає запит наступному інтерцептору (або серверу) і повертає `Observable` з відповіддю — до нього можна додати оператори (`tap`, `catchError`, `finalize`);
- усередині можна використовувати `inject()` — інтерцептор виконується в контексті впровадження.

Реєстрація:

```ts title="src/app/app.config.ts"
provideHttpClient(withFetch(), withInterceptors([authInterceptor, loggingInterceptor])),
```

Порядок у масиві важливий: запит проходить інтерцептори зліва направо, відповідь — справа наліво.

:::note[Класові інтерцептори]
У старому коді трапляються інтерцептори-класи, що реалізують інтерфейс `HttpInterceptor` і реєструються через токен `HTTP_INTERCEPTORS`. Вони досі підтримуються (`withInterceptorsFromDi()`), але в нових проєктах використовують функціональні.
:::

## 10. Observable і сигнали разом

Шаблони і `computed` в Angular працюють із сигналами, а HTTP повертає Observable. Пакет `@angular/core/rxjs-interop` містить «містки» між ними.

### toSignal: Observable → сигнал

```ts
import { toSignal } from '@angular/core/rxjs-interop';

export class PostList {
  private readonly postService = inject(PostService);

  readonly posts = toSignal(this.postService.getAll(), { initialValue: [] });
  readonly total = computed(() => this.posts().length);
}
```

`toSignal` сам підписується на потік (у контексті впровадження) і **сам відписується**, коли компонент знищується. Поки відповіді немає, сигнал має значення `initialValue`. Якщо потік завершиться помилкою, читання сигналу кине цю помилку — тому для HTTP варто додати `catchError` у сам потік.

### takeUntilDestroyed: безпечна підписка

HTTP-запит завершується сам, але інші потоки — `valueChanges` форми, `interval`, події маршрутизатора — **нескінченні**. Підписка на них, яку не скасували, продовжує працювати після знищення компонента — це **витік пам'яті** (memory leak) і джерело дивних помилок.

```ts
import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class PostSearch {
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    // У конструкторі DestroyRef підставляється автоматично
    this.searchControl.valueChanges
      .pipe(debounceTime(300), takeUntilDestroyed())
      .subscribe((q) => this.search(q));
  }

  reload() {
    // Поза конструктором — передаємо DestroyRef явно
    this.postService.getAll()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe((posts) => this.posts.set(posts));
  }
}
```

Навіщо `takeUntilDestroyed` для HTTP, якщо запит і так завершиться? Якщо користувач пішов зі сторінки до приходу відповіді, оператор **скасує** запит, і обробник не спрацює на вже знищеному компоненті.

### Пайп async

Ще один спосіб — підписатися прямо в шаблоні пайпом `async` (його імпортують як `AsyncPipe` з `@angular/common`). Він теж відписується автоматично:

```ts
readonly posts$ = this.postService.getAll();
```

```html
@if (posts$ | async; as posts) {
  @for (post of posts; track post.id) { <app-post-card [post]="post" /> }
}
```

У новому коді з сигналами частіше використовують `toSignal`, але `async` масово трапляється в наявних проєктах.

### Який спосіб обрати

| Ситуація | Рекомендація |
|---|---|
| Дані для шаблону, отримані один раз | `toSignal(...)` |
| Дія користувача (зберегти, видалити) | `subscribe` у методі + `takeUntilDestroyed(this.destroyRef)` |
| Нескінченний потік (`valueChanges`, `interval`) | `takeUntilDestroyed()` обов'язково |
| Спільні дані кількох компонентів | Сигнали в сервісі, які сервіс оновлює через `tap` |

:::note[resource і httpResource]
Angular розвиває API, які поєднують сигнали і асинхронні запити напряму: `resource()` і `httpResource()` повертають об'єкт із сигналами `value()`, `isLoading()`, `error()` і самі перезапускають запит, коли змінюються сигнали-параметри. Ці API позначені як **експериментальні**, тому в навчальному проєкті ми будуємо ту саму поведінку з перевірених інструментів: `HttpClient`, RxJS і сигналів.
:::

## Підсумки

- **Сервіс** — клас з однією відповідальністю (дані, HTTP, спільний стан), який Angular впроваджує в компоненти. Компоненти залишаються «тонкими».
- `@Injectable({ providedIn: 'root' })` — один ледачий tree-shakable екземпляр на весь застосунок.
- **DI**: компонент лише оголошує залежність через `inject()`, а інжектор знаходить або створює екземпляр. `inject()` працює тільки в контексті впровадження.
- Інжектори утворюють дерево; пошук іде знизу вгору — від компонента до кореня. `providers` компонента дають окремий екземпляр для кожного компонента.
- Провайдери: `useClass`, `useValue`, `useFactory`, `useExisting`; для не-класових значень — `InjectionToken`.
- Спільний стан у сервісі — приватні записувані сигнали + публічні `asReadonly()` і `computed`.
- `HttpClient` повертає ледачі **Observable**; запит іде лише після підписки. Відповіді типізують узагальненим параметром, помилки приходять як `HttpErrorResponse`.
- **Інтерцептори** — функції `HttpInterceptorFn` для наскрізної логіки всіх запитів; реєструються через `withInterceptors`.
- `toSignal`, `takeUntilDestroyed` і `async` автоматично керують підписками й запобігають витокам пам'яті.

## Контрольні питання

1. Яку відповідальність варто виносити з компонентів у сервіси? Наведіть три приклади.
2. Що означає `providedIn: 'root'`? Скільки екземплярів сервісу буде і коли вони створюються?
3. Що таке впровадження залежностей і які проблеми воно розв'язує?
4. Де можна викликати `inject()`, а де — ні? Що станеться, якщо викликати його в обробнику кліку?
5. Як Angular шукає провайдер у дереві інжекторів? Що дає `providers: [X]` у декораторі компонента?
6. Чим відрізняються `useClass`, `useValue` і `useFactory`? Навіщо потрібен `InjectionToken`?
7. Чому записуваний сигнал стану в сервісі роблять приватним?
8. Чим Observable відрізняється від Promise? Чому HTTP-запит не відправляється без `subscribe`?
9. Що повертає `HttpClient.get<T>()`? Чи перевіряє Angular, що сервер повернув саме тип `T`?
10. Що таке інтерцептор? Чому в ньому використовують `req.clone()`?
11. Навіщо `takeUntilDestroyed()` і `toSignal()`? Коли без відписки буде витік пам'яті?

## Домашнє завдання

1. Створіть Angular-застосунок або використайте пісочницю (StackBlitz) і напишіть `QuoteService` з методами `getRandom()` (`GET https://dummyjson.com/quotes/random`) і `getAll(limit)` (`GET https://dummyjson.com/quotes?limit=...`). Опишіть інтерфейси `Quote` і `QuotesResponse`.
2. Компонент `QuoteOfTheDay` показує випадкову цитату через `toSignal` і має кнопку «Ще одну», яка робить новий запит (`subscribe` + `takeUntilDestroyed`). Передбачте стани завантаження й помилки.
3. Створіть `InjectionToken` `API_BASE_URL` і використайте його в сервісі замість рядка `'https://dummyjson.com'`.
4. Напишіть інтерцептор, який додає до кожного запиту заголовок `X-Client: angular-course` (перевірте у вкладці Network) і виводить у консоль метод та URL. Зверніть увагу: нестандартний заголовок змушує браузер спершу надіслати preflight-запит `OPTIONS` (CORS). Знайдіть його в Network і поясніть одним-двома реченнями, навіщо він потрібен.

**Що здати:** посилання на репозиторій або StackBlitz і скриншот вкладки Network з видимим заголовком `X-Client`.
