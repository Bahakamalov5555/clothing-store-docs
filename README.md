# Интернет-магазин мужской одежды

## Обзор проекта

Онлайн-магазин мужской одежды. Каталог товаров, корзина, оформление заказа, личный кабинет, избранное, поиск и фильтры. Демо-режим без реальной оплаты. Интерфейс на русском языке. Классический дизайн.

## Целевая аудитория

Мужчины 18-45 лет, покупающие одежду онлайн.

## Основные разделы

- Главная страница
- Каталог товаров
- Карточка товара
- Корзина
- Оформление заказа
- Личный кабинет
- Избранное
- Поиск и фильтры
- Страница "О магазине"
- Контакты

## Технологический стек

- Frontend: Next.js 14 (App Router), TypeScript, Tailwind CSS
- Backend: Next.js API Routes
- База данных: PostgreSQL (Prisma ORM)
- Аутентификация: NextAuth.js (email + пароль)
- Хранение изображений: локальная папка /public/images (демо)
- Деплой: Vercel

## Структура проекта

```
store/
├── app/
│   ├── page.tsx              # Главная
│   ├── catalog/
│   │   └── page.tsx          # Каталог
│   ├── product/[id]/
│   │   └── page.tsx          # Карточка товара
│   ├── cart/
│   │   └── page.tsx          # Корзина
│   ├── checkout/
│   │   └── page.tsx          # Оформление заказа
│   ├── account/
│   │   ├── page.tsx          # Личный кабинет
│   │   ├── orders/page.tsx   # История заказов
│   │   └── favorites/page.tsx # Избранное
│   ├── about/page.tsx        # О магазине
│   ├── contacts/page.tsx     # Контакты
│   └── api/
│       ├── products/route.ts
│       ├── cart/route.ts
│       ├── orders/route.ts
│       ├── auth/[...nextauth]/route.ts
│       └── users/route.ts
├── components/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── ProductCard.tsx
│   ├── ProductGrid.tsx
│   ├── CartItem.tsx
│   ├── SearchBar.tsx
│   ├── Filters.tsx
│   └── ...
├── lib/
│   ├── db.ts
│   ├── auth.ts
│   └── utils.ts
├── prisma/
│   └── schema.prisma
├── public/images/
└── ...
```
