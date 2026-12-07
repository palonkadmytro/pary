---
title: "Огляд Expo для швидкої розробки"
description: "Створюєте проєкт Expo, запускаєте його в Expo Go і будуєте прототип «Афіша громади» з файловою маршрутизацією Expo Router."
type: self
topic: 23
---

## Мета роботи

- **Освітня:** сформувати знання про платформу Expo, її інструменти (Expo Go, Expo Router, Expo SDK) та вміння швидко створювати мобільний застосунок із файловою маршрутизацією.
- **Розвиваюча:** розвивати вміння порівнювати технологічні підходи та обирати оптимальний інструмент для конкретної задачі.
- **Виховна:** виховувати ініціативність та підприємливість через створення прототипу корисного застосунку для місцевої громади.

:::note[Обсяг і звітність]
**1 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub із проєктом, скриншоти застосунку на смартфоні в Expo Go та порівняльну таблицю Expo і React Native CLI в `README.md`.
:::

## Короткі теоретичні відомості

**Expo** — платформа та набір інструментів для розробки на React Native. Офіційна документація React Native рекомендує починати нові проєкти саме з фреймворку на кшталт Expo.

| Складова | Що дає |
|---|---|
| **Expo SDK** | Готові модулі: камера, геолокація, сповіщення, файлова система, сенсори (версія SDK 54+ — React Native 0.81+, нова архітектура) |
| **Expo Go** | Застосунок-пісочниця для запуску проєкту на телефоні без збирання нативного коду |
| **Expo Router** | Файлова маршрутизація, побудована на React Navigation |
| **Development build** | Власна збірка з `expo-dev-client` — потрібна для бібліотек з нативним кодом поза SDK |
| **EAS** | Хмарні сервіси: Build (збирання), Submit (публікація), Update (оновлення «по повітрю») |
| **CNG** | Continuous Native Generation: каталоги `android`/`ios` генеруються з `app.json` командою `expo prebuild` |

:::caution[Обмеження Expo Go]
Expo Go містить лише модулі Expo SDK і підтримує **тільки останню версію SDK**. Сторонні нативні бібліотеки (наприклад, `react-native-mmkv`) і віддалені push-сповіщення на Android у ньому не працюють — для них створюють development build.
:::

### Expo Router: маршрути з файлів

| Файл у `app/` | URL / роль |
|---|---|
| `index.tsx` | `/` |
| `about.tsx` | `/about` |
| `events/[id].tsx` | `/events/5` — динамічний сегмент |
| `(tabs)/_layout.tsx` | Група маршрутів з навігатором вкладок; `(tabs)` не входить в URL |
| `_layout.tsx` | Макет: задає навігатор (`Stack`, `Tabs`) для каталогу |
| `+not-found.tsx` | Екран 404 |

Перехід — компонент `Link` або хук `useRouter()` (`router.push`, `router.back`), параметри — `useLocalSearchParams()`. Це дуже схоже на App Router у Next.js.

```tsx title="app/_layout.tsx"
import { Stack } from 'expo-router';

export default function RootLayout() {
  return <Stack screenOptions={{ headerTintColor: '#0057b7' }} />;
}
```

```tsx title="app/events/[id].tsx"
import { useLocalSearchParams } from 'expo-router';
import { Text } from 'react-native';

export default function EventScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  return <Text>Подія №{id}</Text>;
}
```

Конфігурація застосунку (назва, іконка, ідентифікатори пакета, дозволи, плагіни) — у `app.json` або `app.config.ts`.

## Завдання

### Завдання 1. Перший застосунок Expo

1. Встановіть на смартфон **Expo Go** (Google Play / App Store).
2. Створіть і запустіть проєкт (шаблон за замовчуванням уже містить Expo Router і TypeScript):

```bash
npx create-expo-app@latest community-events
cd community-events
npx expo start          # QR-код: Android — сканер у Expo Go, iOS — камера
# a — Android-емулятор, i — iOS-симулятор (macOS), w — браузер
npx expo start --tunnel # якщо телефон і комп'ютер у різних мережах
```

3. Ознайомтеся з демо-вмістом і за бажанням очистіть його: `npm run reset-project`.
4. Змініть у `app.json` назву застосунку, іконку та колір фону заставки:

```json title="app.json (фрагмент)"
{
  "expo": {
    "name": "Афіша громади",
    "slug": "community-events",
    "scheme": "communityevents",
    "icon": "./assets/images/icon.png",
    "plugins": [
      "expo-router",
      ["expo-splash-screen", {
        "image": "./assets/images/splash-icon.png",
        "imageWidth": 200,
        "backgroundColor": "#0057b7"
      }]
    ]
  }
}
```

5. У README опишіть структуру проєкту: `app/`, `components/`, `constants/`, `hooks/`, `assets/`, `app.json`, `package.json`, `tsconfig.json`.

:::note
Зміни іконки та заставки в Expo Go відображаються не повністю — вони застосовуються в development build чи продакшн-збірці. Для звіту достатньо показати змінену назву та конфігурацію.
:::

### Завдання 2. Прототип «Афіша громади»

Структура маршрутів:

```bash
app/
├── _layout.tsx            # Stack: (tabs), events/[id], register (modal)
├── (tabs)/
│   ├── _layout.tsx        # Tabs: «Події», «Про громаду»
│   ├── index.tsx          # список подій
│   └── about.tsx          # про громаду
├── events/
│   └── [id].tsx           # деталі події
└── register.tsx           # модальна реєстрація
data/events.ts             # локальний масив подій
```

1. Опишіть тип `Event` (`id`, `title`, `date`, `place`, `description`) і заповніть масив щонайменше 5 подіями вашої громади.
2. На вкладці «Події» виведіть `FlatList`, кожен елемент — ``<Link href={`/events/${e.id}`} asChild><Pressable>…</Pressable></Link>``.
3. На екрані `events/[id].tsx` знайдіть подію за `id`, задайте заголовок через `<Stack.Screen options={{ title: event.title }} />`, додайте кнопку «Зареєструватися», що відкриває модальний екран.
4. Модальний екран оголосіть у кореневому макеті:

```tsx title="app/_layout.tsx"
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen name="events/[id]" options={{ title: 'Подія' }} />
      <Stack.Screen name="register" options={{ presentation: 'modal', title: 'Реєстрація' }} />
    </Stack>
  );
}
```

5. Передайте `id` події в модальний екран (`router.push({ pathname: '/register', params: { eventId: id } })`), покажіть форму (ім'я, телефон) і після «Надіслати» закрийте модалку `router.back()` з повідомленням `Alert`.
6. Підготуйте в README таблицю порівняння Expo та React Native CLI — **не менше 6 критеріїв**: швидкість старту, налаштування середовища, доступ до нативного коду, збирання (EAS Build / локально), оновлення OTA (EAS Update), маршрутизація, обмеження, підтримка вебу.

**Очікуваний результат:** застосунок на телефоні у Expo Go: вкладки → подія → модальне вікно реєстрації знизу.

:::tip[Додаткове завдання (третій рівень)]
Запустіть вебверсію (`npx expo start --web`) і проаналізуйте в README, які компоненти та функції потребують адаптації для браузера (`Alert`, модальні екрани, жести, `Platform.OS === 'web'`).
:::

## Методичні рекомендації

- Опрацюйте розділи «Get started», «Expo Router» та «Expo SDK» документації Expo.
- Комп'ютер і смартфон мають бути в одній Wi-Fi-мережі. У мережі коледжу часто заблоковані з'єднання між пристроями — тоді використовуйте `--tunnel`.
- Версія Expo Go на телефоні має відповідати SDK проєкту. Якщо Expo Go повідомляє про несумісність — оновіть Expo Go або проєкт (`npx expo install expo@latest --fix`).
- Встановлюйте бібліотеки командою `npx expo install`, а не `npm install` — вона підбирає версії, сумісні з вашим SDK.
- Порівнюючи Expo з React Native CLI, зверніть увагу на швидкість старту, доступ до нативного коду, процес збирання (EAS Build) та оновлення «по повітрю» (EAS Update).

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Запуск | 2 | Проєкт працює в Expo Go на смартфоні та в емуляторі |
| Конфігурація | 1 | Змінено назву, заставку, іконку в `app.json`; описано структуру |
| Маршрутизація | 4 | Група вкладок, динамічний маршрут, модальний екран, передавання параметрів |
| Якість коду | 2 | Тип `Event`, дані в окремому файлі, обробка неіснуючого `id` |
| Порівняльна таблиця | 2 | Не менше 6 обґрунтованих критеріїв |
| Розуміння | 1 | Відповіді на контрольні питання |

## Контрольні питання

1. Для чого призначений застосунок Expo Go?
2. Яка команда створює новий проєкт Expo?
3. Що означають квадратні та круглі дужки в назвах файлів Expo Router?
4. У якому файлі зберігається конфігурація застосунку Expo?
5. У яких випадках Expo Go недостатньо і потрібен development build?
6. Порівняйте файлову маршрутизацію Expo Router та App Router у Next.js.
7. Що таке Continuous Native Generation?

## Рекомендована література

1. Expo Documentation [Електронний ресурс]. – Режим доступу: https://docs.expo.dev/.
2. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
3. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
