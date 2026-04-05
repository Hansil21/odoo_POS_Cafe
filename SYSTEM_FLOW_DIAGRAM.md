# System Flow Diagram - Odoo POS Cafe

## Complete Flow Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         ODOO POS CAFE SYSTEM                        │
│                     Real-Time Restaurant Management                 │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                          FRONTEND (React)                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐        │
│  │  Floor View  │    │ Order Screen │    │   Kitchen    │        │
│  │              │    │              │    │   Display    │        │
│  │ - View tables│───▶│ - Add items  │    │ - View orders│        │
│  │ - See status │    │ - Manage cart│    │ - Update     │        │
│  │ - Real-time  │    │ - Checkout   │    │   status     │        │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘        │
│         │                   │                    │                 │
│         │                   │                    │                 │
│         └───────────────────┴────────────────────┘                 │
│                             │                                       │
│                             ▼                                       │
│                    ┌─────────────────┐                            │
│                    │  Socket.io Hook │                            │
│                    │  (useSocket.js) │                            │
│                    │                 │                            │
│                    │ - Connect       │                            │
│                    │ - Join rooms    │                            │
│                    │ - Listen events │                            │
│                    └────────┬────────┘                            │
│                             │                                       │
└─────────────────────────────┼───────────────────────────────────────┘
                              │
                              │ WebSocket Connection
                              │
┌─────────────────────────────┼───────────────────────────────────────┐
│                             ▼                                       │
│                    ┌─────────────────┐                            │
│                    │   Socket.io     │                            │
│                    │     Server      │                            │
│                    │                 │                            │
│                    │ Rooms:          │                            │
│                    │ - admin-room    │                            │
│                    │ - kitchen-room  │                            │
│                    └────────┬────────┘                            │
│                             │                                       │
│                    BACKEND (Node.js + Express)                     │
├─────────────────────────────────────────────────────────────────────┤
│                             │                                       │
│  ┌──────────────┐    ┌──────┴───────┐    ┌──────────────┐        │
│  │   Orders     │    │   Products   │    │    Tables    │        │
│  │   Routes     │    │    Routes    │    │    Routes    │        │
│  │              │    │              │    │              │        │
│  │ - Create     │    │ - Get all    │    │ - Get all    │        │
│  │ - Update     │    │ - Get by ID  │    │ - Get by ID  │        │
│  │ - Get all    │    │              │    │ - Update     │        │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘        │
│         │                   │                    │                 │
│         └───────────────────┴────────────────────┘                 │
│                             │                                       │
│                             ▼                                       │
│                    ┌─────────────────┐                            │
│                    │    MongoDB      │                            │
│                    │    Database     │                            │
│                    │                 │                            │
│                    │ Collections:    │                            │
│                    │ - orders        │                            │
│                    │ - products      │                            │
│                    │ - tables        │                            │
│                    │ - users         │                            │
│                    └─────────────────┘                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Order Creation Flow

```
┌─────────────┐
│   ADMIN     │
│ (Floor View)│
└──────┬──────┘
       │
       │ 1. Click Table
       ▼
┌─────────────────┐
│  Order Screen   │
│                 │
│ - Load products │
│ - Load existing │
│   orders        │
│ - Set table ID  │
└──────┬──────────┘
       │
       │ 2. Add Products
       ▼
┌─────────────────┐
│   Cart Store    │
│  (Table-based)  │
│                 │
│ tableCarts: {   │
│   [tableId]: {  │
│     items: []   │
│   }             │
│ }               │
└──────┬──────────┘
       │
       │ 3. Confirm Order
       ▼
┌─────────────────┐
│ Payment Modal   │
│                 │
│ - Select method │
│ - Enter email   │
│ - Create order  │
└──────┬──────────┘
       │
       │ 4. POST /api/orders
       ▼
┌─────────────────────────────────────┐
│         Backend Orders Route        │
│                                     │
│ 1. Create order in DB               │
│    - status: 'confirmed'            │
│    - items[].status: 'to-cook'      │
│                                     │
│ 2. Update table                     │
│    - status: 'occupied'             │
│    - activeOrders.push(orderId)     │
│                                     │
│ 3. Emit Socket.io events            │
│    io.to('admin-room')              │
│      .emit('new-order', order)      │
│    io.to('kitchen-room')            │
│      .emit('new-order', order)      │
└──────┬──────────────────────────────┘
       │
       │ 5. Real-time Events
       │
       ├─────────────────┬─────────────────┐
       ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Floor View  │   │   Kitchen   │   │   Admin     │
│             │   │   Display   │   │  Dashboard  │
│ - Refresh   │   │             │   │             │
│   tables    │   │ - Show in   │   │ - Update    │
│ - Update    │   │   "To Cook" │   │   stats     │
│   status    │   │ - Pulse     │   │             │
│ - Toast     │   │   animation │   │             │
│   notify    │   │ - Toast     │   │             │
│             │   │   notify    │   │             │
└─────────────┘   └─────────────┘   └─────────────┘
```

## Kitchen Status Update Flow

```
┌─────────────┐
│   KITCHEN   │
│   DISPLAY   │
└──────┬──────┘
       │
       │ 1. Click Item
       │    (to-cook → preparing → completed)
       ▼
┌─────────────────────────────────────┐
│    PATCH /api/orders/:id/items/:id  │
│                                     │
│ 1. Find order and item              │
│ 2. Update item.status               │
│ 3. Save to database                 │
│ 4. Emit Socket.io events            │
│    io.to('admin-room')              │
│      .emit('order-updated', order)  │
│    io.to('kitchen-room')            │
│      .emit('order-updated', order)  │
└──────┬──────────────────────────────┘
       │
       │ 2. Real-time Events
       │
       ├─────────────────┬─────────────────┐
       ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Floor View  │   │   Kitchen   │   │   Admin     │
│             │   │   Display   │   │  Dashboard  │
│ - Update    │   │             │   │             │
│   table     │   │ - Move item │   │ - Update    │
│   status    │   │   to next   │   │   order     │
│             │   │   column    │   │   status    │
│             │   │ - Update    │   │             │
│             │   │   color     │   │             │
│             │   │ - Animation │   │             │
└─────────────┘   └─────────────┘   └─────────────┘
```

## Cart Store Architecture

```
┌─────────────────────────────────────────────────────────┐
│              Cart Store (Zustand + Persist)             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  State:                                                 │
│  ┌───────────────────────────────────────────────┐    │
│  │ tableCarts: {                                 │    │
│  │   "table-id-1": {                             │    │
│  │     items: [                                  │    │
│  │       {                                       │    │
│  │         product: { _id, name, price, ... },   │    │
│  │         quantity: 2,                          │    │
│  │         price: 12.99                          │    │
│  │       }                                       │    │
│  │     ],                                        │    │
│  │     tableId: "table-id-1"                     │    │
│  │   },                                          │    │
│  │   "table-id-2": {                             │    │
│  │     items: [...],                             │    │
│  │     tableId: "table-id-2"                     │    │
│  │   }                                           │    │
│  │ },                                            │    │
│  │ currentTableId: "table-id-1"                  │    │
│  └───────────────────────────────────────────────┘    │
│                                                         │
│  Actions:                                               │
│  - setCurrentTable(tableId)                            │
│  - items() → returns current table's items             │
│  - addItem(product)                                    │
│  - removeItem(productId)                               │
│  - updateQuantity(productId, quantity)                 │
│  - clearCart()                                         │
│  - getTotal()                                          │
│  - loadOrderIntoCart(tableId, orderItems)              │
│                                                         │
│  Persistence:                                           │
│  - Saved to localStorage as 'cart-storage'             │
│  - Survives page refresh                               │
│  - Separate cart per table                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Socket.io Event Flow

```
┌─────────────────────────────────────────────────────────┐
│                   Socket.io Events                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Connection:                                            │
│  ┌─────────────┐                                       │
│  │   Client    │                                       │
│  │  connects   │                                       │
│  └──────┬──────┘                                       │
│         │                                               │
│         ▼                                               │
│  ┌─────────────┐                                       │
│  │   Server    │                                       │
│  │  receives   │                                       │
│  └──────┬──────┘                                       │
│         │                                               │
│         ▼                                               │
│  ┌─────────────┐                                       │
│  │ Client emits│                                       │
│  │ 'join-admin'│                                       │
│  │     or      │                                       │
│  │'join-kitchen'│                                      │
│  └──────┬──────┘                                       │
│         │                                               │
│         ▼                                               │
│  ┌─────────────┐                                       │
│  │   Server    │                                       │
│  │ adds client │                                       │
│  │  to room    │                                       │
│  └─────────────┘                                       │
│                                                         │
│  Events:                                                │
│                                                         │
│  new-order:                                             │
│  ┌─────────────────────────────────────────┐          │
│  │ Emitted when: Order created             │          │
│  │ Sent to: admin-room, kitchen-room       │          │
│  │ Payload: Full order object              │          │
│  │ Listeners: FloorView, Kitchen           │          │
│  └─────────────────────────────────────────┘          │
│                                                         │
│  order-updated:                                         │
│  ┌─────────────────────────────────────────┐          │
│  │ Emitted when: Order/item status changed │          │
│  │ Sent to: admin-room, kitchen-room       │          │
│  │ Payload: Updated order object           │          │
│  │ Listeners: FloorView, Kitchen           │          │
│  └─────────────────────────────────────────┘          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Database Schema

```
┌─────────────────────────────────────────────────────────┐
│                    MongoDB Collections                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Orders:                                                │
│  {                                                      │
│    _id: ObjectId,                                       │
│    orderNumber: "ORD-1234567890",                       │
│    table: ObjectId (ref: Table),                        │
│    items: [                                             │
│      {                                                  │
│        product: ObjectId (ref: Product),                │
│        name: "Margherita Pizza",                        │
│        quantity: 2,                                     │
│        price: 12.99,                                    │
│        status: "to-cook" | "preparing" | "completed"    │
│      }                                                  │
│    ],                                                   │
│    subtotal: 25.98,                                     │
│    tax: 2.60,                                           │
│    total: 28.58,                                        │
│    currency: "USD",                                     │
│    paymentMethod: "cash" | "card" | "upi",              │
│    paymentStatus: "pending" | "paid" | "cancelled",     │
│    status: "draft" | "confirmed" | "preparing" |        │
│             "completed" | "cancelled",                  │
│    staff: ObjectId (ref: User),                         │
│    customerEmail: "customer@example.com",               │
│    createdAt: Date,                                     │
│    updatedAt: Date                                      │
│  }                                                      │
│                                                         │
│  Tables:                                                │
│  {                                                      │
│    _id: ObjectId,                                       │
│    number: 1,                                           │
│    name: "Table 1",                                     │
│    qrCode: "QR-TABLE-001",                              │
│    capacity: 4,                                         │
│    status: "available" | "occupied" | "reserved",       │
│    currentOrder: ObjectId (ref: Order),                 │
│    activeOrders: [ObjectId] (ref: Order),               │
│    createdAt: Date,                                     │
│    updatedAt: Date                                      │
│  }                                                      │
│                                                         │
│  Products:                                              │
│  {                                                      │
│    _id: ObjectId,                                       │
│    itemCode: "PIZ001",                                  │
│    name: "Margherita Pizza",                            │
│    description: "Classic pizza...",                     │
│    category: "Pizza",                                   │
│    basePrice: 12.99,                                    │
│    image: "https://...",                                │
│    variants: [...],                                     │
│    addons: [...],                                       │
│    available: true,                                     │
│    createdAt: Date,                                     │
│    updatedAt: Date                                      │
│  }                                                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Status Flow Diagram

```
┌─────────────────────────────────────────────────────────┐
│                   Order Status Flow                     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Order Level:                                           │
│  ┌───────┐    ┌───────────┐    ┌───────────┐         │
│  │ draft │───▶│ confirmed │───▶│ preparing │         │
│  └───────┘    └───────────┘    └─────┬─────┘         │
│                                       │                 │
│                                       ▼                 │
│                              ┌───────────────┐         │
│                              │   completed   │         │
│                              └───────────────┘         │
│                                       │                 │
│                                       ▼                 │
│                              ┌───────────────┐         │
│                              │ Table becomes │         │
│                              │   available   │         │
│                              └───────────────┘         │
│                                                         │
│  Item Level:                                            │
│  ┌─────────┐    ┌───────────┐    ┌───────────┐       │
│  │ to-cook │───▶│ preparing │───▶│ completed │       │
│  └─────────┘    └───────────┘    └───────────┘       │
│      │               │                  │              │
│      ▼               ▼                  ▼              │
│   Yellow           Blue              Green             │
│   Pulse         Progress Bar       Checkmark          │
│                                                         │
│  Table Status:                                          │
│  ┌───────────┐    ┌──────────┐    ┌───────────┐      │
│  │ available │───▶│ occupied │───▶│ available │      │
│  └───────────┘    └──────────┘    └───────────┘      │
│       │                │                 ▲             │
│       │                │                 │             │
│       │                └─────────────────┘             │
│       │              (order completed)                 │
│       │                                                │
│       └──────────────────────────────────┐            │
│                                           │            │
│                                    ┌──────────┐       │
│                                    │ reserved │       │
│                                    └──────────┘       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Real-Time Update Sequence

```
Time: 0ms
┌─────────────┐
│   Admin     │ Clicks "Confirm Order"
│ (Floor View)│
└──────┬──────┘
       │
Time: 50ms
       ▼
┌─────────────────┐
│  POST /orders   │ Order created in DB
└──────┬──────────┘
       │
Time: 100ms
       ▼
┌─────────────────┐
│  Socket.io      │ Emit 'new-order' event
│  Server         │
└──────┬──────────┘
       │
       ├─────────────────┬─────────────────┐
       │                 │                 │
Time: 150ms             │                 │
       ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Floor View  │   │   Kitchen   │   │   Admin     │
│             │   │   Display   │   │  Dashboard  │
│ Receives    │   │ Receives    │   │ Receives    │
│ event       │   │ event       │   │ event       │
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘
       │                 │                 │
Time: 200ms             │                 │
       ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Update UI   │   │ Show order  │   │ Update      │
│ Toast       │   │ in "To Cook"│   │ stats       │
│ notification│   │ Toast       │   │             │
└─────────────┘   └─────────────┘   └─────────────┘

Total Time: ~200ms (instant for user)
No page refresh needed!
```

---

**This diagram shows the complete architecture and flow of the Odoo POS Cafe system with real-time Socket.io updates.**
