---
title: "Angular Universal (серверний рендеринг)"
description: "Студент створює Angular-застосунок із серверним рендерингом на @angular/ssr, налаштовує гідратацію, пише код, безпечний для платформи, задає режими рендерингу маршрутів і порівнює CSR та SSR за метриками Lighthouse."
type: self
topic: 7
---

## Мета роботи

- **Освітня (навчальна):** ознайомитися з принципами серверного рендерингу (SSR), пре-рендерингу (SSG) та гідратації в Angular; навчитися налаштовувати SSR за допомогою пакета `@angular/ssr`, що в Angular 17+ замінив Angular Universal.
- **Дослідна (розвиваюча):** розвивати вміння аналізувати вплив способу рендерингу на швидкість завантаження, SEO та користувацький досвід.
- **Виховна (патріотична):** виховувати відповідальність за доступність і швидкодію українських веб-ресурсів для користувачів з повільним інтернетом та в умовах відключень.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здати: посилання на репозиторій GitHub з проєктом, `README.md` з описом конфігурації SSR, скриншотами вихідного коду сторінок, звітами Lighthouse і порівняльною таблицею CSR/SSR.
:::

## Короткі теоретичні відомості

### CSR, SSR і SSG

За замовчуванням Angular-застосунок рендериться на клієнті (**CSR**): браузер отримує майже порожній HTML і JavaScript-бандл, який будує інтерфейс. Це погіршує час першого відображення контенту та індексацію пошуковими системами.

| Режим | Де і коли формується HTML | Коли доцільний |
|---|---|---|
| **CSR** (Client) | у браузері після завантаження JS | особисті кабінети, сторінки за авторизацією |
| **SSR** (Server) | на сервері при кожному запиті | новини, сторінки з часто змінними даними |
| **SSG** (Prerender) | під час збирання, статичні файли | «Про нас», лендинги, документація |

```html
<!-- CSR: Ctrl+U показує лише -->
<app-root></app-root>

<!-- SSR: Ctrl+U показує готовий вміст -->
<app-root><h1>Новини міста</h1><ul><li>…</li></ul></app-root>
```

### Від Angular Universal до @angular/ssr

Історично SSR в Angular забезпечував проєкт **Angular Universal** (пакети `@nguniversal/*`). Починаючи з Angular 17, його інтегровано у фреймворк: пакет **`@angular/ssr`**, команда `ng add @angular/ssr`, прапорець `ng new --ssr`. Сервер побудовано на Node.js та Express.

### Гідратація

**Гідратація** (hydration) — процес, у якому клієнтський Angular повторно використовує DOM, отриманий із сервера, замість його перестворення. Вмикається функцією `provideClientHydration()` у `app.config.ts`; `withEventReplay()` дозволяє не втрачати дії користувача до завершення гідратації. Для блоків `@defer` доступна **інкрементальна гідратація** (`withIncrementalHydration()`).

```ts title="src/app/app.config.ts"
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withFetch()),
    provideClientHydration(withEventReplay()),
  ],
};
```

### Гібридний рендеринг

Для кожного маршруту режим обирають у файлі `app.routes.server.ts`:

```ts title="src/app/app.routes.server.ts"
import { RenderMode, ServerRoute } from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },
  { path: 'about', renderMode: RenderMode.Prerender },
  { path: 'news/:id', renderMode: RenderMode.Server },
  { path: 'profile', renderMode: RenderMode.Client },
  { path: '**', renderMode: RenderMode.Server },
];
```

### Код, безпечний для платформи

На сервері **немає** `window`, `document`, `localStorage`. Звертання до API браузера виконують у хуках `afterNextRender` / `afterEveryRender` (працюють лише в браузері) або після перевірки `isPlatformBrowser(inject(PLATFORM_ID))`.

Дані, отримані через `HttpClient` на сервері, автоматично передаються клієнту (**transfer cache**), що усуває повторні запити після гідратації.

## Завдання

### Завдання 1. Створення SSR-проєкту

1. Створіть проєкт: `ng new city-news --ssr`.
2. Проаналізуйте та опишіть призначення файлів:

   | Файл | Призначення |
   |---|---|
   | `src/server.ts` | |
   | `src/main.server.ts` | |
   | `src/app/app.config.server.ts` | |
   | `src/app/app.routes.server.ts` | |

3. Виконайте `ng build` і запустіть сервер: `npm run serve:ssr:city-news`.
4. Порівняйте вихідний код сторінки (**Ctrl+U**) з проєктом без SSR.
5. Додатково підключіть SSR до наявного CSR-проєкту командою `ng add @angular/ssr` і зафіксуйте зміни у файлах (`git diff`).

### Завдання 2. Сторінка новин із завантаженням даних

1. Створіть маршрути `/news` (список) та `/news/:id` (деталі), що отримують дані з `https://jsonplaceholder.typicode.com/posts` через `HttpClient` (`provideHttpClient(withFetch())`).
2. Встановіть заголовок і meta description сторінки через сервіси `Title` та `Meta`.
3. Переконайтеся в панелі **Network**, що завдяки transfer cache браузер **не надсилає повторного запиту** після гідратації.

```ts
export class NewsDetails {
  private http = inject(HttpClient);
  private title = inject(Title);
  private meta = inject(Meta);
  id = input.required<string>(); // withComponentInputBinding()

  post = toSignal(
    toObservable(this.id).pipe(
      switchMap(id => this.http.get<Post>(`https://jsonplaceholder.typicode.com/posts/${id}`)),
      tap(p => {
        this.title.setTitle(`${p.title} — Новини міста`);
        this.meta.updateTag({ name: 'description', content: p.body.slice(0, 150) });
      }),
    ),
  );
}
```

### Завдання 3. Код, безпечний для платформи

1. Додайте компонент «Остання переглянута новина», що зберігає `id` у `localStorage`, та компонент годинника з `setInterval`.
2. Спершу реалізуйте їх «наївно» і зафіксуйте помилку або попередження під час SSR (наприклад, `ReferenceError: localStorage is not defined`).
3. Виправте код за допомогою `afterNextRender()` та `isPlatformBrowser`.
4. Перевірте, чи немає в консолі браузера попереджень про **hydration mismatch**.

```ts
import { Component, afterNextRender, signal } from '@angular/core';

@Component({
  selector: 'app-last-viewed',
  template: `@if (lastId()) { <p>Остання новина: #{{ lastId() }}</p> }`,
})
export class LastViewed {
  lastId = signal<string | null>(null);

  constructor() {
    afterNextRender(() => {
      this.lastId.set(localStorage.getItem('lastNewsId'));
    });
  }
}
```

### Завдання 4. Режими рендерингу та аналіз

1. Налаштуйте в `app.routes.server.ts`: головна і `/about` — `Prerender`, `/news/:id` — `Server`, `/profile` — `Client`.
2. Для пре-рендерингу параметризованого маршруту використайте `getPrerenderParams`:

   ```ts
   {
     path: 'news/:id',
     renderMode: RenderMode.Prerender,
     async getPrerenderParams() {
       return [{ id: '1' }, { id: '2' }, { id: '3' }];
     },
   }
   ```

3. Проведіть аудит Lighthouse для CSR-версії та SSR-версії і заповніть таблицю:

   | Метрика | CSR | SSR | Висновок |
   |---|---|---|---|
   | FCP | | | |
   | LCP | | | |
   | TBT | | | |
   | SEO | | | |

:::tip[Завдання підвищеної складності]
Розгорніть SSR-застосунок на безкоштовному хостингу з підтримкою Node.js (наприклад, Render або Railway) та опишіть процес у README.
:::

## Методичні рекомендації

- Опрацюйте розділи «Server-side and hybrid rendering» та «Hydration» на angular.dev. Назва Angular Universal та пакет `@nguniversal/express-engine` **застаріли** — у версіях 17+ використовується `@angular/ssr`.
- Пам'ятайте: на сервері немає `window`, `document`, `localStorage`. Код, що їх використовує, запускайте лише в браузері: через `afterNextRender()`/`afterEveryRender()` або перевірку `isPlatformBrowser`.
- Для перевірки SSR відкривайте «Переглянути код сторінки» (**Ctrl+U**): при SSR HTML уже містить контент, а при CSR — лише порожній `<app-root>`.
- Порівняння продуктивності виконуйте на продакшн-збірці (`ng build`) з однаковими умовами (Lighthouse, емуляція мобільного пристрою).
- Конфігураційні файли (`server.ts`, `app.config.server.ts`, `app.routes.server.ts`) можуть дещо відрізнятися залежно від версії Angular — орієнтуйтеся на згенерований CLI код і поточну документацію.

## Критерії оцінювання

| Бали | Рівень | Що виконано |
|---|---|---|
| 10–12 | Високий | SSR-проєкт працює, файли описано, transfer cache підтверджено, платформо-залежний код виправлено без hydration mismatch, налаштовано всі режими й `getPrerenderParams`, змістовне порівняння CSR/SSR; для 12 балів — розгортання |
| 7–9 | Достатній | Виконано 3–4 завдання, але аналіз неповний або є попередження гідратації |
| 4–6 | Середній | SSR-проєкт створено, але сторінки новин чи режими рендерингу не реалізовано |
| 1–3 | Початковий | Проєкт не збирається або звіт без підтверджень |

## Контрольні питання

1. Що таке SSR? Чим він відрізняється від CSR?
2. Який пакет в Angular 17+ замінив Angular Universal?
3. Яка функція вмикає гідратацію і що додає `withEventReplay()`?
4. Чи доступний об'єкт `window` під час серверного рендерингу?
5. Чим SSR відрізняється від пре-рендерингу? Для яких сторінок доцільний кожен режим?
6. Що таке hydration mismatch і як його уникнути?
7. Як transfer cache зменшує кількість запитів?

## Рекомендована література

1. Bampakos A., Deeleman P. Learning Angular. 5th ed. Birmingham: Packt Publishing, 2025. 494 p.
2. Angular Documentation [Електронний ресурс]. – Режим доступу: https://angular.dev/.
3. Босько В. В., Константинова Л. В., Марченко К. М., Улічев О. С. Web-програмування. Частина 1 (frontend): навчальний посібник. Кропивницький: ЦНТУ, 2022. 208 с.
4. MDN Web Docs [Електронний ресурс]. – Режим доступу: https://developer.mozilla.org/uk/.
