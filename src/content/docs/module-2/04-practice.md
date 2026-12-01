---
title: "Стилізація веб-сторінки з використанням основних селекторів та властивостей"
description: "Підключаємо зовнішню таблицю стилів до сайту кав'ярні «Затишок», додаємо класи в розмітку, задаємо кольори, шрифти, відступи й рамки, стилізуємо навігацію, кнопки, таблицю меню і форму бронювання за допомогою селекторів типів, класів, атрибутів, псевдокласів і псевдоелементів."
type: practice
pair: 4
topic: 21
---

## Мета роботи

- Підключити зовнішню таблицю стилів `css/style.css` до всіх сторінок сайту «Затишок».
- Навчитися додавати в розмітку класи за єдиною домовленістю іменування і не змінювати при цьому семантику HTML.
- Застосувати основні види селекторів: типу, класу, ідентифікатора, нащадка, дочірній, атрибута, псевдокласи та псевдоелементи.
- Оформити текст (шрифти, розміри, міжрядковий інтервал), кольори й фони, рамки та відступи блокової моделі.
- Задати палітру сайту через CSS-змінні (custom properties).
- Розібратися з каскадом, успадкуванням і специфічністю у DevTools; перевірити CSS валідатором W3C.

## Що потрібно

| Програма | Призначення | Де взяти |
|---|---|---|
| **VS Code** | Редактор коду | [code.visualstudio.com](https://code.visualstudio.com) |
| Розширення **Live Server** | Локальний сервер з автооновленням сторінки | Marketplace VS Code |
| Сучасний браузер | Chrome, Edge або Firefox з DevTools | — |
| **Проєкт «Затишок»** | Результат практичних модуля 1 (5 HTML-сторінок) | Ваша папка `zatyshok/` або репозиторій |
| **CSS Validator** | Перевірка коректності CSS | [jigsaw.w3.org/css-validator](https://jigsaw.w3.org/css-validator/) |

## Короткі теоретичні відомості

Докладно синтаксис CSS, способи підключення і види селекторів розібрано в лекціях «Вступ до CSS» і «Селектори» (див. PDF викладача). Тут — лише те, що знадобиться під час роботи.

**CSS-правило** складається із селектора і блоку оголошень:

```css
/* селектор    блок оголошень          */
.nav__link {
  color: #3b2a20;      /* властивість: значення; */
  font-weight: 600;
}
```

Є три способи підключити стилі: атрибут `style` (інлайн), елемент `<style>` у `<head>` і **зовнішній файл** через `<link rel="stylesheet">`. Для сайту з кількох сторінок використовуємо лише зовнішній файл: один `style.css` на всі сторінки, браузер завантажує його один раз і кешує.

Основні селектори, які ми використаємо:

| Селектор | Приклад | Що вибирає |
|---|---|---|
| Типу (тегу) | `h2` | Усі `<h2>` |
| Класу | `.btn` | Елементи з `class="btn"` |
| Ідентифікатора | `#booking` | Елемент з `id="booking"` (на сторінці лише один) |
| Нащадка | `.site-footer a` | Усі `<a>` будь-де всередині `.site-footer` |
| Дочірній | `.nav__list > li` | Лише прямі дочірні `<li>` |
| Сусідній | `h2 + p` | `<p>`, що стоїть одразу після `<h2>` |
| Атрибута | `a[href^="tel:"]` | Посилання, `href` яких починається з `tel:` |
| Псевдоклас | `a:hover`, `tr:nth-child(even)` | Елемент у певному стані чи позиції |
| Псевдоелемент | `p::first-line`, `li::marker` | Частина елемента або «віртуальний» елемент |

Коли до елемента застосовуються кілька правил з однією властивістю, переможця визначає **каскад** (cascade): спочатку важливість (`!important`), потім **специфічність** (specificity), потім порядок у коді — пізніше правило перемагає.

Специфічність записують трьома числами (A, B, C): A — кількість ідентифікаторів, B — класів, атрибутів і псевдокласів, C — тегів і псевдоелементів. Наприклад, `a` — (0, 0, 1), `.nav__link:hover` — (0, 2, 0), `#booking input` — (1, 0, 1). Порівнюють зліва направо: один ідентифікатор сильніший за будь-яку кількість класів. Інлайн-стиль сильніший за будь-який селектор.

Частина властивостей **успадковується** (inherit) нащадками: `color`, `font-*`, `line-height`, `text-align`. Інші — ні: `margin`, `padding`, `border`, `background`. Тому шрифт і колір тексту достатньо задати один раз для `body`.

**Домовленість про класи.** У курсі класи називаємо за методологією **BEM** (Block, Element, Modifier): `блок`, `блок__елемент`, `блок--модифікатор`. Наприклад: `.card`, `.card__title`, `.btn--primary`. Стилі вішаємо **на класи**, а не на ідентифікатори: `id` залишаємо для якорів (`#booking`) і зв'язку `label`–`input`.

## Хід роботи

### Крок 1. Підготовка проєкту

Відкрийте папку `zatyshok/` у VS Code. Після модуля 1 структура має бути приблизно такою:

```text
zatyshok/
├── images/         # logo.svg, hero.jpg, latte.jpg, cheesecake.jpg,
│                   # croissant.jpg, gallery-1.jpg … gallery-6.jpg
├── index.html      # головна
├── menu.html       # меню (таблиці напоїв і десертів)
├── about.html      # про нас
├── gallery.html    # галерея
└── contacts.html   # контакти і форма бронювання
```

Створіть папку `css/` і в ній порожній файл `style.css`. Запустіть Live Server (кнопка **Go Live** у рядку стану або правий клік на `index.html` → **Open with Live Server**).

Якщо у вашому проєкті зображення лежать в іншій папці (наприклад, `img/`) або сторінки названо інакше, нічого не перейменовуйте — враховуйте свої шляхи в прикладах нижче.

### Крок 2. Підключення таблиці стилів

У `<head>` **кожної з п'яти сторінок** додайте підключення шрифтів і `style.css`. Порядок важливий: спочатку шрифти, потім наші стилі.

```html title="index.html (фрагмент head)"
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Кав'ярня «Затишок» — головна</title>
  <meta name="description" content="Кав'ярня «Затишок»: свіжа кава, домашні десерти і бронювання столиків.">

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lora:wght@500;700&family=Nunito:wght@400;600;700&display=swap">
  <link rel="stylesheet" href="css/style.css">
</head>
```

- `preconnect` заздалегідь встановлює з'єднання з серверами шрифтів; `display=swap` показує текст системним шрифтом, поки фірмовий вантажиться;
- `Lora` (із засічками) — для заголовків, `Nunito` — для основного тексту; обидва мають кирилицю. Шлях `css/style.css` — відносний, від HTML-файлу.

Перевірте, що файл підключено: у DevTools (`F12`) на вкладці **Network** після оновлення сторінки має з'явитися запит `style.css` зі статусом `200`. Статус `404` означає помилку в шляху.

### Крок 3. Класи в розмітці

Стилізувати сайт лише селекторами тегів незручно: `<a>` у меню, у кнопці й у футері мають виглядати по-різному. Додамо класи. **Спільні частини** — шапка і футер — однакові на всіх сторінках, тож оновіть їх у кожному файлі.

```html title="Шапка (однакова на всіх сторінках)"
<body>
  <a class="skip-link" href="#main">Перейти до основного вмісту</a>

  <header class="site-header">
    <div class="container site-header__inner">
      <a class="logo" href="index.html">
        <img class="logo__img" src="images/logo.svg" alt="" width="48" height="48">
        <span class="logo__text">Затишок</span>
      </a>

      <nav class="nav" aria-label="Головне меню">
        <ul class="nav__list">
          <li><a class="nav__link" href="index.html" aria-current="page">Головна</a></li>
          <li><a class="nav__link" href="menu.html">Меню</a></li>
          <li><a class="nav__link" href="about.html">Про нас</a></li>
          <li><a class="nav__link" href="gallery.html">Галерея</a></li>
          <li><a class="nav__link" href="contacts.html">Контакти</a></li>
        </ul>
      </nav>
    </div>
  </header>
```

Атрибут `aria-current="page"` (з практичної про доступність) ставимо лише на посилання **поточної** сторінки: на `menu.html` — на «Меню», на `contacts.html` — на «Контакти» тощо. Скоро ми використаємо його як селектор.

У футері: `<footer class="site-footer">`, всередині — `<div class="container site-footer__inner">`, у ньому `<address class="site-footer__address">` з адресою, посиланнями `tel:` і `mailto:`, абзац `site-footer__hours` з графіком роботи і абзац `site-footer__copy` з копірайтом.

Тепер головна сторінка. Замініть вміст `<main>` на варіант із класами (текст можна залишити свій):

```html title="index.html (main)"
<main id="main">
  <section class="hero">
    <div class="container">
      <h1 class="hero__title">Кава, яка зігріває</h1>
      <p class="hero__text">Свіжообсмажене зерно, домашня випічка і тиша, в якій приємно читати.</p>
      <p class="hero__actions">
        <a class="btn btn--primary" href="menu.html">Переглянути меню</a>
        <a class="btn btn--outline" href="contacts.html#booking">Забронювати столик</a>
      </p>
    </div>
  </section>

  <section class="section">
    <div class="container">
      <h2 class="section__title">Чому «Затишок»</h2>
      <ul class="features">
        <li class="feature">
          <h3 class="feature__title">Своє обсмаження</h3>
          <p>Обсмажуємо зерно щотижня невеликими партіями.</p>
        </li>
        <!-- ще дві переваги: «Домашні десерти», «Тихий зал» -->
      </ul>
    </div>
  </section>

  <section class="section section--alt">
    <div class="container">
      <h2 class="section__title">Хіти тижня</h2>
      <div class="cards">
        <article class="card">
          <img class="card__img" src="images/latte.jpg" alt="Лате з молочною пінкою у формі серця" width="400" height="300">
          <div class="card__body">
            <h3 class="card__title">Лате на кокосовому</h3>
            <p class="card__text">Подвійне еспресо, кокосове молоко, ваніль.</p>
            <p class="card__price">85 грн</p>
          </div>
        </article>
        <!-- ще дві картки: чізкейк і круасан — за тим самим зразком -->
      </div>
    </div>
  </section>
</main>
```

На решті сторінок додайте `id="main"` до `<main>` і класи `section` / `container` до основних секцій. Таблицям у `menu.html` додайте клас `menu-table`, формі в `contacts.html` — `booking-form` (і `id="booking"` для якоря), фігурам у `gallery.html` — клас `gallery__item`, а їхній обгортці — `gallery` (стилі галереї зробимо на практичних 6 і 8).

Клас `container` — службовий: він обмежує ширину вмісту і центрує його. Ми навмисно ставимо його у **внутрішній** `div`, щоб фон секції (`.hero`, `.section--alt`) міг тягнутися на всю ширину вікна, а текст — ні.

### Крок 4. Змінні, скидання і базова типографіка

Почнемо `style.css` з палітри. CSS-змінні (custom properties) оголошуємо на `:root` — це елемент `<html>`, тож вони доступні всюди і читаються через `var()`.

```css title="css/style.css"
/* ============ 1. Змінні ============ */
:root {
  --color-bg: #fbf7f2;          /* кремовий фон */
  --color-surface: #ffffff;     /* картки, таблиці, форма */
  --color-text: #3b2a20;        /* темна кава */
  --color-muted: #7a6656;       /* другорядний текст */
  --color-primary: #8b5a2b;     /* карамель */
  --color-primary-dark: #6b421c;
  --color-accent: #e9c46a;      /* медовий акцент */
  --color-border: #e8dccf;

  --font-body: "Nunito", system-ui, sans-serif;
  --font-heading: "Lora", Georgia, serif;

  --radius: 12px;
  --shadow: 0 2px 8px rgb(59 42 32 / 0.08);
}

/* ============ 2. Скидання ============ */
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--font-body);
  line-height: 1.6;
  color: var(--color-text);
  background-color: var(--color-bg);
}

img {
  max-width: 100%;
  height: auto;
}
```

- `box-sizing: border-box` — ширина елемента тепер **включає** `padding` і `border`. Без цього блок з `width: 300px` і `padding: 20px` займав би 340px. Псевдоелементи `::before`/`::after` теж охоплюємо.
- `rem` — одиниця відносно розміру шрифту `<html>` (за замовчуванням 16px). Якщо користувач збільшить шрифт у налаштуваннях браузера, сайт масштабується разом з ним.
- `max-width: 100%` для `img` — велике фото не вилізе за межі свого блока.

Додайте заголовки, абзаци і посилання:

```css title="css/style.css (продовження)"
/* ============ 3. Типографіка ============ */
h1, h2, h3 {
  margin-top: 0;
  font-family: var(--font-heading);
  line-height: 1.2;
}

h1 { font-size: 2.75rem; }
h2 { font-size: 2rem; }
h3 { font-size: 1.25rem; }

p {
  margin-top: 0;
  margin-bottom: 1rem;
}

a {
  color: var(--color-primary);
  text-decoration-thickness: 1px;
  text-underline-offset: 3px;
}

a:hover {
  color: var(--color-primary-dark);
  text-decoration-thickness: 2px;
}

a:focus-visible {
  outline: 3px solid var(--color-accent);
  outline-offset: 2px;
}

.container {
  max-width: 72rem;             /* 1152px */
  margin-inline: auto;
  padding-inline: 1rem;
}
```

Збережіть і подивіться на головну: шрифти змінилися, текст став теплого кавового кольору, вміст відцентровано. `margin-inline: auto` — це `margin-left` і `margin-right` одночасно (логічна властивість, logical property); у блока з обмеженою шириною автоматичні відступи ділять вільне місце порівну — класичний спосіб центрування. Аналогічно `padding-block` задає верхній і нижній внутрішні відступи.

:::caution[Не прибирайте outline без заміни]
`:focus-visible` спрацьовує під час навігації клавіатурою (`Tab`). `outline: none` без альтернативи робить сайт непридатним для людей без миші. Натисніть кілька разів `Tab` — жовта рамка має бути видна на кожному посиланні.
:::

### Крок 5. Шапка і навігація

Посилання skip-link поки що залишаємо без стилів — у практичній 6 ми сховаємо його й показуватимемо лише при фокусі з клавіатури.

```css title="css/style.css (продовження)"
/* ============ 4. Шапка ============ */
.site-header {
  background-color: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  padding-block: 0.75rem;
}

.logo {
  display: inline-block;
  color: var(--color-text);
  text-decoration: none;
}

.logo__img {
  vertical-align: middle;
}

.logo__text {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
  vertical-align: middle;
}
```

Навігацію поки що вишикуємо в рядок через `display: inline-block`. На практичній 8 замінимо це на Flexbox.

```css title="css/style.css (продовження)"
.nav__list {
  margin: 0.5rem 0 0;
  padding: 0;
  list-style: none;              /* прибираємо маркери списку */
}

.nav__list > li {
  display: inline-block;         /* пункти стають у рядок */
}

.nav__link {
  display: inline-block;         /* щоб працювали вертикальні padding */
  padding: 0.4rem 0.8rem;
  border-radius: 999px;
  color: var(--color-text);
  font-weight: 600;
  text-decoration: none;
}

.nav__link:hover {
  background-color: var(--color-bg);
  color: var(--color-primary);
}

/* Поточна сторінка — селектор атрибута */
.nav__link[aria-current="page"] {
  background-color: var(--color-primary);
  color: #fff;
}
```

Відкрийте по черзі всі сторінки: активний пункт меню має бути підсвічений коричневим. Ми не додавали класу `active` — використали атрибут, який і так потрібен для доступності.

:::tip[Чому `inline-block`, а не `inline`]
Рядкові елементи (`<a>`, `<span>`) ігнорують вертикальні `margin`, а вертикальний `padding` у них не впливає на висоту рядка — фон «налазить» на сусідні рядки. `inline-block` залишає елемент у рядку, але дозволяє задавати йому повну блокову модель.
:::

### Крок 6. Головний екран і кнопки

```css title="css/style.css (продовження)"
/* ============ 5. Hero ============ */
.hero {
  padding-block: 6rem;
  color: #fff;
  text-align: center;
  background-color: var(--color-text);   /* запасний колір, якщо фото не завантажиться */
  background-image:
    linear-gradient(rgb(30 20 14 / 0.6), rgb(30 20 14 / 0.6)),
    url("../images/hero.jpg");
  background-size: cover;
  background-position: center;
}

.hero__text {
  max-width: 36rem;
  margin-inline: auto;
  font-size: 1.25rem;
}
```

- Шлях `../images/hero.jpg` у CSS рахується **від CSS-файлу**, а не від HTML: з папки `css/` піднімаємося на рівень вище.
- У `background-image` можна перелічити кілька шарів через кому: перший — зверху. Напівпрозорий градієнт затемнює фото, і білий текст стає читабельним.
- `background-size: cover` — фото заповнює блок повністю, зайве обрізається.

Кнопки — це посилання, оформлені як кнопки. Спільні властивості — у базовому класі `.btn`, відмінності — у модифікаторах:

```css title="css/style.css (продовження)"
/* ============ 6. Кнопки ============ */
.btn {
  display: inline-block;
  margin: 0.25rem;
  padding: 0.75rem 1.5rem;
  border: 2px solid transparent;
  border-radius: 999px;
  font: inherit;
  font-weight: 700;
  text-decoration: none;
  cursor: pointer;
  transition: background-color 0.2s, color 0.2s;
}

.btn--primary {
  background-color: var(--color-accent);
  color: var(--color-text);
}

.btn--primary:hover {
  background-color: #f1d488;
}

.btn--outline {
  border-color: #fff;
  color: #fff;
}

.btn--outline:hover {
  background-color: #fff;
  color: var(--color-text);
}
```

`border: 2px solid transparent` у базовій кнопці — щоб кнопки обох типів мали однакову висоту: в `.btn--outline` ми лише фарбуємо вже наявну рамку.

### Крок 7. Секції, переваги й картки

```css title="css/style.css (продовження)"
/* ============ 7. Секції ============ */
.section {
  padding-block: 4rem;
}

.section--alt {
  background-color: #f3ebe1;
}

.section__title {
  margin-bottom: 2rem;
  text-align: center;
}

/* Підкреслення під заголовком секції — псевдоелемент */
.section__title::after {
  content: "";
  display: block;
  width: 4rem;
  height: 4px;
  margin: 0.75rem auto 0;
  border-radius: 2px;
  background-color: var(--color-accent);
}

/* ============ 8. Переваги ============ */
.features {
  margin: 0;
  padding: 0;
  list-style: none;
}

.feature {
  margin-bottom: 1rem;
  padding: 1.5rem;
  border-left: 4px solid var(--color-primary);
  background-color: var(--color-surface);
  border-radius: 0 var(--radius) var(--radius) 0;
}
```

Псевдоелемент `::after` з `content: ""` — порожній «віртуальний» елемент, якому ми задали розміри і фон. Без властивості `content` псевдоелемент не з'явиться взагалі.

Картки:

```css title="css/style.css (продовження)"
/* ============ 9. Картки ============ */
.card {
  max-width: 22rem;
  margin: 0 auto 1.5rem;
  overflow: hidden;              /* обрізає кути фото під border-radius */
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.card__img {
  display: block;                /* прибирає зазор під картинкою */
  width: 100%;
}

.card__body {
  padding: 1rem 1.25rem 1.25rem;
}

.card__price {
  margin-bottom: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-primary);
}
```

Поки що картки стоять одна під одною по центру. На практичній 8 ми розставимо їх у сітку.

### Крок 8. Таблиці меню

Відкрийте `menu.html`. Таблиці з модуля 1 мають `<caption>`, `<thead>` і `<tbody>` — саме це й дозволяє оформити їх без жодного додаткового класу, крім `menu-table`.

```css title="css/style.css (продовження)"
/* ============ 10. Таблиця меню ============ */
.menu-table {
  width: 100%;
  margin-bottom: 3rem;
  border-collapse: collapse;     /* одна лінія між клітинками замість двох */
  background-color: var(--color-surface);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.menu-table caption {
  margin-bottom: 0.75rem;
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
  text-align: left;
}

.menu-table th,
.menu-table td {
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--color-border);
  text-align: left;
}

.menu-table thead th {
  background-color: var(--color-primary);
  color: #fff;
  font-weight: 600;
}

/* «Зебра»: кожен парний рядок тіла таблиці */
.menu-table tbody tr:nth-child(even) {
  background-color: #faf5ef;
}

/* Остання колонка — ціна: вирівнюємо праворуч */
.menu-table th:last-child,
.menu-table td:last-child {
  text-align: right;
  white-space: nowrap;           /* «85 грн» не переноситься */
  font-weight: 700;
}
```

Порівняйте специфічність: `.menu-table td` — (0, 1, 1), `.menu-table td:last-child` — (0, 2, 1). Тому вирівнювання праворуч перемагає загальне `text-align: left`, хоча обидва правила задають ту саму властивість.

### Крок 9. Форма бронювання

Відкрийте `contacts.html`. Якщо в модулі 1 ви обгортали кожну пару `label` + поле в `<p>` або `<div>`, додайте обгортці клас `form-field`:

```html title="contacts.html (фрагмент форми)"
<form class="booking-form" id="booking" action="#" method="post">
  <h2>Бронювання столика</h2>

  <div class="form-field">
    <label for="name">Ваше ім'я</label>
    <input type="text" id="name" name="name" autocomplete="name" required>
  </div>

  <!-- телефон, email, дата, час, кількість гостей (select), коментар (textarea), чекбокс згоди -->

  <button class="btn btn--primary" type="submit">Забронювати</button>
</form>
```

Стилі форми використовують селектори атрибутів і псевдокласи станів:

```css title="css/style.css (продовження)"
/* ============ 11. Форма ============ */
.booking-form {
  max-width: 36rem;
  padding: 2rem;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
}

.form-field {
  margin-bottom: 1.25rem;
}

.form-field label {
  display: block;
  margin-bottom: 0.35rem;
  font-weight: 600;
}

/* Зірочка біля обов'язкових полів: поле з required всередині обгортки */
.form-field:has([required]) label::after {
  content: " *";
  color: #b3261e;
}

input[type="text"],
input[type="tel"],
input[type="email"],
input[type="date"],
input[type="time"],
select,
textarea {
  width: 100%;
  padding: 0.65rem 0.85rem;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  background-color: #fff;
  font: inherit;                 /* поля форми не успадковують шрифт самі */
  color: inherit;
}

textarea {
  min-height: 7rem;
}

input:focus,
select:focus,
textarea:focus {
  border-color: var(--color-primary);
  outline: 3px solid rgb(139 90 43 / 0.25);
}

/* Помилка показується лише після того, як користувач щось ввів */
input:user-invalid {
  border-color: #b3261e;
  background-color: #fdf1f0;
}

input[type="checkbox"] {
  accent-color: var(--color-primary);   /* колір галочки */
  vertical-align: middle;
}
```

Що тут нового:

- `input[type="email"]` — селектор атрибута з точним значенням. Так ми стилізуємо текстові поля, але не чекбокс, хоча всі вони — `<input>`.
- `:has()` — «батьківський» селектор: `.form-field:has([required])` вибирає обгортку, **всередині якої** є обов'язкове поле. Підтримується всіма сучасними браузерами.
- `:user-invalid` — на відміну від `:invalid`, не підсвічує порожнє обов'язкове поле одразу при завантаженні, а лише після взаємодії користувача.
- `accent-color` — найпростіший спосіб перефарбувати чекбокси, радіокнопки і повзунки.

Перевірте: введіть у поле Email слово без `@` і перейдіть до наступного поля — рамка стане червоною.

### Крок 10. Футер

```css title="css/style.css (продовження)"
/* ============ 12. Футер ============ */
.site-footer {
  padding-block: 2.5rem;
  background-color: var(--color-text);
  color: #e8dccf;
  font-size: 0.95rem;
}

.site-footer a {
  color: var(--color-accent);
}

.site-footer__address {
  margin-bottom: 1rem;
  font-style: normal;            /* <address> за замовчуванням курсивний */
}

/* Іконки перед посиланнями за типом href */
.site-footer a[href^="tel:"]::before {
  content: "📞 ";
}

.site-footer a[href^="mailto:"]::before {
  content: "✉️ ";
}

.site-footer__copy {
  margin-bottom: 0;
  color: #b8a594;
  font-size: 0.85rem;
}
```

`[href^="tel:"]` означає «`href` **починається з** `tel:`». Є ще `[href$=".pdf"]` — закінчується на, і `[href*="zatyshok"]` — містить підрядок.

### Крок 11. Каскад і специфічність у DevTools

1. Відкрийте головну, натисніть `F12` і на вкладці **Elements** виділіть посилання «Меню» в навігації.
2. На панелі **Styles** праворуч видно всі правила, що застосовуються до елемента, — від найспецифічніших зверху. Закреслені властивості **програли** каскад. Знайдіть закреслене `color` з правила `a` — його перебило `.nav__link`.
3. Наведіть курсор на селектор `.nav__link` — DevTools покаже специфічність `(0,1,0)`. Нижче, у розділі **Inherited from body**, видно успадковані `font-family`, `line-height`, `color`.
4. Вкладка **Computed** показує підсумкові значення і схему блокової моделі: margin (помаранчевий), border (жовтий), padding (зелений), content (синій). Наведіть на ділянки схеми — на сторінці підсвітиться відповідна частина.
5. Зніміть прапорець біля `padding` у правилі `.nav__link` — посилання «стиснеться». Поверніть прапорець.

Тепер експеримент зі специфічністю. Тимчасово додайте в кінець `style.css`:

```css title="css/style.css (тимчасово)"
#main .card__title { color: green; }
.cards .card__title { color: red; }
.card__title { color: blue !important; }
```

Яким кольором стали назви страв? Синім — `!important` перемагає будь-яку специфічність. Приберіть третій рядок — назви стануть зеленими: `#main .card__title` (1, 1, 0) сильніше за `.cards .card__title` (0, 2, 0), хоча червоне правило стоїть нижче. Видаліть усі три рядки.

:::danger[Про !important]
`!important` перебивається лише іншим `!important`, тому у власному коді його майже не використовують. Якщо стиль «не застосовується», знайдіть у DevTools правило, яке його перекриває, і виправте специфічність або порядок.
:::

### Крок 12. Валідація

1. Відкрийте [jigsaw.w3.org/css-validator](https://jigsaw.w3.org/css-validator/), вкладка **By direct input**.
2. Вставте весь вміст `style.css` і натисніть **Check**.
3. Помилок (**Errors**) бути не повинно. Попередження (**Warnings**) про те, що валідатор не може перевірити значення CSS-змінних, нормальні.

Валідатор W3C оновлюється повільніше за браузери і може позначати нові можливості (`:has()`, `:user-invalid`) як помилки — це не помилка у вашому коді, підтримку перевірте на [caniuse.com](https://caniuse.com).

**Результат роботи:** усі п'ять сторінок підключають один файл `css/style.css`; сайт має єдину кавову палітру, фірмові шрифти, оформлену шапку з підсвіченим активним пунктом, головний екран з фоновим фото, кнопки, картки, «зебру» в таблицях меню, стилізовану форму з підсвіткою помилок і темний футер.

## Завдання для самостійного виконання

1. ★ Змініть значення `--color-primary` на `#2f6f5e` (зелений чай) і перегляньте всі сторінки. Скільки місць у CSS довелося змінити? Поверніть кавовий колір.
2. ★ Оформіть `about.html`: перший абзац тексту зробіть більшим (`font-size: 1.15rem`) за допомогою селектора сусіднього елемента `h1 + p`, а перший рядок абзацу виділіть через `::first-line`.
3. ★★ У таблицях меню є позиції, які позначено як новинки (додайте до таких `<tr>` атрибут `data-new`). Через селектор атрибута `[data-new]` і `::after` у першій клітинці виведіть мітку «новинка» на медовому фоні.
4. ★★★ Створіть клас-модифікатор `.btn--small` (менші відступи і шрифт) і кнопку `button.btn` у формі зробіть на всю ширину лише всередині `.booking-form`. Поясніть, яку специфічність має кожен ваш селектор.

## Контрольні питання

1. Які є способи підключити CSS до сторінки? Чому для багатосторінкового сайту обирають зовнішній файл?
2. Від чого рахується відносний шлях у `url()` всередині CSS-файлу?
3. Чим відрізняються селектори `.nav__list li` і `.nav__list > li`?
4. Як обчислюється специфічність? Порівняйте `#booking input` і `.booking-form input[type="email"]`.
5. Що робить `box-sizing: border-box` і чому його задають для всіх елементів?
6. Чим `:user-invalid` відрізняється від `:invalid`? Що вибирає `:has()`?
7. Чому не можна просто прибрати `outline` у посилань і кнопок?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–12 для всіх п'яти сторінок.
2. Виконайте самостійні завдання ★ і щонайменше одне ★★.
3. Підготуйте до наступної пари: перечитайте лекцію про позиціонування (`relative`, `absolute`, `fixed`, `sticky`) і подумайте, які елементи сайту «Затишок» могли б «плавати» над іншими.

## Що здати

- Архів папки `zatyshok/` або посилання на репозиторій з цією роботою.
- Скриншоти головної сторінки, сторінки меню і форми бронювання (з одним полем у стані помилки).
- Скриншот панелі **Styles** у DevTools із закресленою властивістю, яка програла каскад.
- Скриншот результату валідатора CSS.
- Відповіді на контрольні питання.
