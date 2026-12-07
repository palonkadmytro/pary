---
title: "Основи GraphQL"
description: "Проєктуєте схему «Бібліотеки українських письменників», створюєте GraphQL-сервер на Apollo Server із запитами й мутаціями та клієнт на React з Apollo Client."
type: self
topic: 28
---

## Мета роботи

- **Освітня:** сформувати знання про мову запитів GraphQL, її типову систему, запити, мутації та вміння створювати GraphQL-сервер за допомогою Apollo Server і клієнт на React/Next.js з Apollo Client.
- **Розвиваюча:** розвивати навички проєктування API, порівняльного аналізу REST і GraphQL та оптимізації обміну даними між клієнтом і сервером.
- **Виховна:** виховувати системне мислення та прагнення до створення якісних і зручних інструментів для інших розробників.

:::note[Обсяг і звітність]
**2 год. самостійної роботи, 5 семестр.**

Здайте: посилання на репозиторій GitHub із серверною та клієнтською частинами, файл схеми та `queries.graphql`, скриншоти виконання запитів і мутацій в Apollo Sandbox та роботи клієнта.
:::

## Короткі теоретичні відомості

**GraphQL** — мова запитів до API та середовище їх виконання, створені у Facebook. На відміну від REST, де кожен ресурс має власну адресу, GraphQL-сервер має **одну точку доступу** (`/graphql`), а **клієнт сам визначає**, які поля йому потрібні.

| | REST | GraphQL |
|---|---|---|
| Точки доступу | Багато (`/authors/1`, `/authors/1/books`) | Одна (`POST /graphql`) |
| Форма відповіді | Визначає сервер | Визначає клієнт |
| Over-/under-fetching | Типові проблеми | Немає: лише запитані поля, пов'язані дані одним запитом |
| Типізація | Опційна (OpenAPI) | Обов'язкова схема, самодокументованість |
| HTTP-кешування | Просте (GET + URL) | Складніше (зазвичай POST) |
| Ризики | — | Надто складні запити, проблема N+1 |

**Схема** описується мовою **SDL**: об'єктні типи (`type Book { … }`), скаляри (`Int`, `Float`, `String`, `Boolean`, `ID`), перелічення (`enum`), вхідні типи (`input`), `!` — обов'язкове поле, `[Book!]!` — список, який сам не може бути `null` і не містить `null`-елементів (але може бути порожнім). Спеціальні типи `Query` і `Mutation` — точки входу.

**Резолвер** — функція, що повертає дані для поля. Аргументи: `(parent, args, contextValue, info)`; `parent` — результат батьківського резолвера, `args` — аргументи поля.

Операції: **query** (читання), **mutation** (зміна), **subscription** (оновлення в реальному часі). **Змінні** (`$id: ID!`) передають параметри окремо від тексту запиту, **фрагменти** повторно використовують набори полів.

```js title="server/index.js"
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';

const typeDefs = `#graphql
  type Author { id: ID!, name: String!, books: [Book!]! }
  type Book { id: ID!, title: String!, year: Int, author: Author! }
  type Query { books: [Book!]!, author(id: ID!): Author }
`;

const authors = [{ id: '1', name: 'Леся Українка' }];
const books = [{ id: '1', title: 'Лісова пісня', year: 1911, authorId: '1' }];

const resolvers = {
  Query: {
    books: () => books,
    author: (_, { id }) => authors.find((a) => a.id === id),
  },
  Book: { author: (book) => authors.find((a) => a.id === book.authorId) },
  Author: { books: (author) => books.filter((b) => b.authorId === author.id) },
};

const server = new ApolloServer({ typeDefs, resolvers });
const { url } = await startStandaloneServer(server, { listen: { port: 4000 } });
console.log(`Сервер GraphQL: ${url}`);
```

**Apollo Client** — бібліотека для GraphQL у React: хуки `useQuery`, `useMutation` і нормалізований кеш `InMemoryCache`.

## Завдання

Предметна область — **«Бібліотека українських письменників»**: автори (ім'я, роки життя, місто народження) і книги (назва, рік, жанр, автор). Дані — масиви в пам'яті.

### Завдання 1. Проєктування схеми

1. Спершу намалюйте схему на папері: типи, зв'язки, запити, мутації.
2. Опишіть її в `server/schema.graphql`:

```graphql title="server/schema.graphql"
enum Genre { POETRY PROSE DRAMA }

type Author {
  id: ID!
  name: String!
  born: Int
  died: Int
  birthplace: String
  books: [Book!]!
}

type Book {
  id: ID!
  title: String!
  year: Int
  genre: Genre!
  author: Author!
}

input BookInput {
  title: String!
  year: Int
  genre: Genre!
  authorId: ID!
}

type Query {
  books(genre: Genre): [Book!]!
  book(id: ID!): Book
  authors: [Author!]!
  author(id: ID!): Author
}

type Mutation {
  addBook(input: BookInput!): Book!
  updateBook(id: ID!, input: BookInput!): Book!
  deleteBook(id: ID!): ID!
}
```

3. У README порівняйте: скільки REST-запитів знадобилося б, щоб отримати автора разом з його книгами (і жанрами), і як це робить один GraphQL-запит.

### Завдання 2. Сервер Apollo: запити та резолвери

1. Створіть окремий Node.js-проєкт:

```bash
mkdir server && cd server
npm init -y
npm pkg set type=module
npm install @apollo/server graphql
node index.js     # http://localhost:4000 — відкриває Apollo Sandbox
```

2. Заповніть дані: щонайменше **5 авторів** і **12 книг** (Т. Шевченко, І. Франко, Леся Українка, М. Коцюбинський, Л. Костенко тощо).
3. Напишіть резолвери всіх запитів і зв'язків, фільтрацію за жанром:

```js
Query: {
  books: (_, { genre }) => (genre ? books.filter((b) => b.genre === genre) : books),
  book: (_, { id }) => books.find((b) => b.id === id),
  authors: () => authors,
  author: (_, { id }) => authors.find((a) => a.id === id),
},
```

4. Перевірте в Sandbox запити зі **змінними** та **фрагментами** і збережіть їх у `queries.graphql`:

```graphql title="queries.graphql"
fragment BookCard on Book { id title year genre }

query AuthorWithBooks($id: ID!) {
  author(id: $id) {
    name
    birthplace
    books { ...BookCard }
  }
}
# Variables: { "id": "1" }
```

### Завдання 3. Мутації та обробка помилок

1. Реалізуйте `addBook`, `updateBook`, `deleteBook`.
2. Перевіряйте вхідні дані: рік не більший за поточний, автор існує, книга існує. У разі помилки кидайте `GraphQLError` з кодом:

```js
import { GraphQLError } from 'graphql';

const Mutation = {
  addBook: (_, { input }) => {
    if (!authors.some((a) => a.id === input.authorId)) {
      throw new GraphQLError('Автора не знайдено', { extensions: { code: 'NOT_FOUND' } });
    }
    if (input.year && input.year > new Date().getFullYear()) {
      throw new GraphQLError('Рік не може бути в майбутньому', { extensions: { code: 'BAD_USER_INPUT' } });
    }
    const book = { id: String(Date.now()), ...input };
    books.push(book);
    return book;
  },
};
```

3. Продемонструйте в Sandbox успішні мутації та відповіді з помилками (масив `errors` з `extensions.code`).

### Завдання 4. Клієнт на Apollo Client

1. Створіть клієнт на Vite + React (або Next.js у клієнтських компонентах):

```bash
npm create vite@latest client -- --template react-ts
cd client
npm install @apollo/client graphql rxjs
```

2. Налаштуйте клієнт. В Apollo Client 4 React-хуки та провайдер імпортуються з `@apollo/client/react`:

```tsx title="client/src/main.tsx"
import { ApolloClient, HttpLink, InMemoryCache } from '@apollo/client';
import { ApolloProvider } from '@apollo/client/react';

const client = new ApolloClient({
  link: new HttpLink({ uri: 'http://localhost:4000/' }),
  cache: new InMemoryCache(),
});

createRoot(document.getElementById('root')!).render(
  <ApolloProvider client={client}><App /></ApolloProvider>,
);
```

3. Сторінка списку книг із фільтром за жанром:

```tsx title="client/src/BookList.tsx"
import { gql } from '@apollo/client';
import { useQuery } from '@apollo/client/react';

export const GET_BOOKS = gql`
  query GetBooks($genre: Genre) {
    books(genre: $genre) { id title year author { name } }
  }
`;

type Data = { books: { id: string; title: string; year?: number; author: { name: string } }[] };

export function BookList({ genre }: { genre?: string }) {
  const { data, loading, error } = useQuery<Data>(GET_BOOKS, { variables: { genre } });
  if (loading) return <p>Завантаження...</p>;
  if (error) return <p>Помилка: {error.message}</p>;
  return <ul>{data?.books.map((b) => <li key={b.id}>{b.title} — {b.author.name}</li>)}</ul>;
}
```

4. Сторінка автора з його книгами і форма додавання книги через `useMutation(ADD_BOOK, { refetchQueries: [GET_BOOKS] })`; обробіть `loading` і `error` мутації (показуйте повідомлення з сервера).
5. Відкрийте DevTools → Network і порівняйте розмір відповіді при запиті лише `{ id title }` та всіх полів із вкладеним автором. Запишіть цифри в README.

:::tip[Додаткове завдання (третій рівень)]
Додайте на сервері пагінацію списку книг (`books(limit: Int, offset: Int)` або курсорну `booksConnection(first, after)`) і на клієнті кнопку «Завантажити ще» з `fetchMore` та політикою злиття в `typePolicies` кешу.
:::

## Методичні рекомендації

- Опрацюйте розділи «Learn» на graphql.org, документацію Apollo Server (Get started) та Apollo Client (Get started, Queries, Mutations).
- Сервер — окремий Node.js-проєкт з `"type": "module"` у `package.json` (потрібно для `await` на верхньому рівні).
- Зверніть увагу на **проблему N+1**: резолвер `Author.books` викликається окремо для кожного автора. Для навчального проєкту це прийнятно, але в README поясніть, як її розв'язує **DataLoader** (групування запитів у межах одного тіку).
- Після мутації кеш Apollo треба оновити: найпростіше — `refetchQueries`, ефективніше — функція `update` з `cache.modify`.
- Якщо клієнт не бачить сервер через CORS — `startStandaloneServer` дозволяє всі джерела за замовчуванням; перевірте адресу та порт.

## Критерії оцінювання

Максимум — **12 балів**.

| Критерій | Бали | Що перевіряється |
|---|---|---|
| Схема | 2 | Типи, enum, input, запити й мутації відповідають умові; порівняння з REST у README |
| Сервер і резолвери | 3 | 5+ авторів, 12+ книг, усі запити та зв'язки, фільтр за жанром, `queries.graphql` зі змінними й фрагментами |
| Мутації та помилки | 3 | Три мутації, валідація, `GraphQLError` з кодами |
| Клієнт | 3 | `useQuery` зі змінними, сторінка автора, форма з `useMutation`, оновлення кешу, стани loading/error |
| Розуміння | 1 | Відповіді на контрольні питання, аналіз Network і N+1 |

## Контрольні питання

1. Які основні типи операцій існують у GraphQL?
2. Що означає знак `!` у схемі GraphQL? Чим `[Book]` відрізняється від `[Book!]!`?
3. Які аргументи отримує резолвер?
4. Який хук Apollo Client використовується для виконання мутацій?
5. Поясніть поняття over-fetching та under-fetching і як GraphQL вирішує ці проблеми.
6. У чому полягає проблема N+1 у GraphQL і як її можна вирішити?
7. У яких випадках REST API залишається кращим вибором, ніж GraphQL?

## Рекомендована література

1. Бунке О. С. Серверні web-технології: навчальний посібник. Київ: КПІ ім. Ігоря Сікорського, 2023. 109 с.
2. React Documentation [Електронний ресурс]. – Режим доступу: https://uk.react.dev/.
3. Sakhniuk M., Boduch A. React and React Native. 5th ed. Birmingham: Packt Publishing, 2024. 518 p.
4. TypeScript Documentation [Електронний ресурс]. – Режим доступу: https://www.typescriptlang.org/docs/.
