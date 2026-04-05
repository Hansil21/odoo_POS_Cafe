# System Diagnostic Checklist

## Quick Health Check

Run these commands to verify your system is ready:

### 1. Check Backend Server
```bash
cd backend
npm run dev
```

**Expected Output:**
```
🚀 Server running on port 5000
🔌 Socket.io ready for real-time updates
✅ MongoDB Connected: localhost
⚠️  Email service not configured properly (optional - orders still work)
```

### 2. Check Frontend Server
```bash
cd frontend
npm run dev
```

**Expected Output:**
```
VITE v5.x.x ready in xxx ms
➜  Local:   http://localhost:5173/
```

### 3. Check MongoDB
```bash
# Windows
mongod --version

# Or check if service is running
# Open MongoDB Compass and connect to: mongodb://localhost:27017
```

### 4. Verify Database Seeding
```bash
cd backend
node seed.js
```

**Expected Output:**
```
✅ MongoDB Connected
🗑️  Cleared existing data
👤 Created admin user
🍕 Created 12 products
🪑 Created 12 tables with QR codes
✅ Database seeded successfully!
```

## Browser Console Checks

### Floor View Page
Open browser console (F12) and check for:
```
✅ Socket connected: [socket-id]
📡 Attempting to join admin room
```

### Kitchen Display Page
Open browser console (F12) and check for:
```
✅ Socket connected: [socket-id]
📡 Attempting to join kitchen room
```

### Order Screen Page
Open browser console (F12) and check for:
```
✅ Socket connected: [socket-id]
```

## File Verification

### Backend Files Modified
- ✅ `backend/routes/orders.js` - Socket.io events added
- ✅ `backend/routes/email.js` - Error handling improved
- ✅ `backend/server.js` - Socket.io configured

### Frontend Files Modified
- ✅ `frontend/src/store/cartStore.js` - Table-specific cart logic
- ✅ `frontend/src/hooks/useSocket.js` - Socket.io hook created
- ✅ `frontend/src/pages/OrderScreen.jsx` - Table loading logic
- ✅ `frontend/src/pages/FloorView.jsx` - Real-time updates
- ✅ `frontend/src/pages/Kitchen.jsx` - Real-time updates
- ✅ `frontend/src/components/PaymentModal.jsx` - Item status setting

## Dependencies Check

### Backend Dependencies
```bash
cd backend
npm list socket.io nodemailer
```

Should show:
- socket.io@4.x.x
- nodemailer@6.x.x

### Frontend Dependencies
```bash
cd frontend
npm list socket.io-client zustand
```

Should show:
- socket.io-client@4.8.3
- zustand@4.4.7

## Common Error Messages & Solutions

### Error: "ECONNREFUSED 127.0.0.1:27017"
**Problem:** MongoDB not running
**Solution:** Start MongoDB service or run `mongod`

### Error: "Port 5000 already in use"
**Problem:** Backend port conflict
**Solution:** Kill process on port 5000 or change PORT in backend/.env

### Error: "Port 5173 already in use"
**Problem:** Frontend port conflict
**Solution:** Kill process on port 5173 or Vite will suggest alternative port

### Error: "Missing credentials for PLAIN"
**Problem:** Email configuration issue
**Solution:** This is non-critical - orders still work without email

### Error: "Failed to load products"
**Problem:** Backend not running or API connection issue
**Solution:** Ensure backend is running on port 5000

### Error: "Socket connection error"
**Problem:** Socket.io not connecting
**Solution:** 
1. Check backend is running
2. Check CORS configuration
3. Restart both servers

## Network Verification

### Test Backend API
Open browser and visit:
- http://localhost:5000/api/health

Should return:
```json
{
  "status": "OK",
  "message": "Server is running"
}
```

### Test Frontend
Open browser and visit:
- http://localhost:5173

Should show login page

## Login Credentials

**Admin Account:**
- Email: `admin@odooposcafe.com`
- Password: `admin123`

## Socket.io Event Flow

### When Order is Created:
1. Frontend: PaymentModal calls `ordersAPI.create()`
2. Backend: Order created in database
3. Backend: Emits `new-order` to `admin-room` and `kitchen-room`
4. Frontend: FloorView receives `new-order` event
5. Frontend: Kitchen receives `new-order` event
6. Both update UI without refresh

### When Kitchen Updates Status:
1. Frontend: Kitchen clicks item
2. Frontend: Calls `ordersAPI.updateItemStatus()`
3. Backend: Updates item status in database
4. Backend: Emits `order-updated` to `admin-room` and `kitchen-room`
5. Frontend: FloorView receives `order-updated` event
6. Frontend: Kitchen receives `order-updated` event
7. Both update UI without refresh

## Performance Checks

### Database Query Speed
Orders should load in < 500ms
Products should load in < 200ms

### Socket.io Latency
Events should propagate in < 100ms on localhost

### Cart Operations
Add/remove items should be instant (< 50ms)

## Security Checks

### JWT Token
- Stored in localStorage as `auth-storage`
- Sent in Authorization header
- Expires after session

### API Protection
- Most routes require authentication
- Customer routes are public (for QR ordering)
- Email route requires authentication

## Final Verification

Run through this quick test:
1. ✅ Login successful
2. ✅ Floor View shows tables
3. ✅ Click table → Products load
4. ✅ Add product → Cart updates
5. ✅ Confirm order → Success message
6. ✅ Kitchen shows order immediately
7. ✅ Click item in kitchen → Status updates
8. ✅ Floor View updates without refresh

If all ✅ pass, system is working correctly!

## Support

If issues persist:
1. Check all console logs (backend + frontend)
2. Verify MongoDB has data (use MongoDB Compass)
3. Clear browser cache and localStorage
4. Restart both servers
5. Re-seed database if needed
