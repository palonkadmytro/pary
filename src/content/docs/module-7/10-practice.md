---
title: "Форми і Server Actions"
description: "Додаємо в DevNotes форму коментаря під постом: схема zod, серверна дія з POST-запитом на DummyJSON /comments/add, хуки useActionState і useFormStatus, показ помилок валідації під полями, оновлення сторінки через revalidatePath і перевірка роботи форми без JavaScript."
type: practice
pair: 10
topic: 121
---

## Мета роботи

- Встановити бібліотеку zod і описати схему валідації коментаря.
- Написати серверну дію (Server Action) `addComment`, яка перевіряє дані, відправляє POST-запит на `https://dummyjson.com/comments/add` і повертає стан форми.
- Передати в дію `id` поста через `bind`.
- Створити клієнтський компонент `CommentForm` з `useActionState` і кнопку `SubmitButton` з `useFormStatus`.
- Показувати помилки валідації під полями, зберігати введені значення після помилки й очищати форму після успіху.
- Оновити сторінку поста після додавання коментаря за допомогою `revalidatePath`.
- Дослідити запит серверної дії в DevTools і перевірити, що форма працює навіть з вимкненим JavaScript.

## Що потрібно

| Програма | Призначення |
|---|---|
| **Node.js LTS** (20.9 або новіша) | Запуск Next.js |
| **VS Code** з розширеннями ESLint і Prettier | Редактор коду |
| Проєкт **`devnotes`** після практичної 8 | Вихідна точка цієї роботи |
| Браузер з DevTools (Chrome, Edge або Firefox) | Перевірка запитів і вимкнення JavaScript |

Стан проєкту після практичної 8 (назви ваших файлів можуть трохи відрізнятися — орієнтуйтеся на зміст):

```text
devnotes/src/
├── app/
│   ├── layout.tsx              # кореневий layout: Header, ThemeToggle, globals.css
│   ├── page.tsx                # головна
│   ├── globals.css
│   ├── about/page.tsx
│   └── posts/
│       ├── layout.tsx          # вкладений layout розділу постів
│       ├── page.tsx            # список: пошук ?q=, пагінація ?page=
│       ├── loading.tsx
│       ├── error.tsx
│       └── [id]/
│           ├── page.tsx        # пост + <Suspense> з коментарями, generateStaticParams
│           └── not-found.tsx
├── components/
│   ├── Header.tsx
│   ├── NavLink.tsx             # "use client", usePathname
│   ├── ThemeToggle.tsx         # "use client"
│   ├── LikeButton.tsx          # "use client"
│   ├── PostCard.tsx
│   ├── Pagination.tsx
│   ├── SearchForm.tsx
│   └── Comments.tsx            # async серверний компонент
└── lib/
    ├── api.ts                  # API_URL, getPosts, getPost, getPostComments, getUser
    └── types.ts                # Post, Comment, User, ...Response
```

Ключові типи з `src/lib/types.ts`, на які спирається ця робота:

```ts title="src/lib/types.ts (фрагмент)"
export type CommentUser = {
  id: number;
  username: string;
  fullName: string;
};

export type Comment = {
  id: number;
  body: string;
  postId: number;
  likes: number;
  user: CommentUser;
};

export type CommentsResponse = {
  comments: Comment[];
  total: number;
  skip: number;
  limit: number;
};
```

:::note
Якщо практичну 8 не завершено, спершу доведіть до робочого стану сторінку `/posts/[id]`: вона має показувати пост і список коментарів з `https://dummyjson.com/posts/{id}/comments`.
:::

## Короткі теоретичні відомості

**Server Action** — асинхронна функція з директивою `"use server"`, що виконується на сервері. Передана в атрибут `action` форми, вона отримує `FormData`; при відправленні Next.js робить POST-запит на адресу поточної сторінки із заголовком `Next-Action`, виконує функцію і в тій самій відповіді повертає її результат та оновлене дерево серверних компонентів.

Схема роботи форми коментаря, яку ми побудуємо:

```text
CommentForm ("use client")
  useActionState(addComment.bind(null, postId), initialState)
        │  submit (FormData: author, body)
        ▼
addComment(postId, prevState, formData)   ← "use server", src/app/posts/[id]/actions.ts
  1. commentSchema.safeParse(...)          → помилки? повертаємо { status: 'error', errors, fields }
  2. POST https://dummyjson.com/comments/add
  3. зберігаємо коментар у локальному сховищі
  4. revalidatePath(`/posts/${postId}`)
  5. return { status: 'success', message }
        │
        ▼
Сторінка /posts/[id] перерендерюється → Comments показує новий коментар
CommentForm отримує новий state → повідомлення «Коментар додано!»
```

:::caution[DummyJSON не зберігає дані]
`POST /comments/add` лише **імітує** створення: повертає новий коментар з `id`, але наступний запит `GET /posts/{id}/comments` його не покаже. Щоб побачити роботу `revalidatePath`, ми збережемо створені коментарі в пам'яті сервера (модуль `comments-store.ts`). Це навчальне спрощення: у реальному проєкті на цьому місці була б база даних.
:::

## Завдання різних рівнів складності

Спершу ознайомтеся з завданнями і оберіть рівень, на який претендуєте; хід роботи (нижче) — обов'язкова основа для всіх рівнів. Рівні **накопичувальні**: для оцінки рівня потрібно виконати й завдання всіх попередніх рівнів. На кожному рівні є завдання різних форм: тест, встановлення відповідності, аналіз фрагмента коду, пошук помилок, порівняння рішень і написання коду. Для завдань з кодом `npm run build` і `npm run lint` мають проходити без помилок.

| Рівень | Що виконати | Бали |
|---|---|---|
| Початковий | Хід роботи частково (кроки 1–6) або тест 1.1 менше ніж на 4 бали | 1–3 |
| Середній | Хід роботи повністю + рівень 1: тест, відповідність, завдання з кодом | 4–6 |
| Достатній | Середній рівень + рівень 2: аналіз фрагмента, пошук помилок, одне завдання з кодом на вибір | 7–9 |
| Високий | Достатній рівень + рівень 3: порівняння рішень і одне творче завдання з поясненням на захисті | 10–12 |

### Рівень 1. Базовий (4–6 балів)

**1.1. Тест.** Оберіть одну правильну відповідь.

1. Яка директива на початку файлу позначає, що всі його експорти — серверні дії?
   а) `'use client'`; б) `'use server'`; в) `'server-only'`; г) `'use action'`.
2. Який хук зберігає стан, що повертає серверна дія (помилки, повідомлення)?
   а) `useState`; б) `useEffect`; в) `useActionState`; г) `useFormStatus`.
3. Де працює хук `useFormStatus`?
   а) у клієнтському компоненті, розміщеному всередині `<form>`; б) у будь-якому серверному компоненті; в) у файлі `actions.ts`; г) у кореневому `layout.tsx`.
4. Що робить виклик `revalidatePath('/posts/1')`?
   а) перенаправляє користувача на `/posts/1`; б) видаляє сторінку з сайту; в) перевіряє дані форми; г) оновлює кеш сторінки, щоб показати нові дані.
5. Що повертає `schema.safeParse(data)`, якщо дані не пройшли перевірку?
   а) кидає виняток `ZodError`; б) об'єкт `{ success: false, error }`; в) `null`; г) `undefined`.
6. Чому `redirect()` не можна викликати всередині `try`?
   а) він працює повільно; б) він кидає спеціальний виняток, який перехопить `catch`; в) він працює лише на клієнті; г) він не повертає значення.

**1.2. Встановіть відповідність** між фрагментом коду і його призначенням. Відповідь запишіть у форматі «1 – А».

| Фрагмент | Призначення |
|---|---|
| 1. `.trim()` у схемі | А. Мінімальна довжина рядка з повідомленням про помилку |
| 2. `.min(5, '…')` | Б. Передає в дію додатковий аргумент, наприклад id поста |
| 3. `z.flattenError(error)` | В. Прибирає пробіли на краях до перевірки довжини |
| 4. `addComment.bind(null, postId)` | Г. Зберігає введений текст у полі після помилки |
| 5. `defaultValue={state.fields?.body}` | Д. Перетворює помилку на об'єкт «поле → повідомлення» |

**1.3. Завдання з кодом.** Додайте під полем коментаря лічильник символів «123 / 500», що оновлюється під час введення (поле лишається неконтрольованим, `useState` — лише для лічильника). При перевищенні ліміту лічильник стає червоним.

*Критерії:* ліміт узято з однієї константи, спільної для схеми і компонента; після помилки валідації текст і лічильник відповідають один одному.

### Рівень 2. Достатній (7–9 балів)

**2.1. Аналіз фрагмента.** Розробник хотів, щоб кнопка блокувалася під час відправлення. Не запускаючи код, дайте відповіді на питання.

```tsx
'use client';
import { useFormStatus } from 'react-dom';
import { like } from './actions';

export function LikeForm() {
  const { pending } = useFormStatus();
  return (
    <form action={like}>
      <button disabled={pending}>Подобається</button>
    </form>
  );
}
```

1. Чи буде кнопка заблокована під час відправлення? Чому?
2. Як виправити компонент? Запишіть код.
3. Який запит з'явиться у вкладці Network після натискання кнопки (метод, адреса, характерний заголовок)?

**2.2. Знайдіть і виправте помилки.** У файлі серверних дій щонайменше п'ять помилок. Знайдіть їх, поясніть кожну одним реченням і запишіть виправлений код.

```ts
'use server';
import { redirect } from 'next/navigation';

export const initialState = { status: 'idle', message: '' };

export async function addComment(formData: FormData, prevState: CommentFormState) {
  const data = commentSchema.parse({
    author: formData.get('author'),
    body: formData.get('body'),
  });
  try {
    await createComment(data);
    redirect(`/posts/${data.postId}`);
  } catch {
    return { status: 'error', message: 'Помилка' };
  }
}
```

**2.3. Завдання з кодом** (одне на вибір):

- **Заборона посилань.** Перевірка в схемі через `.refine()`: коментар не може містити `http://`, `https://` або `www.` (без урахування регістру); повідомлення під полем — «Посилання в коментарях заборонені».
- **Видалення коментаря.** Серверна дія `deleteComment` з `bind(null, postId, comment.id)`, перевірка id на сервері і `revalidatePath`; форма видалення працює без JavaScript.
- **Honeypot.** Приховане поле `website` (недоступне з клавіатури, `aria-hidden`); якщо воно заповнене, дія повертає «успіх», але коментар не зберігає.

### Рівень 3. Високий (10–12 балів)

**3.1. Порівняння рішень.** Ту саму форму коментаря можна зробити двома способами. Порівняйте їх: чи працює форма без JavaScript, де виконується валідація, скільки коду потрібно, як оновлюється список коментарів. Коли кращий варіант А (підказка: мобільний застосунок DevNotes з модуля 8)? Відповідь — 5–7 речень.

```tsx
// Варіант А: клієнтська форма + Route Handler
const res = await fetch('/api/comments', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ postId, author, body }),
});

// Варіант Б: серверна дія
<form action={formAction}>…</form>
// const [state, formAction] = useActionState(addComment.bind(null, postId), initialState);
```

**3.2. Творче завдання** (одне на вибір; на захисті поясніть рішення):

- **Оптимістичне додавання.** Клієнтський компонент з `useOptimistic`: новий коментар з позначкою «надсилається…» (напівпрозорий) з'являється одразу і зникає, якщо сервер повернув помилку; порівняйте роботу на Slow 4G.
- **Сторінка `/posts/new`.** Форма нового поста (`title`, `body`, `tags` через кому); дія `createPost` валідує дані, перетворює теги на масив без порожніх і повторів, надсилає POST на `https://dummyjson.com/posts/add` і виконує `redirect('/posts')` поза `try/catch`; помилки мережі показуються у формі.

## Хід роботи

### Крок 1. Підготовка

Відкрийте проєкт, переконайтеся, що він запускається, і створіть гілку для роботи:

```bash
cd devnotes
git status
git switch -c p10-server-actions
npm run dev
```

Відкрийте `http://localhost:3000/posts/1` — має бути пост «His mother had always taught him» і коментарі під ним.

Перевірте вручну, що повертає DummyJSON на POST-запит (у терміналі macOS/Linux або Git Bash):

```bash
curl -X POST https://dummyjson.com/comments/add \
  -H "Content-Type: application/json" \
  -d '{"body":"Тестовий коментар","postId":1,"userId":1}'
```

Відповідь матиме приблизно такий вигляд:

```json
{
  "id": 341,
  "body": "Тестовий коментар",
  "postId": 1,
  "user": {
    "id": 1,
    "username": "emilys",
    "fullName": "Emily Johnson"
  }
}
```

Зверніть увагу: у відповіді немає поля `likes`, а автор визначається через `userId`. Повторіть запит `curl https://dummyjson.com/posts/1/comments` — нового коментаря там немає.

### Крок 2. Встановлення zod

```bash
npm install zod
```

Перевірте в `package.json`, що в `dependencies` з'явився `"zod": "^4.x.x"`.

### Крок 3. Схема коментаря і тип стану форми

Створіть файл `src/lib/schemas.ts`. У ньому будуть схема валідації, тип стану форми і початковий стан — усе, що потрібно і серверній дії, і клієнтській формі:

```ts title="src/lib/schemas.ts"
import { z } from 'zod';

export const commentSchema = z.object({
  author: z
    .string()
    .trim()
    .min(2, "Ім'я має містити щонайменше 2 символи")
    .max(40, "Ім'я не може бути довшим за 40 символів"),
  body: z
    .string()
    .trim()
    .min(5, 'Коментар має містити щонайменше 5 символів')
    .max(500, 'Коментар не може бути довшим за 500 символів'),
});

export type CommentInput = z.infer<typeof commentSchema>;
// { author: string; body: string }

export type CommentFormState = {
  status: 'idle' | 'success' | 'error';
  message: string;
  errors?: Partial<Record<keyof CommentInput, string[]>>;
  fields?: CommentInput;
};

export const initialCommentState: CommentFormState = {
  status: 'idle',
  message: '',
};
```

- `.trim()` прибирає пробіли на краях **до** перевірки довжини, тож коментар із самих пробілів не пройде.
- `errors` — об'єкт «назва поля → масив повідомлень», саме в такому вигляді його повертає `z.flattenError`.
- `fields` — введені користувачем значення; повертаємо їх після помилки, щоб форма не очищалася.
- `initialCommentState` лежить тут, а не у файлі з діями: з модуля `"use server"` можна експортувати лише асинхронні функції.

### Крок 4. Тимчасове сховище коментарів

Створіть `src/lib/comments-store.ts`:

```ts title="src/lib/comments-store.ts"
import type { Comment } from './types';

// Навчальне сховище в пам'яті сервера (замість бази даних).
// Дані зникнуть після перезапуску `npm run dev` / `npm start`.
type Store = Map<number, Comment[]>;

// globalThis зберігає Map між гарячими перезавантаженнями модулів у режимі розробки
const globalForComments = globalThis as typeof globalThis & {
  __devnotesComments?: Store;
};

const store: Store = globalForComments.__devnotesComments ?? new Map();
globalForComments.__devnotesComments = store;

export function getLocalComments(postId: number): Comment[] {
  return store.get(postId) ?? [];
}

export function addLocalComment(comment: Comment): void {
  const list = store.get(comment.postId) ?? [];
  // нові коментарі — на початку списку
  store.set(comment.postId, [comment, ...list]);
}
```

Чому через `globalThis`: у режимі розробки Next.js може перезавантажувати змінений модуль, і звичайна змінна `const store = new Map()` створювалася б заново, втрачаючи коментарі. Об'єкт `globalThis` живе, поки працює процес Node.js. Той самий прийом використовують для підключення до бази даних.

:::danger[Не для production]
На хостингу на кшталт Vercel код виконується в багатьох незалежних серверних функціях, які можуть створюватися і знищуватися будь-коли. Сховище в пам'яті там не працюватиме надійно. Для реальних даних потрібна база даних (PostgreSQL, MongoDB тощо).
:::

### Крок 5. Функція створення коментаря в API-модулі

Відкрийте `src/lib/api.ts` і додайте в кінець файлу тип відповіді та функцію POST-запиту. Константа `API_URL` (`'https://dummyjson.com'`) уже є з практичної 8:

```ts title="src/lib/api.ts (додати в кінець)"
import type { Comment } from './types'; // якщо імпорту ще немає — додайте його вгорі файлу

// DummyJSON повертає новий коментар без поля likes
export type CreatedComment = Omit<Comment, 'likes'>;

export async function createComment(input: {
  body: string;
  postId: number;
  userId: number;
}): Promise<CreatedComment> {
  const res = await fetch(`${API_URL}/comments/add`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  });

  if (!res.ok) {
    throw new Error(`DummyJSON відповів статусом ${res.status}`);
  }

  return res.json();
}
```

POST-запити `fetch` Next.js не кешує, тому опції `next: { revalidate }` тут не потрібні. Функція кидає виняток при помилковому статусі — обробимо його в дії.

### Крок 6. Серверна дія addComment

Створіть файл `src/app/posts/[id]/actions.ts` поруч зі сторінкою поста:

```ts title="src/app/posts/[id]/actions.ts"
'use server';

import { revalidatePath } from 'next/cache';
import { z } from 'zod';
import { createComment } from '@/lib/api';
import { addLocalComment } from '@/lib/comments-store';
import { commentSchema, type CommentFormState } from '@/lib/schemas';

// DummyJSON вимагає userId. Автентифікації в DevNotes поки немає,
// тому відправляємо від імені демо-користувача, а ім'я беремо з форми.
const DEMO_USER_ID = 1;

export async function addComment(
  postId: number,
  prevState: CommentFormState,
  formData: FormData,
): Promise<CommentFormState> {
  // 1. Аргумент з bind теж приходить з мережі — перевіряємо
  if (!z.number().int().positive().safeParse(postId).success) {
    return { status: 'error', message: 'Невідомий пост' };
  }

  // 2. Збираємо поля форми (formData.get повертає string | File | null)
  const fields = {
    author: String(formData.get('author') ?? ''),
    body: String(formData.get('body') ?? ''),
  };

  // 3. Валідація
  const result = commentSchema.safeParse(fields);
  if (!result.success) {
    return {
      status: 'error',
      message: 'Виправте помилки у формі',
      errors: z.flattenError(result.error).fieldErrors,
      fields,
    };
  }

  // 4. Запит до API
  try {
    const created = await createComment({
      body: result.data.body,
      postId,
      userId: DEMO_USER_ID,
    });

    addLocalComment({
      id: Date.now(), // DummyJSON щоразу повертає однаковий id, тому генеруємо свій
      body: created.body,
      postId,
      likes: 0,
      user: { ...created.user, fullName: result.data.author },
    });
  } catch (error) {
    console.error('[addComment]', error); // подробиці — лише в лог сервера
    return {
      status: 'error',
      message: 'Не вдалося надіслати коментар. Спробуйте пізніше.',
      fields,
    };
  }

  // 5. Інвалідуємо кеш сторінки поста — вона перерендериться з новим коментарем
  revalidatePath(`/posts/${postId}`);

  return { status: 'success', message: 'Коментар додано!' };
}
```

Порядок параметрів важливий:

| Параметр | Звідки береться |
|---|---|
| `postId` | Прив'язується через `addComment.bind(null, post.id)` у формі |
| `prevState` | Передає `useActionState` — попередній стан форми |
| `formData` | Передає форма при відправленні |

Параметр `prevState` у нашій дії не використовується, але має бути на своєму місці, бо `useActionState` завжди передає стан першим.

:::tip[Чому лог помилки — тільки на сервері]
`console.error` у серверній дії виводиться в **терміналі**, де запущено `npm run dev`, а не в консолі браузера. Користувач отримує загальне повідомлення без технічних подробиць.
:::

### Крок 7. Кнопка SubmitButton з useFormStatus

Створіть повторно використовуваний компонент `src/components/SubmitButton.tsx`:

```tsx title="src/components/SubmitButton.tsx"
'use client';

import { useFormStatus } from 'react-dom';

type Props = {
  children: React.ReactNode;
  pendingText?: string;
};

export default function SubmitButton({ children, pendingText = 'Надсилаємо…' }: Props) {
  const { pending } = useFormStatus();

  return (
    <button type="submit" className="btn btn--primary" disabled={pending} aria-disabled={pending}>
      {pending ? pendingText : children}
    </button>
  );
}
```

`useFormStatus` читає стан **батьківської** форми. Тому кнопка — окремий компонент, який ми вставимо всередину `<form>`.

### Крок 8. Компонент CommentForm з useActionState

Створіть `src/components/CommentForm.tsx`:

```tsx title="src/components/CommentForm.tsx"
'use client';

import { useActionState } from 'react';
import { addComment } from '@/app/posts/[id]/actions';
import { initialCommentState } from '@/lib/schemas';
import SubmitButton from './SubmitButton';

export default function CommentForm({ postId }: { postId: number }) {
  // Прив'язуємо postId першим аргументом дії
  const addCommentToPost = addComment.bind(null, postId);
  const [state, formAction] = useActionState(addCommentToPost, initialCommentState);

  return (
    <form action={formAction} className="comment-form" noValidate>
      <h3 className="comment-form__title">Залишити коментар</h3>

      <div className="comment-form__field">
        <label htmlFor="author">Ваше ім'я</label>
        <input
          id="author"
          name="author"
          autoComplete="name"
          defaultValue={state.fields?.author}
          aria-invalid={Boolean(state.errors?.author)}
          aria-describedby={state.errors?.author ? 'author-error' : undefined}
        />
        {state.errors?.author && (
          <p id="author-error" className="comment-form__error">
            {state.errors.author[0]}
          </p>
        )}
      </div>

      <div className="comment-form__field">
        <label htmlFor="body">Коментар</label>
        <textarea
          id="body"
          name="body"
          rows={4}
          defaultValue={state.fields?.body}
          aria-invalid={Boolean(state.errors?.body)}
          aria-describedby={state.errors?.body ? 'body-error' : undefined}
        />
        {state.errors?.body && (
          <p id="body-error" className="comment-form__error">
            {state.errors.body[0]}
          </p>
        )}
      </div>

      <div className="comment-form__footer">
        <SubmitButton>Надіслати</SubmitButton>

        <p
          aria-live="polite"
          className={`comment-form__message comment-form__message--${state.status}`}
        >
          {state.message}
        </p>
      </div>
    </form>
  );
}
```

Розберімо ключові місця:

- **`addComment.bind(null, postId)`** — нова функція з сигнатурою `(prevState, formData)`, саме такої очікує `useActionState`.
- **`defaultValue={state.fields?.author}`** — після відправлення React скидає неконтрольовані поля. Якщо була помилка, дія повертає `fields`, і поле знову містить введене. Після успіху `fields` немає — форма порожня.
- **`aria-invalid` і `aria-describedby`** — екранний диктор повідомить, що поле містить помилку, і прочитає її текст.
- **`aria-live="polite"`** — повідомлення про результат буде озвучено, щойно з'явиться.
- **`noValidate`** — вимикаємо вбудовані підказки браузера, щоб на занятті перевірити саме серверну валідацію.

Компонент імпортує серверну дію з файлу `"use server"`. У клієнтський бандл потрапить лише посилання на неї, а не код функції `addComment` і не модуль `comments-store`.

### Крок 9. Коментарі з урахуванням нових

Оновіть серверний компонент `src/components/Comments.tsx`, щоб він показував і коментарі з API, і створені в нашому сховищі. Повна версія файлу:

```tsx title="src/components/Comments.tsx"
import { getPostComments } from '@/lib/api';
import { getLocalComments } from '@/lib/comments-store';

export default async function Comments({ postId }: { postId: number }) {
  const { comments: apiComments } = await getPostComments(postId);
  const comments = [...getLocalComments(postId), ...apiComments];

  return (
    <section className="comments" aria-labelledby="comments-title">
      <h2 id="comments-title" className="comments__title">
        Коментарі ({comments.length})
      </h2>

      {comments.length === 0 ? (
        <p className="comments__empty">Коментарів ще немає. Будьте першим!</p>
      ) : (
        <ul className="comments__list">
          {comments.map((comment) => (
            <li key={comment.id} className="comments__item">
              <p className="comments__author">
                {comment.user.fullName}{' '}
                <span className="comments__username">@{comment.user.username}</span>
              </p>
              <p className="comments__body">{comment.body}</p>
              <p className="comments__likes">♥ {comment.likes}</p>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

Якщо ваша версія з практичної 8 має інше оформлення — залиште його, головне додати імпорт `getLocalComments` і об'єднання масивів.

### Крок 10. Форма на сторінці поста

Відкрийте `src/app/posts/[id]/page.tsx`. Додайте імпорт форми і вставте її між статтею і блоком коментарів. Решту коду сторінки (`generateStaticParams`, завантаження поста, `notFound()`, `LikeButton`) залиште без змін:

```tsx title="src/app/posts/[id]/page.tsx (фрагмент)"
import { Suspense } from 'react';
import CommentForm from '@/components/CommentForm';
import Comments from '@/components/Comments';
// ... інші імпорти з практичної 8

export default async function PostPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  // ... завантаження поста і notFound() з практичної 8

  return (
    <article className="post">
      {/* ... заголовок, теги, текст, LikeButton з практичної 8 */}

      <CommentForm postId={post.id} />

      <Suspense fallback={<p className="comments__loading">Завантажуємо коментарі…</p>}>
        <Comments postId={post.id} />
      </Suspense>
    </article>
  );
}
```

Зверніть увагу на розподіл ролей:

```text
PostPage            (серверний)  — завантажує пост
├── LikeButton      (клієнтський)
├── CommentForm     (клієнтський) — useActionState
│   └── SubmitButton (клієнтський) — useFormStatus
└── Suspense
    └── Comments    (серверний, async) — API + локальні коментарі
```

Сторінка залишається серверним компонентом: клієнтськими є лише інтерактивні «острівці».

### Крок 11. Стилі форми

Додайте в кінець `src/app/globals.css` (якщо в проєкті вже є класи `.btn` і `.btn--primary` з попередніх робіт — не дублюйте їх). Змінні кольорів замініть на ті, що використовуються у вашій темі:

```css title="src/app/globals.css (додати в кінець)"
.comment-form {
  display: grid;
  gap: 16px;
  margin: 32px 0;
  padding: 20px;
  border: 1px solid var(--color-border, #e5e7eb);
  border-radius: 12px;
  background-color: var(--color-surface, #fff);
}

.comment-form__title {
  font-size: 1.125rem;
}

.comment-form__field {
  display: grid;
  gap: 6px;
}

.comment-form__field label {
  font-weight: 600;
}

.comment-form__field input,
.comment-form__field textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid var(--color-border, #d1d5db);
  border-radius: 8px;
  font: inherit;
  background-color: transparent;
  color: inherit;
}

.comment-form__field textarea {
  resize: vertical;
}

.comment-form__field input:focus-visible,
.comment-form__field textarea:focus-visible {
  outline: 2px solid var(--color-primary, #4f46e5);
  outline-offset: 1px;
}

.comment-form__field [aria-invalid='true'] {
  border-color: #dc2626;
}

.comment-form__error {
  color: #dc2626;
  font-size: 0.875rem;
}

.comment-form__footer {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
}

.comment-form__message--success {
  color: #16a34a;
}

.comment-form__message--error {
  color: #dc2626;
}

.btn {
  padding: 10px 18px;
  border: none;
  border-radius: 8px;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}

.btn--primary {
  background-color: var(--color-primary, #4f46e5);
  color: #fff;
}

.btn:disabled {
  cursor: progress;
  opacity: 0.6;
}
```

Селектор `[aria-invalid='true']` підсвічує червоною рамкою саме ті поля, які дія позначила як помилкові, — стан і стиль беруться з одного джерела.

### Крок 12. Перевірка валідації

Відкрийте `http://localhost:3000/posts/1` і виконайте сценарії:

| Дія | Очікуваний результат |
|---|---|
| Натиснути «Надіслати» з порожніми полями | Під обома полями — помилки, обидва поля з червоною рамкою, повідомлення «Виправте помилки у формі» |
| Ім'я «А», коментар «Чудова стаття!» | Помилка лише під ім'ям; текст коментаря залишився в полі |
| Ім'я «   » (пробіли), коментар «   ок   » | Обидві помилки: `.trim()` прибрав пробіли до перевірки довжини |
| Коментар довший за 500 символів | «Коментар не може бути довшим за 500 символів» |
| Коректні дані | Кнопка на мить показує «Надсилаємо…», з'являється «Коментар додано!», форма очищається, новий коментар — першим у списку, лічильник збільшився на 1 |

Щоб краще побачити стан `pending`, у DevTools → **Network** увімкніть обмеження швидкості **Slow 4G** і повторіть відправлення.

:::caution[Якщо щось не працює]
- **`Only async functions are allowed to be exported in a "use server" file`** — у `actions.ts` експортовано щось, крім асинхронних функцій (наприклад, `initialCommentState`). Перенесіть його в `schemas.ts`.
- **`pending` завжди `false`** — `useFormStatus` викликано не в дочірньому компоненті форми.
- **Помилки валідації не з'являються** — перевірте, що атрибути `name` полів збігаються з ключами схеми (`author`, `body`).
- **Коментар додано, але список не оновився** — перевірте виклик `revalidatePath` і шлях: `/posts/1`, а не `/posts/[id]`.
- **Після збереження файлу коментарі зникли** — сервер перезапустився. Це очікувано для сховища в пам'яті.
:::

### Крок 13. Що відбувається в мережі і на сервері

1. Відкрийте DevTools → **Network**, фільтр **Fetch/XHR**, і відправте коректний коментар.
2. Знайдіть запит методом **POST** на адресу `/posts/1` (не на `/api/...` і не на `dummyjson.com`!).
3. На вкладці **Headers** знайдіть заголовок запиту `Next-Action` — це ідентифікатор серверної дії.
4. На вкладці **Payload** видно поля форми `author` і `body` та службові дані React, серед яких закодовано прив'язаний аргумент `postId`.
5. На вкладці **Response** — відповідь у форматі RSC: результат дії і оновлене дерево сторінки.

Запит до `https://dummyjson.com/comments/add` у браузері не з'являється — його робить сервер Next.js. Це можна підтвердити: тимчасово додайте в дію перед `try` рядок `console.log('addComment', postId, result.data);`, відправте форму і подивіться в термінал. Потім видаліть рядок.

### Крок 14. Робота без JavaScript

Перевіримо прогресивне покращення.

1. DevTools → `Ctrl+Shift+P` (macOS: `Cmd+Shift+P`) → введіть **Disable JavaScript** → Enter.
2. Перезавантажте сторінку `/posts/1`. Кнопки «Подобається» і перемикач теми не працюють — вони клієнтські. Але форма відображається, бо HTML згенеровано на сервері.
3. Заповніть форму коректно і відправте. Сторінка перезавантажиться повністю, новий коментар з'явиться в списку.
4. Відправте порожню форму — сторінка перезавантажиться з повідомленнями про помилки.
5. Увімкніть JavaScript назад: **Enable JavaScript**.

Без JS форма працює як звичайна HTML-форма з `method="post"`, а з JS — без перезавантаження. Стан індикатора `pending` без JavaScript, звісно, не показується.

### Крок 15. Перевірка у production-режимі

У режимі розробки сторінки рендеряться при кожному запиті, тому ефект `revalidatePath` не так помітний. Перевірте production-збірку, де сторінки постів статичні (`generateStaticParams`):

```bash
npm run build
npm start
```

У звіті збирання сторінки `/posts/[id]` позначені як згенеровані статично (SSG). Відкрийте `http://localhost:3000/posts/2`, додайте коментар — він з'явиться одразу. Тепер експеримент: закоментуйте рядок `revalidatePath(...)` в `actions.ts`, знову виконайте `npm run build` і `npm start` і додайте коментар. Повідомлення «Коментар додано!» з'явиться, але в списку нового коментаря не буде навіть після оновлення сторінки (принаймні до завершення інтервалу `revalidate`, заданого на практичній 8): Next.js віддає закешовану статичну сторінку. Поверніть `revalidatePath` на місце.

Зупиніть production-сервер (`Ctrl+C`) і поверніться до `npm run dev`.

### Крок 16. Лінтер і коміт

```bash
npm run lint
git add .
git commit -m "P10: comment form with Server Action, zod validation, useActionState"
```

**Результат роботи:** під кожним постом DevNotes є форма коментаря; дані перевіряються на сервері, помилки показуються під полями, після успішного відправлення коментар з'являється в списку. Нові й змінені файли:

```text
src/
├── app/posts/[id]/
│   ├── actions.ts          # нове: серверна дія addComment
│   └── page.tsx            # змінено: CommentForm
├── components/
│   ├── CommentForm.tsx     # нове: useActionState
│   ├── SubmitButton.tsx    # нове: useFormStatus
│   └── Comments.tsx        # змінено: + локальні коментарі
└── lib/
    ├── api.ts              # змінено: createComment
    ├── comments-store.ts   # нове: сховище в пам'яті
    └── schemas.ts          # нове: commentSchema, CommentFormState
```

## Контрольні питання

1. Чому `initialCommentState` не можна експортувати з файлу `actions.ts`?
2. Навіщо дії `addComment` параметр `prevState`, якщо він не використовується?
3. Як `postId` потрапляє в серверну дію? Чому його однаково потрібно перевіряти?
4. Що робить `.trim()` у схемі і чому він стоїть перед `.min()`?
5. Чому після помилки валідації введений текст не зникає, а після успіху — зникає?
6. Чому `SubmitButton` винесено в окремий компонент?
7. Який запит з'являється у вкладці Network при відправленні форми? Чому в ній немає запиту до `dummyjson.com`?
8. Що станеться без виклику `revalidatePath` у production-збірці? Чому в режимі розробки різниця менш помітна?
9. Чому форма працює з вимкненим JavaScript, а кнопка «Подобається» — ні?
10. Чому сховище коментарів у пам'яті не підходить для розгортання на Vercel?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–16; `npm run build` і `npm run lint` мають проходити без помилок.
2. Доведіть до кінця завдання обраного рівня складності (щонайменше рівень 1; для оцінки 7+ — і рівня 2).
3. Напишіть у `README.md` проєкту розділ «Форми»: як влаштована форма коментаря (3–5 речень) і схема з кроку «Короткі теоретичні відомості» своїми словами.
4. Підготуйтеся до лекції 11: подумайте, як мобільний застосунок DevNotes міг би отримати список постів з вашого сайту. Чи підійде для цього серверна дія? Запишіть відповідь (2–3 речення).

## Що здати

- Обраний рівень складності і номери виконаних завдань (на початку звіту).
- Посилання на GitHub-репозиторій `devnotes` (або архів без `node_modules` і `.next`) з комітом цієї роботи.
- Скриншот форми з помилками валідації під обома полями.
- Скриншот сторінки поста після додавання коментаря (видно повідомлення «Коментар додано!» і новий коментар у списку).
- Скриншот вкладки Network із запитом серверної дії і заголовком `Next-Action`.
- Відповіді на контрольні питання.
