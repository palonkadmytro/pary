---
title: "Layouts і вкладені маршрути в App Router"
description: "Студент будує кабінет студента з багаторівневими layout, групами маршрутів і паралельними слотами та експериментально перевіряє збереження стану в layout і template."
type: self
topic: 10
---

## Мета роботи

- **Освітня (навчальна):** закріпити практичні навички побудови багаторівневих layout, груп маршрутів, паралельних маршрутів (slots) і спільних навігаційних елементів у Next.js 15.
- **Дослідна (розвиваюча):** розвивати вміння проєктувати інтерфейс складного застосунку з кількома незалежними областями та зберігати стан при навігації.
- **Виховна (патріотична):** виховувати навички самостійної практичної роботи та відповідальність за зручність і логічність інтерфейсу для кінцевого користувача.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом, `README.md` з деревом папок, скриншотами кожного розділу і таблицею порівняння layout та template.
:::

## Короткі теоретичні відомості

**Layout** — компонент, що отримує проп `children` і обгортає всі сторінки свого сегмента та вкладених сегментів. При навігації між дочірніми маршрутами layout **не перемальовується** і зберігає стан (часткове рендерування).

**Групи маршрутів** (route groups) — папки в круглих дужках, наприклад `(marketing)` і `(dashboard)`. Вони не додаються до URL, але дозволяють задати різні layout для різних частин застосунку, а також мати кілька кореневих layout.

**Паралельні маршрути** (parallel routes) дозволяють одночасно рендерити кілька незалежних сторінок в одному layout. Слоти створюються папками `@назва` і передаються в layout як пропси поруч із `children`. Файл `default.tsx` задає вміст слота, коли для поточного URL немає відповідної сторінки.

Кожен слот може мати власні `loading.tsx` і `error.tsx`, тому повільна чи помилкова частина не блокує решту сторінки.

Layout є серверним компонентом за замовчуванням; інтерактивні елементи (меню, що згортається, активні посилання) виносять в окремі клієнтські компоненти з `'use client'`.

```tsx title="app/(dashboard)/dashboard/layout.tsx"
export default function DashboardLayout({
  children,
  stats,
  news,
}: {
  children: React.ReactNode;
  stats: React.ReactNode;
  news: React.ReactNode;
}) {
  return (
    <div className="dashboard">
      <section>{children}</section>
      <aside>{stats}</aside>
      <aside>{news}</aside>
    </div>
  );
}
// Структура: dashboard/@stats/page.tsx, dashboard/@stats/default.tsx,
//            dashboard/@news/page.tsx,  dashboard/@news/default.tsx
```

| Файл | Стан при навігації між дочірніми сторінками |
|---|---|
| `layout.tsx` | зберігається (компонент не перемонтовується) |
| `template.tsx` | скидається (новий екземпляр при кожній навігації) |

## Завдання

### Завдання 1. Публічна частина і кабінет студента

Побудуйте структуру з двома групами маршрутів:

```text
app/
├── layout.tsx                      ← кореневий (html, body)
├── (public)/
│   ├── layout.tsx                  ← шапка + підвал
│   ├── page.tsx                    → /
│   ├── about/page.tsx              → /about
│   └── contacts/page.tsx           → /contacts
└── (cabinet)/
    └── cabinet/
        ├── layout.tsx              ← бічне меню
        ├── page.tsx                → /cabinet
        ├── grades/page.tsx         → /cabinet/grades
        ├── schedule/page.tsx       → /cabinet/schedule
        └── settings/
            ├── layout.tsx          ← вкладки
            ├── profile/page.tsx    → /cabinet/settings/profile
            └── security/page.tsx   → /cabinet/settings/security
```

- Виділіть активні пункти меню й вкладок.
- Додайте **хлібні крихти** (breadcrumbs), що формуються з `usePathname()`.

```tsx title="components/Breadcrumbs.tsx"
'use client';
import Link from 'next/link';
import { usePathname } from 'next/navigation';

const labels: Record<string, string> = {
  cabinet: 'Кабінет', grades: 'Оцінки', schedule: 'Розклад',
  settings: 'Налаштування', profile: 'Профіль', security: 'Безпека',
};

export default function Breadcrumbs() {
  const parts = usePathname().split('/').filter(Boolean);
  return (
    <nav aria-label="Хлібні крихти">
      {parts.map((p, i) => {
        const href = '/' + parts.slice(0, i + 1).join('/');
        return <span key={href}> / <Link href={href}>{labels[p] ?? p}</Link></span>;
      })}
    </nav>
  );
}
```

### Завдання 2. Паралельні маршрути в панелі

1. На сторінці `/cabinet` реалізуйте два слоти:
   - `@stats` — середній бал, кількість пропусків (дані з масиву або JSON-файлу);
   - `@announcements` — оголошення коледжу.
2. Додайте для кожного слота `loading.tsx` із затримкою **різної тривалості** (наприклад, 1 с і 3 с) та `default.tsx`.
3. Покажіть, що слоти завантажуються незалежно, а помилка в одному (`error.tsx`) не ламає інший.

```text
app/(cabinet)/cabinet/
├── layout.tsx            ← приймає children, stats, announcements
├── @stats/
│   ├── page.tsx
│   ├── loading.tsx
│   ├── error.tsx
│   └── default.tsx
└── @announcements/
    ├── page.tsx
    ├── loading.tsx
    └── default.tsx
```

### Завдання 3. Перевірка збереження стану

1. Додайте в layout кабінету клієнтський компонент «Нотатки» (`textarea`) і лічильник кліків.
2. Перейдіть між вкладеними сторінками кабінету та переконайтеся, що стан зберігається.
3. Перенесіть той самий компонент у `template.tsx` і порівняйте поведінку.
4. Зафіксуйте результати в README:

| Файл | Чи зберігається стан | Коли доцільно використовувати |
|---|---|---|
| `layout.tsx` | | |
| `template.tsx` | | |

```tsx title="components/Notes.tsx"
'use client';
import { useState } from 'react';

export default function Notes() {
  const [text, setText] = useState('');
  const [clicks, setClicks] = useState(0);
  return (
    <div>
      <textarea value={text} onChange={e => setText(e.target.value)} placeholder="Мої нотатки" />
      <button onClick={() => setClicks(c => c + 1)}>Кліків: {clicks}</button>
    </div>
  );
}
```

:::tip[Завдання підвищеної складності]
Реалізуйте модальне вікно перегляду оголошення за допомогою паралельних маршрутів та маршрутів-перехоплювачів (`(.)announcement/[id]`), яке при оновленні сторінки відкривається як окрема сторінка.
:::

## Методичні рекомендації

- Робота є практичним продовженням попередньої: використайте той самий проєкт або створіть новий. Повторіть розділи документації Next.js «Layouts and Pages», «Route Groups», «Parallel Routes».
- Спочатку **спроєктуйте дерево папок** на папері або в README, і лише після цього створюйте файли. Кожна група маршрутів повинна мати власний layout.
- Для паралельних маршрутів створюйте папки з префіксом `@` і **обов'язково** додавайте `default.tsx`, інакше при прямому переході за URL можлива помилка 404.
- Щоб переконатися, що layout не перемонтовується, додайте в нього клієнтський лічильник або поле введення: при переході між вкладеними сторінками значення має зберігатися.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Обидві групи з багаторівневими layout, активні меню й вкладки, хлібні крихти, незалежні слоти з loading/error/default, експеримент layout vs template з таблицею; для 12 балів — модальне вікно з перехоплювачем |
| 7–9 | Достатній | Структура й слоти працюють, але бракує breadcrumbs, `default.tsx` чи висновків |
| 4–6 | Середній | Реалізовано лише групи маршрутів без паралельних слотів |
| 1–3 | Початковий | Структура не відповідає завданню або застосунок не запускається |

## Контрольні питання

1. Як позначається група маршрутів? Чи впливає вона на URL?
2. Як створити слот паралельного маршруту і як він потрапляє в layout?
3. Для чого потрібен файл `default.tsx`?
4. Чому стан у layout зберігається при навігації між дочірніми сторінками?
5. Чим `template.tsx` відрізняється від `layout.tsx`?
6. У яких випадках доцільно використовувати паралельні маршрути замість звичайних компонентів?

## Рекомендована література

1. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
2. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
3. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
