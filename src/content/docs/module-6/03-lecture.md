---
title: "Зв'язування даних, директиви, пайпи"
description: "Усі види зв'язування даних в Angular — інтерполяція, прив'язки властивостей, атрибутів, класів, стилів і подій, двостороннє зв'язування; взаємодія компонентів через input/output/model; вбудований контроль потоку @if, @for, @switch, @defer; вбудовані й власні директиви та пайпи."
type: lecture
pair: 3
topic: 100
---

## Мета заняття

- Знати всі види зв'язування даних (data binding) в Angular і напрям руху даних у кожному з них.
- Розуміти різницю між властивістю DOM і атрибутом HTML; вміти прив'язувати класи і стилі.
- Обробляти події, отримувати об'єкт події `$event`, використовувати шаблонні змінні.
- Організовувати взаємодію компонентів через `input()`, `output()` і `model()`.
- Використовувати вбудований контроль потоку `@if`, `@for` (з `track`), `@switch` і мати уявлення про `@defer`.
- Розрізняти типи директив, використовувати вбудовані та створювати власні атрибутні директиви.
- Форматувати дані вбудованими пайпами і створювати власні пайпи.

## План лекції

1. Зв'язування даних: огляд.
2. Інтерполяція і вирази шаблону. `@let`.
3. Прив'язка властивостей, атрибутів, класів і стилів.
4. Прив'язка подій. Шаблонні змінні.
5. Двостороннє зв'язування.
6. Взаємодія компонентів: `input()`, `output()`, `model()`.
7. Вбудований контроль потоку: `@if`, `@for`, `@switch`, `@defer`.
8. Директиви: вбудовані і власні.
9. Пайпи: вбудовані і власні.

Приклад для лекції — каталог бібліотеки коледжу: список книжок, картка книжки, пошук, фільтр за жанром.

```ts title="src/app/models/book.ts"
export type Genre = 'it' | 'fiction' | 'science';

export interface Book {
  id: number;
  title: string;
  author: string;
  year: number;
  pages: number;
  price: number;        // ціна в гривнях
  available: boolean;   // чи є в наявності
  genre: Genre;
  addedAt: string;      // дата надходження, ISO
}
```

## 1. Зв'язування даних: огляд

**Зв'язування даних** (data binding) — механізм, який автоматично синхронізує дані компонента (поля класу, сигнали) з тим, що бачить користувач (DOM). Ви не пишете `document.querySelector(...).textContent = ...` — ви **декларативно** описуєте в шаблоні, що від чого залежить, а Angular сам оновлює DOM.

| Вид | Синтаксис | Напрям | Приклад |
|---|---|---|---|
| Інтерполяція | `{{ вираз }}` | клас → шаблон | `{{ book().title }}` |
| Прив'язка властивості | `[властивість]="вираз"` | клас → шаблон | `[src]="coverUrl"` |
| Прив'язка атрибута | `[attr.назва]="вираз"` | клас → шаблон | `[attr.aria-label]="label"` |
| Прив'язка класу | `[class.назва]="умова"` | клас → шаблон | `[class.active]="isActive()"` |
| Прив'язка стилю | `[style.властивість]="вираз"` | клас → шаблон | `[style.width.%]="progress()"` |
| Прив'язка події | `(подія)="інструкція"` | шаблон → клас | `(click)="borrow()"` |
| Двостороннє зв'язування | `[(властивість)]="поле"` | клас ⇄ шаблон | `[(ngModel)]="query"` |

Мнемоніка:

```text
[ ]   квадратні дужки  — дані ЙДУТЬ У шаблон        (як [властивість] — «вкласти»)
( )   круглі дужки     — події ВИХОДЯТЬ із шаблону  (як (виклик) функції)
[( )] «банан у коробці» (banana in a box) — обидва напрями одночасно
```

## 2. Інтерполяція і вирази шаблону. `@let`

**Інтерполяція** (interpolation) вставляє значення виразу в текст або в значення атрибута. Результат завжди перетворюється на **рядок**.

```html
<h3>{{ book.title }}</h3>
<p>{{ book.author }}, {{ book.year }} р.</p>
<p>Сторінок: {{ book.pages }} · Читати ≈ {{ book.pages / 30 }} год</p>
<img src="/covers/{{ book.id }}.jpg" alt="Обкладинка «{{ book.title }}»">
```

### Що можна писати у виразах шаблону

Вирази шаблону (template expressions) — це **підмножина** JavaScript/TypeScript:

| Можна | Не можна |
|---|---|
| Поля і методи компонента: `title`, `count()`, `format(x)` | Присвоєння `=`, `+=`, `++` (крім обробників подій) |
| Арифметика, порівняння, логічні оператори, тернарний оператор | `new`, `typeof` (у новіших версіях частково дозволено), `instanceof` |
| Безпечна навігація `book?.author` і `??` | Глобальні об'єкти: `window`, `document`, `console`, `Math` |
| Літерали масивів і об'єктів | Ключові слова `let`, `const`, `function`, `class` |
| Шаблонні рядки `` `${a} ${b}` `` (Angular 19.2+) | Побітові оператори `\|`, `&` (символ `\|` зайнятий пайпами) |

:::caution[Шаблон не бачить глобальних об'єктів]
`{{ Math.round(price) }}` не скомпілюється: у контексті шаблону є лише члени компонента. Обчислення виносять у клас (метод, `computed`) або використовують пайп: `{{ price | number:'1.0-0' }}`.
:::

Головні правила хорошого виразу шаблону:

1. **Швидкий.** Вирази перевіряються при кожному циклі виявлення змін. Важкі обчислення — у `computed()`.
2. **Без побічних ефектів.** Вираз не має нічого змінювати — лише читати.
3. **Простий.** Якщо вираз довший за рядок, виносьте його в клас.

### Безпечна навігація і значення за замовчуванням

```html
<!-- Якщо selected() — null, без ?. буде помилка "Cannot read properties of null" -->
<p>Обрано: {{ selected()?.title ?? 'нічого' }}</p>
```

### Локальні змінні шаблону: `@let`

Блок `@let` оголошує змінну, доступну нижче в тому самому шаблоні. Зручно, щоб не повторювати довгий вираз або виклик сигналу:

```html
@let b = book();
@let fullTitle = b.title + ' (' + b.year + ')';

<h3>{{ fullTitle }}</h3>
<p>{{ b.author }} · {{ b.pages }} с.</p>
```

Змінна `@let` доступна лише для читання і автоматично оновлюється, коли змінюються дані, з яких її обчислено.

## 3. Прив'язка властивостей, атрибутів, класів і стилів

### Властивість DOM і атрибут HTML — не одне й те саме

**Атрибут** (attribute) записаний у HTML-розмітці і задає *початкове* значення. **Властивість** (property) — поле JavaScript-об'єкта DOM-елемента, яке відображає *поточний* стан.

```html
<input value="Angular">
```

Тут атрибут `value="Angular"`. Якщо користувач надрукує «React», то `input.getAttribute('value')` усе ще поверне `'Angular'`, а властивість `input.value` — `'React'`.

Angular прив'язує **властивості**:

```html
<img [src]="coverUrl()" [alt]="book().title">
<button [disabled]="!book().available">Взяти книжку</button>
<input [value]="query()">
```

Без квадратних дужок значення трактується як **рядок**:

```html
<button disabled="false">...</button>   <!-- ❌ кнопка ВИМКНЕНА: атрибут присутній -->
<button [disabled]="false">...</button> <!-- ✅ кнопка активна: властивість = false -->
```

`[src]="url"` та `src="{{ url }}"` дають однаковий результат для рядків; для нерядкових значень (`boolean`, об'єкти) використовуйте лише `[ ]`.

### Прив'язка атрибута

Деякі атрибути HTML **не мають** відповідної властивості DOM: `aria-*`, `colspan` (властивість є, але з іншою назвою `colSpan`), `data-*`, атрибути SVG. Для них — префікс `attr.`:

```html
<button [attr.aria-label]="'Видалити ' + book().title" (click)="remove()">🗑</button>
<td [attr.colspan]="columns">Порожньо</td>
<li [attr.data-genre]="book().genre">...</li>
```

Якщо значення — `null` або `undefined`, Angular **видаляє** атрибут.

### Прив'язка класів

```html
<!-- Один клас за умовою -->
<article class="book" [class.book--unavailable]="!book().available">

<!-- Кілька класів об'єктом: ключ — клас, значення — умова -->
<article [class]="{ book: true, 'book--new': isNew(), 'book--it': book().genre === 'it' }">

<!-- Рядок або масив -->
<span [class]="'badge badge--' + book().genre"></span>
```

Статичний `class="book"` і динамічні `[class.x]` **поєднуються**: Angular додає і прибирає лише свої класи, не чіпаючи статичні.

### Прив'язка стилів

```html
<!-- Окрема властивість -->
<div class="progress" [style.width.%]="readPercent()"></div>
<p [style.color]="book().available ? 'green' : 'gray'">...</p>

<!-- Одиниця виміру в назві: .px, .%, .em, .rem -->
<img [style.height.px]="coverSize">

<!-- Кілька властивостей об'єктом -->
<div [style]="{ 'font-weight': isNew() ? 700 : 400, opacity: book().available ? 1 : 0.5 }"></div>
```

:::tip[Класи краще за стилі]
Прив'язуйте **класи**, а оформлення описуйте в SCSS. `[style]` доречний лише для справді динамічних значень — ширини прогрес-бару, позиції, кольору з даних.
:::

## 4. Прив'язка подій. Шаблонні змінні

### Синтаксис

```html
<button (click)="borrow()">Взяти</button>
<button (click)="toggleFavorite(book().id)">♥</button>
<input (focus)="hint.set(true)" (blur)="hint.set(false)">
```

У круглих дужках — назва DOM-події **без** префікса `on`: `click`, `input`, `change`, `submit`, `keydown`, `mouseenter`. Праворуч — **інструкція** (template statement): виклик методу або просте присвоєння сигналу.

:::caution[Відмінність від React]
У React в `onClick` передають **функцію**: `onClick={() => borrow(id)}`. В Angular праворуч від `(click)` пишуть **код, що виконається**: `(click)="borrow(id)"`. Тут `borrow(id)` не викликається під час рендеру — Angular сам обгортає інструкцію у функцію-обробник.
:::

### Об'єкт події `$event`

```html
<input (input)="onSearch($event)">
```

```ts
protected onSearch(event: Event): void {
  const value = (event.target as HTMLInputElement).value;
  this.query.set(value);
}
```

### Фільтри клавіш

Angular дозволяє вказати клавішу прямо в назві події:

```html
<input (keydown.enter)="search()" (keydown.escape)="clear()">
<textarea (keydown.control.enter)="send()"></textarea>
```

### Шаблонні змінні `#ref`

**Шаблонна змінна** (template reference variable) — посилання на DOM-елемент або компонент у межах шаблону:

```html
<input #searchBox placeholder="Назва або автор" (keydown.enter)="query.set(searchBox.value)">
<button (click)="query.set(searchBox.value); searchBox.focus()">Шукати</button>
```

`searchBox` — це сам `HTMLInputElement`, тому доступні `value`, `focus()` тощо. Так можна обійтися без `$event.target` і приведення типів.

## 5. Двостороннє зв'язування

**Двостороннє зв'язування** (two-way binding) одночасно передає значення в елемент і отримує зміни назад. Синтаксис «банан у коробці» `[( )]` — це скорочення для пари прив'язок:

```html
<!-- Запис -->
<input [(ngModel)]="query">

<!-- Що він означає -->
<input [ngModel]="query" (ngModelChange)="query = $event">
```

Директива `ngModel` входить до пакета форм, тому компонент має імпортувати `FormsModule`:

```ts title="src/app/book-search/book-search.ts"
import { Component, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-book-search',
  imports: [FormsModule],
  template: `
    <input [(ngModel)]="query" placeholder="Пошук...">
    <p>Ви шукаєте: «{{ query() }}»</p>
  `,
})
export class BookSearch {
  protected readonly query = signal('');
}
```

Зверніть увагу: у `[(ngModel)]` передаємо **сам сигнал** `query` (без дужок) — Angular сам читатиме і записуватиме його значення. Формам (шаблонним і реактивним) присвячена лекція 5.

## 6. Взаємодія компонентів: `input()`, `output()`, `model()`

### Вхідні дані: `input()`

```ts title="src/app/book-card/book-card.ts"
import { Component, booleanAttribute, input } from '@angular/core';
import { Book } from '../models/book';

@Component({
  selector: 'app-book-card',
  templateUrl: './book-card.html',
})
export class BookCard {
  readonly book = input.required<Book>();                 // обов'язковий
  readonly showPrice = input(true);                       // необов'язковий, за замовчуванням true
  readonly compact = input(false, { transform: booleanAttribute }); // <app-book-card compact />
}
```

```html
<app-book-card [book]="b" [showPrice]="false" compact />
```

- `input()` повертає **сигнал лише для читання** — дочірній компонент не може змінити вхідні дані (як пропси в React);
- `transform: booleanAttribute` дозволяє писати атрибут без значення: `compact` замість `[compact]="true"`;
- опція `alias` задає інше зовнішнє ім'я: `input(0, { alias: 'bookId' })`.

### Події: `output()`

```ts
import { output } from '@angular/core';

export class BookCard {
  readonly book = input.required<Book>();
  readonly borrow = output<number>();     // подія з id книжки

  protected onBorrowClick(): void {
    this.borrow.emit(this.book().id);
  }
}
```

```html title="батьківський шаблон"
<app-book-card [book]="b" (borrow)="handleBorrow($event)" />
```

`$event` у батьківському обробнику — це значення, передане в `emit()` (тут — `number`).

```text
BookList ──[book]="b"─────────────► BookCard      (дані вниз через input)
BookList ◄──(borrow)="handle($event)"── BookCard  (подія вгору через output)
```

### Двостороннє зв'язування власного компонента: `model()`

`model()` — це вхід, який дочірній компонент **може змінювати**, і зміна автоматично повертається батькові:

```ts title="src/app/rating/rating.ts"
import { Component, model } from '@angular/core';

@Component({
  selector: 'app-rating',
  template: `
    @for (star of [1, 2, 3, 4, 5]; track star) {
      <button type="button" (click)="value.set(star)">{{ star <= value() ? '★' : '☆' }}</button>
    }
  `,
})
export class Rating {
  readonly value = model(0);
}
```

```html title="батьківський шаблон"
<app-rating [(value)]="myRating" />
<p>Ваша оцінка: {{ myRating() }}</p>
```

Тут `myRating` — сигнал у батьківському компоненті. Клік по зірці змінює `value` в `Rating`, і батьківський `myRating` оновлюється автоматично.

| Функція | Хто змінює | Синтаксис у батька | Аналог у React |
|---|---|---|---|
| `input()` | Лише батько | `[book]="b"` | Пропс |
| `output()` | — (подія) | `(borrow)="f($event)"` | Колбек-пропс `onBorrow` |
| `model()` | Батько і дитина | `[(value)]="sig"` | Пара `value` + `onChange` |

## 7. Вбудований контроль потоку: `@if`, `@for`, `@switch`, `@defer`

З Angular 17 шаблони мають **вбудований синтаксис блоків** (built-in control flow) — він не потребує імпортів і працює швидше за старі структурні директиви.

### `@if`

```html
@if (books().length === 0) {
  <p>Каталог порожній.</p>
} @else if (filtered().length === 0) {
  <p>Нічого не знайдено за запитом «{{ query() }}».</p>
} @else {
  <p>Знайдено книжок: {{ filtered().length }}</p>
}
```

Результат умови можна зберегти в змінну через `as`:

```html
@if (selectedBook(); as book) {
  <h2>{{ book.title }}</h2>
}
```

### `@for`

```html
<ul>
  @for (book of filtered(); track book.id; let i = $index, last = $last) {
    <li [class.last]="last">{{ i + 1 }}. {{ book.title }} — {{ book.author }}</li>
  } @empty {
    <li>Книжок немає</li>
  }
</ul>
```

- `track` — **обов'язковий**. Вираз має унікально ідентифікувати елемент: зазвичай `item.id`. Для масивів примітивів без дублікатів — `track item`; `track $index` — лише для статичних списків, які не змінюють порядок.
- Контекстні змінні: `$index`, `$first`, `$last`, `$even`, `$odd`, `$count`. Перейменувати: `let i = $index`.
- `@empty` — показується, коли колекція порожня.

:::note[Навіщо track]
Коли масив змінюється (фільтр, сортування, нова книжка), Angular за значенням `track` визначає, які DOM-елементи можна **повторно використати**, а які — створити чи видалити. Без правильного `track` Angular перестворює весь список: зникає фокус у полях, «збиваються» анімації, падає продуктивність. Це той самий принцип, що й `key` у React.
:::

### `@switch`

```html
@switch (book().genre) {
  @case ('it') { <span class="badge">💻 IT</span> }
  @case ('science') { <span class="badge">🔬 Наука</span> }
  @default { <span class="badge">📖 Художня</span> }
}
```

Порівняння відбувається через `===`. «Провалювання» до наступного `@case`, як у `switch` JavaScript без `break`, немає.

### `@defer` — відкладене завантаження частини шаблону

```html
@defer (on viewport) {
  <app-book-reviews [bookId]="book().id" />
} @placeholder {
  <p>Відгуки з'являться, коли ви прокрутите сторінку</p>
} @loading (minimum 300ms) {
  <p>Завантаження відгуків...</p>
}
```

Код компонента `BookReviews` винесеться в **окремий файл** і завантажиться лише тоді, коли спрацює **тригер**: `on viewport` (елемент з'явився на екрані), `on interaction` (клік), `on hover`, `on idle` (браузер вільний — за замовчуванням), `on timer(2s)`, `when умова`. Так зменшується початковий розмір бандла.

### Старий синтаксис: структурні директиви

У коді до Angular 17 ви побачите **структурні директиви** із зірочкою:

| Старий синтаксис | Новий синтаксис |
|---|---|
| `<p *ngIf="books.length === 0">Порожньо</p>` | `@if (books.length === 0) { <p>Порожньо</p> }` |
| `<p *ngIf="user; else guest">` + `<ng-template #guest>` | `@if (user) { ... } @else { ... }` |
| `<li *ngFor="let b of books; trackBy: trackById">` | `@for (b of books; track b.id) { <li> }` |
| `<div [ngSwitch]="x"><p *ngSwitchCase="'a'">` | `@switch (x) { @case ('a') { <p> } }` |

Директиви `NgIf`, `NgFor`, `NgSwitch` з Angular 20 **застарілі** (deprecated). Для переведення старого проєкту є автоматична міграція: `ng generate @angular/core:control-flow`.

## 8. Директиви: вбудовані і власні

**Директива** (directive) — клас, що додає поведінку до елемента шаблону. Angular розрізняє три види:

| Вид | Що робить | Приклади |
|---|---|---|
| **Компонент** | Директива з власним шаблоном | `<app-book-card>` |
| **Атрибутна директива** | Змінює вигляд або поведінку існуючого елемента | `ngModel`, `routerLink`, `NgClass`, власні `appHighlight` |
| **Структурна директива** | Додає або видаляє елементи DOM | `*ngIf`, `*ngFor` (застарілі — їх замінив контроль потоку) |

### Вбудовані атрибутні директиви

```ts
import { NgClass, NgStyle } from '@angular/common';
```

```html
<article [ngClass]="{ 'book--new': isNew(), 'book--unavailable': !book().available }"></article>
<div [ngStyle]="{ 'border-color': genreColor() }"></div>
```

Сучасна документація радить замість них використовувати прямі прив'язки `[class]` і `[style]` з розділу 3: вони вміють те саме, працюють швидше і не потребують імпорту. `NgClass`/`NgStyle` ви зустрінете переважно в старому коді.

### Власна атрибутна директива

Створимо директиву, що підсвічує елемент під курсором. Генерування:

```bash
ng generate directive directives/highlight
```

```ts title="src/app/directives/highlight.ts"
import { Directive, input, signal } from '@angular/core';

@Directive({
  selector: '[appHighlight]',          // атрибутний селектор: спрацює на будь-якому елементі з атрибутом appHighlight
  host: {
    '(mouseenter)': 'active.set(true)',  // слухачі подій на елементі-«господарі»
    '(mouseleave)': 'active.set(false)',
    '[style.backgroundColor]': 'active() ? (color() || defaultColor) : null', // прив'язка стилю
    '[style.transition]': '"background-color 0.2s"',
  },
})
export class Highlight {
  /** Колір підсвічування. Передається через саму назву директиви. */
  readonly color = input('', { alias: 'appHighlight' });
  protected readonly defaultColor = '#fff3bf';
  protected readonly active = signal(false);
}
```

Використання (не забудьте додати `Highlight` в `imports` компонента):

```html
<li appHighlight>Колір за замовчуванням</li>
<li appHighlight="#dbeafe">Блакитне підсвічування</li>
<li [appHighlight]="favoriteColor()">Колір із сигналу</li>
```

Розберімо:

- **`selector: '[appHighlight]'`** — квадратні дужки в селекторі означають «атрибут» (як у CSS). Префікс `app` захищає від конфлікту зі стандартними атрибутами HTML;
- **`host`** — прив'язки й обробники, що застосовуються до елемента, на який навішено директиву (host element). Це сучасна заміна декораторів `@HostListener` і `@HostBinding`;
- **`alias: 'appHighlight'`** — вхід має те саме ім'я, що й директива, тому значення можна передати прямо: `appHighlight="#dbeafe"`;
- `<li appHighlight>` без значення передає **порожній рядок** `''`, тому в прив'язці використано `color() || defaultColor`.

Директива може також отримати доступ до самого DOM-елемента через `ElementRef`:

```ts
import { Directive, ElementRef, afterNextRender, inject } from '@angular/core';

@Directive({ selector: '[appAutofocus]' })
export class Autofocus {
  private readonly el = inject<ElementRef<HTMLElement>>(ElementRef);

  constructor() {
    // Пряма робота з DOM — лише коли немає декларативного способу.
    // afterNextRender виконає код після того, як елемент з'явиться в DOM.
    afterNextRender(() => this.el.nativeElement.focus());
  }
}
```

:::tip[Коли писати директиву, а коли компонент]
**Компонент** — коли потрібна власна розмітка (картка, кнопка з іконкою, модальне вікно). **Директива** — коли треба додати поведінку до *будь-якого* існуючого елемента, не змінюючи його розмітки: підсвічування, автофокус, підказка, перевірка прав доступу, підсвічування прострочених завдань.
:::

## 9. Пайпи: вбудовані і власні

**Пайп** (pipe) — функція перетворення значення **для відображення** в шаблоні. Записується через вертикальну риску:

```html
{{ значення | назваПайпа }}
{{ значення | назваПайпа:параметр1:параметр2 }}
{{ значення | пайп1 | пайп2 }}       <!-- ланцюжок: зліва направо -->
```

Пайп **не змінює** дані в компоненті — лише те, як вони виглядають.

### Вбудовані пайпи

Усі вони імпортуються з `@angular/common` і додаються в `imports` компонента: `imports: [DatePipe, CurrencyPipe, UpperCasePipe]`.

| Пайп | Призначення | Приклад | Результат |
|---|---|---|---|
| `date` | Форматування дати | `{{ '2026-12-01' \| date:'d MMMM y' }}` | 1 грудня 2026 |
| `uppercase` | Верхній регістр | `{{ 'angular' \| uppercase }}` | ANGULAR |
| `lowercase` | Нижній регістр | `{{ 'TaskFlow' \| lowercase }}` | taskflow |
| `titlecase` | Кожне слово з великої | `{{ 'clean code' \| titlecase }}` | Clean Code |
| `currency` | Грошова сума | `{{ 450 \| currency:'UAH':'symbol-narrow' }}` | 450,00 ₴ |
| `number` | Число з форматом | `{{ 3.14159 \| number:'1.0-2' }}` | 3,14 |
| `percent` | Відсоток | `{{ 0.756 \| percent }}` | 76% |
| `slice` | Частина рядка/масиву | `{{ books \| slice:0:3 }}` | перші 3 елементи |
| `json` | Об'єкт як JSON (налагодження) | `{{ book \| json }}` | `{ "id": 1, ... }` |
| `keyvalue` | Об'єкт → масив пар для `@for` | `@for (p of obj \| keyvalue; track p.key)` | — |
| `i18nPlural` | Відмінювання за числом | див. нижче | 5 книжок |
| `async` | Значення Promise/Observable | `{{ data$ \| async }}` | — (лекція 7) |

Формат `number:'1.0-2'` читається як `мінЦілих.мінДробових-максДробових`: щонайменше 1 цифра до коми, від 0 до 2 після.

Формати дати: `'shortDate'` (1.12.26), `'longDate'` (1 грудня 2026 р.), `'d MMMM y'`, `'dd.MM.yyyy'` (01.12.2026), `'HH:mm'` (14:30), `'EEEE'` (вівторок).

### Українська локаль

За замовчуванням Angular форматує дати й числа за правилами `en-US` (December 1, 2026; 3.14). Щоб отримати українські назви місяців і кому як десятковий роздільник, зареєструйте локаль у `app.config.ts`:

```ts title="src/app/app.config.ts"
import { ApplicationConfig, LOCALE_ID } from '@angular/core';
import { registerLocaleData } from '@angular/common';
import localeUk from '@angular/common/locales/uk';

registerLocaleData(localeUk);

export const appConfig: ApplicationConfig = {
  providers: [
    { provide: LOCALE_ID, useValue: 'uk' },
    // ...інші провайдери
  ],
};
```

Тепер `date`, `number`, `currency`, `percent` автоматично використовують українські правила.

### Відмінювання: `i18nPlural`

В українській мові форма слова залежить від числа: 1 книжк**а**, 2 книжк**и**, 5 книж**ок**. Пайп `i18nPlural` бере правила з локалі:

```ts
protected readonly bookForms = {
  '=0': 'немає книжок',
  one: '# книжка',
  few: '# книжки',
  many: '# книжок',
  other: '# книжки',
};
```

```html
<p>У кошику {{ cart().length | i18nPlural: bookForms }}</p>
<!-- 1 → «1 книжка», 3 → «3 книжки», 11 → «11 книжок», 0 → «немає книжок» -->
```

Символ `#` замінюється на число.

### Власний пайп

Створимо пайп, що перетворює кількість сторінок на орієнтовний час читання:

```bash
ng generate pipe pipes/reading-time
```

```ts title="src/app/pipes/reading-time-pipe.ts"
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'readingTime' })
export class ReadingTimePipe implements PipeTransform {
  /**
   * @param pages кількість сторінок
   * @param pagesPerHour швидкість читання (за замовчуванням 30 с/год)
   */
  transform(pages: number, pagesPerHour = 30): string {
    const hours = pages / pagesPerHour;
    if (hours < 1) {
      return `≈ ${Math.round(hours * 60)} хв`;
    }
    return `≈ ${Math.round(hours)} год`;
  }
}
```

```html
<p>{{ book().pages | readingTime }}</p>          <!-- 320 → «≈ 11 год» -->
<p>{{ book().pages | readingTime:60 }}</p>       <!-- 320 → «≈ 5 год» -->
```

- `name` — ім'я, за яким пайп викликається в шаблоні (camelCase);
- метод `transform` отримує значення ліворуч від `|` першим аргументом, а параметри після `:` — наступними;
- інтерфейс `PipeTransform` гарантує правильну сигнатуру.

### Чисті і нечисті пайпи

За замовчуванням пайп **чистий** (pure): Angular викликає `transform` повторно, лише коли змінилося вхідне значення (для об'єктів і масивів — **посилання** на них). Тому пайпи дуже дешеві.

```ts
// Якщо змінити масив «на місці» — чистий пайп цього не помітить:
this.books().push(newBook);                        // ❌ посилання те саме
this.books.update(list => [...list, newBook]);     // ✅ новий масив — пайп перерахує
```

Нечистий пайп (`@Pipe({ name: '...', pure: false })`) викликається **при кожному** циклі виявлення змін — використовуйте його лише за крайньої потреби. Для фільтрації і сортування списків краще підходить `computed()` у компоненті, ніж пайп.

:::note[Пайп чи computed]
**Пайп** — для форматування, яке повторюється в різних компонентах (дата, ціна, час читання, назва пріоритету). **`computed`** — для обчислень, специфічних для одного компонента (відфільтрований список, сума кошика).
:::

## Підсумки

- **Зв'язування даних** синхронізує клас і шаблон декларативно: `{{ }}` і `[ ]` — дані в шаблон, `( )` — події з шаблону, `[( )]` — в обидва боки.
- Angular прив'язує **властивості DOM**, а не атрибути. Для атрибутів без властивостей — `[attr.x]`; для класів і стилів — `[class.x]`, `[style.x]`.
- Обробники подій пишуть як інструкції: `(click)="save(id)"`; `$event` — об'єкт події; фільтри клавіш — `(keydown.enter)`; шаблонні змінні `#ref` дають доступ до елемента.
- **`input()`** — дані від батька, **`output()`** — події батькові, **`model()`** — двостороннє зв'язування власного компонента.
- **`@if`, `@for` (з обов'язковим `track`), `@switch`** замінили застарілі `*ngIf`, `*ngFor`, `*ngSwitch`; **`@defer`** відкладає завантаження частини шаблону.
- **Директиви** додають поведінку елементам. Власна атрибутна директива — клас з `@Directive`, атрибутним селектором і властивістю `host`.
- **Пайпи** форматують значення для показу; для української локалі реєструють `localeUk` і `LOCALE_ID`. Власний пайп — клас з `@Pipe` і методом `transform`. Пайпи за замовчуванням чисті.

## Контрольні питання

1. Назвіть усі види зв'язування даних в Angular і вкажіть напрям руху даних для кожного.
2. Чим властивість DOM відрізняється від атрибута HTML? Чому `<button disabled="false">` вимкне кнопку?
3. Коли потрібна прив'язка `[attr.x]`? Наведіть два приклади.
4. Як додати клас `done` до елемента лише для виконаних завдань? Запишіть два способи.
5. Чим обробник події в Angular `(click)="remove(id)"` відрізняється від React-запису `onClick={() => remove(id)}`?
6. Що таке «банан у коробці»? На яку пару прив'язок розгортається `[(ngModel)]="query"`?
7. Чим `input()`, `output()` і `model()` відрізняються між собою?
8. Для чого в `@for` потрібен `track`? Які контекстні змінні доступні в `@for`?
9. Які три види директив існують в Angular? Чим атрибутна директива відрізняється від компонента?
10. Для чого у метаданих директиви використовують властивість `host`?
11. Як підключити українську локаль, щоб пайп `date` виводив назви місяців українською?
12. Що таке чистий пайп? Чому чистий пайп не помітить `array.push(...)`?

## Домашнє завдання

1. Створіть компонент `BookCard` з входами `book` (обов'язковий) і `showPrice` (за замовчуванням `true`) та подією `borrow`. У картці: назва, автор (`titlecase`), рік, ціна (`currency` у гривнях), час читання (власний пайп `readingTime`), клас `book--unavailable` для відсутніх книжок, вимкнена кнопка «Взяти» для них.
2. Створіть директиву `appAutofocus` з розділу 8 і застосуйте її до поля пошуку.
3. Виведіть список з 5 книжок через `@for` з нумерацією (`$index`), виділенням кожного парного рядка (`$even`) і блоком `@empty`. Додайте `@switch` для іконки жанру.
4. Для бажаючих: створіть компонент `Rating` з `model()` і перевірте двостороннє зв'язування з батьківським сигналом.

**Що здати:** код компонентів, директиви і пайпа (окремий Angular-проєкт або [StackBlitz](https://stackblitz.com)) і скриншот результату.
