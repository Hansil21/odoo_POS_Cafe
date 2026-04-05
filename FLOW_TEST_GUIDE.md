# Complete Floor → Order → Kitchen Flow Test Guide

## Prerequisites
1. Backend server running: `cd backend && npm run dev`
2. Frontend server running: `cd frontend && npm run dev`
3. MongoDB running on `mongodb://localhost:27017/odoo-pos`
4. Database seeded with tables and products

## Test Flow

### 1. Floor View → Table Selection
**Steps:**
1. Login with: `admin@odooposcafe.com` / `admin123`
2. Navigate to "Floor View"
3. You should see 12 tables with status (Available/Occupied/Reserved)
4. Click on any table (e.g., "Table 1")

**Expected Result:**
- Redirects to `/order/:tableId`
- Cart store sets `currentTableId`
- If table has existing pending orders, they load into cart
- Products display in grid layout

### 2. Product Selection & Cart Management
**Steps:**
1. Browse products by category (All, Pizza, Pasta, Burger, Coffee, Snacks, Water)
2. Click "Add" button on a product
3. Product should show "+/-" controls
4. Adjust quantity using + and - buttons
5. Check cart panel on right side

**Expected Result:**
- Product quantity updates in real-time
- Cart shows all items with images and prices
- Subtotal, Tax (10%), and Total calculate correctly
- Cart persists per table (switching tables maintains separate carts)

### 3. Order Confirmation & Payment
**Steps:**
1. Click "Proceed to Payment" button
2. Select payment method (Cash/Card/UPI)
3. If UPI selected, QR code displays
4. Click "Confirm Payment" (for UPI) or proceed directly
5. Enter email address
6. Click "Confirm Payment"

**Expected Result:**
- Order created with status: `confirmed`
- All items have status: `to-cook`
- Payment status: `paid` (UPI) or `pending` (Cash/Card)
- Table status updates to `occupied`
- Success message displays
- Redirects back to Floor View

### 4. Real-Time Kitchen Display (CRITICAL)
**Steps:**
1. Open Kitchen Display in same or different browser tab
2. After order confirmation, check Kitchen Display

**Expected Result:**
- Order appears IMMEDIATELY in "To Cook" column
- No page refresh needed
- Shows: Product name, quantity, table name
- "To Cook" items pulse/blink for attention

**Console Logs to Verify:**
```
✅ Socket connected: [socket-id]
📡 Attempting to join kitchen room
📨 Received new-order: [order-object]
🍳 New order in kitchen: [order-object]
```

### 5. Kitchen Status Updates
**Steps:**
1. In Kitchen Display, click on an item in "To Cook"
2. Item moves to "Preparing" column
3. Click again to move to "Completed"

**Expected Result:**
- Item status updates: `to-cook` → `preparing` → `completed`
- Visual changes: Yellow → Blue → Green
- Progress bar shows in "Preparing" stage
- Checkmark shows in "Completed" stage

**Console Logs to Verify:**
```
📡 Emitted order-updated event: [order-number]
📨 Received order-updated: [order-object]
🔄 Order updated in kitchen: [order-object]
```

### 6. Real-Time Floor View Updates
**Steps:**
1. Keep Floor View open while kitchen updates order
2. Watch table status change in real-time

**Expected Result:**
- Table status updates without refresh
- "Available" → "Occupied" when order placed
- Status reflects current order state

**Console Logs to Verify:**
```
✅ Socket connected: [socket-id]
📡 Attempting to join admin room
📨 Received new-order: [order-object]
📥 New order received: [order-object]
📨 Received order-updated: [order-object]
🔄 Order updated: [order-object]
```

### 7. Multiple Orders Per Table
**Steps:**
1. Select a table that already has an order
2. Add more products
3. Confirm new order

**Expected Result:**
- Previous order remains in database
- New order created separately
- Both orders linked to same table via `activeOrders` array
- Kitchen shows both orders
- Cart loads most recent pending order

### 8. Table Switching
**Steps:**
1. Select Table 1, add products
2. Navigate back to Floor View
3. Select Table 2, add different products
4. Go back to Table 1

**Expected Result:**
- Table 1 cart persists with original items
- Table 2 has separate cart
- No cart data mixing between tables
- Each table maintains independent state

## Troubleshooting

### Socket.io Not Connecting
**Check:**
1. Backend console shows: `🔌 Socket.io ready for real-time updates`
2. Frontend console shows: `✅ Socket connected: [id]`
3. No CORS errors in browser console

**Fix:**
- Restart backend server
- Clear browser cache
- Check port 5000 is not blocked

### Orders Not Appearing in Kitchen
**Check:**
1. Kitchen Display is open and connected
2. Console shows `📡 Attempting to join kitchen room`
3. Backend emits events: `📡 Emitted new-order event`

**Fix:**
- Refresh Kitchen Display page
- Check browser console for errors
- Verify Socket.io connection

### Cart Not Persisting
**Check:**
1. Browser localStorage has `cart-storage` key
2. Console shows no Zustand errors
3. `currentTableId` is set correctly

**Fix:**
- Clear localStorage and retry
- Check browser console for errors
- Verify `setCurrentTable()` is called

### Email Errors (Non-Critical)
**Note:** Email errors don't block order creation
- Orders still work without email
- Check backend console for email warnings
- Email is optional feature

## Success Criteria

✅ **Floor → Order Flow:**
- Table selection loads correct cart
- Products add to cart smoothly
- Cart persists per table

✅ **Order → Kitchen Flow:**
- Order confirmation creates order in database
- Kitchen receives order IMMEDIATELY via Socket.io
- No page refresh needed

✅ **Kitchen → Floor Flow:**
- Kitchen status updates emit Socket.io events
- Floor View updates table status in real-time
- Multiple orders per table handled correctly

✅ **Real-Time Updates:**
- Socket.io connects on all pages
- Events emit and receive correctly
- Console logs show proper flow

## Common Issues

### Issue: Items not showing in Kitchen
**Cause:** Item status not set to 'to-cook'
**Solution:** Verify PaymentModal sets `status: 'to-cook'` for each item

### Issue: Table status not updating
**Cause:** Socket.io not emitting or receiving events
**Solution:** Check Socket.io connection and room joining

### Issue: Cart clears when switching tables
**Cause:** Cart store not persisting correctly
**Solution:** Verify Zustand persist middleware is working

### Issue: Multiple orders overwriting each other
**Cause:** Not using `$push` for activeOrders
**Solution:** Verify orders route uses `$push: { activeOrders: order._id }`

## Testing Checklist

- [ ] Backend server running without errors
- [ ] Frontend server running without errors
- [ ] MongoDB connected successfully
- [ ] Socket.io connected on backend
- [ ] Floor View displays all tables
- [ ] Table selection loads products
- [ ] Products add to cart correctly
- [ ] Cart persists per table
- [ ] Order confirmation works
- [ ] Kitchen receives order immediately
- [ ] Kitchen status updates work
- [ ] Floor View updates in real-time
- [ ] Multiple orders per table work
- [ ] Table switching maintains separate carts
- [ ] Console logs show proper Socket.io flow

## Next Steps After Testing

If all tests pass:
1. System is production-ready for basic POS operations
2. Can add more features (reports, analytics, etc.)
3. Can deploy to production environment

If tests fail:
1. Check console logs for specific errors
2. Verify Socket.io connection
3. Check database for order creation
4. Review this guide's troubleshooting section
