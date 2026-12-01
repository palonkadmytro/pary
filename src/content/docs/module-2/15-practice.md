---
title: "Створення стилів з використанням препроцесора та оптимізація коду"
description: "Переводимо стилі сайту «Затишок» на Sass (dart-sass): встановлюємо компілятор через npm, розбиваємо style.css на партіали за архітектурою 7-1, підключаємо їх через @use і @forward, використовуємо змінні, мапи, цикли, міксини, функції та вкладеність. Оптимізуємо результат: стиснення, source maps, Autoprefixer, пошук невикористаного CSS і перевірка в Lighthouse."
type: practice
pair: 15
topic: 32
---

## Мета роботи

- Зрозуміти, які задачі розв'язує препроцесор і чим Sass відрізняється від сучасного «чистого» CSS.
- Встановити Dart Sass через npm і налаштувати скрипти для розробки та production-збірки.
- Розбити великий `style.css` на партіали і зібрати їх модульною системою `@use` / `@forward`.
- Застосувати змінні, мапи, цикл `@each`, міксини з `@content`, власну функцію та вкладеність з `&`.
- Розв'язати проблему з практичної 12: використовувати точки зламу як змінні в медіазапитах.
- Оптимізувати CSS: стиснення, source maps, автопрефікси, пошук невикористаних правил, порівняння в Lighthouse.

## Що потрібно

| Програма | Призначення | Де взяти |
|---|---|---|
| **Node.js LTS** (актуальна LTS-версія) | Запуск npm і компілятора Sass | [nodejs.org](https://nodejs.org) |
| **VS Code** + **Live Server** | Редактор і локальний сервер | [code.visualstudio.com](https://code.visualstudio.com) |
| Chrome або Edge | Source maps, Coverage, Lighthouse у DevTools | — |
| **Проєкт «Затишок»** | Результат практичної 12 | Ваша папка `zatyshok/` |
| Документація Sass | Довідка з модулів і функцій | [sass-lang.com/documentation](https://sass-lang.com/documentation/) |

## Короткі теоретичні відомості

Детально синтаксис Sass розглянуто в лекції про препроцесори (див. PDF викладача).

**Препроцесор** — програма, яка перетворює код розширеною мовою на звичайний CSS. Браузер Sass не розуміє: він отримує лише скомпільований `.css`.

**Sass** має два синтаксиси: `.sass` (з відступами, без фігурних дужок) і `.scss` (надмножина CSS — будь-який CSS є валідним SCSS). Ми використовуємо SCSS. Єдина підтримувана реалізація — **Dart Sass** (пакет `sass` у npm); LibSass (`node-sass`) і Ruby Sass застаріли і не розвиваються.

Сучасний CSS уже має змінні, вкладеність і `calc()`. Навіщо тоді Sass?

| Можливість | Чистий CSS (2026) | Sass |
|---|---|---|
| Змінні | `--color: …` — працюють у браузері, можна змінювати «наживо» | `$color: …` — існують лише під час компіляції |
| Змінні в медіазапитах | ❌ не працюють | ✅ `@media (width >= $md)` |
| Вкладеність | ✅ нативна (CSS Nesting) | ✅ плюс склеювання класів `&__title`, `&--new` |
| Розбиття на файли | `@import` у CSS = додаткові HTTP-запити | Партіали збираються в **один** файл |
| Міксини, цикли, умови, функції | ❌ (немає або експериментально) | ✅ `@mixin`, `@each`, `@if`, `@function` |
| Перевірка помилок | браузер мовчки ігнорує | компілятор зупиняється з повідомленням |

Тому на практиці їх **поєднують**: Sass-змінні — для того, що потрібно на етапі збирання (точки зламу, генерація класів), CSS-змінні — для того, що може змінюватися в браузері (теми, кольори).

:::caution[@import у Sass застарів]
У старих підручниках файли Sass підключають через `@import`. У Dart Sass це правило оголошено застарілим (deprecated) і буде видалено в Sass 3.0. Використовуйте лише `@use` і `@forward`: вони дають простори імен, підключають кожен файл один раз і не «засмічують» глобальну область видимості.
:::

## Хід роботи

### Крок 1. Ініціалізація npm і встановлення Sass

Відкрийте папку `zatyshok/` у VS Code і термінал (**Terminal → New Terminal**). Перевірте Node.js:

```bash
node -v
npm -v
```

Створіть `package.json` і встановіть Sass як залежність для розробки:

```bash
npm init -y
npm install --save-dev sass
```

З'явиться папка `node_modules/` і файл `package-lock.json`; версію компілятора покаже `npx sass --version`.

Створіть `.gitignore`, щоб не комітити залежності:

```text title=".gitignore"
node_modules/
```

### Крок 2. Скрипти збирання

Відкрийте `package.json` і замініть розділ `scripts`:

```json title="package.json (фрагмент)"
{
  "name": "zatyshok",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "sass --watch scss/main.scss css/style.css",
    "build": "sass scss/main.scss css/style.css --style=compressed --no-source-map"
  },
  "devDependencies": {
    "sass": "^1.x.x"
  }
}
```

| Скрипт | Команда | Що робить |
|---|---|---|
| `dev` | `npm run dev` | Стежить за `scss/`, перекомпільовує після кожного збереження, генерує source map |
| `build` | `npm run build` | Одноразова збірка для публікації: стиснений CSS без source map |

Збережіть поточний файл стилів як резервну копію — він знадобиться для порівняння:

```bash
cp css/style.css css/style.legacy.css
```

У PowerShell `cp` теж працює; у класичному `cmd` — `copy css\style.css css\style.legacy.css`.

### Крок 3. Структура партіалів

**Партіал** (partial) — файл, ім'я якого починається з `_`. Sass не компілює його окремо, а лише підключає в інші файли. Використаємо спрощену архітектуру **7-1** (сім папок, один головний файл):

```text
scss/
├── abstracts/   # нічого не виводить у CSS: _variables, _functions, _mixins, _index
├── base/        # _reset, _typography, _utilities
├── layout/      # каркас: _page, _header, _footer
├── components/  # повторювані блоки: _buttons, _cards, _menu-table, _form, _hint, _fab
├── pages/       # окремі сторінки: _home, _menu, _about, _gallery, _contacts
└── main.scss    # єдина точка входу
```

Створіть папки й порожні файли. Далі ми переносимо в них правила з `style.legacy.css` — **по розділах**, які ми позначали коментарями `/* ===== N. … ===== */` з практичної 4.

| Розділ `style.css` | Куди переносимо |
|---|---|
| 1. Змінні | `abstracts/_variables.scss` |
| 2. Скидання, `.visually-hidden`, `prefers-reduced-motion` | `base/_reset.scss`, `base/_utilities.scss` |
| 3. Типографіка, `.container` | `base/_typography.scss`, `layout/_page.scss` |
| 4. Шапка (+ skip-link, мобільне меню) | `layout/_header.scss` |
| 5. Hero, 7. Секції, 8. Переваги | `pages/_home.scss`, `layout/_page.scss` |
| 6. Кнопки, 9. Картки, 10. Таблиця, 11. Форма | `components/…` |
| 12. Футер | `layout/_footer.scss` |
| 13. Позиціонування, 14. Макети | розподіляємо за компонентами і сторінками |

### Крок 4. Змінні та мапи

```scss title="scss/abstracts/_variables.scss"
// Кольори — мапа: з неї згенеруємо CSS-змінні
$colors: (
  "bg": #fbf7f2,
  "surface": #ffffff,
  "text": #3b2a20,
  "muted": #7a6656,
  "primary": #8b5a2b,
  "accent": #e9c46a,
  "border": #e8dccf,
  "success": #2f6f5e,
);

// Точки зламу (практична 12)
$breakpoints: (
  "sm": 40rem,
  "md": 48rem,
  "lg": 64rem,
);

$font-body: "Nunito", system-ui, sans-serif;
$font-heading: "Lora", Georgia, serif;

$radius: 12px;
$shadow: 0 2px 8px rgb(59 42 32 / 0.08);

// Шкала z-index (практична 6)
$z: (
  "hint": 10,
  "fab": 90,
  "header": 100,
  "skip-link": 1000,
);
```

**Мапа** (map) — набір пар «ключ: значення» в круглих дужках. Замість десятка окремих змінних — одна структура, яку можна перебирати циклом.

### Крок 5. Функції та міксини

Власна функція переводить пікселі з макета дизайнера в `rem`:

```scss title="scss/abstracts/_functions.scss"
@use "sass:math";

// rem(24) → 1.5rem
@function rem($px, $base: 16) {
  @return math.div($px, $base) * 1rem;
}
```

Ділення в Sass виконується функцією `math.div()` з вбудованого модуля `sass:math`. Старий запис `$px / 16` застарів, бо `/` у CSS — це ще й роздільник (`grid-column: 1 / -1`).

Міксини — багаторазові шматки CSS:

```scss title="scss/abstracts/_mixins.scss"
@use "sass:map";
@use "variables" as *;

// Медіазапит за назвою точки зламу: @include mq(md) { ... }
@mixin mq($name) {
  @if not map.has-key($breakpoints, $name) {
    @error "Невідома точка зламу «#{$name}». Доступні: #{map.keys($breakpoints)}";
  }

  @media (width >= #{map.get($breakpoints, $name)}) {
    @content;
  }
}

// Приховати візуально, залишити для екранних читачів
@mixin visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

// Єдиний стиль фокуса
@mixin focus-ring($offset: 2px) {
  outline: 3px solid var(--color-accent);
  outline-offset: $offset;
}
```

- `@content` — місце, куди підставляється блок, переданий у міксин у фігурних дужках.
- `@error` зупиняє компіляцію з повідомленням: якщо хтось напише `mq(xl)`, помилку буде видно одразу в терміналі, а не через тиждень у браузері.
- `#{...}` — **інтерполяція**: вставляє значення Sass-виразу всередину тексту CSS (тут — в умову медіазапиту).

Збираємо папку `abstracts` в один модуль:

```scss title="scss/abstracts/_index.scss"
@forward "variables";
@forward "functions";
@forward "mixins";
```

`@forward` «пробрасує» вміст файлів далі. Тепер будь-який партіал отримує доступ до всього одним рядком: `@use "../abstracts" as *;` (Sass сам знайде `_index.scss` у папці).

### Крок 6. Базові стилі: генерація CSS-змінних

```scss title="scss/base/_reset.scss"
@use "../abstracts" as *;

:root {
  // Генеруємо --color-bg, --color-surface, ... з мапи
  @each $name, $value in $colors {
    --color-#{$name}: #{$value};
  }

  --color-primary-dark: #6b421c;
  --font-body: #{$font-body};
  --font-heading: #{$font-heading};
  --radius: #{$radius};
  --shadow: #{$shadow};
  --space-section: clamp(2.5rem, 1.5rem + 4vw, 5rem);
  --gutter: clamp(1rem, 0.5rem + 2vw, 2rem);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-padding-top: rem(96);
}

// body, img і @media (prefers-reduced-motion) — перенесіть з розділу 2 без змін
```

Цикл `@each` перебирає мапу і для кожної пари створює рядок. Після компіляції в CSS буде звичайний `:root { --color-bg: #fbf7f2; --color-surface: #fff; … }`. Додали колір у мапу — CSS-змінна з'явиться сама.

Значення CSS-змінних обгорнуті в інтерполяцію `#{$value}`: так Sass гарантовано вставляє значення як текст, без спроб його інтерпретувати.

```scss title="scss/base/_utilities.scss"
@use "../abstracts" as *;

.visually-hidden {
  @include visually-hidden;
}
```

Перенесіть типографіку з розділу 3 у `base/_typography.scss` майже без змін — додайте лише `@use "../abstracts" as *;` першим рядком і замініть `a:focus-visible { outline…; outline-offset… }` на `@include focus-ring;`.

### Крок 7. Вкладеність і BEM: шапка

Ось де Sass економить найбільше. Порівняйте з розрізненими правилами `.site-header`, `.site-header__inner`, `.nav__list`, `.nav__link`, `.burger` та двома окремими медіазапитами з практичних 4–12:

```scss title="scss/layout/_header.scss"
@use "sass:map";
@use "../abstracts" as *;

.skip-link {
  position: absolute;
  z-index: map.get($z, "skip-link");
  // ...решта властивостей з практичної 6
  transform: translateY(-150%);

  &:focus {
    transform: translateY(0);
  }
}

.site-header {
  position: sticky;
  top: 0;
  z-index: map.get($z, "header");
  padding-block: 0.75rem;
  background-color: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  box-shadow: 0 2px 12px rgb(59 42 32 / 0.08);

  &__inner {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem 2rem;
  }

  // Стан «меню відкрите»
  &:has(.nav-toggle:checked) {
    .nav { display: block; }

    .burger {
      background-color: var(--color-primary);
      border-color: var(--color-primary);
      color: #fff;
    }
  }

  &:has(.nav-toggle:focus-visible) .burger {
    @include focus-ring;
  }
}

.burger {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.5rem 0.9rem;
  border: 2px solid var(--color-border);
  border-radius: 999px;
  font-weight: 700;
  cursor: pointer;
  user-select: none;

  @include mq(md) {
    display: none;
  }
}

.nav {
  display: none;
  flex-basis: 100%;

  @include mq(md) {
    display: block;
    flex-basis: auto;
  }

  &__list {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    margin: 0;
    padding: 0 0 0.5rem;
    list-style: none;

    @include mq(md) {
      flex-direction: row;
      padding-bottom: 0;
    }
  }

  &__link {
    display: block;
    padding: 0.75rem 1rem;
    border-radius: 999px;
    color: var(--color-text);
    font-weight: 600;
    text-decoration: none;

    &:hover {
      background-color: var(--color-bg);
      color: var(--color-primary);
    }

    &[aria-current="page"] {
      background-color: var(--color-primary);
      color: #fff;
    }

    @include mq(md) {
      display: inline-block;
      padding: 0.4rem 0.8rem;
    }
  }
}
```

Логотип (`.logo`, `.logo__img`, `.logo__text`) перенесіть у цей самий файл за тим самим принципом.

Як Sass розгортає `&`:

| SCSS | CSS |
|---|---|
| `.nav { &__link { … } }` | `.nav__link { … }` |
| `&__link { &:hover { … } }` | `.nav__link:hover { … }` |
| `&__link { &[aria-current="page"] { … } }` | `.nav__link[aria-current="page"] { … }` |
| `.site-header { &:has(...) { .nav { … } } }` | `.site-header:has(...) .nav { … }` |
| `.burger { @include mq(md) { … } }` | `@media (width >= 48rem) { .burger { … } }` |

Тепер медіазапит стоїть **всередині** компонента, якого стосується: щоб зрозуміти, як виглядає меню на планшеті, не треба гортати файл.

:::caution[Правило трьох рівнів]
Не вкладайте глибше ніж на 3 рівні. Запис `.site-header { .nav { ul { li { a { … } } } } }` згенерує селектор `.site-header .nav ul li a` зі специфічністю (0, 2, 3), який важко перебити і який ламається від будь-якої зміни розмітки. З BEM вкладеність майже завжди однорівнева: `&__element`, `&--modifier`, `&:hover`.
:::

### Крок 8. Цикл для варіантів кнопок

На практичній 4 у нас були `.btn--primary` і `.btn--outline`. Додамо третій варіант — `.btn--dark` для світлого фону — і згенеруємо кольорові варіанти циклом:

```scss title="scss/components/_buttons.scss"
@use "sass:color";
@use "sass:list";
@use "sass:map";
@use "../abstracts" as *;

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border: 2px solid transparent;
  border-radius: 999px;
  font: inherit;
  font-weight: 700;
  text-decoration: none;
  cursor: pointer;
  transition: background-color 0.2s, color 0.2s;

  &:focus-visible {
    @include focus-ring;
  }

  &--outline {
    border-color: #fff;
    color: #fff;

    &:hover {
      background-color: #fff;
      color: var(--color-text);
    }
  }
}

// Суцільні кнопки: назва модифікатора → (фон, текст)
$btn-variants: (
  "primary": (map.get($colors, "accent"), map.get($colors, "text")),
  "dark": (map.get($colors, "text"), #fff),
);

@each $name, $pair in $btn-variants {
  $bg: list.nth($pair, 1);
  $fg: list.nth($pair, 2);

  .btn--#{$name} {
    background-color: $bg;
    color: $fg;

    &:hover {
      background-color: color.adjust($bg, $lightness: 8%);
      color: $fg;
    }
  }
}
```

- `@each` створює класи `.btn--primary` і `.btn--dark`; новий варіант — це лише новий рядок у мапі.
- `color.adjust($bg, $lightness: 8%)` обчислює світліший відтінок **під час компіляції**. Раніше ми підбирали `#f1d488` для hover вручну.
- Тут кольори беремо з Sass-мапи, а не з CSS-змінних: функції модуля `sass:color` працюють лише з реальними значеннями кольору, а `var(--color-accent)` для Sass — просто текст.

:::note[Глобальні функції застаріли]
Старі глобальні `darken()`, `lighten()`, `map-get()`, `nth()` ще працюють, але оголошені застарілими. Використовуйте функції модулів: `color.adjust()`, `color.scale()`, `map.get()`, `math.div()` — їх підключають через `@use "sass:color"` тощо.
:::

### Крок 9. Решта компонентів і сторінок

Перенесіть решту правил за тим самим принципом: `@use "../abstracts" as *;` першим рядком, вкладеність для BEM-елементів і станів, `@include mq(...)` замість `@media`, `map.get($z, ...)` замість «магічних» чисел `z-index`. Приклад для галереї, де вкладеність особливо помітна:

```scss title="scss/pages/_gallery.scss"
@use "../abstracts" as *;

.gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-auto-rows: 9rem;
  grid-auto-flow: dense;
  gap: 0.5rem;

  @include mq(md) {
    grid-template-columns: repeat(auto-fill, minmax(15rem, 1fr));
    grid-auto-rows: 14rem;
    gap: 1rem;
  }

  &__item {
    position: relative;
    margin: 0;
    overflow: hidden;
    border-radius: $radius;

    &--wide { grid-column: span 2; }
    &--tall { grid-row: span 2; }

    img {
      display: block;
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: scale 0.4s;
    }

    &:hover img { scale: 1.05; }

    figcaption {
      position: absolute;
      inset-inline: 0;
      bottom: 0;
      padding: 1.5rem 0.75rem 0.5rem;
      background: linear-gradient(transparent, rgb(30 20 14 / 0.85));
      color: #fff;
      font-size: 0.85rem;
      font-weight: 600;
      pointer-events: none;

      @media (hover: hover) {
        transform: translateY(100%);
        transition: transform 0.3s;
      }
    }

    @media (hover: hover) {
      &:hover figcaption,
      &:focus-within figcaption {
        transform: translateY(0);
      }
    }
  }

  &__link {
    display: block;
    height: 100%;

    &:focus-visible { @include focus-ring(-3px); }
  }
}
```

Розподіл інших правил:

- `layout/_page.scss` — `.container`, `.section`, `.section--alt`, `.section__title` з `::after`;
- `layout/_footer.scss` — `.site-footer` з `&__inner`, `&__address`, `&__copy`, посиланнями `tel:` / `mailto:`;
- `components/_cards.scss` — `.card` з `&__label`, `&__label--new`, `&__img`, `&__body`, `&__price` і `.cards`;
- `components/_menu-table.scss` — `.table-wrap` і `.menu-table` з `caption`, `th`, `td`, `tbody tr:nth-child(even)`;
- `components/_form.scss` — `.booking-form`, `.form-field` з `&--full`, `&:has([required]) label::after`, поля і `:user-invalid`;
- `components/_hint.scss`, `components/_fab.scss` — підказки й плаваюча кнопка (у `.fab__text` використайте `@include visually-hidden;`);
- `pages/_home.scss` — `.hero` з `&__badge`, `&__text`, `&__actions`, `.features`, `.feature`;
- `pages/_menu.scss`, `pages/_about.scss`, `pages/_contacts.scss` — `.menu-layout`, `.menu-nav`, `.about`, `.contacts`.

:::tip[Хто що успадкував]
Під час перенесення ви напевно знайдете дублікати: наприклад, `.site-header` описано і в розділі 4, і в розділі 13 (`position: sticky` з практичної 6), а `.gallery__item` — тричі. Об'єднуйте їх в одне правило. Це вже оптимізація: менше коду, менше конфліктів каскаду.
:::

### Крок 10. Головний файл і компіляція

```scss title="scss/main.scss"
// Кав'ярня «Затишок» — точка входу стилів
// Порядок важливий: від загального до конкретного

@use "base/reset";
@use "base/typography";
@use "base/utilities";

@use "layout/page";
@use "layout/header";
@use "layout/footer";

@use "components/buttons";
@use "components/cards";
@use "components/menu-table";
@use "components/form";
@use "components/hint";
@use "components/fab";

@use "pages/home";
@use "pages/menu";
@use "pages/about";
@use "pages/gallery";
@use "pages/contacts";
```

`abstracts` у `main.scss` не підключаємо: кожен партіал робить це сам, а оскільки там лише змінні, функції й міксини, у CSS нічого зайвого не потрапить. Підкреслення `_` і розширення `.scss` у шляхах не пишемо.

Запустіть режим розробки:

```bash
npm run dev
```

```text
Compiled scss/main.scss to css/style.css.
Sass is watching for changes. Press Ctrl-C to stop.
```

Термінал тепер зайнятий спостереженням — для інших команд відкрийте другий термінал (`+` на панелі терміналу). HTML-файли **не змінюються**: вони, як і раніше, підключають `css/style.css`.

Пройдіться по всіх сторінках у Live Server і порівняйте з попереднім виглядом. Якщо щось відрізняється, порівняйте згенерований `style.css` з `style.legacy.css` (у VS Code: виділіть обидва файли в провіднику → правий клік → **Compare Selected**).

:::caution[Типові помилки компіляції]
- `Error: Undefined variable.` / `Undefined mixin.` — у партіалі забули `@use "../abstracts" as *;`.
- `Error: Can't find stylesheet to import.` — неправильний шлях у `@use` (шляхи відносні від поточного файлу).
- `Error: expected "{".` — пропущена дужка або крапка з комою; Sass показує файл, рядок і стрілку на місце помилки.
- Помилка з вашого `@error` — у `mq()` передано невідому точку зламу.

Поки є помилка, Sass не перезаписує `style.css` — сайт залишається у попередньому стані.
:::

### Крок 11. Source maps у DevTools

У режимі `dev` поруч із `style.css` з'явився `style.css.map` — **карта коду** (source map), яка зв'язує кожне правило CSS з рядком у `.scss`.

1. Відкрийте головну, `F12`, виділіть кнопку «Переглянути меню».
2. На панелі **Styles** біля правила `.btn--primary` замість `style.css:123` стоїть `_buttons.scss:44`. Клацніть — DevTools відкриє вихідний SCSS-файл.
3. Без карти коду ви бачили б лише згенерований CSS і мусили б самі шукати, з якого партіала прийшло правило.

У production карта коду зазвичай не потрібна, тому скрипт `build` запускається з `--no-source-map`.

### Крок 12. Оптимізація: стиснення і автопрефікси

Зупиніть `dev` (`Ctrl+C`) і зберіть production-версію:

```bash
npm run build
```

Порівняйте розміри файлів у папці `css/` (провідник ОС або `ls -l css/` у терміналі). Орієнтовно: `style.legacy.css` (ручний, з коментарями і дублікатами) — близько 18 КБ, `style.css` після `dev` — 15 КБ, після `build` — 10 КБ.

`--style=compressed` прибирає пробіли, переноси рядків і коментарі (крім тих, що починаються з `/*!`). Додатково сервер зазвичай стискає CSS алгоритмом gzip або Brotli під час передачі — реальний трафік буде ще в 3–4 рази менший.

Тепер **автопрефікси**. Деякі браузери досі потребують префіксів (`-webkit-` тощо) для окремих властивостей. Писати їх вручну не треба — це робить **Autoprefixer** на основі бази даних Can I Use:

```bash
npm install --save-dev postcss postcss-cli autoprefixer
```

Додайте в `package.json` перелік браузерів, які ми підтримуємо, і скрипт:

```json title="package.json (фрагмент)"
{
  "scripts": {
    "dev": "sass --watch scss/main.scss css/style.css",
    "build": "sass scss/main.scss css/style.css --style=compressed --no-source-map && npm run prefix",
    "prefix": "postcss css/style.css --use autoprefixer --replace --no-map"
  },
  "browserslist": [
    "defaults"
  ]
}
```

- `defaults` — загальноприйнятий набір Browserslist: браузери з часткою понад 0,5%, останні дві версії кожного і без «мертвих» браузерів. Подивитися, що саме входить у список: `npx browserslist`.
- `--replace` — PostCSS перезаписує файл на місці.
- `&&` — друга команда виконується, лише якщо перша завершилася успішно.

Запустіть `npm run build` ще раз і пошукайте у `style.css` (`Ctrl+F`) `-webkit-`. Скільки префіксів додано, залежить від поточної бази Can I Use: у 2026 році їх небагато, бо більшість властивостей давно підтримуються без префіксів. Саме тому префікси й варто довірити інструменту, а не пам'яті.

### Крок 13. Невикористаний CSS і Lighthouse

1. На головній відкрийте DevTools → **⋮ → More tools → Coverage** і натисніть кнопку перезавантаження в цій панелі.
2. Знайдіть рядок `style.css`: червона частина смуги — правила, які **на цій сторінці** не використані. Клацніть на рядок — у вихідному коді невикористані правила позначені червоним.
3. Пройдіться по інших сторінках з відкритою вкладкою Coverage (кнопка запису має бути активною) — частка невикористаного зменшиться: стилі галереї потрібні лише галереї, форми — контактам.
4. Якщо правило не використовується **на жодній** сторінці (наприклад, залишки експериментів з практичних 4–6), видаліть його з SCSS.

Для сайту з п'яти сторінок і ~10 КБ CSS один файл — правильне рішення: браузер завантажує його один раз і кешує для всіх сторінок. Розділення CSS за сторінками чи автоматичне видалення невикористаних правил (наприклад, PurgeCSS) має сенс для великих проєктів і CSS-фреймворків.

Завершальна перевірка — Lighthouse (Mobile, інкогніто) для головної. Порівняйте з результатом практичної 12. Корисні пункти для CSS:

- **Eliminate render-blocking resources** — CSS блокує відмальовування, тому чим менший файл, тим краще. Шрифти Google підключені з `display=swap` — текст видно одразу.
- **Avoid an excessive DOM size** і **Avoid large layout shifts** — у нас усі `<img>` мають `width` і `height`.
- Якщо Lighthouse радить зменшити кількість накреслень шрифтів, перевірте, чи використовуються всі ваги (`Nunito:wght@400;600;700`). Кожна вага — окремий файл шрифту.

### Крок 14. Підсумкова структура

```text
zatyshok/
├── css/style.css         # згенерований — вручну НЕ редагуємо
├── css/style.legacy.css  # резервна копія (після перевірки можна видалити)
├── images/
├── node_modules/         # у .gitignore
├── scss/                 # abstracts, base, components, layout, pages, main.scss
├── .gitignore, package.json, package-lock.json
└── *.html                # 5 сторінок
```

:::danger[Не редагуйте style.css вручну]
Відтепер `css/style.css` — результат збирання. Будь-яка зміна в ньому зникне при наступній компіляції. Усі правки — лише в `scss/`. Щоб нагадати про це колегам, додайте на початок `main.scss` коментар `/*! Згенеровано з scss/ — не редагувати вручну */` — завдяки `!` він збережеться навіть у стисненому файлі.
:::

**Результат роботи:** стилі сайту «Затишок» переписано на Sass: 20 партіалів у п'яти папках, змінні й мапи для кольорів, точок зламу і `z-index`, генерація CSS-змінних і варіантів кнопок циклами, міксини `mq()`, `visually-hidden`, `focus-ring`, функція `rem()`, BEM-вкладеність з `&`. Скрипт `npm run dev` компілює з source maps, `npm run build` — стиснений CSS з автопрефіксами. Сайт виглядає так само, як після практичної 12, але код став коротшим, без дублікатів і зручним для підтримки.

## Завдання для самостійного виконання

1. ★ Додайте в мапу `$colors` колір `"danger": #b3261e` і замініть ним «жорсткі» кольори помилки у формі (`:user-invalid`, зірочка обов'язкового поля). Переконайтеся, що змінна `--color-danger` з'явилася в `:root` згенерованого CSS.
2. ★ Використайте функцію `rem()` для всіх відступів, які в макеті задані в пікселях (наприклад, `padding: rem(12) rem(20)`). Перевірте в `style.css`, що вийшли правильні значення в `rem`.
3. ★★ Створіть міксин `card-surface` (фон, рамка, радіус, тінь), який повторюється в `.card`, `.booking-form`, `.menu-nav` і `.feature`, і замініть ним дублікати. Порівняйте розмір `style.css` до і після. Поясніть, чим міксин відрізняється від `%placeholder` з `@extend` і що з них вигідніше в цьому випадку.
4. ★★ Згенеруйте утилітарні класи відступів циклом `@each` по мапі `$spaces: ("sm": 0.5rem, "md": 1rem, "lg": 2rem)`: `.mt-sm`, `.mt-md`, `.mt-lg`, `.mb-sm` тощо (вкладений цикл по `("t": top, "b": bottom)`).
5. ★★★ Реалізуйте темну тему: друга мапа `$colors-dark` і цикл `@each`, що генерує змінні всередині `@media (prefers-color-scheme: dark) { :root { … } }`. Додайте перевірку через `@if`, що в обох мапах однакові ключі, і `@error`, якщо якогось кольору бракує.

## Контрольні питання

1. Що таке препроцесор? Чому браузер не може виконати `.scss` напряму?
2. Чим відрізняються синтаксиси `.sass` і `.scss`? Чому `node-sass` не використовують?
3. Чим Sass-змінні відрізняються від CSS-змінних? Коли яку використовувати?
4. Що таке партіал? Для чого `_index.scss` і `@forward`?
5. Чому `@import` у Sass застарів і чим його замінює `@use`?
6. Як працює `&` у вкладених правилах? Що згенерує `.card { &__title { &:hover { … } } }`?
7. Що таке міксин і `@content`? Як міксин `mq()` розв'язує проблему змінних у медіазапитах?
8. Навіщо `math.div()` замість `/` і `color.adjust()` замість `darken()`?
9. Що таке source map і чому його не публікують у production?
10. Які оптимізації CSS ми застосували? Що робить Autoprefixer і звідки він знає, які префікси потрібні?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть перенесення всіх розділів у партіали; згенерований CSS має давати той самий вигляд, що й `style.legacy.css`.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Ініціалізуйте Git-репозиторій, переконайтеся, що `node_modules/` не потрапляє в коміт, і зробіть коміт `P15: Sass architecture and CSS build`. Перевірте, що після `git clone` і `npm install` команда `npm run build` збирає стилі.
4. Підготуйтеся до наступної пари: перечитайте лекцію «Вступ до JavaScript». Мобільне меню на чекбоксі — перший кандидат на переписування з JavaScript.

## Що здати

- Посилання на репозиторій або архів папки `zatyshok/` **без** `node_modules/`.
- Скриншот дерева папки `scss/` у VS Code.
- Скриншот панелі **Styles** у DevTools, де біля правила видно ім'я SCSS-партіала (source map).
- Таблиця розмірів `style.legacy.css` / `style.css` (dev) / `style.css` (build) і скриншот вкладки **Coverage**.
- Відповіді на контрольні питання.
