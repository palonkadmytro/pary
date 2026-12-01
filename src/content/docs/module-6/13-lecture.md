---
title: "Unit testing, структура проєкту"
description: "Навіщо потрібні автоматизовані тести і що таке піраміда тестування; інструменти Angular (Vitest, історія Karma і Jasmine), анатомія тесту, моки, TestBed і ComponentFixture, тестування пайпів, компонентів, сервісів і HTTP-запитів через HttpTestingController, покриття коду, а також структура і домовленості великого Angular-проєкту."
type: lecture
pair: 13
topic: 110
---

## Мета заняття

- Зрозуміти, навіщо писати автоматизовані тести, і розрізняти unit-, інтеграційні та end-to-end тести.
- Знати інструменти тестування в Angular: Vitest у нових проєктах, Jasmine і Karma у старих, і чому Karma застаріла.
- Засвоїти анатомію тесту: `describe`, `it`, `expect`, `beforeEach`, патерн Arrange–Act–Assert, моки та шпигуни.
- Навчитися тестувати чисті функції і пайпи без TestBed, а компоненти й сервіси — з TestBed.
- Вміти тестувати HTTP-запити за допомогою `HttpTestingController`.
- Розуміти метрики покриття коду і не перетворювати їх на самоціль.
- Знати типову структуру Angular-проєкту, домовленості щодо назв і організації файлів.

## План лекції

1. Навіщо тестувати. Піраміда тестування.
2. Інструменти тестування в Angular.
3. Анатомія тесту. Матчери. Моки й шпигуни.
4. Тестування без TestBed: функції, пайпи, прості сервіси.
5. TestBed і тестування компонентів.
6. Тестування сервісів із залежностями і HTTP-запитів.
7. Асинхронність, таймери, маршрутизація.
8. Покриття коду.
9. Структура Angular-проєкту і домовленості.

Приклад для лекції — застосунок «Бібліотека»: картка книги `BookCard`, пайп `ReadingTimePipe`, сервіс `BookService`.

## 1. Навіщо тестувати. Піраміда тестування

Поки застосунок маленький, його можна перевірити руками: відкрити сторінку, клацнути кнопку, подивитися результат. Але з кожним новим компонентом таких перевірок стає більше, і зрештою ніхто не перевіряє все після кожної зміни. Помилка в пайпі форматування дат може «тихо» зламати п'ять сторінок, про які ви навіть не думали.

**Автоматизований тест** — це код, який запускає ваш код і перевіряє, що результат відповідає очікуванню. Тести дають:

- **захист від регресій** (regression) — коли нова зміна ламає те, що вже працювало;
- **сміливість рефакторингу** — можна переписати компонент і за секунди переконатися, що поведінка не змінилася;
- **документацію** — тест показує, як саме використовувати функцію чи компонент;
- **кращий дизайн** — код, який важко протестувати, зазвичай погано розділений на частини.

### Піраміда тестування

```text
            ▲  повільні, дорогі, крихкі
           ╱ ╲
          ╱E2E╲          5–10 %  весь застосунок у справжньому браузері
         ╱─────╲                 (Playwright, Cypress)
        ╱ Інтегр.╲       15–25 % кілька частин разом: компонент + сервіс + шаблон
       ╱──────────╲
      ╱    Unit    ╲     70–80 % одна функція, пайп, сервіс, компонент окремо
     ╱──────────────╲
            ▼  швидкі, дешеві, стабільні
```

| Рівень | Що перевіряє | Швидкість | Приклад |
|---|---|---|---|
| **Unit** (модульний) | Одну одиницю коду ізольовано від решти | Мілісекунди | Пайп повертає «2 год 30 хв» для 150 хвилин |
| **Інтеграційний** (integration) | Взаємодію кількох частин | Десятки мілісекунд | Сторінка зі списком показує книги, які повернув сервіс |
| **E2E** (end-to-end, наскрізний) | Сценарій користувача в справжньому браузері з реальним бекендом | Секунди | Увійти, знайти книгу, додати в обране |

У Angular межа між unit та інтеграційними тестами компонентів розмита: тест компонента через TestBed зазвичай рендерить шаблон разом із дочірніми компонентами та пайпами. Тому часто кажуть просто «тести компонентів». Сьогодні зосередимося на нижніх рівнях піраміди; E2E-тести згадаємо наприкінці.

## 2. Інструменти тестування в Angular

Тест-раннер (test runner) знаходить файли тестів, запускає їх і показує результат. Бібліотека тверджень (assertion library) надає функції на кшталт `expect(...).toBe(...)`.

| Інструмент | Роль | Статус |
|---|---|---|
| **Jasmine** | Фреймворк тестів і тверджень (`describe`, `it`, `expect`) | Використовувався за замовчуванням багато років; трапляється в більшості наявних проєктів |
| **Karma** | Запускав тести Jasmine у справжньому браузері | **Застарів** (deprecated з 2023 р.), не розвивається; Angular поступово відмовився від нього |
| **Jest** | Популярний раннер з екосистеми React | В Angular мав експериментальну підтримку, яку згодом прибрали на користь Vitest |
| **Vitest** | Сучасний раннер на основі Vite: швидкий, з режимом спостереження і вбудованим покриттям | **За замовчуванням у нових проєктах Angular 21+** |

Хороша новина: синтаксис `describe` / `it` / `expect` / `beforeEach` у Jasmine і Vitest **однаковий**, тож більшість тестів переноситься без змін. Відрізняються переважно моки (`jasmine.createSpy` проти `vi.fn`) і деякі матчери.

### Як це влаштовано в новому проєкті

Команда `ng new` у сучасних версіях створює:

- в `angular.json` для проєкту ціль `test` з білдером `@angular/build:unit-test`;
- в `package.json` залежності `vitest` і `jsdom` (у `devDependencies`);
- файл `tsconfig.spec.json` з типами `vitest/globals` — тому `describe`, `it`, `expect` доступні без імпорту;
- поруч із кожним згенерованим компонентом, сервісом чи пайпом — файл `*.spec.ts`.

```bash
ng test                    # запустити тести; у терміналі — режим спостереження (watch)
ng test --watch=false      # один прогін (так запускають у CI)
ng test --coverage         # з підрахунком покриття коду
```

**jsdom** — реалізація DOM на JavaScript, що працює в Node.js без справжнього браузера. Тести стартують дуже швидко, але jsdom не вміє рахувати розміри елементів і не малює сторінку. Якщо тест справді потребує браузера, Vitest можна запустити в браузерному режимі (browser mode) — це налаштовується окремо.

:::note[Якщо проєкт ще на Karma]
Ознаки: файл `karma.conf.js` або білдер `@angular/build:karma` в `angular.json`, залежності `karma*` і `jasmine-core` у `package.json`. Тести такого проєкту запускаються тією ж командою `ng test`, але відкривають браузер; покриття вмикається прапорцем `--code-coverage`. Усе, що ми розглядаємо далі, працює і там, крім `vi.*` — замість них використовуйте `jasmine.createSpy()` і `spyOn()`.
:::

## 3. Анатомія тесту. Матчери. Моки й шпигуни

### Структура файлу

```ts title="src/app/utils/slugify.spec.ts"
import { slugify } from './slugify';

describe('slugify', () => {
  // Група тестів — зазвичай одна на функцію/клас

  it('переводить у нижній регістр і замінює пробіли дефісами', () => {
    // Окремий сценарій: «it (воно) переводить…»
    expect(slugify('Clean Code')).toBe('clean-code');
  });

  it('прибирає зайві пробіли на краях', () => {
    expect(slugify('  Refactoring  ')).toBe('refactoring');
  });
});
```

- `describe(назва, fn)` — група тестів; групи можна вкладати;
- `it(назва, fn)` (або синонім `test`) — один тестовий сценарій. Назву пишуть так, щоб разом з `describe` вона читалася як речення;
- `expect(фактичне).матчер(очікуване)` — твердження. Якщо воно хибне, тест падає з поясненням, що очікувалося і що отримано.

### Патерн Arrange–Act–Assert

Добре структурований тест складається з трьох частин:

```ts
it('додає книгу в обране', () => {
  // Arrange (підготовка): створюємо об'єкт і вихідні дані
  const favorites = new FavoritesStore();
  const book = { id: 7, title: 'Кобзар' };

  // Act (дія): виконуємо те, що перевіряємо
  favorites.add(book);

  // Assert (перевірка): порівнюємо результат з очікуванням
  expect(favorites.has(7)).toBe(true);
  expect(favorites.count()).toBe(1);
});
```

Один тест — одна поведінка. Якщо назва тесту містить «і ще перевіряє…», його варто розбити.

### Підготовка і прибирання

```ts
describe('FavoritesStore', () => {
  let store: FavoritesStore;

  beforeEach(() => {
    store = new FavoritesStore(); // новий об'єкт перед КОЖНИМ тестом
  });

  afterEach(() => {
    localStorage.clear(); // прибирання після кожного тесту
  });

  it('спочатку порожній', () => {
    expect(store.count()).toBe(0);
  });
});
```

Тести мають бути **незалежними**: порядок їх запуску не повинен впливати на результат. Тому спільний стан створюють у `beforeEach`, а не один раз на весь файл. Є також `beforeAll` / `afterAll` — один раз на групу, для дорогої підготовки.

### Основні матчери

| Матчер | Що перевіряє | Приклад |
|---|---|---|
| `toBe(x)` | Строга рівність `===` (примітиви, те саме посилання) | `expect(sum).toBe(4)` |
| `toEqual(x)` | Глибока рівність вмісту об'єктів і масивів | `expect(book).toEqual({ id: 1, title: 'A' })` |
| `toBeTruthy()` / `toBeFalsy()` | Істинність / хибність | `expect(el).toBeTruthy()` |
| `toBeNull()` / `toBeUndefined()` | `null` / `undefined` | `expect(error()).toBeNull()` |
| `toContain(x)` | Елемент у масиві або підрядок у рядку | `expect(text).toContain('Кобзар')` |
| `toHaveLength(n)` | Довжина масиву чи рядка (Vitest) | `expect(items).toHaveLength(3)` |
| `toBeGreaterThan(n)` | Порівняння чисел | `expect(total).toBeGreaterThan(0)` |
| `toThrow()` | Функція кидає виняток | `expect(() => parse('')).toThrow()` |
| `toHaveBeenCalled()` / `toHaveBeenCalledWith(...)` | Мок був викликаний (з аргументами) | `expect(spy).toHaveBeenCalledWith(7)` |
| `.not` | Заперечення будь-якого матчера | `expect(list).not.toContain(7)` |

:::caution[toBe чи toEqual]
`expect({ id: 1 }).toBe({ id: 1 })` **упаде**: це два різні об'єкти. Для порівняння вмісту об'єктів і масивів використовуйте `toEqual`.
:::

### Моки і шпигуни

Unit-тест має перевіряти **одну** одиницю коду. Якщо компонент залежить від сервісу, що ходить у мережу, ми підмінюємо сервіс **моком** (mock) — простим об'єктом, поведінку якого контролює тест. **Шпигун** (spy) — функція, яка запам'ятовує, скільки разів і з якими аргументами її викликали.

```ts
// Vitest
const onSelect = vi.fn();                       // порожня функція-шпигун
const getAll = vi.fn().mockReturnValue(of([])); // шпигун, що повертає значення
vi.spyOn(window, 'confirm').mockReturnValue(true); // підміна наявного методу

onSelect(7);
expect(onSelect).toHaveBeenCalledTimes(1);
expect(onSelect).toHaveBeenCalledWith(7);
```

| Дія | Vitest | Jasmine |
|---|---|---|
| Створити шпигуна | `vi.fn()` | `jasmine.createSpy()` |
| Повернути значення | `.mockReturnValue(x)` | `.and.returnValue(x)` |
| Підмінити реалізацію | `.mockImplementation(fn)` | `.and.callFake(fn)` |
| Шпигувати за методом | `vi.spyOn(obj, 'method')` | `spyOn(obj, 'method')` |
| Фальшиві таймери | `vi.useFakeTimers()` | `jasmine.clock().install()` |

## 4. Тестування без TestBed: функції, пайпи, прості сервіси

Найпростіші й найшвидші тести — для коду, який не залежить від Angular. Чисті функції, валідатори, пайпи без залежностей можна створювати звичайним `new`.

```ts title="src/app/pipes/reading-time-pipe.ts"
import { Pipe, PipeTransform } from '@angular/core';

/** 150 → «2 год 30 хв», 45 → «45 хв» */
@Pipe({ name: 'readingTime' })
export class ReadingTimePipe implements PipeTransform {
  transform(minutes: number | null | undefined): string {
    if (minutes == null || minutes <= 0) return '—';
    const h = Math.floor(minutes / 60);
    const m = minutes % 60;
    if (h === 0) return `${m} хв`;
    return m === 0 ? `${h} год` : `${h} год ${m} хв`;
  }
}
```

```ts title="src/app/pipes/reading-time-pipe.spec.ts"
import { ReadingTimePipe } from './reading-time-pipe';

describe('ReadingTimePipe', () => {
  const pipe = new ReadingTimePipe();

  it('показує лише хвилини, якщо менше години', () => {
    expect(pipe.transform(45)).toBe('45 хв');
  });

  it('показує години і хвилини', () => {
    expect(pipe.transform(150)).toBe('2 год 30 хв');
  });

  it('не показує «0 хв» для цілих годин', () => {
    expect(pipe.transform(120)).toBe('2 год');
  });

  it('повертає прочерк для порожніх і некоректних значень', () => {
    expect(pipe.transform(null)).toBe('—');
    expect(pipe.transform(0)).toBe('—');
    expect(pipe.transform(-5)).toBe('—');
  });
});
```

Зверніть увагу на **граничні випадки** (edge cases): нуль, від'ємні числа, `null`, рівно 60 хвилин. Саме в них найчастіше ховаються помилки.

У Vitest є зручна форма для однотипних перевірок — таблиця прикладів:

```ts
it.each([
  [45, '45 хв'],
  [60, '1 год'],
  [61, '1 год 1 хв'],
  [150, '2 год 30 хв'],
])('transform(%i) → «%s»', (input, expected) => {
  expect(pipe.transform(input)).toBe(expected);
});
```

### Валідатори реактивних форм

Валідатор — звичайна функція `(control) => ValidationErrors | null`, тому тестується без TestBed:

```ts
import { FormControl } from '@angular/forms';
import { isbnValidator } from './isbn.validator';

it('відхиляє ISBN неправильної довжини', () => {
  const control = new FormControl('12345');
  expect(isbnValidator(control)).toEqual({ isbn: true });
});

it('приймає коректний ISBN-13', () => {
  expect(isbnValidator(new FormControl('9789660380000'))).toBeNull();
});
```

## 5. TestBed і тестування компонентів

Компонент — це не лише клас, а й шаблон, прив'язки, дочірні компоненти, DI. Щоб усе це запрацювало в тесті, потрібне тестове середовище Angular — **TestBed**.

```ts
TestBed.configureTestingModule({
  imports: [BookCard],       // standalone-компонент, який тестуємо
  providers: [/* сервіси, моки, provideRouter([]), provideHttpClient() ... */],
});
const fixture = TestBed.createComponent(BookCard);
```

`TestBed.configureTestingModule` налаштовує тимчасовий «міні-застосунок» для одного тесту. Після кожного тесту Angular автоматично знищує створені компоненти й скидає налаштування.

**ComponentFixture** — обгортка навколо створеного компонента:

| Властивість / метод | Призначення |
|---|---|
| `fixture.componentInstance` | Екземпляр класу компонента |
| `fixture.nativeElement` | Кореневий DOM-елемент (`HTMLElement`) |
| `fixture.debugElement` | Обгортка Angular над DOM з методами `query(By.css(...))` |
| `fixture.componentRef.setInput(name, value)` | Задати input (працює і для `input()`, і для `@Input()`) |
| `fixture.detectChanges()` | Запустити перевірку змін — оновити DOM |
| `await fixture.whenStable()` | Дочекатися, поки завершаться заплановані оновлення |

### Приклад: картка книги

```ts title="src/app/components/book-card/book-card.ts"
@Component({
  selector: 'app-book-card',
  imports: [ReadingTimePipe],
  template: `
    <article class="book" [class.book--read]="book().read">
      <h3 class="book__title">{{ book().title }}</h3>
      <p class="book__author">{{ book().author }}</p>
      <p class="book__time">{{ book().minutes | readingTime }}</p>
      <button type="button" class="book__fav" (click)="favorite.emit(book().id)">
        В обране
      </button>
    </article>
  `,
})
export class BookCard {
  readonly book = input.required<Book>();
  readonly favorite = output<number>();
}
```

```ts title="src/app/components/book-card/book-card.spec.ts"
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { vi } from 'vitest';
import { BookCard } from './book-card';
import { Book } from '../../models/book';

describe('BookCard', () => {
  let fixture: ComponentFixture<BookCard>;
  let el: HTMLElement;

  const book: Book = { id: 7, title: 'Кобзар', author: 'Т. Шевченко', minutes: 150, read: false };

  beforeEach(() => {
    TestBed.configureTestingModule({ imports: [BookCard] });
    fixture = TestBed.createComponent(BookCard);
    fixture.componentRef.setInput('book', book); // required input — до першого detectChanges!
    fixture.detectChanges();
    el = fixture.nativeElement;
  });

  it('показує назву, автора і час читання', () => {
    expect(el.querySelector('.book__title')?.textContent).toContain('Кобзар');
    expect(el.querySelector('.book__author')?.textContent).toContain('Шевченко');
    expect(el.querySelector('.book__time')?.textContent).toContain('2 год 30 хв');
  });

  it('додає модифікатор для прочитаної книги', () => {
    fixture.componentRef.setInput('book', { ...book, read: true });
    fixture.detectChanges();
    expect(el.querySelector('.book')?.classList).toContain('book--read');
  });

  it('повідомляє id книги при кліку «В обране»', () => {
    const spy = vi.fn();
    fixture.componentInstance.favorite.subscribe(spy);

    el.querySelector<HTMLButtonElement>('.book__fav')!.click();

    expect(spy).toHaveBeenCalledWith(7);
  });
});
```

Що варто запам'ятати:

- **тестуємо поведінку, а не реалізацію**: перевіряємо, що бачить користувач (текст у DOM, класи) і що компонент повідомляє назовні (output), а не приватні поля класу;
- обов'язковий input треба задати **до** першого `detectChanges()`, інакше Angular кине помилку про відсутнє значення;
- `output()` повертає `OutputEmitterRef`, на який можна підписатися через `.subscribe(...)`;
- шукати елементи зручно за класами або спеціальними атрибутами `data-testid="..."`, які не змінюються під час редизайну.

:::tip[Zoneless і detectChanges]
Нові застосунки Angular працюють без zone.js (zoneless): DOM оновлюється, коли змінюються сигнали або відбуваються події шаблону. У тестах це означає, що після зміни стану іноді треба явно викликати `fixture.detectChanges()` або дочекатися `await fixture.whenStable()`. Якщо тест «не бачить» зміну в DOM, найчастіше причина саме в цьому.
:::

### Залежності компонента: моки через providers

Якщо компонент робить `inject(BookService)`, у тесті ми підставляємо мок:

```ts
const bookServiceMock = {
  books: signal<Book[]>([book]),
  load: vi.fn(),
};

TestBed.configureTestingModule({
  imports: [BookListPage],
  providers: [{ provide: BookService, useValue: bookServiceMock }],
});

// ...
expect(bookServiceMock.load).toHaveBeenCalled();
```

Запис `{ provide: X, useValue: mock }` каже інжектору: «коли хтось просить `X`, віддай цей об'єкт». Це той самий механізм DI, що й у застосунку, — завдяки йому Angular-код добре тестується.

Якщо в шаблоні є `routerLink`, додайте `provideRouter([])`; якщо компонент використовує `HttpClient` напряму — `provideHttpClient()` і `provideHttpClientTesting()`.

## 6. Тестування сервісів із залежностями і HTTP-запитів

Сервіс без залежностей можна створити через `new`. Але якщо в ньому є `inject(...)`, `new` не спрацює — `inject` працює лише в контексті інжектора. Тоді сервіс отримують через `TestBed.inject()`.

### HttpTestingController

Тест не повинен ходити в справжню мережу: вона повільна, нестабільна, а дані на сервері можуть змінитися. Angular надає тестовий бекенд, який перехоплює всі запити `HttpClient`.

```ts title="src/app/services/book.service.ts"
@Injectable({ providedIn: 'root' })
export class BookService {
  private readonly http = inject(HttpClient);
  private readonly url = 'https://api.example.com/books';

  getAll(): Observable<Book[]> {
    return this.http.get<{ items: Book[] }>(this.url).pipe(map((res) => res.items));
  }

  remove(id: number): Observable<void> {
    return this.http.delete<void>(`${this.url}/${id}`);
  }
}
```

```ts title="src/app/services/book.service.spec.ts"
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { BookService } from './book.service';

describe('BookService', () => {
  let service: BookService;
  let httpTesting: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(),        // спочатку справжній HttpClient...
        provideHttpClientTesting(), // ...потім підміна бекенду на тестовий
      ],
    });
    service = TestBed.inject(BookService);
    httpTesting = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpTesting.verify(); // немає неочікуваних або «забутих» запитів
  });

  it('getAll() робить GET і повертає масив items', () => {
    let result: Book[] | undefined;
    service.getAll().subscribe((books) => (result = books));

    const req = httpTesting.expectOne('https://api.example.com/books');
    expect(req.request.method).toBe('GET');

    req.flush({ items: [{ id: 1, title: 'Кобзар' }] }); // «відповідь сервера»

    expect(result).toEqual([{ id: 1, title: 'Кобзар' }]);
  });

  it('передає помилку сервера підписнику', () => {
    let status: number | undefined;
    service.getAll().subscribe({ error: (err) => (status = err.status) });

    httpTesting
      .expectOne('https://api.example.com/books')
      .flush('Server error', { status: 500, statusText: 'Internal Server Error' });

    expect(status).toBe(500);
  });
});
```

Послідовність завжди однакова:

```text
1. Викликати метод сервісу і підписатися   → запит «повис» у тестовому бекенді
2. httpTesting.expectOne(url)              → знайти запит (тест упаде, якщо його немає або їх кілька)
3. Перевірити req.request (method, body, params, headers)
4. req.flush(дані) або flush(..., { status }) → «відповісти»
5. Перевірити результат, який отримав підписник
6. afterEach → httpTesting.verify()
```

| Метод | Призначення |
|---|---|
| `expectOne(url \| { method, url } \| fn)` | Очікувати рівно один запит, що відповідає умові |
| `expectNone(url)` | Переконатися, що такого запиту не було |
| `match(url)` | Отримати всі запити, що відповідають умові |
| `req.flush(body, options?)` | Відповісти даними або помилкою |
| `verify()` | Упасти, якщо лишилися запити без відповіді |

:::caution[Порядок провайдерів]
`provideHttpClientTesting()` має йти **після** `provideHttpClient()`. Якщо сервіс використовує інтерцептори, передайте їх так само, як у застосунку: `provideHttpClient(withInterceptors([...]))`.
:::

## 7. Асинхронність, таймери, маршрутизація

### Async/await

Якщо код повертає `Promise`, тест може бути асинхронним:

```ts
it('завантажує налаштування', async () => {
  const settings = await service.loadSettings();
  expect(settings.theme).toBe('dark');
});
```

### Фальшиві таймери

Тест, що чекає справжні 5 секунд, — поганий тест. Vitest дозволяє «перемотувати» час:

```ts
import { vi } from 'vitest';

beforeEach(() => vi.useFakeTimers());
afterEach(() => vi.useRealTimers());

it('ховає повідомлення через 3 секунди', () => {
  toast.show('Збережено');
  expect(toast.visible()).toBe(true);

  vi.advanceTimersByTime(3000);   // «пройшло» 3 секунди миттєво

  expect(toast.visible()).toBe(false);
});

it('рахує дні до повернення книги', () => {
  vi.setSystemTime(new Date('2026-12-01T10:00:00')); // фіксуємо «сьогодні»
  expect(daysUntil('2026-12-05')).toBe(4);
});
```

Фіксація системного часу особливо важлива для коду з датами: інакше тест, що проходить сьогодні, впаде завтра.

У старих проєктах на zone.js ви зустрінете `fakeAsync()` і `tick()` з `@angular/core/testing` — це аналог фальшивих таймерів, який працює лише разом із zone.js.

### Маршрутизація

Для компонентів, що читають параметри маршруту, є `RouterTestingHarness`:

```ts
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';

it('показує сторінку книги за id з адреси', async () => {
  TestBed.configureTestingModule({
    providers: [
      provideRouter([{ path: 'books/:id', component: BookDetailPage }], withComponentInputBinding()),
      { provide: BookService, useValue: bookServiceMock },
    ],
  });

  const harness = await RouterTestingHarness.create();
  await harness.navigateByUrl('/books/7', BookDetailPage);

  expect(harness.routeNativeElement?.textContent).toContain('Кобзар');
});
```

Функціональний гард — звичайна функція, але `inject()` у ній працює лише в injection context. У тесті його створюють через `TestBed.runInInjectionContext(() => authGuard(route, state))`.

## 8. Покриття коду

**Покриття коду** (code coverage) показує, яка частина коду виконувалася під час тестів.

```bash
ng test --coverage --watch=false
```

Для Vitest потрібен пакет-провайдер покриття (`@vitest/coverage-v8`); якщо його немає, CLI підкаже, що встановити. Результат — таблиця в терміналі та HTML-звіт у папці `coverage/`.

| Метрика | Що рахує |
|---|---|
| **Statements** | Частку виконаних інструкцій |
| **Branches** | Частку пройдених гілок `if/else`, `?:`, `??`, `@if` |
| **Functions** | Частку викликаних функцій і методів |
| **Lines** | Частку виконаних рядків |

У HTML-звіті невиконані рядки підсвічено червоним, а непройдені гілки — жовтим. Це найкорисніша частина звіту: вона показує, **який сценарій ви забули протестувати**.

:::caution[100 % — не мета]
Покриття показує, що код **виконувався**, але не те, що його результат **перевірено**. Тест без жодного `expect` теж дає покриття. Розумний орієнтир для навчального проєкту — 70–80 % з обов'язковим тестуванням логіки (пайпи, валідатори, сервіси, обчислення); тривіальні геттери та шаблонні компоненти без логіки можна не покривати.
:::

## 9. Структура Angular-проєкту і домовленості

### Файли в корені

```text
taskflow/
├── angular.json          # налаштування CLI: цілі build, serve, test, бюджети розміру
├── package.json          # залежності і скрипти: start, build, test
├── tsconfig.json         # базові налаштування TypeScript (strict-режим)
├── tsconfig.app.json     # для коду застосунку (без *.spec.ts)
├── tsconfig.spec.json    # для тестів (типи vitest/globals)
├── public/               # статичні файли «як є»: favicon, зображення, _redirects
└── src/
    ├── index.html        # єдина HTML-сторінка з <app-root>
    ├── main.ts           # bootstrapApplication(App, appConfig)
    ├── styles.scss       # глобальні стилі
    └── app/
        ├── app.ts        # кореневий компонент
        ├── app.config.ts # провайдери застосунку: роутер, HttpClient, ...
        └── app.routes.ts # маршрути
```

### Організація за функціональністю

Для маленького проєкту достатньо папок за типом: `components/`, `services/`, `pipes/`. Коли проєкт росте, Angular рекомендує групувати файли **за функціональністю** (feature), а не за типом:

```text
src/app/
├── core/                 # одиничні речі для всього застосунку
│   ├── interceptors/
│   ├── guards/
│   └── layout/           # header, footer
├── shared/               # повторно використовувані «цеглинки» без бізнес-логіки
│   ├── ui/               # button, badge, modal
│   ├── pipes/
│   └── directives/
└── features/             # предметні частини застосунку
    ├── books/
    │   ├── book-card/
    │   ├── book-list-page/
    │   ├── book-detail-page/
    │   ├── book.service.ts
    │   ├── book.service.spec.ts
    │   └── book.ts       # модель
    └── readers/
```

Переваги: усе, що стосується книг, лежить поруч; функціональну частину легко завантажувати ліниво (lazy loading) окремим маршрутом; новий розробник швидко знаходить потрібне.

### Домовленості (Angular Style Guide)

| Правило | Приклад |
|---|---|
| Назви файлів — через дефіс (kebab-case) | `book-card.ts`, `reading-time-pipe.ts` |
| Тест лежить поруч із файлом і має суфікс `.spec.ts` | `book-card.ts` + `book-card.spec.ts` |
| Один компонент / сервіс / пайп — один файл | — |
| Шаблон і стилі — поруч, з тією самою назвою | `book-card.html`, `book-card.scss` |
| Префікс селекторів компонентів | `app-book-card` (префікс задається в `angular.json`) |
| Члени класу, які використовує лише шаблон, — `protected` | `protected readonly count = signal(0)` |
| Властивості, які не змінюються, — `readonly` | `readonly book = input.required<Book>()` |

Починаючи з Angular 20, CLI генерує файли **без суфіксів типу**: `ng g c book-card` створює `book-card.ts` з класом `BookCard`, а не `book-card.component.ts` з `BookCardComponent`. У старих проєктах ви побачите довгі назви — обидва стилі коректні, головне — послідовність у межах проєкту.

### E2E-тести

Для наскрізних тестів Angular CLI не нав'язує інструмент. Найпоширеніші — **Playwright** і **Cypress**; їх додають до проєкту окремо (`ng e2e` запропонує варіанти). Колишній стандартний інструмент Protractor давно видалено.

## Підсумки

- Автоматизовані тести захищають від регресій і дають змогу сміливо змінювати код. Основа піраміди — швидкі **unit-тести**.
- У нових проєктах Angular 21+ тести запускає **Vitest** (`ng test`), DOM емулює jsdom. **Karma застаріла**; Jasmine має той самий синтаксис `describe/it/expect`.
- Хороший тест: одна поведінка, структура **Arrange–Act–Assert**, незалежність від інших тестів, перевірка граничних випадків.
- Чисті функції, пайпи й валідатори тестують **без TestBed**; компоненти й сервіси з `inject()` — через **TestBed**.
- **ComponentFixture**: `setInput`, `detectChanges`, `nativeElement`; тестуємо те, що бачить користувач, і outputs.
- Залежності підмінюємо **моками** через `{ provide, useValue }`; HTTP — через `provideHttpClientTesting()` і `HttpTestingController`.
- Час «перемотуємо» фальшивими таймерами; дати фіксуємо через `vi.setSystemTime`.
- **Покриття** допомагає знайти неперевірені гілки, але 100 % не гарантує якості.
- Великі проєкти організовують **за функціональністю** (`core`, `shared`, `features`), тести лежать поруч із кодом.

## Контрольні питання

1. Що таке регресія і як тести допомагають її уникнути?
2. Опишіть піраміду тестування. Чому unit-тестів має бути найбільше?
3. Який тест-раннер використовують нові проєкти Angular? Що сталося з Karma?
4. Що роблять `describe`, `it`, `expect`, `beforeEach`? Чому спільний стан створюють у `beforeEach`?
5. Чим відрізняються матчери `toBe` і `toEqual`?
6. Що таке мок і шпигун? Навіщо підмінювати залежності в unit-тесті?
7. Коли можна тестувати клас без TestBed, а коли TestBed обов'язковий?
8. Як у тесті задати значення `input.required()` і перевірити, що компонент викликав `output()`?
9. Опишіть послідовність кроків тесту з `HttpTestingController`. Навіщо `verify()`?
10. Що означають метрики Statements і Branches? Чому 100 % покриття не гарантує відсутності помилок?
11. Чим організація файлів «за функціональністю» краща за організацію «за типом» для великого проєкту?

## Домашнє завдання

1. Напишіть чисту функцію `pluralizeUk(n, ['книга', 'книги', 'книг'])`, яка повертає правильну форму слова для числа (1 книга, 3 книги, 5 книг, 11 книг, 21 книга, 104 книги). Напишіть для неї щонайменше 8 тестів через `it.each`, включно з 11–14 і 111–114.
2. Відкрийте свій проєкт `taskflow`, запустіть `ng test --watch=false` і запишіть: скільки тестів існує, скільки з них падає і чому (найімовірніше, це тести, згенеровані CLI, які ніхто не оновлював).
3. Намалюйте (текстом, як у розділі 9) структуру `taskflow`, перебудовану за функціональністю: що потрапить у `core`, `shared`, `features/tasks`.

**Що здати:** файл функції та її тести (скриншот успішного прогону), нотатки до пункту 2, текстове дерево до пункту 3.
