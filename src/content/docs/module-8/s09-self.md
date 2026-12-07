---
title: "Доступ до апаратних можливостей пристрою"
description: "Створюєте застосунок «Польовий помічник» з камерою і сканером QR, геолокацією, акселерометром із тактильним відгуком та біометричним захистом і коректною роботою з дозволами."
type: self
topic: 27
---

## Мета роботи

- **Освітня:** сформувати вміння використовувати апаратні можливості мобільного пристрою (камеру, геолокацію, сенсори, вібрацію, біометрію) в застосунку Expo з коректним запитом дозволів.
- **Розвиваюча:** розвивати навички роботи з асинхронними потоками даних від пристрою, оптимізації енергоспоживання та обробки відмов у доступі.
- **Виховна:** виховувати повагу до приватності користувачів, розуміння правових та етичних аспектів збору геолокаційних і біометричних даних.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub із застосунком «Польовий помічник», відеозапис демонстрації роботи всіх вкладок на **фізичному пристрої** та опис використаних дозволів у `README.md`.
:::

## Короткі теоретичні відомості

Мобільні пристрої мають апаратні компоненти, недоступні або обмежено доступні у вебі: камери, приймач GNSS, акселерометр, гіроскоп, магнітометр, барометр, вібромотор, сканери відбитків і обличчя. **Expo SDK** надає до них уніфікований JavaScript-інтерфейс для Android та iOS.

| Бібліотека | Головне API |
|---|---|
| `expo-camera` | `CameraView` (проп `facing`, `onBarcodeScanned`, `barcodeScannerSettings`, `takePictureAsync` через ref), хук `useCameraPermissions` |
| `expo-location` | `requestForegroundPermissionsAsync`, `getCurrentPositionAsync`, `watchPositionAsync`, `reverseGeocodeAsync`, `hasServicesEnabledAsync` |
| `expo-sensors` | `Accelerometer`, `Gyroscope`, `Magnetometer`, `Pedometer`: `addListener` → підписка, `setUpdateInterval(ms)` |
| `expo-haptics` | `impactAsync`, `notificationAsync`, `selectionAsync` |
| `expo-local-authentication` | `hasHardwareAsync`, `isEnrolledAsync`, `authenticateAsync` |

**Дозволи** поділяють на звичайні та небезпечні (камера, мікрофон, геолокація, контакти). Небезпечні потребують явної згоди користувача під час виконання, а магазини вимагають пояснювати мету (тексти `NSCameraUsageDescription` тощо на iOS).

Сценарій роботи з дозволом:

```text
перевірити статус ─▶ granted? ─так─▶ використовувати функцію
        │ ні
        ▼
canAskAgain? ─так─▶ пояснити навіщо ─▶ requestPermission()
        │ ні
        ▼
пояснення + кнопка «Відкрити налаштування» (Linking.openSettings())
```

```tsx title="app/(tabs)/scanner.tsx (основа)"
import { CameraView, useCameraPermissions } from 'expo-camera';
import { useState } from 'react';
import { View, Text, Button } from 'react-native';

export default function Scanner() {
  const [permission, requestPermission] = useCameraPermissions();
  const [data, setData] = useState<string | null>(null);

  if (!permission) return null; // статус ще завантажується
  if (!permission.granted) {
    return <Button title="Надати доступ до камери" onPress={requestPermission} />;
  }

  return (
    <View style={{ flex: 1 }}>
      <CameraView
        style={{ flex: 1 }}
        barcodeScannerSettings={{ barcodeTypes: ['qr'] }}
        onBarcodeScanned={data ? undefined : ({ data }) => setData(data)}
      />
      {data && <Text>Результат: {data}</Text>}
    </View>
  );
}
```

## Завдання

Усі завдання інтегруйте в один застосунок **«Польовий помічник»** з окремою вкладкою для кожної можливості (Expo Router, група `(tabs)`).

```bash
npx create-expo-app@latest field-helper
cd field-helper
npx expo install expo-camera expo-location expo-sensors expo-haptics expo-local-authentication
```

### Завдання 1. Камера та сканер QR-кодів

Вкладка **«Сканер»**:

1. Запит дозволу з поясненням мети («Камера потрібна, щоб сканувати QR-коди аудиторій і квитків»).
2. Сканування QR-коду з виведенням результату і кнопкою «Сканувати ще раз» (скидає `data` в `null`).
3. Перемикання камери: `facing={facing}`, де `facing` — `'back' | 'front'`.
4. Зйомка фото з мініатюрою:

```tsx
const cameraRef = useRef<CameraView>(null);
const [photo, setPhoto] = useState<string | null>(null);

const takePhoto = async () => {
  const result = await cameraRef.current?.takePictureAsync({ quality: 0.5 });
  if (result) setPhoto(result.uri);
};
// <CameraView ref={cameraRef} ... />  {photo && <Image source={{ uri: photo }} style={styles.thumb} />}
```

5. Якщо результат — URL (`/^https?:\/\//`), покажіть `Alert` з кнопкою «Відкрити», що викликає `Linking.openURL(data)`.

### Завдання 2. Геолокація

Вкладка **«Де я?»**:

1. Перевірте `Location.hasServicesEnabledAsync()` і дозвіл `requestForegroundPermissionsAsync()`; обробіть обидві відмови зрозумілим повідомленням.
2. Отримайте координати (`getCurrentPositionAsync`) і покажіть широту, довготу та точність `coords.accuracy` у метрах.
3. Виконайте зворотне геокодування (`reverseGeocodeAsync`) — місто й вулиця.
4. Режим «Записати маршрут»: відстеження з підрахунком відстані за формулою гаверсинуса.

```tsx title="src/geo.ts"
type Point = { latitude: number; longitude: number };

export function haversine(a: Point, b: Point): number {
  const R = 6371e3; // радіус Землі, м
  const toRad = (d: number) => (d * Math.PI) / 180;
  const dLat = toRad(b.latitude - a.latitude);
  const dLon = toRad(b.longitude - a.longitude);
  const h = Math.sin(dLat / 2) ** 2
    + Math.cos(toRad(a.latitude)) * Math.cos(toRad(b.latitude)) * Math.sin(dLon / 2) ** 2;
  return 2 * R * Math.asin(Math.sqrt(h));
}
```

```tsx
useEffect(() => {
  if (!tracking) return;
  let sub: Location.LocationSubscription | undefined;
  Location.watchPositionAsync(
    { accuracy: Location.Accuracy.High, distanceInterval: 10 },
    (loc) => setPoints((prev) => [...prev, loc.coords]),
  ).then((s) => { sub = s; });
  return () => sub?.remove(); // обов'язково зупиняємо відстеження
}, [tracking]);

const distance = points.slice(1).reduce((sum, p, i) => sum + haversine(points[i], p), 0);
```

**Перевірка в емуляторі Android:** Extended Controls → Location → Routes дозволяє «прогнати» маршрут.

### Завдання 3. Сенсори та тактильний відгук

Вкладка **«Рівень»** — віртуальний будівельний рівень:

1. Підпишіться на `Accelerometer` з `setUpdateInterval(100)`.
2. Зміщуйте кульку всередині кола відповідно до нахилу (`x`, `y` у одиницях g, приблизно від -1 до 1).
3. Коли відхилення менше **0,05 g** за обома осями — змініть колір індикатора на зелений і викличте `Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success)` **не частіше одного разу на 2 секунди**.

```tsx
const lastBuzz = useRef(0);

useEffect(() => {
  Accelerometer.setUpdateInterval(100);
  const sub = Accelerometer.addListener(({ x, y }) => {
    setTilt({ x, y });
    const level = Math.abs(x) < 0.05 && Math.abs(y) < 0.05;
    if (level && Date.now() - lastBuzz.current > 2000) {
      lastBuzz.current = Date.now();
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
    }
  });
  return () => sub.remove();
}, []);

// зміщення кульки: transform: [{ translateX: -tilt.x * 100 }, { translateY: tilt.y * 100 }]
```

### Завдання 4. Біометрія та керування дозволами

1. Вкладка **«Нотатки»** відкривається лише після біометричної автентифікації:

```tsx
const hasHardware = await LocalAuthentication.hasHardwareAsync();
const enrolled = await LocalAuthentication.isEnrolledAsync();

const result = await LocalAuthentication.authenticateAsync({
  promptMessage: 'Підтвердіть особу, щоб відкрити нотатки',
  cancelLabel: 'Скасувати',
  disableDeviceFallback: false, // дозволяє PIN-код/пароль пристрою
});
if (result.success) setUnlocked(true);
```

Якщо біометрії немає (`!hasHardware || !enrolled`) — повідомте про це і запропонуйте вхід за PIN-кодом пристрою (той самий `authenticateAsync` з fallback).

2. Екран **«Дозволи»**: статус кожного дозволу (камера — `Camera.getCameraPermissionsAsync()`, геолокація — `Location.getForegroundPermissionsAsync()`) з позначками «надано / заборонено / не запитано» та кнопкою `Linking.openSettings()`.
3. Додайте українські тексти пояснень у `app.json` через плагіни (застосовуються в development build):

```json title="app.json (фрагмент)"
{
  "expo": {
    "plugins": [
      ["expo-camera", { "cameraPermission": "Камера потрібна для сканування QR-кодів і фото обладнання" }],
      ["expo-location", { "locationWhenInUsePermission": "Геолокація потрібна, щоб показати, де ви, і записати маршрут" }],
      ["expo-local-authentication", { "faceIDPermission": "Face ID захищає ваші нотатки" }]
    ]
  }
}
```

:::tip[Додаткове завдання (третій рівень)]
Розробіть прототип застосунку для інвентаризації обладнання коледжу: сканування QR-кодів на техніці, фото стану, автоматичне додавання координат і дати, збереження записів у локальному сховищі (`expo-sqlite` або AsyncStorage) зі списком і пошуком.
:::

## Методичні рекомендації

- Опрацюйте в документації Expo SDK описи бібліотек `expo-camera`, `expo-location`, `expo-sensors`, `expo-haptics`, `expo-local-authentication` та розділ «Permissions».
- Тестуйте на **фізичному пристрої**: емулятори обмежено підтримують камеру, сенсори та вібрацію. Більшість модулів працює в Expo Go.
- Запитуйте лише ті дозволи, які дійсно потрібні, і лише тоді, коли користувач відкрив відповідну функцію.
- Підписки на сенсори та відстеження геолокації споживають батарею — завжди викликайте `remove()` під час розмонтування і задавайте розумну частоту оновлень. Для вкладок можна зупиняти підписку, коли вкладка не у фокусі (`useFocusEffect`).
- Координати — персональні дані: не надсилайте їх нікуди без згоди користувача і опишіть у README, що і навіщо збирається.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Камера і сканер | 3 | Дозвіл з поясненням, QR, повторне сканування, перемикання камери, фото, відкриття URL |
| Геолокація | 3 | Перевірка служб і дозволу, координати з точністю, адреса, маршрут і відстань, відписка |
| Сенсори та haptics | 2 | Рівень реагує на нахил, індикатор, обмеження частоти вібрації, відписка |
| Біометрія і дозволи | 3 | Захист нотаток, fallback на PIN, екран статусів, `openSettings`, тексти в `app.json` |
| Звіт | 1 | Відео з фізичного пристрою, опис дозволів у README |

## Контрольні питання

1. Який хук використовується для запиту дозволу на камеру в `expo-camera`?
2. Яка функція отримує поточні координати пристрою?
3. Для чого призначений метод `setUpdateInterval` у сенсорах?
4. Яка бібліотека Expo відповідає за біометричну автентифікацію?
5. Чому підписки на сенсори та геолокацію потрібно скасовувати під час розмонтування компонента?
6. Як правильно спроєктувати сценарій, коли користувач відмовив у дозволі?
7. Які дані про користувача можна отримати з геолокації і чому вони вважаються чутливими?

## Рекомендована література

1. Expo Documentation [Електронний ресурс]. – Режим доступу: https://docs.expo.dev/.
2. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
3. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
