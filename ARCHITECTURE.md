# Архитектура

## Общая схема

```
[Браузер] → [Next.js App Router] → [API Routes] → [PostgreSQL]
                                    ↓
                              [NextAuth.js]
```

## Технологический стек

### Frontend
- **Next.js 14** (App Router) — серверный рендеринг, маршрутизация
- **TypeScript** — типизация
- **Tailwind CSS** — стилизация
- **React Hook Form** — формы
- **Zustand** — состояние корзины (клиентское)
- **Lucide React** — иконки

### Backend
- **Next.js API Routes** — REST API
- **Prisma ORM** — работа с БД
- **NextAuth.js** — аутентификация

### База данных
- **PostgreSQL** — основная БД
- **Prisma** — ORM, миграции, seed

### Инфраструктура
- **Vercel** — хостинг
- **Vercel Postgres** — БД (или локальный PostgreSQL для разработки)

## Паттерны

- Server Components для статических страниц (каталог, карточка товара)
- Client Components для интерактивных элементов (корзина, фильтры, поиск)
- API Routes для CRUD операций
- Middleware для защиты маршрутов личного кабинета

## Безопасность

- Пароли хешируются (bcrypt)
- JWT-токены через NextAuth
- CSRF-защита встроена в NextAuth
- Валидация входных данных (Zod)
- SQL-инъекции предотвращены через Prisma

## Производительность

- Изображения через next/image (оптимизация)
- Кэширование страниц каталога (ISR)
- Пагинация товаров (20 на страницу)
- Lazy loading изображений
