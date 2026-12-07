---
title: "Тестування компонентів в Angular (Jasmine, Karma)"
description: "Студент пише модульні тести Jasmine для утилітних функцій, сервісу на сигналах, пайпа, компонента картки товару та HTTP-сервісу з HttpTestingController і аналізує звіт покриття коду."
type: self
topic: 8
---

## Мета роботи

- **Освітня (навчальна):** опанувати модульне тестування в Angular: структуру тестів Jasmine, запуск через Karma, налаштування TestBed, тестування сервісів, пайпів, компонентів і HTTP-запитів.
- **Дослідна (розвиваюча):** розвивати вміння формулювати очікувану поведінку коду, виявляти граничні випадки та аналізувати покриття коду тестами.
- **Виховна (патріотична):** виховувати відповідальність за якість і надійність програмних продуктів, культуру командної розробки.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом і тестами, скриншоти результатів `ng test` та звіту покриття (`coverage/index.html`), `README.md` з переліком протестованих сценаріїв.
:::

## Короткі теоретичні відомості

**Модульне (unit) тестування** перевіряє окремі частини застосунку ізольовано. Angular CLI створює для кожного згенерованого елемента файл `*.spec.ts`.

### Jasmine

Фреймворк для написання тестів у стилі BDD:

| Елемент | Призначення |
|---|---|
| `describe` | групує тести |
| `it` | окремий тестовий випадок |
| `expect(...).toBe/toEqual/toBeTruthy/toContain/toHaveBeenCalledWith` | перевірка результату (матчери) |
| `beforeEach` / `afterEach` | виконуються перед/після кожного тесту |
| `spyOn`, `jasmine.createSpyObj` | шпигуни, що підмінюють функції |

`toBe` порівнює за посиланням (`===`), `toEqual` — за вмістом (глибоке порівняння).

### Karma і тест-раннери

**Karma** — тест-раннер, який запускає тести в реальному браузері та відстежує зміни файлів.

:::caution[Karma застаріла]
Karma оголошено застарілим, і в найновіших версіях Angular CLI (21+) для нових проєктів за замовчуванням пропонується **Vitest**. Синтаксис `describe`/`it`/`expect` при цьому зберігається (замість `spyOn` — `vi.spyOn`). Якщо ваш проєкт створено з іншим раннером, узгодьте з викладачем: налаштувати Karma (`ng generate config karma`) або виконати роботу з тим раннером, що встановлено.
:::

### TestBed і ComponentFixture

**TestBed** створює тестовий модуль: `TestBed.configureTestingModule({ imports: [Component], providers: [...] })`. Метод `createComponent` повертає **ComponentFixture**:

- `componentInstance` — екземпляр класу;
- `nativeElement` — DOM;
- `detectChanges()` — запуск виявлення змін;
- `componentRef.setInput()` — встановлення вхідних даних.

Сервіси тестують через `TestBed.inject()`. Залежності підмінюють моками: `providers: [{ provide: Service, useValue: mock }]`. Для асинхронного коду — `async`/`await` з `fixture.whenStable()`, а також `fakeAsync` і `tick`.

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CounterComponent } from './counter.component';

describe('CounterComponent', () => {
  let fixture: ComponentFixture<CounterComponent>;
  let el: HTMLElement;

  beforeEach(async () => {
    await TestBed.configureTestingModule({ imports: [CounterComponent] }).compileComponents();
    fixture = TestBed.createComponent(CounterComponent);
    el = fixture.nativeElement;
    fixture.detectChanges();
  });

  it('збільшує значення після кліку', () => {
    el.querySelector('button')!.click();
    fixture.detectChanges();
    expect(el.querySelector('span')!.textContent).toContain('1');
  });
});
```

## Завдання

### Завдання 1. Перші тести Jasmine

1. Створіть файл `utils.ts` з функціями:
   - `calcAverage(scores: number[]): number`;
   - `isValidEmail(email: string): boolean`;
   - `formatHryvnia(amount: number): string` (через `Intl.NumberFormat('uk-UA')`).
2. Напишіть щонайменше **10 тестів** у `utils.spec.ts`, включно з граничними випадками (порожній масив, некоректні дані).
3. Запустіть `ng test` і зробіть скриншот результатів.

```ts title="utils.spec.ts (фрагмент)"
describe('calcAverage', () => {
  it('обчислює середнє', () => {
    expect(calcAverage([10, 11, 12])).toBe(11);
  });
  it('повертає 0 для порожнього масиву', () => {
    expect(calcAverage([])).toBe(0);
  });
});

describe('isValidEmail', () => {
  it('відхиляє рядок без @', () => {
    expect(isValidEmail('student.college.ua')).toBeFalse();
  });
});
```

### Завдання 2. Тестування сервісу та пайпа

1. Створіть `CartService`: сигнал `items`, методи `add`, `remove`, `clear`, `computed` `total`. Протестуйте всі методи через `TestBed.inject()`.
2. Напишіть тести для пайпа `truncate` або `uaPlural` з попередньої роботи (не менше 5 випадків).
3. Використайте `spyOn`, щоб перевірити, що `add` викликає збереження в `localStorage`.

```ts
it('зберігає кошик у localStorage', () => {
  const service = TestBed.inject(CartService);
  const spy = spyOn(localStorage, 'setItem');
  service.add({ id: 1, title: 'Чашка', price: 250 });
  expect(spy).toHaveBeenCalledWith('cart', jasmine.any(String));
});
```

### Завдання 3. Тестування компонентів

Створіть `ProductCardComponent` з `input()` `product` та `output()` `addToCart`. Напишіть тести:

- компонент створюється;
- назва і ціна відображаються в DOM;
- при відсутності товару на складі кнопка `disabled`;
- клік по кнопці генерує подію з правильним товаром.

Для встановлення input використовуйте `fixture.componentRef.setInput()`.

```ts
it('генерує подію addToCart', () => {
  const product = { id: 1, title: 'Чашка', price: 250, inStock: true };
  fixture.componentRef.setInput('product', product);
  fixture.detectChanges();

  let emitted: unknown;
  fixture.componentInstance.addToCart.subscribe(p => (emitted = p));
  fixture.nativeElement.querySelector('button').click();

  expect(emitted).toEqual(product);
});
```

### Завдання 4. HTTP-запити та покриття коду

1. Створіть `ProductApiService` з методом `getProducts()`, що виконує GET-запит.
2. Протестуйте його за допомогою `provideHttpClient()`, `provideHttpClientTesting()` та `HttpTestingController`: перевірте URL і метод запиту, обробку успішної відповіді та помилки 500.
3. Згенеруйте звіт покриття: `ng test --code-coverage --watch=false` і доведіть покриття сервісів до **80 % і вище**.

```ts
beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [provideHttpClient(), provideHttpClientTesting()],
  });
  service = TestBed.inject(ProductApiService);
  http = TestBed.inject(HttpTestingController);
});

afterEach(() => http.verify()); // немає неочікуваних запитів

it('отримує список товарів', () => {
  service.getProducts().subscribe(list => expect(list.length).toBe(2));
  const req = http.expectOne('https://dummyjson.com/products');
  expect(req.request.method).toBe('GET');
  req.flush([{ id: 1 }, { id: 2 }]);
});
```

Очікуваний підсумок у терміналі:

```text
TOTAL: 28 SUCCESS
Statements   : 86.4% ( 70/81 )
Branches     : 80%   ( 16/20 )
```

:::tip[Завдання підвищеної складності]
Застосуйте підхід **TDD**: спершу напишіть тести для компонента форми реєстрації з валідацією, а потім реалізуйте компонент, щоб усі тести проходили.
:::

## Методичні рекомендації

- Опрацюйте розділ «Testing» на angular.dev та документацію Jasmine (jasmine.github.io). Тести запускаються командою `ng test`; звіт покриття — `ng test --code-coverage` (папка `coverage`).
- Кожен тест повинен перевіряти **одну поведінку** і мати зрозумілу назву (`it('should ...')` або українською). Дотримуйтеся схеми **Arrange — Act — Assert**.
- Тестуйте поведінку, а не реалізацію: перевіряйте те, що бачить користувач (текст у DOM, стан кнопок), а не приватні поля. Після зміни даних викликайте `fixture.detectChanges()`.
- Для HTTP використовуйте `provideHttpClientTesting()` та `HttpTestingController` — тести **не повинні звертатися до реальної мережі**.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Усі 4 завдання, 10+ тестів утиліт з граничними випадками, протестовано сервіс, пайп, компонент (input/output/disabled) та HTTP з помилкою 500, покриття ≥ 80 %; для 12 балів — TDD-форма |
| 7–9 | Достатній | Виконано 3–4 завдання, тести проходять, але покриття нижче 80 % або бракує граничних випадків |
| 4–6 | Середній | Виконано 1–2 завдання, тести перевіряють реалізацію, а не поведінку |
| 1–3 | Початковий | Тести не запускаються або написано лише згенеровані CLI |

## Контрольні питання

1. Яке призначення функцій `describe` та `it`?
2. Що таке матчер? Наведіть три приклади.
3. Яка команда запускає тести в Angular?
4. Навіщо викликати `fixture.detectChanges()`?
5. Чим відрізняються `toBe` і `toEqual`?
6. Навіщо підміняти залежності моками під час тестування компонента?
7. Чому тести не повинні звертатися до реального API?

## Рекомендована література

1. Bampakos A., Deeleman P. Learning Angular. 5th ed. Birmingham: Packt Publishing, 2025. 494 p.
2. Angular Documentation [Електронний ресурс]. – Режим доступу: https://angular.dev/.
3. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
4. Полупан Ю. В. Реактивне програмування. Лабораторний практикум: навчальний посібник. Київ: КПІ ім. Ігоря Сікорського, 2024. 253 с.
