---
title: "Тестування компонентів"
description: "Підсумкова практична модуля: покриваємо TaskFlow unit-тестами на Vitest (PriorityLabelPipe, валідатор, TaskCard, DeadlineTimer з фальшивими таймерами, TaskService з HttpTestingController), аналізуємо покриття коду, збираємо production-версію через ng build і публікуємо застосунок на Netlify або GitHub Pages."
type: practice
pair: 14
topic: 111
---

## Мета роботи

- Запустити тести проєкту командою `ng test`, прочитати звіт і виправити «застарілі» тести, згенеровані CLI.
- Написати unit-тести для пайпа `PriorityLabelPipe` і валідатора `notInPast` без TestBed.
- Протестувати компонент `TaskCard` через TestBed: рендер, CSS-класи, outputs при кліку.
- Протестувати компонент із таймером (`DeadlineTimer`) за допомогою фальшивих таймерів Vitest.
- Протестувати `TaskService` з `HttpTestingController`: метод, адресу, тіло запиту, обробку відповіді та помилки.
- Отримати звіт про покриття коду (`--coverage`) і знайти неперевірені гілки.
- Зібрати production-версію (`ng build`) і розгорнути TaskFlow на Netlify або GitHub Pages з SPA-fallback.

## Що потрібно

- Проєкт `taskflow` у стані після практичної 12. Коротко про стартовий стан:
  - маршрути `/tasks`, `/tasks/:id`, `/tasks/new`, `/about`, `/lab`, lazy-сторінка `/stats` і 404; `withComponentInputBinding()`, гард `canDeactivate` для форми;
  - `TaskService` (`providedIn: 'root'`) з `HttpClient` до `https://dummyjson.com/todos`, сигнали стану (список, завантаження, помилка), інтерцептор для логування;
  - реактивна форма `TaskForm` з валідатором `notInPast` (`src/app/validators/not-in-past.ts`);
  - `PriorityLabelPipe`, директива `HighlightOverdue`, компонент `TaskCard` з `input.required<Task>()` і outputs `toggle`, `edit`, `remove`;
  - з практичної 12: `Clock`, `DeadlineTimer`, функція `formatDuration`, `ngOnChanges` у `TaskCard`.
- Node.js LTS, Angular CLI, VS Code. Розширення **Vitest** для VS Code (необов'язково — дозволяє запускати тести з редактора).
- Акаунт на GitHub і (для варіанта А деплою) на [Netlify](https://www.netlify.com) — можна увійти через GitHub.
- Документація: [Angular — Testing](https://angular.dev/guide/testing), [Angular — Testing HTTP requests](https://angular.dev/guide/http/testing), [Vitest — API](https://vitest.dev/api/), [Angular — Deployment](https://angular.dev/tools/cli/deployment).
- Конспект лекції 13 «Unit testing, структура проєкту».

:::note[Якщо ваш проєкт на Karma і Jasmine]
Якщо проєкт створено старішою версією CLI (в `angular.json` білдер `@angular/build:karma`, є `karma.conf.js`), усі тести цієї роботи підходять майже без змін. Замінюйте: `vi.fn()` → `jasmine.createSpy()`, `vi.useFakeTimers()` / `vi.advanceTimersByTime(n)` → `jasmine.clock().install()` / `jasmine.clock().tick(n)`, `vi.setSystemTime(d)` → `jasmine.clock().mockDate(d)`, `toHaveLength(n)` → `.length` + `toBe(n)`. Покриття: `ng test --code-coverage`. Рядки `import { vi } from 'vitest'` приберіть.
:::

## Короткі теоретичні відомості

### Що і чим тестуємо

| Що | Як | TestBed |
|---|---|---|
| Чиста функція (`formatDuration`), валідатор (`notInPast`) | Викликаємо напряму | Не потрібен |
| Пайп без залежностей (`PriorityLabelPipe`) | `new PriorityLabelPipe().transform(...)` | Не потрібен |
| Компонент (`TaskCard`, `DeadlineTimer`) | `TestBed.createComponent`, `setInput`, `detectChanges`, перевірка DOM | Потрібен |
| Сервіс з `HttpClient` (`TaskService`) | `TestBed.inject`, `HttpTestingController` | Потрібен |

### Шпаргалка

```ts
// Компонент
TestBed.configureTestingModule({ imports: [Cmp], providers: [provideRouter([])] });
const fixture = TestBed.createComponent(Cmp);
fixture.componentRef.setInput('task', task);   // input() / input.required()
fixture.detectChanges();                       // оновити DOM
fixture.nativeElement.querySelector('[data-testid="title"]');
fixture.componentInstance.remove.subscribe(spy); // output()

// HTTP
providers: [provideHttpClient(), provideHttpClientTesting()];
const req = httpTesting.expectOne((r) => r.url === URL);
req.flush(body);                               // або flush('err', { status: 500, statusText: '...' })
httpTesting.verify();                          // в afterEach

// Час
vi.useFakeTimers();
vi.setSystemTime(new Date('2026-12-01T12:00:00'));
vi.advanceTimersByTime(1000);
vi.useRealTimers();
```

### Від dev-сервера до хостингу

`ng serve` збирає застосунок у пам'яті для розробки. `ng build` створює оптимізовану production-збірку: мініфікований JS і CSS з хешами в назвах, окремі файли (chunks) для lazy-маршрутів. Результат лежить у `dist/taskflow/browser/` — це звичайні статичні файли, які можна покласти на будь-який статичний хостинг.

Оскільки TaskFlow — SPA, на хостингу потрібен **SPA-fallback**: на запит `/tasks/5` (оновлення сторінки, пряме посилання) сервер має віддати `index.html`, а сторінку визначить роутер Angular. Інакше користувач побачить 404 хостингу.

## Хід роботи

### Крок 1. Перший запуск ng test

```bash
cd taskflow
git switch main
git merge p12-lifecycle   # якщо гілку практичної 12 ще не злито
git switch -c p14-tests
ng test --watch=false
```

Найімовірніше, частина тестів **упаде**. Це нормально: Angular CLI створював файл `*.spec.ts` для кожного компонента і сервісу, але відтоді код змінився, а тести — ні. Звіт Vitest виглядає приблизно так:

```text
 ✓ src/app/components/header/header.spec.ts (1 test) 41ms
 ✗ src/app/app.spec.ts (2 tests | 1 failed) 63ms
   ✗ App > should render title
     → expected 'TaskFlow…' to contain 'Hello, taskflow'
 ✗ src/app/components/task-card/task-card.spec.ts (1 test | 1 failed)
   ✗ TaskCard > should create
     → NG0950: Input "task" is required but no value is available yet.
 ✗ src/app/components/task-list/task-list.spec.ts (1 test | 1 failed)
   ✗ TaskList > should create
     → NG0201: No provider found for `_HttpClient`.

 Test Files  3 failed | 4 passed (7)
      Tests  3 failed | 6 passed (9)
```

Типові причини й виправлення:

| Помилка | Причина | Виправлення |
|---|---|---|
| `expected ... to contain 'Hello, taskflow'` | Тест перевіряє стартовий шаблон `ng new`, якого вже немає | Оновити або видалити перевірку |
| `NG0950: Input "..." is required` | Не задано `input.required()` | `fixture.componentRef.setInput(...)` до `detectChanges()` |
| `NG0201: No provider for HttpClient` | Компонент через сервіс використовує `HttpClient` | Додати `provideHttpClient()`, `provideHttpClientTesting()` або мок сервісу |
| `NG0201: No provider for ActivatedRoute` / помилки `routerLink` | У шаблоні є маршрутизація | Додати `provideRouter([])` |

Виправимо кореневий тест — залишимо лише перевірку, що застосунок створюється:

```ts title="src/app/app.spec.ts"
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { App } from './app';

describe('App', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [App],
      providers: [provideRouter([]), provideHttpClient(), provideHttpClientTesting()],
    });
  });

  it('створюється', () => {
    const fixture = TestBed.createComponent(App);
    expect(fixture.componentInstance).toBeTruthy();
  });

  it('містить шапку з назвою застосунку', () => {
    const fixture = TestBed.createComponent(App);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('app-header')).toBeTruthy();
  });
});
```

Для решти згенерованих `should create`-тестів сторінок і компонентів, які ми не будемо тестувати детально, додайте потрібні провайдери з таблиці. Якщо тест не перевіряє нічого корисного, його можна видалити — краще мати менше тестів, ніж тести, які всі ігнорують.

:::tip[Режим спостереження]
Команда `ng test` без `--watch=false` не завершується: вона стежить за файлами і перезапускає тести після кожного збереження. Під час написання тестів тримайте її відкритою в окремому терміналі — так зворотний зв'язок миттєвий.
:::

### Крок 2. Тести для PriorityLabelPipe

Нагадаємо орієнтовний вигляд пайпа з практичної 4 (якщо ваші підписи інші — підставте їх у тести):

```ts title="src/app/pipes/priority-label-pipe.ts (для довідки)"
@Pipe({ name: 'priorityLabel' })
export class PriorityLabelPipe implements PipeTransform {
  transform(value: Priority | null | undefined): string {
    switch (value) {
      case 'high':
        return 'Високий';
      case 'medium':
        return 'Середній';
      case 'low':
        return 'Низький';
      default:
        return '—';
    }
  }
}
```

Пайп не має залежностей, тому TestBed не потрібен — створюємо його через `new`. Повністю замініть згенерований файл:

```ts title="src/app/pipes/priority-label-pipe.spec.ts"
import { PriorityLabelPipe } from './priority-label-pipe';
import { Priority } from '../models/task';

describe('PriorityLabelPipe', () => {
  const pipe = new PriorityLabelPipe();

  it.each<[Priority, string]>([
    ['low', 'Низький'],
    ['medium', 'Середній'],
    ['high', 'Високий'],
  ])('перетворює «%s» на «%s»', (priority, label) => {
    expect(pipe.transform(priority)).toBe(label);
  });

  it('повертає прочерк для відсутнього значення', () => {
    expect(pipe.transform(undefined)).toBe('—');
    expect(pipe.transform(null)).toBe('—');
  });
});
```

- `it.each` запускає той самий тест для кожного рядка таблиці; `%s` у назві замінюється значеннями — у звіті буде три окремі тести;
- `<[Priority, string]>` — підказка TypeScript про типи рядків таблиці.

Збережіть файл — у терміналі з `ng test` з'являться 4 нові зелені тести.

**Перевірте, що тест справді щось перевіряє.** Тимчасово змініть у пайпі `'Високий'` на `'Високийй'` — тест має впасти з повідомленням `expected 'Високийй' to be 'Високий'`. Поверніть як було. Цей прийом варто робити для кожного нового тесту: тест, який ніколи не падав, міг нічого не перевіряти.

### Крок 3. Тести для валідатора і formatDuration

Валідатор `notInPast` з практичної 6 — звичайна функція, яка приймає контрол:

```ts title="src/app/validators/not-in-past.spec.ts"
import { FormControl } from '@angular/forms';
import { notInPast } from './not-in-past';
import { todayIso } from '../utils/date';

describe('notInPast', () => {
  it('пропускає порожнє значення (за це відповідає required)', () => {
    expect(notInPast(new FormControl(''))).toBeNull();
    expect(notInPast(new FormControl(null))).toBeNull();
  });

  it('пропускає сьогоднішню дату', () => {
    expect(notInPast(new FormControl(todayIso()))).toBeNull();
  });

  it('пропускає дату в майбутньому', () => {
    expect(notInPast(new FormControl('2099-12-31'))).toBeNull();
  });

  it('повертає помилку pastDate для дати в минулому', () => {
    const errors = notInPast(new FormControl('2000-01-01'));
    expect(errors).not.toBeNull();
    expect(errors?.['pastDate']).toBeTruthy();
  });
});
```

Ми не порівнюємо об'єкт помилки повністю через `toEqual`, бо в ньому є поле `today`, яке залежить від дати запуску. Перевіряємо головне — наявність ключа `pastDate`.

Функція `formatDuration` з практичної 12 — ідеальний кандидат для таблиці прикладів:

```ts title="src/app/utils/format-duration.spec.ts"
import { formatDuration } from './format-duration';

const SEC = 1000;
const MIN = 60 * SEC;
const HOUR = 60 * MIN;
const DAY = 24 * HOUR;

describe('formatDuration', () => {
  it.each([
    [0, '00:00:00'],
    [59 * SEC, '00:00:59'],
    [2 * HOUR + 15 * MIN + 9 * SEC, '02:15:09'],
    [DAY - SEC, '23:59:59'],
    [DAY, '1 д'],
    [3 * DAY + 5 * HOUR, '3 д 5 год'],
  ])('formatDuration(%i) → «%s»', (ms, expected) => {
    expect(formatDuration(ms)).toBe(expected);
  });

  it('для від\'ємних значень використовує модуль', () => {
    expect(formatDuration(-90 * SEC)).toBe('00:01:30');
  });
});
```

Зверніть увагу на **межі**: `DAY - SEC` (ще годинник) і рівно `DAY` (уже дні). Помилки «на одиницю» (off-by-one) ховаються саме тут.

### Крок 4. Підготовка TaskCard до тестування: data-testid

Тести не мають ламатися через зміну дизайну — перейменування CSS-класу чи заміну `<span>` на `<strong>`. Тому позначимо ключові елементи картки спеціальними атрибутами `data-testid`, які використовуються **лише** тестами.

Додайте атрибути до **наявних** елементів шаблону картки (ваша розмітка може відрізнятися — головне, щоб атрибути стояли на відповідних елементах):

```html title="src/app/components/task-card/task-card.html (фрагменти)"
<article
  class="task-card"
  data-testid="card"
  [class.done]="task().completed"
  [class.task-card--just-completed]="justCompleted()"
>
  <span class="badge badge--{{ task().priority }}" data-testid="priority">
    {{ task().priority | priorityLabel }}
  </span>

  <h3 class="task-card__title" data-testid="title">{{ task().todo }}</h3>

  <!-- елемент, яким користувач перемикає стан: кнопка або чекбокс -->
  <button type="button" data-testid="toggle" (click)="toggle.emit(task().id)">...</button>

  <button type="button" data-testid="edit" (click)="edit.emit(task())">✏️</button>
  <button type="button" data-testid="remove" (click)="remove.emit(task().id)">🗑️</button>
</article>
```

Якщо стан перемикається чекбоксом з `(change)="toggle.emit(task().id)"`, атрибут ставте на `<input type="checkbox">` — метод `click()` у тесті так само згенерує подію `change`.

### Крок 5. Тести TaskCard: рендер

```ts title="src/app/components/task-card/task-card.spec.ts"
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { vi } from 'vitest';
import { TaskCard } from './task-card';
import { Task } from '../../models/task';

/** Фабрика тестових даних: базове завдання + потрібні зміни */
function makeTask(overrides: Partial<Task> = {}): Task {
  return {
    id: 42,
    todo: 'Написати тести для TaskFlow',
    completed: false,
    userId: 1,
    priority: 'high',
    ...overrides,
  };
}

describe('TaskCard', () => {
  let fixture: ComponentFixture<TaskCard>;
  let el: HTMLElement;

  /** Знайти елемент за data-testid */
  const byTestId = (id: string) => el.querySelector<HTMLElement>(`[data-testid="${id}"]`);

  /** Створити картку з потрібним завданням */
  function render(task: Task = makeTask()): void {
    fixture = TestBed.createComponent(TaskCard);
    fixture.componentRef.setInput('task', task);
    fixture.detectChanges();
    el = fixture.nativeElement;
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TaskCard],
      // routerLink у шаблоні картки потребує роутера; порожні маршрути — достатньо
      providers: [provideRouter([])],
    });
  });

  it('показує текст завдання', () => {
    render();
    expect(byTestId('title')?.textContent).toContain('Написати тести для TaskFlow');
  });

  it('показує підпис пріоритету через PriorityLabelPipe', () => {
    render(makeTask({ priority: 'low' }));
    expect(byTestId('priority')?.textContent?.trim()).toBe('Низький');
  });

  it('не має класу done для активного завдання', () => {
    render(makeTask({ completed: false }));
    expect(byTestId('card')?.classList).not.toContain('done');
  });

  it('додає клас done для виконаного завдання', () => {
    render(makeTask({ completed: true }));
    expect(byTestId('card')?.classList).toContain('done');
  });

  it('оновлює DOM, коли батько передає нове завдання', () => {
    render(makeTask({ todo: 'Старий текст' }));

    fixture.componentRef.setInput('task', makeTask({ todo: 'Новий текст' }));
    fixture.detectChanges();

    expect(byTestId('title')?.textContent).toContain('Новий текст');
  });
});
```

Розберемо прийоми:

- **фабрика `makeTask`** з `overrides` — кожен тест явно показує, *що* в даних для нього важливо (`completed: true`), а решта полів заповнюється автоматично;
- **функція `render`** — ми не створюємо компонент у `beforeEach`, бо різним тестам потрібні різні вхідні дані, а обов'язковий input треба задати до першого `detectChanges()`;
- `textContent?.trim()` — у шаблоні навколо тексту є пробіли й переноси рядків, тому для точного порівняння через `toBe` їх обрізаємо; для `toContain` це не потрібно.

Якщо у вашому шаблоні немає `routerLink`, рядок з `provideRouter([])` нічого не зламає — його можна залишити.

### Крок 6. Тести TaskCard: outputs і ngOnChanges

Додайте в той самий `describe` тести взаємодії:

```ts title="src/app/components/task-card/task-card.spec.ts (додати в describe)"
  it('емітить toggle з id завдання при кліку', () => {
    render();
    const spy = vi.fn();
    fixture.componentInstance.toggle.subscribe(spy);

    byTestId('toggle')!.click();

    expect(spy).toHaveBeenCalledTimes(1);
    expect(spy).toHaveBeenCalledWith(42);
  });

  it('емітить remove з id завдання', () => {
    render();
    const spy = vi.fn();
    fixture.componentInstance.remove.subscribe(spy);

    byTestId('remove')!.click();

    expect(spy).toHaveBeenCalledWith(42);
  });

  it('емітить edit з усім об\'єктом завдання', () => {
    const task = makeTask();
    render(task);
    const spy = vi.fn();
    fixture.componentInstance.edit.subscribe(spy);

    byTestId('edit')!.click();

    expect(spy).toHaveBeenCalledWith(task);
  });

  it('підсвічує картку, коли завдання стало виконаним', () => {
    render(makeTask({ completed: false }));

    fixture.componentRef.setInput('task', makeTask({ completed: true }));
    fixture.detectChanges();

    expect(byTestId('card')?.classList).toContain('task-card--just-completed');
  });
```

Зверніть увагу:

- картка **не змінює** завдання сама — вона лише повідомляє батька. Тому ми перевіряємо не «завдання стало виконаним», а «картка випустила подію `toggle` з правильним `id`». Як батько відреагує — відповідальність `TaskList`;
- останній тест перевіряє логіку `ngOnChanges` з практичної 12 через її **видимий результат** — CSS-клас. Якщо ви реалізували цю логіку через `effect`, тест не зміниться — і саме тому тестувати поведінку краще, ніж реалізацію.

:::caution[Якщо останній тест не проходить]
Якщо ви реалізували «підсвічування» через `effect`, ефект може виконатися під час наступної перевірки змін. Спробуйте замінити `fixture.detectChanges()` на `await fixture.whenStable()` (тест тоді має бути `async`). Якщо підсвічування у вас немає зовсім — видаліть цей тест.
:::

Тимчасово зламайте компонент: замініть у шаблоні `remove.emit(task().id)` на `remove.emit(0)` — відповідний тест має впасти. Поверніть як було.

### Крок 7. Тест DeadlineTimer з фальшивими таймерами

`DeadlineTimer` залежить від двох речей, якими тест не керує: **поточного часу** і **`setInterval`**. Фальшиві таймери Vitest підмінюють обидві: ми фіксуємо «зараз» і «перемотуємо» час миттєво.

```ts title="src/app/components/deadline-timer/deadline-timer.spec.ts"
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { vi } from 'vitest';
import { DeadlineTimer } from './deadline-timer';

describe('DeadlineTimer', () => {
  let fixture: ComponentFixture<DeadlineTimer>;
  let el: HTMLElement;

  function render(deadline: string): void {
    fixture = TestBed.createComponent(DeadlineTimer);
    fixture.componentRef.setInput('deadline', deadline);
    fixture.detectChanges();
    el = fixture.nativeElement;
  }

  const text = () => el.textContent?.trim() ?? '';
  const badge = () => el.querySelector('.deadline')!;

  beforeEach(() => {
    vi.useFakeTimers();
    // «Зараз» — 1 грудня 2026, 23:59:00 за місцевим часом
    vi.setSystemTime(new Date('2026-12-01T23:59:00'));
    TestBed.configureTestingModule({ imports: [DeadlineTimer] });
  });

  afterEach(() => {
    vi.useRealTimers();
  });

  it('показує дні та години для далекого дедлайну', () => {
    render('2026-12-04'); // кінець дня 4 грудня — через 3 д 0 год 0 хв 59 с
    expect(text()).toContain('залишилось 3 д');
    expect(badge().classList).not.toContain('deadline--soon');
  });

  it('показує відлік і клас soon, якщо лишилося менше доби', () => {
    render('2026-12-01');
    expect(text()).toContain('залишилось 00:00:59');
    expect(badge().classList).toContain('deadline--soon');
  });

  it('щосекунди оновлює відлік', () => {
    render('2026-12-01');

    vi.advanceTimersByTime(1000);
    fixture.detectChanges();

    expect(text()).toContain('залишилось 00:00:58');
  });

  it('після дедлайну показує «прострочено» і червоний стан', () => {
    render('2026-12-01');

    vi.advanceTimersByTime(60_000); // пройшла хвилина: 23:59:59 вже позаду
    fixture.detectChanges();

    expect(text()).toContain('прострочено на 00:00:01');
    expect(badge().classList).toContain('deadline--overdue');
  });

  it('зупиняє таймер після знищення компонента', () => {
    render('2026-12-01');
    const timersWhileAlive = vi.getTimerCount(); // серед них — setInterval таймера

    fixture.destroy();

    expect(vi.getTimerCount()).toBeLessThan(timersWhileAlive);
  });
});
```

- `vi.setSystemTime` фіксує результат `Date.now()` і `new Date()`; без цього тест, який проходить сьогодні, впаде завтра;
- `vi.advanceTimersByTime(1000)` миттєво виконує всі колбеки таймерів, що мали спрацювати за секунду, — сигнал `now` оновлюється, а `detectChanges()` переносить зміну в DOM;
- останній тест — **автоматична перевірка на витік пам'яті**, який ми відтворювали вручну на практичній 12: після `fixture.destroy()` кількість активних таймерів має зменшитися, тобто `setInterval` зупинено. Ми не порівнюємо з нулем, бо Angular може мати власні службові таймери (планувальник перевірки змін).

Тимчасово закоментуйте `clearInterval` у `DeadlineTimer` — тест «зупиняє таймер» має впасти. Поверніть.

### Крок 8. TaskService: налаштування HttpTestingController

Нагадаємо орієнтовний вигляд сервісу після практичної 8 (ваш може відрізнятися назвами методів і сигналів — адаптуйте тести під свій код):

```ts title="src/app/services/task.service.ts (для довідки, скорочено)"
@Injectable({ providedIn: 'root' })
export class TaskService {
  private readonly http = inject(HttpClient);
  private readonly apiUrl = 'https://dummyjson.com/todos';

  readonly tasks = signal<Task[]>([]);
  readonly loading = signal(false);
  readonly error = signal<string | null>(null);

  getAll(): Observable<Task[]> {
    return this.http
      .get<TodosResponse>(this.apiUrl, { params: { limit: 20 } })
      .pipe(map((res) => res.todos.map(toTask)));
  }

  create(data: TaskFormValue): Observable<Task> {
    return this.http
      .post<ApiTodo>(`${this.apiUrl}/add`, { todo: data.todo, completed: false, userId: 1 })
      .pipe(map((todo) => ({ ...toTask(todo), priority: data.priority, dueDate: data.dueDate })));
  }

  update(id: number, changes: Partial<Task>): Observable<Task> { /* PUT `${apiUrl}/${id}` */ }
  delete(id: number): Observable<unknown> { /* DELETE `${apiUrl}/${id}` */ }

  load(): void {
    this.loading.set(true);
    this.error.set(null);
    this.getAll().subscribe({
      next: (tasks) => {
        this.tasks.set(tasks);
        this.loading.set(false);
      },
      error: () => {
        this.error.set('Не вдалося завантажити завдання');
        this.loading.set(false);
      },
    });
  }
}
```

Створіть (або повністю замініть) файл тестів сервісу:

```ts title="src/app/services/task.service.spec.ts"
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TaskService } from './task.service';
import { Task } from '../models/task';

const API = 'https://dummyjson.com/todos';

/** Відповідь у форматі DummyJSON */
const apiResponse = {
  todos: [
    { id: 1, todo: 'Do something nice for someone you care about', completed: false, userId: 152 },
    { id: 2, todo: 'Memorize a poem', completed: true, userId: 13 },
  ],
  total: 254,
  skip: 0,
  limit: 2,
};

describe('TaskService', () => {
  let service: TaskService;
  let httpTesting: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting()],
    });
    service = TestBed.inject(TaskService);
    httpTesting = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    // Тест упаде, якщо якийсь запит лишився без відповіді
    httpTesting.verify();
  });

  // тести — у наступних кроках
});
```

- `provideHttpClient()` — справжній `HttpClient`, а `provideHttpClientTesting()` — підміна мережевого рівня на тестовий бекенд. Порядок саме такий;
- `TestBed.inject(TaskService)` — сервіс з `providedIn: 'root'` не треба реєструвати в `providers`, TestBed знайде його сам;
- справжніх запитів до `dummyjson.com` у тестах **немає** — тести працюють навіть без інтернету.

### Крок 9. TaskService: тести запитів

```ts title="src/app/services/task.service.spec.ts (додати в describe)"
  it('getAll() робить GET до /todos і перетворює відповідь на Task[]', () => {
    let result: Task[] | undefined;
    service.getAll().subscribe((tasks) => (result = tasks));

    // Шукаємо за url без параметрів — так тест не залежить від limit/skip
    const req = httpTesting.expectOne((r) => r.url === API);
    expect(req.request.method).toBe('GET');

    req.flush(apiResponse);

    expect(result).toHaveLength(2);
    expect(result![0]).toMatchObject({ id: 1, completed: false });
    expect(result![1].todo).toBe('Memorize a poem');
  });

  it('getAll() додає кожному завданню локальний пріоритет', () => {
    let result: Task[] = [];
    service.getAll().subscribe((tasks) => (result = tasks));

    httpTesting.expectOne((r) => r.url === API).flush(apiResponse);

    for (const task of result) {
      expect(['low', 'medium', 'high']).toContain(task.priority);
    }
  });

  it('create() робить POST до /todos/add з текстом завдання', () => {
    let created: Task | undefined;
    service
      .create({ todo: 'Здати практичну 14', priority: 'high', dueDate: '2026-12-20' })
      .subscribe((task) => (created = task));

    const req = httpTesting.expectOne({ method: 'POST', url: `${API}/add` });
    expect(req.request.body).toMatchObject({ todo: 'Здати практичну 14', completed: false });

    req.flush({ id: 255, todo: 'Здати практичну 14', completed: false, userId: 1 });

    // Локальні поля, яких немає в API, сервіс має зберегти з даних форми
    expect(created).toMatchObject({ id: 255, priority: 'high', dueDate: '2026-12-20' });
  });

  it('delete() робить DELETE до /todos/:id', () => {
    service.delete(7).subscribe();

    const req = httpTesting.expectOne(`${API}/7`);
    expect(req.request.method).toBe('DELETE');
    req.flush({ id: 7, isDeleted: true });
  });
```

- `toMatchObject` перевіряє, що об'єкт **містить** указані поля з такими значеннями; інші поля можуть бути будь-якими. Це зручно, коли сервіс додає поля, які нас у цьому тесті не цікавлять;
- `expectOne({ method, url })` перевіряє одразу метод і адресу;
- форма аргументу `create(...)` має відповідати вашому типу даних форми з практичної 6 (`TaskFormValue` або подібному).

Якщо у вашому сервісі є `update`, напишіть тест для нього самостійно за зразком `create`: метод `PUT`, адреса `${API}/:id`, тіло з переданими змінами.

### Крок 10. TaskService: стан завантаження і помилка

Сигнали `loading` і `error` — частина поведінки, яку бачить користувач (спінер, повідомлення). Їх теж треба тестувати:

```ts title="src/app/services/task.service.spec.ts (додати в describe)"
  it('load() вмикає loading на час запиту і зберігає завдання', () => {
    service.load();
    expect(service.loading()).toBe(true);

    httpTesting.expectOne((r) => r.url === API).flush(apiResponse);

    expect(service.loading()).toBe(false);
    expect(service.tasks()).toHaveLength(2);
    expect(service.error()).toBeNull();
  });

  it('load() записує повідомлення про помилку, якщо сервер відповів 500', () => {
    service.load();

    httpTesting
      .expectOne((r) => r.url === API)
      .flush('Server error', { status: 500, statusText: 'Internal Server Error' });

    expect(service.loading()).toBe(false);
    expect(service.error()).toBeTruthy();
    expect(service.tasks()).toEqual([]);
  });
```

Запустіть тести. Якщо тест помилки «зависає» з повідомленням `verify()` про незакритий запит, перевірте, чи немає у вашому сервісі оператора `retry` — тоді після першої помилки сервіс робить ще один запит, і в тесті треба відповісти помилкою кожному з них (через `httpTesting.match(...)`).

### Крок 11. Покриття коду

Встановіть провайдер покриття для Vitest (одноразово):

```bash
npm install --save-dev @vitest/coverage-v8
```

Запустіть тести з покриттям:

```bash
ng test --coverage --watch=false
```

Наприкінці звіту з'явиться таблиця (значення у вас будуть іншими):

```text
 % Coverage report from v8
--------------------------|---------|----------|---------|---------|
File                      | % Stmts | % Branch | % Funcs | % Lines |
--------------------------|---------|----------|---------|---------|
All files                 |   61.4  |   55.2   |   58.9  |   62.0  |
 components/task-card     |   94.1  |   87.5   |  100    |   94.1  |
 components/task-list     |   38.2  |   20.0   |   30.0  |   39.4  |
 pipes                    |  100    |  100     |  100    |  100    |
 services                 |   81.3  |   75.0   |   70.0  |   82.6  |
 utils                    |  100    |  100     |  100    |  100    |
 validators               |  100    |  100     |  100    |  100    |
--------------------------|---------|----------|---------|---------|
```

Відкрийте HTML-звіт: файл `index.html` у папці `coverage/` в корені проєкту (точний шлях CLI виведе в терміналі). Клацніть на файл `task.service.ts`:

- рядки, підсвічені **червоним**, жодного разу не виконувалися — наприклад, метод `update`, якщо ви не написали для нього тест;
- позначка **«E»** або **«I»** біля `if` означає, що не пройдено гілку else / if;
- число ліворуч від рядка — скільки разів він виконався.

Знайдіть один непокритий фрагмент логіки (не шаблону!) і напишіть для нього тест. Повторіть `ng test --coverage --watch=false` і переконайтеся, що відсоток для цього файлу зріс.

Перевірте, що папку звіту не буде закомічено: у `.gitignore`, створеному CLI, зазвичай уже є рядок `/coverage`. Якщо його немає — додайте:

```bash
echo "/coverage" >> .gitignore
```

:::tip[Скрипти в package.json]
Додайте зручні скрипти, щоб не запам'ятовувати прапорці:

```json title="package.json (фрагмент)"
"scripts": {
  "test": "ng test",
  "test:ci": "ng test --watch=false",
  "coverage": "ng test --coverage --watch=false"
}
```

Тепер достатньо `npm run coverage`.
:::

Зробіть коміт тестів:

```bash
git add .
git commit -m "P14: unit tests for pipe, validator, TaskCard, DeadlineTimer, TaskService"
```

### Крок 12. Production-збірка

```bash
ng build
```

За замовчуванням `ng build` використовує конфігурацію `production`. Звіт виглядає приблизно так:

```text
Initial chunk files   | Names         |  Raw size | Estimated transfer size
main-HG4K2QXA.js      | main          | 248.31 kB |                66.02 kB
styles-5INURTSO.css   | styles        |   2.14 kB |                 0.71 kB

                      | Initial total | 250.45 kB |                66.73 kB

Lazy chunk files      | Names         |  Raw size | Estimated transfer size
chunk-YQ3V5ZKD.js     | stats-page    |   6.92 kB |                 2.31 kB
chunk-ME2WZB7H.js     | lifecycle-lab |   4.10 kB |                 1.52 kB

Application bundle generation complete. [3.912 seconds]
Output location: /.../taskflow/dist/taskflow
```

Що тут видно:

- **Initial chunk files** — те, що браузер завантажує одразу; **Lazy chunk files** — окремі файли для сторінок з `loadComponent` (`/stats`, `/lab`). Вони завантажаться лише під час переходу на ці сторінки — це і є lazy loading, який ми налаштовували на практичній 10;
- хеші в назвах (`main-HG4K2QXA.js`) змінюються при кожній зміні коду — браузер ніколи не візьме застарілий файл з кешу;
- **Estimated transfer size** — розмір після стиснення gzip/brotli, тобто скільки реально передасться мережею.

:::caution[Бюджети]
В `angular.json` задано **бюджети** (budgets) розміру збірки: за замовчуванням попередження при початковому розмірі понад 500 kB і помилка понад 1 MB, а також обмеження на розмір стилів окремого компонента. Якщо збірка впала через бюджет, не піднімайте ліміт навмання — спершу з'ясуйте, що роздуло бандл (велика бібліотека, імпорт зображення в код).
:::

Готові файли лежать у `dist/taskflow/browser/`. Перевірте збірку локально через простий статичний сервер у режимі SPA (`-s` віддає `index.html` для невідомих адрес):

```bash
npx serve -s dist/taskflow/browser
```

Відкрийте адресу з терміналу (зазвичай `http://localhost:3000`), перейдіть на `/tasks/1` і натисніть F5 — сторінка має відкритися. У DevTools → **Network** переконайтеся, що chunk сторінки `/stats` завантажується лише після переходу на неї.

### Крок 13. Деплой. Варіант А: Netlify

1. Створіть файл правила SPA-fallback. Усе, що лежить у `public/`, Angular копіює в корінь збірки без змін:

```text title="public/_redirects"
/*    /index.html    200
```

2. Закомітьте зміни і надішліть їх на GitHub:

```bash
git add .
git commit -m "P14: Netlify SPA redirects"
git switch main
git merge p14-tests
git push
```

3. На [app.netlify.com](https://app.netlify.com): **Add new project → Import an existing project → GitHub** → оберіть репозиторій `taskflow`.
4. Налаштування збірки:

| Поле | Значення |
|---|---|
| Build command | `npm run build` |
| Publish directory | `dist/taskflow/browser` |

5. Натисніть **Deploy**. Через хвилину-дві з'явиться адреса на кшталт `https://taskflow-abc123.netlify.app`. У **Project configuration → Change project name** можна задати зрозумілу назву.

Після цього кожен `git push` у `main` автоматично перезбирає і публікує сайт.

:::tip[Швидкий спосіб без репозиторію]
На сторінці **Projects** у Netlify можна просто перетягнути папку `dist/taskflow/browser` у вікно браузера (Netlify Drop). Файл `_redirects` уже буде всередині — його скопіював `ng build`.
:::

### Крок 14. Деплой. Варіант Б: GitHub Pages

GitHub Pages розміщує сайт за адресою `https://<логін>.github.io/taskflow/` — тобто **не в корені домену**, а в підпапці. Тому Angular треба повідомити базову адресу через `--base-href`, інакше браузер шукатиме `main-....js` у корені домену й отримає 404.

Найпростіше скористатися пакетом `angular-cli-ghpages`, який додає в проєкт команду `ng deploy`:

```bash
ng add angular-cli-ghpages
ng deploy --base-href=/taskflow/
```

Команда збере проєкт, створить у репозиторії гілку `gh-pages` з вмістом збірки і надішле її на GitHub. Далі на GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, гілка `gh-pages`, папка `/ (root)`.

Перевірте, що `--base-href` відповідає **назві репозиторію** з обома слешами: `/taskflow/`. Якщо репозиторій називається інакше, підставте свою назву.

GitHub Pages не підтримує правил переписування адрес. `angular-cli-ghpages` обходить це: копіює `index.html` у `404.html`, тож на невідомій адресі GitHub віддасть ваш застосунок, і роутер покаже потрібну сторінку (технічно зі статусом 404, але для навчального проєкту це прийнятно).

:::note[Альтернатива — HashLocation]
Інший спосіб для хостингів без SPA-fallback — адреси з решіткою: `https://.../taskflow/#/tasks/5`. Для цього в `app.config.ts` додайте `withHashLocation()` у `provideRouter(routes, withComponentInputBinding(), withHashLocation())`. Сервер завжди отримує запит лише до `index.html`, а частину після `#` обробляє роутер. Недолік — менш охайні адреси.
:::

### Крок 15. Перевірка опублікованого застосунку

Відкрийте опубліковану адресу і пройдіть чекліст:

| Перевірка | Очікуваний результат |
|---|---|
| Головна сторінка відкривається | Список завдань завантажився з DummyJSON |
| Перехід на `/tasks/5` і F5 | Сторінка завдання, а не 404 хостингу |
| Неіснуюча адреса `/abc` | Ваша сторінка 404 з маршруту `**` |
| Перехід на `/stats` | Chunk завантажується лише в цей момент (Network) |
| Форма `/tasks/new` | Валідація працює, гард питає про незбережені зміни |
| Консоль браузера | Немає помилок; журнал хуків вимкнено (`LOG_HOOKS = false`) |
| Lighthouse (DevTools) | Performance і Accessibility — не нижче 80 |

### Крок 16. README і завершення модуля

Оновіть `README.md` у корені проєкту (замініть згенерований CLI текст):

```text title="README.md"
# TaskFlow

Трекер завдань на Angular — навчальний проєкт модуля «Angular».

Демо: https://taskflow-abc123.netlify.app

## Можливості
- список завдань з DummyJSON, фільтр «усі / активні / виконані»;
- додавання та редагування завдання в реактивній формі з валідацією;
- сторінки завдання, статистики (lazy loading), «Про застосунок», 404;
- таймер дедлайну, годинник, підсвічування простроченого;
- unit-тести (Vitest): пайп, валідатор, компоненти, сервіс з HttpTestingController.

## Технології
Angular 20+ (standalone-компоненти, сигнали, новий контроль потоку), Angular Router,
HttpClient, Reactive Forms, SCSS, Vitest.

## Запуск
npm install
npm start          # ng serve, http://localhost:4200
npm test           # тести в режимі спостереження
npm run coverage   # тести з покриттям
npm run build      # production-збірка в dist/taskflow/browser
```

Фінальний коміт:

```bash
git add .
git commit -m "P14: README, deploy"
git push
```

Підсумок модуля — що з'явилося в TaskFlow на кожній практичній:

| Практична | Що додали | Ключові можливості Angular |
|---|---|---|
| 2 | Проєкт, `Header`, `TaskCard`, `TaskList` | Angular CLI, standalone-компоненти, `input()` |
| 4 | Фільтр, пайпи, директива | Зв'язування даних, `@if` / `@for`, `signal`, `computed`, власні пайп і директива |
| 6 | Форма додавання й редагування | Reactive Forms, валідатори, `ngModel` |
| 8 | `TaskService`, робота з API | DI, `inject()`, `HttpClient`, інтерцептор, RxJS |
| 10 | Сторінки й навігація | Router, параметри як `input()`, lazy loading, гард |
| 12 | Годинник, таймер дедлайну | Хуки життєвого циклу, `DestroyRef`, `afterNextRender`, `effect` |
| 14 | Тести і деплой | Vitest, TestBed, `HttpTestingController`, `ng build` |

**Результат роботи:** TaskFlow покрито unit-тестами (усі зелені, `ng test --watch=false` завершується без помилок), є звіт покриття, а застосунок опубліковано за публічною адресою. Нові файли тестів:

```text
src/app/
├── app.spec.ts
├── components/
│   ├── deadline-timer/deadline-timer.spec.ts
│   └── task-card/task-card.spec.ts
├── pipes/priority-label-pipe.spec.ts
├── services/task.service.spec.ts
├── utils/format-duration.spec.ts
└── validators/not-in-past.spec.ts
```

## Завдання для самостійного виконання

1. ★ Напишіть тест для методу `update` у `TaskService`: метод `PUT`, адреса `/todos/:id`, тіло містить передані зміни.
2. ★ Напишіть тести для `Clock` з практичної 12: з фальшивими таймерами перевірте, що через 2 секунди час у DOM змінився на 2 секунди.
3. ★★ Протестуйте `TaskList` з **моком** `TaskService` (`{ provide: TaskService, useValue: { tasks: signal([...]), load: vi.fn(), ... } }`): кількість карток у DOM, робота фільтра «Виконані», виклик `load()` під час створення.
4. ★★ Протестуйте директиву `HighlightOverdue`: створіть у тесті маленький хост-компонент `@Component({ imports: [HighlightOverdue], template: '<div [appHighlightOverdue]="date"></div>' })` і перевірте стилі/клас для простроченої та майбутньої дати (селектор і input підставте свої).
5. ★★ Протестуйте гард `canDeactivate`: підмініть `window.confirm` через `vi.spyOn(window, 'confirm').mockReturnValue(false)` і перевірте, що гард повертає `false` для форми з незбереженими змінами і `true` — без змін.
6. ★★★ Налаштуйте GitHub Actions: при кожному push запускати `npm ci` і `npm run test:ci`; додайте бейдж статусу у README.

## Контрольні питання

1. Чому згенеровані CLI тести почали падати? Назвіть три типові помилки і способи їх виправлення.
2. Коли для тесту не потрібен TestBed? Наведіть приклади з цієї роботи.
3. Навіщо задавати `input.required()` до першого `detectChanges()`? Яким методом це робиться?
4. Як перевірити, що компонент випустив подію через `output()`?
5. Навіщо атрибути `data-testid`? Чим вони кращі за пошук за CSS-класами?
6. Що роблять `vi.useFakeTimers()`, `vi.setSystemTime()` і `vi.advanceTimersByTime()`? Чому тести з датами без них ненадійні?
7. Опишіть кроки тесту HTTP-запиту з `HttpTestingController`. Що станеться, якщо не викликати `flush` для запиту?
8. Чим `toMatchObject` відрізняється від `toEqual`?
9. Що показують метрики Statements і Branches? Як знайти непокритий код у HTML-звіті?
10. Що створює `ng build` і де лежить результат? Чим initial chunk відрізняється від lazy chunk?
11. Що таке SPA-fallback і як його налаштувати на Netlify і GitHub Pages? Навіщо `--base-href` для GitHub Pages?

## Домашнє завдання

1. Якщо не встигли на парі — завершіть кроки 1–16: усі тести зелені, застосунок опубліковано.
2. Виконайте самостійні завдання ★ (обидва) і щонайменше одне ★★.
3. Доведіть покриття файлів `pipes/`, `validators/`, `utils/` і `services/` до 80 % і вище (за Lines). Решту файлів — на ваш розсуд.
4. Підготуйтеся до захисту проєкту: будьте готові за 3–5 хвилин показати опублікований TaskFlow, пояснити структуру проєкту, роботу `TaskService` і маршрутів, запустити тести й показати звіт покриття.

## Що здати

- Посилання на GitHub-репозиторій `taskflow` з тестами, оновленим README і чистою історією комітів.
- Посилання на опублікований застосунок (Netlify або GitHub Pages).
- Скриншот термінала з успішним прогоном `ng test --watch=false` (усі тести зелені).
- Скриншот таблиці покриття або HTML-звіту `coverage/`.
- Відповіді на контрольні питання.
