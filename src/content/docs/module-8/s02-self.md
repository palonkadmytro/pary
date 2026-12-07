---
title: "Особливості навігації в React Native (React Navigation)"
description: "Будуєте путівник Україною зі стековою, вкладковою та вкладеною навігацією, типізуєте маршрути й налаштовуєте глибокі посилання — у React Navigation та Expo Router."
type: self
topic: 20
---

## Мета роботи

- **Освітня:** сформувати вміння організовувати навігацію в мобільному застосунку за допомогою бібліотеки React Navigation: стекову, вкладкову та вкладену навігацію з передаванням параметрів.
- **Розвиваюча:** розвивати навички проєктування структури екранів мобільного застосунку та аналізу сценаріїв переміщення користувача.
- **Виховна:** виховувати турботу про зручність і доступність інтерфейсів для всіх користувачів, зокрема людей з інвалідністю.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub із проєктом, схему навігації (діаграму екранів і переходів) у `README.md` та відеозапис або серію скриншотів, що демонструють переходи й відкриття за глибоким посиланням.
:::

## Короткі теоретичні відомості

У мобільних застосунках немає адресного рядка, тому навігацію реалізують **навігатори**, які зберігають стан — дерево маршрутів. **React Navigation** (версія 7) — найпопулярніша бібліотека: стек (stack), вкладки (tabs), бічне меню (drawer).

| Поняття | Опис |
|---|---|
| `NavigationContainer` | Кореневий компонент, зберігає стан навігації всього застосунку |
| `createNativeStackNavigator()` | Стек з нативними переходами платформи; повертає `Navigator` і `Screen` |
| `createBottomTabNavigator()` | Нижня панель вкладок з іконками |
| `navigation` | Методи `navigate(name, params)`, `push`, `goBack`, `popToTop`, `setOptions` |
| `route.params` | Параметри поточного маршруту |
| `useNavigation`, `useRoute` | Доступ до `navigation` і `route` з будь-якого вкладеного компонента |
| `linking` | Проп контейнера для глибоких посилань (`guideua://place/5`) |

`navigate` переходить на екран, а якщо він уже є у стеку — повертається до нього; `push` завжди додає новий екземпляр. Навігатори можна **вкладати**: кожна вкладка може мати власний стек.

```tsx title="App.tsx — React Navigation"
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator, type NativeStackScreenProps } from '@react-navigation/native-stack';
import { Text } from 'react-native';

type RootStackParamList = {
  Cities: undefined;
  Places: { cityId: number; cityName: string };
};

const Stack = createNativeStackNavigator<RootStackParamList>();

function PlacesScreen({ route }: NativeStackScreenProps<RootStackParamList, 'Places'>) {
  return <Text>Пам'ятки міста {route.params.cityName}</Text>;
}

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Cities" component={CitiesScreen} options={{ title: 'Міста' }} />
        <Stack.Screen
          name="Places"
          component={PlacesScreen}
          options={({ route }) => ({ title: route.params.cityName })}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

### Те саме в Expo Router

Наші проєкти Expo за замовчуванням використовують **Expo Router** — файлову маршрутизацію, **побудовану на React Navigation**. Навігатори ті самі (`Stack`, `Tabs` — це обгортки над native-stack і bottom-tabs), але маршрути задає структура каталогу `app/`, а `NavigationContainer` і `linking` створюються автоматично.

| React Navigation | Expo Router |
|---|---|
| `<Stack.Screen name="Places" />` | файл `app/places/[cityId].tsx` |
| `navigation.navigate('Places', { cityId: 3 })` | `router.push('/places/3')` або `<Link href="/places/3">` |
| `route.params.cityId` | `useLocalSearchParams<{ cityId: string }>()` |
| `createBottomTabNavigator()` | `app/(tabs)/_layout.tsx` з `<Tabs>` |
| `linking` з `config.screens` | працює «з коробки»: кожен файл має URL |
| `popToTop()` | `router.dismissAll()` |

```tsx title="app/(tabs)/guide/_layout.tsx — Expo Router"
import { Stack } from 'expo-router';

export default function GuideLayout() {
  return <Stack screenOptions={{ headerTintColor: '#0057b7' }} />;
}
```

:::caution
Параметри в URL Expo Router завжди **рядки**: `Number(cityId)` перед пошуком у масиві.
:::

## Завдання

Предметна область — **«Путівник Україною»**: список міст → пам'ятки міста → детальна сторінка пам'ятки. Дані зберігайте в локальному масиві `data/places.ts`. Виконуйте завдання **або** на React Navigation (як у документі), **або** на Expo Router — у README вкажіть, що обрали, і для обраного варіанта коротко опишіть, як те саме зробити іншим способом.

```bash
# React Navigation у проєкті Expo
npx expo install @react-navigation/native @react-navigation/native-stack \
  @react-navigation/bottom-tabs react-native-screens react-native-safe-area-context
# для React Native CLI після встановлення (macOS): cd ios && pod install
```

### Завдання 1. Стекова навігація путівника

1. Створіть три екрани в Native Stack: `Cities` (список міст у `FlatList`), `Places` (пам'ятки вибраного міста), `PlaceDetails` (опис, фото, рік заснування).
2. Передавайте між екранами **лише ідентифікатори** (`cityId`, `placeId`), а сам об'єкт знаходьте в масиві.
3. Формуйте заголовок динамічно: `options={({ route }) => ({ title: ... })}` або `navigation.setOptions` (в Expo Router — `<Stack.Screen options={{ title }} />` всередині екрана).
4. На `PlaceDetails` додайте кнопку «До списку міст» з `navigation.popToTop()` (Expo Router: `router.dismissAll()`).
5. Перевірте апаратну кнопку «Назад» на Android — вона має повертати на попередній екран стека.

**Очікуваний результат:** Міста → Київ → Софійський собор → «До списку міст» повертає на перший екран без накопичення історії.

### Завдання 2. Вкладки та вкладена навігація

1. Додайте нижню панель з трьома вкладками: «Путівник» (стек із завдання 1), «Обране», «Профіль».
2. Налаштуйте іконки через `@expo/vector-icons` (Ionicons) і бейдж з кількістю обраних пам'яток (`tabBarBadge`).
3. Створіть `FavoritesContext` з функціями `toggle(id)` і `isFavorite(id)`; кнопка «В обране» на `PlaceDetails` змінює стан, бейдж оновлюється миттєво.

```tsx title="app/(tabs)/_layout.tsx — Expo Router"
import { Tabs } from 'expo-router';
import Ionicons from '@expo/vector-icons/Ionicons';
import { useFavorites } from '@/context/FavoritesContext';

export default function TabsLayout() {
  const { ids } = useFavorites();
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: '#0057b7' }}>
      <Tabs.Screen name="guide" options={{ title: 'Путівник', headerShown: false,
        tabBarIcon: ({ color, size }) => <Ionicons name="map" color={color} size={size} /> }} />
      <Tabs.Screen name="favorites" options={{ title: 'Обране',
        tabBarBadge: ids.length || undefined,
        tabBarIcon: ({ color, size }) => <Ionicons name="heart" color={color} size={size} /> }} />
      <Tabs.Screen name="profile" options={{ title: 'Профіль',
        tabBarIcon: ({ color, size }) => <Ionicons name="person" color={color} size={size} /> }} />
    </Tabs>
  );
}
```

У React Navigation аналогічно: `Tab.Navigator` з `Tab.Screen name="Guide" component={GuideStack}`, де `GuideStack` — компонент зі стеком із завдання 1. Не забудьте `headerShown: false` для вкладки зі стеком, щоб не було двох заголовків.

### Завдання 3. Типізація та глибокі посилання

1. Опишіть типи параметрів **для всіх навігаторів** (`RootStackParamList`, `TabParamList`) і використайте типізовані `useNavigation`/`useRoute`. Для вкладених навігаторів застосуйте `CompositeScreenProps` або глобальне оголошення:

```tsx title="types/navigation.ts"
import type { NavigatorScreenParams } from '@react-navigation/native';

export type GuideStackParamList = {
  Cities: undefined;
  Places: { cityId: number };
  PlaceDetails: { placeId: number };
};
export type TabParamList = {
  Guide: NavigatorScreenParams<GuideStackParamList>;
  Favorites: undefined;
  Profile: undefined;
};

declare global {
  namespace ReactNavigation {
    interface RootParamList extends TabParamList {}
  }
}
```

2. Налаштуйте deep link `guideua://place/:id`, що відкриває `PlaceDetails`:
   - React Navigation — проп `linking={{ prefixes: ['guideua://'], config: { screens: { Guide: { screens: { PlaceDetails: 'place/:placeId' } } } } }}`;
   - Expo Router — `"scheme": "guideua"` в `app.json` і файл `app/place/[id].tsx` (або перенаправлення на відповідний екран вкладки). У Expo Router увімкніть `experiments.typedRoutes`, щоб `href` перевірялися TypeScript.
3. Перевірте (власна схема потребує development build; в Expo Go використовуйте `exp://…/--/place/3`):

```bash
npx uri-scheme open guideua://place/3 --android
# або
adb shell am start -W -a android.intent.action.VIEW -d "guideua://place/3"
```

**Очікуваний результат:** команда відкриває застосунок одразу на сторінці пам'ятки №3, кнопка «Назад» веде до списку.

:::tip[Додаткове завдання (третій рівень)]
Додайте бічне меню (Drawer) з розділами «Про застосунок» та «Налаштування» (`@react-navigation/drawer` або `Drawer` з `expo-router/drawer`) і обґрунтуйте в README, на якому рівні ієрархії навігаторів його розмістити.
:::

## Методичні рекомендації

- Опрацюйте розділи «Getting started», «Hello React Navigation», «Passing parameters to routes», «Tab navigation» та «Nesting navigators» документації React Navigation 7, розділ «Expo Router» документації Expo, а також розділ про навігацію в посібнику Sakhniuk M., Boduch A.
- Спершу намалюйте схему навігації (наприклад, у Mermaid прямо в README) — так легше побачити, який навігатор куди вкладати.
- Передавайте в параметрах лише ідентифікатори та прості значення, а не цілі об'єкти чи функції: параметри серіалізуються для deep link і відновлення стану.
- Для доступності задавайте `tabBarAccessibilityLabel` і зрозумілі заголовки — їх зачитує TalkBack/VoiceOver.
- Якщо після встановлення пакетів білий екран — перезапустіть Metro з очищенням кешу: `npx expo start -c`.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Стекова навігація | 3 | Три екрани, параметри-ідентифікатори, динамічні заголовки, `popToTop`/`dismissAll`, коректна кнопка «Назад» |
| Вкладки і вкладеність | 3 | Три вкладки з іконками, стек усередині вкладки, бейдж, Context для обраного |
| Типізація | 2 | Типи всіх навігаторів, типізовані хуки, немає `any` |
| Deep link | 2 | Посилання відкриває потрібний екран, продемонстровано командою |
| Звіт | 1 | Схема навігації в README, порівняння React Navigation / Expo Router |
| Розуміння | 1 | Відповіді на контрольні питання |

## Контрольні питання

1. Який компонент є кореневим для React Navigation? Чому в Expo Router його не потрібно додавати вручну?
2. Як передати параметри під час переходу на інший екран і як їх отримати?
3. Чим метод `navigate` відрізняється від `push`?
4. Яка функція створює нижню панель вкладок? Як те саме зробити в Expo Router?
5. Чому в параметрах маршруту не рекомендують передавати складні об'єкти та функції?
6. Поясніть, як працює вкладена навігація і як вона впливає на кнопку «Назад».
7. Що таке deep link і як його перевірити на емуляторі Android?

## Рекомендована література

1. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
2. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
3. TypeScript Documentation [Електронний ресурс]. – Режим доступу: https://www.typescriptlang.org/docs/.
