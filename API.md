# API Endpoints

## Товары

### GET /api/products
Список товаров с фильтрацией и пагинацией.

**Query params:**
- `page` — номер страницы (default: 1)
- `limit` — на страницу (default: 20)
- `category` — категория
- `size` — размер
- `color` — цвет
- `minPrice` — минимальная цена (копейки)
- `maxPrice` — максимальная цена (копейки)
- `search` — поиск по названию
- `sort` — сортировка: price_asc, price_desc, newest, popular

**Response:**
```json
{
  "products": [...],
  "total": 100,
  "page": 1,
  "totalPages": 5
}
```

### GET /api/products/[id]
Один товар по ID.

### POST /api/products (admin)
Создание товара.

### PUT /api/products/[id] (admin)
Обновление товара.

### DELETE /api/products/[id] (admin)
Удаление товара.

## Корзина (серверная, для авторизованных)

### GET /api/cart
Получить корзину пользователя.

### POST /api/cart
Добавить товар в корзину.

### PUT /api/cart/[itemId]
Изменить количество.

### DELETE /api/cart/[itemId]
Удалить из корзины.

## Заказы

### POST /api/orders
Создать заказ (оформление).

**Body:**
```json
{
  "customerName": "Иван Иванов",
  "customerEmail": "ivan@mail.ru",
  "customerPhone": "+7 999 123-45-67",
  "deliveryType": "courier",
  "deliveryAddr": "Москва, ул. Ленина 1",
  "items": [
    { "productId": "xxx", "size": "M", "color": "черный", "quantity": 2 }
  ]
}
```

### GET /api/orders
Список заказов пользователя (авторизованный).

### GET /api/orders/[id]
Детали заказа.

## Аутентификация (NextAuth)

### POST /api/auth/register
Регистрация.

**Body:**
```json
{
  "email": "user@mail.ru",
  "password": "password123",
  "name": "Иван"
}
```

### POST /api/auth/[...nextauth]
Вход / выход (NextAuth стандартные эндпоинты).

## Избранное

### GET /api/favorites
Список избранного пользователя.

### POST /api/favorites
Добавить в избранное.

### DELETE /api/favorites/[productId]
Удалить из избранного.

## Отзывы

### GET /api/reviews?productId=xxx
Отзывы товара.

### POST /api/reviews
Добавить отзыв (авторизованный).
