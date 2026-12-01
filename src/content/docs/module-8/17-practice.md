---
title: "Тестування, налагодження та презентація мобільного застосунку на React Native"
description: "Покриваємо «Мої місця» модульними й компонентними тестами з Jest і React Native Testing Library, вчимося знаходити помилки в React Native DevTools, проходимо чек-лист ручного тестування і готуємо демонстрацію та презентацію проєкту."
type: practice
pair: 17
topic: 130
---

## Мета роботи

- Налаштувати Jest з пресетом `jest-expo` і React Native Testing Library у проєкті «Мої місця».
- Написати модульні тести для чистих функцій і сервісів (`weatherApi`, `storage`, нова функція відмінювання), використовуючи заглушки (mocks) для мережі та AsyncStorage.
- Написати компонентні тести для `PlaceCard` і `AddPlaceForm` і тест глобального стану `PlacesContext`.
- Виміряти покриття коду тестами і налаштувати автоматичний запуск тестів у GitHub Actions.
- Навчитися налагоджувати застосунок у React Native DevTools: консоль, точки зупинки, дерево компонентів.
- Пройти чек-лист ручного тестування, підготувати сценарій демонстрації, запис екрана і презентацію для захисту проєкту.

## Що потрібно

- Проєкт `my-places` у стані після практичних 14–15 (оптимізований список, налаштовані `app.json` і `eas.json`, встановлена збірка на телефоні).
- Node.js LTS, VS Code, Git, телефон з Expo Go або development build застосунку.
- Лекція 16 «Контроль якості, моніторинг і підтримка мобільних застосунків».
- Для запису екрана: вбудований запис екрана Android, [scrcpy](https://github.com/Genymobile/scrcpy) або Android Studio (Device Mirroring).
- Редактор презентацій: Google Slides, PowerPoint, Canva або аналог.

## Короткі теоретичні відомості

На лекції 16 ми розглянули **піраміду тестування**: багато швидких модульних тестів, менше компонентних, кілька E2E-сценаріїв і ручна перевірка перед релізом. Сьогодні застосуємо це до «Моїх місць»:

| Рівень | Що тестуємо в «Моїх місцях» | Інструмент |
|---|---|---|
| Модульні (unit) | `describeWeather`, `geocodeCity`, `loadPlaces`/`savePlaces`, відмінювання «місце/місця/місць» | Jest |
| Компонентні | `PlaceCard` (погода, сердечко, видалення), `AddPlaceForm` (валідація, передача даних) | Jest + RNTL |
| Стан | `PlacesContext`: завантаження, `toggleFavorite`, `addPlace` | Jest + `renderHook` з RNTL |
| Ручні | Дозволи, камера, карта, офлайн, поворот екрана | Чек-лист на телефоні |

Тести запускаються в **Node.js**, а не на телефоні. Нативних модулів (AsyncStorage, камери, геолокації) там немає, тому їх підміняють **заглушками** (mocks): `jest.mock()` замінює модуль на версію з передбачуваною поведінкою, а `jest.fn()` створює функцію, що запам'ятовує свої виклики.

Кожен тест будуємо за схемою **AAA**: *Arrange* (підготувати дані й заглушки) → *Act* (виконати дію) → *Assert* (перевірити результат через `expect`).

**Налагодження** (debugging) — пошук причини помилки. Тест показує, **що** зламалося, а інструменти налагодження допомагають зрозуміти, **чому**:

Основний інструмент — **React Native DevTools** (клавіша `j` у терміналі `npx expo start`), а також **LogBox**, **Element Inspector** і **Perf Monitor** у меню розробника.

## Хід роботи

### Крок 1. Встановлення Jest і React Native Testing Library

Перейдіть у папку проєкту і створіть нову гілку для роботи:

```bash
cd my-places
git checkout -b testing
npx expo install jest-expo jest @testing-library/react-native --dev
```

Команда `npx expo install` підбирає версії, сумісні з Expo SDK вашого проєкту. Додайте в `package.json` скрипти і конфігурацію Jest:

```json title="package.json (фрагмент)"
{
  "scripts": {
    "start": "expo start",
    "test": "jest --watchAll",
    "test:ci": "jest --ci",
    "test:coverage": "jest --coverage"
  },
  "jest": {
    "preset": "jest-expo",
    "setupFiles": ["./jest.setup.js"],
    "clearMocks": true
  }
}
```

- `preset: "jest-expo"` — налаштовує Babel, заглушки для модулів React Native і Expo.
- `setupFiles` — файл, що виконується перед кожним тестовим файлом (там будуть наші заглушки).
- `clearMocks: true` — перед кожним тестом очищає історію викликів усіх `jest.fn()`, щоб тести не впливали один на одного.

:::caution[Помилка про react-test-renderer]
Якщо під час першого запуску з'являється `Cannot find module 'react-test-renderer'`, ваша версія RNTL потребує цього пакета як peer-залежності. Встановіть його з **тією самою версією, що й `react`** у вашому `package.json`: `npm install --save-dev react-test-renderer@19.x.x` (підставте точну версію).
:::

### Крок 2. Заглушки нативних модулів

Створіть у корені проєкту файл:

```js title="jest.setup.js"
// AsyncStorage: офіційна заглушка, що зберігає дані в пам'яті
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);
```

Цього достатньо для сьогоднішніх тестів: компоненти з камерою і геолокацією (`ImagePickerField`, `LocationPickerField`) ми підмінимо безпосередньо в тестах форми, а `MapScreen` не тестуємо компонентно — карту перевіримо вручну.

Перевірте, що Jest запускається, командою `npm test`. Jest перейде в режим спостереження і повідомить `No tests found` — тестів поки немає. Залиште термінал відкритим: після кожного збереження файлу тести перезапускатимуться автоматично. Вийти з режиму — клавіша `q`.

:::note[Де розміщувати тести]
Тести кладемо поруч з кодом у папки `__tests__/`: `services/__tests__/weatherApi.test.js`, `components/__tests__/PlaceCard.test.js` тощо. Так видно, які модулі вже покриті тестами. Ми не використовуємо Expo Router, тому обмеження «не класти тести в `app/`» з лекції 16 нас не стосується.
:::

### Крок 3. Перший модульний тест: `describeWeather`

Функція `describeWeather` з практичної 8 — чиста: результат залежить лише від аргументу. Такі функції тестувати найпростіше.

```js title="services/__tests__/describeWeather.test.js"
import { describeWeather } from '../weatherApi';

describe('describeWeather', () => {
  test('код 0 — ясно', () => {
    expect(describeWeather(0)).toBe('Ясно');
  });

  // test.each запускає той самий тест для кожного рядка таблиці
  test.each([
    [1, 'Хмарно'],
    [3, 'Хмарно'],
    [45, 'Туман'],
    [61, 'Дощ'],
    [73, 'Сніг'],
    [81, 'Злива'],
    [95, 'Гроза'],
  ])('код %i — «%s»', (code, expected) => {
    expect(describeWeather(code)).toBe(expected);
  });

  test('невідомий код', () => {
    expect(describeWeather(90)).toBe('Невідомо');
  });
});
```

Збережіть файл — у терміналі з'явиться `PASS services/__tests__/describeWeather.test.js` і `Tests: 9 passed`. Навмисно зламайте тест: змініть `'Ясно'` на `'Сонячно'` в очікуванні. Jest покаже, що саме очікувалося і що отримано (`Expected: "Сонячно"`, `Received: "Ясно"`). Поверніть правильне значення.

:::tip[Граничні значення]
Найчастіше помилки ховаються на межах діапазонів. Для `describeWeather` варто перевіряти `3` і `4`, `67` і `68`, `82` і `83`. Додайте ці випадки самостійно і подумайте: чи правильно функція обробляє коди 4–44?
:::

### Крок 4. Тест спочатку: відмінювання «місце / місця / місць»

Додамо над списком місць лічильник «12 місць». В українській мові форма іменника залежить від числа: 1 місце, 2 місця, 5 місць, але 11 місць і 21 місце. Напишемо **спочатку тести**, а потім функцію — такий підхід називають **TDD** (Test-Driven Development).

```js title="utils/__tests__/plural.test.js"
import { formatPlacesCount } from '../plural';

describe('formatPlacesCount', () => {
  test.each([
    [0, '0 місць'],
    [1, '1 місце'],
    [2, '2 місця'],
    [4, '4 місця'],
    [5, '5 місць'],
    [11, '11 місць'],
    [12, '12 місць'],
    [14, '14 місць'],
    [21, '21 місце'],
    [22, '22 місця'],
    [111, '111 місць'],
    [102, '102 місця'],
  ])('%i → «%s»', (count, expected) => {
    expect(formatPlacesCount(count)).toBe(expected);
  });
});
```

Тест упаде з помилкою `Cannot find module '../plural'` — це етап **Red** («червоний»). Тепер напишемо «очевидну» реалізацію:

```js title="utils/plural.js (перша версія — з помилкою)"
export function pluralUk(n, one, few, many) {
  if (n % 10 === 1) return one;
  if (n % 10 >= 2 && n % 10 <= 4) return few;
  return many;
}

export function formatPlacesCount(n) {
  return `${n} ${pluralUk(n, 'місце', 'місця', 'місць')}`;
}
```

Jest покаже, що більшість тестів проходить, але три падають:

```text
 ✕ 11 → «11 місць»   Expected: "11 місць"  Received: "11 місце"
 ✕ 12 → «12 місць»   Expected: "12 місць"  Received: "12 місця"
 ✕ 14 → «14 місць»   Expected: "14 місць"  Received: "14 місця"
```

Числа 11–14 — виняток: остача від ділення на 100 у межах 11–14 завжди дає форму «місць». Виправляємо (етап **Green**):

```js title="utils/plural.js"
// Українське відмінювання іменника після числа:
// one — 1, 21, 31...; few — 2–4, 22–24...; many — 0, 5–20, 25–30...
export function pluralUk(n, one, few, many) {
  const mod10 = n % 10;
  const mod100 = n % 100;

  if (mod10 === 1 && mod100 !== 11) return one;
  if (mod10 >= 2 && mod10 <= 4 && (mod100 < 12 || mod100 > 14)) return few;
  return many;
}

export function formatPlacesCount(n) {
  return `${n} ${pluralUk(n, 'місце', 'місця', 'місць')}`;
}
```

Усі 12 тестів зелені. Тепер використаємо функцію в `PlacesScreen` — додамо заголовок списку:

```jsx title="screens/PlacesScreen.js (зміни)"
import { formatPlacesCount } from '../utils/plural';

// ...усередині return, у FlatList:
      ListHeaderComponent={
        places.length > 0 ? (
          <Text style={styles.count}>{formatPlacesCount(places.length)}</Text>
        ) : null
      }

// ...у StyleSheet.create:
  count: { color: COLORS.textSecondary, marginBottom: SPACING.sm },
```

:::note[Цикл Red — Green — Refactor]
Після того як тести зелені, код можна сміливо **рефакторити** (переписувати для читабельності): якщо щось зламається, тести одразу це покажуть. Саме тому тести називають «страховкою» розробника.
:::

### Крок 5. Тест сервісу збереження з AsyncStorage

`services/storage.js` (практична 8) працює з AsyncStorage. Завдяки заглушці з Кроку 2 дані «зберігаються» в пам'яті, і ми можемо перевірити справжню логіку сервісу.

```js title="services/__tests__/storage.test.js"
import AsyncStorage from '@react-native-async-storage/async-storage';
import { clearPlaces, loadPlaces, savePlaces } from '../storage';

const places = [
  { id: '1', title: 'Софійський собор', city: 'Київ', isFavorite: true },
  { id: '2', title: 'Ратуша', city: 'Львів', isFavorite: false },
];

beforeEach(async () => {
  await AsyncStorage.clear(); // кожен тест — з порожнім сховищем
});

describe('storage', () => {
  test('повертає null, якщо даних ще немає (перший запуск)', async () => {
    await expect(loadPlaces()).resolves.toBeNull();
  });

  test('зберігає і читає масив місць', async () => {
    await savePlaces(places);
    await expect(loadPlaces()).resolves.toEqual(places);
  });

  test('порожній масив — це не перший запуск', async () => {
    await savePlaces([]);
    await expect(loadPlaces()).resolves.toEqual([]);
  });

  test('пошкоджені дані → null і попередження', async () => {
    const warn = jest.spyOn(console, 'warn').mockImplementation(() => {});
    await AsyncStorage.setItem('places', '{не json');

    await expect(loadPlaces()).resolves.toBeNull();
    expect(warn).toHaveBeenCalled();
    warn.mockRestore();
  });

});
```

Тест «порожній масив» фіксує важливе рішення з практичної 8: після видалення всіх місць застосунок не повинен знову показувати демонстраційні дані. Якщо хтось колись «спростить» `loadPlaces`, замінивши `null` на `[]`, цей тест про це повідомить.

`jest.spyOn(console, 'warn')` стежить за справжнім `console.warn` і тимчасово «глушить» його, щоб вивід тесту був чистим. `mockRestore()` повертає оригінал.

### Крок 6. Тест мережевого запиту: підміна `fetch`

Тест не повинен ходити в справжній інтернет: відповідь Open-Meteo може змінитися, мережі може не бути, а тести стануть повільними. Підмінимо глобальну функцію `fetch`.

```js title="services/__tests__/weatherApi.test.js"
import { geocodeCity, getCurrentWeather } from '../weatherApi';

// допоміжна функція: імітує відповідь fetch
function mockResponse(body, { ok = true, status = 200 } = {}) {
  return Promise.resolve({ ok, status, json: () => Promise.resolve(body) });
}

beforeEach(() => {
  global.fetch = jest.fn();
});

describe('geocodeCity', () => {
  test('повертає координати першого результату', async () => {
    fetch.mockReturnValueOnce(
      mockResponse({ results: [{ latitude: 49.84, longitude: 24.03, name: 'Львів' }] })
    );

    await expect(geocodeCity('Львів')).resolves.toEqual({ latitude: 49.84, longitude: 24.03 });

    const url = fetch.mock.calls[0][0];
    expect(url).toContain('geocoding-api.open-meteo.com');
    expect(url).toContain('language=uk');
  });

  test('повертає null, якщо місто не знайдено', async () => {
    fetch.mockReturnValueOnce(mockResponse({})); // API не повертає results
    await expect(geocodeCity('Неіснуюче')).resolves.toBeNull();
  });

  test('кидає помилку при HTTP 500', async () => {
    fetch.mockReturnValueOnce(mockResponse({}, { ok: false, status: 500 }));
    await expect(geocodeCity('Київ')).rejects.toThrow('HTTP 500');
  });
});

describe('getCurrentWeather', () => {
  test('перетворює відповідь API на { temperature, code }', async () => {
    fetch.mockReturnValueOnce(
      mockResponse({ current: { temperature_2m: 3.6, weather_code: 61 } })
    );

    await expect(getCurrentWeather(50.45, 30.52)).resolves.toEqual({ temperature: 3.6, code: 61 });
  });
});
```

### Крок 7. Компонентний тест `PlaceCard`

Картка всередині викликає хук `useWeather`, який робить мережевий запит. Для тесту картки нам важливо не те, **як** завантажується погода, а те, **як картка її показує**. Тому підмінимо хук.

Спершу невелике покращення доступності. Кнопка «Видалити» в картці не має ролі й підпису — програма зчитування з екрана озвучить лише «Видалити», без назви місця. Додайте до неї два атрибути:

```jsx title="components/PlaceCard.js (зміни)"
        <Pressable
          onPress={() => onDelete(place.id)}
          accessibilityRole="button"
          accessibilityLabel={`Видалити ${place.title}`}
          style={({ pressed }) => [styles.deleteButton, pressed && styles.deletePressed]}
        >
```

Тепер тест:

```jsx title="components/__tests__/PlaceCard.test.js"
import { render, screen, userEvent } from '@testing-library/react-native';
import PlaceCard from '../PlaceCard';
import { useWeather } from '../../hooks/useWeather';

// Підміняємо модуль хука: замість запиту до API — керована заглушка
jest.mock('../../hooks/useWeather', () => ({ useWeather: jest.fn() }));

const place = {
  id: 'p1',
  title: 'Софійський собор',
  city: 'Київ',
  description: 'Собор XI століття',
  image: 'https://picsum.photos/seed/p1/600/400',
  isFavorite: false,
  coords: { latitude: 50.45, longitude: 30.51 },
};

function renderCard(overrides = {}) {
  const handlers = { onPress: jest.fn(), onDelete: jest.fn(), onToggleFavorite: jest.fn() };
  render(<PlaceCard place={{ ...place, ...overrides }} {...handlers} />);
  return handlers;
}

beforeEach(() => {
  useWeather.mockReturnValue({ data: { temperature: 12.4, code: 0 }, loading: false, error: null });
});

describe('PlaceCard', () => {
  test('показує назву, місто й опис', () => {
    renderCard();
    expect(screen.getByText('Софійський собор')).toBeOnTheScreen();
    expect(screen.getByText('Київ')).toBeOnTheScreen();
    expect(screen.getByText('Собор XI століття')).toBeOnTheScreen();
  });

  test('показує округлену температуру й опис погоди', () => {
    renderCard();
    expect(screen.getByText('12°C')).toBeOnTheScreen();
    expect(screen.getByText('Ясно')).toBeOnTheScreen();
  });

  test('показує прочерк, якщо погоду не отримано', () => {
    useWeather.mockReturnValue({ data: null, loading: false, error: 'Не вдалося' });
    renderCard();
    expect(screen.getByText('—')).toBeOnTheScreen();
    expect(screen.queryByText(/°C/)).toBeNull();
  });

  test('сердечко викликає onToggleFavorite з id місця', async () => {
    const user = userEvent.setup();
    const { onToggleFavorite, onPress } = renderCard();

    await user.press(screen.getByRole('button', { name: 'Додати до улюблених' }));

    expect(onToggleFavorite).toHaveBeenCalledWith('p1');
    expect(onPress).not.toHaveBeenCalled(); // натискання не «провалилося» на картку
  });

  test('кнопка видалення передає id', async () => {
    const user = userEvent.setup();
    const { onDelete } = renderCard();

    await user.press(screen.getByRole('button', { name: 'Видалити Софійський собор' }));
    expect(onDelete).toHaveBeenCalledWith('p1');
  });

  test('натискання на картку відкриває деталі', async () => {
    const user = userEvent.setup();
    const { onPress } = renderCard();

    await user.press(screen.getByText('Софійський собор'));
    expect(onPress).toHaveBeenCalledWith('p1');
  });

});
```

Зверніть увагу на кілька прийомів:

- **Фабрика `renderCard`** прибирає дублювання: кожен тест отримує свіжі `jest.fn()` і може змінити лише потрібні поля місця.
- **`getByRole` з `name`** шукає кнопку так, як її «бачить» програма зчитування з екрана. Якби ми не додали `accessibilityLabel` кнопці видалення, тест не знайшов би її за роллю — тест допоміг виявити проблему доступності.
- **`queryByText` + `toBeNull()`** — перевірка, що елемента **немає** (`getByText` у такому разі кинув би помилку).

### Крок 8. Компонентний тест форми `AddPlaceForm`

Форма з практичної 12 містить поля вибору фото і геолокації. Вони звертаються до камери і GPS, тому в тесті форми замінимо їх «порожніми» компонентами — перевіряємо саме форму, а не дочірні поля.

```jsx title="components/__tests__/AddPlaceForm.test.js"
import { Alert } from 'react-native';
import { render, screen, userEvent } from '@testing-library/react-native';
import AddPlaceForm from '../AddPlaceForm';
import { PLACEHOLDER_IMAGE } from '../../constants/theme';

// Дочірні поля з нативними API підміняємо компонентами, що нічого не рендерять
jest.mock('../ImagePickerField', () => () => null);
jest.mock('../LocationPickerField', () => () => null);

describe('AddPlaceForm', () => {
  test('не надсилає форму без назви та міста', async () => {
    const alertSpy = jest.spyOn(Alert, 'alert').mockImplementation(() => {});
    const onAdd = jest.fn();
    const user = userEvent.setup();
    render(<AddPlaceForm onAdd={onAdd} />);

    await user.press(screen.getByText('Зберегти місце'));

    expect(onAdd).not.toHaveBeenCalled();
    expect(alertSpy).toHaveBeenCalledWith('Заповніть форму', expect.any(String));
    alertSpy.mockRestore();
  });

  test('передає очищені від пробілів дані', async () => {
    const onAdd = jest.fn();
    const user = userEvent.setup();
    render(<AddPlaceForm onAdd={onAdd} />);

    await user.type(screen.getByPlaceholderText('Наприклад, Софійський собор'), '  Ратуша  ');
    await user.type(screen.getByPlaceholderText('Київ'), 'Львів');
    await user.type(screen.getByPlaceholderText("Що вам запам'яталося?"), 'Площа Ринок');
    await user.press(screen.getByText('Зберегти місце'));

    expect(onAdd).toHaveBeenCalledTimes(1);
    expect(onAdd).toHaveBeenCalledWith({
      title: 'Ратуша',
      city: 'Львів',
      description: 'Площа Ринок',
      image: PLACEHOLDER_IMAGE,
      isFavorite: false,
    });
  });

});
```

Другий тест перевіряє одразу кілька домовленостей: значення обрізаються `trim()`, без фото підставляється `PLACEHOLDER_IMAGE`, а без GPS-координат поле `coords` **взагалі відсутнє** (тому `toHaveBeenCalledWith` з точним об'єктом без `coords`). Від цього залежить логіка `addPlace` з практичної 12: якщо `coords` немає, контекст геокодує місто.

:::note[Чому `jest.mock` угорі файлу]
Jest «піднімає» виклики `jest.mock` на початок файлу, ще до імпортів. Тому коли `AddPlaceForm` імпортує `./ImagePickerField`, він уже отримує заглушку. Усередині фабрики `jest.mock` не можна використовувати змінні з файлу тесту (окрім тих, назва яких починається з `mock`).
:::

### Крок 9. Тест глобального стану `PlacesContext`

Контекст з практичної 10 — серце застосунку: завантаження, збереження, улюблені. Протестуємо його через `renderHook`: RNTL рендерить хук `usePlaces` усередині `PlacesProvider` і дає доступ до результату.

```jsx title="context/__tests__/PlacesContext.test.js"
import { act, renderHook, waitFor } from '@testing-library/react-native';
import { PlacesProvider, usePlaces } from '../PlacesContext';
import { loadPlaces, savePlaces } from '../../services/storage';
import { geocodeCity } from '../../services/weatherApi';
import { PLACES } from '../../data/places';

jest.mock('../../services/storage', () => ({ loadPlaces: jest.fn(), savePlaces: jest.fn() }));
jest.mock('../../services/weatherApi', () => ({ geocodeCity: jest.fn() }));

const a = { id: 'a', title: 'Ратуша', city: 'Львів', isFavorite: false };
const b = { id: 'b', title: 'Потьомкінські сходи', city: 'Одеса', isFavorite: true };

const wrapper = ({ children }) => <PlacesProvider>{children}</PlacesProvider>;

async function renderPlaces(stored) {
  loadPlaces.mockResolvedValue(stored);
  const hook = renderHook(() => usePlaces(), { wrapper });
  await waitFor(() => expect(hook.result.current.isLoaded).toBe(true));
  return hook;
}

describe('PlacesContext', () => {
  test('завантажує збережені місця', async () => {
    const { result } = await renderPlaces([a, b]);
    expect(result.current.places).toEqual([a, b]);
  });

  test('при першому запуску показує демонстраційні місця', async () => {
    const { result } = await renderPlaces(null);
    expect(result.current.places).toEqual(PLACES);
  });

  test('toggleFavorite змінює лише одне місце', async () => {
    const { result } = await renderPlaces([a, b]);

    act(() => result.current.toggleFavorite('a'));

    expect(result.current.places[0].isFavorite).toBe(true);
    // незмінене місце — той самий об'єкт (важливо для React.memo, практична 14)
    expect(result.current.places[1]).toBe(b);
  });

  test('зберігає місця після зміни', async () => {
    const { result } = await renderPlaces([a, b]);

    act(() => result.current.removePlace('a'));

    await waitFor(() => expect(savePlaces).toHaveBeenLastCalledWith([b]));
  });

  test('addPlace з GPS-координатами не викликає геокодування', async () => {
    const { result } = await renderPlaces([]);
    const coords = { latitude: 48.29, longitude: 25.93 };

    await act(() =>
      result.current.addPlace({ title: 'Резиденція', city: 'Чернівці', description: '', coords })
    );

    expect(geocodeCity).not.toHaveBeenCalled();
    expect(result.current.places[0]).toMatchObject({ title: 'Резиденція', coords });
  });

  test('usePlaces поза провайдером кидає зрозумілу помилку', () => {
    const spy = jest.spyOn(console, 'error').mockImplementation(() => {});
    expect(() => renderHook(() => usePlaces())).toThrow('PlacesProvider');
    spy.mockRestore();
  });
});
```

- `waitFor` повторює перевірку, доки вона не пройде (або не мине час очікування) — потрібен для асинхронного завантаження.
- `act` гарантує, що React застосував усі оновлення стану перед перевірками. Для асинхронних дій (`addPlace`) його чекають через `await`.
- Тест `toBe(b)` перевіряє не значення, а **посилання**. Це документує вимогу з практичної 14: інакше `React.memo` у `PlaceCard` перестане працювати.

:::caution[Якщо тест «зберігає місця» падає]
Перевірте свій `PlacesContext`: збереження має відбуватися в `useEffect`, що залежить від `places` і `isLoaded` (практична 10). Якщо ви зберігаєте дані всередині кожної функції окремо, тест покаже, де саме цього не відбувається.
:::

### Крок 10. Покриття коду тестами

**Покриття** (code coverage) показує, які рядки й гілки коду виконувалися під час тестів. Додайте в конфігурацію Jest, які файли враховувати:

```json title="package.json (фрагмент jest)"
{
  "jest": {
    "preset": "jest-expo",
    "setupFiles": ["./jest.setup.js"],
    "clearMocks": true,
    "collectCoverageFrom": [
      "components/**/*.js",
      "context/**/*.js",
      "hooks/**/*.js",
      "services/**/*.js",
      "utils/**/*.js",
      "!**/__tests__/**"
    ]
  }
}
```

Запустіть `npm run test:coverage`. Jest виведе таблицю з відсотками покриття інструкцій (Stmts), гілок (Branch), функцій (Funcs) і рядків (Lines) для кожного файлу. Детальний HTML-звіт з'явиться в `coverage/lcov-report/index.html` — відкрийте його в браузері: червоним позначено рядки, які жоден тест не виконав. Додайте `coverage/` у `.gitignore`.

:::note[100 % — не мета]
Високе покриття не гарантує відсутності помилок: можна виконати рядок, але нічого не перевірити. Орієнтир для навчального проєкту — 60–80 % для логіки (`services/`, `utils/`, `context/`) і тести на ключові сценарії компонентів. `hooks/useWeather.js` ми поки не покрили — це одне із самостійних завдань.
:::

### Крок 11. Налагодження в React Native DevTools

Тепер перейдемо від тестів до налагодження живого застосунку. Запустіть проєкт і відкрийте DevTools:

```bash
npx expo start
# відкрийте застосунок на телефоні, потім натисніть j у терміналі
```

Відкриється вікно **React Native DevTools** (на основі Chrome DevTools). Основні вкладки:

| Вкладка | Що дає |
|---|---|
| **Console** | Вивід `console.log/warn/error`, виконання виразів у контексті застосунку |
| **Sources** | Вихідний код, точки зупинки (breakpoints), покрокове виконання |
| **Components** | Дерево React-компонентів, пропси, стан і хуки вибраного компонента |
| **Profiler** | Запис рендерів (практична 14) |
| **Memory** | Знімки пам'яті для пошуку витоків |

У нових версіях React Native також доступні вкладки **Network** (запити `fetch`) і **Performance**; якщо у вашій версії їх немає — це нормально.

**Вправа 1. Точка зупинки у формі.**

1. У DevTools відкрийте **Sources**, натисніть `Ctrl+P` (macOS: `Cmd+P`) і введіть `AddPlaceForm`.
2. Клацніть на номері першого рядка функції `handleSubmit` — з'явиться синя позначка (breakpoint).
3. У застосунку заповніть форму і натисніть «Зберегти місце». Виконання зупиниться, на телефоні з'явиться напис «Paused in debugger».
4. Праворуч, у панелі **Scope**, подивіться значення `title`, `city`, `coords`, `imageUri`. Наведіть курсор на змінну в коді — з'явиться її значення.
5. Натискайте **Step over** (`F10`) і спостерігайте, яка гілка `if` виконується. Продовжіть виконання — **Resume** (`F8`).

Замість кліку можна вписати в код інструкцію `debugger;` — виконання зупиниться на ній, якщо DevTools відкрито. Не забудьте видалити її після налагодження.

**Вправа 2. Знайдіть помилку.** Внесіть у `PlacesContext.js` навмисну помилку:

```jsx title="context/PlacesContext.js (тимчасово, з помилкою)"
const toggleFavorite = useCallback((id) => {
  setPlaces((prev) =>
    prev.map((p) => {
      p.isFavorite = p.id === id ? !p.isFavorite : p.isFavorite; // мутація!
      return p;
    })
  );
}, []);
```

Натисніть сердечко в застосунку — нічого не зміниться або зміниться із запізненням. Знайдіть причину двома способами:

1. **Тести:** тест `toggleFavorite змінює лише одне місце` **проходить** — він не помічає мутації. Подумайте, чому мутація ламає `React.memo` у `PlaceCard`: картка отримує **той самий** об'єкт `place`, тому `memo` вважає, що пропси не змінилися, і не перерендерює сердечко.
2. **DevTools:** на вкладці **Components** виберіть `PlaceCard` улюбленого місця і подивіться проп `place.isFavorite` до і після натискання. Поставте точку зупинки всередині `map` і перевірте, що повертається.

Поверніть правильну версію (`{ ...p, isFavorite: !p.isFavorite }`) і допишіть у тест перевірку, яка падає на мутації:

```js
const before = result.current.places[0];
act(() => result.current.toggleFavorite('a'));
expect(result.current.places[0]).not.toBe(before); // змінене місце — новий об'єкт
expect(before.isFavorite).toBe(false);             // старий об'єкт не мутовано
```

Тепер ця помилка більше ніколи не повернеться непоміченою — так з кожного знайденого бага народжується **регресійний тест**.

### Крок 12. LogBox, Element Inspector і типові помилки

**LogBox** показує помилки й попередження прямо в застосунку:

- **червоний повноекранний** — необроблена помилка або `console.error`; натисніть на рядок стеку, щоб побачити вихідний код;
- **жовта плашка внизу** — `console.warn` (наприклад, відсутній `key` у списку).

Не ігноруйте попередження: часто вони вказують на справжню проблему. Приховувати їх через `LogBox.ignoreLogs([...])` варто лише для відомих попереджень сторонніх бібліотек, і з коментарем, чому.

**Element Inspector** (меню розробника → Toggle Element Inspector): торкніться будь-якого елемента на екрані, і внизу з'явиться ієрархія компонентів та його стилі, зокрема відступи (`margin`, `padding`). Це найшвидший спосіб з'ясувати, звідки взявся «зайвий» відступ.

| Симптом | Імовірна причина | Де шукати |
|---|---|---|
| `Text strings must be rendered within a <Text> component` | Текст або `&&` з числом (`{count && ...}` при `count = 0`) поза `<Text>` | Рядок зі стеку LogBox |
| Екран не оновлюється після зміни | Мутація стану замість створення нового об'єкта | Вправа 2 |
| Нескінченні запити погоди | Об'єкт у масиві залежностей `useEffect` | `useWeather` (практична 8) |
| Працює в Expo Go, не працює у збірці | Немає дозволу в `app.json`, ключа Google Maps або config plugin | `app.json`, журнали EAS Build |

### Крок 13. Чек-лист ручного тестування

Автотести працюють у Node.js і не перевіряють камеру, GPS, карту і поведінку на реальному телефоні. Перед демонстрацією пройдіть чек-лист на **встановленій збірці** (APK з практичної 14 або development build) і заповніть таблицю у звіті:

| № | Сценарій | Очікуваний результат | Результат |
|---|---|---|---|
| 1 | Перший запуск після встановлення | Демонстраційні місця, без помилок | |
| 2 | Додати місце без фото й без GPS | Місце з'явилося зверху, є плейсхолдер і погода | |
| 3 | Додати місце з фото з камери і «Моє місцезнаходження» | Фото і маркер на карті в правильній точці | |
| 4 | Відмовити в дозволі на камеру, потім на геолокацію | Зрозуміле повідомлення, застосунок не падає | |
| 5 | Позначити улюблене, перейти на вкладку «Улюблені» | Місце є в списку, сердечко заповнене | |
| 6 | Видалити місце, скасувати і підтвердити видалення | Скасування — місце лишилось; підтвердження — зникло | |
| 7 | Закрити застосунок (зняти зі списку недавніх) і відкрити знову | Усі зміни збереглися | |
| 8 | Режим польоту | Список і деталі працюють, погода показує «—» | |
| 9 | Поворот екрана на списку й формі | Макет не ламається (або орієнтація заблокована в `app.json`) | |
| 10 | Темна тема системи, найбільший шрифт у налаштуваннях | Текст читається, нічого не обрізано | |
| 11 | 60 тестових місць, швидкий скрол | Без помітних ривків (практична 14) | |
| 12 | Увімкнений TalkBack: пройти по картці | Озвучуються назва, «Додати до улюблених», «Видалити …» | |

Для кожної знайденої проблеми запишіть: кроки відтворення, очікуваний і фактичний результат, пристрій і версію Android. Це стандартний формат **звіту про дефект** (bug report). Виправте критичні проблеми до захисту, решту внесіть у розділ «Відомі обмеження» звіту.

### Крок 14. Підготовка демонстрації

Демонстрація — це не «покажу все, що вмію», а коротка історія про те, як застосунок розв'язує задачу користувача.

**1. Сценарій демо (2–3 хвилини).** Розпишіть дії покроково, наприклад:

```text
1. «Уявіть, що ви повернулися з подорожі до Львова…» — відкриваю застосунок, список місць.
2. Додаю нове місце: фото з камери → «Моє місцезнаходження» → назва → «Зберегти».
3. Місце з'явилося зверху з погодою; відкриваю деталі — міні-карта з маркером.
4. Позначаю як улюблене → вкладка «Улюблені».
5. Вкладка «Карта» — усі місця на мапі, натискаю маркер.
6. Вмикаю режим польоту, перезапускаю застосунок — дані на місці.
```

**2. Демонстраційні дані.** Замість «Тестове місце 17» підготуйте 5–6 справжніх місць з гарними фото і різними містами — перше враження важливе. Приберіть з телефону тестові дані з практичної 14.

**3. Підготовка телефону:** заряд понад 80 %, режим «Не турбувати», вимкнені сповіщення месенджерів, стандартний розмір шрифту, яскравість на максимум. Перевірте, що на телефоні встановлена саме **остання** версія (і отримане OTA-оновлення з практичної 15).

**4. Виведення екрана на проєктор.** Для Android зручно використати **scrcpy**: телефон підключено через USB з увімкненим налагодженням USB, команда `scrcpy` транслює екран у вікно на комп'ютері, а `scrcpy --record=demo.mp4` — ще й записує його. Альтернатива — Device Mirroring в Android Studio або емулятор.

**5. Резервний відеозапис.** Обов'язково запишіть демо заздалегідь (вбудований запис екрана Android, `scrcpy --record` або `adb shell screenrecord /sdcard/demo.mp4` з подальшим `adb pull /sdcard/demo.mp4`). Якщо на захисті не буде інтернету, зламається кабель чи «зависне» камера — ви покажете відео і спокійно продовжите.

:::tip[Правило «плану Б»]
Під час демо щось обов'язково може піти не так: немає мережі для погоди, GPS довго шукає супутники. Заздалегідь вирішіть, що скажете в такому разі («погода підтягується з Open-Meteo, без мережі показується прочерк — це очікувана поведінка») і переходьте далі. Впевнена реакція на збій справляє краще враження, ніж ідеальне демо.
:::

### Крок 15. Презентація проєкту

Тривалість захисту — 5–7 хвилин (практична 15), з них демо — 2–3 хвилини. Рекомендована структура слайдів:

| № | Слайд | Зміст | Час |
|---|---|---|---|
| 1 | Титул | Назва, іконка застосунку, автор, група | 10 с |
| 2 | Проблема та ідея | Для кого застосунок і яку задачу розв'язує (1–2 речення) | 30 с |
| 3 | Функції | 4–6 ключових можливостей з іконками або скриншотами | 30 с |
| 4 | Демонстрація | Живе демо за сценарієм (Крок 14) | 2–3 хв |
| 5 | Архітектура | Схема: екрани → навігація → `PlacesContext` → сервіси (AsyncStorage, Open-Meteo) | 40 с |
| 6 | Технології | Expo, React Navigation, `expo-location`, `expo-image-picker`, `react-native-maps`, EAS | 20 с |
| 7 | Якість | Кількість тестів, покриття, скриншот зелених тестів у CI, «до/після» з Profiler | 40 с |
| 8 | Збірка і публікація | Скриншоти expo.dev, Play Console, OTA-оновлення | 30 с |
| 9 | Труднощі та висновки | 2–3 проблеми, як їх розв'язали; що б зробили інакше | 30 с |
| 10 | Плани розвитку | Нові функції (пошук, синхронізація, сповіщення) | 10 с |

Поради щодо слайдів:

- Один слайд — одна думка; не більше 5–6 рядків тексту, шрифт від 24 пт.
- Скриншоти — на однаковому фоні; код — лише ключові 10–15 рядків з підсвіткою синтаксису.
- Схему архітектури намалюйте самостійно (draw.io, Figma, Excalidraw), а не копіюйте структуру папок.
- Прорепетируйте виступ щонайменше двічі з таймером. Підготуйте відповіді на типові питання: «Чому Context, а не Redux?», «Що буде, якщо користувач відмовить у дозволі?», «Як ви тестували картку?».

**Критерії оцінювання захисту:**

| Критерій | Що оцінюється | Бали |
|---|---|---|
| Функціональність | Усі функції працюють на телефоні, коректна обробка помилок і дозволів | 30 |
| Якість коду | Структура проєкту, компоненти, контекст, мемоізація | 15 |
| Тестування | Модульні й компонентні тести, покриття, чек-лист ручного тестування | 20 |
| Збірка і публікація | APK/AAB, `app.json`, `eas.json`, OTA-оновлення | 15 |
| Презентація і демо | Структура, дотримання часу, впевнена демонстрація | 10 |
| Відповіді на питання | Розуміння власного коду і теорії модуля | 10 |
| **Разом** | | **100** |

### Крок 16. Автоматичний запуск тестів і коміт

Додайте робочий процес GitHub Actions, який запускає тести при кожному пуші та pull request:

```text title=".github/workflows/test.yml"
name: Tests

on:
  push:
    branches: [main, testing]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm
      - run: npm ci
      - run: npx expo-doctor
      - run: npm run test:ci -- --coverage
```

Зафіксуйте зміни і відправте на GitHub:

```bash
git add .
git commit -m "P17: Jest + RNTL tests, coverage, CI workflow, plural helper"
git push -u origin testing
```

На вкладці **Actions** репозиторію має з'явитися зелена позначка. Створіть pull request з гілки `testing` у `main` і злийте його після успішної перевірки. Додайте в `README.md` розділ «Тестування» з командами `npm test` і `npm run test:coverage`.

**Результат роботи:** у проєкті є тести для сервісів (`services/__tests__/`), утиліт (`utils/__tests__/`), контексту (`context/__tests__/`) і двох компонентів (`components/__tests__/`), файл `jest.setup.js` і робочий процес `.github/workflows/test.yml`.

## Завдання для самостійного виконання

1. ★ Додайте граничні випадки до тесту `describeWeather` (коди 3/4, 67/68, 82/83, від'ємне число). Якщо знайдете некоректну поведінку, виправте функцію і зафіксуйте це в тесті.
2. ★ Додайте кнопці «Зберегти місце» в `AddPlaceForm` атрибути `accessibilityRole="button"` і `accessibilityLabel`, а в тестах замініть `getByText('Зберегти місце')` на `getByRole('button', { name: ... })`.
3. ★★ Напишіть тести для хука `useWeather` через `renderHook`, підмінивши `getCurrentWeather`: без координат хук повертає `data: null`; після успішного запиту — дані; при помилці — повідомлення; при розмонтуванні запит скасовується (перевірте, що переданий `signal.aborted === true`).
4. ★★ Напишіть компонентний тест для `FavoritesScreen`: обгорніть екран у `PlacesProvider` із заглушкою `loadPlaces`, передайте `navigation={{ navigate: jest.fn() }}` і перевірте, що показуються лише улюблені місця, а порожній стан має текст «Тут з'являться місця…».
5. ★★★ Встановіть [Maestro](https://maestro.mobile.dev) і напишіть E2E-сценарій «додати місце без фото → перевірити, що воно з'явилося у списку → позначити улюбленим → перевірити вкладку "Улюблені"». Запустіть його на емуляторі з APK і додайте запис екрана у звіт.

## Контрольні питання

1. Що налаштовує пресет `jest-expo`? Навіщо файл `jest.setup.js` і параметр `clearMocks`?
2. Чим модульний тест відрізняється від компонентного? Наведіть приклади кожного з «Моїх місць».
3. Чому в тестах не можна звертатися до справжнього API Open-Meteo? Як підмінити `fetch`?
4. Що робить `jest.mock()` і чому його виклик «піднімається» на початок файлу? Чим `jest.mock` відрізняється від `jest.spyOn`?
5. Чим відрізняються запити `getByRole`, `getByText`, `queryByText`, `findByText`? Чому `getByRole` з `name` бажаніший?
6. Для чого потрібні `act` і `waitFor` у тестах контексту?
7. Чому тест `expect(result.current.places[1]).toBe(b)` важливий для продуктивності застосунку?
8. Що таке покриття коду? Чому 100 % покриття не гарантує відсутність помилок?
9. Як поставити точку зупинки в React Native DevTools? Що показує панель Scope?
10. Що таке регресійний тест? Опишіть, як з бага, знайденого під час налагодження, зробити тест.
11. Чому автотести не замінюють ручне тестування мобільного застосунку? Наведіть 4 сценарії, які перевіряються лише вручну.
12. Яка структура презентації проєкту і навіщо потрібен резервний відеозапис демо?

## Домашнє завдання

1. Доведіть кількість тестів до щонайменше 30 і покриття `services/`, `utils/` і `context/` — до 70 % і вище. Переконайтеся, що робочий процес у GitHub Actions зелений.
2. Пройдіть чек-лист ручного тестування з Кроку 13 на реальному телефоні, оформіть щонайменше два звіти про дефекти (якщо дефектів немає — опишіть два сценарії, які ви додали до чек-листа самостійно).
3. Підготуйте презентацію (8–10 слайдів) за структурою з Кроку 15, сценарій демо і резервний відеозапис тривалістю до 3 хвилин.
4. Прорепетируйте захист з таймером і запишіть 5 питань, які, на вашу думку, можуть поставити, та короткі відповіді на них.

## Що здати

- Посилання на репозиторій з тестами, файлом `.github/workflows/test.yml` і оновленим `README.md`.
- Скриншот виводу `npm run test:coverage` і скриншот успішного запуску на вкладці **Actions**.
- Скриншот React Native DevTools із зупинкою на точці зупинки в `handleSubmit` (панель Scope зі значеннями змінних).
- Заповнений чек-лист ручного тестування і звіти про дефекти.
- Презентацію (PDF або посилання) і резервний відеозапис демо.
- Відповіді на контрольні питання.
