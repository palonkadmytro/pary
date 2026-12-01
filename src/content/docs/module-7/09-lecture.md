---
title: "Форми, Server Actions, валідація"
description: "Як у Next.js обробляти форми без окремого API: Server Actions і директива \"use server\", FormData, валідація на сервері за допомогою zod, хуки useActionState і useFormStatus, оновлення кешу через revalidatePath/revalidateTag, redirect і правила безпеки серверних дій."
type: lecture
pair: 9
topic: 120
---

## Мета заняття

- Зрозуміти, чим обробка форм у Next.js відрізняється від класичного SPA-підходу «`onSubmit` + `fetch` до API».
- Засвоїти поняття **Server Action** (серверна дія), директиву `"use server"` і правила, за якими пишуться такі функції.
- Навчитися отримувати дані форми через `FormData` і передавати в дію додаткові аргументи.
- Опанувати валідацію на сервері за допомогою бібліотеки **zod** і повернення помилок у форму.
- Вміти використовувати хуки React 19 `useActionState` і `useFormStatus` для стану форми та індикації відправлення.
- Знати, як після мутації оновити дані (`revalidatePath`, `revalidateTag`) і перенаправити користувача (`redirect`).
- Розуміти, чому кожна серверна дія — це публічна точка входу, і які перевірки в ній обов'язкові.

## План лекції

1. Форми у вебі: від HTML до SPA і назад.
2. Server Actions: що це і як працюють.
3. Форма з `action`: `FormData`, додаткові аргументи, прогресивне покращення.
4. Валідація даних на сервері: zod.
5. Хук `useActionState`: стан форми і помилки.
6. Хук `useFormStatus`: кнопка, що «знає» про відправлення.
7. Після мутації: `revalidatePath`, `revalidateTag`, `redirect`, `cookies`.
8. Виклик дій поза формою. Оптимістичні оновлення.
9. Безпека Server Actions.

Приклад для лекції — блог-платформа DevNotes: форма коментаря під постом і форма підписки на розсилку.

## 1. Форми у вебі: від HTML до SPA і назад

### Класична HTML-форма

Звичайна HTML-форма вміє відправляти дані без жодного JavaScript:

```html
<form action="/subscribe" method="post">
  <input type="email" name="email" required />
  <button type="submit">Підписатися</button>
</form>
```

Браузер збирає значення полів з атрибутом `name`, відправляє POST-запит на `/subscribe`, а сервер повертає нову HTML-сторінку. Мінус — повне перезавантаження сторінки і втрата стану інтерфейсу.

### Підхід SPA

У React (модуль 5) і Angular (модуль 6) ми робили інакше: перехоплювали подію `submit`, скасовували стандартну поведінку і самі відправляли запит до API:

```tsx
async function handleSubmit(e: React.FormEvent) {
  e.preventDefault();
  setLoading(true);
  const res = await fetch('/api/subscribe', { method: 'POST', body: JSON.stringify({ email }) });
  setLoading(false);
  if (!res.ok) setError('Не вдалося підписатися');
}
```

Щоб це запрацювало, потрібні: окремий API-маршрут, ручне керування станом `loading`/`error`, серіалізація JSON, а валідацію найчастіше доводиться писати двічі — на клієнті й на сервері.

### Підхід Next.js

Next.js (разом з React 19) повертає ідею HTML-форми, але без її недоліків: атрибут `action` форми може бути **функцією**, яка виконується на сервері. Next.js сам створює для неї точку входу, відправляє дані, оновлює потрібну частину сторінки без повного перезавантаження і повертає результат у компонент.

| | SPA (React/Angular) | Next.js + Server Actions |
|---|---|---|
| Куди відправляються дані | Окремий API-маршрут, який пишемо самі | Функція з `"use server"`, endpoint створює Next.js |
| Формат даних | Зазвичай JSON, серіалізуємо вручну | `FormData` або серіалізовані аргументи |
| Стан завантаження | `useState` / `signal` вручну | `useFormStatus`, `isPending` з `useActionState` |
| Працює без JavaScript | Ні | Так (для форм у серверних компонентах і з `useActionState`) |
| Оновлення даних після відправлення | Повторний запит або оновлення стану | `revalidatePath` / `revalidateTag` на сервері |

## 2. Server Actions: що це і як працюють

**Server Action** (серверна дія, також Server Function) — асинхронна функція, позначена директивою `"use server"`, яка завжди виконується на сервері, але може бути викликана з клієнта: через атрибут `action` форми, `formAction` кнопки або звичайним викликом з обробника подій.

### Два способи оголошення

**1. Inline — усередині серверного компонента.** Директива ставиться першим рядком тіла функції:

```tsx title="src/app/newsletter/page.tsx"
export default function NewsletterPage() {
  async function subscribe(formData: FormData) {
    'use server';
    const email = formData.get('email');
    console.log('Нова підписка:', email); // виведеться в терміналі сервера, не в браузері
  }

  return (
    <form action={subscribe}>
      <input type="email" name="email" required />
      <button type="submit">Підписатися</button>
    </form>
  );
}
```

**2. Окремий модуль.** Директива на початку файлу робить серверними **всі** експортовані з нього функції. Такі дії можна імпортувати і в серверні, і в клієнтські компоненти:

```ts title="src/app/actions.ts"
'use server';

export async function subscribe(formData: FormData) {
  const email = formData.get('email');
  // ... запис у базу даних
}

export async function unsubscribe(email: string) {
  // ...
}
```

:::caution[Клієнтські компоненти не можуть оголошувати дії]
У файлі з `"use client"` не можна написати inline-функцію з `"use server"`. Клієнтський компонент або імпортує дію з окремого модуля, або отримує її пропсом від серверного батька.
:::

### Правила для файлів з `"use server"`

- Експортувати можна **лише асинхронні функції**. Константа (`export const initialState = {...}`) чи синхронна функція спричинить помилку збирання. Типи (`export type ...`) дозволені — під час компіляції вони зникають.
- Аргументи і результат мають бути **серіалізованими** (serializable): рядки, числа, логічні значення, масиви, прості об'єкти, `Date`, `FormData`, `Map`, `Set`. Не можна передати функцію, екземпляр класу чи DOM-елемент.
- Директива пишеться в лапках і саме першим рядком — так само, як `"use client"`.

### Що відбувається під капотом

```text
Браузер                                      Сервер Next.js
───────                                      ──────────────
<form action={subscribe}>
   │ submit
   ▼
POST /newsletter                   ───►   за заголовком Next-Action знаходить
Next-Action: 7f3a…(ID дії)                 функцію subscribe і викликає її
body: multipart/form-data                  з об'єктом FormData
   ▲                                              │
   └──── відповідь: результат дії + RSC-payload ◄─┘
         (оновлене дерево серверних компонентів)
```

Під час збирання кожна дія отримує зашифрований **ідентифікатор**: у клієнтський бандл потрапляє лише посилання з ним, код функції залишається на сервері. Браузер робить POST на **поточну адресу** із заголовком `Next-Action`, а сервер в одній відповіді повертає результат і, якщо дані змінилися, оновлений RSC-payload сторінки — без окремого запиту.

Відкрийте DevTools → Network при відправленні такої форми — ви побачите саме POST-запит на адресу сторінки, а не на `/api/...`.

Ще одна деталь: inline-дія може використовувати змінні з компонента (наприклад, `post.id`). Next.js шифрує такі значення і передає їх на клієнт разом із посиланням на дію, але секрети в замиканні однаково не тримають — їх читають усередині дії з `process.env`.

## 3. Форма з `action`: FormData, додаткові аргументи, прогресивне покращення

### Читання FormData

Дія, передана в `action`, отримує стандартний об'єкт [`FormData`](https://developer.mozilla.org/uk/docs/Web/API/FormData). Ключі — це атрибути `name` полів:

```tsx
<form action={createPost}>
  <input name="title" />
  <textarea name="body" />
  <select name="tag">
    <option value="react">React</option>
    <option value="nextjs">Next.js</option>
  </select>
  <label>
    <input type="checkbox" name="draft" /> Чернетка
  </label>
  <button type="submit">Зберегти</button>
</form>
```

```ts
export async function createPost(formData: FormData) {
  'use server';
  const title = formData.get('title');      // FormDataEntryValue | null
  const draft = formData.get('draft');      // 'on' або null, якщо не позначено
  const tags = formData.getAll('tag');      // масив — для множинного вибору

  // Усі поля відразу (зручно для валідації):
  const raw = Object.fromEntries(formData); // { title: '...', body: '...', tag: '...' }
}
```

Важливо: `formData.get()` повертає `string`, `File` або `null`. Числа і логічні значення приходять **рядками** — їх потрібно перетворити й перевірити. Саме для цього знадобиться валідація (розділ 4).

### Передача додаткових аргументів

Часто дії потрібне значення, якого немає серед полів, — наприклад, `id` поста, до якого пишемо коментар. Є два способи.

**Прихований input:**

```tsx
<form action={addComment}>
  <input type="hidden" name="postId" value={post.id} />
  <textarea name="body" />
  <button type="submit">Надіслати</button>
</form>
```

Значення опиниться в HTML-коді, і користувач може його змінити через DevTools, тому на сервері його однаково треба перевіряти.

**Метод `bind`:**

```tsx
// Дія приймає postId першим аргументом, а FormData — останнім
export async function addComment(postId: number, formData: FormData) { /* ... */ }

// У компоненті
const addCommentToPost = addComment.bind(null, post.id);

<form action={addCommentToPost}>...</form>
```

`Function.prototype.bind` створює нову функцію з «прив'язаним» першим аргументом. Next.js коректно передає прив'язані значення на сервер. Цей спосіб працює і в серверних, і в клієнтських компонентах.

### Прогресивне покращення

**Прогресивне покращення** (progressive enhancement) — підхід, за якого базова функція працює навіть без JavaScript, а JS лише покращує досвід. Форма з серверною дією в серверному компоненті — це звичайна HTML-форма з `method="post"`: якщо JavaScript ще не завантажився (повільний мобільний інтернет) або вимкнений, браузер усе одно відправить її, а Next.js виконає дію і поверне нову сторінку.

Коли JavaScript завантажено, React перехоплює відправлення: сторінка не перезавантажується, стан клієнтських компонентів зберігається.

Після успішної дії React 19 автоматично очищає **неконтрольовані** поля форми. Щоб після помилки зберегти введене, повертайте значення з дії й підставляйте в `defaultValue` (розділ 5).

## 4. Валідація даних на сервері: zod

### Чому саме на сервері

HTML-атрибути (`required`, `minLength`, `type="email"`) і клієнтська перевірка покращують зручність, але **не захищають**: будь-хто може відправити запит в обхід форми — через DevTools, `curl` або скрипт. Тому правило таке:

- клієнтська валідація — для зручності користувача (миттєвий відгук);
- серверна валідація — **обов'язкова**, саме вона гарантує коректність даних.

### Бібліотека zod

[**zod**](https://zod.dev) — бібліотека для опису схем даних у TypeScript. Схема одночасно є і правилом перевірки під час виконання, і джерелом статичного типу. Актуальна мажорна версія — zod 4.

```bash
npm install zod
```

```ts title="src/lib/schemas.ts"
import { z } from 'zod';

export const subscribeSchema = z.object({
  email: z.email('Введіть коректну адресу електронної пошти'),
  name: z
    .string()
    .trim()
    .min(2, "Ім'я має містити щонайменше 2 символи")
    .max(40, "Ім'я задовге"),
  frequency: z.enum(['daily', 'weekly'], 'Оберіть частоту розсилки'),
  age: z.coerce.number().int().min(14, 'Підписка доступна з 14 років').optional(),
});

// Тип виводиться зі схеми автоматично — не потрібно описувати його вдруге
export type SubscribeInput = z.infer<typeof subscribeSchema>;
// { email: string; name: string; frequency: 'daily' | 'weekly'; age?: number }
```

Основні можливості:

| Конструкція | Що перевіряє |
|---|---|
| `z.string().min(n).max(n)` | Рядок заданої довжини |
| `.trim()` | Перед перевіркою прибирає пробіли на краях (і повертає очищене значення) |
| `z.email()`, `z.url()` | Формат email, URL (у zod 4 — функції верхнього рівня) |
| `z.coerce.number()` | Перетворює рядок `"18"` на число `18` — корисно для FormData |
| `z.enum([...])` | Одне зі значень переліку |
| `.optional()`, `.default(v)` | Необов'язкове поле, значення за замовчуванням |
| `.refine(fn, msg)` | Довільна власна перевірка |

### `parse` і `safeParse`

```ts
subscribeSchema.parse(data);      // повертає дані або КИДАЄ ZodError
subscribeSchema.safeParse(data);  // ніколи не кидає, повертає об'єкт-результат
```

У серверних діях зручніше `safeParse`, бо помилки треба не «кинути», а повернути у форму:

```ts
const result = subscribeSchema.safeParse(Object.fromEntries(formData));

if (!result.success) {
  // { formErrors: [], fieldErrors: { email: ['Введіть коректну адресу...'], name: [...] } }
  const { fieldErrors } = z.flattenError(result.error);
  return { errors: fieldErrors };
}

const { email, name } = result.data; // тут дані вже перевірені й мають правильні типи
```

`z.flattenError` перетворює помилку на простий об'єкт «назва поля → масив повідомлень», який легко показати під кожним полем.

:::tip[zod 3 і zod 4]
У старих прикладах трапляється `result.error.flatten()` і `z.string().email()`. У zod 4 ці варіанти ще працюють, але позначені застарілими; рекомендовані — `z.flattenError(error)` і `z.email()`.
:::

## 5. Хук `useActionState`: стан форми і помилки

Серверна дія вміє повертати значення, але звичайна `<form action={fn}>` результат ігнорує. Щоб показати помилки валідації чи повідомлення «Дякуємо!», потрібен хук React 19 **`useActionState`** (імпортується з `react`, працює лише в клієнтських компонентах).

```ts
const [state, formAction, isPending] = useActionState(action, initialState);
```

| Що | Значення |
|---|---|
| `action` | Дія з сигнатурою `(prevState, formData) => newState` |
| `initialState` | Стан до першого відправлення |
| `state` | Те, що повернула дія останнього разу (або `initialState`) |
| `formAction` | «Обгорнута» дія — її передаємо в `<form action>` |
| `isPending` | `true`, поки дія виконується |

Зверніть увагу: дія для `useActionState` отримує **першим** аргументом попередній стан, а `FormData` — другим.

### Дія, що повертає стан

```ts title="src/app/newsletter/actions.ts"
'use server';

import { z } from 'zod';
import { subscribeSchema } from '@/lib/schemas';

export type SubscribeState = {
  ok: boolean;
  message: string;
  errors?: { email?: string[]; name?: string[] };
  fields?: { email: string; name: string };
};

export async function subscribe(
  prevState: SubscribeState,
  formData: FormData,
): Promise<SubscribeState> {
  const raw = {
    email: String(formData.get('email') ?? ''),
    name: String(formData.get('name') ?? ''),
  };

  const result = subscribeSchema.pick({ email: true, name: true }).safeParse(raw);
  if (!result.success) {
    return {
      ok: false,
      message: 'Виправте помилки у формі',
      errors: z.flattenError(result.error).fieldErrors,
      fields: raw, // щоб форма не «забула» введене
    };
  }

  // await db.subscribers.create({ data: result.data });
  return { ok: true, message: `Дякуємо, ${result.data.name}! Перевірте пошту.` };
}
```

### Клієнтська форма

```tsx title="src/app/newsletter/SubscribeForm.tsx"
'use client';

import { useActionState } from 'react';
import { subscribe, type SubscribeState } from './actions';

const initialState: SubscribeState = { ok: false, message: '' };

export default function SubscribeForm() {
  const [state, formAction, isPending] = useActionState(subscribe, initialState);

  return (
    <form action={formAction} noValidate>
      <label htmlFor="name">Ім'я</label>
      <input id="name" name="name" defaultValue={state.fields?.name} />
      {state.errors?.name && <p className="field-error">{state.errors.name[0]}</p>}

      <label htmlFor="email">Email</label>
      <input id="email" name="email" type="email" defaultValue={state.fields?.email} />
      {state.errors?.email && <p className="field-error">{state.errors.email[0]}</p>}

      <button type="submit" disabled={isPending}>
        {isPending ? 'Надсилаємо…' : 'Підписатися'}
      </button>

      {/* aria-live: екранний диктор озвучить повідомлення, коли воно з'явиться */}
      <p aria-live="polite" className={state.ok ? 'msg-ok' : 'msg-error'}>
        {state.message}
      </p>
    </form>
  );
}
```

- `initialState` оголошено в клієнтському файлі, бо з модуля `"use server"` експортувати об'єкт не можна.
- `defaultValue={state.fields?.name}` повертає у поле введене значення після помилки (нагадаємо: React скидає неконтрольовані поля після дії).
- `noValidate` вимикає вбудовані підказки браузера, щоб на занятті було видно саме серверну валідацію. У реальному проєкті HTML-атрибути можна залишити як першу лінію перевірки.

Сторінка `newsletter/page.tsx` залишається серверним компонентом і просто рендерить `<SubscribeForm />`.

Хук має й необов'язковий третій аргумент `permalink` — URL сторінки для переходу, якщо форму відправлено до завантаження JavaScript.

## 6. Хук `useFormStatus`: кнопка, що «знає» про відправлення

`isPending` з `useActionState` доступний лише там, де викликано хук. Якщо кнопку відправлення винесено в окремий повторно використовуваний компонент, зручніше **`useFormStatus`** з пакета `react-dom`:

```tsx title="src/components/SubmitButton.tsx"
'use client';

import { useFormStatus } from 'react-dom';

export default function SubmitButton({ children }: { children: React.ReactNode }) {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending} aria-disabled={pending}>
      {pending ? 'Зачекайте…' : children}
    </button>
  );
}
```

Хук повертає об'єкт `{ pending, data, method, action }` — інформацію про **батьківську** `<form>`, у якій компонент відрендерено: `data` — це `FormData`, що зараз відправляється.

:::caution[Головна помилка з useFormStatus]
Хук працює лише в компоненті, що знаходиться **всередині** `<form>`. Якщо викликати `useFormStatus` у тому самому компоненті, який рендерить `<form>`, `pending` завжди буде `false`. Тому кнопку виносять в окремий дочірній компонент: `<form action={act}><SubmitButton>OK</SubmitButton></form>`.
:::

Коротко: `isPending` з `useActionState` знає про конкретну дію і доступний там, де викликано хук; `useFormStatus` доступний будь-якому компоненту всередині `<form>` — ідеально для універсальної кнопки `SubmitButton`.

## 7. Після мутації: revalidatePath, revalidateTag, redirect, cookies

На минулій лекції ми бачили, що Next.js агресивно кешує дані й сторінки. Отже, після того як дія змінила дані, кеш потрібно **інвалідувати** (invalidate), інакше користувач побачить старий стан.

### `revalidatePath`

```ts
import { revalidatePath } from 'next/cache';

export async function addComment(postId: number, formData: FormData) {
  'use server';
  // ... зберегли коментар
  revalidatePath(`/posts/${postId}`);      // одна конкретна сторінка
  // revalidatePath('/posts/[id]', 'page'); // усі сторінки цього динамічного маршруту
  // revalidatePath('/', 'layout');         // увесь сайт
}
```

Next.js позначає кеш сторінки й даних, отриманих на ній, як застарілий. Оскільки виклик відбувся всередині серверної дії, оновлений RSC-payload повернеться **в тій самій відповіді**, і користувач одразу побачить новий коментар.

### `revalidateTag`

Якщо ті самі дані показуються на багатьох сторінках, точніше інвалідувати за **тегом**, яким позначено запит:

```ts
// Під час завантаження
const res = await fetch('https://dummyjson.com/posts', { next: { tags: ['posts'] } });

// У дії після створення поста
import { revalidateTag } from 'next/cache';
revalidateTag('posts', 'max');
```

:::note[Зміни в Next.js 16]
У Next.js 15 використовувався виклик з одним аргументом — `revalidateTag('posts')`. У Next.js 16 рекомендовано передавати другим аргументом профіль кешування (`'max'` — показати застарілі дані й оновити їх у фоні), а одноаргументна форма позначена застарілою. Для серверних дій з'явилася також функція `updateTag('posts')`, яка інвалідує тег так, щоб користувач **одразу** побачив власні зміни. Якщо у вашому проєкті Next.js 15 — використовуйте одноаргументний `revalidateTag`.
:::

### `redirect`

Після створення сутності користувача зазвичай перенаправляють на її сторінку:

```ts
import { redirect } from 'next/navigation';

export async function createPost(formData: FormData) {
  'use server';
  const post = await savePost(formData);
  revalidatePath('/posts');
  redirect(`/posts/${post.id}`);
}
```

:::danger[redirect не можна ставити всередині try]
`redirect()` працює через викидання спеціального винятку, який перехоплює Next.js. Якщо викликати його в блоці `try`, ваш `catch` «з'їсть» цей виняток і перенаправлення не відбудеться. Робіть мутацію в `try/catch`, а `redirect` — **після** блоку.

```ts
try {
  await savePost(data);
} catch {
  return { message: 'Помилка збереження' };
}
redirect('/posts'); // ✅ поза try
```
:::

### Cookies

У серверних діях cookies можна не лише читати, а й **записувати** (у серверних компонентах — лише читати): `(await cookies()).set('theme', 'dark', { path: '/' })`. Функція `cookies()` з `next/headers` у Next.js 15+ асинхронна.

### Обробка помилок

- **Очікувані** помилки (невалідні дані, «email уже підписаний») **повертайте** як значення стану й показуйте у формі.
- **Неочікувані** (впала база, баг у коді) дозвольте винятку «вилетіти» — його перехопить найближчий `error.tsx`. Не повертайте користувачу `error.message`: там можуть бути внутрішні подробиці. Логуйте їх на сервері.

## 8. Виклик дій поза формою. Оптимістичні оновлення

### Виклик з обробника подій

Серверна дія — це асинхронна функція, тож її можна викликати й без форми, наприклад по кліку. Аргументи передаються напряму, без `FormData`, а виклик обгортають у `startTransition`, щоб React знав про «перехід» і правильно оновив інтерфейс:

```tsx
const [isPending, startTransition] = useTransition();

<button disabled={isPending} onClick={() => startTransition(() => likePost(postId))}>
  ♥ {likes}
</button>
```

### `useOptimistic`

Відповідь сервера приходить із затримкою. Хук **`useOptimistic`** дозволяє показати очікуваний результат **одразу**, а після завершення дії React замінить його справжніми даними (або відкотить, якщо дія завершилася помилкою):

```tsx
'use client';

import { useOptimistic, startTransition } from 'react';

function LikeButton({ postId, likes }: { postId: number; likes: number }) {
  const [optimisticLikes, addLike] = useOptimistic(likes, (current, delta: number) => current + delta);

  function handleClick() {
    startTransition(async () => {
      addLike(1);              // інтерфейс оновився миттєво
      await likePost(postId);  // сервер оновив дані → revalidatePath → нові пропси
    });
  }

  return <button onClick={handleClick}>♥ {optimisticLikes}</button>;
}
```

Оптимістичні оновлення доречні для дій, які майже завжди вдаються: лайки, позначки «прочитано», додавання коментаря.

## 9. Безпека Server Actions

Серверна дія виглядає як звичайна функція, але насправді це **публічний HTTP endpoint**: будь-хто, хто знає її ID (а він є в клієнтському бандлі), може викликати її з довільними аргументами. Тому до неї застосовуються ті самі правила, що й до API.

1. **Перевіряйте автентифікацію і права в кожній дії.** Те, що кнопка «Видалити» показується лише адміну, нічого не гарантує:

   ```ts
   export async function deletePost(id: number) {
     'use server';
     const session = await getSession();          // ваша функція читання сесії
     if (!session || session.role !== 'admin') {
       throw new Error('Недостатньо прав');
     }
     await db.posts.delete({ where: { id } });
     revalidatePath('/posts');
   }
   ```

2. **Валідуйте всі вхідні дані**, навіть аргументи з `bind` і приховані поля. TypeScript-типи параметрів на сервері нічого не перевіряють — дані приходять з мережі.
3. **Повертайте лише потрібне.** Усе, що повернула дія, потрапляє в браузер. Не повертайте весь об'єкт користувача з хешем пароля — лише поля, потрібні інтерфейсу.
4. **Не тримайте секрети в коді, що потрапляє на клієнт.** Ключі API читайте з `process.env` усередині дії.
5. **Захист від CSRF** вбудований: Next.js приймає дії лише методом POST і порівнює заголовок `Origin` із `Host`. Якщо застосунок працює за проксі з іншим доменом, дозволені джерела задаються в `next.config.ts` параметром `serverActions.allowedOrigins` (у Next.js 15 — всередині `experimental`).
6. **Обмеження розміру.** За замовчуванням тіло запиту до дії обмежене 1 МБ — це захищає від завантаження надто великих даних. Ліміт змінюють параметром `serverActions.bodySizeLimit` там само, якщо потрібно приймати файли.

:::tip[Коли Server Action, а коли Route Handler]
Server Actions призначені для мутацій **з власного інтерфейсу** Next.js-застосунку. Якщо дані мають надходити від мобільного застосунку, іншого сайту чи вебхука платіжної системи, потрібен звичайний HTTP API — **Route Handler**. Про нього — на лекції 11.
:::

## Підсумки

- **Server Action** — асинхронна функція з директивою `"use server"`, що виконується на сервері, але викликається з клієнта: через `action` форми, `formAction` кнопки або напряму.
- Дії оголошують inline у серверних компонентах або в окремому модулі; клієнтські компоненти лише імпортують їх. З модуля `"use server"` експортуються тільки асинхронні функції.
- Дія, передана в `action`, отримує **`FormData`**; додаткові аргументи передають через `bind` або приховані поля.
- Форми з діями працюють навіть без JavaScript — це **прогресивне покращення**.
- Валідація на сервері обов'язкова. **zod** описує схему, перевіряє дані (`safeParse`) і дає тип (`z.infer`); `z.flattenError` готує помилки для форми.
- **`useActionState`** зберігає результат дії як стан форми і дає `isPending`; дія отримує `(prevState, formData)`.
- **`useFormStatus`** повідомляє дочірнім компонентам форми, що вона відправляється.
- Після мутації — `revalidatePath`/`revalidateTag` для оновлення кешу і `redirect` (поза `try`) для переходу.
- Кожна дія — публічний endpoint: перевіряйте права, валідуйте дані, не повертайте зайвого.

## Контрольні питання

1. Чим обробка форми через Server Action відрізняється від підходу «`onSubmit` + `fetch` до API»?
2. Що робить директива `"use server"`? Де її можна розміщувати і які обмеження діють на файл з цією директивою?
3. Як Next.js викликає серверну дію під капотом? Який HTTP-запит при цьому відправляється?
4. Чому числові поля форми потрібно перетворювати на сервері? Як це зробити за допомогою zod?
5. Як передати в дію `id` поста, якого немає серед полів форми? Порівняйте два способи.
6. Чим `parse` відрізняється від `safeParse`? Який метод зручніший у серверній дії і чому?
7. Яку сигнатуру має дія, що використовується з `useActionState`? Що повертає цей хук?
8. Чому `useFormStatus` повертає `pending: false`, якщо викликати його в компоненті, що рендерить `<form>`?
9. Для чого викликати `revalidatePath` після мутації? Чим він відрізняється від `revalidateTag`?
10. Чому `redirect` не можна викликати всередині блоку `try`?
11. Чому серверну дію вважають публічним endpoint-ом? Наведіть три обов'язкові перевірки в ній.

## Домашнє завдання

1. Опишіть zod-схему `postSchema` для форми нового поста DevNotes: `title` (5–120 символів, без пробілів на краях), `body` (щонайменше 20 символів), `tags` (рядок через кому, який після перевірки перетворюється на масив від 1 до 5 тегів — підказка: `.transform()`), `userId` (ціле додатне число, приходить рядком). Виведіть тип через `z.infer` і запишіть, який тип вийде.
2. Напишіть (на папері або у файлі) серверну дію `createPost(prevState, formData)`, яка валідує дані схемою із завдання 1, повертає помилки полів у стані, а в разі успіху викликає `revalidatePath('/posts')` і `redirect`. Позначте, де саме має бути `try/catch`.
3. Повторіть лекцію 7 про кешування: запишіть, яку стратегію кешування має у вашому проєкті DevNotes сторінка `/posts/[id]` і запит коментарів. Це знадобиться на практичній 10, де ми додамо форму коментаря.

**Що здати:** файл зі схемою і дією (`.ts`) та короткі відповіді на завдання 3.
