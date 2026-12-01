---
title: "Маршрутизація в Angular, lazy loading"
description: "Як Angular Router перетворює односторінковий застосунок на «багатосторінковий»: конфігурація маршрутів, RouterOutlet і routerLink, параметри через input() і withComponentInputBinding, вкладені маршрути, програмна навігація, функціональні гарди й резолвери та ліниве завантаження через loadComponent і loadChildren."
type: lecture
pair: 9
topic: 106
---

## Мета заняття

- Зрозуміти, як працює клієнтська маршрутизація (client-side routing) в односторінковому застосунку і чим вона відрізняється від серверної.
- Навчитися описувати маршрути масивом `Routes` і підключати маршрутизатор через `provideRouter`.
- Опанувати `RouterOutlet`, `routerLink`, `routerLinkActive` і програмну навігацію через `Router`.
- Вміти отримувати параметри шляху та запиту — як через `ActivatedRoute`, так і через `input()` з `withComponentInputBinding()`.
- Будувати вкладені маршрути, перенаправлення і сторінку 404.
- Захищати маршрути функціональними гардами (`CanActivateFn`, `CanDeactivateFn`, `CanMatchFn`) і попередньо завантажувати дані резолверами (`ResolveFn`).
- Розуміти ліниве завантаження (lazy loading): `loadComponent`, `loadChildren`, стратегії попереднього завантаження.

## План лекції

1. Маршрутизація в SPA. Як браузер і Angular «домовляються» про адресу.
2. Підключення маршрутизатора: `Routes`, `provideRouter`, `RouterOutlet`.
3. Посилання: `routerLink`, `routerLinkActive`.
4. Параметри маршруту: шлях, запит, `data`. `input()` і `withComponentInputBinding()`.
5. Перенаправлення, сторінка 404, порядок маршрутів.
6. Вкладені (дочірні) маршрути.
7. Програмна навігація і події маршрутизатора.
8. Гарди: `canActivate`, `canDeactivate`, `canMatch`.
9. Резолвери і заголовки сторінок.
10. Ліниве завантаження і попереднє завантаження.
11. Історична довідка: `RouterModule.forRoot`. Порівняння з React Router.

Приклад для лекції — онлайн-бібліотека: каталог книг, сторінка книги, розділ «Мій кабінет» для авторизованих читачів і адмін-панель.

## 1. Маршрутизація в SPA

У класичному багатосторінковому сайті кожна адреса — це окремий HTML-документ: перехід за посиланням `/books/42` змушує браузер зробити запит до сервера, отримати нову сторінку і повністю перемалювати вікно.

В **односторінковому застосунку** (SPA, Single Page Application) сервер віддає один `index.html` і бандл JavaScript. Далі всі «переходи» відбуваються в браузері:

```text
Користувач клацає <a routerLink="/books/42">
        │
        ▼
Router перехоплює клік (без перезавантаження сторінки)
        │
        ├─► history.pushState('/books/42')   — адреса в рядку змінюється
        ├─► шукає маршрут, що відповідає '/books/42'
        ├─► запускає гарди і резолвери
        └─► рендерить потрібний компонент у <router-outlet>
```

Маршрутизатор Angular (`@angular/router`) — частина фреймворку, а не стороння бібліотека, як React Router у React. Він використовує **History API** браузера, тому:

- адреса в рядку браузера змінюється, і її можна скопіювати або додати в закладки;
- кнопки «Назад» і «Вперед» працюють, як очікує користувач;
- сторінка не перезавантажується, стан застосунку (сервіси, сигнали) зберігається.

:::caution[Глибокі посилання і сервер]
Якщо користувач відкриє `https://site.com/books/42` напряму або натисне F5, браузер запитає в **сервера** файл `/books/42`, якого не існує. Тому сервер (Nginx, Apache, хостинг) треба налаштувати так, щоб на будь-яку невідому адресу він віддавав `index.html` (SPA fallback). `ng serve` робить це автоматично, а при деплої про це треба подбати самостійно. Альтернатива для простих хостингів — `withHashLocation()`: адреси матимуть вигляд `/#/books/42`, і сервер завжди бачить лише `/`.
:::

## 2. Підключення маршрутизатора

### Масив маршрутів

Маршрут (route) — це об'єкт, що зв'язує **шлях** (path) із **компонентом**. Усі маршрути застосунку описуються масивом типу `Routes`. Команда `ng new` уже створює файл `app.routes.ts`:

```ts title="src/app/app.routes.ts"
import { Routes } from '@angular/router';
import { HomePage } from './pages/home-page/home-page';
import { CatalogPage } from './pages/catalog-page/catalog-page';
import { BookPage } from './pages/book-page/book-page';
import { NotFoundPage } from './pages/not-found-page/not-found-page';

export const routes: Routes = [
  { path: '', component: HomePage, title: 'Бібліотека' },
  { path: 'books', component: CatalogPage, title: 'Каталог' },
  { path: 'books/:id', component: BookPage },
  { path: '**', component: NotFoundPage, title: 'Сторінку не знайдено' },
];
```

Зверніть увагу:

- шлях пишеться **без початкового слеша**: `'books'`, а не `'/books'`;
- `''` — порожній шлях, тобто коренева адреса `/`;
- `:id` — **параметр** маршруту: відповідає будь-якому сегменту (`/books/1`, `/books/abc`);
- `'**'` — **wildcard**, відповідає будь-якій адресі; використовується для сторінки 404;
- `title` — заголовок вкладки браузера, Angular встановить його автоматично.

### Реєстрація маршрутизатора

Маршрути передаються в провайдер `provideRouter` у конфігурації застосунку:

```ts title="src/app/app.config.ts"
import { ApplicationConfig } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideHttpClient, withFetch } from '@angular/common/http';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withFetch()),
  ],
};
```

`provideRouter` приймає масив маршрутів і довільну кількість **функцій-можливостей** (router features) з префіксом `with...`. Так Angular підключає лише те, що ви справді використовуєте:

| Функція | Що робить |
|---|---|
| `withComponentInputBinding()` | Передає параметри маршруту в `input()` компонента (розділ 4) |
| `withPreloading(PreloadAllModules)` | Попередньо завантажує ліниві маршрути (розділ 10) |
| `withInMemoryScrolling({ scrollPositionRestoration: 'enabled' })` | Прокручує сторінку вгору при переході і відновлює позицію при «Назад» |
| `withViewTransitions()` | Анімація переходу між сторінками через View Transitions API |
| `withHashLocation()` | Адреси виду `/#/books` замість `/books` |
| `withRouterConfig({ ... })` | Тонке налаштування поведінки маршрутизатора |

### RouterOutlet — місце для сторінки

Маршрутизатор має знати, **куди** вставити компонент сторінки. Для цього в шаблон кореневого компонента додають директиву `<router-outlet />`:

```ts title="src/app/app.ts"
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { SiteHeader } from './components/site-header/site-header';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, SiteHeader],
  templateUrl: './app.html',
  styleUrl: './app.scss',
})
export class App {}
```

```html title="src/app/app.html"
<app-site-header />

<main class="container">
  <!-- Сюди Router вставляє компонент поточного маршруту -->
  <router-outlet />
</main>

<footer class="footer">© Онлайн-бібліотека</footer>
```

Шапка і футер залишаються на місці, а вміст `<main>` змінюється залежно від адреси. Компонент сторінки Angular вставляє **поруч** з `<router-outlet>` (як сусідній елемент), а не всередину нього — це видно в інспекторі DevTools.

:::note[Сторінки і компоненти]
Технічно компонент сторінки нічим не відрізняється від будь-якого іншого. Але за домовленістю їх кладуть в окрему папку `pages/` і називають із суфіксом `Page`: `CatalogPage`, `BookPage`. Сторінки — «контейнерні» компоненти (знають про маршрут і сервіси), а в `components/` лежать «презентаційні»: картки, кнопки, списки.
:::

## 3. Посилання: routerLink і routerLinkActive

### Чому не звичайний href

```html
<a href="/books">Каталог</a>          <!-- ❌ повне перезавантаження сторінки -->
<a routerLink="/books">Каталог</a>    <!-- ✅ навігація всередині SPA -->
```

Звичайний `href` змусить браузер завантажити застосунок заново: стан сервісів і сигналів буде втрачено, а користувач побачить «блимання». Директива `RouterLink` перехоплює клік і виконує навігацію через Router, при цьому сама проставляє правильний `href` (тож посилання можна відкрити в новій вкладці середньою кнопкою миші).

Директиву потрібно імпортувати в компонент:

```ts
import { RouterLink, RouterLinkActive } from '@angular/router';

@Component({
  selector: 'app-site-header',
  imports: [RouterLink, RouterLinkActive],
  templateUrl: './site-header.html',
})
export class SiteHeader {}
```

### Форми запису routerLink

```html
<!-- Рядок: абсолютний шлях -->
<a routerLink="/books">Каталог</a>

<!-- Масив сегментів: зручно для параметрів -->
<a [routerLink]="['/books', book.id]">{{ book.title }}</a>

<!-- Параметри запиту і фрагмент: /books?genre=fantasy&page=2#top -->
<a routerLink="/books" [queryParams]="{ genre: 'fantasy', page: 2 }" fragment="top">Фентезі</a>

<!-- Відносний шлях (від поточного маршруту) -->
<a routerLink="reviews">Відгуки</a>       <!-- /books/42 → /books/42/reviews -->
<a routerLink="../43">Наступна книга</a>  <!-- /books/42 → /books/43 -->
```

Масив сегментів `['/books', book.id]` безпечніший за рядкову інтерполяцію `"/books/{{ book.id }}"`: Angular сам закодує спецсимволи і не «склеїть» зайвих слешів.

### Підсвічування активного пункту меню

Директива `routerLinkActive` додає CSS-клас елементу, якщо його посилання відповідає поточній адресі:

```html title="src/app/components/site-header/site-header.html"
<nav class="nav">
  <a routerLink="/" routerLinkActive="nav__link--active"
     [routerLinkActiveOptions]="{ exact: true }"
     ariaCurrentWhenActive="page">Головна</a>

  <a routerLink="/books" routerLinkActive="nav__link--active"
     ariaCurrentWhenActive="page">Каталог</a>

  <a routerLink="/account" routerLinkActive="nav__link--active"
     ariaCurrentWhenActive="page">Мій кабінет</a>
</nav>
```

- За замовчуванням `routerLinkActive` вважає посилання активним, якщо поточна адреса **починається** з нього: `/books` активне і на `/books/42`. Це зручно для розділів.
- Для кореня `/` таке правило дає хибний результат (усі адреси починаються з `/`), тому додаємо `[routerLinkActiveOptions]="{ exact: true }"`.
- `ariaCurrentWhenActive="page"` встановлює атрибут `aria-current="page"` — екранні читачі повідомлять, що це поточна сторінка. Цей атрибут можна використовувати і в CSS: `a[aria-current='page'] { ... }`.

## 4. Параметри маршруту

### Які бувають параметри

| Вид | Приклад адреси | Опис у маршруті | Для чого |
|---|---|---|---|
| Параметр шляху (path parameter) | `/books/42` | `path: 'books/:id'` | Ідентифікатор ресурсу — без нього сторінка не має сенсу |
| Параметр запиту (query parameter) | `/books?genre=fantasy&page=2` | не описується | Необов'язкові налаштування: фільтр, сортування, сторінка |
| Фрагмент (fragment) | `/books#reviews` | не описується | Якір на сторінці |
| Статичні дані (`data`) | — | `data: { layout: 'wide' }` | Налаштування маршруту, задані розробником |

### Сучасний спосіб: input() + withComponentInputBinding()

Якщо маршрутизатор підключено з `withComponentInputBinding()`, Angular **автоматично передає** параметри шляху, параметри запиту, `data` і результати резолверів у входи (inputs) компонента сторінки з **такими самими назвами**:

```ts title="src/app/pages/book-page/book-page.ts"
import { Component, inject, input, numberAttribute } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { switchMap } from 'rxjs';
import { BookService } from '../../services/book.service';

@Component({
  selector: 'app-book-page',
  templateUrl: './book-page.html',
})
export class BookPage {
  private bookService = inject(BookService);

  // :id з адреси /books/42. Параметри маршруту завжди рядки,
  // тому перетворюємо на число через transform
  id = input.required({ transform: numberAttribute });

  // ?tab=reviews — необов'язковий параметр запиту
  tab = input<string>();

  // Щоразу, коли змінюється id, — новий запит
  book = toSignal(
    toObservable(this.id).pipe(switchMap((id) => this.bookService.getById(id))),
  );
}
```

```html title="src/app/pages/book-page/book-page.html"
@if (book(); as b) {
  <h1>{{ b.title }}</h1>
  <p>{{ b.author }}</p>
  @if (tab() === 'reviews') {
    <app-reviews [bookId]="b.id" />
  }
} @else {
  <p>Завантаження…</p>
}
```

Переваги цього підходу:

- компонент **не залежить від маршрутизатора** — його можна використати і як звичайний дочірній компонент `<app-book-page [id]="5" />`, і легко протестувати;
- параметр — це сигнал, тому `computed` і шаблон оновлюються автоматично;
- типізація і перетворення через `transform` (`numberAttribute`, `booleanAttribute` або власна функція).

:::caution[Відсутній параметр — це undefined]
Якщо параметра запиту в адресі немає, Angular записує у відповідний вхід `undefined`, навіть якщо ви задали значення за замовчуванням: `page = input(1)` після переходу на `/books` без `?page` стане `undefined`. Тому значення за замовчуванням краще обчислювати окремо: `currentPage = computed(() => this.page() ?? 1)`.
:::

### Чому потрібен switchMap, а не одноразовий запит

Важлива особливість маршрутизатора: якщо користувач переходить з `/books/42` на `/books/43`, тобто маршрут **той самий**, а змінився лише параметр, Angular **не створює компонент заново** — він повторно використовує наявний екземпляр і лише оновлює параметри. Якщо завантажити книгу один раз у конструкторі, сторінка продовжить показувати книгу 42.

Саме тому ми підписуємося на зміни `id` через `toObservable(this.id)`, а `switchMap` скасовує попередній запит, якщо користувач встиг перейти далі, — так у сторінку ніколи не потраплять «застарілі» дані.

### Класичний спосіб: ActivatedRoute

У багатьох наявних проєктах і в документації трапляється сервіс `ActivatedRoute` — інформація про поточний активований маршрут:

```ts
import { ActivatedRoute } from '@angular/router';
import { map, switchMap } from 'rxjs';

export class BookPage {
  private route = inject(ActivatedRoute);
  private bookService = inject(BookService);

  // Observable: реагує на зміну параметра
  book$ = this.route.paramMap.pipe(
    map((params) => Number(params.get('id'))),
    switchMap((id) => this.bookService.getById(id)),
  );

  // Знімок (snapshot): значення на момент створення компонента
  initialId = Number(this.route.snapshot.paramMap.get('id'));
  genre = this.route.snapshot.queryParamMap.get('genre');
}
```

| Властивість `ActivatedRoute` | Тип | Що містить |
|---|---|---|
| `paramMap` | `Observable<ParamMap>` | Параметри шляху (`:id`) |
| `queryParamMap` | `Observable<ParamMap>` | Параметри запиту (`?genre=...`) |
| `fragment` | `Observable<string \| null>` | Фрагмент (`#reviews`) |
| `data` | `Observable<Data>` | Статичні `data` і результати резолверів |
| `snapshot` | `ActivatedRouteSnapshot` | Ті самі значення, але одноразово, без підписки |

`snapshot` зручний, але через повторне використання компонента (див. вище) він підходить лише тоді, коли параметр гарантовано не зміниться, доки компонент на екрані.

## 5. Перенаправлення, сторінка 404, порядок маршрутів

### redirectTo і pathMatch

```ts
export const routes: Routes = [
  { path: '', redirectTo: 'books', pathMatch: 'full' },
  { path: 'catalog', redirectTo: 'books' },           // старі посилання
  { path: 'books', component: CatalogPage },
  { path: 'books/:id', component: BookPage },
  { path: '**', component: NotFoundPage },
];
```

- `redirectTo` — замість рендеру компонента маршрутизатор змінює адресу на іншу.
- `pathMatch: 'full'` означає «уся адреса має дорівнювати шляху». Для порожнього шляху це **обов'язково**: за замовчуванням (`'prefix'`) порожній рядок є префіксом будь-якої адреси, і перенаправлення спрацювало б завжди.
- `redirectTo` може бути й функцією, яка повертає рядок або `UrlTree` — для складної логіки (наприклад, перенаправлення залежно від ролі).

### Порядок має значення

Router перебирає маршрути **згори вниз** і зупиняється на **першому** збігу («first match wins»). Тому:

```ts
// ❌ НЕПРАВИЛЬНО: 'books/new' ніколи не спрацює — його «з'їсть» 'books/:id' (id = 'new')
{ path: 'books/:id', component: BookPage },
{ path: 'books/new', component: BookFormPage },

// ✅ ПРАВИЛЬНО: конкретніші шляхи — вище
{ path: 'books/new', component: BookFormPage },
{ path: 'books/:id', component: BookPage },
```

Wildcard `'**'` завжди ставлять **останнім**: усе, що після нього, недосяжне.

### Сторінка 404

Сторінка «не знайдено» — звичайний компонент з посиланням на головну:

```html title="src/app/pages/not-found-page/not-found-page.html"
<section class="not-found">
  <h1>404</h1>
  <p>Такої сторінки в бібліотеці немає.</p>
  <a routerLink="/">На головну</a>
</section>
```

Зверніть увагу на різницю: wildcard ловить **неіснуючі адреси** (`/abracadabra`). А якщо адреса правильна, але ресурсу немає (`/books/99999`, сервер повернув 404), — це має обробити сама сторінка `BookPage`: показати повідомлення «Книгу не знайдено».

## 6. Вкладені (дочірні) маршрути

Часто сторінка має власну навігацію: кабінет читача з вкладками «Профіль», «Мої книги», «Налаштування». Шапка кабінету спільна, змінюється лише вміст вкладки. Для цього використовують **дочірні маршрути** (child routes) і **вкладений** `<router-outlet>`:

```ts title="src/app/app.routes.ts (фрагмент)"
{
  path: 'account',
  component: AccountLayout,           // спільна «рамка» кабінету
  children: [
    { path: '', redirectTo: 'profile', pathMatch: 'full' },
    { path: 'profile', component: ProfileTab },      // /account/profile
    { path: 'loans', component: LoansTab },          // /account/loans
    { path: 'settings', component: SettingsTab },    // /account/settings
  ],
},
```

```html title="src/app/pages/account-layout/account-layout.html"
<h1>Мій кабінет</h1>

<nav class="tabs">
  <a routerLink="profile" routerLinkActive="tabs__item--active">Профіль</a>
  <a routerLink="loans" routerLinkActive="tabs__item--active">Мої книги</a>
  <a routerLink="settings" routerLinkActive="tabs__item--active">Налаштування</a>
</nav>

<!-- Другий, вкладений outlet: сюди потрапляє дочірній маршрут -->
<router-outlet />
```

```text
AppComponent
└── <router-outlet>             ← /account → AccountLayout
    └── AccountLayout
        └── <router-outlet>     ← /account/loans → LoansTab
            └── LoansTab
```

Тут посилання **відносні** (`routerLink="loans"`) — вони будуються від маршруту, у якому знаходиться компонент, тобто від `/account`.

Дочірні маршрути можна використовувати і **без компонента-рамки** — лише щоб згрупувати адреси і навісити на них спільний гард:

```ts
{
  path: 'admin',
  canActivate: [adminGuard],    // один гард на всю групу
  children: [
    { path: 'books', component: AdminBooksPage },
    { path: 'users', component: AdminUsersPage },
  ],
},
```

:::note[Іменовані outlet-и]
Крім основного, на сторінці можуть бути додаткові іменовані outlet-и (`<router-outlet name="aside" />`), а маршрут — мати `outlet: 'aside'`. Так роблять, наприклад, бічну панель, що відкривається незалежно від основного вмісту. На практиці це рідкісний сценарій, у курсі він нам не знадобиться.
:::

## 7. Програмна навігація і події маршрутизатора

### Router.navigate і navigateByUrl

Іноді перехід потрібен не за кліком на посилання, а з коду: після збереження форми, після виходу з облікового запису, після видалення запису. Для цього інжектують сервіс `Router`:

```ts
import { Router, ActivatedRoute } from '@angular/router';

export class BookFormPage {
  private router = inject(Router);
  private route = inject(ActivatedRoute);
  private bookService = inject(BookService);

  save(data: NewBook) {
    this.bookService.create(data).subscribe((book) => {
      // Масив сегментів — як у [routerLink]
      this.router.navigate(['/books', book.id]);
    });
  }

  cancel() {
    // Відносно поточного маршруту: /books/new → /books
    this.router.navigate(['..'], { relativeTo: this.route });
  }

  goToFantasy() {
    this.router.navigate(['/books'], { queryParams: { genre: 'fantasy' } });
  }

  logout() {
    // Повна адреса рядком; replaceUrl — не додавати запис в історію
    this.router.navigateByUrl('/', { replaceUrl: true });
  }
}
```

| Метод | Приймає | Коли зручний |
|---|---|---|
| `navigate(commands, extras?)` | Масив сегментів + опції | Побудова адреси з частин, відносна навігація |
| `navigateByUrl(url, extras?)` | Рядок або `UrlTree` | Готова абсолютна адреса |
| `createUrlTree(commands, extras?)` | Масив сегментів | Побудувати адресу **без** переходу (потрібно в гардах) |

Обидва методи навігації повертають `Promise<boolean>`: `true` — перехід відбувся, `false` — його скасував гард.

Корисні опції (`NavigationExtras`): `queryParams`, `queryParamsHandling: 'merge'` (зберегти наявні параметри запиту і додати нові), `fragment`, `replaceUrl`, `state` (дані, що передаються в історію без показу в адресі).

### Події маршрутизатора

Під час кожної навігації Router генерує послідовність подій. Їх можна слухати через `router.events`, наприклад, щоб показувати індикатор завантаження під час переходу на лінивий маршрут:

```ts
import { NavigationEnd, NavigationStart, NavigationCancel, NavigationError } from '@angular/router';
import { filter, map } from 'rxjs';

export class App {
  private router = inject(Router);

  navigating = toSignal(
    this.router.events.pipe(
      filter((e) =>
        e instanceof NavigationStart || e instanceof NavigationEnd ||
        e instanceof NavigationCancel || e instanceof NavigationError),
      map((e) => e instanceof NavigationStart),
    ),
    { initialValue: false },
  );
}
```

```text
NavigationStart → RoutesRecognized → GuardsCheckStart → … → ResolveStart → ResolveEnd → NavigationEnd
                                                         ↘ NavigationCancel (гард повернув false)
                                                         ↘ NavigationError  (помилка, напр. в резолвері)
```

## 8. Гарди

**Гард** (guard, «охоронець») — функція, яку Router викликає **перед** навігацією, щоб вирішити, чи можна її виконати. Типові задачі: не пускати неавторизованого користувача в кабінет, не пускати звичайного користувача в адмін-панель, попередити про незбережені зміни у формі.

У сучасному Angular гарди — це **звичайні функції** (functional guards). Залежності вони отримують через `inject()`. Гард може повернути:

| Значення | Результат |
|---|---|
| `true` | Навігацію дозволено |
| `false` | Навігацію скасовано, користувач залишається на місці |
| `UrlTree` (або `RedirectCommand`) | Навігацію скасовано і розпочато нову — на вказану адресу |
| `Observable` / `Promise` з одним із цих значень | Router чекає на результат (наприклад, на відповідь сервера) |

### canActivate: чи можна увійти

```ts title="src/app/guards/auth.guard.ts"
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) {
    return true;
  }

  // Перенаправляємо на вхід і запам'ятовуємо, куди користувач хотів потрапити
  return router.createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url },
  });
};
```

```ts title="src/app/app.routes.ts (фрагмент)"
{ path: 'account', component: AccountLayout, canActivate: [authGuard], children: [ /* ... */ ] },
```

Після успішного входу сторінка логіну прочитає `returnUrl` і поверне користувача туди, куди він ішов: `router.navigateByUrl(returnUrl ?? '/')`.

Генерувати гарди можна через CLI — він запитає, який тип гарду потрібен:

```bash
ng generate guard guards/auth
```

### canDeactivate: чи можна піти

`canDeactivate` викликається, коли користувач намагається **залишити** маршрут. На відміну від інших гардів, він отримує екземпляр **компонента**, з якого йде навігація, тому може перевірити його стан:

```ts title="src/app/guards/unsaved-changes.guard.ts"
import { CanDeactivateFn } from '@angular/router';

// Контракт: компонент, якого стосується гард, має вміти відповісти на питання
export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (component) => {
  if (!component.hasUnsavedChanges()) {
    return true;
  }
  return confirm('У формі є незбережені зміни. Залишити сторінку?');
};
```

```ts
{ path: 'books/new', component: BookFormPage, canDeactivate: [unsavedChangesGuard] },
```

```ts title="src/app/pages/book-form-page/book-form-page.ts (фрагмент)"
export class BookFormPage implements HasUnsavedChanges {
  form = inject(FormBuilder).nonNullable.group({ title: [''], author: [''] });
  private saved = false;

  hasUnsavedChanges(): boolean {
    return this.form.dirty && !this.saved;
  }
}
```

Гард є загальним: його можна навісити на будь-яку сторінку з формою, яка реалізує інтерфейс `HasUnsavedChanges`. На практичній 10 ми зробимо саме такий гард для TaskFlow.

:::caution[Гард не захищає від закриття вкладки]
`canDeactivate` спрацьовує лише на навігацію **всередині** застосунку. Якщо користувач закриє вкладку, оновить сторінку або введе іншу адресу вручну, Router про це не дізнається. Для таких випадків додатково використовують подію браузера `beforeunload`.
:::

### canMatch: чи взагалі розглядати маршрут

`canMatch` викликається ще **на етапі пошуку** маршруту. Якщо він повертає `false`, Router поводиться так, ніби цього маршруту не існує, і переходить до наступного. Це дозволяє мати **два маршрути з однаковим шляхом** для різних користувачів:

```ts
export const isAdmin: CanMatchFn = () => inject(AuthService).role() === 'admin';

export const routes: Routes = [
  { path: 'dashboard', component: AdminDashboard, canMatch: [isAdmin] },
  { path: 'dashboard', component: ReaderDashboard },
];
```

Важлива перевага: якщо маршрут лінивий, а `canMatch` повернув `false`, код цього маршруту **навіть не завантажується** з сервера.

| Гард | Коли викликається | Типове використання |
|---|---|---|
| `canMatch` | Під час пошуку маршруту | Різні сторінки для різних ролей; не завантажувати чужий код |
| `canActivate` | Перед входом на маршрут | Перевірка авторизації |
| `canActivateChild` | Перед входом на кожен дочірній маршрут | Один гард для всіх вкладок розділу |
| `canDeactivate` | Перед виходом з маршруту | Незбережені зміни |

:::danger[Гард — це зручність, а не безпека]
Увесь код фронтенду виконується в браузері користувача, тому будь-який гард можна обійти через DevTools. Гарди покращують досвід користувача (не показують недоступні сторінки), але **справжній захист** даних має бути на сервері: API повинен перевіряти токен і права для кожного запиту.
:::

## 9. Резолвери і заголовки сторінок

### ResolveFn: дані до відкриття сторінки

**Резолвер** (resolver) — функція, яка завантажує дані **до** активації маршруту. Компонент створюється вже з готовими даними, тому не потрібно показувати «Завантаження…» всередині сторінки:

```ts title="src/app/resolvers/book.resolver.ts"
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';
import { Book, BookService } from '../services/book.service';

export const bookResolver: ResolveFn<Book> = (route) => {
  const id = Number(route.paramMap.get('id'));
  return inject(BookService).getById(id);
};
```

```ts
{ path: 'books/:id', component: BookPage, resolve: { book: bookResolver } },
```

З `withComponentInputBinding()` результат потрапить прямо у вхід з назвою ключа:

```ts
export class BookPage {
  book = input.required<Book>();   // уже завантажена книга
}
```

| | Завантаження в компоненті | Резолвер |
|---|---|---|
| Коли видно сторінку | Одразу, з індикатором завантаження | Лише після отримання даних |
| Відчуття користувача | Швидкий відгук, «скелетон» | Затримка перед переходом |
| Обробка помилки | У шаблоні сторінки | Потрібно перенаправити або обробити `NavigationError` |
| Коли обирати | Більшість випадків | Невеликі дані, без яких сторінка не має сенсу |

На практиці частіше завантажують дані в самому компоненті: користувач одразу бачить, що клік спрацював.

### Заголовок вкладки

Властивість маршруту `title` приймає рядок або **резолвер**, тож заголовок може залежати від даних:

```ts
export const bookTitleResolver: ResolveFn<string> = (route) =>
  inject(BookService)
    .getById(Number(route.paramMap.get('id')))
    .pipe(map((book) => `${book.title} — Бібліотека`));

{ path: 'books/:id', component: BookPage, title: bookTitleResolver },
```

Для складніших правил (наприклад, завжди додавати назву сайту) можна написати власний клас, що наслідує `TitleStrategy`, і зареєструвати його в провайдерах.

## 10. Ліниве завантаження

### Проблема великого бандла

Коли всі сторінки імпортуються в `app.routes.ts` звичайним `import`, збирач кладе їх в **один початковий бандл**. Користувач, що відкрив головну сторінку, завантажує ще й код адмін-панелі, статистики, налаштувань — навіть якщо ніколи туди не зайде. Чим більший застосунок, тим довше він стартує.

**Ліниве завантаження** (lazy loading) — розбиття застосунку на окремі файли (чанки, chunks), які браузер завантажує лише тоді, коли користувач уперше переходить на відповідний маршрут.

### loadComponent: одна лінива сторінка

```ts title="src/app/app.routes.ts"
export const routes: Routes = [
  { path: '', component: HomePage },                   // у початковому бандлі
  {
    path: 'stats',
    // Динамічний import() — збирач винесе StatsPage в окремий чанк
    loadComponent: () => import('./pages/stats-page/stats-page').then((m) => m.StatsPage),
  },
];
```

Якщо компонент експортовано як `export default class StatsPage`, запис коротший:

```ts
{ path: 'stats', loadComponent: () => import('./pages/stats-page/stats-page') },
```

:::caution[Не імпортуйте лінивий компонент звичайним import]
Якщо десь у застосунку (у тому ж `app.routes.ts` або в іншому компоненті) залишився статичний `import { StatsPage } from ...`, збирач покладе компонент у початковий бандл, і ліниве завантаження втратить сенс. Лінивий компонент має з'являтися **лише** всередині `import()`.
:::

### loadChildren: цілий розділ

Для розділу з кількома сторінками маршрути виносять в окремий файл і завантажують разом:

```ts title="src/app/admin/admin.routes.ts"
import { Routes } from '@angular/router';
import { AdminLayout } from './admin-layout/admin-layout';
import { AdminBooksPage } from './admin-books-page/admin-books-page';
import { AdminUsersPage } from './admin-users-page/admin-users-page';

export const ADMIN_ROUTES: Routes = [
  {
    path: '',
    component: AdminLayout,
    children: [
      { path: 'books', component: AdminBooksPage },
      { path: 'users', component: AdminUsersPage },
    ],
  },
];
```

```ts title="src/app/app.routes.ts (фрагмент)"
{
  path: 'admin',
  canMatch: [isAdmin],
  loadChildren: () => import('./admin/admin.routes').then((m) => m.ADMIN_ROUTES),
},
```

Тепер увесь код адмін-панелі — окремий чанк, і завдяки `canMatch` звичайні користувачі його навіть не завантажать.

Сервіси, потрібні лише лінивому розділу, можна зареєструвати у властивості маршруту `providers: [...]` — вони будуть створені тільки при першому вході в розділ.

### Як перевірити, що це працює

Команда `ng build` виводить таблицю, розділену на дві частини:

```text
Initial chunk files   | Names          |  Raw size | Estimated transfer size
main-XXXXXXXX.js      | main           | 210.14 kB |                55.30 kB
styles-XXXXXXXX.css   | styles         |   1.20 kB |                 0.45 kB

Lazy chunk files      | Names          |  Raw size | Estimated transfer size
chunk-XXXXXXXX.js     | stats-page     |   6.80 kB |                 2.10 kB
chunk-XXXXXXXX.js     | admin-routes   |  12.40 kB |                 3.60 kB
```

Також у DevTools на вкладці **Network** видно, що файл `chunk-....js` завантажується саме в момент першого переходу на `/stats`.

### Стратегії попереднього завантаження

Лінивий чанк завантажується при кліку, і на повільному з'єднанні це помітна пауза. **Попереднє завантаження** (preloading) — компроміс: застосунок стартує з маленьким бандлом, а потім, у фоні, підвантажує ліниві маршрути заздалегідь.

```ts
import { provideRouter, withPreloading, PreloadAllModules } from '@angular/router';

provideRouter(routes, withComponentInputBinding(), withPreloading(PreloadAllModules));
```

| Стратегія | Поведінка |
|---|---|
| `NoPreloading` (за замовчуванням) | Чанк завантажується лише при переході |
| `PreloadAllModules` | Після старту застосунку у фоні завантажуються всі ліниві маршрути (крім заблокованих `canMatch`) |
| Власна стратегія | Клас, що реалізує `PreloadingStrategy`, — наприклад, попередньо завантажувати лише маршрути з `data: { preload: true }` |

### Лінивий маршрут чи @defer

Блок керування потоком `@defer` — це ліниве завантаження **частини шаблону**. Вони доповнюють одне одного:

| | `loadComponent` / `loadChildren` | `@defer` |
|---|---|---|
| Що відкладається | Ціла сторінка або розділ | Фрагмент шаблону всередині сторінки |
| Що запускає завантаження | Навігація на маршрут | Тригер: `on viewport`, `on idle`, `on interaction`, `when умова` |
| Приклад | Сторінка статистики, адмін-панель | Важкий графік унизу сторінки, редактор коментарів |

## 11. Історична довідка і порівняння з React Router

### RouterModule.forRoot

До появи standalone-компонентів маршрутизатор підключали через модулі. У старих проєктах ви побачите:

```ts title="app-routing.module.ts (старий підхід)"
@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

а ліниві розділи — через `loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule)` з `RouterModule.forChild(...)` всередині. Гарди тоді були класами, що реалізують інтерфейси `CanActivate`, `CanDeactivate<T>`; у сучасному Angular класові гарди позначені як застарілі на користь функціональних. Принципи (маршрути, outlet, параметри, гарди) не змінилися — змінився лише спосіб підключення.

### Angular Router і React Router

| Задача | React Router (модуль 5) | Angular Router |
|---|---|---|
| Опис маршрутів | `createBrowserRouter([...])` або `<Routes><Route/></Routes>` | Масив `Routes` + `provideRouter` |
| Місце для сторінки | `<Outlet />` | `<router-outlet />` |
| Посилання | `<Link to="/books">`, `<NavLink>` | `routerLink`, `routerLinkActive` |
| Параметри шляху | `useParams()` | `input()` + `withComponentInputBinding()` або `ActivatedRoute` |
| Параметри запиту | `useSearchParams()` | `input()` або `queryParamMap` |
| Програмна навігація | `useNavigate()` | `inject(Router).navigate(...)` |
| Захист маршрутів | Перевірка в компоненті-обгортці або `loader` | Гарди `canActivate`, `canMatch`, `canDeactivate` |
| Дані до рендеру | `loader` | `resolve` |
| Ліниве завантаження | `lazy` / `React.lazy` | `loadComponent`, `loadChildren` |

Головна відмінність — у React Router більшість можливостей реалізується «звичайними» компонентами і хуками, а в Angular маршрутизатор має вбудовані точки розширення (гарди, резолвери, стратегії), описані декларативно в конфігурації.

## Підсумки

- Маршрутизатор Angular змінює адресу через History API і рендерить компонент маршруту в `<router-outlet>` без перезавантаження сторінки. На сервері потрібен SPA fallback на `index.html`.
- Маршрути описуються масивом `Routes` і підключаються через `provideRouter(routes, ...features)`.
- Для посилань використовують `routerLink` (рядок або масив сегментів), для активного пункту — `routerLinkActive` з `exact` для кореня.
- З `withComponentInputBinding()` параметри шляху, запиту, `data` і резолверів потрапляють у `input()` з тією самою назвою. Компонент при зміні лише параметра **не перестворюється**, тому реагувати треба на зміну сигналу.
- Router обирає **перший** відповідний маршрут: конкретні шляхи — вище параметризованих, `'**'` — останнім, порожній `redirectTo` — з `pathMatch: 'full'`.
- Вкладені маршрути (`children`) рендеряться у вкладений `<router-outlet>`.
- Програмна навігація — `Router.navigate` / `navigateByUrl`, у гардах — `createUrlTree`.
- Гарди — функції: `canMatch`, `canActivate`, `canActivateChild`, `canDeactivate`. Вони не замінюють перевірок на сервері.
- `loadComponent` і `loadChildren` виносять сторінки в окремі чанки; `withPreloading` підвантажує їх у фоні.

## Контрольні питання

1. Чим клієнтська маршрутизація відрізняється від серверної? Навіщо серверу SPA fallback?
2. Що робить `<router-outlet>` і де Angular розміщує компонент маршруту?
3. Чому для навігації використовують `routerLink`, а не `href`? Що станеться зі станом застосунку при переході через `href`?
4. Навіщо `[routerLinkActiveOptions]="{ exact: true }"` для посилання на `/`?
5. Як отримати параметр `:id` у компоненті через `input()`? Що для цього потрібно увімкнути в `provideRouter`?
6. Чому при переході з `/books/1` на `/books/2` не можна обмежитися одноразовим завантаженням даних у конструкторі?
7. Чому маршрут `books/new` має стояти вище за `books/:id`, а `'**'` — останнім? Для чого `pathMatch: 'full'`?
8. Які значення може повертати гард і що означає кожне з них?
9. Чим `canMatch` відрізняється від `canActivate`? Що він дає для лінивих маршрутів?
10. Як працює `canDeactivate` і від чого він не захищає?
11. Чим `loadComponent` відрізняється від `loadChildren`? Як переконатися, що компонент справді завантажується ліниво?
12. Порівняйте ліниві маршрути і блок `@defer`.

## Домашнє завдання

1. Опишіть (текстом, у вигляді масиву `Routes`) маршрути для сайту онлайн-кінотеатру: головна, каталог фільмів з фільтром за жанром через параметр запиту, сторінка фільму, сторінка сеансів фільму як дочірній маршрут, кабінет (лише для авторизованих), адмін-панель (лінива, лише для адміністратора), сторінка 404. Біля кожного маршруту вкажіть, які гарди і чому ви застосували.
2. Напишіть функціональний гард `CanActivateFn`, який пропускає на маршрут лише в робочий час (з 9:00 до 18:00), а в інший час перенаправляє на `/closed`. Підказка: `new Date().getHours()` і `router.createUrlTree`.
3. Підготуйтеся до практичної 10: переконайтеся, що проєкт TaskFlow після пари 8 запускається (`ng serve`), завантажує завдання з DummyJSON і не має помилок у консолі. Закомітьте поточний стан.

**Що здати:** текстовий файл або `.ts`-файл з масивом маршрутів кінотеатру (завдання 1) і код гарду (завдання 2).
