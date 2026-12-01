---
title: "Практика з псевдокласами та псевдоелементами"
description: "Розширюємо набір селекторів на сайті «Затишок»: :is(), :where() і :not() та їхня специфічність, структурні формули :nth-child() у галереї, «кількісні» запити на :has(), підсвічування розділу меню через :target, стани полів форми і кнопки-«чіпи» на :checked, лічильники CSS, ::marker, буквиця ::first-letter, лапки в цитатах, ::selection і позначка зовнішніх посилань."
type: practice
pair: 18
topic: 32
---

## Мета роботи

- Розрізняти псевдокласи (стан або положення елемента) і псевдоелементи (віртуальна частина елемента).
- Використовувати логічні псевдокласи `:is()`, `:where()`, `:not()`, `:has()` і розуміти, як вони впливають на специфічність.
- Застосовувати структурні псевдокласи з формулами `an + b` замість службових класів.
- Стилізувати стани посилань і полів форми: `:target`, `:checked`, `:disabled`, `:placeholder-shown`, `:user-invalid`.
- Створювати вміст засобами CSS: лічильники (`counter()`), лапки (`open-quote`), альтернативний текст у `content`.
- Оформлювати частини тексту і списків: `::first-letter`, `::first-line`, `::marker`, `::placeholder`, `::selection`.

## Що потрібно

| Програма | Призначення | Де взяти |
|---|---|---|
| **Node.js LTS** + Sass | Компіляція стилів (`npm run dev`) | Уже в проєкті |
| **VS Code** + **Live Server** | Редактор і локальний сервер | [code.visualstudio.com](https://code.visualstudio.com) |
| Chrome або Edge | Примусові стани `:hov`, підказка специфічності в DevTools | — |
| **Проєкт «Затишок»** | Результат практичної 17 | Ваша папка `zatyshok/` |
| Довідник | Повний перелік псевдокласів і псевдоелементів | [MDN: Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes), [MDN: Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements) |

## Короткі теоретичні відомості

Детально тему розглянуто в лекції про псевдокласи та псевдоелементи (див. PDF викладача).

**Псевдоклас** (pseudo-class, одна двокрапка) вибирає елемент, який **уже є** в документі, за станом чи положенням: `:hover`, `:checked`, `:nth-child(2)`. **Псевдоелемент** (pseudo-element, дві двокрапки) вибирає **частину** елемента або створює віртуальний елемент, якого немає в HTML: `::before`, `::first-letter`, `::marker`.

На попередніх практичних ми вже використали `:hover`, `:focus-visible`, `:focus-within`, `:nth-child(even)`, `:user-invalid`, `:checked` у мобільному меню, `:has()` та `::before` / `::after`. Сьогодні — решта корисного набору.

| Група | Приклади | Що вибирають |
|---|---|---|
| Логічні | `:is()`, `:where()`, `:not()`, `:has()` | Елементи за списком або умовою |
| Структурні | `:first-child`, `:last-child`, `:nth-child(3n+1)`, `:nth-of-type()`, `:only-child`, `:empty` | За положенням серед сусідів |
| Посилань і навігації | `:link`, `:visited`, `:target`, `:any-link` | За станом посилання і якорем в URL |
| Форм | `:checked`, `:disabled`, `:required`, `:placeholder-shown`, `:user-valid`, `:user-invalid` | За станом поля |
| Псевдоелементи | `::before`, `::after`, `::marker`, `::first-letter`, `::first-line`, `::placeholder`, `::selection` | Частини елемента |

**Специфічність** логічних псевдокласів рахується по-особливому:

| Селектор | Специфічність | Чому |
|---|---|---|
| `:is(h2, .title)` | (0, 1, 0) | Береться **найбільша** специфічність зі списку |
| `:where(h2, .title)` | (0, 0, 0) | Завжди нуль — легко перебити |
| `.nav__link:not(.is-active)` | (0, 2, 0) | Рахується аргумент `:not()` |
| `.card:has(.card__label)` | (0, 2, 0) | Рахується аргумент `:has()` |

**Формула `an + b`** у `:nth-child()`: браузер підставляє `n = 0, 1, 2, …` і вибирає елементи з отриманими номерами. `3n + 1` → 1, 4, 7, 10…; `-n + 3` → 3, 2, 1 (перші три); `n + 4` → усі, починаючи з четвертого.

## Хід роботи

### Крок 1. Підготовка

Відкрийте проєкт після практичної 17 і запустіть `npm run dev` та Live Server. Створіть нові партіали:

```text
scss/components/_chips.scss    # кнопки-«чіпи» у формі
scss/components/_steps.scss    # нумеровані кроки з лічильником
scss/components/_review.scss   # відгуки гостей з лапками
```

Підключіть їх у `main.scss` у групі `components` (`@use "components/chips";` тощо). Нові правила, що стосуються всього сайту, додаватимемо в `base/_reset.scss` і `base/_typography.scss`.

### Крок 2. :where() у скиданні стилів

Відкрийте партіали і знайдіть повтори: `.nav__list`, `.features`, `.menu-nav__list`, `.site-footer` — у кожному списку з класом ми окремо пишемо `margin: 0; padding: 0; list-style: none;`. Винесемо це в одне базове правило:

```scss title="scss/base/_reset.scss (додати)"
// Списки, яким автор дав клас, — це компоненти, а не текст:
// прибираємо маркери і відступи. :where() дає нульову специфічність.
:where(ul[class], ol[class]) {
  margin: 0;
  padding: 0;
  list-style: none;
}
```

Тепер видаліть ці три рядки з `.nav__list`, `.features`, `.menu-nav__list` та інших компонентів. Компіляція — і сайт виглядає так само.

Чому `:where()`, а не просто `ul[class]`? Специфічність `ul[class]` — (0, 1, 1), і вона **перебила б** будь-який клас компонента: якщо в якомусь списку маркери потрібні (крок 9), правило `.principles { list-style: … }` з (0, 1, 0) програло б. `:where()` має специфічність (0, 0, 0) — базове правило поступиться будь-якому класу.

:::note[Списки без маркерів і екранні читачі]
VoiceOver у Safari може перестати оголошувати «список, 5 елементів» для списку з `list-style: none`. Для навігації це не критично, бо є орієнтир `<nav>`. Якщо кількість пунктів важлива для користувача, додайте списку `role="list"` — це повертає семантику явно.
:::

### Крок 3. :is() і :not()

Додайте в типографіку два правила:

```scss title="scss/base/_typography.scss (додати)"
// Заголовки секцій і карток — рівномірне перенесення рядків
:is(h1, h2, h3, .event__title) {
  text-wrap: balance;
}

// Довгі абзаци — без «висячого» останнього слова
p {
  text-wrap: pretty;
}
```

`:is()` скорочує список: замість `h1, h2, h3, .event__title { … }`. Але різниця не лише у записі: якщо один селектор у звичайному списку через кому недійсний, браузер **відкидає все правило**, а `:is()` — лише недійсну частину («поблажливий» розбір, forgiving selector list).

- `text-wrap: balance` вирівнює довжину рядків у заголовку: замість «довгий рядок + одне слово» — два рядки однакової довжини.
- `text-wrap: pretty` для абзаців уникає одного короткого слова в останньому рядку. Браузери, які це не підтримують, просто проігнорують властивість.

Тепер `:not()` у навігації. Зараз при наведенні на **активний** пункт меню (`aria-current="page"`) його фон змінюється на світлий — і білий текст стає невидимим. Виправимо в `layout/_header.scss`:

```scss title="scss/layout/_header.scss (у .nav__link)"
&__link {
  // ...

  &:not([aria-current="page"]):hover {
    background-color: var(--color-bg);
    color: var(--color-primary);
  }

  &[aria-current="page"] {
    background-color: var(--color-primary);
    color: #fff;
  }
}
```

Замініть старе `&:hover` на `&:not([aria-current="page"]):hover`. Тепер hover діє лише на неактивні пункти.

### Крок 4. Структурні формули: галерея без модифікаторів

На практичній 8 ми вручну додавали фігурам галереї класи `gallery__item--wide` і `--tall`. Коли фото додаються або видаляються, ці класи доводиться переставляти. Зробимо ритм мозаїки формулою — візерунок повторюється кожні 6 фото:

```scss title="scss/pages/_gallery.scss (у .gallery__item)"
&__item {
  // ...

  // Перше фото кожної шістки — широке, четверте — високе
  &:nth-child(6n + 1) { grid-column: span 2; }
  &:nth-child(6n + 4) { grid-row: span 2; }
}
```

| `n` | `6n + 1` (широке) | `6n + 4` (високе) |
|---|---|---|
| 0 | 1 | 4 |
| 1 | 7 | 10 |
| 2 | 13 | 16 |

Видаліть модифікатори `--wide` і `--tall` з HTML і з SCSS. Додайте в `gallery.html` ще 4–6 фото (можна тимчасово дублювати наявні) і подивіться: ритм зберігається сам.

:::tip[Перевірка формул]
Сервіс [CSS3 :nth Tester](https://css-tricks.com/examples/nth-child-tester/) або просто DevTools: у вкладці **Elements** натисніть `Ctrl+F` і введіть селектор `.gallery__item:nth-child(6n + 4)` — DevTools знайде і підсвітить усі збіги.
:::

Ще дві структурні формули стануть у пригоді в таблицях меню. Ціна — останній стовпчик, і цифри в ньому мають бути вирівняні:

```scss title="scss/components/_menu-table.scss (додати)"
.menu-table {
  // ...

  :is(th, td):last-child {
    text-align: end;
    font-variant-numeric: tabular-nums;   // цифри однакової ширини
    white-space: nowrap;
  }

  // Порожня клітинка опису — показуємо тире
  td:empty::before {
    content: "—";
    color: var(--color-muted);
  }
}
```

`:empty` вибирає елемент без жодного вмісту (навіть пробіл чи перенесення рядка — уже вміст, тож пишіть `<td></td>` без пробілів усередині).

:::note[Фільтр у :nth-child]
Сучасний синтаксис `:nth-child(an + b of S)` рахує лише елементи, що відповідають селектору `S`. Наприклад, `tr:nth-child(even of :not([hidden]))` робить «зебру» лише серед видимих рядків: якщо частину рядків сховати, смуги не зіб'ються. Підтримується всіма сучасними браузерами.
:::

### Крок 5. «Кількісний» запит на :has()

На головній три переваги стоять у три колонки. Додайте четверту («Безкоштовний Wi-Fi») — і на широкому екрані вийде 3 + 1: одна перевага самотньо стоїть у другому рядку.

`:has()` дозволяє стилізувати контейнер **залежно від кількості дітей**:

```scss title="scss/pages/_home.scss (у .features)"
.features {
  // ...правила сітки з практичних 8 і 12

  // Рівно 4 елементи: четвертий є і він же останній → 2 × 2
  &:has(> :nth-child(4):last-child) {
    @include mq(md) {
      grid-template-columns: repeat(2, 1fr);
    }
  }
}
```

Прочитайте селектор зліва направо: «список переваг, який **містить** прямого нащадка, що є четвертим і водночас останнім». Тобто дітей рівно чотири. Варіанти:

| Селектор | Умова |
|---|---|
| `:has(> :nth-child(4):last-child)` | рівно 4 |
| `:has(> :nth-child(5))` | 5 і більше |
| `:not(:has(> :nth-child(3)))` | менше трьох |

Видаліть і поверніть четверту перевагу — макет змінюється без жодного класу в HTML.

### Крок 6. :target на сторінці меню

Коли користувач клацає «Чай» у бічній навігації меню, адреса стає `menu.html#tea`, і елемент з `id="tea"` отримує псевдоклас **`:target`**. Підсвітимо обрану таблицю і відповідний пункт навігації:

```scss title="scss/pages/_menu.scss (додати в кінець)"
$menu-sections: coffee, tea, desserts;

.menu-table:target {
  outline: 3px solid var(--color-accent);
  outline-offset: 6px;
  border-radius: 4px;

  caption {
    color: var(--color-primary);
  }
}

// Активний пункт навігації: «меню, у якому таблиця X є ціллю» → посилання на X
@each $id in $menu-sections {
  .menu-layout:has(##{$id}:target) .menu-nav a[href="##{$id}"] {
    background-color: var(--color-primary);
    color: #fff;
  }
}
```

- `##{$id}` — перший `#` належить селектору ідентифікатора, а `#{$id}` — інтерполяція Sass. Після компіляції: `.menu-layout:has(#coffee:target) .menu-nav a[href="#coffee"]`.
- Без `:has()` таке правило неможливе: посилання стоїть у навігації, а `:target` — у таблиці в іншій частині сторінки.

Перевірте: клацайте категорії — підсвічуються і таблиця, і пункт меню. Натисніть «Назад» у браузері — підсвітка повертається до попередньої категорії, бо змінюється якір в адресі.

Таблиця не ховається під липкою шапкою, бо на практичній 15 ми задали `html { scroll-padding-top: … }`. Якщо таблиця все ж «залазить» під шапку, збільште це значення.

### Крок 7. Стани полів форми

Додамо в форму бронювання повідомлення про помилки. Під полем телефону:

```html title="contacts.html (поле телефону)"
<div class="form-field">
  <label for="phone">Телефон</label>
  <input type="tel" id="phone" name="phone" autocomplete="tel" required
         pattern="\+?[0-9\s\-\(\)]{10,}" placeholder="+380 67 123 45 67"
         aria-describedby="phone-error">
  <p class="form-field__error" id="phone-error">Вкажіть номер, наприклад +380 67 123 45 67</p>
</div>
```

Так само додайте повідомлення для імені та email. Стилі:

```scss title="scss/components/_form.scss (додати)"
.form-field {
  // ...

  &__error {
    display: none;
    margin: 0.35rem 0 0;
    color: var(--color-danger, #b3261e);
    font-size: 0.85rem;
  }

  // Поле вже чіпали і воно невалідне → показуємо повідомлення
  &:has(:user-invalid) &__error {
    display: block;
  }

  &:has(:user-valid) input {
    border-color: var(--color-success);
  }
}

::placeholder {
  color: var(--color-muted);
  opacity: 1;                      // Firefox робить підказку напівпрозорою
}

// Порожній коментар — пунктирна рамка, як «місце для тексту»
textarea:placeholder-shown {
  border-style: dashed;
}
```

- `&:has(:user-invalid) &__error` Sass розгорне в `.form-field:has(:user-invalid) .form-field__error`.
- `:user-invalid` і `:user-valid` спрацьовують лише **після взаємодії** з полем (користувач щось ввів і перейшов далі або спробував надіслати форму). `:invalid` спрацював би одразу при завантаженні, і порожня форма «кричала» б червоним.
- `var(--color-danger, #b3261e)` — друге значення є запасним, якщо змінну не визначено (вона з'являється, якщо ви виконали самостійне завдання практичної 15).
- `:placeholder-shown` — поле показує підказку, тобто воно порожнє.

Перевірте: введіть у телефон «123», натисніть `Tab` — з'явиться повідомлення. Виправте номер — повідомлення зникне, рамка стане зеленою.

### Крок 8. Чіпи на :checked і :disabled

Додамо вибір зони в залі. Радіокнопки працюють як звичайні, але виглядають як «чіпи»:

```html title="contacts.html (у формі, після кількості гостей)"
<fieldset class="chips">
  <legend class="chips__legend">Де бажаєте сісти?</legend>
  <label class="chip"><input type="radio" name="zone" value="hall" checked> Зал</label>
  <label class="chip"><input type="radio" name="zone" value="window"> Біля вікна</label>
  <label class="chip"><input type="radio" name="zone" value="quiet"> Тиха зала</label>
  <label class="chip"><input type="radio" name="zone" value="terrace" disabled> Тераса (з травня)</label>
</fieldset>
```

```scss title="scss/components/_chips.scss"
@use "../abstracts" as *;

.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  grid-column: 1 / -1;             // у двоколонковій формі — на всю ширину
  margin: 0 0 1.25rem;
  padding: 0;
  border: 0;

  &__legend {
    margin-bottom: 0.5rem;
    padding: 0;
    font-weight: 600;
  }
}

.chip {
  display: inline-flex;
  align-items: center;
  padding: 0.5rem 1rem;
  border: 2px solid var(--color-border);
  border-radius: 999px;
  background-color: var(--color-surface);
  cursor: pointer;

  // Сама радіокнопка — прихована візуально, але працює з клавіатури
  input {
    @include visually-hidden;
  }

  &:hover:not(:has(:disabled)) {
    border-color: var(--color-primary);
  }

  &:has(:checked) {
    border-color: var(--color-primary);
    background-color: var(--color-primary);
    color: #fff;
  }

  &:has(:focus-visible) {
    @include focus-ring;
  }

  &:has(:disabled) {
    opacity: 0.5;
    cursor: not-allowed;
    text-decoration: line-through;
  }
}

// Чекбокс згоди і решта рідних перемикачів — у кольорах кав'ярні
input:is([type="checkbox"], [type="radio"]) {
  accent-color: var(--color-primary);
}
```

Перевірте з клавіатури: `Tab` переводить фокус на групу, стрілки вліво-вправо перемикають варіанти (так працюють усі радіокнопки), «Тераса» пропускається, бо вона `disabled`. Обраний чіп заповнений кольором, сфокусований — з рамкою фокуса.

:::caution[Не ховайте поле через display: none]
Якщо сховати `input` через `display: none`, він випаде з порядку фокуса, і обрати зону з клавіатури стане неможливо. Тому — міксин `visually-hidden`, як для чекбокса мобільного меню.
:::

`accent-color` — найпростіший спосіб стилізувати рідні чекбокси, радіокнопки і повзунки: браузер сам підбирає контрастний колір позначки.

### Крок 9. Лічильники CSS і ::marker

На сторінці контактів над формою додамо три кроки «Як забронювати»:

```html title="contacts.html (перед формою)"
<ol class="steps" role="list">
  <li class="steps__item">
    <h3 class="steps__title">Оберіть дату і час</h3>
    <p>Ми працюємо щодня з 8:00 до 22:00.</p>
  </li>
  <li class="steps__item">
    <h3 class="steps__title">Залиште контакти</h3>
    <p>Телефон потрібен, щоб підтвердити бронь.</p>
  </li>
  <li class="steps__item">
    <h3 class="steps__title">Чекайте дзвінка</h3>
    <p>Адміністратор зателефонує протягом 15 хвилин.</p>
  </li>
</ol>
```

```scss title="scss/components/_steps.scss"
.steps {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr));
  gap: 1.5rem;
  margin-bottom: 2.5rem;
  counter-reset: step;             // створюємо лічильник зі значенням 0

  &__item {
    position: relative;
    padding-left: 3.5rem;
    counter-increment: step;       // кожен пункт додає 1

    &::before {
      content: counter(step);      // виводимо поточне значення
      position: absolute;
      top: 0;
      left: 0;
      display: grid;
      place-items: center;
      width: 2.5rem;
      aspect-ratio: 1;
      border-radius: 50%;
      background-color: var(--color-accent);
      font-family: var(--font-heading);
      font-size: 1.25rem;
      font-weight: 700;
    }
  }

  &__title {
    margin: 0.35rem 0 0.25rem;
    font-size: 1.1rem;
  }
}
```

- `counter-reset` створює лічильник, `counter-increment` збільшує його, `counter()` виводить у `content`. Спробуйте `counter(step, upper-roman)` — отримаєте I, II, III.
- Чому не рідні номери `<ol>`? Маркер списку (`::marker`) дозволяє змінити лише колір, шрифт і вміст, але не фон, рамку чи розміри «кружечка». Лічильник у `::before` дає повний контроль.

Для простих списків маркер можна змінити без лічильника. На сторінці «Про нас» додайте список принципів:

```html title="about.html (у секції «Наша історія»)"
<ul class="principles">
  <li>Зерно обсмажуємо самі, не довше ніж за тиждень до продажу.</li>
  <li>Десерти печемо щоранку без консервантів.</li>
  <li>Пояснюємо, чим відрізняються сорти, — без снобізму.</li>
</ul>
```

```scss title="scss/pages/_about.scss (додати)"
.principles {
  padding-left: 1.75rem;
  list-style-type: "☕ ";           // рядок замість крапки

  li {
    padding-left: 0.25rem;
    margin-bottom: 0.5rem;
  }

  li::marker {
    color: var(--color-primary);
    font-size: 1.1em;
  }
}
```

Нагадування: базове правило з кроку 2 прибрало маркери всіх списків з класом, але `.principles` з більшою специфічністю повертає їх.

### Крок 10. Буквиця: ::first-letter і ::first-line

Першому абзацу історії кав'ярні додамо буквицю, як у журналі:

```scss title="scss/pages/_about.scss (у .about)"
.about {
  // ...display: flow-root з практичної 6

  > p:first-of-type {
    &::first-letter {
      float: left;
      margin: 0.1em 0.12em 0 0;
      color: var(--color-primary);
      font-family: var(--font-heading);
      font-size: 3.6em;
      font-weight: 700;
      line-height: 0.8;
    }

    &::first-line {
      font-variant-caps: small-caps;
      letter-spacing: 0.03em;
    }
  }
}

// Якщо браузер вміє — сучасна буквиця точно на 3 рядки
@supports (initial-letter: 3) {
  .about > p:first-of-type::first-letter {
    float: none;
    margin: 0 0.4rem 0 0;
    font-size: inherit;
    line-height: inherit;
    initial-letter: 3;
  }
}
```

- `p:first-of-type` — перший `<p>` серед сусідів (перед ним стоять `<h2>` і `<img>`, тому `:first-child` не підійшов би).
- `::first-letter` — перша літера, `::first-line` — перший **видимий** рядок. Змінюйте ширину вікна — капітелі (small caps) завжди займають рівно один рядок, хоч слова в ньому різні.
- Властивість `initial-letter` вирівнює буквицю точно по рядках тексту. Вона підтримується не всіма браузерами, тому підключена через `@supports` як **прогресивне покращення**: старий спосіб з `float` залишається запасним.

### Крок 11. Лапки, альтернативний текст і виділення

Додайте на сторінку «Про нас» блок відгуків:

```html title="about.html (нова секція)"
<section class="section" aria-labelledby="reviews-title">
  <div class="container">
    <h2 class="section__title" id="reviews-title">Що кажуть гості</h2>
    <div class="reviews">
      <figure class="review">
        <blockquote class="review__text">
          <p>Найкращий флет-вайт у місті, а чізкейк — як у бабусі.</p>
        </blockquote>
        <figcaption class="review__author">Ірина, приходить щоранку</figcaption>
      </figure>
      <!-- ще 2 відгуки -->
    </div>
  </div>
</section>
```

```scss title="scss/components/_review.scss"
@use "../abstracts" as *;

.reviews {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1.5rem;
}

.review {
  margin: 0;
  padding: 1.5rem;
  border-radius: $radius;
  background-color: var(--color-surface);
  box-shadow: $shadow;
  quotes: "«" "»" "„" "“";          // зовнішні і вкладені лапки (українська традиція)

  &__text {
    margin: 0 0 1rem;
    font-style: italic;

    p::before { content: open-quote; }
    p::after  { content: close-quote; }
  }

  &__author {
    color: var(--color-muted);
    font-size: 0.9rem;

    &::before { content: "— "; }
  }
}
```

`open-quote` і `close-quote` беруть символи з властивості `quotes`; для цитати всередині цитати автоматично використовується друга пара (`„…“`). Лапки, як і тире, — оформлення, тому їх правильно додавати стилями: текст у HTML залишається «чистим».

Тепер позначимо посилання, що відкриваються в новій вкладці (у футері — Instagram і карта Google з `target="_blank"`):

```scss title="scss/base/_typography.scss (додати)"
a[target="_blank"]::after {
  content: " ↗" / " (відкривається в новій вкладці)";
  font-size: 0.8em;
}

::selection {
  background-color: var(--color-accent);
  color: var(--color-text);
}
```

- Після скісної риски `/` у `content` — **альтернативний текст** для екранних читачів. Без нього читач оголосив би «стрілка вгору-праворуч», а так — «відкривається в новій вкладці».
- `::selection` — колір виділення тексту мишею. Виділіть абзац на будь-якій сторінці.
- Посилання з `target="_blank"` мають містити `rel="noopener"` — перевірте у футері (сучасні браузери додають цю поведінку автоматично, але явний атрибут не зашкодить).

### Крок 12. Псевдокласи і псевдоелементи в DevTools

1. Виділіть будь-який `.chip`. На панелі **Styles** натисніть **:hov** і поставте галочку **:hover** — DevTools «примусово» вмикає стан. Так зручно налаштовувати hover, не тримаючи мишу над елементом. Там само є `:focus-visible`, `:active`, `:target`.
2. Наведіть курсор на селектор `.chip:has(:checked)` у панелі Styles — підказка покаже його **специфічність**, наприклад `(0,2,0)`.
3. На вкладці **Elements** розгорніть `.steps__item`: всередині видно вузол `::before`. Його можна виділити і змінювати стилі, як звичайний елемент. Так само `::marker` у пунктах `.principles`.
4. Відкрийте `menu.html#tea` і переконайтеся в панелі Styles, що для таблиці чаю активне правило `.menu-table:target`.

### Крок 13. Перевірка

| Що перевірити | Очікуваний результат |
|---|---|
| Скидання списків | Жоден компонент не має власних `list-style: none`, вигляд не змінився |
| Активний пункт меню | Наведення не «гасить» білий текст |
| Галерея | Без модифікаторів у HTML; ритм 6 фото повторюється |
| Переваги | 4 переваги — сітка 2 × 2 на планшеті й більше |
| Меню | Клік по категорії підсвічує таблицю і пункт навігації |
| Форма | Помилки з'являються після введення, а не одразу; чіпи працюють стрілками |
| Кроки, принципи, буквиця, відгуки | Номери, маркери-чашки, буквиця на 3 рядки, лапки «…» |
| Зовнішні посилання | Стрілка ↗ видна, екранний читач (або панель Accessibility у DevTools) показує альтернативний текст |
| Валідатор | `contacts.html` і `about.html` без помилок |

**Результат роботи:** сайт «Затишок» став «розумнішим» без жодного рядка JavaScript: базове скидання списків на `:where()`, мозаїка галереї за формулою `:nth-child()`, макет переваг залежно від їхньої кількості, підсвічування розділу меню через `:target` і `:has()`, повідомлення про помилки у формі на `:user-invalid`, чіпи вибору зони на `:checked` і `:disabled`, нумеровані кроки на лічильниках CSS, власні маркери, буквиця, українські лапки у відгуках і позначка зовнішніх посилань з альтернативним текстом.

## Завдання для самостійного виконання

1. ★ Зробіть «зебру» у списку подій афіші (практична 17) на мобільних: кожна парна подія — з іншим відтінком фону. Яку формулу ви використали?
2. ★ Задайте стиль для відвіданих посилань у тексті сторінок (`:visited`). Які властивості дозволено змінювати в `:visited` і чому браузери обмежують цей список?
3. ★★ Додайте лічильник до таблиць меню: перед назвою кожної страви в `tbody` виводиться номер позиції «1.», «2.», …, причому нумерація наскрізна для всіх таблиць сторінки (лічильник скидається один раз на `.menu-layout__content`).
4. ★★ Зробіть «прожектор» для карток головної: коли курсор над однією карткою, інші стають напівпрозорими. Підказка: `.cards:has(.card:hover) .card:not(:hover)`. Подумайте, як зробити те саме для фокуса з клавіатури.
5. ★★★ Реалізуйте фільтр меню без JavaScript: над таблицями — чіпи «Усе», «Без лактози», «Веганське» (радіокнопки). Рядкам таблиць додайте атрибути `data-tags="vegan lactose-free"`. Коли обрано фільтр, рядки, що йому не відповідають, ховаються (`[data-tags~="vegan"]`, `:has()`, `:not()`). Перевірте, що «зебра» не збивається (`:nth-child(even of …)`).

## Контрольні питання

1. Чим псевдоклас відрізняється від псевдоелемента? Чому в одних одна двокрапка, а в інших дві?
2. Яка специфічність у `:is(#hero, .card)`, `:where(#hero, .card)` і `.card:not(.card--new)`?
3. Навіщо в скиданні стилів використовують `:where()`?
4. Які елементи виберуть `:nth-child(3n + 2)`, `:nth-child(-n + 3)` і `:nth-last-child(2)`?
5. Чим `:first-child` відрізняється від `:first-of-type`? Наведіть приклад, де результат різний.
6. Як за допомогою `:has()` змінити стиль контейнера, якщо в ньому рівно чотири елементи?
7. Коли елемент отримує псевдоклас `:target`? Як підсвітити посилання, що веде на цей елемент?
8. Чим `:user-invalid` кращий за `:invalid` для повідомлень про помилки?
9. Як працюють лічильники CSS? Чим вони кращі за рідні номери `<ol>` для оформлення кроків?
10. Що означає `/` у значенні `content` і навіщо це потрібно?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–13.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Складіть для себе шпаргалку з 15 псевдокласів і 7 псевдоелементів: селектор, що вибирає, приклад із сайту «Затишок».
4. Зробіть коміт `P18: pseudo-classes and pseudo-elements`.
5. Повторіть з лекції про анімації (див. PDF викладача) функції `transform`, властивість `transition` і правило `@keyframes`.

## Що здати

- Посилання на репозиторій або архів `zatyshok/` без `node_modules/`.
- Скриншоти: сторінка меню після кліку по категорії (підсвічені таблиця і пункт навігації); форма з повідомленням про помилку і обраним чіпом; сторінка «Про нас» з буквицею, маркерами і відгуками.
- Скриншот DevTools з підказкою специфічності для одного з селекторів `:has()` або `:where()`.
- Відповіді на контрольні питання.
