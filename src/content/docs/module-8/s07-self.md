---
title: "Push-сповіщення в мобільних застосунках"
description: "Реалізуєте в застосунку «Розклад пар» локальні нагадування, віддалені push-сповіщення через Expo Push Service і перехід на потрібний екран після натискання."
type: self
topic: 25
---

## Мета роботи

- **Освітня:** сформувати знання про архітектуру push-сповіщень (FCM, APNs, Expo Push Service) та вміння реалізовувати локальні й віддалені сповіщення в застосунку Expo за допомогою `expo-notifications`.
- **Розвиваюча:** розвивати навички аналізу взаємодії клієнта, сервера та сервісів доставки повідомлень, а також проєктування сценаріїв залучення користувачів.
- **Виховна:** виховувати етичне ставлення до користувачів: повагу до їхнього часу та уваги, відповідальне використання сповіщень, зокрема в умовах повітряних тривог, коли важливі лише критичні повідомлення.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub із проєктом (**без токенів і ключів**), скриншоти або відеозапис отримання локального та віддаленого сповіщень і переходу на потрібний екран.
:::

## Короткі теоретичні відомості

**Push-сповіщення** — повідомлення, яке сервер надсилає на пристрій навіть коли застосунок не запущено. Доставляють їх служби платформ: **Firebase Cloud Messaging (FCM)** для Android і **Apple Push Notification service (APNs)** для iOS.

```text
Ваш сервер ──POST──▶ Expo Push Service ──▶ FCM / APNs ──▶ пристрій
   ▲                                                         │
   └──────── Expo push-токен (ExponentPushToken[...]) ◀───────┘
```

Кожен екземпляр застосунку отримує унікальний **токен**, який зберігають на сервері. Expo Push Service дає єдиний API для обох платформ.

| | Локальне сповіщення | Віддалене (push) |
|---|---|---|
| Хто створює | Сам застосунок на пристрої | Сервер |
| Потрібна мережа | Ні | Так |
| Приклад | Нагадування за 10 хв до пари | «Пару перенесено в ауд. 305» |
| Функція | `scheduleNotificationAsync` з тригером | POST на `https://exp.host/--/api/v2/push/send` |

Реакція на сповіщення — слухачі `addNotificationReceivedListener` (отримано, коли застосунок відкритий) і `addNotificationResponseReceivedListener` (користувач натиснув). Поле `data` передає додаткові дані, наприклад маршрут.

**Канали** (Android 8+) групують сповіщення за важливістю; користувач може вимкнути окремий канал. З **Android 13** дозвіл на сповіщення треба запитувати явно.

```tsx title="src/notifications.ts"
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';
import Constants from 'expo-constants';
import { Platform } from 'react-native';

// Як показувати сповіщення, коли застосунок відкритий
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true,
    shouldShowList: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

export async function registerForPush(): Promise<string | null> {
  if (Platform.OS === 'android') {
    await Notifications.setNotificationChannelAsync('default', {
      name: 'Загальні',
      importance: Notifications.AndroidImportance.DEFAULT,
    });
  }
  if (!Device.isDevice) return null; // емулятор iOS не отримує push
  const { status } = await Notifications.requestPermissionsAsync();
  if (status !== 'granted') return null;
  const projectId = Constants.expoConfig?.extra?.eas?.projectId;
  const { data } = await Notifications.getExpoPushTokenAsync({ projectId });
  return data;
}
```

:::caution[Expo Go і push]
Починаючи з SDK 53, віддалені push-сповіщення на Android **не працюють в Expo Go**. Локальні сповіщення в Expo Go працюють, а для віддалених потрібен **development build** і фізичний пристрій.
:::

## Завдання

Застосунок **«Розклад пар»** на Expo Router. Встановіть пакети:

```bash
npx expo install expo-notifications expo-device expo-constants expo-clipboard
```

### Завдання 1. Локальні нагадування

1. Створіть екран «Нагадування» з кнопками «Увімкнути нагадування», «Тестове через 10 с», «Скасувати всі» і списком запланованих сповіщень.
2. Запитайте дозвіл не одразу під час запуску, а після натискання «Увімкнути» — коли користувач розуміє, навіщо він.
3. Створіть канал для Android (`schedule`, назва «Розклад»).
4. Плануйте нагадування за 10 хвилин до пари; для перевірки — тригер через 10 секунд:

```tsx
import * as Notifications from 'expo-notifications';

// тест: через 10 секунд
await Notifications.scheduleNotificationAsync({
  content: { title: 'Скоро пара', body: 'Розробка веб-ресурсів, ауд. 214', data: { screen: 'schedule' } },
  trigger: { type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL, seconds: 10, channelId: 'schedule' },
});

// щодня о 08:20 (пара о 08:30)
await Notifications.scheduleNotificationAsync({
  content: { title: 'Через 10 хвилин пара', body: 'Перевір аудиторію в розкладі' },
  trigger: { type: Notifications.SchedulableTriggerInputTypes.DAILY, hour: 8, minute: 20, channelId: 'schedule' },
});

const list = await Notifications.getAllScheduledNotificationsAsync();
await Notifications.cancelAllScheduledNotificationsAsync();
```

**Очікуваний результат:** після «Тестове через 10 с» згорніть застосунок — через 10 секунд з'являється сповіщення; список запланованих оновлюється, «Скасувати всі» очищує його.

### Завдання 2. Віддалені push-сповіщення

1. Підготуйте проєкт:

```bash
npm install -g eas-cli
eas login
eas init                                  # додає extra.eas.projectId в app.json
eas build --profile development -p android  # або npx expo run:android
```

2. Для Android створіть проєкт у консолі Firebase, додайте Android-застосунок з тим самим `android.package`, завантажте `google-services.json` у корінь проєкту і вкажіть `"android": { "googleServicesFile": "./google-services.json" }` в `app.json`. Ключ облікового запису служби FCM V1 завантажте в EAS (`eas credentials` → Android → Push Notifications).
3. Отримайте Expo push-токен через `registerForPush()` і виведіть його на екрані з кнопкою «Копіювати» (`Clipboard.setStringAsync`).
4. Напишіть скрипт надсилання:

```js title="scripts/send-push.mjs"
const token = process.argv[2];

const res = await fetch('https://exp.host/--/api/v2/push/send', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    to: token,
    title: 'Зміна в розкладі',
    body: 'Пару з веб-розробки перенесено в аудиторію 305',
    data: { screen: 'schedule' },
    channelId: 'schedule',
  }),
});

console.log(await res.json());
```

```bash
node scripts/send-push.mjs "ExponentPushToken[xxxxxxxx]"
```

Альтернатива для швидкої перевірки — веб-інструмент Expo Push Notifications Tool (`expo.dev/notifications`).

**Очікуваний результат:** у відповіді `{"data":{"status":"ok","id":"…"}}`, на телефоні — сповіщення «Зміна в розкладі».

### Завдання 3. Обробка натискання на сповіщення

1. У кореневому макеті додайте обробку натискань: перехід на екран з `data.screen` (Expo Router — `router.push`, React Navigation — `navigation.navigate`).
2. Обробіть випадок, коли застосунок був **закритий** і запущений натисканням на сповіщення, — хук `useLastNotificationResponse` (або `getLastNotificationResponseAsync`).
3. Видаляйте слухачі під час розмонтування.

```tsx title="app/_layout.tsx (фрагмент)"
import { useEffect } from 'react';
import { router, Stack } from 'expo-router';
import * as Notifications from 'expo-notifications';

function openFrom(n: Notifications.Notification) {
  const screen = n.request.content.data?.screen;
  if (typeof screen === 'string') router.push(`/${screen}`);
}

export default function RootLayout() {
  const last = Notifications.useLastNotificationResponse();

  useEffect(() => {
    if (last?.actionIdentifier === Notifications.DEFAULT_ACTION_IDENTIFIER) {
      openFrom(last.notification); // запуск із закритого стану
    }
  }, [last]);

  useEffect(() => {
    const sub = Notifications.addNotificationResponseReceivedListener((r) => openFrom(r.notification));
    return () => sub.remove();
  }, []);

  return <Stack />;
}
```

**Очікуваний результат:** натискання на сповіщення відкриває вкладку «Розклад» — і коли застосунок у фоні, і коли він був повністю закритий.

:::tip[Додаткове завдання (третій рівень)]
Спроєктуйте систему категорій сповіщень для застосунку коледжу (розклад, оголошення, події): окремий канал Android для кожної, перемикачі в налаштуваннях, збереження вибору (AsyncStorage) і фільтрація на клієнті в `handleNotification` за полем `data.category`.
:::

## Методичні рекомендації

- Опрацюйте розділи «Push notifications overview», «Push notifications setup» та бібліотеку `expo-notifications` у документації Expo.
- Віддалені сповіщення не працюють в емуляторах iOS. Тестуйте на **фізичному пристрої** в development build; емулятор Android з Google Play Services теж підходить.
- **Ніколи** не публікуйте push-токени, `google-services.json` з приватними ключами та ключі облікових записів служб у відкритих репозиторіях: додайте їх у `.gitignore`, а для EAS використовуйте секрети/змінні середовища.
- Якщо сповіщення не з'являється — перевірте дозвіл у налаштуваннях телефону, наявність каналу і відповідь Expo (`status: "error"` містить причину, наприклад `DeviceNotRegistered`).
- Пам'ятайте про етику: не надсилайте рекламних сповіщень уночі й під час тривог, дайте змогу вимикати категорії.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Дозволи й канали | 2 | Запит дозволу в доречний момент, канал Android, обробка відмови |
| Локальні сповіщення | 3 | Тестове й щоденне нагадування, список запланованих, скасування |
| Віддалені сповіщення | 3 | Development build, токен на екрані, скрипт надсилає сповіщення |
| Обробка натискання | 3 | Перехід за `data.screen` з фону та із закритого стану, видалення слухачів |
| Безпека репозиторію | 1 | Немає токенів і ключів у Git |

## Контрольні питання

1. Які сервіси доставляють push-сповіщення на Android та iOS?
2. Чим локальне сповіщення відрізняється від віддаленого?
3. Для чого на Android створюють канал сповіщень?
4. Яка функція отримує Expo push-токен і навіщо їй `projectId`?
5. Поясніть повний шлях push-сповіщення від сервера до екрана пристрою під час використання Expo Push Service.
6. Чому запит дозволу на сповіщення не рекомендують показувати одразу під час першого запуску?
7. Чим відрізняються `addNotificationReceivedListener` та `addNotificationResponseReceivedListener`?

## Рекомендована література

1. Expo Documentation [Електронний ресурс]. – Режим доступу: https://docs.expo.dev/.
2. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
3. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
