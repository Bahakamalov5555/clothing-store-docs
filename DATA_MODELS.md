# Модели данных (Prisma Schema)

## User

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  password  String
  name      String?
  phone     String?
  address   String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  orders    Order[]
  favorites Favorite[]
  reviews   Review[]
}
```

## Product

```prisma
model Product {
  id          String   @id @default(cuid())
  name        String
  description String
  price       Int      // в копейках
  category    String
  brand       String?
  sizes       String[] // ["S","M","L","XL"]
  colors      String[] // ["черный","белый","синий"]
  images      String[] // URL изображений
  inStock     Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  orderItems  OrderItem[]
  favorites   Favorite[]
  reviews     Review[]
}
```

## Order

```prisma
model Order {
  id            String      @id @default(cuid())
  userId        String
  user          User        @relation(fields: [userId], references: [id])
  status        OrderStatus @default(PENDING)
  total         Int         // в копейках
  deliveryType  String      // "courier" или "pickup"
  deliveryAddr  String?
  customerName  String
  customerEmail String
  customerPhone String
  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt

  items         OrderItem[]
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
  CANCELLED
}
```

## OrderItem

```prisma
model OrderItem {
  id        String  @id @default(cuid())
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id])
  productId String
  product   Product @relation(fields: [productId], references: [id])
  quantity  Int
  size      String
  color     String
  price     Int     // цена на момент заказа (копейки)
}
```

## Favorite

```prisma
model Favorite {
  id        String  @id @default(cuid())
  userId    String
  user      User    @relation(fields: [userId], references: [id])
  productId String
  product   Product @relation(fields: [productId], references: [id])
  createdAt DateTime @default(now())

  @@unique([userId, productId])
}
```

## Review

```prisma
model Review {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  productId String
  product   Product  @relation(fields: [productId], references: [id])
  rating    Int      // 1-5
  text      String
  createdAt DateTime @default(now())
}
```

## Cart (клиентское состояние, Zustand)

```typescript
interface CartItem {
  productId: string;
  name: string;
  price: number;
  image: string;
  size: string;
  color: string;
  quantity: number;
}

interface CartStore {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (productId: string, size: string, color: string) => void;
  updateQuantity: (productId: string, size: string, color: string, qty: number) => void;
  clearCart: () => void;
  total: () => number;
}
```
