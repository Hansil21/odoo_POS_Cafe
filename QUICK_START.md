# Quick Start Guide - Test the Complete Flow

## Step 1: Start Backend Server

Open a terminal and run:
```bash
cd backend
npm run dev
```

**Wait for these messages:**
```
🚀 Server running on port 5000
🔌 Socket.io ready for real-time updates
✅ MongoDB Connected: localhost
```

**Note:** You may see email warnings - this is normal and doesn't affect functionality.

## Step 2: Start Frontend Server

Open a NEW terminal and run:
```bash
cd frontend
npm run dev
```

**Wait for:**
```
➜  Local:   http://localhost:5173/
```

## Step 3: Login

1. Open browser: http://localhost:5173
2. Login with:
   - Email: `admin@odooposcafe.com`
   - Password: `admin123`

## Step 4: Test the Complete Flow

### A. Open Multiple Tabs (Important!)

Open these in separate browser tabs:
1. **Tab 1:** Floor View - http://localhost:5173/floor
2. **Tab 2:** Kitchen Display - http://localhost:5173/kitchen

### B. Create an Order (Tab 1 - Floor View)

1. Click on "Table 1"
2. You'll see products displayed
3. Click "Add" on any product (e.g., Margherita Pizza)
4. Product should show "+/-" controls
5. Click "+" to add more quantity
6. Check the cart panel on the right
7. Click "Proceed to Payment"
8. Select "Cash" as payment method
9. Enter any email (e.g., test@example.com)
10. Click "Confirm Payment"

### C. Watch Kitchen Display (Tab 2)

**IMMEDIATELY after confirming the order:**
- Switch to Tab 2 (Kitchen Display)
- You should see the order appear in "To Cook" column
- NO page refresh needed!
- The item should be pulsing/blinking

### D. Update Order Status (Tab 2 - Kitchen)

1. Click on the order item in "To Cook"
2. It moves to "Preparing" column (blue color)
3. Click again
4. It moves to "Completed" column (green color with checkmark)

### E. Verify Real-Time Updates (Tab 1)

1. Switch back to Tab 1 (Floor View)
2. Table 1 should show "Occupied" status
3. Status updates automatically without refresh

## Step 5: Check Console Logs

### Backend Terminal Should Show:
```
👤 Client connected: [socket-id]
👨‍💼 Admin joined
👨‍🍳 Kitchen joined
📡 Emitted new-order event: ORD-xxxxx
📡 Emitted order-updated event: ORD-xxxxx
```

### Browser Console (F12) Should Show:

**Floor View Tab:**
```
✅ Socket connected: [socket-id]
📡 Attempting to join admin room
📨 Received new-order: [order-object]
📥 New order received: [order-object]
```

**Kitchen Tab:**
```
✅ Socket connected: [socket-id]
📡 Attempting to join kitchen room
📨 Received new-order: [order-object]
🍳 New order in kitchen: [order-object]
```

## Step 6: Test Multiple Orders

1. Go back to Floor View
2. Click "Table 2"
3. Add different products
4. Confirm order
5. Watch Kitchen Display update with new order
6. Both orders should be visible

## Step 7: Test Table Switching

1. Click "Table 1" - should show previous cart (if not completed)
2. Click "Table 3" - should show empty cart
3. Add products to Table 3
4. Go back to Table 1 - original cart should still be there

## Success Indicators

✅ **Everything is working if:**
- Products load on order screen
- Cart updates when adding products
- Order confirmation succeeds
- Kitchen receives order IMMEDIATELY (no refresh)
- Kitchen status updates work
- Floor View updates automatically
- Console logs show Socket.io events
- Multiple tables maintain separate carts

## Troubleshooting

### Problem: Products not loading
**Solution:** 
1. Check backend is running
2. Run: `cd backend && node seed.js`
3. Refresh browser

### Problem: Kitchen not receiving orders
**Solution:**
1. Check browser console for Socket.io errors
2. Refresh Kitchen Display page
3. Check backend console shows "Kitchen joined"

### Problem: Cart not persisting
**Solution:**
1. Clear browser localStorage (F12 → Application → Local Storage → Clear)
2. Refresh page
3. Try again

### Problem: Email errors in backend
**Solution:**
- This is normal and doesn't affect orders
- Orders will still work
- Email is optional

## What to Look For

### Visual Indicators:
- ✅ Products display with images
- ✅ Cart shows items with quantities
- ✅ Kitchen items have colored backgrounds (yellow/blue/green)
- ✅ "To Cook" items pulse/blink
- ✅ "Preparing" items show progress bar
- ✅ "Completed" items show checkmark

### Functional Indicators:
- ✅ No page refreshes needed
- ✅ Updates happen instantly
- ✅ Toast notifications appear
- ✅ Cart persists per table
- ✅ Multiple orders work

## Next Steps

If everything works:
1. ✅ System is ready for production testing
2. ✅ Can add more features
3. ✅ Can deploy to production

If something doesn't work:
1. Check `DIAGNOSTIC_CHECKLIST.md`
2. Review `FLOW_TEST_GUIDE.md`
3. Check console logs for errors

## Quick Commands Reference

```bash
# Start backend
cd backend && npm run dev

# Start frontend
cd frontend && npm run dev

# Reseed database
cd backend && node seed.js

# Check MongoDB
mongod --version

# Kill port 5000 (if needed)
# Windows: netstat -ano | findstr :5000
# Then: taskkill /PID [PID] /F

# Kill port 5173 (if needed)
# Windows: netstat -ano | findstr :5173
# Then: taskkill /PID [PID] /F
```

## Login Credentials

- Email: `admin@odooposcafe.com`
- Password: `admin123`

## Important URLs

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api
- Health Check: http://localhost:5000/api/health
- Floor View: http://localhost:5173/floor
- Kitchen: http://localhost:5173/kitchen
- Dashboard: http://localhost:5173/dashboard

---

**Ready to test? Start with Step 1!** 🚀
