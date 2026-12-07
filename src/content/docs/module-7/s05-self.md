---
title: "Авторизація в Next.js (сесії, cookies)"
description: "Студент реалізує вхід і вихід через Server Actions із підписаною JWT-сесією в httpOnly-cookie, захищає маршрути middleware та перевіркою ролей на сервері й аналізує загрози безпеці."
type: self
topic: 13
---

## Мета роботи

- **Освітня (навчальна):** вивчити принципи автентифікації та авторизації в Next.js 15: зберігання сесії в захищених cookies, створення і перевірку JWT-сесій, захист маршрутів за допомогою middleware та перевірок на сервері.
- **Дослідна (розвиваюча):** розвивати вміння аналізувати загрози безпеці веб-застосунків (XSS, CSRF, викрадення сесії) та обирати засоби захисту.
- **Виховна (патріотична):** виховувати відповідальність за захист персональних даних користувачів і кібергігієну, що є важливою складовою національної безпеки України.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом (**без** файлу `.env.local`, з прикладом `.env.example`), `README.md` зі скриншотами входу, cookie в DevTools, перенаправлень і таблицею загроз.
:::

## Короткі теоретичні відомості

**Автентифікація** — перевірка особи користувача (хто ви), **авторизація** — перевірка прав доступу (що вам дозволено). **Сесія** зберігає факт автентифікації між запитами.

| Підхід | Що в cookie | Переваги | Недоліки |
|---|---|---|---|
| Stateless (JWT) | підписаний токен з id, роллю, терміном дії | не потрібна БД, просто масштабувати | складно відкликати сесію до закінчення терміну |
| Database sessions | лише ідентифікатор сесії | можна миттєво завершити сесію | запит до БД при кожній перевірці |

### Атрибути cookie

| Атрибут | Захист |
|---|---|
| `httpOnly` | cookie недоступна з JavaScript → захист від викрадення при XSS |
| `secure` | передається лише через HTTPS |
| `sameSite: 'lax'` | обмежує передачу при міжсайтових запитах → захист від CSRF |
| `maxAge` / `expires` | обмежений термін дії |

У Next.js 15 cookies встановлюються і видаляються в Server Actions та Route Handlers через `(await cookies()).set()/delete()`, а читаються також у серверних компонентах. Server Actions мають вбудований захист від CSRF (перевірка заголовка `Origin`).

### Middleware

Файл `middleware.ts` у корені проєкту (або в `src`) виконується **перед** обробкою запиту і може перенаправляти неавтентифікованих користувачів (`NextResponse.redirect`). `config.matcher` визначає, до яких маршрутів він застосовується.

:::note[Next.js 16]
У Next.js 16 файл `middleware.ts` перейменовано на **`proxy.ts`**, а експортовану функцію — на `proxy`. Логіка та `matcher` не змінилися. Використовуйте назву, що відповідає версії вашого проєкту.
:::

У реальних проєктах часто використовують готові рішення — **Auth.js** (NextAuth), Clerk, Supabase Auth, — але розуміння базового механізму сесій необхідне для їх правильного налаштування.

```ts title="lib/session.ts"
import 'server-only';
import { SignJWT, jwtVerify } from 'jose';
import { cookies } from 'next/headers';

const key = new TextEncoder().encode(process.env.SESSION_SECRET);

export type Session = { userId: string; role: 'student' | 'teacher' };

export async function createSession(data: Session) {
  const token = await new SignJWT(data)
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('2h')
    .sign(key);

  (await cookies()).set('session', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    path: '/',
    maxAge: 60 * 60 * 2,
  });
}

export async function getSession(): Promise<Session | null> {
  const token = (await cookies()).get('session')?.value;
  if (!token) return null;
  try {
    const { payload } = await jwtVerify(token, key, { algorithms: ['HS256'] });
    return payload as unknown as Session;
  } catch {
    return null;
  }
}
```

## Завдання

### Завдання 1. Вхід і вихід

1. Встановіть залежності: `npm i jose bcryptjs`. Згенеруйте секрет (`openssl rand -base64 32`) і запишіть у `.env.local`:

   ```bash title=".env.example"
   SESSION_SECRET=замініть-на-власний-випадковий-рядок
   ```

2. Створіть сторінку `/login` з формою (логін, пароль), яка викликає Server Action `login`.
3. Action перевіряє дані серед тестових користувачів (паролі **хешовані** `bcryptjs`); при успіху — `createSession()` і `redirect('/dashboard')`; при помилці повертає повідомлення, яке відображається через `useActionState`.
4. Реалізуйте Server Action `logout`, що видаляє cookie.
5. Перегляньте cookie в DevTools (**Application → Cookies**) і переконайтеся, що вона має прапорець **HttpOnly**.

```ts title="app/login/actions.ts"
'use server';
import bcrypt from 'bcryptjs';
import { redirect } from 'next/navigation';
import { cookies } from 'next/headers';
import { createSession } from '@/lib/session';
import { users } from '@/lib/users'; // [{ login, passwordHash, role }]

export async function login(_prev: { error?: string }, formData: FormData) {
  const user = users.find(u => u.login === formData.get('login'));
  const ok = user && (await bcrypt.compare(String(formData.get('password')), user.passwordHash));
  if (!ok) return { error: 'Невірний логін або пароль' };

  await createSession({ userId: user.login, role: user.role });
  redirect('/dashboard');
}

export async function logout() {
  (await cookies()).delete('session');
  redirect('/login');
}
```

### Завдання 2. Захист маршрутів і ролі

1. Створіть `middleware.ts` (або `proxy.ts` для Next.js 16), який перевіряє підпис cookie `session` для `/dashboard` і `/teacher`, перенаправляє неавторизованих на `/login`, а авторизованих — з `/login` на `/dashboard`.
2. Сторінка `/teacher` доступна лише ролі `teacher`: виконайте додаткову перевірку `getSession()` у серверному компоненті й при недостатніх правах викличте `forbidden()` або `redirect()`.
3. Виведіть у шапці ім'я користувача та кнопку «Вийти».

```ts title="middleware.ts"
import { NextResponse, type NextRequest } from 'next/server';
import { jwtVerify } from 'jose';

const key = new TextEncoder().encode(process.env.SESSION_SECRET);

export async function middleware(req: NextRequest) {
  const token = req.cookies.get('session')?.value;
  const valid = token ? await jwtVerify(token, key).then(() => true, () => false) : false;
  const isLogin = req.nextUrl.pathname === '/login';

  if (!valid && !isLogin) return NextResponse.redirect(new URL('/login', req.url));
  if (valid && isLogin) return NextResponse.redirect(new URL('/dashboard', req.url));
  return NextResponse.next();
}

export const config = { matcher: ['/dashboard/:path*', '/teacher/:path*', '/login'] };
```

```tsx title="app/teacher/page.tsx"
import { redirect } from 'next/navigation';
import { getSession } from '@/lib/session';

export default async function TeacherPage() {
  const session = await getSession();
  if (session?.role !== 'teacher') redirect('/dashboard');
  return <h1>Журнал викладача</h1>;
}
```

### Завдання 3. Аналіз безпеки

Проведіть експерименти й опишіть результати:

1. Спробуйте прочитати cookie через `document.cookie` у консолі.
2. Змініть вручну вміст токена в DevTools і перевірте реакцію застосунку.
3. Тимчасово встановіть термін дії сесії 1 хвилину й дочекайтеся його закінчення.

Складіть таблицю загроз і засобів захисту:

| Загроза | Як захищено в проєкті |
|---|---|
| XSS (викрадення cookie) | |
| CSRF | |
| Викрадення / підробка сесії | |
| Підбір пароля | |

Коротко порівняйте власну реалізацію з Auth.js (5–7 речень).

:::tip[Завдання підвищеної складності]
Додайте реєстрацію з валідацією даних (бібліотека `zod`) і збереженням користувачів у JSON-файлі або SQLite з хешуванням паролів.
:::

## Методичні рекомендації

- Опрацюйте розділ «Authentication» документації Next.js та статтю MDN «Using HTTP cookies». У Next.js 15+ `cookies()` з `next/headers` асинхронна: `const store = await cookies()`.
- Для підпису сесії використовуйте бібліотеку `jose`. Секрет зберігайте у `.env.local` (`SESSION_SECRET`) і **не додавайте його в репозиторій** — перевірте `.gitignore`.
- Паролі тестових користувачів зберігайте лише **хешованими** (`bcryptjs`). Ніколи не зберігайте паролі у відкритому вигляді та в cookies.
- Middleware виконує лише **оптимістичну** перевірку. Остаточну перевірку прав виконуйте на сервері безпосередньо перед доступом до даних — у серверному компоненті чи Server Action.
- Для cookie сесії встановлюйте `httpOnly`, `secure` (у продакшн), `sameSite: 'lax'`, `path: '/'` та обмежений термін дії.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Вхід/вихід працюють із хешованими паролями й httpOnly-cookie, middleware і серверна перевірка ролей, проведено всі експерименти, повна таблиця загроз і порівняння з Auth.js, секрет не потрапив у репозиторій; для 12 балів — реєстрація з zod |
| 7–9 | Достатній | Авторизація працює, але бракує перевірки ролі на сервері або частини аналізу безпеки |
| 4–6 | Середній | Реалізовано лише вхід/вихід без захисту маршрутів |
| 1–3 | Початковий | Паролі у відкритому вигляді, секрет у репозиторії або застосунок не працює |

## Контрольні питання

1. Чим автентифікація відрізняється від авторизації?
2. Що забезпечує атрибут `httpOnly`?
3. Де зберігається секретний ключ для підпису сесії?
4. Яка функція в Next.js 15 дає доступ до cookies на сервері?
5. Чому не можна покладатися лише на middleware для захисту даних?
6. Порівняйте stateless-сесії (JWT у cookie) та сесії в базі даних: переваги й недоліки.
7. Як атрибут `sameSite` захищає від CSRF?

## Рекомендована література

1. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
2. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
3. MDN Web Docs [Електронний ресурс]. – Режим доступу: https://developer.mozilla.org/uk/.
4. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
