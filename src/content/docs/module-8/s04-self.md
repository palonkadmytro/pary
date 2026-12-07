---
title: "Підключення до API у React Native"
description: "Отримуєте курси валют з відкритого API НБУ з обробкою станів, додаєте pull-to-refresh і надсилаєте форму відгуку методом POST."
type: self
topic: 22
---

## Мета роботи

- **Освітня:** сформувати вміння отримувати та надсилати дані до REST API у застосунку React Native за допомогою Fetch API з обробкою станів завантаження та помилок.
- **Розвиваюча:** розвивати навички роботи з асинхронним кодом, аналізу мережевих запитів і структурування коду доступу до даних.
- **Виховна:** виховувати інформаційну грамотність і критичне ставлення до джерел даних, зокрема на прикладі відкритих даних державних установ України.

:::note[Обсяг і звітність]
**1 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub із проєктом та скриншоти екранів у станах завантаження, помилки й успіху, а також результату надсилання відгуку.
:::

## Короткі теоретичні відомості

React Native підтримує стандартний **Fetch API** — той самий, що й у браузері. `fetch(url, options)` повертає проміс з об'єктом `Response`, тіло читають методами `json()` або `text()`.

:::caution[fetch не кидає помилку на 404 і 500]
Проміс `fetch` відхиляється лише при мережевій помилці (немає інтернету, DNS, скасування). Статуси 4xx/5xx — це «успішна» відповідь з `res.ok === false`, тому перевіряйте `res.ok` вручну.
:::

Для надсилання даних вказують метод, заголовки та тіло:

```tsx
await fetch(url, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(data),
});
```

Запити зазвичай виконують у `useEffect` під час монтування. Щоб не оновлювати стан розмонтованого компонента і не марнувати трафік, запит скасовують через **AbortController**. Для кешування, повторних спроб і фонового оновлення застосовують бібліотеки, наприклад **TanStack Query**.

Великі списки відображає **FlatList**: рендерить лише видимі елементи, підтримує жест оновлення (`refreshing` + `onRefresh`) та порожній стан (`ListEmptyComponent`).

```tsx title="src/api/nbu.ts"
export type Rate = {
  r030: number;        // числовий код валюти
  txt: string;         // назва українською
  rate: number;        // курс до гривні
  cc: string;          // літерний код (USD)
  exchangedate: string; // дата у форматі ДД.ММ.РРРР
};

const NBU_URL = 'https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json';

export async function getRates(signal?: AbortSignal): Promise<Rate[]> {
  const res = await fetch(NBU_URL, { signal });
  if (!res.ok) throw new Error(`Помилка сервера: ${res.status}`);
  return res.json();
}
```

### Мережа в мобільному застосунку: особливості

| Ситуація | Що робити |
|---|---|
| Android блокує `http://` | Використовуйте HTTPS (cleartext заборонено за замовчуванням) |
| Локальний сервер з емулятора Android | Адреса `10.0.2.2` замість `localhost`; з фізичного телефону — IP комп'ютера в локальній мережі |
| Перегляд запитів | React Native DevTools (клавіша `j` у терміналі Expo) → вкладка Network |
| Немає мережі | Показуйте зрозуміле повідомлення і кнопку «Повторити» |

## Завдання

Створіть проєкт Expo: `npx create-expo-app@latest nbu-rates`. Код запитів — у модулі `src/api`, типи відповідей — TypeScript.

### Завдання 1. Курси валют НБУ

1. Створіть модуль `src/api/nbu.ts` (див. теорію).
2. Створіть екран «Курси валют», що відображає дані у `FlatList`: код валюти, назва, курс до гривні (два знаки після коми).
3. Реалізуйте **три стани**: завантаження (`ActivityIndicator`), помилка (текст + кнопка «Повторити»), успіх (список).
4. Додайте поле пошуку (`TextInput`), що фільтрує список за кодом або назвою без повторного запиту.
5. Скасовуйте запит під час розмонтування:

```tsx title="app/(tabs)/index.tsx (фрагмент)"
const [rates, setRates] = useState<Rate[]>([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState<string | null>(null);
const [query, setQuery] = useState('');

const load = useCallback((signal?: AbortSignal) => {
  setError(null);
  return getRates(signal)
    .then(setRates)
    .catch((e) => { if (e.name !== 'AbortError') setError(e.message); })
    .finally(() => setLoading(false));
}, []);

useEffect(() => {
  const controller = new AbortController();
  load(controller.signal);
  return () => controller.abort();
}, [load]);

const filtered = rates.filter((r) =>
  `${r.cc} ${r.txt}`.toLowerCase().includes(query.trim().toLowerCase()),
);

if (loading) return <ActivityIndicator size="large" style={{ flex: 1 }} />;
if (error) {
  return (
    <View style={styles.center}>
      <Text>Не вдалося завантажити курси: {error}</Text>
      <AppButton title="Повторити" onPress={() => { setLoading(true); load(); }} />
    </View>
  );
}
```

**Перевірка стану помилки:** увімкніть режим «У літаку» на емуляторі або тимчасово змініть URL на неіснуючий.

### Завдання 2. Оновлення та надсилання даних

1. Додайте до списку pull-to-refresh і дату актуальності курсу в заголовку списку:

```tsx
const [refreshing, setRefreshing] = useState(false);

<FlatList
  data={filtered}
  keyExtractor={(r) => r.cc}
  refreshing={refreshing}
  onRefresh={async () => { setRefreshing(true); await load(); setRefreshing(false); }}
  ListHeaderComponent={<Text>Курс НБУ на {rates[0]?.exchangedate}</Text>}
  ListEmptyComponent={<Text>Нічого не знайдено</Text>}
  renderItem={({ item }) => <RateRow rate={item} />}
/>
```

2. Створіть екран «Відгук» з формою (ім'я, текст відгуку). Функцію надсилання винесіть у `src/api/feedback.ts`:

```tsx title="src/api/feedback.ts"
export type Feedback = { name: string; body: string };
export type Created = Feedback & { id: number };

export async function sendFeedback(data: Feedback): Promise<Created> {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ title: data.name, body: data.body, userId: 1 }),
  });
  if (!res.ok) throw new Error(`Помилка ${res.status}`);
  return res.json();
}
```

3. Блокуйте кнопку під час надсилання (`disabled={sending}`), перевіряйте, що поля не порожні, показуйте отриманий від сервера ідентифікатор («Відгук №101 збережено») та обробляйте мережеві помилки через `try/catch`.

**Очікуваний результат:** jsonplaceholder повертає об'єкт з `id: 101` — він з'являється на екрані; повторне натискання під час запиту неможливе.

:::tip[Додаткове завдання (третій рівень)]
Реалізуйте конвертер «гривня ↔ вибрана валюта» на основі даних НБУ з кешуванням останніх отриманих курсів в AsyncStorage (`npx expo install @react-native-async-storage/async-storage`) для роботи без мережі. Без мережі показуйте позначку «Дані від … (офлайн)».
:::

## Методичні рекомендації

- Опрацюйте розділ «Networking» документації React Native, а також розділи про Fetch API та `async/await` у MDN Web Docs і підручнику javascript.info.
- Джерело даних — відкритий API Національного банку України: `https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json`. Для POST використовуйте тестовий сервіс `https://jsonplaceholder.typicode.com/posts` (він імітує збереження, дані насправді не записуються).
- Спершу відкрийте URL НБУ у браузері і роздивіться структуру JSON — тоді тип `Rate` опишете без помилок.
- Ніколи не тримайте логіку запитів просто в компоненті: окремий модуль `api` легше тестувати, замінити або перевести на TanStack Query.
- Пам'ятайте про HTTPS та адресу `10.0.2.2` для локального сервера з емулятора Android.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Модуль API і типи | 2 | Окремий `src/api`, типи відповідей, перевірка `res.ok` |
| Відображення курсів | 2 | `FlatList`, форматування курсу, `keyExtractor` |
| Стани | 3 | Завантаження, помилка з повтором, успіх; скасування через AbortController |
| Пошук і оновлення | 2 | Фільтрація без зайвих запитів, pull-to-refresh, дата курсу, порожній стан |
| POST-форма | 2 | Валідація, блокування кнопки, показ `id`, обробка помилок |
| Розуміння | 1 | Відповіді на контрольні питання |

## Контрольні питання

1. Яка функція використовується для HTTP-запитів у React Native?
2. Чи генерує `fetch` виняток, якщо сервер повернув статус 404? Як це обробити?
3. Які пропси `FlatList` відповідають за pull-to-refresh?
4. Для чого використовується AbortController?
5. Чому з емулятора Android не можна звернутися до локального сервера за адресою `localhost`?
6. Які переваги дає винесення запитів в окремий модуль `api`?
7. Як перевірити достовірність джерела даних, яке ви використовуєте у застосунку?

## Рекомендована література

1. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
2. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
3. MDN Web Docs [Електронний ресурс]. – Режим доступу: https://developer.mozilla.org/uk/.
4. Сучасний підручник з JavaScript [Електронний ресурс]. – Режим доступу: https://uk.javascript.info/.
