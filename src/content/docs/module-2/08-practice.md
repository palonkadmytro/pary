---
title: "Створення макетів сторінок з використанням Flexbox та CSS Grid"
description: "Перебудовуємо макет сайту «Затишок» на сучасних інструментах: каркас сторінки з футером унизу на Grid, шапка і кнопки на Flexbox, сітки переваг і карток з auto-fit, меню з бічною навігацією, мозаїчна галерея, сторінка контактів на grid-template-areas і двоколонкова форма."
type: practice
pair: 8
topic: 25
---

## Мета роботи

- Зрозуміти, коли обирати Flexbox (одновимірне розташування), а коли Grid (двовимірне).
- Побудувати каркас сторінки з «притиснутим» до низу футером на CSS Grid.
- Замінити `inline-block` і ручне центрування у шапці, кнопках і бейджі на Flexbox.
- Створити адаптивні сітки карток через `repeat(auto-fit, minmax())` без жодного медіазапиту.
- Опанувати лінії, області (`grid-template-areas`) і розтягування елементів на кілька клітинок (`span`).
- Навчитися користуватися інспекторами Flexbox і Grid у DevTools.

## Що потрібно

| Програма | Призначення | Де взяти |
|---|---|---|
| **VS Code** + **Live Server** | Редактор і локальний сервер | [code.visualstudio.com](https://code.visualstudio.com) |
| Chrome, Edge або Firefox | Інспектори Flexbox і Grid у DevTools | — |
| **Проєкт «Затишок»** | Результат практичної 6 | Ваша папка `zatyshok/` |
| Довідники | Наочні шпаргалки | [CSS-Tricks: Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/), [CSS-Tricks: Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) |

:::tip[Тренажери]
Для розминки перед парою або вдома: [Flexbox Froggy](https://flexboxfroggy.com/#uk) (є українська мова) і [Grid Garden](https://cssgridgarden.com/#uk). Обидві гри проходяться за 20–30 хвилин.
:::

## Короткі теоретичні відомості

Детально властивості розібрано в лекції про Flexbox і Grid (див. PDF викладача). Головна відмінність:

| | **Flexbox** | **Grid** |
|---|---|---|
| Вимірність | Одна вісь: рядок **або** колонка | Дві осі: рядки **і** колонки одночасно |
| Від чого йде розмір | Від вмісту: елементи «домовляються» про місце | Від сітки: спочатку описуємо доріжки, потім розкладаємо елементи |
| Типові задачі | Шапка, меню, рядок кнопок, вирівнювання всередині картки | Каркас сторінки, галерея, сітка карток, форма в колонки |

Обидва інструменти вмикаються на **контейнері** (`display: flex` або `display: grid`) і впливають лише на його **прямих нащадків** — флекс- або грід-елементи. Спільні для обох властивості:

| Властивість | Що робить |
|---|---|
| `gap` | Проміжки між елементами (замість `margin` на кожному) |
| `justify-content` | Розподіл уздовж головної осі (у Grid — по горизонталі) |
| `align-items` | Вирівнювання по поперечній осі (у Grid — по вертикалі в клітинці) |
| `place-items` | Скорочення `align-items` + `justify-items` (Grid) |

Ключові властивості Grid, які знадобляться сьогодні:

```css
.example {
  display: grid;
  grid-template-columns: 13rem 1fr;               /* 2 колонки: фіксована і решта */
  grid-template-columns: repeat(3, 1fr);          /* 3 рівні колонки */
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr)); /* скільки влізе */
  grid-template-rows: auto 1fr auto;              /* рядки: за вмістом, решта, за вмістом */
  grid-template-areas: "info form" "map map";     /* іменовані області */
}

.item { grid-column: 1 / -1; }                    /* від першої до останньої лінії */
.item { grid-column: span 2; }                    /* займає 2 колонки */
```

Одиниця `fr` (fraction) — частка **вільного** простору: `1fr 2fr` ділить його у пропорції 1 : 2.

## Завдання різних рівнів складності

Спершу ознайомтеся з завданнями і оберіть рівень, на який претендуєте; хід роботи (нижче) — обов'язкова основа для всіх рівнів. Рівні **накопичувальні**: для оцінки рівня потрібно виконати й завдання всіх попередніх рівнів. На кожному рівні є завдання різних форм: тест, встановлення відповідності, аналіз фрагмента коду, пошук помилок, порівняння рішень і написання коду.

| Рівень | Що виконати | Бали |
|---|---|---|
| Початковий | Хід роботи частково (кроки 1–5) або тест 1.1 менше ніж на 4 бали | 1–3 |
| Середній | Хід роботи повністю + рівень 1: тест, відповідність, завдання з кодом | 4–6 |
| Достатній | Середній рівень + рівень 2: аналіз фрагмента, пошук помилок, одне завдання з кодом на вибір | 7–9 |
| Високий | Достатній рівень + рівень 3: порівняння рішень і одне творче завдання з поясненням на захисті | 10–12 |

### Рівень 1. Базовий (4–6 балів)

**1.1. Тест.** Оберіть одну правильну відповідь.

1. Яке значення `display` вмикає двовимірне розташування (рядки і колонки одночасно)?
   а) `flex`; б) `grid`; в) `inline-block`; г) `table-cell`.
2. На які елементи діють властивості контейнера з `display: flex`?
   а) лише на прямих нащадків; б) на всіх нащадків будь-якого рівня; в) лише на текстові вузли; г) на батьківський елемент.
3. Що означає одиниця `1fr`?
   а) 1 піксель; б) 1 % ширини вікна; в) одну частку вільного простору сітки; г) ширину одного символу.
4. Що робить `grid-column: 1 / -1`?
   а) ховає елемент; б) розміщує елемент лише в першій колонці; в) зсуває елемент на одну колонку ліворуч; г) розтягує елемент на всю ширину сітки.
5. Яка властивість задає проміжки між елементами і у Flexbox, і в Grid?
   а) `margin`; б) `padding`; в) `gap`; г) `spacing`.
6. Чим `auto-fit` відрізняється від `auto-fill` у `repeat()`?
   а) нічим; б) `auto-fit` стискає порожні доріжки, і елементи розтягуються на всю ширину; в) `auto-fit` працює лише у Flexbox; г) `auto-fill` не створює колонок.

**1.2. Встановіть відповідність** між властивістю і результатом. Відповідь запишіть у форматі «1 – А».

| Властивість | Результат |
|---|---|
| 1. `justify-content: space-between` | А. Вирівнювання елементів по поперечній осі по центру |
| 2. `align-items: center` | Б. Перенесення елементів на новий рядок, якщо не вміщаються |
| 3. `flex-wrap: wrap` | В. Розміщення елементів в іменованих областях сітки |
| 4. `grid-template-areas` | Г. Крайні елементи притиснуті до країв, решта місця — між ними |
| 5. `grid-column: span 2` | Д. Елемент займає дві колонки |

**1.3. Завдання з кодом.** На сторінці «Про нас» створіть блок «Наша команда» з 3–4 картками (фото, ім'я, посада). Розкладіть картки сіткою `repeat(auto-fit, minmax(14rem, 1fr))`, вміст карток вирівняйте по центру через Flexbox.

*Критерії:* без медіазапитів; відступи через `gap`; фото однакового розміру (`aspect-ratio: 1; object-fit: cover`).

### Рівень 2. Достатній (7–9 балів)

**2.1. Аналіз фрагмента.** Не запускаючи код, дайте відповіді на питання і поясніть розрахунок.

```css
.grid {
  display: grid;
  width: 800px;
  gap: 20px;
  grid-template-columns: 200px 1fr 2fr;
}
```

1. Якою буде ширина кожної з трьох колонок?
2. Куди потрапить четвертий дочірній елемент?
3. Як зміниться ширина колонок, якщо прибрати `gap`?

**2.2. Знайдіть і виправте помилки.** Розробник хотів отримати: логотип ліворуч і меню праворуч, обидва по центру по вертикалі; картки по три в рядку; футер, притиснутий до низу сторінки. Знайдіть чотири помилки, виправте їх і поясніть кожну одним реченням.

```css
.header {
  display: flex;
  justify-content: space-around;
  align-content: center;
}

.cards {
  display: flex;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

body {
  display: grid;
  grid-template-rows: auto auto auto;
  min-height: 100dvh;
}
```

**2.3. Завдання з кодом** (одне на вибір):

- **«Як нас знайти».** На головній — дві колонки 2 : 1 (текст і карта) однакової висоти, кнопка «Прокласти маршрут» притиснута до низу текстової колонки (`margin-top: auto`).
- **Години роботи на `<dl>`.** Замініть таблицю годин роботи списком визначень і розкладіть його сіткою `grid-template-columns: auto 1fr`; вихідні виділіть через атрибут `data-closed`.
- **«Страва дня».** Горизонтальна картка (фото ліворуч, текст праворуч), яка на ширині менше ~30rem стає вертикальною без `@media` (`flex-wrap: wrap` + `flex: 1 1 15rem`).

### Рівень 3. Високий (10–12 балів)

**3.1. Порівняння рішень.** Дві розробниці зверстали сітку карток по-різному. Порівняйте рішення за обсягом коду, поведінкою на різних ширинах екрана і виглядом неповного останнього рядка. Яке рішення ви оберете і чому? У якій ситуації краще підійде Flexbox? Відповідь — 5–7 речень.

```css
/* Рішення А */
.cards { display: flex; flex-wrap: wrap; gap: 1rem; }
.card  { width: calc(33.333% - 1rem); }
@media (max-width: 900px) { .card { width: calc(50% - 1rem); } }
@media (max-width: 600px) { .card { width: 100%; } }

/* Рішення Б */
.cards {
  display: grid;
  gap: 1rem;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
}
```

**3.2. Творче завдання** (одне на вибір; на захисті покажіть рішення в Grid-інспекторі DevTools):

- **«Головне фото тижня».** Перше фото галереї займає квадрат 2 × 2 у лівому верхньому куті, решта заповнюють простір довкола. Задайте розміщення номерами ліній (без `span`) і додайте варіант `.gallery--right` з великим фото праворуч.
- **Розклад подій.** Сторінка `events.html`: 7 колонок днів і рядки годин 10:00–22:00 з іменованими лініями (`[h10] … [h22]`); події займають кілька рядків (`grid-row: h18 / h21`); назви днів липкі (`position: sticky`); на вузькому екрані розклад прокручується горизонтально всередині контейнера.

## Хід роботи

### Крок 1. Підготовка

Відкрийте проєкт після практичної 6. Сьогодні ми переписуємо частину старих правил, тому працюватимемо так: **знаходимо в `style.css` наявне правило і змінюємо його**, а не дописуємо нове в кінець. Нові компоненти (бічна навігація меню, сторінка контактів) додаємо в новий розділ:

```css title="css/style.css (новий розділ)"
/* ============ 14. Макети сторінок ============ */
```

:::note
Медіазапитів сьогодні не буде — адаптивність ми системно зробимо на практичній 12. Але завдяки `auto-fit`, `flex-wrap` і `minmax()` більшість сіток уже підлаштовуватимуться під ширину вікна самі.
:::

### Крок 2. Каркас сторінки: футер завжди внизу

Відкрийте сторінку з малою кількістю вмісту (наприклад, `contacts.html`, якщо тимчасово закоментувати форму) і збільшіть вікно по висоті: під футером залишається порожнє місце. Виправимо це сіткою з трьох рядків на `<body>`:

```css title="css/style.css (розділ 2. Скидання — правило body)"
body {
  display: grid;
  grid-template-rows: auto 1fr auto;   /* шапка | основний вміст | футер */
  min-height: 100dvh;
  margin: 0;
  /* ...font-family, line-height, color, background-color без змін */
}
```

- `min-height: 100dvh` — щонайменше висота вікна. `dvh` (dynamic viewport height) враховує панелі мобільного браузера, які з'являються і зникають.
- Рядок `1fr` віддає `<main>` усе вільне місце, тож футер притискається до низу.
- Skip-link (`absolute`) і плаваюча кнопка (`fixed`) не займають клітинок сітки — абсолютно позиціоновані елементи з потоку випадають. Прямими учасниками сітки є лише `<header>`, `<main>` і `<footer>`.

Поверніть форму, якщо коментували її.

### Крок 3. Шапка на Flexbox

На практичній 4 логотип і меню стояли одне під одним, а пункти меню вишиковувались через `inline-block`. Перепишемо:

```css title="css/style.css (розділ 4. Шапка)"
.site-header__inner {
  display: flex;
  flex-wrap: wrap;                     /* якщо не влазить — меню переходить нижче */
  align-items: center;
  justify-content: space-between;      /* логотип ліворуч, меню праворуч */
  gap: 0.75rem 2rem;                   /* між рядками 0.75rem, між колонками 2rem */
}

.logo {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  color: var(--color-text);
  text-decoration: none;
}

.nav__list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem;
  margin: 0;
  padding: 0;
  list-style: none;
}
```

Тепер **видаліть** правила, які більше не потрібні:

- `.logo__img { vertical-align: middle; }` і `vertical-align` у `.logo__text` — Flexbox вирівнює сам через `align-items`;
- `.nav__list > li { display: inline-block; }` — пункти списку стали флекс-елементами.

Зменшуйте ширину вікна: спочатку зменшуються проміжки, потім меню переходить на новий рядок під логотип, а пункти меню переносяться один за одним. Ніде нічого не «вилазить».

:::tip[Чому gap, а не margin]
`gap` додає проміжок лише **між** елементами: немає зайвого відступу після останнього пункту і не треба писати `li:last-child { margin-right: 0 }`. Якщо пункти переносяться на новий рядок, вертикальний проміжок теж з'являється автоматично.
:::

### Крок 4. Головний екран: кнопки і бейдж

Кнопки в `.hero__actions` поки що відокремлені `margin: 0.25rem`. Зробимо рядок кнопок флекс-контейнером:

```css title="css/style.css (розділ 5. Hero)"
.hero__actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 0;
}
```

З правила `.btn` (розділ 6) **видаліть** `margin: 0.25rem` і замініть `display: inline-block` на:

```css title="css/style.css (розділ 6. Кнопки, фрагмент .btn)"
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;                         /* знадобиться для кнопок з іконкою */
  /* ...решта властивостей без змін */
}
```

Бейдж «з 2015 року» на практичній 6 ми центрували підбором `padding-top`. Найкоротший спосіб відцентрувати вміст і по горизонталі, і по вертикалі — Grid з `place-items`:

```css title="css/style.css (розділ 13, правило .hero__badge)"
.hero__badge {
  display: grid;
  place-items: center;
  padding: 0;                          /* замість padding-top: 1.6rem */
  /* ...position, top, right, width, height та інше без змін */
}
```

Змініть розмір шрифту бейджа в DevTools — текст залишається точно по центру кола.

### Крок 5. Сітка переваг

```css title="css/style.css (розділ 8. Переваги)"
.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1.5rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.feature {
  /* margin-bottom: 1rem — видаліть, проміжки тепер дає gap */
  padding: 1.5rem;
  border-left: 4px solid var(--color-primary);
  background-color: var(--color-surface);
  border-radius: 0 var(--radius) var(--radius) 0;
}
```

Розберімо `repeat(auto-fit, minmax(16rem, 1fr))`:

1. `minmax(16rem, 1fr)` — колонка не вужча за 16rem і не ширша за одну частку вільного місця;
2. `auto-fit` — браузер сам рахує, скільки колонок мінімальної ширини влізе в контейнер;
3. на широкому екрані — три колонки, на планшеті — дві, на телефоні — одна. Без жодного медіазапиту.

### Крок 6. Сітка карток і вирівнювання цін

```css title="css/style.css (розділ 9. Картки)"
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(17rem, 1fr));
  gap: 1.5rem;
}

.card {
  display: flex;
  flex-direction: column;              /* фото, тіло — у колонку */
  /* max-width: 22rem і margin: 0 auto 1.5rem — видаліть */
  overflow: hidden;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.card__body {
  display: flex;
  flex: 1;                             /* тіло забирає всю висоту, що лишилася */
  flex-direction: column;
  padding: 1rem 1.25rem 1.25rem;
}

.card__price {
  margin-top: auto;                    /* ціна притискається до низу картки */
  margin-bottom: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-primary);
}
```

Зробіть опис однієї страви довшим за інші (два-три речення). Без цих правил ціни в картках стояли б на різній висоті. Тепер:

- Grid робить усі картки в рядку **однакової висоти** (за замовчуванням `align-items: stretch`);
- `.card` — флекс-колонка, у якій `.card__body` з `flex: 1` займає весь залишок висоти;
- `margin-top: auto` у флекс-контейнері «з'їдає» вільне місце над ціною — ціни всіх карток на одній лінії.

:::note[auto-fill чи auto-fit]
Різниця помітна, коли елементів **менше**, ніж влазить колонок. `auto-fit` стискає порожні колонки до нуля, і наявні картки розтягуються на всю ширину. `auto-fill` залишає порожні колонки, і картки зберігають «нормальну» ширину. Для трьох карток на широкому екрані спробуйте обидва варіанти: з `auto-fit` картки стануть дуже широкими, тому тут обрано `auto-fill`.
:::

### Крок 7. Меню з бічною навігацією

На сторінці меню кілька таблиць (кава, чай, десерти). Додамо бічну навігацію по категоріях, яка залишається на місці під час прокручування. Змініть розмітку `menu.html`:

```html title="menu.html (main)"
<main id="main">
  <section class="section">
    <div class="container">
      <h1>Меню</h1>

      <div class="menu-layout">
        <nav class="menu-nav" aria-label="Категорії меню">
          <ul class="menu-nav__list">
            <li><a href="#coffee">☕ Кава</a></li>
            <li><a href="#tea">🍵 Чай</a></li>
            <li><a href="#desserts">🍰 Десерти</a></li>
          </ul>
        </nav>

        <div class="menu-layout__content">
          <table class="menu-table" id="coffee">...</table>
          <table class="menu-table" id="tea">...</table>
          <table class="menu-table" id="desserts">...</table>
        </div>
      </div>
    </div>
  </section>
</main>
```

```css title="css/style.css (розділ 14)"
.menu-layout {
  display: grid;
  grid-template-columns: 13rem 1fr;    /* бічна колонка і вміст */
  gap: 2rem;
  align-items: start;                  /* інакше навігація розтягнеться на всю висоту */
}

.menu-nav {
  position: sticky;
  top: 6rem;                           /* під липкою шапкою */
  padding: 1rem;
  background-color: var(--color-surface);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.menu-nav__list {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.menu-nav__list a {
  display: block;
  padding: 0.5rem 0.75rem;
  border-radius: 8px;
  color: var(--color-text);
  font-weight: 600;
  text-decoration: none;
}

.menu-nav__list a:hover {
  background-color: var(--color-bg);
}

.menu-layout__content {
  min-width: 0;                        /* дозволяє широкій таблиці стискатися */
}
```

Зверніть увагу на `align-items: start`. Грід-елементи за замовчуванням розтягуються на всю висоту рядка, а липкому елементу треба «їздити» всередині вищої клітинки. Без цього рядка `sticky` не спрацює (згадайте третю причину з практичної 6).

`min-width: 0` — важливий нюанс: грід- і флекс-елементи за замовчуванням не стискаються вужче за свій вміст. Без цього довга таблиця розпирала б колонку `1fr` і виходила за межі сторінки.

### Крок 8. Мозаїчна галерея

Додайте в `gallery.html` обгортці фігур клас `gallery` (якщо ще не додали), а двом-трьом фігурам — модифікатори розміру:

```html title="gallery.html (фрагмент)"
<div class="gallery">
  <figure class="gallery__item gallery__item--wide">...</figure>
  <figure class="gallery__item">...</figure>
  <figure class="gallery__item gallery__item--tall">...</figure>
  <figure class="gallery__item">...</figure>
  <figure class="gallery__item">...</figure>
  <figure class="gallery__item">...</figure>
</div>
```

```css title="css/style.css (розділ 13 — правила галереї)"
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(15rem, 1fr));
  grid-auto-rows: 14rem;               /* висота кожного рядка, що створюється автоматично */
  grid-auto-flow: dense;               /* заповнювати «дірки» меншими елементами */
  gap: 1rem;
}

.gallery__item {
  position: relative;
  margin: 0;                           /* замість max-width і margin: 0 auto 1.5rem */
  overflow: hidden;
  border-radius: var(--radius);
}

.gallery__item--wide {
  grid-column: span 2;
}

.gallery__item--tall {
  grid-row: span 2;
}

.gallery__link {
  display: block;
  height: 100%;
}

.gallery__item img {
  width: 100%;
  height: 100%;
  object-fit: cover;                   /* фото заповнює клітинку, зайве обрізається */
  transition: scale 0.4s;
}

.gallery__item:hover img {
  scale: 1.05;
}
```

- `grid-auto-rows` — ми не знаємо, скільки буде рядків, тому задаємо висоту для **неявних** рядків, які браузер створює сам.
- `span 2` — фігура займає дві доріжки. Широке фото — дві колонки, високе — два рядки.
- `grid-auto-flow: dense` — якщо широкий елемент не вліз у залишок рядка, браузер підставить у «дірку» наступний маленький. Візуальний порядок може відрізнятися від порядку в HTML — для галереї це прийнятно, для тексту чи форм — ні.
- `object-fit: cover` — аналог `background-size: cover` для `<img>`: пропорції зберігаються, фото обрізається по краях.
- `scale` — окрема властивість трансформації (без `transform:`), зручна для анімації.

Звузьте вікно до ширини, коли влазить лише одна колонка: широке фото з `span 2` створить зайву неявну колонку і вилізе за край. Це виправимо на практичній 12 медіазапитом; поки що просто запам'ятайте ефект.

### Крок 9. Сторінка контактів на grid-template-areas

Сторінка контактів складається з трьох блоків: інформація (адреса, години, телефон), форма бронювання і карта. Обгорніть їх у контейнер:

```html title="contacts.html (main)"
<main id="main">
  <section class="section">
    <div class="container">
      <h1>Контакти</h1>

      <div class="contacts">
        <div class="contacts__info">
          <h2>Як нас знайти</h2>
          <address>м. Київ, вул. Липова, 12 ...</address>
          <!-- таблиця або список з годинами роботи -->
        </div>

        <form class="booking-form" id="booking" action="#" method="post">...</form>

        <div class="contacts__map">
          <iframe src="..." title="Карта: кав'ярня «Затишок» на вул. Липовій, 12" loading="lazy"></iframe>
        </div>
      </div>
    </div>
  </section>
</main>
```

```css title="css/style.css (розділ 14)"
.contacts {
  display: grid;
  grid-template-columns: 1fr 1.4fr;
  grid-template-areas:
    "info form"
    "map  map";
  gap: 2rem;
}

.contacts__info { grid-area: info; }
.booking-form   { grid-area: form; }
.contacts__map  { grid-area: map; }

.contacts__map iframe {
  display: block;
  width: 100%;
  height: 22rem;
  border: 0;
  border-radius: var(--radius);
}
```

`grid-template-areas` — це «малюнок» макета: кожен рядок у лапках — рядок сітки, слова — назви областей. Однакові слова поруч утворюють область на кілька клітинок (`map map` — карта на всю ширину). Елементам лише вказуємо `grid-area` з назвою.

Головна перевага: щоб, наприклад, поставити форму ліворуч, достатньо змінити «малюнок» на `"form info"` — розмітку чіпати не потрібно. Спробуйте.

:::caution
Кількість слів у кожному рядку `grid-template-areas` має бути однаковою, а області — прямокутними. Шаблон `"info form" "map"` або Г-подібна область — помилка, і браузер проігнорує все оголошення.
:::

### Крок 10. Форма в дві колонки

Розкладемо поля форми: короткі (ім'я і телефон, дата і час) — по двоє в рядок, довгі (коментар, згода, кнопка) — на всю ширину. У розмітці додайте модифікатор `form-field--full` обгорткам коментаря і чекбокса.

```css title="css/style.css (розділ 11. Форма)"
.booking-form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(12rem, 1fr));
  gap: 1rem 1.25rem;
  align-content: start;
  /* max-width: 36rem — видаліть, ширину тепер задає сітка .contacts */
  padding: 2rem;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
}

.form-field {
  margin-bottom: 0;                    /* проміжки дає gap */
}

.booking-form h2,
.form-field--full,
.booking-form button {
  grid-column: 1 / -1;                 /* від першої до останньої лінії */
}

.booking-form button {
  justify-self: start;                 /* кнопка не розтягується на всю ширину */
}
```

`1 / -1` — від першої лінії сітки до останньої. Від'ємні номери рахуються з кінця, тому запис працює за будь-якої кількості колонок.

`justify-self` вирівнює **один** елемент у його клітинці по горизонталі; без нього кнопка розтяглася б на обидві колонки.

### Крок 11. Футер у колонки

```css title="css/style.css (розділ 12. Футер)"
.site-footer__inner {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr));
  gap: 1.5rem 2rem;
  align-items: start;
}

.site-footer__address,
.site-footer__hours {
  margin: 0;
}

.site-footer__copy {
  grid-column: 1 / -1;
  padding-top: 1rem;
  border-top: 1px solid rgb(255 255 255 / 0.15);
}
```

Адреса і години роботи стають у дві колонки, а копірайт — окремим рядком на всю ширину з лінією-роздільником.

### Крок 12. Інспектори Flexbox і Grid у DevTools

1. Відкрийте `gallery.html`, натисніть `F12`. На панелі **Elements** біля `<div class="gallery">` є бейдж **grid** — клацніть на нього. На сторінці з'явиться накладка з лініями сітки.
2. Відкрийте вкладку **Layout** (у Chrome вона поруч зі **Styles** / **Computed**). У розділі **Grid** увімкніть **Show line numbers** і **Show area names**, а потім відкрийте `contacts.html` — побачите назви `info`, `form`, `map` прямо на сторінці.
3. Біля `.site-header__inner` стоїть бейдж **flex**. Клацніть на іконку редактора Flexbox поруч із `display: flex` на панелі **Styles** — відкриється візуальна панель, де можна клацанням перемикати `justify-content` і `align-items`. Спробуйте `space-around` і `center`.
4. Виділіть `.card__price` і на вкладці **Computed** подивіться обчислене `margin-top` — це і є «з'їдений» вільний простір.

:::tip[Firefox]
У Firefox інспектор Grid вважається найзручнішим: вкладка **Layout** показує всі сітки сторінки списком, підсвічує кожну іншим кольором і вміє показувати розміри доріжок.
:::

### Крок 13. Перевірка і прибирання

1. Пройдіться по всіх сторінках і змінюйте ширину вікна від 1400 до 800 пікселів. Сітки переваг, карток, галереї та футера мають перебудовуватися самі.
2. Знайдіть у `style.css` і видаліть залишки старих підходів: `inline-block` у навігації, `vertical-align` у логотипі, `margin: 0 auto 1.5rem` у картках і фігурах, `max-width` форми.
3. Перевірте `style.css` у [валідаторі CSS](https://jigsaw.w3.org/css-validator/).

**Результат роботи:** макет усіх сторінок «Затишку» побудовано на Flexbox і Grid: футер завжди внизу, шапка і кнопки вирівнюються Flexbox, переваги, картки й футер — гнучкі сітки з `auto-fit`/`auto-fill`, меню має липку бічну навігацію, галерея — мозаїку з широкими і високими фото, контакти — макет з іменованими областями і двоколонкову форму.

| Компонент | Інструмент | Ключові властивості |
|---|---|---|
| `body` | Grid | `grid-template-rows: auto 1fr auto` |
| Шапка, меню, кнопки | Flexbox | `justify-content`, `flex-wrap`, `gap` |
| Бейдж | Grid | `place-items: center` |
| Переваги, картки, футер | Grid | `repeat(auto-fit / auto-fill, minmax())` |
| Тіло картки | Flexbox | `flex: 1`, `margin-top: auto` |
| Меню | Grid + sticky | `13rem 1fr`, `align-items: start` |
| Галерея | Grid | `grid-auto-rows`, `span`, `dense`, `object-fit` |
| Контакти | Grid | `grid-template-areas` |
| Форма | Grid | `grid-column: 1 / -1`, `justify-self` |

## Контрольні питання

1. У чому головна різниця між Flexbox і Grid? Наведіть по два приклади задач для кожного.
2. На які елементи впливають властивості `display: flex` і `display: grid`?
3. Як працює `repeat(auto-fit, minmax(16rem, 1fr))`? Чим відрізняються `auto-fit` і `auto-fill`?
4. Що таке `fr`? Як розподілиться ширина при `grid-template-columns: 200px 1fr 2fr` у контейнері шириною 800px?
5. Як притиснути футер до низу сторінки за допомогою Grid?
6. Чому ціна в картці опиняється внизу завдяки `margin-top: auto`?
7. Навіщо `align-items: start` для сітки з липкою бічною навігацією і `min-width: 0` для колонки з таблицею?
8. Які правила треба дотримуватися в `grid-template-areas`?
9. Що означає `grid-column: 1 / -1`? Чим відрізняється `grid-column: span 2`?
10. Які проблеми може спричинити `grid-auto-flow: dense`?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–13 для всіх сторінок.
2. Доведіть до кінця завдання обраного рівня складності (щонайменше рівень 1; для оцінки 7+ — і рівня 2).
3. Пройдіть [Flexbox Froggy](https://flexboxfroggy.com/#uk) і [Grid Garden](https://cssgridgarden.com/#uk) до кінця, зробіть скриншоти фінальних рівнів.
4. Відкрийте сайт «Затишок» у DevTools у режимі пристрою iPhone (іконка телефона на панелі DevTools) і випишіть щонайменше п'ять проблем, які ви бачите на вузькому екрані. Цей список знадобиться на практичній 12.

## Що здати

- Обраний рівень складності і номери виконаних завдань (на початку звіту).
- Архів папки `zatyshok/` або посилання на репозиторій з цією роботою.
- Скриншоти: головна з сіткою карток; галерея з увімкненим Grid-інспектором і номерами ліній; контакти з назвами областей.
- Список проблем мобільної версії (домашнє завдання 4).
- Відповіді на контрольні питання.
