---
title: "Робота з Firebase у веб і мобільних застосунках"
description: "Створюєте «Дошку волонтерських запитів» зі спільним бекендом Firebase: автентифікація, Cloud Firestore у реальному часі, клієнти на Next.js та Expo і правила безпеки."
type: self
topic: 26
---

## Мета роботи

- **Освітня:** сформувати вміння підключати Firebase до веб-застосунку Next.js і мобільного застосунку Expo, використовувати Firebase Authentication, Cloud Firestore та налаштовувати правила безпеки.
- **Розвиваюча:** розвивати навички проєктування структури NoSQL-даних, роботи з даними в реальному часі та створення єдиного бекенду для кількох клієнтів.
- **Виховна:** виховувати відповідальність за безпеку та конфіденційність даних користувачів і усвідомлення важливості цифрової стійкості українських сервісів.

:::note[Обсяг і звітність]
**3 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub з веб- і мобільним клієнтами (**без файлів `.env`**), файл `firestore.rules`, скриншоти консолі Firebase, Rules Playground та обох клієнтів із синхронізованими даними.
:::

## Короткі теоретичні відомості

**Firebase** — платформа Google типу **BaaS** (Backend as a Service): автентифікація, бази даних (Cloud Firestore, Realtime Database), сховище файлів (Cloud Storage), хмарні функції, хостинг, аналітика та FCM. Один проєкт Firebase обслуговує кілька застосунків — веб, Android, iOS — зі спільними даними.

**Firebase Authentication** підтримує вхід за email/паролем, через Google, Apple, номер телефону. `onAuthStateChanged` повідомляє про вхід і вихід.

**Cloud Firestore** — документо-орієнтована NoSQL-база: **документи** (набори полів) об'єднані в **колекції**, документи можуть мати вкладені колекції.

| Операція | Функція |
|---|---|
| Додати з автоматичним ID | `addDoc(collection(db, 'requests'), data)` |
| Записати із заданим ID | `setDoc(doc(db, 'requests', id), data)` |
| Оновити поля | `updateDoc(doc(db, 'requests', id), { status: 'done' })` |
| Видалити | `deleteDoc(doc(...))` |
| Прочитати один раз | `getDocs(query)` |
| Підписатися на зміни | `onSnapshot(query, callback)` → повертає функцію відписки |
| Запит | `query(col, where('city', '==', 'Львів'), orderBy('createdAt', 'desc'), limit(20))` |
| Час сервера | `serverTimestamp()` |

**Правила безпеки** (Security Rules) виконуються на серверах Firebase і визначають, хто що може читати й змінювати. Це **єдиний надійний захист**: конфігурація Firebase у клієнті публічна, а клієнтський код можна змінити.

```tsx title="lib/firebase.ts (Next.js)"
import { initializeApp, getApps } from 'firebase/app';
import { getAuth } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';

const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FB_API_KEY,
  authDomain: process.env.NEXT_PUBLIC_FB_AUTH_DOMAIN,
  projectId: process.env.NEXT_PUBLIC_FB_PROJECT_ID,
  appId: process.env.NEXT_PUBLIC_FB_APP_ID,
};

// захист від повторної ініціалізації під час HMR
const app = getApps().length ? getApps()[0] : initializeApp(firebaseConfig);

export const auth = getAuth(app);
export const db = getFirestore(app);
```

### Firebase у React Native: два шляхи

| | Firebase JS SDK (`firebase`) | `@react-native-firebase/*` |
|---|---|---|
| Працює в Expo Go | Так | Ні, потрібен development build |
| Під капотом | Чистий JavaScript | Нативні Android/iOS SDK |
| Сесія користувача | `initializeAuth` + `getReactNativePersistence(AsyncStorage)` | Зберігається нативно |
| Підходить для | Auth, Firestore, Storage | Також Crashlytics, нативний FCM, офлайн-кеш Firestore |

Для цієї роботи достатньо **JS SDK** — той самий код, що й у Next.js.

## Завдання

Предметна область — **«Дошка волонтерських запитів»**: користувачі створюють запити (назва, опис, місто, статус), інші бачать їх у реальному часі.

### Завдання 1. Підключення Firebase до Next.js

1. У [консолі Firebase](https://console.firebase.google.com) створіть проєкт (тариф Spark — безкоштовний), увімкніть **Authentication** → Email/Password і **Cloud Firestore** (регіон `europe-central2` — Варшава).
2. Зареєструйте веб-застосунок і скопіюйте об'єкт конфігурації.
3. Створіть застосунок і встановіть SDK:

```bash
npx create-next-app@latest volunteer-board --ts --app
cd volunteer-board
npm install firebase
```

4. Збережіть конфігурацію у `.env.local` (змінні `NEXT_PUBLIC_FB_*`) і створіть `lib/firebase.ts`. Переконайтеся, що `.env*` є в `.gitignore`.

### Завдання 2. Автентифікація

1. Створіть сторінки `/register` і `/login` (`createUserWithEmailAndPassword`, `signInWithEmailAndPassword`) та кнопку виходу (`signOut`).
2. Напишіть хук `useAuth`:

```tsx title="hooks/useAuth.ts"
'use client';
import { useEffect, useState } from 'react';
import { onAuthStateChanged, type User } from 'firebase/auth';
import { auth } from '@/lib/firebase';

export function useAuth() {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => onAuthStateChanged(auth, (u) => { setUser(u); setLoading(false); }), []);

  return { user, loading };
}
```

3. Перекладіть типові помилки українською:

```tsx title="lib/authErrors.ts"
const messages: Record<string, string> = {
  'auth/invalid-credential': 'Неправильний email або пароль',
  'auth/email-already-in-use': 'Цей email уже зареєстровано',
  'auth/weak-password': 'Пароль має містити щонайменше 6 символів',
  'auth/invalid-email': 'Некоректний email',
};
export const authMessage = (code: string) => messages[code] ?? 'Сталася помилка, спробуйте ще раз';
```

4. Захистіть сторінку `/board`: поки `loading` — індикатор, якщо `user === null` — `router.replace('/login')`.

### Завдання 3. Дошка запитів у реальному часі

1. Форма створення запиту:

```tsx
await addDoc(collection(db, 'requests'), {
  title, description, city,
  status: 'open',
  authorId: user.uid,
  createdAt: serverTimestamp(),
});
```

2. Список із підпискою `onSnapshot`, сортування за датою та фільтр за містом:

```tsx
useEffect(() => {
  const base = collection(db, 'requests');
  const q = city
    ? query(base, where('city', '==', city), orderBy('createdAt', 'desc'))
    : query(base, orderBy('createdAt', 'desc'));
  const unsubscribe = onSnapshot(q, (snap) => {
    setItems(snap.docs.map((d) => ({ id: d.id, ...d.data() }) as RequestItem));
  });
  return unsubscribe;
}, [city]);
```

3. Кнопка «Виконано» (`updateDoc(..., { status: 'done' })`) показується **лише автору** запиту.
4. Відкрийте застосунок у двох вкладках (або в звичайному та приватному вікні під різними користувачами) — зміни мають з'являтися миттєво.

:::note
Запит з `where` по одному полю і `orderBy` по іншому потребує **складеного індексу**. Firestore поверне помилку з посиланням — перейдіть за ним і створіть індекс (1–2 хвилини).
:::

### Завдання 4. Мобільний клієнт і правила безпеки

1. Створіть застосунок Expo (`npx create-expo-app@latest volunteer-mobile`) і встановіть залежності:

```bash
npx expo install firebase @react-native-async-storage/async-storage
```

2. Зареєструйте в **тому самому** проєкті Firebase ще один веб-застосунок (для JS SDK) або Android-застосунок (для `@react-native-firebase`). Конфігурацію збережіть у `.env` зі змінними `EXPO_PUBLIC_FB_*`.
3. Ініціалізуйте Auth зі збереженням сесії:

```tsx title="lib/firebase.ts (Expo)"
import { initializeApp, getApps, getApp } from 'firebase/app';
import { initializeAuth, getAuth, getReactNativePersistence, type Auth } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';
import AsyncStorage from '@react-native-async-storage/async-storage';

const app = getApps().length ? getApp() : initializeApp({
  apiKey: process.env.EXPO_PUBLIC_FB_API_KEY,
  authDomain: process.env.EXPO_PUBLIC_FB_AUTH_DOMAIN,
  projectId: process.env.EXPO_PUBLIC_FB_PROJECT_ID,
  appId: process.env.EXPO_PUBLIC_FB_APP_ID,
});

let auth: Auth;
try {
  // сесія зберігається в AsyncStorage і переживає перезапуск застосунку
  auth = initializeAuth(app, { persistence: getReactNativePersistence(AsyncStorage) });
} catch {
  auth = getAuth(app); // Auth уже ініціалізовано (Fast Refresh)
}

export { auth };
export const db = getFirestore(app);
```

4. Реалізуйте екран входу й список запитів (`FlatList` + `onSnapshot`). Створіть запит у веб-версії — він має з'явитися на телефоні.
5. Напишіть `firestore.rules` і опублікуйте їх (вкладка Rules або `firebase deploy --only firestore:rules`):

```js title="firestore.rules"
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /requests/{id} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.authorId == request.auth.uid;
      allow update, delete: if request.auth != null
        && resource.data.authorId == request.auth.uid;
    }
  }
}
```

6. У **Rules Playground** перевірте щонайменше два випадки: дозволений (автор оновлює свій запит) і заборонений (інший користувач або неавтентифікований запит).

:::tip[Додаткове завдання (третій рівень)]
Додайте прикріплення фото до запиту (Cloud Storage): правило `request.resource.size < 2 * 1024 * 1024 && request.resource.contentType.matches('image/.*')`, мініатюри у веб- і мобільному клієнтах. Зверніть увагу: Cloud Storage для нових проєктів потребує тарифу Blaze.
:::

## Методичні рекомендації

- Опрацюйте документацію Firebase («Add Firebase to your JavaScript project», «Firebase Authentication», «Cloud Firestore», «Security Rules») та розділ «Using Firebase» документації Expo.
- Використовуйте **модульний** Firebase JS SDK (версія 10+): функції імпортуються окремо — зайве не потрапляє в бандл.
- Код з `onSnapshot` та автентифікацією в Next.js розміщуйте в клієнтських компонентах (`'use client'`) і завжди повертайте функцію відписки з `useEffect`.
- Ключі конфігурації Firebase **не секретні**, але не залишайте Firestore у тестовому режимі: через 30 днів він закриється, а до того будь-хто може видалити ваші дані.
- Якщо TypeScript у проєкті Expo не бачить `getReactNativePersistence`, додайте в `tsconfig.json` у `compilerOptions.paths` рядок `"@firebase/auth": ["./node_modules/@firebase/auth/dist/index.rn.d.ts"]` — Metro під час збирання сам підставляє React Native-версію пакета.
- Дані зберігайте денормалізовано під запити інтерфейсу: наприклад, `authorName` прямо в документі запиту, щоб не робити додаткових читань.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Підключення | 1 | Проєкт Firebase, `lib/firebase.ts`, змінні середовища поза Git |
| Автентифікація | 3 | Реєстрація, вхід, вихід, `useAuth`, українські повідомлення, захищена сторінка |
| Firestore | 3 | Створення, список у реальному часі, сортування, фільтр, оновлення статусу лише автором |
| Мобільний клієнт | 2 | Вхід зі збереженням сесії, синхронізація з веб-версією |
| Правила безпеки | 2 | Правила за вимогами, перевірка в Rules Playground (дозволений і заборонений випадки) |
| Розуміння | 1 | Відповіді на контрольні питання |

## Контрольні питання

1. Що означає абревіатура BaaS? Які сервіси Firebase ви знаєте?
2. Як називаються структурні одиниці зберігання даних у Cloud Firestore?
3. Чим функція `getDocs` відрізняється від `onSnapshot`?
4. Яка функція відстежує зміну стану автентифікації?
5. Чому конфігурація Firebase у клієнтському коді не є загрозою, а правила безпеки — критично важливі?
6. Порівняйте структуру даних у Firestore та реляційній базі даних на прикладі дошки запитів.
7. Які переваги та недоліки має використання одного проєкту Firebase для веб- і мобільного клієнтів?

## Рекомендована література

1. Next.js Documentation [Електронний ресурс]. – Режим доступу: https://nextjs.org/docs.
2. Expo Documentation [Електронний ресурс]. – Режим доступу: https://docs.expo.dev/.
3. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
4. Riva M. Real-World Next.js. Birmingham: Packt Publishing, 2022. 366 p.
