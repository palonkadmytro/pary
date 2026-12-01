---
title: "Життєвий цикл компонентів"
description: "Етапи життя компонента Angular від створення до знищення: конструктор і ngOnInit, ngOnChanges, хуки вмісту й представлення, ngOnDestroy і DestroyRef, afterNextRender і afterEveryRender, зв'язок хуків з виявленням змін (zone.js, zoneless, OnPush) і заміна класичних хуків сигналами — computed, effect, linkedSignal."
type: lecture
pair: 11
topic: 108
---

## Мета заняття

- Зрозуміти, з яких етапів складається життя компонента і що їх запускає.
- Знати всі хуки життєвого циклу (lifecycle hooks) Angular, порядок їх виклику і типові задачі для кожного.
- Розрізняти роль конструктора і `ngOnInit`; знати, коли доступні входи (inputs), вміст (content) і представлення (view) компонента.
- Вміти правильно звільняти ресурси: `ngOnDestroy`, `DestroyRef`, `takeUntilDestroyed`, і розпізнавати витоки пам'яті (memory leaks).
- Працювати з DOM після рендеру через `afterNextRender` і `afterEveryRender`.
- Розуміти зв'язок хуків з механізмом виявлення змін (change detection): zone.js, zoneless, `OnPush`.
- Знати, які класичні хуки в сучасному Angular замінюються сигналами (`computed`, `effect`, `linkedSignal`), і порівнювати їх з `useEffect` у React.

## План лекції

1. Що таке життєвий цикл компонента.
2. Огляд хуків і порядок їх виклику.
3. Конструктор і `ngOnInit`.
4. `ngOnChanges`: реакція на зміну входів.
5. `ngDoCheck`: власна перевірка змін.
6. Вміст і представлення: `ngAfterContentInit`, `ngAfterViewInit` та їхні `...Checked`.
7. `ngOnDestroy`, `DestroyRef` і витоки пам'яті.
8. `afterNextRender` і `afterEveryRender`.
9. Хуки і виявлення змін: zone.js, zoneless, `OnPush`.
10. Сигнали замість хуків.
11. Хуки в директивах і сервісах. Порівняння з React.

Приклад для лекції — дашборд служби підтримки: віджет чату з оновленням через WebSocket, графік звернень на основі сторонньої бібліотеки, картки операторів зі статусом «онлайн».

## 1. Що таке життєвий цикл компонента

Компонент Angular — це не просто клас: фреймворк сам вирішує, **коли** створити його екземпляр, коли відобразити шаблон, коли оновити DOM і коли знищити компонент. Ця послідовність етапів називається **життєвим циклом** (lifecycle):

```text
  Створення                Оновлення (багато разів)             Знищення
┌───────────┐   ┌──────────────────────────────────────┐   ┌─────────────┐
│ constructor│──►│ входи встановлено → перша перевірка   │──►│ ngOnDestroy │
│            │   │ → рендер шаблону → DOM               │   │             │
└───────────┘   │ ↺ кожна наступна перевірка змін       │   └─────────────┘
                └──────────────────────────────────────┘
```

Що запускає кожен етап:

| Етап | Що його запускає | Приклад у TaskFlow |
|---|---|---|
| Створення | Компонент з'явився в шаблоні: `@if` став істинним, новий елемент у `@for`, перехід на маршрут | Відкрили `/tasks/5` — створено `TaskDetailsPage` |
| Оновлення | Змінився вхід, сигнал, сталася подія, завершився HTTP-запит | Позначили завдання виконаним — оновлено `TaskCard` |
| Знищення | `@if` став хибним, елемент зник з масиву `@for`, перехід на інший маршрут | Пішли на `/about` — `TaskDetailsPage` знищено |

На кожному етапі Angular викликає **хуки** — методи зі строго визначеними назвами. Якщо клас містить такий метод, фреймворк викличе його у відповідний момент. Для кожного хука є однойменний інтерфейс (`OnInit`, `OnDestroy`, `OnChanges`…): він не обов'язковий, але допомагає TypeScript перевірити, що назву методу написано правильно.

```ts
import { Component, OnDestroy, OnInit } from '@angular/core';

@Component({ selector: 'app-chat-widget', template: `...` })
export class ChatWidget implements OnInit, OnDestroy {
  ngOnInit(): void {
    console.log('Чат створено і входи встановлено');
  }

  ngOnDestroy(): void {
    console.log('Чат знищено');
  }
}
```

:::caution[Помилка в назві — тиха помилка]
Якщо написати `ngOninit()` (з малою `i`) без `implements OnInit`, Angular просто не викличе метод — і ніякої помилки ви не побачите. З `implements OnInit` TypeScript одразу підкаже, що клас не реалізує інтерфейс.
:::

## 2. Огляд хуків і порядок їх виклику

| Хук | Коли викликається | Скільки разів | Типове застосування |
|---|---|---|---|
| `constructor` | Створення екземпляра класу | 1 | `inject()`, створення сигналів, `effect` |
| `ngOnChanges(changes)` | Перед `ngOnInit` і щоразу, коли батько передав нове значення входу | 0…N | Реакція на зміну входів (класичний спосіб) |
| `ngOnInit()` | Після першого встановлення входів | 1 | Ініціалізація, що залежить від входів; підписки |
| `ngDoCheck()` | Під час кожної перевірки змін | N | Власне виявлення змін (рідко) |
| `ngAfterContentInit()` | Після першої обробки вмісту `<ng-content>` | 1 | Робота з `contentChild` / `contentChildren` |
| `ngAfterContentChecked()` | Після кожної перевірки вмісту | N | Рідко |
| `ngAfterViewInit()` | Після першого рендеру власного шаблону і дочірніх компонентів | 1 | Робота з `viewChild`, DOM-елементами |
| `ngAfterViewChecked()` | Після кожної перевірки представлення | N | Рідко |
| `ngOnDestroy()` | Перед знищенням | 1 | Звільнення ресурсів |

Порядок першого проходу:

```text
constructor
   │
   ▼
ngOnChanges ──► ngOnInit ──► ngDoCheck ──► ngAfterContentInit ──► ngAfterContentChecked
   (якщо є входи)                                                         │
                                                                          ▼
                                          ngAfterViewInit ◄───────────────┘
                                                │
                                                ▼
                                          ngAfterViewChecked
```

Кожна наступна перевірка змін:

```text
ngOnChanges (лише якщо змінився вхід) ──► ngDoCheck ──► ngAfterContentChecked ──► ngAfterViewChecked
```

І наостанок — `ngOnDestroy`.

Щоб запам'ятати порядок: спочатку компонент **отримує дані** (`OnChanges`, `OnInit`), потім Angular обробляє **вміст, переданий батьком** (`Content`), і лише потім — **власний шаблон** компонента (`View`). Дочірні компоненти проходять свій цикл під час рендеру представлення батька, тому `ngAfterViewInit` батька викликається **після** того, як усі діти пройшли власні `ngAfterViewInit`.

На практичній 12 ви побачите цей порядок у консолі на компоненті-«лабораторії», що логує кожен хук.

## 3. Конструктор і ngOnInit

### Що можна робити в конструкторі

Конструктор — звичайний конструктор класу TypeScript. Angular викликає його, створюючи екземпляр, **до** того, як батько передав входи. У конструкторі (і в ініціалізаторах полів) доступний **контекст ін'єкції** (injection context), тому саме тут:

- отримують залежності через `inject()`;
- створюють сигнали і `computed`;
- реєструють `effect`, `afterNextRender`, `DestroyRef.onDestroy`, `takeUntilDestroyed()` — усі ці функції вимагають контексту ін'єкції.

```ts
export class OperatorCard {
  private statusService = inject(StatusService);   // ✅ залежність

  operator = input.required<Operator>();
  initials = computed(() =>                         // ✅ похідне значення
    this.operator().name.split(' ').map((p) => p[0]).join(''),
  );

  constructor() {
    console.log(this.operator());                   // ❌ помилка: вхід ще не встановлено
  }
}
```

Спроба прочитати обов'язковий вхід `input.required()` у конструкторі завершиться помилкою (NG0950): значення від батька ще немає. Необов'язковий `input()` поверне значення за замовчуванням, а не те, яке передасть батько.

### ngOnInit — «входи готові»

`ngOnInit` викликається **один раз**, коли входи вже встановлені. Це класичне місце для коду, який залежить від входів: завантаження даних за `id`, підписка на потік повідомлень конкретного чату тощо.

```ts
export class ChatWidget implements OnInit {
  private chat = inject(ChatService);
  roomId = input.required<string>();
  messages = signal<Message[]>([]);

  ngOnInit(): void {
    // Тут roomId() уже має значення від батька
    this.chat.history(this.roomId()).subscribe((list) => this.messages.set(list));
  }
}
```

| | Конструктор | `ngOnInit` |
|---|---|---|
| Хто викликає | JavaScript (`new`), ініційований Angular | Angular |
| Входи | Ще не встановлені | Встановлені |
| Контекст ін'єкції | Є | **Немає** (`inject()` викликати не можна) |
| Шаблон і DOM | Ще не відрендерені | Ще не відрендерені |
| Для чого | Залежності, сигнали, `effect`, реєстрація очищення | Логіка, що залежить від входів |

:::tip[Чому не робити запити в конструкторі]
Технічно HTTP-запит можна запустити і в конструкторі, якщо він не залежить від входів (наприклад, загальний список у сторінці). Але домовленість Angular — тримати конструктор «легким»: лише залежності й оголошення, а дії — в `ngOnInit` або реактивно через сигнали. Так компонент простіше тестувати: створення екземпляра в тесті не запускає запитів.
:::

Зверніть увагу: `ngOnInit` викликається **один раз**. Якщо вхід `roomId` потім зміниться (батько переключив кімнату), код у `ngOnInit` не повториться — це та сама проблема, що й з параметром маршруту на лекції 9. Для реакції на зміни потрібен `ngOnChanges` або сигнали.

## 4. ngOnChanges: реакція на зміну входів

`ngOnChanges` викликається **перед** `ngOnInit` і потім щоразу, коли батько передає **нове** значення хоча б одного входу. Метод отримує об'єкт `SimpleChanges` — словник, де ключ — назва входу, а значення — об'єкт `SimpleChange`:

```ts
import { Component, OnChanges, SimpleChanges, input } from '@angular/core';

export class ChatWidget implements OnChanges {
  roomId = input.required<string>();
  muted = input(false);

  ngOnChanges(changes: SimpleChanges): void {
    const room = changes['roomId'];
    if (room) {
      console.log(`Кімната: ${room.previousValue} → ${room.currentValue}`);
      if (!room.firstChange) {
        this.reconnect(room.currentValue);   // перший раз підключить ngOnInit
      }
    }
  }

  private reconnect(roomId: string) { /* ... */ }
}
```

| Поле `SimpleChange` | Значення |
|---|---|
| `previousValue` | Попереднє значення (при першому виклику — `undefined`) |
| `currentValue` | Нове значення |
| `firstChange` | `true` при першому виклику (до `ngOnInit`) |
| `isFirstChange()` | Те саме, але метод |

Важливі деталі:

- `ngOnChanges` спрацьовує лише на зміни, що прийшли **через зв'язування в шаблоні батька**. Якщо компонент сам змінює своє поле або сигнал — хук не викликається.
- Angular порівнює значення **за посиланням** (`===`). Якщо батько змінив властивість наявного об'єкта (`operator.status = 'offline'`), посилання те саме, і `ngOnChanges` **не** спрацює. Звідси правило, знайоме з React: дані змінюємо незмінним способом — створюємо новий об'єкт `{ ...operator, status: 'offline' }`.
- Хук працює і з класичними входами `@Input()`, і з сигнальними `input()`. Але для сигнальних входів зазвичай зручніше `computed` або `effect` (розділ 10).

## 5. ngDoCheck: власна перевірка змін

`ngDoCheck` викликається під час **кожної** перевірки змін компонента, навіть якщо входи не змінилися. Він потрібен у рідкісних випадках, коли стандартного порівняння за посиланням недостатньо: наприклад, батько мутує масив, і ви не можете змінити його код.

```ts
export class LegacyList implements DoCheck {
  @Input() items: string[] = [];
  private lastLength = 0;

  ngDoCheck(): void {
    if (this.items.length !== this.lastLength) {
      this.lastLength = this.items.length;
      console.log('Кількість елементів змінилася');
    }
  }
}
```

:::danger[ngDoCheck і продуктивність]
У застосунку на zone.js перевірка змін відбувається після **кожного** кліку, натискання клавіші, таймера чи HTTP-відповіді, тож `ngDoCheck` (і `ngAfter...Checked`) може викликатися десятки разів на секунду. Будь-яка важка логіка в ньому сповільнює весь інтерфейс. У новому коді цей хук майже не потрібен: сигнали самі повідомляють Angular, що змінилося.
:::

## 6. Вміст і представлення

### Content і View — у чому різниця

Компонент має дві «частини» дерева:

- **представлення** (view) — те, що описано у **власному** шаблоні компонента;
- **вміст** (content) — те, що **батько** поклав між тегами компонента і що відображається через `<ng-content>` (проєкція вмісту, content projection; аналог `children` у React).

```ts title="widget-panel.ts"
@Component({
  selector: 'app-widget-panel',
  template: `
    <section class="panel">
      <header #panelHeader>{{ title() }}</header>   <!-- view -->
      <ng-content />                                 <!-- сюди потрапляє content -->
    </section>
  `,
})
export class WidgetPanel {
  title = input('');
}
```

```html title="dashboard.html"
<app-widget-panel title="Звернення за тиждень">
  <app-tickets-chart />          <!-- content для WidgetPanel -->
</app-widget-panel>
```

Для доступу до елементів використовують **запити** (queries). У сучасному Angular це функції, що повертають сигнали:

| Запит | Шукає в | Приклад |
|---|---|---|
| `viewChild('ref')`, `viewChild(Type)` | Власному шаблоні | `header = viewChild<ElementRef>('panelHeader')` |
| `viewChildren(Type)` | Власному шаблоні (усі) | `cards = viewChildren(OperatorCard)` |
| `contentChild(Type)` | Вмісті від батька | `chart = contentChild(TicketsChart)` |
| `contentChildren(Type)` | Вмісті від батька (усі) | `tabs = contentChildren(Tab)` |

Варіант `viewChild.required(...)` гарантує, що елемент існує, і має тип без `undefined`.

### ngAfterContentInit і ngAfterViewInit

- `ngAfterContentInit` — вміст від батька вже оброблено: результати `contentChild` / `contentChildren` готові.
- `ngAfterViewInit` — власний шаблон і всі дочірні компоненти відрендерено: результати `viewChild` готові, DOM-елементи існують.

```ts
export class TicketsChart implements AfterViewInit, OnDestroy {
  private canvas = viewChild.required<ElementRef<HTMLCanvasElement>>('canvas');
  private chart?: ExternalChart;

  ngAfterViewInit(): void {
    // Стороння бібліотека потребує реального DOM-елемента
    this.chart = new ExternalChart(this.canvas().nativeElement, { type: 'line' });
  }

  ngOnDestroy(): void {
    this.chart?.destroy();   // бібліотека теж має прибрати за собою
  }
}
```

Сигнальні запити оновлюються автоматично, тому їх можна читати й у `computed` / `effect` — значення стане доступним, щойно елемент з'явиться в DOM.

### Помилка ExpressionChangedAfterItHasBeenChecked

У режимі розробки Angular після кожної перевірки змін робить **другу, контрольну** перевірку і порівнює значення в шаблоні. Якщо значення змінилося між ними, ви побачите помилку **NG0100: ExpressionChangedAfterItHasBeenCheckedError**.

Типова причина — зміна стану, що відображається в шаблоні, всередині `ngAfterViewInit` або `ngAfterViewChecked`:

```ts
ngAfterViewInit(): void {
  // ❌ шаблон уже перевірено, а ми змінюємо значення, яке в ньому показано
  this.panelHeight = this.panel().nativeElement.offsetHeight;
}
```

Як виправити: обчислювати значення раніше (в `ngOnInit` або через `computed`), а якщо воно справді залежить від розмірів DOM — записувати його в **сигнал**: зміна сигналу коректно запланує ще одну перевірку. Ще краще — використати `afterNextRender` (розділ 8). У production-режимі контрольної перевірки немає, але сама проблема (інтерфейс показує застарілі дані) нікуди не дівається.

## 7. ngOnDestroy, DestroyRef і витоки пам'яті

### Навіщо прибирати за собою

Коли компонент знищується, Angular видаляє його DOM і перестає з ним працювати. Але деякі ресурси живуть **поза** компонентом і самі не зникнуть:

| Ресурс | Що станеться без очищення |
|---|---|
| `setInterval`, `setTimeout` | Таймер продовжить працювати і звертатися до знищеного компонента |
| Підписка на «нескінченний» `Observable` (`interval`, WebSocket, події сервісу) | Обробник викликатиметься вічно; компонент не буде зібраний збирачем сміття |
| `addEventListener` на `window` / `document` | Обробник залишиться назавжди |
| Сторонні бібліотеки (графіки, карти, редактори) | Не звільнять пам'ять, canvas, обробники |
| Відкрите з'єднання (WebSocket, EventSource) | Залишиться відкритим |

Такий «забутий» ресурс утримує посилання на компонент, і збирач сміття (garbage collector) не може звільнити пам'ять — це **витік пам'яті**. Користувач переходить між сторінками, кожен візит створює новий таймер, і через годину вкладка сповільнюється.

:::note[А HTTP-запити?]
Підписка на `HttpClient` завершується сама після отримання відповіді, тому витоку не буде. Але якщо компонент знищено до відповіді, обробник однаково виконається. Тому для запитів, результат яких більше не потрібен, підписку теж варто скасовувати — це робить `takeUntilDestroyed()` або `toSignal()`.
:::

### Класичний спосіб: ngOnDestroy

```ts
export class OnlineClock implements OnInit, OnDestroy {
  now = signal(new Date());
  private timerId?: ReturnType<typeof setInterval>;

  ngOnInit(): void {
    this.timerId = setInterval(() => this.now.set(new Date()), 1000);
  }

  ngOnDestroy(): void {
    clearInterval(this.timerId);
  }
}
```

Недолік — код однієї задачі розкиданий по двох методах: запуск в одному місці, зупинка в іншому. Якщо ресурсів кілька, легко щось забути.

### DestroyRef: очищення поруч із запуском

`DestroyRef` — сервіс, що дозволяє зареєструвати функцію очищення **в тому самому місці**, де ресурс створено:

```ts
import { Component, DestroyRef, inject, signal } from '@angular/core';

export class OnlineClock {
  now = signal(new Date());

  constructor() {
    const id = setInterval(() => this.now.set(new Date()), 1000);
    inject(DestroyRef).onDestroy(() => clearInterval(id));
  }
}
```

`DestroyRef` можна передати і в допоміжну функцію — так очищення інкапсулюється разом із ресурсом:

```ts
export function listenWindow(event: string, handler: (e: Event) => void): void {
  window.addEventListener(event, handler);
  inject(DestroyRef).onDestroy(() => window.removeEventListener(event, handler));
}

// У будь-якому компоненті (у конструкторі):
listenWindow('online', () => this.isOnline.set(true));
```

### takeUntilDestroyed і toSignal для RxJS

Для `Observable` є оператор `takeUntilDestroyed()` з `@angular/core/rxjs-interop`: він завершує потік у момент знищення компонента.

```ts
import { takeUntilDestroyed, toSignal } from '@angular/core/rxjs-interop';
import { interval, map } from 'rxjs';

export class ChatWidget {
  private chat = inject(ChatService);

  constructor() {
    this.chat.newMessages$
      .pipe(takeUntilDestroyed())           // у конструкторі — без аргументів
      .subscribe((m) => this.messages.update((list) => [...list, m]));
  }

  // Ще простіше: toSignal сам відпишеться при знищенні
  now = toSignal(interval(1000).pipe(map(() => new Date())), { initialValue: new Date() });
}
```

Поза контекстом ін'єкції (наприклад, у методі, що викликається по кліку) `takeUntilDestroyed` потребує явного `DestroyRef`:

```ts
private destroyRef = inject(DestroyRef);

startPolling(): void {
  interval(5000).pipe(takeUntilDestroyed(this.destroyRef)).subscribe(() => this.refresh());
}
```

| Спосіб | Коли використовувати |
|---|---|
| `ngOnDestroy` | Наявний код; потрібно щось зробити саме в момент знищення |
| `DestroyRef.onDestroy` | Таймери, обробники подій, сторонні бібліотеки — очищення поруч із запуском |
| `takeUntilDestroyed()` | Підписки на `Observable` |
| `toSignal()` | Потрібне значення з `Observable` для шаблону — підписка й відписка автоматичні |

## 8. afterNextRender і afterEveryRender

Іноді потрібно працювати з DOM **після того, як Angular оновив його**: виміряти розмір елемента, встановити фокус, ініціалізувати сторонню бібліотеку, прокрутити список чату донизу. Для цього є дві функції, які реєструють у конструкторі:

| Функція | Коли виконується |
|---|---|
| `afterNextRender(fn)` | **Один раз** — після найближчого рендеру |
| `afterEveryRender(fn)` | Після **кожного** рендеру застосунку |

```ts
import { Component, ElementRef, afterNextRender, afterEveryRender, viewChild } from '@angular/core';

export class ChatWidget {
  private input = viewChild.required<ElementRef<HTMLInputElement>>('messageInput');
  private list = viewChild.required<ElementRef<HTMLElement>>('messageList');

  constructor() {
    // Автофокус на полі введення — один раз
    afterNextRender(() => this.input().nativeElement.focus());

    // Після кожного оновлення — прокрутити чат донизу
    afterEveryRender(() => {
      const el = this.list().nativeElement;
      el.scrollTop = el.scrollHeight;
    });
  }
}
```

Чим вони кращі за `ngAfterViewInit`:

- **Працюють лише в браузері.** При серверному рендерингу (SSR) немає `window` і реального DOM; код у `ngAfterViewInit` там виконається і впаде, а `afterNextRender` на сервері просто не викликається.
- **Виконуються після оновлення DOM усього застосунку**, а не лише одного компонента, тому виміри розмірів точні.
- **Фази читання і запису.** Можна розділити читання DOM і запис у DOM, щоб браузер не перераховував розмітку зайвий раз (layout thrashing):

```ts
afterNextRender({
  earlyRead: () => this.list().nativeElement.scrollHeight,   // спочатку прочитати
  write: (height) => {                                        // потім записати
    this.list().nativeElement.style.minHeight = `${height}px`;
  },
});
```

:::caution[afterEveryRender — дорогий хук]
`afterEveryRender` викликається після рендеру **всього** застосунку, а не лише вашого компонента. Тримайте в ньому мінімум коду і по можливості використовуйте `afterNextRender` або `effect`.
:::

:::note[Стара назва]
В Angular до версії 20 функція `afterEveryRender` називалася `afterRender`. Ви можете зустріти стару назву в статтях і відповідях на форумах.
:::

## 9. Хуки і виявлення змін

### Що таке виявлення змін

**Виявлення змін** (change detection) — механізм, яким Angular дізнається, що дані змінилися, і оновлює DOM. Хуки `ngDoCheck`, `ngAfterContentChecked` і `ngAfterViewChecked` — це, по суті, «гачки» в цей процес, тому важливо розуміти, коли він запускається.

### Zone.js — історичний підхід

Протягом багатьох років Angular використовував бібліотеку **zone.js**. Вона «обгортає» асинхронні API браузера (`setTimeout`, `addEventListener`, `fetch`, `Promise`) і після кожної асинхронної події повідомляє Angular: «щось могло змінитися». Тоді Angular перевіряє **усе дерево компонентів** згори донизу.

Плюс — усе працює «магічно», навіть якщо змінити звичайне поле класу. Мінус — багато зайвих перевірок і, відповідно, викликів `...Checked`-хуків.

### Zoneless — сучасний підхід

Сигнали точно знають, де і що змінилося. Тому в Angular з'явився режим **без zone.js** (zoneless): перевірку запускають лише конкретні причини — зміна сигналу, прочитаного в шаблоні, подія в шаблоні (`(click)`), `markForCheck()`, оновлення входу.

```ts title="src/app/app.config.ts (фрагмент)"
import { provideZonelessChangeDetection } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection(), /* ... */],
};
```

Цей режим стабільний з Angular 20.2, а в нових проєктах Angular 21 він увімкнений за замовчуванням. Наслідок для вас: стан, що відображається в шаблоні, тримайте **в сигналах**. Якщо змінити звичайне поле класу в `setTimeout`, у zoneless-застосунку екран може не оновитися.

### Стратегія OnPush

Для окремого компонента можна вказати стратегію `OnPush`: Angular перевірятиме його лише тоді, коли змінився вхід (за посиланням), відбулася подія в його шаблоні або змінився сигнал, прочитаний у шаблоні.

```ts
@Component({
  selector: 'app-operator-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './operator-card.html',
})
export class OperatorCard { /* ... */ }
```

| | Default + zone.js | `OnPush` | Zoneless + сигнали |
|---|---|---|---|
| Коли перевіряється компонент | Після будь-якої асинхронної події | Лише при зміні входу, події в шаблоні, сигналу | Лише коли є конкретна причина |
| Мутація поля класу | Видно на екрані | Може бути не видно | Може бути не видно |
| `ngDoCheck` / `...Checked` | Дуже часто | Рідше | Рідше |
| Вимоги до коду | Мінімальні | Незмінні дані | Стан у сигналах |

Висновок: чим більше стану в сигналах, тим рідше виконуються перевірки, тим менше значення мають «часті» хуки — і тим менше їх потрібно писати.

## 10. Сигнали замість хуків

Більшість задач, для яких раніше писали хуки, у сучасному Angular розв'язуються реактивно — оголошенням залежностей між сигналами.

### computed замість ngOnChanges для похідних даних

```ts
// Класичний спосіб
export class OperatorCard implements OnChanges {
  @Input() operator!: Operator;
  statusLabel = '';

  ngOnChanges(): void {
    this.statusLabel = this.operator.online ? 'Онлайн' : 'Не в мережі';
  }
}

// Сучасний спосіб
export class OperatorCard {
  operator = input.required<Operator>();
  statusLabel = computed(() => (this.operator().online ? 'Онлайн' : 'Не в мережі'));
}
```

`computed` не треба синхронізувати вручну: він перераховується, лише коли змінився прочитаний сигнал, і кешує результат.

### effect замість ngOnInit + ngOnChanges + ngOnDestroy для побічних ефектів

**Ефект** (`effect`) — функція, яка виконується щонайменше один раз і перезапускається щоразу, коли змінюється будь-який прочитаний у ній сигнал. Вона підходить для **побічних ефектів** (side effects): синхронізації з `localStorage`, логування, ручної роботи з DOM або сторонньою бібліотекою.

```ts
export class ChatWidget {
  private chat = inject(ChatService);
  roomId = input.required<string>();

  constructor() {
    effect((onCleanup) => {
      const room = this.roomId();               // залежність
      const connection = this.chat.connect(room);

      // Виконається перед наступним запуском ефекту (зміна кімнати)
      // і під час знищення компонента
      onCleanup(() => connection.close());
    });
  }
}
```

Один `effect` замінив три хуки: підключення при першому значенні (`ngOnInit`), перепідключення при зміні входу (`ngOnChanges`) і відключення при знищенні (`ngOnDestroy`). Ефект, створений у компоненті, автоматично знищується разом із ним.

:::caution[Не використовуйте effect для обчислення значень]
Якщо ефект лише записує в один сигнал результат обчислення з інших — це має бути `computed`. Запис сигналів в ефектах ускладнює розуміння потоку даних і може призводити до зайвих циклів оновлення.
:::

### linkedSignal: значення, яке можна змінити, але яке скидається

Буває, що значення залежить від входу, але користувач може змінювати його локально. Наприклад, вибраний оператор у списку: за замовчуванням — перший, користувач може обрати іншого, а коли список змінюється — вибір скидається. Раніше для цього писали `ngOnChanges`, тепер є `linkedSignal`:

```ts
export class OperatorsPanel {
  operators = input.required<Operator[]>();

  // Записуваний сигнал, що «перевстановлюється» при зміні operators
  selected = linkedSignal(() => this.operators()[0] ?? null);

  select(op: Operator) {
    this.selected.set(op);   // локальна зміна
  }
}
```

### Підсумкова таблиця

| Задача | Класичний хук | Сучасний підхід |
|---|---|---|
| Похідне значення з входів | `ngOnChanges` | `computed` |
| Локальний стан, що скидається при зміні входу | `ngOnChanges` | `linkedSignal` |
| Побічний ефект при зміні входу/сигналу | `ngOnInit` + `ngOnChanges` | `effect` |
| Звільнення ресурсу | `ngOnDestroy` | `DestroyRef.onDestroy`, `onCleanup` в `effect`, `takeUntilDestroyed` |
| Доступ до дочірнього елемента | `@ViewChild` + `ngAfterViewInit` | `viewChild()` (сигнал) |
| Робота з DOM після рендеру | `ngAfterViewInit` / `ngAfterViewChecked` | `afterNextRender` / `afterEveryRender` |
| Власна перевірка змін | `ngDoCheck` | Сигнали, незмінні дані |

Це не означає, що класичні хуки застаріли: вони повністю підтримуються, масово трапляються в наявному коді, а `ngOnInit` і `ngOnDestroy` досі зручні для простих випадків. Але для нового коду варто спершу подумати, чи не розв'язується задача сигналом.

## 11. Хуки в директивах і сервісах. Порівняння з React

### Директиви

Директиви мають той самий набір хуків, крім тих, що стосуються власного шаблону (у атрибутної директиви шаблону немає). Наприклад, директива `HighlightOverdue` з практичної 4 могла б підписуватися на годинник у конструкторі і відписуватися через `DestroyRef`, щоб підсвічування оновлювалося, коли дедлайн минає просто на очах.

### Сервіси

Сервіси не мають життєвого циклу компонента, але підтримують `ngOnDestroy` (і `DestroyRef`):

- сервіс з `providedIn: 'root'` живе, доки живе застосунок, — його `ngOnDestroy` викликається лише при знищенні всього застосунку;
- сервіс, зареєстрований у `providers` компонента, створюється разом із компонентом і знищується разом із ним — тут `ngOnDestroy` дуже корисний;
- сервіс у `providers` лінивого маршруту живе, доки існує цей розділ застосунку.

### Порівняння з React

| Задача | React (модуль 5) | Angular |
|---|---|---|
| Код при монтуванні | `useEffect(() => {...}, [])` | `ngOnInit`, конструктор, `afterNextRender` |
| Реакція на зміну пропса | `useEffect(() => {...}, [prop])` | `ngOnChanges`, `effect`, `computed` |
| Очищення | Функція, яку повертає `useEffect` | `ngOnDestroy`, `DestroyRef`, `onCleanup` |
| Похідні дані | Обчислення під час рендеру, `useMemo` | `computed` |
| Доступ до DOM | `useRef` + `useEffect` | `viewChild` + `afterNextRender` |
| Синхронне вимірювання DOM | `useLayoutEffect` | `afterNextRender` з фазою `earlyRead` |
| Залежності ефекту | Масив залежностей вказують вручну | Відстежуються автоматично за прочитаними сигналами |

Головна відмінність: у React функція компонента виконується **заново при кожному рендері**, а в Angular клас створюється **один раз**, і оновлюються лише прив'язки в шаблоні. Тому в Angular немає «правил хуків» і масивів залежностей — зате треба розуміти, на якому етапі життя компонента доступні входи, вміст і DOM.

## Підсумки

- Компонент проходить етапи **створення, оновлення і знищення**; на кожному Angular викликає **хуки** з визначеними назвами. Інтерфейси (`OnInit`, `OnDestroy`…) захищають від помилок у назвах.
- Порядок першого проходу: `constructor` → `ngOnChanges` → `ngOnInit` → `ngDoCheck` → `ngAfterContentInit` → `ngAfterContentChecked` → `ngAfterViewInit` → `ngAfterViewChecked`; наприкінці — `ngOnDestroy`.
- У **конструкторі** — `inject()`, сигнали, `effect`, реєстрація очищення; входи ще не встановлені. У **`ngOnInit`** входи готові, але він викликається лише один раз.
- **`ngOnChanges`** реагує на нові значення входів від батька, порівнюючи їх за посиланням.
- **Content** — вміст від батька через `<ng-content>`, **view** — власний шаблон. Запити `viewChild`, `contentChild` повертають сигнали. Зміна відображених даних у `ngAfterViewInit` призводить до NG0100.
- Ресурси поза компонентом (таймери, підписки, обробники, бібліотеки) потрібно звільняти: `ngOnDestroy`, `DestroyRef.onDestroy`, `takeUntilDestroyed`, `toSignal`. Інакше — витоки пам'яті.
- **`afterNextRender` / `afterEveryRender`** — для роботи з DOM після рендеру; не виконуються на сервері.
- Хуки тісно пов'язані з **виявленням змін**: zone.js перевіряє все після кожної події, zoneless і `OnPush` — лише за конкретних причин. Стан тримаємо в сигналах.
- Для нового коду: похідні дані — `computed`, побічні ефекти — `effect` з `onCleanup`, локальний стан зі скиданням — `linkedSignal`.

## Контрольні питання

1. Що таке життєвий цикл компонента? Які події запускають створення, оновлення і знищення компонента?
2. Назвіть хуки життєвого циклу в порядку першого виклику. Які з них викликаються один раз, а які — багато разів?
3. Чим конструктор відрізняється від `ngOnInit`? Чому в конструкторі не можна прочитати `input.required()`? Чому в `ngOnInit` не можна викликати `inject()`?
4. Коли викликається `ngOnChanges` і що містить об'єкт `SimpleChanges`? Чому хук не спрацює, якщо батько змінив властивість наявного об'єкта?
5. Чим вміст (content) компонента відрізняється від представлення (view)? Коли стають доступними результати `contentChild` і `viewChild`?
6. Через що виникає помилка NG0100 і як її виправити?
7. Які ресурси потрібно звільняти при знищенні компонента? Що таке витік пам'яті і як він проявляється?
8. Порівняйте `ngOnDestroy`, `DestroyRef.onDestroy` і `takeUntilDestroyed`. Коли що використовувати?
9. Для чого потрібні `afterNextRender` і `afterEveryRender`? Чим вони кращі за `ngAfterViewInit` для роботи з DOM?
10. Як zone.js, zoneless-режим і стратегія `OnPush` впливають на частоту виклику `ngDoCheck` і `...Checked`-хуків?
11. Які класичні хуки можна замінити на `computed`, `effect` і `linkedSignal`? Наведіть приклад для кожного.
12. Порівняйте `useEffect` у React з `effect` і хуками життєвого циклу в Angular.

## Домашнє завдання

1. Знайдіть у проєкті TaskFlow (після практичної 10) місця, де компонент створює ресурс, який потрібно звільняти (таймери, підписки на `Observable`, обробники подій). Для кожного запишіть, як він зараз звільняється (або що він не звільняється) і який спосіб із розділу 7 ви б обрали.
2. Напишіть (у пісочниці StackBlitz або в окремому проєкті `ng new`) компонент `Countdown` з входом `seconds = input.required<number>()`, який показує зворотний відлік і зупиняє таймер при знищенні. Зробіть дві версії: через `ngOnInit` / `ngOnDestroy` і через `effect` з `onCleanup`. Перевірте, що при зміні `seconds` батьком відлік починається заново (в якій версії це вийшло автоматично?).
3. Підготуйтеся до практичної 12: перегляньте шаблони `TaskCard` і `TaskFormPage` і подумайте, де знадобиться `ngOnChanges` (реакція на зміну завдання) і `afterNextRender` (автофокус у формі).

**Що здати:** текстові відповіді до завдання 1 і код обох версій `Countdown` (посилання на пісочницю або архів).
