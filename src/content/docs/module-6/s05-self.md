---
title: "Патерни проєктування у фронтенді"
description: "Студент реалізує на TypeScript патерни Singleton, Factory, Observer, Strategy і Facade, а також застосовує Dependency Injection в Angular і Container/Presentational у React/Next.js."
type: self
topic: 5
---

## Мета роботи

- **Освітня (навчальна):** вивчити основні патерни проєктування, що застосовуються у фронтенд-розробці: Singleton, Observer, Strategy, Factory, Facade, Dependency Injection, Container/Presentational, і навчитися реалізовувати їх на TypeScript.
- **Дослідна (розвиваюча):** розвивати архітектурне мислення, уміння розпізнавати типові задачі та обирати відповідний патерн.
- **Виховна (патріотична):** виховувати прагнення до створення якісних, підтримуваних рішень і повагу до колективного досвіду професійної спільноти.

:::note[Обсяг і звітність]
**4 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з кодом кожного патерна, `README.md` з описом задачі, діаграмою класів (можна в Mermaid) та висновками щодо переваг і недоліків.
:::

## Короткі теоретичні відомості

**Патерн проєктування** — типове перевірене рішення поширеної задачі в певному контексті. Класичну класифікацію запропонувала «банда чотирьох» (GoF):

| Група | Призначення | Патерни в роботі |
|---|---|---|
| Породжувальні | як створювати об'єкти | Singleton, Factory |
| Структурні | як компонувати об'єкти | Facade |
| Поведінкові | як об'єкти взаємодіють | Observer, Strategy |

### Singleton і Factory

**Singleton** гарантує існування єдиного екземпляра класу з глобальною точкою доступу (конфігурація, логер). У сучасному фронтенді його роль часто виконує ES-модуль або сервіс Angular з `providedIn: 'root'`.

**Factory** інкапсулює створення об'єктів, дозволяючи обирати тип під час виконання.

```ts
class Config {
  static #instance: Config | null = null;
  private constructor(readonly apiUrl: string) {}
  static getInstance(): Config {
    return (Config.#instance ??= new Config('https://dummyjson.com'));
  }
}
console.log(Config.getInstance() === Config.getInstance()); // true
```

### Observer

**Observer** описує підписку на події: суб'єкт сповіщає підписників про зміни. На ньому побудовані `addEventListener`, RxJS `Observable`, сигнали Angular та керування станом у React.

```ts
type Listener<T> = (value: T) => void;

class Store<T> {
  #state: T;
  #listeners = new Set<Listener<T>>();

  constructor(initial: T) { this.#state = initial; }
  get state() { return this.#state; }

  set(next: T) {
    this.#state = next;
    this.#listeners.forEach(l => l(next));
  }

  subscribe(l: Listener<T>) {
    this.#listeners.add(l);
    return () => this.#listeners.delete(l);
  }
}

const counter = new Store(0);
const unsubscribe = counter.subscribe(v => console.log('Нове значення:', v));
counter.set(1);   // Нове значення: 1
unsubscribe();
```

### Strategy і Facade

**Strategy** дозволяє визначити сімейство взаємозамінних алгоритмів (сортування, валідації, розрахунку знижок) і обирати їх під час виконання без розгалужень `if`/`switch`.

**Facade** надає простий інтерфейс до складної підсистеми: наприклад, `CartFacade` об'єднує роботу з API, сховищем і логікою знижок.

### Dependency Injection і Container/Presentational

**Dependency Injection** — передача залежностей ззовні замість створення їх усередині класу. В Angular це вбудований механізм: функція `inject()` або параметри конструктора.

**Container/Presentational** розділяє компоненти на «розумні» (дані, логіка) та «тупі» (відображення), що спрощує тестування й повторне використання.

## Завдання

### Завдання 1. Singleton і Factory

1. Реалізуйте клас `Logger` за патерном Singleton: приватний конструктор, статичний метод `getInstance()`, методи `info`, `warn`, `error` і збереження історії повідомлень.
2. Реалізуйте фабрику `createNotification(type: 'success' | 'error' | 'info', text: string)`, що повертає об'єкти різних класів зі спільним інтерфейсом `Notification` (метод `render(): string`).
3. Продемонструйте, що два виклики `getInstance()` повертають той самий об'єкт.

```ts
interface Notification { render(): string; }

class SuccessNotification implements Notification {
  constructor(private text: string) {}
  render() { return `✅ ${this.text}`; }
}
// ErrorNotification, InfoNotification ...

function createNotification(type: 'success' | 'error' | 'info', text: string): Notification {
  switch (type) {
    case 'success': return new SuccessNotification(text);
    // ...
  }
}
```

### Завдання 2. Observer і Strategy

1. На основі класу `Store` з теорії створіть сховище кошика з двома підписниками: **лічильник товарів у шапці** та **підсумкова сума**.
2. Реалізуйте патерн Strategy для розрахунку знижки: інтерфейс `DiscountStrategy` і стратегії `NoDiscount`, `PercentDiscount`, `StudentDiscount`.
3. Дозвольте змінювати стратегію під час виконання й виводьте перерахунок через підписників.

```ts
interface DiscountStrategy {
  apply(total: number): number;
}

class PercentDiscount implements DiscountStrategy {
  constructor(private readonly percent: number) {}
  apply(total: number) { return total * (1 - this.percent / 100); }
}
```

**Очікуваний вивід:**

```text
[Шапка] Товарів: 2
[Сума] 2400 грн (без знижки)
[Сума] 2160 грн (PercentDiscount 10%)
[Сума] 1920 грн (StudentDiscount)
```

### Завдання 3. Facade

1. Створіть три «підсистеми»:
   - `ProductApi` — асинхронне отримання товарів із JSON-файлу або `https://dummyjson.com/products`;
   - `CartStorage` — збереження в `localStorage`;
   - `PriceCalculator` — використовує стратегії із завдання 2.
2. Реалізуйте клас `ShopFacade` з простими методами `loadCatalog()`, `addToCart(id)`, `getSummary()`, який приховує взаємодію підсистем.
3. Покажіть, як спростився клієнтський код (було / стало).

```ts
// Клієнтський код із фасадом
const shop = new ShopFacade();
await shop.loadCatalog();
shop.addToCart(1);
console.log(shop.getSummary()); // { count: 1, total: 549 }
```

### Завдання 4. Патерни у фреймворках

**Angular.** Створіть сервіс `CartService` (`providedIn: 'root'`) на основі сигналів і впровадьте його у два компоненти через `inject()`. Поясніть, чому сервіс фактично є Singleton.

```ts
@Injectable({ providedIn: 'root' })
export class CartService {
  readonly items = signal<Product[]>([]);
  readonly count = computed(() => this.items().length);
  add(p: Product) { this.items.update(list => [...list, p]); }
}

// У компоненті
export class Header {
  protected cart = inject(CartService);
}
```

**React / Next.js.** Розділіть сторінку списку товарів на компонент-контейнер (завантаження даних, фільтрація) та презентаційні компоненти `ProductList` і `ProductCard`, що отримують дані **лише через props**.

```tsx
function ProductCard({ title, price }: { title: string; price: number }) {
  return <li>{title} — {price} грн</li>;
}
```

:::tip[Завдання підвищеної складності]
Оберіть патерн, не розглянутий у роботі (Adapter, Decorator, Command), реалізуйте його на TypeScript на прикладі фронтенд-задачі та підготуйте коротку доповідь.
:::

## Методичні рекомендації

- Опрацюйте ресурс [refactoring.guru](https://refactoring.guru/uk) (українською), розділ про впровадження залежностей на angular.dev та розділ «Thinking in React» на uk.react.dev.
- Кожен патерн реалізуйте мовою TypeScript у режимі `strict` в окремому файлі. Перед реалізацією сформулюйте задачу, яку патерн розв'язує, і проблему, яка виникла б без нього.
- Для Observer спочатку напишіть власну реалізацію, а потім порівняйте її з RxJS `Subject` та сигналами Angular — це покаже, як патерн вбудовано у фреймворки.
- У завданні 4 зверніть увагу на розподіл відповідальності: контейнер отримує дані, презентаційний компонент — лише відображає їх через вхідні параметри.
- Не застосовуйте патерни заради патернів: у висновках до кожного завдання вкажіть **недоліки** обраного рішення.

Приклад діаграми в README:

````md
```mermaid
classDiagram
  DiscountStrategy <|.. NoDiscount
  DiscountStrategy <|.. PercentDiscount
  DiscountStrategy <|.. StudentDiscount
  PriceCalculator --> DiscountStrategy
```
````

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Усі патерни реалізовано коректно й типобезпечно, є діаграми класів, порівняння Observer з RxJS/сигналами, обґрунтовані переваги й недоліки; для 12 балів — додатковий патерн із доповіддю |
| 7–9 | Достатній | Реалізовано 3–4 завдання, діаграми чи висновки неповні |
| 4–6 | Середній | Реалізовано 2 завдання, патерни застосовано механічно без пояснень |
| 1–3 | Початковий | Окремі фрагменти коду, що не відповідають патернам |

## Контрольні питання

1. На які три групи поділяються патерни GoF?
2. Яку задачу розв'язує Singleton?
3. На якому патерні побудовано `addEventListener`?
4. Що означає Dependency Injection?
5. Чим патерн Strategy кращий за довгий ланцюжок `if/else`? Наведіть приклад.
6. Які недоліки має Singleton з погляду тестування?
7. Чому розділення на контейнерні та презентаційні компоненти спрощує повторне використання?

## Рекомендована література

1. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
2. Bampakos A., Deeleman P. Learning Angular. 5th ed. Birmingham: Packt Publishing, 2025. 494 p.
3. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
4. Angular Documentation [Електронний ресурс]. – Режим доступу: https://angular.dev/.
