---
title: "Кастомні UI-компоненти в React Native"
description: "Створюєте власну бібліотеку типізованих компонентів (кнопка, картка, поле введення) з темою, анімацією та підтримкою доступності."
type: self
topic: 21
---

## Мета роботи

- **Освітня:** сформувати вміння створювати власні багаторазові UI-компоненти в React Native з типізованими пропсами, варіантами оформлення, анімаціями та підтримкою доступності.
- **Розвиваюча:** розвивати навички декомпозиції інтерфейсу, проєктування API компонентів і створення власної дизайн-системи.
- **Виховна:** виховувати естетичний смак, повагу до національної культурної спадщини через використання українських візуальних мотивів та інклюзивність у дизайні.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub з бібліотекою компонентів, скриншоти демонстраційного екрана, коротке відео анімації та опис перевірки доступності в `README.md`.
:::

## Короткі теоретичні відомості

**Кастомний компонент** — функція, що комбінує базові компоненти (`View`, `Text`, `Pressable`) і стилі та приймає пропси. Добре спроєктований компонент має:

- зрозумілий і мінімальний набір пропсів з типами TypeScript;
- **варіанти** (`variant: 'primary' | 'outline'`), **розміри** (`size: 'sm' | 'md' | 'lg'`) і **стани** (disabled, loading, error);
- значення за замовчуванням;
- проп `style` для доповнення стилів ззовні.

Стилі об'єднують **масивом**: `[styles.base, styles[variant], style]` — пізніші значення перекривають попередні, `false`/`undefined` ігноруються. Тип для зовнішнього стилю — `StyleProp<ViewStyle>` (або `TextStyle` для тексту).

**Pressable** обробляє `onPress`, `onLongPress`, `onPressIn`, `onPressOut`; функція в пропсі `style` отримує `{ pressed }` для візуального відгуку.

```tsx title="src/components/ui/AppButton.tsx"
import { Pressable, Text, StyleSheet, type StyleProp, type ViewStyle } from 'react-native';

type Props = {
  title: string;
  onPress: () => void;
  variant?: 'primary' | 'outline';
  disabled?: boolean;
  style?: StyleProp<ViewStyle>;
};

export function AppButton({ title, onPress, variant = 'primary', disabled, style }: Props) {
  return (
    <Pressable
      onPress={onPress}
      disabled={disabled}
      accessibilityRole="button"
      accessibilityState={{ disabled }}
      style={({ pressed }) => [styles.base, styles[variant], pressed && { opacity: 0.7 }, style]}
    >
      <Text style={variant === 'primary' ? styles.textLight : styles.textDark}>{title}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  base: { paddingVertical: 12, paddingHorizontal: 20, borderRadius: 10, alignItems: 'center' },
  primary: { backgroundColor: '#0057b7' },
  outline: { borderWidth: 2, borderColor: '#0057b7' },
  textLight: { color: '#fff', fontWeight: '600' },
  textDark: { color: '#0057b7', fontWeight: '600' },
});
```

### Анімації

**Animated API** анімує значення `Animated.Value` функціями `timing`, `spring`, `sequence`, `parallel`. Параметр `useNativeDriver: true` переносить анімацію на нативний потік — вона лишається плавною навіть коли JS зайнятий. Підтримуються лише `transform` і `opacity` (не `height`, `width`, `backgroundColor`).

Альтернатива — **react-native-reanimated** (версія 4 входить у шаблон Expo SDK 54): анімації описуються хуками `useSharedValue`/`useAnimatedStyle` і виконуються на UI-потоці для будь-яких властивостей, а прості переходи можна писати CSS-подібно (`transitionProperty`, `transitionDuration`).

### Доступність

| Властивість | Призначення |
|---|---|
| `accessibilityRole` (або `role`) | Роль: `button`, `header`, `image`, `switch`, `checkbox` |
| `accessibilityLabel` | Текст, який зачитає скрінрідер (якщо видимого тексту немає) |
| `accessibilityHint` | Що станеться після дії |
| `accessibilityState` | `{ disabled, selected, checked, expanded, busy }` |
| `hitSlop` | Збільшує область натискання без зміни розміру |

Мінімальна рекомендована область натискання — **44×44 точки** (Android рекомендує 48×48 dp).

## Завдання

Проєкт створіть на Expo (`npx create-expo-app@latest ui-kit`) або React Native CLI. Компоненти — у каталозі `src/components/ui`, кожен в окремому файлі, з реекспортом через `index.ts`.

### Завдання 1. Бібліотека базових компонентів

1. Створіть файл теми з кольорами, відступами, радіусами та розмірами шрифтів:

```tsx title="src/theme.ts"
export const colors = {
  primary: '#0057b7',
  accent: '#ffd500',
  danger: '#c62828',
  text: '#1a1a1a',
  muted: '#6b7280',
  border: '#d1d5db',
  surface: '#ffffff',
} as const;

export const spacing = { xs: 4, sm: 8, md: 16, lg: 24 } as const;
export const radius = { sm: 6, md: 10, lg: 16 } as const;
export const font = { sm: 14, md: 16, lg: 20, xl: 24 } as const;
```

2. **AppButton**: варіанти `primary`, `outline`, `danger`; розміри `sm`, `md`, `lg`; проп `loading` — замість тексту `ActivityIndicator`, кнопка заблокована, `accessibilityState={{ busy: true }}`.
3. **Card**: `title`, `subtitle`, довільний вміст через `children`, проп `style`.
4. **TextField**: `label`, `hint`, `error`, стани фокусу (`onFocus`/`onBlur` змінюють колір рамки), помилки (червона рамка + текст під полем) і вимкнений стан (`editable={false}`). Приймайте решту пропсів `TextInput` через `...rest`:

```tsx title="src/components/ui/TextField.tsx (каркас)"
import { useState } from 'react';
import { TextInput, Text, View, StyleSheet, type TextInputProps } from 'react-native';
import { colors, radius, spacing } from '../../theme';

type Props = TextInputProps & { label: string; hint?: string; error?: string };

export function TextField({ label, hint, error, editable = true, ...rest }: Props) {
  const [focused, setFocused] = useState(false);
  const borderColor = error ? colors.danger : focused ? colors.primary : colors.border;

  return (
    <View style={styles.wrap}>
      <Text style={styles.label}>{label}</Text>
      <TextInput
        {...rest}
        editable={editable}
        accessibilityLabel={label}
        onFocus={(e) => { setFocused(true); rest.onFocus?.(e); }}
        onBlur={(e) => { setFocused(false); rest.onBlur?.(e); }}
        style={[styles.input, { borderColor }, !editable && styles.disabled]}
      />
      {error ? <Text style={styles.error}>{error}</Text> : hint ? <Text style={styles.hint}>{hint}</Text> : null}
    </View>
  );
}

const styles = StyleSheet.create({
  wrap: { marginBottom: spacing.md },
  label: { marginBottom: spacing.xs, fontWeight: '600' },
  input: { borderWidth: 1.5, borderRadius: radius.md, padding: spacing.sm + 4, fontSize: 16 },
  disabled: { backgroundColor: '#f3f4f6', color: colors.muted },
  hint: { color: colors.muted, marginTop: spacing.xs },
  error: { color: colors.danger, marginTop: spacing.xs },
});
```

5. Створіть демонстраційний екран (`ScrollView`), на якому показано **всі** варіанти, розміри та стани компонентів.

**Очікуваний результат:** жоден колір чи відступ не записаний у компонентах «числом» — усе береться з `theme.ts`; демонстраційний екран схожий на сторінку сторибука.

### Завдання 2. Анімований компонент і доступність

1. Розробіть **Accordion** (наприклад, «Часті питання про вступ до коледжу») або **ToggleSwitch** з плавною анімацією.
2. Для Accordion анімуйте поворот стрілки (`transform: rotate`) і прозорість вмісту з `useNativeDriver: true`:

```tsx title="src/components/ui/Accordion.tsx (фрагмент)"
const progress = useRef(new Animated.Value(0)).current;

const toggle = () => {
  Animated.timing(progress, {
    toValue: open ? 0 : 1,
    duration: 250,
    useNativeDriver: true,
  }).start();
  setOpen(!open);
};

const rotate = progress.interpolate({ inputRange: [0, 1], outputRange: ['0deg', '180deg'] });

return (
  <View>
    <Pressable
      onPress={toggle}
      accessibilityRole="button"
      accessibilityState={{ expanded: open }}
      accessibilityHint="Показує або ховає відповідь"
      hitSlop={8}
      style={styles.header}
    >
      <Text style={styles.question}>{question}</Text>
      <Animated.Text style={{ transform: [{ rotate }] }}>▼</Animated.Text>
    </Pressable>
    {open && <Animated.View style={{ opacity: progress }}>{children}</Animated.View>}
  </View>
);
```

3. Додайте **всім** компонентам атрибути доступності (`accessibilityRole`, `accessibilityLabel`, `accessibilityState`).
4. Увімкніть **TalkBack** (Android: Налаштування → Спеціальні можливості) або **VoiceOver** (iOS) і пройдіть демонстраційний екран лише жестами. У README запишіть таблицю: компонент → що зачитує скрінрідер → чи все зрозуміло → що виправлено.

:::tip[Додаткове завдання (третій рівень)]
Створіть компонент картки з орнаментальною рамкою у стилі української вишиванки (SVG через `react-native-svg`, встановлення: `npx expo install react-native-svg`) та продемонструйте його у трьох варіантах (кольори, товщина, щільність орнаменту).
:::

## Методичні рекомендації

- Опрацюйте розділи «Pressable», «Animations», «Accessibility» та «Colors» документації React Native.
- Проєктуйте API компонента «від використання»: спершу напишіть, як хочете викликати `<AppButton variant="danger" size="sm" loading />`, а потім реалізуйте.
- Розширюйте типи стандартних пропсів (`TextInputProps`, `PressableProps`) замість переліку кожного пропса вручну.
- Перевіряйте контраст тексту й фону (мінімум 4.5:1 для звичайного тексту) — наприклад, жовтий `#ffd500` з білим текстом не проходить.
- Не анімуйте `height` з `useNativeDriver: true` — отримаєте помилку. Для анімації висоти використайте Reanimated або `LayoutAnimation`.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Тема | 1 | Кольори, відступи, шрифти винесено в `theme.ts` і використано скрізь |
| AppButton | 2 | Три варіанти, три розміри, loading, disabled, відгук на натискання |
| Card і TextField | 3 | `children`, стани фокусу/помилки/вимкнений, прокидання пропсів, проп `style` |
| Типізація та структура | 2 | Інтерфейси пропсів, значення за замовчуванням, окремі файли, `index.ts` |
| Анімація | 2 | Плавна анімація з `useNativeDriver` або Reanimated, без ривків |
| Доступність | 2 | Ролі, мітки, стани в усіх компонентах; звіт перевірки TalkBack/VoiceOver |

## Контрольні питання

1. Який компонент рекомендовано використовувати для обробки натискань?
2. Як об'єднати кілька об'єктів стилів у React Native? Який стиль «переможе»?
3. Для чого призначена властивість `hitSlop`?
4. Які властивості підтримуються анімацією з `useNativeDriver: true`?
5. Які переваги дає винесення кольорів і відступів в окремий файл теми?
6. Чому для кнопки важливо задавати `accessibilityRole` та `accessibilityState`?
7. Чим Reanimated відрізняється від вбудованого Animated API?

## Рекомендована література

1. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
2. React Native Documentation [Електронний ресурс]. – Режим доступу: https://reactnative.dev/docs/getting-started.
3. Goldberg J. Learning TypeScript. Sebastopol: O'Reilly Media, 2022. 320 p.
