---
title: "JSON, серіалізація та десеріалізація"
description: "Поняття серіалізації, синтаксис і типи даних JSON, поведінка JSON.stringify для різних значень, параметри replacer і space, метод toJSON, JSON.parse з функцією reviver і відновленням дат, обробка помилок розбору, перевірка структури даних, глибоке копіювання через structuredClone і типові пастки JSON."
type: lecture
pair: 18
topic: 49
---

## Мета заняття

- Зрозуміти поняття серіалізації та десеріалізації і місця, де вони потрібні у вебзастосунку.
- Досконало знати синтаксис JSON і відрізняти валідний JSON від невалідного.
- Передбачати результат `JSON.stringify` для будь-яких значень: `undefined`, функцій, `NaN`, дат, `Map`, циклічних посилань.
- Керувати серіалізацією за допомогою параметрів `replacer`, `space` і методу `toJSON`.
- Відновлювати складні типи (дати) під час розбору за допомогою `reviver`.
- Безпечно розбирати JSON з ненадійних джерел: обробка `SyntaxError` і перевірка структури.
- Обирати між `JSON` і `structuredClone` для глибокого копіювання.

## План лекції

1. Серіалізація і десеріалізація.
2. Синтаксис JSON.
3. `JSON.stringify`: як перетворюються значення.
4. Параметри `replacer` і `space`.
5. Метод `toJSON`.
6. `JSON.parse` і функція `reviver`.
7. Помилки розбору.
8. Перевірка структури даних.
9. Глибоке копіювання: JSON чи `structuredClone`.
10. JSON на практиці і типові пастки.

## 1. Серіалізація і десеріалізація

Об'єкти JavaScript існують лише в оперативній пам'яті конкретної вкладки браузера. Щоб передати їх серверу, зберегти у сховищі чи записати у файл, їх треба перетворити на послідовність символів або байтів.

- **Серіалізація** (serialization) — перетворення структури даних у формат для передавання або зберігання (у нас — у рядок JSON).
- **Десеріалізація** (deserialization), або **розбір** (parsing), — зворотне перетворення: рядок → структура даних.

```text
    об'єкт у пам'яті                  рядок                    об'єкт у пам'яті
 { title: 'Кава', amount: 60 } ──JSON.stringify──► '{"title":"Кава","amount":60}' ──JSON.parse──► { title: 'Кава', amount: 60 }
                                         │
                       мережа · localStorage · файл · буфер обміну
```

Де ми вже серіалізували дані в «Трекері витрат»:

| Місце | Серіалізація | Десеріалізація |
|---|---|---|
| Файл `data/expenses.json` (практична 11) | написано вручну | `response.json()` |
| Курси НБУ (практична 11) | сервер НБУ | `response.json()` |
| `localStorage` (практична 14) | `JSON.stringify(expenses)` | `JSON.parse(raw)` |
| Експорт / імпорт файлу (практична 14) | `JSON.stringify(expenses, null, 2)` | `JSON.parse(await file.text())` |

Існують і інші формати серіалізації: XML, YAML, CSV, двійкові (Protocol Buffers, MessagePack). Але JSON став стандартом для вебу: він компактний, читається людиною і має вбудовану підтримку в JavaScript та практично в усіх мовах програмування.

## 2. Синтаксис JSON

**JSON** (JavaScript Object Notation) описаний у стандарті RFC 8259 і ECMA-404. Документ JSON — це одне значення одного з шести типів:

| Тип | Приклад | Примітки |
|---|---|---|
| Об'єкт | `{"id": 1, "tags": []}` | ключі — лише рядки в подвійних лапках |
| Масив | `[1, "два", null]` | елементи будь-яких типів JSON |
| Рядок | `"Привіт\n\"світ\""` | лише подвійні лапки; спецсимволи екрануються |
| Число | `42`, `-3.5`, `1.2e3` | без `NaN`, `Infinity`, ведучих нулів (`007`), `+`, шістнадцяткових |
| Логічне | `true`, `false` | лише малими літерами |
| `null` | `null` | `undefined` у JSON немає |

```json
{
  "app": "expense-tracker",
  "version": 1,
  "exportedAt": "2026-03-02T10:15:00.000Z",
  "expenses": [
    { "id": 1, "title": "Кава", "amount": 60, "category": "Їжа", "date": "2026-03-02" },
    { "id": 2, "title": "Таксі \"Уклон\"", "amount": 180.5, "category": "Транспорт", "date": "2026-03-01" }
  ],
  "settings": null
}
```

### Екранування в рядках

| Послідовність | Значення |
|---|---|
| `\"` | подвійна лапка |
| `\\` | зворотна скісна риска |
| `\n`, `\t`, `\r` | новий рядок, табуляція, повернення каретки |
| `А` | символ Unicode за кодом (тут — «А») |

Кирилицю і емодзі в JSON можна писати напряму — файл має бути в кодуванні UTF-8.

### Валідний чи ні?

| Фрагмент | Валідний? | Причина |
|---|---|---|
| `{"a": 1}` | так | |
| `{a: 1}` | ні | ключ без лапок |
| `{'a': 1}` | ні | одинарні лапки |
| `{"a": 1,}` | ні | кома після останньої властивості |
| `[1, 2, 3]` | так | масив може бути кореневим значенням |
| `"просто рядок"` | так | будь-яке значення може бути кореневим |
| `{"a": undefined}` | ні | `undefined` не є типом JSON |
| `{"a": 1} // коментар` | ні | коментарів у JSON немає |
| `{"n": 0.5}` / `{"n": .5}` | так / ні | перед крапкою обов'язкова цифра |

:::tip[Перевірка JSON]
Найпростіший валідатор — консоль браузера: `JSON.parse('...')`. Редактор VS Code підсвічує помилки у файлах `.json`. Для конфігураційних файлів з коментарями (наприклад, `tsconfig.json`) використовується розширений формат JSONC, який стандартний `JSON.parse` не розуміє.
:::

## 3. `JSON.stringify`: як перетворюються значення

```js
JSON.stringify(value, replacer, space);
```

Повертає рядок JSON (або `undefined`, якщо значення не серіалізується). Розглянемо, що відбувається з різними типами:

| Значення | У властивості об'єкта | В елементі масиву | Як корінь |
|---|---|---|---|
| рядок, число, `true`/`false`, `null` | як є | як є | як є |
| `undefined` | властивість **пропускається** | `null` | `undefined` (не рядок!) |
| функція | пропускається | `null` | `undefined` |
| `Symbol` | пропускається | `null` | `undefined` |
| `NaN`, `Infinity` | `null` | `null` | `'null'` |
| `Date` | рядок ISO 8601 | рядок ISO | рядок ISO |
| `Map`, `Set` | `{}` | `{}` | `'{}'` |
| `BigInt` | `TypeError` | `TypeError` | `TypeError` |
| циклічне посилання | `TypeError` | `TypeError` | — |

```js
const data = {
  title: 'Кава',
  note: undefined,
  format() {},
  amount: NaN,
  createdAt: new Date('2026-03-02T10:00:00Z'),
  tags: new Set(['ранок']),
  list: [1, undefined, () => {}],
};

JSON.stringify(data);
// '{"title":"Кава","amount":null,"createdAt":"2026-03-02T10:00:00.000Z","tags":{},"list":[1,null,null]}'
```

Зверніть увагу:

- `note` і `format` **зникли** — після `parse` властивостей не буде взагалі;
- `NaN` став `null` — наприклад, `Number('')` → `0`, але `Number('abc')` → `NaN`, і помилка у формі може непомітно «з'їсти» суму;
- `Set` став порожнім об'єктом — дані втрачено без жодного попередження;
- елементи масиву не пропускаються, а стають `null`, щоб не зсувати індекси.

### Циклічні посилання

```js
const category = { name: 'Їжа', items: [] };
const expense = { title: 'Кава', category };
category.items.push(expense); // expense → category → expense → ...

JSON.stringify(expense);
// TypeError: Converting circular structure to JSON
```

JSON — це **дерево**, а не граф: він не вміє описати посилання. Розв'язок — зберігати зв'язки через ідентифікатори (`categoryId: 3`), як у базах даних.

### Порядок властивостей

`JSON.stringify` виводить властивості в порядку їх перебору: спочатку цілочисельні ключі за зростанням, потім рядкові в порядку додавання. Тому два об'єкти з однаковими даними, але різним порядком додавання властивостей, дадуть **різні** рядки — порівнювати об'єкти через `JSON.stringify(a) === JSON.stringify(b)` ненадійно.

## 4. Параметри `replacer` і `space`

### `space` — форматування

```js
const expense = { id: 1, title: 'Кава', amount: 60 };

JSON.stringify(expense, null, 2);
// {
//   "id": 1,
//   "title": "Кава",
//   "amount": 60
// }

JSON.stringify(expense, null, '\t'); // відступ табуляцією
```

Відступ — число від 0 до 10 (кількість пробілів) або рядок до 10 символів. Для передавання мережею і сховища відступи не потрібні (зайві байти), для файлів, які читатиме людина, — бажані. Саме тому під час експорту на практичній 14 ми використали `JSON.stringify(expenses, null, 2)`.

### `replacer` — масив дозволених ключів

```js
const user = { id: 7, name: 'Оля', email: 'olia@example.com', password: 'secret123' };

JSON.stringify(user, ['id', 'name']);
// '{"id":7,"name":"Оля"}'
```

Масив працює як «білий список» на **всіх** рівнях вкладеності, тому для вкладених об'єктів треба перелічити і їхні ключі.

### `replacer` — функція

Функція викликається для кожної пари «ключ — значення», починаючи з кореня (з порожнім ключем `''`). Те, що вона поверне, потрапить у JSON; якщо поверне `undefined` — властивість буде пропущено.

```js
const state = {
  expenses: [{ id: 1, title: 'Кава', amount: 60.456 }],
  categories: new Set(['Їжа', 'Транспорт']),
  token: 'abc.def.ghi',
};

const json = JSON.stringify(state, (key, value) => {
  if (key === 'token') return undefined;                // не зберігати секрети
  if (value instanceof Set) return [...value];          // Set → масив
  if (typeof value === 'number') return Math.round(value * 100) / 100; // 2 знаки
  return value;
}, 2);
```

```json
{
  "expenses": [
    {
      "id": 1,
      "title": "Кава",
      "amount": 60.46
    }
  ],
  "categories": [
    "Їжа",
    "Транспорт"
  ]
}
```

## 5. Метод `toJSON`

Якщо в об'єкта є метод `toJSON`, `JSON.stringify` серіалізує **результат цього методу**, а не сам об'єкт. Саме так працює `Date`:

```js
const date = new Date('2026-03-02T10:00:00Z');
date.toJSON(); // '2026-03-02T10:00:00.000Z' — те саме, що toISOString()
```

Метод можна визначити у власних класах, щоб керувати їхнім JSON-представленням:

```js
class Money {
  constructor(amount, currency = 'UAH') {
    this.amount = amount;
    this.currency = currency;
  }

  toString() {
    return `${this.amount.toFixed(2)} ${this.currency}`;
  }

  toJSON() {
    return { amount: Math.round(this.amount * 100), currency: this.currency }; // у копійках
  }
}

JSON.stringify({ title: 'Кава', price: new Money(60.5) });
// '{"title":"Кава","price":{"amount":6050,"currency":"UAH"}}'
```

Порядок обробки для кожного значення: спочатку викликається `toJSON` (якщо є), потім `replacer` (якщо є), потім стандартні правила з таблиці розділу 3.

## 6. `JSON.parse` і функція `reviver`

```js
JSON.parse(text, reviver);
```

`JSON.parse` створює **нові** об'єкти й масиви. У результаті лише типи JSON: об'єкти, масиви, рядки, числа, логічні значення, `null`. Жодних дат, класів, `Map`, методів.

```js
const restored = JSON.parse('{"title":"Кава","createdAt":"2026-03-02T10:00:00.000Z"}');
typeof restored.createdAt;          // 'string', а не Date!
restored.createdAt.getFullYear();   // TypeError: getFullYear is not a function
```

### `reviver` — відновлення типів

Функція `reviver` викликається для кожної пари «ключ — значення» **знизу вгору** (спочатку вкладені значення, наприкінці — корінь з ключем `''`). Її результат замінює значення.

```js
const ISO_DATE_TIME = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?Z$/;

function reviveDates(key, value) {
  if (typeof value === 'string' && ISO_DATE_TIME.test(value)) {
    return new Date(value);
  }
  return value;
}

const backup = JSON.parse(text, reviveDates);
backup.exportedAt instanceof Date; // true
```

Відновлення `Set` і `Map` вимагає домовленості про формат, наприклад:

```js
// Серіалізація: Map → { "__type": "Map", "entries": [[k, v], ...] }
const replacer = (key, value) =>
  value instanceof Map ? { __type: 'Map', entries: [...value] } : value;

// Десеріалізація
const reviver = (key, value) =>
  value?.__type === 'Map' ? new Map(value.entries) : value;

const stats = new Map([['Їжа', 560], ['Транспорт', 180]]);
const copy = JSON.parse(JSON.stringify(stats, replacer), reviver);
copy.get('Їжа'); // 560
```

:::note[Чому дату в трекері ми зберігаємо рядком]
У моделі витрати поле `date` — рядок `'YYYY-MM-DD'`, а не `Date`. Такий рядок однаково виглядає в коді, у JSON, у полі `<input type="date">`, правильно сортується через `localeCompare` і не має проблем з часовими поясами. Об'єкт `Date` створюємо лише тоді, коли потрібні обчислення з датами.
:::

## 7. Помилки розбору

Якщо рядок не є валідним JSON, `JSON.parse` кидає `SyntaxError`:

```js
JSON.parse("{'title': 'Кава'}");
// SyntaxError: Expected property name or '}' in JSON at position 1

JSON.parse('');           // SyntaxError: Unexpected end of JSON input
JSON.parse('undefined');  // SyntaxError: "undefined" is not valid JSON
JSON.parse(null);         // null — аргумент перетворюється на рядок 'null'
```

Звідки береться невалідний JSON на практиці:

- сервер повернув HTML-сторінку помилки (`<!DOCTYPE html>...`) замість JSON;
- користувач вручну відредагував значення в DevTools або підсунув «не той» файл для імпорту;
- дані збережено старою версією застосунку або іншим сайтом з того самого джерела;
- рядок обрізано (переповнення сховища, обрив з'єднання).

### Безпечний розбір

```js
function safeParse(text, fallback = null) {
  try {
    return JSON.parse(text);
  } catch (error) {
    console.warn('Некоректний JSON:', error.message);
    return fallback;
  }
}

const settings = safeParse(localStorage.getItem('expense-tracker:settings'), {});
```

:::caution[Не використовуйте eval для JSON]
Колись JSON розбирали через `eval('(' + text + ')')`. Це небезпечно: рядок може містити довільний код, який виконається з правами вашої сторінки. `JSON.parse` розпізнає **лише** дані й ніколи не виконує код.
:::

### `response.json()` — той самий `JSON.parse`

Метод `response.json()` читає тіло відповіді як текст і викликає `JSON.parse`. Якщо тіло — не JSON, його проміс відхиляється з `SyntaxError`. Щоб у повідомленні про помилку побачити, що саме прийшло, можна читати текст вручну:

```js
const text = await response.text();
try {
  return JSON.parse(text);
} catch {
  throw new Error(`Очікувався JSON, отримано: ${text.slice(0, 80)}…`);
}
```

## 8. Перевірка структури даних

Успішний `JSON.parse` гарантує лише, що рядок **синтаксично** правильний. Він не гарантує, що всередині саме те, що очікує програма:

```js
JSON.parse('42');                       // 42 — число, а не масив витрат
JSON.parse('{"title": 123}');           // title — число, а не рядок
JSON.parse('[{"id": "1"}]');            // id — рядок, немає amount
```

Тому дані з будь-якого зовнішнього джерела перевіряють за схемою. На практичній 14 ми написали функції `isValidExpense` і `isValidExpenseList`:

```js
function isValidExpense(item) {
  return (
    item !== null &&
    typeof item === 'object' &&
    Number.isFinite(item.id) &&
    typeof item.title === 'string' &&
    item.title.trim() !== '' &&
    Number.isFinite(item.amount) &&
    item.amount > 0 &&
    CATEGORIES.includes(item.category) &&
    /^\d{4}-\d{2}-\d{2}$/.test(item.date)
  );
}
```

Повний ланцюжок обробки зовнішніх даних:

```text
 текст ──► JSON.parse ──► перевірка структури ──► нормалізація ──► стан застосунку
            │ SyntaxError        │ не та структура       (значення за замовчуванням,
            ▼                    ▼                        перетворення типів)
         fallback / повідомлення про помилку
```

**Нормалізація** — приведення даних до очікуваного вигляду: додати відсутні поля зі значеннями за замовчуванням, обрізати пробіли, перетворити рядок-число на число.

```js
function normalizeSettings(raw) {
  return {
    theme: raw?.theme === 'dark' ? 'dark' : 'light',
    currency: ['UAH', 'USD', 'EUR'].includes(raw?.currency) ? raw.currency : 'UAH',
    pageSize: Number.isInteger(raw?.pageSize) && raw.pageSize > 0 ? raw.pageSize : 20,
  };
}

const settings = normalizeSettings(safeParse(localStorage.getItem('expense-tracker:settings')));
```

У великих проєктах для цього використовують бібліотеки опису схем (Zod, Valibot) або JSON Schema, а TypeScript додає перевірку типів на етапі написання коду.

## 9. Глибоке копіювання: JSON чи `structuredClone`

На лекції 6 ми з'ясували, що spread (`{ ...obj }`) створює **поверхневу** копію: вкладені об'єкти залишаються спільними. Довгий час популярним прийомом глибокого копіювання був «JSON-цикл»:

```js
const copy = JSON.parse(JSON.stringify(original));
```

Він працює для простих даних, але успадковує всі втрати з розділу 3. Сучасна альтернатива — вбудована функція `structuredClone`:

```js
const original = {
  title: 'Кава',
  createdAt: new Date(),
  tags: new Set(['ранок']),
  meta: { source: 'import' },
};

const viaJson = JSON.parse(JSON.stringify(original));
const viaClone = structuredClone(original);

viaJson.createdAt instanceof Date;   // false — рядок
viaClone.createdAt instanceof Date;  // true
viaJson.tags;                        // {}
viaClone.tags;                       // Set(1) {'ранок'}
viaClone.meta === original.meta;     // false — глибока копія
```

| | `JSON.parse(JSON.stringify(x))` | `structuredClone(x)` |
|---|---|---|
| `Date`, `Map`, `Set`, типізовані масиви | втрачаються | копіюються |
| `undefined`, `NaN`, `Infinity` | втрачаються / стають `null` | зберігаються |
| Циклічні посилання | `TypeError` | підтримуються |
| Функції, вузли DOM | пропускаються | `DataCloneError` |
| Методи класів, прототип | втрачаються | втрачаються (звичайний об'єкт) |
| Результат — рядок для збереження | так | ні, лише копія в пам'яті |

Висновок: для **копіювання** в пам'яті використовуйте `structuredClone`; для **збереження і передавання** — JSON.

## 10. JSON на практиці і типові пастки

### Великі числа

Числа в JavaScript мають подвійну точність (64-бітні), тому цілі числа більші за `Number.MAX_SAFE_INTEGER` (2^53 − 1 ≈ 9·10^15) втрачають точність під час розбору:

```js
JSON.parse('{"id": 12345678901234567890}').id; // 12345678901234567000
```

Тому великі ідентифікатори (наприклад, у Twitter/X API, банківських системах) сервери передають **рядками**: `"id": "12345678901234567890"`.

### Гроші

`JSON.stringify(0.1 + 0.2)` дасть `'0.30000000000000004'`. Для грошових сум або округлюють перед збереженням, або зберігають у найменших одиницях (копійках) цілими числами.

### Подвійна серіалізація

```js
const json = JSON.stringify(expenses);
localStorage.setItem('key', JSON.stringify(json)); // рядок серіалізовано вдруге
JSON.parse(localStorage.getItem('key'));           // '[{"id":1,...}]' — рядок, а не масив!
```

### Підсумкова таблиця пасток

| Пастка | Наслідок | Як уникнути |
|---|---|---|
| Збереження об'єкта без `stringify` | у сховищі `'[object Object]'` | `JSON.stringify` перед записом |
| `JSON.parse` без `try...catch` для зовнішніх даних | застосунок падає при пошкоджених даних | `safeParse` з fallback |
| Очікування `Date` після `parse` | `getFullYear is not a function` | рядки дат або `reviver` |
| `Map` / `Set` у стані | після збереження — порожні `{}` | перетворювати на масиви або `replacer` |
| Порівняння об'єктів через `stringify` | хибні розбіжності через порядок ключів | порівнювати поля явно |
| `NaN` у даних форми | у JSON потрапляє `null` | перевіряти `Number.isFinite` перед збереженням |
| Довіра до структури після `parse` | помилки в іншій частині коду | перевірка і нормалізація |
| Відступи в даних для мережі / сховища | зайві байти | `space` лише для файлів і налагодження |

## Підсумки

- Серіалізація перетворює дані на рядок для передавання і зберігання, десеріалізація — навпаки; у вебі стандартним форматом є JSON.
- JSON підтримує лише об'єкти, масиви, рядки, числа, логічні значення і `null`; ключі та рядки — лише в подвійних лапках, без коментарів і завершальних ком.
- `JSON.stringify` пропускає `undefined`, функції й символи у властивостях, перетворює `NaN` на `null`, дати — на рядки ISO, `Map`/`Set` — на `{}`, а на циклічних посиланнях і `BigInt` кидає `TypeError`.
- Параметр `replacer` фільтрує або перетворює значення, `space` форматує вивід, метод `toJSON` задає JSON-представлення об'єкта.
- `JSON.parse` створює лише типи JSON; `reviver` дозволяє відновити дати та інші типи.
- Невалідний JSON призводить до `SyntaxError`; дані із зовнішніх джерел розбираємо в `try...catch`, потім перевіряємо структуру і нормалізуємо.
- Для глибокого копіювання в пам'яті використовуємо `structuredClone`, для збереження і передавання — JSON.

## Контрольні питання

1. Що таке серіалізація і десеріалізація? Наведіть чотири місця у вебзастосунку, де вони потрібні.
2. Які типи даних підтримує JSON? Чим синтаксис JSON суворіший за літерал об'єкта JavaScript?
3. Які з фрагментів є валідним JSON: `{"a":1,}`, `[1,2]`, `'текст'`, `"текст"`, `{"a":NaN}`? Поясніть.
4. Що станеться з властивостями `undefined`, функціями, `NaN` і `Date` під час `JSON.stringify`? А з елементами масиву `undefined`?
5. Чому `JSON.stringify` не може серіалізувати циклічну структуру? Як зберігати зв'язки між об'єктами?
6. Для чого параметр `replacer`? Чим відрізняються його форми у вигляді масиву і функції?
7. Що таке метод `toJSON` і де він використовується у вбудованих об'єктах?
8. Як за допомогою `reviver` відновити об'єкти `Date` після розбору?
9. Які причини появи невалідного JSON у реальному застосунку? Як захиститися від падіння програми?
10. Чому після успішного `JSON.parse` дані все одно треба перевіряти?
11. Порівняйте `JSON.parse(JSON.stringify(x))` і `structuredClone(x)`. Коли що використовувати?
12. Чому великі ідентифікатори в API часто передають рядками?

## Домашнє завдання

1. Не запускаючи код, запишіть результат, потім перевірте в консолі:

   ```js
   JSON.stringify({ a: undefined, b: [undefined, NaN], c: () => 1, d: new Date(0) });
   JSON.stringify([new Map([[1, 2]]), new Set([1])]);
   JSON.parse('{"x": 1, "x": 2}');
   JSON.stringify('рядок');
   JSON.parse('"рядок"');
   ```

2. Напишіть функцію `exportBackup(expenses)`, яка повертає рядок JSON з полями `app`, `version`, `exportedAt` (поточна дата, `Date`) і `expenses`, з відступом 2 пробіли, при цьому суми округлюються до двох знаків через `replacer`. Напишіть `importBackup(text)`, яка розбирає рядок, відновлює `exportedAt` як `Date` через `reviver`, перевіряє `app` і `version` та повертає масив витрат або кидає зрозумілу помилку.
3. Створіть об'єкт із вкладеними об'єктами, `Date`, `Set` і циклічним посиланням. Порівняйте поведінку JSON-циклу і `structuredClone`, результати занесіть у таблицю.
