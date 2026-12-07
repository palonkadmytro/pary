---
title: "Нативні модулі та робота з плагінами"
description: "Підключаєте нативну бібліотеку через development build, пишете власний модуль на Expo Modules API (Kotlin/Swift) і конфігураційний плагін, аналізуєте сторонні залежності."
type: self
topic: 24
---

## Мета роботи

- **Освітня:** сформувати знання про механізми взаємодії JavaScript-коду з нативними платформами та вміння підключати сторонні нативні бібліотеки, створювати development build, власні модулі Expo Modules API та конфігураційні плагіни.
- **Розвиваюча:** розвивати дослідницькі навички під час вивчення нативного коду Android (Kotlin) та iOS (Swift) і пошуку причин помилок збирання.
- **Виховна:** виховувати відповідальне ставлення до вибору сторонніх залежностей, оцінювання їхньої якості та підтримки спільнотою.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub з проєктом (каталоги `modules` і `plugins`), скриншоти застосунку з даними нативного модуля, фрагменти згенерованих `AndroidManifest.xml`/`Info.plist` та таблицю порівняння бібліотек у `README.md`.
:::

## Короткі теоретичні відомості

**Нативний модуль** — код мовою платформи (Kotlin/Java для Android, Swift/Objective-C для iOS), функції якого доступні з JavaScript. Він потрібен для API платформи, яких немає в React Native, та для інтеграції готових нативних SDK.

| Підхід | Як описується | Коли обирати |
|---|---|---|
| **Turbo Native Modules** | Специфікація TypeScript → **Codegen** генерує типізований C++-зв'язок; виклики через JSI без JSON | Бібліотеки для «чистого» React Native |
| **Expo Modules API** | Декларативний DSL на Kotlin і Swift: `Name`, `Function`, `AsyncFunction`, `Events`, `View` | Проєкти Expo; найпростіший спосіб, autolinking «з коробки» |

**Development build** — власна збірка з бібліотекою `expo-dev-client`. На відміну від Expo Go, вона містить **усі** нативні модулі вашого проєкту, але так само підтримує Fast Refresh JavaScript-коду. Після додавання бібліотеки з нативним кодом застосунок треба **перезібрати**.

**Конфігураційні плагіни** (config plugins) — функції, які змінюють нативні проєкти під час `npx expo prebuild`: додають дозволи в `AndroidManifest.xml`, ключі в `Info.plist`, правлять Gradle-файли. Підключаються в масиві `plugins` у `app.json`.

:::caution[Continuous Native Generation]
У підході CNG каталоги `android` та `ios` **генеруються** з конфігурації і зазвичай навіть не комітяться (`.gitignore`). Ручні правки в них зникнуть після `prebuild --clean` — усі нативні зміни оформлюйте плагінами.
:::

```kotlin title="modules/device-info/android/src/main/java/expo/modules/deviceinfo/DeviceInfoModule.kt"
package expo.modules.deviceinfo

import android.os.Build
import expo.modules.kotlin.modules.Module
import expo.modules.kotlin.modules.ModuleDefinition

class DeviceInfoModule : Module() {
  override fun definition() = ModuleDefinition {
    Name("DeviceInfo")
    Function("getModel") { "${Build.MANUFACTURER} ${Build.MODEL}" }
  }
}
```

```tsx title="modules/device-info/index.ts"
import { requireNativeModule } from 'expo';

const DeviceInfo = requireNativeModule('DeviceInfo');

export const getModel = (): string => DeviceInfo.getModel();
```

`Function` виконується синхронно і повертає значення одразу; `AsyncFunction` повертає в JS проміс і не блокує потік — для повільних операцій.

## Завдання

Потрібні Android Studio (для iOS — ще й Xcode на macOS). Проєкт: `npx create-expo-app@latest native-lab`.

### Завдання 1. Стороння нативна бібліотека та development build

1. Встановіть `expo-dev-client` і бібліотеку, яка **не працює** в Expo Go, — `react-native-mmkv` (швидке сховище ключ-значення; версія 4 побудована на Nitro Modules):

```bash
npx expo install expo-dev-client react-native-mmkv react-native-nitro-modules
npx expo run:android            # локальний development build (або run:ios)
# альтернатива — хмарна збірка:
# npx eas-cli build --profile development --platform android
```

2. Реалізуйте збереження налаштувань (тема, мова інтерфейсу):

```tsx title="src/storage/settings.ts"
import { createMMKV } from 'react-native-mmkv'; // у версії 3: new MMKV()

export const storage = createMMKV({ id: 'settings' });

export type Theme = 'light' | 'dark' | 'system';
export const getTheme = (): Theme => (storage.getString('theme') as Theme) ?? 'system';
export const setTheme = (t: Theme) => storage.set('theme', t);
```

3. Створіть екран налаштувань з перемикачами, змініть значення, **повністю закрийте** застосунок і відкрийте знову — налаштування мають зберегтися.
4. Спробуйте відкрити той самий проєкт в Expo Go і запишіть у README, яку помилку отримали і чому.

### Завдання 2. Власний модуль Expo Modules API

1. Створіть локальний модуль:

```bash
npx create-expo-module@latest --local
# назва: device-info → з'явиться каталог modules/device-info
```

2. Роздивіться згенеровані файли: `android/…/*.kt`, `ios/*.swift`, `index.ts`, `expo-module.config.json`.
3. Реалізуйте синхронну `getModel()` і асинхронну `getBatteryLevel()`. Для Android використайте `BatteryManager`:

```kotlin
AsyncFunction("getBatteryLevel") {
  val bm = appContext.reactContext?.getSystemService(android.content.Context.BATTERY_SERVICE)
    as android.os.BatteryManager
  bm.getIntProperty(android.os.BatteryManager.BATTERY_PROPERTY_CAPACITY)
}
```

Для iOS (за наявності macOS) — `UIDevice.current.isBatteryMonitoringEnabled = true` і `UIDevice.current.batteryLevel * 100`. Мінімально достатньо однієї платформи.

4. Опишіть типи в TypeScript і виведіть дані на екрані:

```tsx title="modules/device-info/index.ts"
import { requireNativeModule } from 'expo';

type DeviceInfoModule = {
  getModel(): string;
  getBatteryLevel(): Promise<number>;
};

const DeviceInfo = requireNativeModule<DeviceInfoModule>('DeviceInfo');

export const getModel = () => DeviceInfo.getModel();
export const getBatteryLevel = () => DeviceInfo.getBatteryLevel();
```

5. Перезберіть застосунок (`npx expo run:android`) — зміни в Kotlin не підхоплюються Fast Refresh.

**Очікуваний результат:** на екрані «Пристрій: Google sdk_gphone64 · Заряд: 100 %» (в емуляторі заряд можна змінити в Extended Controls → Battery).

### Завдання 3. Конфігураційний плагін

1. Напишіть плагін `withCollegeConfig`, що додає в `AndroidManifest.xml` метадані `college_name` у вузол `application`, а в `Info.plist` — ключ `CollegeName`:

```js title="plugins/withCollegeConfig.js"
const { withAndroidManifest, withInfoPlist, AndroidConfig } = require('expo/config-plugins');

module.exports = function withCollegeConfig(config, { name }) {
  config = withAndroidManifest(config, (cfg) => {
    const app = AndroidConfig.Manifest.getMainApplicationOrThrow(cfg.modResults);
    AndroidConfig.Manifest.addMetaDataItemToMainApplication(app, 'college_name', name);
    return cfg;
  });
  return withInfoPlist(config, (cfg) => {
    cfg.modResults.CollegeName = name;
    return cfg;
  });
};
```

2. Підключіть його в `app.json`:

```json
{ "expo": { "plugins": [["./plugins/withCollegeConfig", { "name": "Фаховий коледж" }]] } }
```

3. Згенеруйте нативні проєкти та перевірте результат:

```bash
npx expo prebuild --clean
grep -n "college_name" android/app/src/main/AndroidManifest.xml
grep -n -A1 "CollegeName" ios/*/Info.plist
```

### Завдання 4. Аналіз сторонніх бібліотек

За допомогою [reactnative.directory](https://reactnative.directory) оберіть **по дві** бібліотеки для трьох задач: локальне сховище, анімації, робота з картами. Заповніть таблицю:

| Задача | Бібліотека | Нова архітектура | Expo | Config plugin | Останній реліз | Завантаження/тиж. | Ліцензія |
|---|---|---|---|---|---|---|---|
| Сховище | `react-native-mmkv` | | | | | | |
| Сховище | `@react-native-async-storage/async-storage` | | | | | | |
| … | | | | | | | |

Під таблицею обґрунтуйте вибір для кожної задачі (2–3 речення).

:::tip[Додаткове завдання (третій рівень)]
Розробіть нативний модуль, що надсилає подію в JavaScript під час зміни стану мережі або заряду батареї (`Events("onBatteryChange")` + `sendEvent` в Expo Modules API), та продемонструйте підписку в компоненті через хук `useEvent` з пакета `expo` з відпискою під час розмонтування.
:::

## Методичні рекомендації

- Опрацюйте розділи «Development builds», «Expo Modules API: Get started», «Config plugins» документації Expo та розділ «Native Modules» (Turbo Native Modules) документації React Native.
- Помилки збирання читайте **знизу вгору** — перша справжня причина зазвичай за кілька рядків до `BUILD FAILED`. Шукайте її текст у issues бібліотеки.
- Якщо після змін у плагіні нічого не змінилося — ви забули `prebuild --clean`.
- Оцінюючи бібліотеку, дивіться не лише на зірки: підтримка нової архітектури, сумісність з Expo, дата останнього релізу, кількість відкритих issues і хто підтримує проєкт.
- Каталоги `android` та `ios` додайте в `.gitignore`, а у звіт вставте лише фрагменти згенерованих файлів.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Development build | 2 | Збірка створена, MMKV зберігає налаштування після перезапуску, пояснено помилку в Expo Go |
| Власний модуль | 4 | `getModel` і `getBatteryLevel` працюють, коректні типи TS, дані на екрані |
| Config plugin | 3 | Плагін додає метадані й ключ plist, результат підтверджено фрагментами |
| Аналіз бібліотек | 2 | Таблиця за всіма критеріями, обґрунтований вибір |
| Розуміння | 1 | Відповіді на контрольні питання |

## Контрольні питання

1. Що таке нативний модуль і коли він потрібен?
2. Чим development build відрізняється від Expo Go?
3. Яка команда генерує каталоги `android` та `ios` у проєкті Expo?
4. Яка роль інструмента Codegen у новій архітектурі React Native?
5. Чому в підході Continuous Native Generation не рекомендується вручну редагувати каталоги `android` та `ios`?
6. Поясніть різницю між `Function` та `AsyncFunction` в Expo Modules API.
7. Які ризики пов'язані з використанням бібліотек, що давно не оновлювалися?

## Рекомендована література

1. Expo Documentation [Електронний ресурс]. – Режим доступу: https://docs.expo.dev/.
2. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
3. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
4. TypeScript Documentation [Електронний ресурс]. – Режим доступу: https://www.typescriptlang.org/docs/.
