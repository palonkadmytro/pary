---
title: "Форми, шаблонно-орієнтовані та реактивні форми"
description: "Два підходи до форм в Angular: шаблонно-орієнтовані форми з ngModel і реактивні форми з FormControl, FormGroup, FormArray та FormBuilder. Типізовані форми, вбудовані й власні валідатори, крос-польова та асинхронна валідація, стани контролів і показ помилок."
type: lecture
pair: 5
topic: 102
---

## Мета заняття

- Зрозуміти, чому робота з формами — окремий великий розділ Angular і які задачі розв'язує модуль `@angular/forms`.
- Розрізняти два підходи: **шаблонно-орієнтовані** (template-driven) і **реактивні** (reactive) форми; знати, коли який обирати.
- Навчитися будувати шаблонно-орієнтовану форму з `ngModel`, `ngForm` і атрибутами валідації.
- Опанувати будівельні блоки реактивних форм: `FormControl`, `FormGroup`, `FormArray`, `FormBuilder`.
- Розуміти типізовані форми (typed forms) і `nonNullable`-контроли.
- Використовувати вбудовані валідатори, писати власні синхронні, крос-польові та асинхронні валідатори.
- Знати стани контролів (`valid`, `touched`, `dirty`, `pending`) і правильно показувати повідомлення про помилки.

## План лекції

1. Форми в Angular: задачі й два підходи.
2. Шаблонно-орієнтовані форми: `ngModel`, `ngForm`, валідація в шаблоні.
3. Реактивні форми: `FormControl` і `FormGroup`.
4. `FormBuilder` і типізовані форми.
5. Динамічні форми: `FormArray`.
6. Валідація: вбудовані та власні валідатори.
7. Стани контролів, CSS-класи і показ помилок.
8. Читання і запис значень, підписка на зміни.
9. Порівняння підходів. Форми на сигналах.

Приклад для лекції — форма запису на курс у навчальному центрі: ім'я, email, курс, дата початку, список телефонів, згода з правилами.

## 1. Форми в Angular: задачі й два підходи

Форма — найпоширеніший спосіб отримати дані від користувача: вхід, реєстрація, пошук, оформлення замовлення, редагування профілю. За зовнішньою простотою ховається багато роботи:

- синхронізувати значення полів з даними в коді (в обидва боки);
- перевіряти коректність (обов'язкові поля, формат email, мінімальна довжина, залежності між полями);
- знати, чи користувач уже торкався поля, чи змінював його, — щоб не показувати помилку одразу при відкритті сторінки;
- блокувати відправлення некоректної форми;
- скидати форму, заповнювати її готовими даними для редагування.

У React (модуль 5) ми робили все це вручну: стан на кожне поле, обробники `onChange`, власна функція перевірки. Angular пропонує готовий модуль **`@angular/forms`**, у якому є два підходи.

| | Шаблонно-орієнтовані (template-driven) | Реактивні (reactive) |
|---|---|---|
| Де описано модель форми | У шаблоні, директивами `ngModel` | У класі компонента, об'єктами `FormControl`/`FormGroup` |
| Що імпортувати | `FormsModule` | `ReactiveFormsModule` |
| Валідація | Атрибутами (`required`, `minlength`) | Функціями-валідаторами (`Validators.required`) |
| Потік даних | Асинхронний, через директиви | Синхронний, явний |
| Типізація | Слабка | Сильна (typed forms) |
| Тестування | Потрібен рендер шаблону | Можна тестувати модель без DOM |
| Коли обирати | Прості форми: пошук, підписка, 1–3 поля | Складні форми: багато полів, динамічні поля, складна валідація |

:::note
Обидва підходи побудовані на спільному фундаменті: класах `FormControl`, `FormGroup`, `FormArray` з базовим класом `AbstractControl`. Різниця лише в тому, **хто створює** ці об'єкти: директиви в шаблоні (template-driven) або ви в коді (reactive).
:::

## 2. Шаблонно-орієнтовані форми

### Підключення FormsModule

Standalone-компонент сам вказує, що йому потрібно. Для шаблонних форм імпортуємо `FormsModule`:

```ts title="src/app/subscribe-form/subscribe-form.ts"
import { Component, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-subscribe-form',
  imports: [FormsModule],
  templateUrl: './subscribe-form.html',
})
export class SubscribeForm {
  email = signal('');
  agree = signal(false);

  submit() {
    console.log('Підписка:', this.email(), this.agree());
  }
}
```

### Двостороннє зв'язування з ngModel

Директива **`ngModel`** зв'язує поле введення з властивістю компонента. Синтаксис «банан у коробці» `[( )]` — це двостороннє зв'язування (two-way binding), яке ми бачили на лекції 3:

```html title="src/app/subscribe-form/subscribe-form.html"
<form (ngSubmit)="submit()">
  <label>
    Email
    <input type="email" name="email" [(ngModel)]="email" required />
  </label>

  <label>
    <input type="checkbox" name="agree" [(ngModel)]="agree" />
    Погоджуюся отримувати розсилку
  </label>

  <button type="submit">Підписатися</button>
</form>

<p>Ви ввели: {{ email() }}</p>
```

- `[(ngModel)]="email"` — значення поля і сигнал `email` синхронізовані: введення в поле змінює сигнал, зміна сигналу в коді змінює поле. Angular підтримує двостороннє зв'язування безпосередньо із записуваним сигналом (`WritableSignal`).
- Атрибут **`name` обов'язковий**: усередині `<form>` кожен `ngModel` реєструється у формі саме під цим іменем. Без `name` буде помилка в консолі.
- `(ngSubmit)` — подія директиви форми. На відміну від звичайного `submit`, Angular сам скасовує перезавантаження сторінки.

`[(ngModel)]="x"` — скорочення для пари «властивість + подія»:

```html
<input [ngModel]="email()" (ngModelChange)="email.set($event)" name="email" />
```

### Директива ngForm і шаблонні змінні

Коли ви імпортуєте `FormsModule`, Angular **автоматично** додає директиву `NgForm` до кожного тегу `<form>`. Вона створює `FormGroup` для всієї форми і збирає в неї всі `ngModel`. Доступ до неї отримують через шаблонну змінну:

```html
<form #f="ngForm" (ngSubmit)="register(f.value)">
  <input name="fullName" ngModel required minlength="3" #fullName="ngModel" />

  @if (fullName.invalid && fullName.touched) {
    <p class="error">
      @if (fullName.errors?.['required']) { Вкажіть ім'я. }
      @if (fullName.errors?.['minlength']) {
        Щонайменше {{ fullName.errors?.['minlength'].requiredLength }} символи.
      }
    </p>
  }

  <input name="email" type="email" ngModel required email />

  <button type="submit" [disabled]="f.invalid">Записатися</button>
</form>

<pre>{{ f.value | json }}</pre>
```

- `#f="ngForm"` — змінна `f` посилається на екземпляр `NgForm` (а не на DOM-елемент `<form>`), бо ми явно вказали `exportAs` директиви — `"ngForm"`.
- `#fullName="ngModel"` — так само отримуємо доступ до окремого контрола: `fullName.valid`, `fullName.errors`, `fullName.touched`.
- `ngModel` без дужок означає: «зареєструй поле у формі, але не прив'язуй до властивості». Значення збираються в `f.value` — об'єкт `{ fullName: '...', email: '...' }`.
- Атрибути `required`, `minlength`, `email`, `pattern`, `min`, `max` у присутності `ngModel` перетворюються на **валідатори Angular**.

### Групування: ngModelGroup

Щоб отримати вкладений об'єкт, поля обгортають у `ngModelGroup`:

```html
<fieldset ngModelGroup="address">
  <input name="city" ngModel />
  <input name="street" ngModel />
</fieldset>
<!-- f.value → { address: { city: '...', street: '...' } } -->
```

### Обмеження шаблонних форм

Шаблонні форми зручні для 1–5 полів, але зі зростанням форми з'являються проблеми:

- логіка валідації розкидана по шаблону, її важко тестувати без DOM;
- `f.value` має тип `any` — TypeScript не підкаже, які поля є у формі;
- додавати й видаляти поля динамічно незручно;
- власний валідатор доводиться оформлювати як директиву.

Тому для серйозних форм у курсі ми використовуватимемо реактивні форми.

## 3. Реактивні форми: FormControl і FormGroup

### FormControl — один контрол

**`FormControl`** — об'єкт, що зберігає значення одного поля, його стан і помилки валідації. Його створюють **у класі**, а в шаблоні лише прив'язують до елемента директивою `[formControl]`:

```ts title="src/app/search-box/search-box.ts"
import { Component } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';

@Component({
  selector: 'app-search-box',
  imports: [ReactiveFormsModule],
  template: `
    <input type="search" [formControl]="query" placeholder="Пошук курсу" />
    <p>Шукаємо: {{ query.value }}</p>
    <button type="button" (click)="query.setValue('Angular')">Angular</button>
  `,
})
export class SearchBox {
  query = new FormControl('', { nonNullable: true });
}
```

Модель тут — **джерело правди**: значення живе в `query`, а `<input>` лише його відображає. Змінити значення можна з коду (`setValue`), і поле оновиться саме.

### FormGroup — група контролів

Форма зазвичай має кілька полів. **`FormGroup`** об'єднує контроли в об'єкт; значення групи — об'єкт зі значеннями всіх контролів, а група валідна, лише коли валідні всі її контроли.

```ts title="src/app/enroll-form/enroll-form.ts"
import { Component } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-enroll-form',
  imports: [ReactiveFormsModule],
  templateUrl: './enroll-form.html',
})
export class EnrollForm {
  form = new FormGroup({
    fullName: new FormControl('', {
      nonNullable: true,
      validators: [Validators.required, Validators.minLength(3)],
    }),
    email: new FormControl('', {
      nonNullable: true,
      validators: [Validators.required, Validators.email],
    }),
    course: new FormControl<'angular' | 'react' | 'node'>('angular', { nonNullable: true }),
    address: new FormGroup({
      city: new FormControl('', { nonNullable: true }),
      street: new FormControl('', { nonNullable: true }),
    }),
  });

  submit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched(); // показати всі помилки одразу
      return;
    }
    console.log(this.form.getRawValue());
  }
}
```

```html title="src/app/enroll-form/enroll-form.html"
<form [formGroup]="form" (ngSubmit)="submit()">
  <input formControlName="fullName" placeholder="Ім'я та прізвище" />
  <input formControlName="email" type="email" placeholder="Email" />

  <select formControlName="course">
    <option value="angular">Angular</option>
    <option value="react">React</option>
    <option value="node">Node.js</option>
  </select>

  <fieldset formGroupName="address">
    <input formControlName="city" placeholder="Місто" />
    <input formControlName="street" placeholder="Вулиця" />
  </fieldset>

  <button type="submit">Записатися</button>
</form>
```

| Директива | Де ставиться | Що робить |
|---|---|---|
| `[formGroup]="form"` | `<form>` | Прив'язує DOM-форму до об'єкта `FormGroup` |
| `formControlName="email"` | Поле всередині `[formGroup]` | Знаходить контрол за **іменем** у батьківській групі |
| `formGroupName="address"` | Обгортка для вкладеної групи | Знаходить вкладену `FormGroup` за іменем |
| `formArrayName="phones"` | Обгортка для масиву | Знаходить `FormArray` (розділ 5) |
| `[formControl]="ctrl"` | Будь-яке поле | Прив'язує окремий контрол без групи |

:::caution[Атрибут name не потрібен]
У реактивних формах поле пов'язується з моделлю через `formControlName`, а не через `name`. Також **не змішуйте** `ngModel` і `formControlName` на одному полі: Angular виведе попередження, а така комбінація застаріла.
:::

## 4. FormBuilder і типізовані форми

### FormBuilder — коротший запис

Писати `new FormControl(...)` для кожного поля довго. Сервіс **`FormBuilder`** створює ті самі об'єкти коротшим синтаксисом. Отримуємо його функцією `inject()`:

```ts
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

export class EnrollForm {
  private fb = inject(FormBuilder);

  form = this.fb.nonNullable.group({
    fullName: ['', [Validators.required, Validators.minLength(3)]],
    email: ['', [Validators.required, Validators.email]],
    course: ['angular' as 'angular' | 'react' | 'node'],
    startDate: [''],
    address: this.fb.nonNullable.group({
      city: [''],
      street: [''],
    }),
  });
}
```

Запис `поле: [початкове значення, синхронні валідатори, асинхронні валідатори]` — масив, у якому лише перший елемент обов'язковий.

`this.fb.nonNullable` — варіант будівника, у якому всі контроли створюються з `nonNullable: true`. Замість нього можна одразу інжектувати `NonNullableFormBuilder`.

### Типізовані форми

Починаючи з Angular 14, реактивні форми **типізовані** (typed forms): TypeScript виводить тип значення з початкових значень.

```ts
const name = new FormControl('Ірина');
// FormControl<string | null>

const name2 = new FormControl('Ірина', { nonNullable: true });
// FormControl<string>
```

Чому без `nonNullable` тип містить `null`? Бо метод `reset()` за замовчуванням скидає контрол у `null`. З `nonNullable: true` контрол скидається до **початкового значення** — і тип стає чистим `string`.

Тепер TypeScript ловить помилки на етапі компіляції:

```ts
this.form.controls.email.setValue(42);     // ❌ помилка: number не є string
this.form.controls.emial;                  // ❌ помилка: такого контрола немає
const v = this.form.getRawValue();
v.course;                                  // 'angular' | 'react' | 'node'
```

### value і getRawValue()

| Властивість/метод | Що повертає | Тип |
|---|---|---|
| `form.value` | Значення лише **увімкнених** (enabled) контролів | `Partial<...>` — кожне поле може бути `undefined` |
| `form.getRawValue()` | Значення **всіх** контролів, включно з вимкненими | Повний тип без `undefined` |

Вимкнений контрол (`control.disable()`) не валідується і не потрапляє у `value`. Тому для відправлення на сервер зазвичай використовують `getRawValue()`.

:::tip[Старий код: UntypedFormGroup]
У проєктах, мігрованих зі старих версій, можна зустріти `UntypedFormGroup` і `UntypedFormControl` — це нетипізовані версії з типом `any`. У новому коді їх не використовують.
:::

## 5. Динамічні форми: FormArray

**`FormArray`** — упорядкований список контролів (або груп), кількість яких змінюється під час роботи. Типовий приклад — кілька телефонів, список учасників, пункти чек-листа.

```ts
export class EnrollForm {
  private fb = inject(NonNullableFormBuilder);

  form = this.fb.group({
    fullName: ['', Validators.required],
    phones: this.fb.array([this.fb.control('', Validators.required)]),
  });

  get phones() {
    return this.form.controls.phones;
  }

  addPhone() {
    this.phones.push(this.fb.control('', Validators.required));
  }

  removePhone(index: number) {
    this.phones.removeAt(index);
  }
}
```

```html
<form [formGroup]="form">
  <div formArrayName="phones">
    @for (phone of phones.controls; track phone; let i = $index) {
      <div class="row">
        <input [formControlName]="i" placeholder="+380..." />
        @if (phones.length > 1) {
          <button type="button" (click)="removePhone(i)">✕</button>
        }
      </div>
    }
  </div>
  <button type="button" (click)="addPhone()">+ Телефон</button>
</form>
```

- `formArrayName="phones"` — обгортка, що вказує на масив;
- `[formControlName]="i"` — у масиві контроли адресуються **індексом**, тому використовуємо прив'язку властивості з числом;
- `track phone` — відстежуємо сам об'єкт контрола: він стабільний, навіть коли індекси зсуваються після видалення.

Основні методи `FormArray`: `push`, `insert(i, c)`, `removeAt(i)`, `clear()`, `at(i)`, властивість `length`.

:::note[FormRecord]
Якщо набір ключів заздалегідь невідомий (наприклад, налаштування, які приходять із сервера), використовують `FormRecord<FormControl<boolean>>` — групу з динамічними ключами однакового типу.
:::

## 6. Валідація: вбудовані та власні валідатори

### Вбудовані валідатори

Клас **`Validators`** містить готові функції:

| Валідатор | Ключ помилки | Що перевіряє |
|---|---|---|
| `Validators.required` | `required` | Значення не порожнє |
| `Validators.requiredTrue` | `required` | Значення дорівнює `true` (чекбокс згоди) |
| `Validators.minLength(n)` | `minlength` | Довжина рядка/масиву ≥ n |
| `Validators.maxLength(n)` | `maxlength` | Довжина ≤ n |
| `Validators.min(n)` / `max(n)` | `min` / `max` | Числове значення в межах |
| `Validators.email` | `email` | Формат email |
| `Validators.pattern(re)` | `pattern` | Відповідність регулярному виразу |

Якщо перевірка не пройшла, контрол отримує об'єкт **`errors`**, ключі якого — назви помилок, а значення — подробиці:

```ts
// поле fullName = 'Ан', валідатор minLength(3)
fullName.errors
// { minlength: { requiredLength: 3, actualLength: 2 } }
```

Якщо помилок немає, `errors === null`.

### Власний синхронний валідатор

Валідатор — це звичайна функція типу **`ValidatorFn`**: отримує контрол, повертає `null` (усе добре) або об'єкт помилок `ValidationErrors`.

```ts title="src/app/validators/no-spaces.ts"
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

/** Забороняє пробіли в значенні (наприклад, у логіні). */
export const noSpaces: ValidatorFn = (control: AbstractControl): ValidationErrors | null => {
  const value = control.value as string;
  return value && value.includes(' ') ? { noSpaces: true } : null;
};
```

Якщо валідатор потребує параметра, пишуть **фабрику** — функцію, що повертає `ValidatorFn` (так влаштовані `minLength(n)` і `pattern(re)`):

```ts title="src/app/validators/min-age.ts"
export function minAge(years: number): ValidatorFn {
  return (control) => {
    if (!control.value) return null; // порожнє поле перевіряє required, а не ми
    const birth = new Date(control.value);
    const limit = new Date();
    limit.setFullYear(limit.getFullYear() - years);
    return birth <= limit ? null : { minAge: { required: years } };
  };
}
```

```ts
birthDate: ['', [Validators.required, minAge(16)]],
```

:::tip[Правило порожнього значення]
Власний валідатор має повертати `null` для порожнього значення. Обов'язковість — окрема відповідальність `Validators.required`. Так валідатори комбінуються: поле може бути необов'язковим, але якщо заповнене — то коректно.
:::

### Крос-польова валідація

Іноді коректність залежить від **кількох полів**: «пароль» і «підтвердження» мають збігатися, «дата завершення» — не раніше «дати початку». Такий валідатор вішають **на групу**: він отримує `FormGroup` і має доступ до всіх її контролів.

```ts title="src/app/validators/date-range.ts"
export const dateRange: ValidatorFn = (group) => {
  const start = group.get('startDate')?.value;
  const end = group.get('endDate')?.value;
  if (!start || !end) return null;
  return start <= end ? null : { dateRange: true };
};
```

```ts
form = this.fb.group(
  {
    startDate: ['', Validators.required],
    endDate: ['', Validators.required],
  },
  { validators: dateRange }, // валідатор рівня групи
);
```

Помилка з'являється в `form.errors`, а не в `errors` окремого поля:

```html
@if (form.hasError('dateRange')) {
  <p class="error">Дата завершення не може бути раніше дати початку.</p>
}
```

### Асинхронний валідатор

Деякі перевірки потребують сервера: «чи вільний цей логін?», «чи існує такий промокод?». **Асинхронний валідатор** (`AsyncValidatorFn`) повертає `Observable` або `Promise` з `null` або помилками:

```ts
import { AsyncValidatorFn } from '@angular/forms';
import { inject } from '@angular/core';
import { map } from 'rxjs';

export function uniqueLogin(): AsyncValidatorFn {
  const users = inject(UserApi); // сервіс з HTTP — розглянемо на лекції 7
  return (control) =>
    users.isLoginTaken(control.value).pipe(
      map((taken) => (taken ? { loginTaken: true } : null)),
    );
}
```

```ts
login: ['', { validators: [Validators.required, noSpaces], asyncValidators: [uniqueLogin()], updateOn: 'blur' }],
```

- Асинхронні валідатори запускаються **лише після** того, як пройшли всі синхронні.
- Поки перевірка триває, контрол має статус `PENDING` (`control.pending === true`) — можна показати «Перевіряємо…».
- `updateOn: 'blur'` — значення і валідація оновлюються при втраті фокуса, а не на кожну клавішу. Це зменшує кількість запитів. Інші варіанти: `'change'` (за замовчуванням) і `'submit'`.

### Динамічна зміна валідаторів

```ts
const phone = this.form.controls.phone;
phone.addValidators(Validators.required);
phone.removeValidators(Validators.required);
phone.updateValueAndValidity(); // перевірити заново після зміни валідаторів
```

Щоб видалити валідатор, потрібне **те саме посилання** на функцію, тому зручно зберігати валідатори в константах.

## 7. Стани контролів, CSS-класи і показ помилок

### Властивості стану

Кожен контрол і кожна група (`AbstractControl`) мають набір властивостей:

| Властивість | Значення |
|---|---|
| `status` | `'VALID'`, `'INVALID'`, `'PENDING'` або `'DISABLED'` |
| `valid` / `invalid` | Пройшла чи не пройшла валідація |
| `pending` | Триває асинхронна перевірка |
| `pristine` / `dirty` | Користувач ще не змінював / вже змінював значення |
| `untouched` / `touched` | Поле ще не втрачало фокус / вже втрачало (подія `blur`) |
| `errors` | Об'єкт помилок або `null` |
| `enabled` / `disabled` | Чи бере контрол участь у формі |

Зміни з коду (`setValue`) **не роблять** поле `dirty` — `dirty` означає дію саме користувача.

### Автоматичні CSS-класи

Angular додає до кожного поля з `ngModel` або `formControlName` класи, що відповідають стану:

```text
ng-valid / ng-invalid      ng-pristine / ng-dirty
ng-untouched / ng-touched  ng-pending
```

Тег `<form>` після спроби відправлення додатково отримує клас `ng-submitted`. Це дозволяє стилізувати помилки без жодного коду:

```scss
input.ng-invalid.ng-touched,
form.ng-submitted input.ng-invalid {
  border-color: #dc2626;
  background-color: #fef2f2;
}
```

### Коли показувати помилку

Якщо показувати помилки одразу, порожня форма при відкритті буде вся червона — це погано для користувача. Загальноприйняте правило:

> Показувати помилку, коли контрол **невалідний** і користувач його **торкнувся** (`touched`) або форму **спробували відправити**.

```html
@let name = form.controls.fullName;
@if (name.invalid && name.touched) {
  <p class="error" role="alert">
    @if (name.hasError('required')) {
      Вкажіть ім'я та прізвище.
    } @else if (name.hasError('minlength')) {
      Щонайменше {{ name.getError('minlength').requiredLength }} символи
      (зараз {{ name.getError('minlength').actualLength }}).
    }
  </p>
}
```

- `@let` — оголошення локальної змінної шаблону (з Angular 18.1), щоб не повторювати довгий шлях `form.controls.fullName`;
- `hasError('key')` і `getError('key')` — зручніші, ніж `errors?.['key']`;
- `role="alert"` — екранний зчитувач оголосить помилку, щойно вона з'явиться.

А щоб помилки з'явилися при натисканні «Відправити» навіть на незайманих полях, у `submit()` викликаємо `form.markAllAsTouched()` (див. розділ 3).

:::tip[Доступність]
Пов'яжіть повідомлення з полем: `<input [attr.aria-invalid]="name.invalid && name.touched" aria-describedby="name-error">` і `<p id="name-error">`. Кнопку «Відправити» краще **не блокувати** через `[disabled]="form.invalid"`: користувач не розуміє, чому кнопка не натискається. Надійніше дозволити натискання і показати всі помилки.
:::

## 8. Читання і запис значень, підписка на зміни

### Запис значень

| Метод | Що робить |
|---|---|
| `setValue(v)` | Встановлює значення. Для групи вимагає **всі** поля — інакше помилка |
| `patchValue(v)` | Для групи оновлює лише передані поля |
| `reset(v?)` | Скидає значення (до початкових для `nonNullable`), стан стає `pristine` і `untouched` |
| `disable()` / `enable()` | Вимикає/вмикає контрол |
| `markAsTouched()`, `markAllAsTouched()`, `markAsPristine()` | Змінюють стан вручну |

Типовий сценарій — форма редагування, яку треба заповнити даними з сервера:

```ts
editCourse(course: Course) {
  this.form.patchValue({
    title: course.title,
    level: course.level,
  });
  this.form.markAsPristine();
}
```

### Підписка на зміни

Кожен контрол має потоки (Observable) `valueChanges` і `statusChanges`, а з Angular 18 — об'єднаний потік `events` (події зміни значення, статусу, `touched`, `pristine`, відправлення і скидання форми).

```ts
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

constructor() {
  this.form.controls.course.valueChanges
    .pipe(takeUntilDestroyed())
    .subscribe((course) => {
      // наприклад, підставити дату старту, що відповідає обраному курсу
      console.log('Обрано курс:', course);
    });
}
```

`takeUntilDestroyed()` автоматично відпише підписку, коли компонент знищиться. Детальніше про Observable та відписку — на лекції 7.

Якщо значення форми потрібне в шаблоні або в `computed`, потік можна перетворити на сигнал:

```ts
import { toSignal } from '@angular/core/rxjs-interop';

course = toSignal(this.form.controls.course.valueChanges, {
  initialValue: this.form.controls.course.value,
});
price = computed(() => (this.course() === 'angular' ? 4500 : 4000));
```

## 9. Порівняння підходів. Форми на сигналах

### Той самий приклад двома способами

```html
<!-- Template-driven -->
<form #f="ngForm" (ngSubmit)="save(f.value)">
  <input name="email" ngModel required email />
</form>
```

```ts
// Reactive
form = inject(NonNullableFormBuilder).group({
  email: ['', [Validators.required, Validators.email]],
});
```

```html
<form [formGroup]="form" (ngSubmit)="save()">
  <input formControlName="email" />
</form>
```

### Як обрати

- **Пошук, фільтр, підписка на розсилку, одне-два поля** — шаблонна форма з `ngModel`: менше коду.
- **Реєстрація, оформлення замовлення, редагування сутності, динамічні поля, валідація, залежна від інших полів, юніт-тести логіки** — реактивна форма.
- В одному застосунку можна поєднувати обидва підходи (в різних формах). На практичній 6 ми так і зробимо: реактивна форма завдання і шаблонне поле пошуку.

### Власні елементи форми: ControlValueAccessor

Директиви `ngModel` і `formControlName` вміють працювати зі стандартними `<input>`, `<select>`, `<textarea>`. Щоб власний компонент (наприклад, перемикач пріоритету з трьох кнопок або рейтинг зірочками) поводився як поле форми, він реалізує інтерфейс **`ControlValueAccessor`** — «перекладач» між API форм і компонентом. Це тема поглибленого рівня, про неї варто знати, що вона існує.

### Сигнальні форми (Signal Forms)

Angular поступово переходить на сигнали в усіх частинах фреймворку. У версії 21 з'явився **експериментальний** API форм на сигналах (`@angular/forms/signals`), у якому модель форми — це сигнал, а стан полів і помилки — теж сигнали. API ще може змінюватися, тому в навчальних проєктах ми використовуємо стабільні реактивні форми. Ідеї ті самі: модель у коді, валідатори-функції, стани `touched`/`dirty`/`valid`, — тож перейти на новий API буде легко.

:::note[Порівняння з React]
У React форма — це звичайний стан (`useState`) і обробники `onChange`; валідацію пишуть вручну або беруть бібліотеку (React Hook Form, Formik, Zod). В Angular усе це вбудовано у фреймворк, тому форми в різних Angular-проєктах виглядають однаково.
:::

## Підсумки

- Модуль `@angular/forms` пропонує два підходи: **шаблонно-орієнтовані** форми (`FormsModule`, `ngModel`) і **реактивні** (`ReactiveFormsModule`, `FormControl`/`FormGroup`). Обидва побудовані на `AbstractControl`.
- У шаблонних формах модель створюють директиви; кожен `ngModel` у формі потребує атрибута `name`; валідація задається атрибутами.
- У реактивних формах модель створюють у класі — напряму або через `FormBuilder`; шаблон лише прив'язується через `[formGroup]` і `formControlName`.
- Реактивні форми **типізовані**; з `nonNullable` тип не містить `null`, а `reset()` повертає початкове значення. `getRawValue()` повертає всі поля, `value` — лише увімкнені.
- `FormArray` дозволяє додавати й видаляти поля під час роботи.
- Валідатор — функція, що повертає `null` або об'єкт помилок. Бувають вбудовані, власні, крос-польові (на групі) та асинхронні (статус `PENDING`).
- Помилку показують, коли контрол `invalid` і `touched` або форму спробували відправити (`markAllAsTouched`).

## Контрольні питання

1. Які два підходи до форм є в Angular? Що імпортує компонент у кожному випадку?
2. Чому атрибут `name` обов'язковий для `ngModel` всередині `<form>`?
3. Що означає запис `#f="ngForm"`? Чим він відрізняється від `#f` без значення?
4. Чим `FormControl` відрізняється від `FormGroup` і `FormArray`?
5. Навіщо потрібна опція `nonNullable: true`? Як вона впливає на тип і на `reset()`?
6. Яка різниця між `form.value` і `form.getRawValue()`? Між `setValue` і `patchValue`?
7. Напишіть власний валідатор, що забороняє значення, коротші за 2 слова. Що він має повертати для порожнього рядка і чому?
8. Що таке крос-польовий валідатор? Де шукати його помилку?
9. Коли асинхронний валідатор запускається і що означає статус `PENDING`?
10. Чим `touched` відрізняється від `dirty`? За якої умови варто показувати повідомлення про помилку?

## Домашнє завдання

1. Створіть шаблонно-орієнтовану форму «Зворотний зв'язок»: ім'я (обов'язкове, від 2 символів), email (обов'язковий, формат email), повідомлення (від 10 символів). Виведіть повідомлення про помилки та `f.value | json` під формою.
2. Перепишіть ту саму форму як реактивну через `NonNullableFormBuilder`. Додайте `FormArray` «Додаткові email» з кнопками «+» і «✕».
3. Напишіть власний валідатор-фабрику `forbiddenWords(words: string[])`, який повертає помилку `{ forbidden: 'слово' }`, якщо повідомлення містить одне із заборонених слів. Виведіть, яке саме слово заборонене.
4. Додайте до форми два поля «Пароль» і «Підтвердження» та крос-польовий валідатор `passwordsMatch`.

**Що здати:** код обох варіантів форми (посилання на репозиторій або StackBlitz) і скриншот, на якому видно повідомлення про помилки.
