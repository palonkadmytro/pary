---
title: "Складні форми та Server Actions"
description: "Студент створює форму реєстрації на IT-хакатон із серверною валідацією Zod у Server Action, виводить помилки через useActionState і useFormStatus та реалізує оптимістичне оновлення списку учасників."
type: self
topic: 15
---

## Мета роботи

- **Освітня (навчальна):** сформувати вміння створювати багатокрокові та валідовані форми в Next.js 15 (App Router) з використанням Server Actions і хука `useActionState`.
- **Дослідна (розвиваюча):** розвивати навички аналізу потоку даних між клієнтом і сервером, порівняння клієнтської та серверної валідації, пошуку оптимальних рішень для обробки помилок.
- **Виховна (патріотична):** виховувати відповідальне ставлення до захисту персональних даних користувачів та повагу до українських стандартів якості цифрових сервісів (на прикладі «Дії»).

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом Next.js, `README.md` з описом виконаних завдань та скриншотами форми з помилками валідації, станом відправлення й оптимістичним оновленням.
:::

## Короткі теоретичні відомості

### Server Actions

**Server Actions** — асинхронні функції, що виконуються на сервері й можуть викликатися безпосередньо з форм або клієнтських компонентів. Їх позначають директивою `'use server'` на рівні файлу або функції. Під час збирання Next.js створює для кожної такої функції захищену точку доступу, а виклик з клієнта виконується через **POST-запит**.

Форма передає Server Action в атрибут `action`: `<form action={register}>`. Функція отримує об'єкт **`FormData`**, значення полів читають методом `formData.get('name')`. Такий підхід підтримує **прогресивне покращення**: форма працює навіть до завантаження JavaScript.

### Хуки React 19 для форм

| Хук | Звідки | Що повертає / робить |
|---|---|---|
| `useActionState(action, initialState)` | `react` | `[state, formAction, isPending]`; дія отримує попередній стан і `FormData` |
| `useFormStatus()` | `react-dom` | `{ pending, data, method }` найближчої **батьківської** форми |
| `useOptimistic(state, updateFn)` | `react` | миттєво показує очікуваний результат до відповіді сервера |

### Валідація Zod

Схема описує очікувану структуру, а `safeParse` повертає або успішний результат, або перелік помилок, які групують за полями методом `flatten()`.

:::note[Zod 4]
У Zod 4 замість `z.string().email()` рекомендовано `z.email()`, а замість `error.flatten()` — `z.flattenError(error)`. Старий синтаксис ще працює, але позначений як застарілий.
:::

Після зміни даних оновлюють кеш: `revalidatePath(path)` позначає сторінку застарілою, а `redirect(url)` перенаправляє користувача.

```ts title="app/actions.ts"
'use server';
import { z } from 'zod';
import { revalidatePath } from 'next/cache';

const Schema = z.object({
  name: z.string().min(2, 'Мінімум 2 символи'),
  email: z.string().email('Некоректний email'),
});

export type State = { errors?: Record<string, string[]>; message?: string };

export async function register(prev: State, formData: FormData): Promise<State> {
  const parsed = Schema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) {
    return { errors: parsed.error.flatten().fieldErrors };
  }
  // збереження parsed.data ...
  revalidatePath('/');
  return { message: 'Реєстрацію виконано' };
}
```

## Завдання

### Завдання 1. Форма реєстрації на IT-хакатон

1. Створіть `app/register/page.tsx` з формою:
   - ім'я;
   - email;
   - місто (`select` з обласними центрами України);
   - напрям (Frontend / Backend / Mobile);
   - згода на обробку даних (`checkbox`).
2. Напишіть Server Action `register` у файлі `app/actions.ts`, що перевіряє дані схемою Zod (ім'я — від 2 символів, коректний email, **обов'язкова згода**) та зберігає учасника в масив у пам'яті.

```ts
const Schema = z.object({
  name: z.string().trim().min(2, 'Мінімум 2 символи'),
  email: z.string().email('Некоректний email'),
  city: z.enum(['Київ', 'Львів', 'Харків', 'Одеса', 'Дніпро' /* … */], { message: 'Оберіть місто' }),
  track: z.enum(['frontend', 'backend', 'mobile']),
  consent: z.literal('on', { message: 'Потрібна згода на обробку даних' }),
});
```

### Завдання 2. Виведення помилок і стану відправлення

1. Перетворіть форму на клієнтський компонент `RegisterForm` з `useActionState`.
2. Під кожним полем виводьте помилки валідації, над формою — загальне повідомлення про успіх.
3. Створіть компонент `SubmitButton`, який через `useFormStatus` показує «Надсилання...» і стає неактивним під час обробки.
4. Додайте штучну затримку 1,5 с у Server Action для перевірки.

```tsx title="app/register/RegisterForm.tsx"
'use client';
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';
import { register, type State } from '../actions';

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Надсилання...' : 'Зареєструватися'}
    </button>
  );
}

export default function RegisterForm() {
  const [state, formAction] = useActionState<State, FormData>(register, {});
  return (
    <form action={formAction} noValidate>
      {state.message && <p role="status">{state.message}</p>}

      <label htmlFor="name">Ім'я</label>
      <input id="name" name="name" />
      {state.errors?.name && <p className="error">{state.errors.name[0]}</p>}

      {/* інші поля */}
      <SubmitButton />
    </form>
  );
}
```

### Завдання 3. Оптимістичний список учасників

1. На головній сторінці виведіть список зареєстрованих учасників (серверний компонент) і коротку форму швидкого додавання.
2. Використайте `useOptimistic`, щоб новий учасник з'являвся у списку **одразу** з позначкою «збереження...», а після відповіді сервера — без неї.
3. Після мутації викличте `revalidatePath('/')`.
4. Опишіть у README, що відбувається, якщо Server Action повертає помилку.

```tsx
'use client';
import { useOptimistic } from 'react';
import { addParticipant } from './actions';

type P = { name: string; pending?: boolean };

export function Participants({ list }: { list: P[] }) {
  const [optimistic, addOptimistic] = useOptimistic(list, (state: P[], name: string) => [
    ...state, { name, pending: true },
  ]);

  async function action(formData: FormData) {
    addOptimistic(String(formData.get('name')));
    await addParticipant(formData);
  }

  return (
    <>
      <ul>
        {optimistic.map((p, i) => (
          <li key={i}>{p.name} {p.pending && <small>(збереження...)</small>}</li>
        ))}
      </ul>
      <form action={action}>
        <input name="name" aria-label="Ім'я учасника" />
        <button>Додати</button>
      </form>
    </>
  );
}
```

:::tip[Завдання підвищеної складності]
Розробіть багатокрокову форму (3 кроки) заявки на волонтерську діяльність, де стан між кроками зберігається на клієнті, а остаточна відправка відбувається через одну Server Action.
:::

## Методичні рекомендації

- Опрацюйте розділи документації Next.js «Forms» та «Server Actions and Mutations», а також опис хуків `useActionState`, `useFormStatus` і `useOptimistic` у документації React 19. Створіть проєкт `npx create-next-app@latest` з TypeScript та App Router.
- У завданні 1 винесіть серверну функцію в `app/actions.ts` з `'use server'` на початку. Валідуйте на сервері навіть тоді, коли у формі є `required` чи `type="email"`: клієнтські перевірки легко обійти.
- У завданні 2 Server Action має **повертати об'єкт стану** (`{ errors, message }`), а не кидати винятки. Компонент форми позначте `'use client'`. Кнопку відправлення винесіть в окремий компонент, щоб `useFormStatus` мав доступ до батьківської форми.
- У завданні 3 зберігайте дані в масиві в пам'яті сервера або у JSON-файлі. Після мутації викличте `revalidatePath('/')`. Перевірте поведінку з уповільненою мережею (Network → Slow 3G).
- **Безпека:** Server Action — це публічна HTTP-точка доступу, тому перевіряйте всі вхідні дані та не повертайте на клієнт службову інформацію (стек помилок, паролі).

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Форма з усіма полями й серверною валідацією Zod, помилки під полями, стан відправлення, оптимістичне оновлення з `revalidatePath`, описано сценарій помилки; для 12 балів — багатокрокова форма |
| 7–9 | Достатній | Усі завдання виконано, але є недоліки (немає перевірки згоди, неповна обробка помилок) |
| 4–6 | Середній | Форма працює, але валідація лише на клієнті або відсутній `useOptimistic` |
| 1–3 | Початковий | Server Action не працює, звіт відсутній |

## Контрольні питання

1. Яка директива позначає Server Action?
2. Який тип даних отримує Server Action, викликана з форми?
3. З якого пакета імпортується хук `useFormStatus`?
4. Для чого призначена функція `revalidatePath`?
5. Чому валідацію потрібно виконувати на сервері, навіть якщо є HTML-атрибути `required` і `pattern`?
6. Поясніть різницю між `useActionState` та `useOptimistic`. У яких випадках доцільно поєднувати їх?
7. Чому компонент із `useFormStatus` має бути дочірнім щодо форми?

## Рекомендована література

1. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
2. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
3. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
4. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
