---
title: "Основи TypeScript"
description: "Студент налаштовує проєкт TypeScript у режимі strict, описує моделі даних інтернет-магазину, пише узагальнені функції з утилітними типами та типізований клас «Каталог книг»."
type: self
topic: 2
---

## Мета роботи

- **Освітня (навчальна):** опанувати систему типів TypeScript: примітивні типи, інтерфейси, типи-об'єднання, узагальнення (generics), утилітні типи; навчитися налаштовувати компілятор `tsc`.
- **Дослідна (розвиваюча):** розвивати навички статичного аналізу коду, уміння проєктувати моделі даних та виявляти помилки до запуску програми.
- **Виховна (патріотична):** виховувати акуратність, дисципліну написання надійного коду та відповідальність розробника за якість програмних продуктів для українських користувачів.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом (папка `src`, `tsconfig.json`, `README.md` з поясненнями) та скриншотами виводу компілятора і результатів виконання.
:::

## Короткі теоретичні відомості

### Що таке TypeScript

**TypeScript** — надмножина JavaScript від Microsoft, що додає **статичну типізацію**. Код TypeScript компілюється (транспілюється) у звичайний JavaScript; типи існують лише на етапі компіляції й **видаляються** з результату.

### Базові типи і виведення типів

Базові типи: `string`, `number`, `boolean`, `null`, `undefined`, `bigint`, `symbol`, а також масиви (`number[]`), кортежі (`[string, number]`), `any`, `unknown`, `never`, `void`.

TypeScript здатний виводити тип автоматично (*type inference*), тому явні анотації потрібні насамперед для параметрів функцій і публічних API.

```ts
let count = 5;               // number — виведено автоматично
const title = 'Кобзар';      // тип-літерал 'Кобзар'
function add(a: number, b: number) { return a + b; } // повертає number
```

### Інтерфейси, union і literal-типи

`interface` і `type` описують форму об'єктів. Модифікатори `?` (необов'язкова властивість) і `readonly` керують структурою. **Типи-об'єднання** (`A | B`) та **літеральні типи** (`'admin' | 'user'`) дозволяють точно моделювати допустимі значення.

```ts
type Role = 'admin' | 'student';

interface User {
  readonly id: number;
  name: string;
  role: Role;
  email?: string;
}
```

### Звуження типу (narrowing)

Виконується через `typeof`, `instanceof`, `in`, перевірку дискримінантної властивості та власні **type guards** (функції з типом повернення `x is T`).

```ts
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'rect'; w: number; h: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'rect':   return s.w * s.h;
    default: {
      const _exhaustive: never = s; // помилка, якщо забули варіант
      return _exhaustive;
    }
  }
}
```

### Узагальнення (generics)

Дають змогу писати повторно використовуваний типобезпечний код. Обмеження задаються через `extends`.

```ts
function findById<T extends { id: number }>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}

const users: User[] = [{ id: 1, name: 'Тарас', role: 'admin' }];
const u = findById(users, 1);
console.log(u?.name.toUpperCase()); // ТАРАС
```

### Утилітні типи

| Тип | Що робить |
|---|---|
| `Partial<T>` | усі властивості необов'язкові |
| `Required<T>` | усі властивості обов'язкові |
| `Readonly<T>` | усі властивості лише для читання |
| `Pick<T, K>` | вибирає лише ключі `K` |
| `Omit<T, K>` | виключає ключі `K` |
| `Record<K, V>` | об'єкт із ключами `K` і значеннями `V` |
| `ReturnType<F>` | тип результату функції |

Оператор `keyof` та індексні типи `T[K]` дозволяють будувати похідні типи.

### tsconfig.json

Файл керує компіляцією: `target`, `module`, `strict`, `outDir`, `rootDir`. Режим `strict` вмикає `strictNullChecks`, `noImplicitAny` та інші перевірки.

## Завдання

### Завдання 1. Налаштування проєкту

1. Ініціалізуйте проєкт:

   ```bash
   npm init -y
   npm i -D typescript
   npx tsc --init
   ```

2. Налаштуйте `tsconfig.json`:

   ```json title="tsconfig.json"
   {
     "compilerOptions": {
       "target": "ES2022",
       "module": "NodeNext",
       "moduleResolution": "NodeNext",
       "strict": true,
       "rootDir": "src",
       "outDir": "dist",
       "esModuleInterop": true
     }
   }
   ```

3. Створіть `src/index.ts`, скомпілюйте (`npx tsc`) та запустіть результат з папки `dist` (`node dist/index.js`).
4. Поясніть у `README.md` призначення **кожного** параметра.

### Завдання 2. Моделі даних

Опишіть типи для системи замовлень інтернет-магазину:

- `Product` — `id`, `title`, `price`, `category` (літеральний тип із 3–4 значень), `tags?: string[]`;
- `OrderStatus` — `'new' | 'paid' | 'shipped' | 'cancelled'`;
- `Order` — `id`, `items` (масив пар товар/кількість), `status`, `createdAt: Date`.

Напишіть функції:

- `calcTotal(order: Order): number`;
- `describeStatus(status: OrderStatus): string` — із конструкцією `switch` і перевіркою вичерпності через тип `never`.

```ts title="src/orders.ts (фрагмент)"
export type Category = 'souvenirs' | 'books' | 'clothes';

export interface Product {
  id: number;
  title: string;
  price: number;
  category: Category;
  tags?: string[];
}

export interface OrderItem { product: Product; qty: number; }
```

### Завдання 3. Узагальнення та утилітні типи

Реалізуйте узагальнені функції:

```ts
function groupBy<T, K extends keyof T>(items: T[], key: K): Record<string, T[]>;
function updateItem<T extends { id: number }>(items: T[], id: number, patch: Partial<T>): T[]; // без мутації
```

Створіть типи `ProductPreview = Pick<Product, 'id' | 'title' | 'price'>` та `NewProduct = Omit<Product, 'id'>`. Продемонструйте роботу функцій на даних із завдання 2.

**Очікуваний результат** `groupBy(products, 'category')`:

```text
{ souvenirs: [ {...}, {...} ], books: [ {...} ], clothes: [ {...} ] }
```

### Завдання 4. Типізований каталог книг

Створіть клас `BookCatalog`:

- приватне поле `books: Book[]`;
- методи `add(book: NewBook): Book` (генерує `id`), `remove(id)`, `search(query: string): Book[]`, `getByAuthor(author: string)`;
- функцію-type guard `isBook(value: unknown): value is Book` — використайте її для перевірки даних, отриманих через `JSON.parse`.

Наповніть каталог 5 книгами українських авторів (Шевченко, Франко, Леся Українка, Коцюбинський, Жадан) і виведіть результати пошуку.

```ts
function isBook(value: unknown): value is Book {
  return (
    typeof value === 'object' && value !== null &&
    'title' in value && typeof value.title === 'string' &&
    'author' in value && typeof value.author === 'string'
  );
}
```

:::tip[Завдання підвищеної складності]
Розробіть типізований модуль для роботи з `localStorage`: generic-функції `save(key, value)` та `load(key, guard)` з перевіркою структури даних.
:::

## Методичні рекомендації

- Опрацюйте розділи TypeScript Handbook: *Everyday Types*, *Narrowing*, *Object Types*, *Generics*, *Utility Types*, *Classes*. Додатково — розділи 1–8 книги J. Goldberg «Learning TypeScript».
- Встановіть Node.js 20+ і створіть окрему папку проєкту. TypeScript встановлюйте **локально** (`npm i -D typescript`), запускайте компілятор командою `npx tsc`. Для швидкого запуску можна використати `npx tsx файл.ts`.
- Режим `strict` у `tsconfig.json` — **обов'язкова вимога**. Не використовуйте `any`; там, де тип невідомий, застосовуйте `unknown` із подальшим звуженням типу.
- У завданнях 2–4 спочатку опишіть типи, а вже потім пишіть реалізацію. Навмисно допустіть 2–3 помилки типізації й зафіксуйте повідомлення компілятора — це покаже користь статичної типізації.
- Розділяйте код на модулі (`export`/`import`), кожне завдання — в окремому файлі в папці `src`.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Усі 4 завдання виконано в режимі strict без `any`, README пояснює налаштування, наведено приклади помилок компілятора; для 12 балів — модуль `localStorage` |
| 7–9 | Достатній | Виконано 3–4 завдання, але є неточності типізації або неповні пояснення |
| 4–6 | Середній | Виконано 2 завдання, використано `any`, слабке розуміння generics |
| 1–3 | Початковий | Проєкт не компілюється або виконано лише налаштування |

## Контрольні питання

1. Чим TypeScript відрізняється від JavaScript?
2. Яка різниця між `any` та `unknown`?
3. Що робить утилітний тип `Partial`?
4. Яка опція `tsconfig.json` вмикає суворі перевірки?
5. Чим `interface` відрізняється від `type`? Коли доцільно використовувати кожен?
6. Поясніть, як працює звуження типів на прикладі дискримінантного об'єднання.
7. Навіщо потрібна перевірка вичерпності через `never`?

## Рекомендована література

1. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
2. TypeScript Documentation [Електронний ресурс]. – Режим доступу: https://www.typescriptlang.org/docs/.
3. Bampakos A., Deeleman P. Learning Angular. 5th ed. Birmingham: Packt Publishing, 2025. 494 p.
4. Сучасний підручник з JavaScript [Електронний ресурс]. – Режим доступу: https://uk.javascript.info/.
