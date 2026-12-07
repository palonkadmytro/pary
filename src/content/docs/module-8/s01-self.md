---
title: "Вступ до React Native CLI"
description: "Налаштовуєте середовище для Android/iOS, створюєте проєкт React Native CLI і верстаєте екран-візитівку з базових компонентів."
type: self
topic: 19
---

## Мета роботи

- **Освітня:** сформувати знання про архітектуру React Native та вміння створювати й запускати мобільний застосунок за допомогою React Native CLI.
- **Розвиваюча:** розвивати вміння самостійно налаштовувати середовище розробки та аналізувати відмінності між веб- і мобільною розробкою.
- **Виховна:** виховувати наполегливість у подоланні технічних труднощів і зацікавленість у створенні мобільних продуктів для українських користувачів.

:::note[Обсяг і звітність]
**1 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub з проєктом, скриншоти застосунку на емуляторі (Android та, за можливості, iOS) і результат команди `npx react-native doctor`.
:::

## Короткі теоретичні відомості

**React Native** — фреймворк для створення нативних мобільних застосунків на JavaScript/TypeScript і React. На відміну від гібридних рішень (WebView), компоненти React Native відображаються **справжніми нативними елементами** інтерфейсу Android та iOS.

**Нова архітектура** (за замовчуванням з версії 0.76, а з 0.82 — єдина можлива) складається з:

| Частина | Призначення |
|---|---|
| **Fabric** | Рушій рендерингу: синхронно перетворює дерево React на нативні View |
| **TurboModules** | Нативні модулі, що завантажуються ліниво й мають типізований інтерфейс |
| **JSI** | JavaScript Interface — прямий виклик C++/нативного коду з JS без серіалізації в JSON |
| **Hermes** | Рушій JavaScript, оптимізований для мобільних пристроїв |

**React Native CLI** створює «голий» (bare) проєкт з каталогами `android` та `ios`, що містять звичайні нативні проєкти. Це дає повний контроль над нативним кодом, але потребує Android Studio та Xcode. **Metro** — збирач JavaScript-коду, аналог Vite/webpack для React Native.

:::tip[CLI чи Expo?]
На парах ми працюємо з **Expo** (див. роботу «Огляд Expo»): саме його рекомендує документація React Native для нових проєктів. Ця робота потрібна, щоб зрозуміти, що лежить «під капотом»: Expo генерує ті самі каталоги `android` та `ios` командою `npx expo prebuild`.
:::

### Базові компоненти

| Веб (HTML) | React Native | Примітка |
|---|---|---|
| `<div>` | `View` | Контейнер, Flexbox за замовчуванням |
| `<p>`, `<span>` | `Text` | Увесь текст — **лише** всередині `Text` |
| `<img>` | `Image` | Для мережевих зображень обов'язкові розміри |
| `<input>` | `TextInput` | |
| `<button>` | `Pressable` | Універсальний обробник натискань |
| `overflow: auto` | `ScrollView` | Для довгих списків — `FlatList` |

Стилі — це JavaScript-об'єкти з властивостями у camelCase (`backgroundColor`, `fontSize`). Розміри — безрозмірні числа (density-independent pixels). Розмітка будується на Flexbox, але `flexDirection` за замовчуванням — `'column'`. Для відмінностей між платформами є модуль `Platform` (`Platform.OS`, `Platform.select`).

```tsx title="App.tsx"
import { View, Text, StyleSheet, Platform } from 'react-native';
import { SafeAreaProvider, SafeAreaView } from 'react-native-safe-area-context';

export default function App() {
  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <View style={styles.card}>
          <Text style={styles.title}>Привіт, React Native!</Text>
          <Text>Платформа: {Platform.OS}</Text>
        </View>
      </SafeAreaView>
    </SafeAreaProvider>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  card: { padding: 20, borderRadius: 12, backgroundColor: '#ffd500' },
  title: { fontSize: 22, fontWeight: 'bold', color: '#0057b7' },
});
```

:::note
Вбудований `SafeAreaView` з `react-native` застарів (працює лише на iOS). Використовуйте `SafeAreaView` з пакета `react-native-safe-area-context` — у свіжому шаблоні CLI він уже встановлений.
:::

## Завдання

### Завдання 1. Налаштування середовища та перший запуск

1. Встановіть **Node.js LTS**, **JDK 17** та **Android Studio** (з Android SDK, Platform Tools і емулятором). Створіть віртуальний пристрій (AVD) у Device Manager.
2. Задайте змінні середовища `ANDROID_HOME` і додайте `platform-tools` у `PATH` (див. розділ «Set Up Your Environment» документації).
3. На macOS додатково встановіть Xcode та CocoaPods — тоді зможете запускати й iOS-версію.
4. Перевірте середовище та створіть проєкт:

```bash
npx react-native doctor          # усі пункти мають бути зеленими
npx @react-native-community/cli@latest init BusinessCard
cd BusinessCard
npm start                        # термінал 1: Metro
npm run android                  # термінал 2 (або npm run ios на macOS)
```

5. Змініть текст на головному екрані в `App.tsx`, збережіть файл і переконайтеся, що спрацював **Fast Refresh** (оновлення без втрати стану).
6. Відкрийте меню розробника (`Ctrl+M` в емуляторі Android, `Cmd+D` у симуляторі iOS або клавіша `d` у терміналі Metro) і роздивіться пункти.
7. У `README.md` опишіть структуру проєкту:

| Файл/каталог | Призначення (заповніть) |
|---|---|
| `android/` | … |
| `ios/` | … |
| `App.tsx` | … |
| `index.js` | … |
| `metro.config.js` | … |
| `package.json` | … |

**Очікуваний результат:** застосунок запускається на емуляторі, зміни в коді з'являються за секунду, `doctor` не показує помилок для Android.

### Завдання 2. Екран-візитівка

Створіть екран електронної візитівки студента:

- фото (`Image` з локального файлу `assets/photo.jpg` або URL);
- ім'я, спеціальність, назва коледжу;
- перелік навичок у вигляді «чипів»;
- кнопка `Pressable` «Зв'язатися», що відкриває поштовий клієнт.

Вимоги до коду: стилі через `StyleSheet.create`, розташування на Flexbox, різні тіні для платформ через `Platform.select`.

```tsx title="App.tsx (фрагмент)"
import { Image, Linking, Pressable, Text, View, StyleSheet, Platform } from 'react-native';

const skills = ['HTML', 'CSS', 'TypeScript', 'React'];

export function BusinessCard() {
  return (
    <View style={styles.card}>
      <Image source={require('./assets/photo.jpg')} style={styles.photo} />
      <Text style={styles.name}>Олена Коваленко</Text>
      <Text style={styles.muted}>Інженерія програмного забезпечення</Text>

      <View style={styles.skills}>
        {skills.map((s) => (
          <Text key={s} style={styles.chip}>{s}</Text>
        ))}
      </View>

      <Pressable
        onPress={() => Linking.openURL('mailto:olena@example.com')}
        style={({ pressed }) => [styles.button, pressed && { opacity: 0.7 }]}
      >
        <Text style={styles.buttonText}>Зв'язатися</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    margin: 24, padding: 24, borderRadius: 16, backgroundColor: '#fff', alignItems: 'center',
    ...Platform.select({
      android: { elevation: 6 },
      ios: { shadowColor: '#000', shadowOpacity: 0.15, shadowRadius: 10, shadowOffset: { width: 0, height: 4 } },
    }),
  },
  photo: { width: 120, height: 120, borderRadius: 60, marginBottom: 12 },
  name: { fontSize: 22, fontWeight: '700' },
  muted: { color: '#666', marginTop: 4 },
  skills: { flexDirection: 'row', flexWrap: 'wrap', gap: 8, marginVertical: 16, justifyContent: 'center' },
  chip: { paddingHorizontal: 12, paddingVertical: 4, borderRadius: 999, backgroundColor: '#e8f0fb', color: '#0057b7' },
  button: { backgroundColor: '#0057b7', paddingVertical: 12, paddingHorizontal: 32, borderRadius: 10 },
  buttonText: { color: '#fff', fontWeight: '600' },
});
```

**Очікуваний результат:** охайна картка по центру екрана; на Android тінь створюється `elevation`, на iOS — властивостями `shadow*`; натискання кнопки відкриває поштовий застосунок (в емуляторі без пошти може з'явитися повідомлення про відсутність застосунку — це нормально).

:::tip[Додаткове завдання (третій рівень)]
Додайте перемикання світлої та темної теми з урахуванням системних налаштувань — хук `useColorScheme()` з `react-native`. Змініть тему емулятора (Settings → Display → Dark theme) і перевірте, що візитівка перемальовується.
:::

## Методичні рекомендації

- Перед виконанням опрацюйте розділи «Set Up Your Environment», «Core Components and Native Components» та «Style» документації React Native, а також відповідні розділи посібника Sakhniuk M., Boduch A.
- Збирання для iOS можливе **лише на macOS з Xcode**. На Windows/Linux достатньо Android-емулятора або фізичного телефону з увімкненим налагодженням USB (`adb devices` має його показати).
- Перший `npm run android` триває кілька хвилин — Gradle завантажує залежності. Наступні запуски значно швидші.
- Якщо збирання падає, спершу виконайте `npx react-native doctor`, далі `cd android && ./gradlew clean`. Найчастіші причини — неправильна версія JDK або не задано `ANDROID_HOME`.
- Пам'ятайте: HTML-тегів немає. Текст поза `Text` спричиняє помилку *Text strings must be rendered within a `<Text>` component*.
- Не комітьте каталоги `node_modules`, `android/build`, `ios/Pods` — вони вже є в `.gitignore` шаблону.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Середовище | 2 | Звіт `doctor` без помилок для Android, застосунок запускається на емуляторі/пристрої |
| Структура проєкту | 2 | У README правильно описано призначення `android`, `ios`, `App.tsx`, `index.js`, `metro.config.js` |
| Верстка візитівки | 3 | Усі елементи присутні, Flexbox, `StyleSheet`, охайний вигляд на різних розмірах екрана |
| Взаємодія | 2 | `Pressable` з візуальним відгуком, `Linking.openURL('mailto:…')` |
| Платформні відмінності | 1 | `Platform.select` для тіней, коректний вигляд на Android |
| Розуміння | 2 | Відповіді на контрольні питання, вміння пояснити код |

## Контрольні питання

1. Який компонент React Native є аналогом `div`?
2. Що таке Metro і яку роль він виконує?
3. Яка команда створює проєкт за допомогою React Native CLI?
4. Яке значення `flexDirection` використовується за замовчуванням у React Native?
5. Чим React Native відрізняється від гібридних застосунків на основі WebView?
6. Які переваги та недоліки має React Native CLI порівняно з Expo?
7. Що таке JSI і чому нова архітектура швидша за стару?

## Рекомендована література

1. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
2. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
3. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
