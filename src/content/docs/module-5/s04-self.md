---
title: "Основи TypeScript. Типізація даних у веб-застосунках"
description: "Студент налаштовує проєкт TypeScript у суворому режимі, описує моделі даних інтерфейсами й об'єднаннями типів і безпечно типізує відповіді API за допомогою функцій-охоронців."
type: self
topic: 13
---

## Мета роботи

- **Освітня (навчальна):** сформувати знання про систему типів TypeScript: примітивні типи, масиви, об'єднання, інтерфейси й псевдоніми типів, типізацію функцій; навчити налаштовувати компілятор `tsc` і типізувати дані, що надходять від API.
- **Дослідна (розвиваюча):** розвивати вміння аналізувати структуру даних, передбачати помилки ще до запуску програми та читати повідомлення компілятора, досліджувати, як суворий режим (`strict`) впливає на якість коду.
- **Виховна (патріотична):** виховувати культуру якісного й надійного коду, відповідальність розробника за стабільність програмного забезпечення, яким користуються громадяни та державні сервіси України.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 4 семестр.**

Здайте посилання на репозиторій GitHub з папками `ts-practice` і `api-ts` (без `node_modules` і `dist`) та файлом `README.md`, у якому є: опис виконаних завдань, скриншоти повідомлень компілятора (завдання 1), виводу консолі (завдання 2) і сторінки зі списком постів (завдання 3), а також письмові відповіді на контрольні питання.
:::

## Короткі теоретичні відомості

**TypeScript** — мова від Microsoft, що розширює JavaScript статичною типізацією. Код `.ts` компілюється у звичайний JavaScript; типи існують лише під час розробки й компіляції і **зникають** у результуючому коді.

### Базові типи та виведення типів

```ts
let title: string = 'Міні-магазин';
let count = 0;            // тип number виведено автоматично
const inStock: boolean = true;
const prices: number[] = [120, 450, 89];
const tags: Array<string> = ['new', 'sale'];
const pair: [string, number] = ['Коваленко', 11.5]; // кортеж

let anything: any = 5;    // перевірку вимкнено — уникайте
let input: unknown = '42'; // перед використанням треба звузити
if (typeof input === 'string') console.log(input.toUpperCase());
```

Явні анотації потрібні передусім для параметрів функцій, результатів публічних функцій і структур даних. Тип `never` описує значення, яке ніколи не виникає (наприклад, функція, що завжди кидає помилку).

### Інтерфейси та псевдоніми типів

```ts
interface Product {
  readonly id: number;   // лише для читання
  title: string;
  price: number;
  discount?: number;     // необов'язкова властивість
}

interface DigitalProduct extends Product {
  downloadUrl: string;
}

type WithTimestamps = { createdAt: string; updatedAt: string };
type StoredProduct = Product & WithTimestamps; // перетин
```

`interface` можна розширювати через `extends` і доповнювати повторним оголошенням; `type` вміє описувати об'єднання, кортежі та перетини (`&`).

### Об'єднання та звуження

```ts
type Status = 'new' | 'in_progress' | 'done'; // літеральні типи

function printId(id: string | number | null) {
  if (id === null) return 'немає';           // порівняння зі значенням
  if (typeof id === 'number') return id.toFixed(0); // typeof
  return id.trim();                          // тут id: string
}
```

Інші способи звуження: `instanceof`, оператор `in` (`'downloadUrl' in product`), функції-охоронці типу (`value is Post`).

### Типізація функцій і узагальнення

```ts
function sum(a: number, b: number): number {
  return a + b;
}
function greet(name: string, greeting = 'Вітаю'): string {
  return `${greeting}, ${name}!`;
}
function first<T>(items: T[]): T | undefined {
  return items[0];
}
const n = first([1, 2, 3]);   // number | undefined
const s = first(['a', 'b']);  // string | undefined
```

### Налаштування компілятора

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true
  }
}
```

`"strict": true` вмикає сувору перевірку `null`/`undefined` (`strictNullChecks`), заборону неявного `any` (`noImplicitAny`) та інші перевірки. Проєкти Vite, Next.js, Angular створюються з ним за замовчуванням.

:::caution[TypeScript не перевіряє дані під час виконання]
Оголошення `const data: Post[] = await res.json()` — це лише обіцянка компілятору. Якщо сервер поверне щось інше, помилка з'явиться вже в браузері. Дані ззовні перевіряйте функціями-охоронцями або бібліотеками валідації (Zod, Valibot).
:::

## Завдання

### Завдання 1. Налаштування проєкту TypeScript і базові типи

1. Створіть папку і встановіть TypeScript:

   ```bash
   mkdir ts-practice && cd ts-practice
   npm init -y
   npm install -D typescript
   npx tsc --init
   ```

2. У `tsconfig.json` встановіть `"strict": true`, `"target": "ES2022"`, `"rootDir": "src"`, `"outDir": "dist"`.
3. Створіть `src/basics.ts` і оголосіть змінні з явними типами: назва навчального закладу (`string`), кількість студентів групи (`number`), ознака денної форми (`boolean`), масив оцінок (`number[]`), кортеж `[прізвище, середній бал]`.
4. Напишіть функцію `average(grades: number[]): number`, що для порожнього масиву повертає `0`.

   ```ts
   const college: string = 'Фаховий коледж';
   const groupSize: number = 25;
   const isFullTime: boolean = true;
   const grades: number[] = [10, 11, 9, 12];
   const best: [string, number] = ['Коваленко', 11.5];

   function average(grades: number[]): number {
     if (grades.length === 0) return 0;
     const total = grades.reduce((sum, g) => sum + g, 0);
     return Math.round((total / grades.length) * 10) / 10;
   }

   console.log(college, groupSize, isFullTime, best);
   console.log(average(grades)); // 10.5
   console.log(average([]));     // 0
   ```

5. Навмисно зробіть **три помилки** типів, наприклад:

   ```ts
   const groupSize: number = '25';        // Type 'string' is not assignable to type 'number'
   best[1] = 'відмінно';                  // Type 'string' is not assignable to type 'number'
   const last = grades.find((g) => g > 12);
   console.log(last.toFixed(1));          // 'last' is possibly 'undefined'
   ```

6. Запустіть `npx tsc`, зробіть скриншоти повідомлень, виправте помилки (для третьої — `last?.toFixed(1) ?? 'немає'`).
7. Скомпілюйте і запустіть: `npx tsc && node dist/basics.js`.

**Очікуваний результат:** у теці `dist/` з'явився `basics.js` без анотацій типів, у консолі — значення змінних і `10.5`, `0`.

### Завдання 2. Інтерфейси, об'єднання типів і типізація функцій

1. Створіть `src/library.ts` — модель електронної бібліотеки коледжу.
2. Опишіть типи даних **до** написання функцій:

   ```ts
   type Genre = 'fiction' | 'science' | 'history' | 'it';

   interface Book {
     readonly id: number;
     title: string;
     author: string;
     year: number;
     genre: Genre;
     isbn?: string;
   }

   interface EBook extends Book {
     formatType: 'pdf' | 'epub';
     sizeMb: number;
   }
   ```

3. Напишіть функції:

   ```ts
   function filterByGenre(books: Book[], genre: Genre): Book[] {
     return books.filter((b) => b.genre === genre);
   }

   function findByAuthor(books: Book[], author: string): Book | undefined {
     return books.find((b) => b.author.toLowerCase().includes(author.toLowerCase()));
   }

   function formatBook(book: Book | EBook): string {
     const base = `${book.author}. ${book.title} (${book.year})`;
     if ('formatType' in book) {
       return `${base} [${book.formatType.toUpperCase()}, ${book.sizeMb} МБ]`;
     }
     return base;
   }

   function groupBy<T, K extends string>(items: T[], getKey: (item: T) => K): Record<K, T[]> {
     return items.reduce((acc, item) => {
       const key = getKey(item);
       (acc[key] ??= []).push(item);
       return acc;
     }, {} as Record<K, T[]>);
   }
   ```

4. Створіть масив щонайменше з 6 книг українських авторів (кілька з них — `EBook`):

   ```ts
   const books: (Book | EBook)[] = [
     { id: 1, title: 'Тіні забутих предків', author: 'Михайло Коцюбинський', year: 1911, genre: 'fiction' },
     { id: 2, title: 'Intermezzo', author: 'Михайло Коцюбинський', year: 1908, genre: 'fiction',
       formatType: 'epub', sizeMb: 0.4 },
     // ...ще щонайменше 4 книги
   ];
   ```

5. Виведіть у консоль: книги жанру `fiction`, результат `findByAuthor(books, 'Леся')`, відформатований список (`books.map(formatBook)`), результат `groupBy(books, (b) => b.genre)`.
6. Перевірте, що виклик `filterByGenre(books, 'poetry')` дає помилку компіляції.

**Очікуваний результат:** консоль показує рядки на кшталт `Михайло Коцюбинський. Intermezzo (1908) [EPUB, 0.4 МБ]` і об'єкт, згрупований за жанрами.

### Завдання 3. Типізація даних, отриманих від API

1. Створіть проєкт: `npm create vite@latest api-ts -- --template vanilla-ts`, потім `npm install`.
2. У `src/types.ts` опишіть інтерфейси:

   ```ts
   export interface User { id: number; name: string; email: string; }
   export interface Post { id: number; userId: number; title: string; body: string; }

   export type LoadState =
     | { status: 'loading' }
     | { status: 'error'; message: string }
     | { status: 'success'; data: Post[] };
   ```

3. У `src/api.ts` напишіть узагальнену функцію запиту і функцію-охоронця:

   ```ts
   import type { Post } from './types';

   export async function fetchJson<T>(url: string): Promise<T> {
     const response = await fetch(url);
     if (!response.ok) throw new Error(`HTTP ${response.status}`);
     return response.json() as Promise<T>;
   }

   export function isPost(value: unknown): value is Post {
     if (typeof value !== 'object' || value === null) return false;
     const v = value as Record<string, unknown>;
     return (
       typeof v.id === 'number' &&
       typeof v.userId === 'number' &&
       typeof v.title === 'string' &&
       typeof v.body === 'string'
     );
   }
   ```

4. У `src/main.ts` напишіть `render(state: LoadState)` з `switch` за полем `status`:

   ```ts
   function render(state: LoadState): void {
     const app = document.querySelector<HTMLDivElement>('#app')!;
     switch (state.status) {
       case 'loading':
         app.textContent = 'Завантаження...';
         break;
       case 'error':
         app.textContent = `Помилка: ${state.message}`;
         break;
       case 'success':
         app.innerHTML = state.data
           .map((p) => `<article><h3>${p.title}</h3><p>${p.body}</p></article>`)
           .join('');
         break;
     }
   }
   ```

5. Завантажте користувача з `id = 1` і його пости (`/posts?userId=1`), відфільтруйте масив `raw.filter(isPost)` і покажіть пости з іменем автора у заголовку сторінки.
6. Обробіть помилку в `try...catch` і викличте `render({ status: 'error', message })`.
7. Переконайтеся, що `npm run build` виконується без помилок типів.

**Очікуваний результат:** сторінка спочатку показує «Завантаження...», потім заголовок «Пости: Leanne Graham» і 10 постів. Якщо змінити URL на неіснуючий — повідомлення «Помилка: HTTP 404».

:::tip[Зв'язок із «Міні-магазином»]
Опишіть інтерфейс `Product` для відповіді DummyJSON із вашого навчального проєкту — він знадобиться в самостійній роботі «React-застосунок з TypeScript».
:::

## Методичні рекомендації

- Опрацюйте розділи «The Basics», «Everyday Types» і «Narrowing» з TypeScript Handbook та відповідні розділи книги J. Goldberg «Learning TypeScript». Зверніть увагу на різницю між `type` та `interface` і на те, чому `any` вимикає перевірку.
- Потрібні Node.js (актуальна LTS) і VS Code. Компілюйте командою `npx tsc`, для спостереження за змінами — `npx tsc --watch`.
- У завданні 1 обов'язково увімкніть `"strict": true`. Навмисні помилки (рядок у числовій змінній, метод на значенні, що може бути `undefined`) зафіксуйте скриншотами.
- У завданні 2 спочатку модель даних, потім логіка. Не використовуйте `any`; якщо тип невідомий — `unknown` і звуження.
- У завданні 3 пам'ятайте, що TypeScript не перевіряє дані під час виконання, тому функція-охоронець обов'язкова.
- Наводьте курсор на змінні у VS Code — редактор показує виведений тип. Це найшвидший спосіб зрозуміти, що «думає» компілятор.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
| --- | --- | --- |
| 1–3 | Початковий | Створено проєкт і `tsconfig.json`, частина змінних типізована; компіляція з помилками. |
| 4–6 | Середній | Завдання 1 виконано повністю, завдання 2 частково; є використання `any`, немає скриншотів помилок. |
| 7–9 | Достатній | Виконано завдання 1–2 і основну частину завдання 3; код компілюється в суворому режимі, README оформлено. |
| 10–12 | Високий | Усі завдання виконано без `any`, реалізовано охоронець типу і `render` з повним `switch`, `npm run build` без помилок, змістовні відповіді на контрольні питання; виконано завдання третього рівня. |

## Контрольні питання

1. Що таке TypeScript і в що компілюється код `.ts`? Чи залишаються типи в результуючому коді?
2. Назвіть базові типи TypeScript. Як записати тип масиву рядків і кортежу?
3. Чим тип `any` відрізняється від `unknown`?
4. Як позначити необов'язкову властивість інтерфейсу і властивість лише для читання?
5. Що таке звуження типів? Наведіть три способи звуження значення типу `string | number | null`.
6. Чому оголошений інтерфейс відповіді API не гарантує правильності даних? Як допомагають функції-охоронці типу?
7. Які перевірки вмикає параметр `strict` і чому його рекомендують для нових проєктів?
8. Для чого потрібні узагальнення (generics)? Наведіть приклад.

:::tip[Завдання третього рівня (за бажанням)]
1. Перепишіть на TypeScript власний JavaScript-скрипт із попередніх робіт (щонайменше 50 рядків) у суворому режимі й опишіть, які потенційні помилки виявив компілятор.
2. Розробіть типізовану модель розкладу занять групи (дні, пари, дисципліни, аудиторії, викладачі) з інтерфейсами, літеральними типами й узагальненнями.
:::

## Рекомендована література

1. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
2. [TypeScript Documentation](https://www.typescriptlang.org/docs/) [Електронний ресурс].
3. [MDN Web Docs](https://developer.mozilla.org/uk/) [Електронний ресурс].
4. Босько В. В., Константинова Л. В., Марченко К. М., Улічев О. С. Web-програмування. Частина 1 (frontend): навчальний посібник. Кропивницький: ЦНТУ, 2022. 208 с.
