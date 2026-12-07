---
title: "Кастомні пайпи та директиви в Angular"
description: "Студент створює власні standalone-пайпи (truncate, uaPlural, timeAgo) та атрибутні директиви (appHighlight, appAutofocus, appTooltip) і застосовує їх у компоненті «Каталог музеїв України»."
type: self
topic: 6
---

## Мета роботи

- **Освітня (навчальна):** навчитися створювати власні standalone-пайпи для перетворення даних у шаблонах та атрибутні директиви для зміни поведінки й вигляду елементів в Angular 17+.
- **Дослідна (розвиваюча):** розвивати вміння виділяти повторювану логіку відображення в окремі багаторазові сутності.
- **Виховна (патріотична):** виховувати акуратність, прагнення до чистоти коду та повагу до української мови через правильне форматування дат, чисел і відмінків.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з Angular-проєктом, `README.md` з описом пайпів і директив та скриншотами або GIF-анімацією роботи.
:::

## Короткі теоретичні відомості

### Пайпи

**Пайп** (pipe) — клас з декоратором `@Pipe` і методом `transform`, який перетворює значення в шаблоні:

```html
{{ value | name: arg1 : arg2 }}
```

Angular містить вбудовані пайпи `date`, `currency`, `uppercase`, `json`, `async` і дозволяє створювати власні.

| | Чистий (pure, за замовчуванням) | Нечистий (`pure: false`) |
|---|---|---|
| Коли перераховується | лише при зміні вхідного значення (за посиланням) | при кожному циклі виявлення змін |
| Продуктивність | висока | може бути низькою |
| Приклад | `truncate`, `uaPlural` | `async`, пайп, що залежить від поточного часу |

### Директиви

**Директива** — клас з декоратором `@Directive`, що змінює поведінку або вигляд елемента. Розрізняють:

- **компоненти** — директиви із шаблоном;
- **атрибутні** — змінюють елемент (наприклад, підсвічування);
- **структурні** — змінюють DOM; в Angular 17+ замість `*ngIf`/`*ngFor` рекомендовано вбудований синтаксис `@if`, `@for`.

Директива отримує параметри через `input()` (сигнальні вхідні дані) і реагує на події елемента через властивість `host` у декораторі (або `@HostListener`), змінює атрибути та класи через host-прив'язки (`'[class.active]'`, `'[style.color]'`).

Селектор атрибутної директиви записується у квадратних дужках: `selector: '[appHighlight]'`. Ім'я `input` може збігатися із селектором, що дозволяє писати `<li appHighlight="#c3fae8">`.

```ts
import { Pipe, PipeTransform, Directive, input, signal } from '@angular/core';

@Pipe({ name: 'truncate' })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 50, suffix = '…'): string {
    return value.length > limit ? value.slice(0, limit).trimEnd() + suffix : value;
  }
}

@Directive({
  selector: '[appHighlight]',
  host: {
    '(mouseenter)': 'active.set(true)',
    '(mouseleave)': 'active.set(false)',
    '[style.backgroundColor]': 'active() ? color() : null',
  },
})
export class HighlightDirective {
  color = input('#ffe066', { alias: 'appHighlight' });
  active = signal(false);
}
```

Використання в компоненті:

```ts
@Component({
  selector: 'app-demo',
  imports: [TruncatePipe, HighlightDirective], // standalone — додаємо в imports
  template: `<p appHighlight="#d0ebff">{{ text | truncate: 30 }}</p>`,
})
export class Demo {
  text = 'Національний художній музей України зберігає понад 40 тисяч творів';
}
```

## Завдання

### Завдання 1. Кастомні пайпи

Згенеруйте пайпи командою `ng g pipe pipes/<назва>` і реалізуйте:

1. **`truncate`** — обрізання тексту з параметрами `limit` і `suffix` (див. теорію).
2. **`uaPlural`** — узгодження іменника з числом за правилами української мови (1 відгук, 2 відгуки, 5 відгуків; параметри — три форми слова):

   ```ts
   @Pipe({ name: 'uaPlural' })
   export class UaPluralPipe implements PipeTransform {
     transform(n: number, one: string, few: string, many: string): string {
       const rules = new Intl.PluralRules('uk-UA');
       const forms: Record<string, string> = { one, few, many, other: few };
       return `${n} ${forms[rules.select(n)]}`;
     }
   }
   ```

   ```html
   {{ 21 | uaPlural: 'відгук' : 'відгуки' : 'відгуків' }}  <!-- 21 відгук -->
   {{ 14 | uaPlural: 'відгук' : 'відгуки' : 'відгуків' }}  <!-- 14 відгуків -->
   ```

3. **`timeAgo`** — перетворення дати в рядок «5 хвилин тому», «2 дні тому» (підказка: `Intl.RelativeTimeFormat('uk', { numeric: 'auto' })`).

   Поясніть у README, **чому результат не оновлюватиметься автоматично** в чистому пайпі, та запропонуйте рішення (наприклад, сигнал-«тікер» `now`, що оновлюється `setInterval`, і передача його як аргументу пайпа; або `pure: false` з обґрунтуванням ціни).

### Завдання 2. Атрибутні директиви

Згенеруйте директиви командою `ng g directive directives/<назва>`:

1. **`appHighlight`** — з теорії, колір як параметр.
2. **`appAutofocus`** — встановлює фокус на поле введення після рендерингу:

   ```ts
   @Directive({ selector: '[appAutofocus]' })
   export class AutofocusDirective {
     constructor() {
       const el = inject<ElementRef<HTMLInputElement>>(ElementRef);
       afterNextRender(() => el.nativeElement.focus());
     }
   }
   ```

3. **`appTooltip`** — показує підказку з тексту параметра при наведенні, створюючи елемент через `Renderer2` і видаляючи його при `mouseleave`.

Перевірте роботу директив на формі пошуку.

### Завдання 3. Каталог із пайпами та директивами

Створіть компонент «Каталог музеїв України» зі списком об'єктів: назва, місто, опис, кількість відгуків, дата оновлення.

- Виведіть список через `@for` (з `track`), застосувавши **всі** створені пайпи та вбудовані `date` і `uppercase`.
- Застосуйте директиви `appHighlight` і `appTooltip`.
- Додайте фільтр за містом за допомогою сигналу та `computed()`.

```html
<select (change)="city.set($any($event.target).value)">
  <option value="">Усі міста</option>
  <option>Київ</option><option>Львів</option><option>Одеса</option>
</select>

@for (m of filtered(); track m.id) {
  <article appHighlight [appTooltip]="m.city">
    <h3>{{ m.name | uppercase }}</h3>
    <p>{{ m.description | truncate: 80 }}</p>
    <small>
      {{ m.reviews | uaPlural: 'відгук' : 'відгуки' : 'відгуків' }} ·
      оновлено {{ m.updatedAt | timeAgo }} ({{ m.updatedAt | date: 'dd.MM.yyyy' }})
    </small>
  </article>
} @empty {
  <p>Музеїв не знайдено</p>
}
```

:::tip[Завдання підвищеної складності]
Розробіть директиву `appPermission`, яка приховує елемент, якщо роль поточного користувача (із сервісу) не входить до переданого масиву ролей.
:::

## Методичні рекомендації

- Опрацюйте розділи «Pipes» та «Directives» на angular.dev, розділи про шаблони книги «Learning Angular». Генеруйте файли командами `ng g pipe` та `ng g directive`.
- У сучасних версіях Angular пайпи й директиви за замовчуванням **standalone**: їх потрібно додати до масиву `imports` компонента, де вони використовуються.
- Пайпи мають бути **чистими функціями**: не змінюйте вхідні дані та не виконуйте побічних дій у `transform`. Нечисті пайпи використовуйте лише за потреби й поясніть їхній вплив на продуктивність.
- Для директив використовуйте `input()` та властивість `host` замість прямого доступу до DOM; `ElementRef` і `Renderer2` застосовуйте обережно.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | Усі 3 пайпи й 3 директиви працюють коректно, `uaPlural` правильно обробляє 11–14, пояснено проблему `timeAgo` з рішенням, каталог із фільтром на `computed()`; для 12 балів — `appPermission` |
| 7–9 | Достатній | Більшість пайпів і директив працює, є дрібні помилки або неповний README |
| 4–6 | Середній | Реалізовано частину сутностей, каталог без фільтра або без директив |
| 1–3 | Початковий | Проєкт не збирається або реалізовано 1–2 пайпи |

## Контрольні питання

1. Який метод обов'язково реалізує пайп?
2. Чим чистий пайп відрізняється від нечистого?
3. Як записується селектор атрибутної директиви?
4. Куди потрібно додати standalone-пайп, щоб використати його в компоненті?
5. Чому краще використовувати host-прив'язки, ніж напряму змінювати DOM через `ElementRef`?
6. Коли логіку краще винести в пайп, а коли — в метод компонента чи `computed()`?
7. Навіщо в `appAutofocus` використовується `afterNextRender`?

## Рекомендована література

1. Bampakos A., Deeleman P. Learning Angular. 5th ed. Birmingham: Packt Publishing, 2025. 494 p.
2. Angular Documentation [Електронний ресурс]. – Режим доступу: https://angular.dev/.
3. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
