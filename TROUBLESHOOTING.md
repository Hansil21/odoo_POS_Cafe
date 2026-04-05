# 🔧 Troubleshooting Guide

## Error: "Failed to load products" / "Failed to load tables"

This error means the frontend cannot connect to the backend API. Here's how to fix it:

### ✅ Solution Steps

#### Step 1: Check if Backend is Running

Open a terminal and run:
```bash
cd backend
npm run dev
```

You should see:
```
🚀 Server running on port 5000
✅ MongoDB Connected: localhost
```

If you see errors, continue to Step 2.

#### Step 2: Check MongoDB is Running

MongoDB must be running for the backend to work.

**Windows:**
- Open Services (Win + R, type `services.msc`)
- Find "MongoDB Server"
- Make sure it's "Running"
- If not, right-click → Start

**Or start manually:**
```bash
mongod
```

#### Step 3: Verify Database Has Data

```bash
# Connect to MongoDB
mongosh mongodb://localhost:27017/odoo-pos

# Check collections
show collections

# Count documents
db.products.countDocuments()  # Should be 15
db.tables.countDocuments()    # Should be 12
```

If counts are 0, reseed the database:
```bash
cd backend
node seed.js
```

#### Step 4: Check Frontend is Running

Open another terminal:
```bash
cd frontend
npm run dev
```

You should see:
```
VITE v5.4.21  ready in XXX ms
➜  Local:   http://localhost:5173/
```

#### Step 5: Login Again

The error might be because you're not logged in:

1. Go to http://localhost:5173/login
2. Login with:
   - Email: `admin@odooposcafe.com`
   - Password: `admin123`
3. After login, navigate to any page

#### Step 6: Check Browser Console

Open DevTools (F12) → Console tab

Look for errors:
- **"ERR_NETWORK"** → Backend not running (go to Step 1)
- **"401 Unauthorized"** → Not logged in (go to Step 5)
- **"404 Not Found"** → Wrong API endpoint (check backend routes)

#### Step 7: Check Network Tab

Open DevTools (F12) → Network tab

Try to load a page and look for:
- Red requests → Failed API calls
- Click on failed request → See error details

Common issues:
- **Status: (failed)** → Backend not running
- **Status: 401** → Not authenticated
- **Status: 404** → Route not found
- **Status: 500** → Server error

### 🔍 Quick Diagnostic

Run this in your browser console:
```javascript
fetch('http://localhost:5000/api/health')
  .then(r => r.json())
  .then(d => console.log('✅ Backend is running:', d))
  .catch(e => console.error('❌ Backend is NOT running:', e))
```

If you see "✅ Backend is running", the backend is working.

### 📋 Complete Startup Checklist

1. ✅ MongoDB is running
2. ✅ Backend server is running (port 5000)
3. ✅ Frontend dev server is running (port 5173)
4. ✅ Database is seeded with data
5. ✅ You are logged in
6. ✅ No errors in browser console

### 🚀 Quick Start Commands

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

**Terminal 3 - Seed Database (if needed):**
```bash
cd backend
node seed.js
```

### 🔧 Common Fixes

#### Fix 1: Port Already in Use
If you see "Port 5000 is already in use":

**Windows:**
```bash
# Find process using port 5000
netstat -ano | findstr :5000

# Kill the process (replace PID with actual number)
taskkill /PID <PID> /F
```

#### Fix 2: MongoDB Connection Failed
If backend shows "MongoDB connection failed":

1. Make sure MongoDB is installed
2. Start MongoDB service
3. Check connection string in `backend/.env`:
   ```
   MONGODB_URI=mongodb://localhost:27017/odoo-pos
   ```

#### Fix 3: CORS Error
If you see CORS errors in console:

Check `backend/server.js` has:
```javascript
app.use(cors());
```

#### Fix 4: Authentication Issues
If you keep getting logged out:

1. Clear browser localStorage:
   ```javascript
   localStorage.clear()
   ```
2. Login again
3. Check JWT_SECRET in `backend/.env` exists

### 📞 Still Having Issues?

1. **Check all terminals** - Make sure both backend and frontend are running
2. **Restart everything** - Close all terminals, restart backend and frontend
3. **Clear cache** - Clear browser cache and localStorage
4. **Check logs** - Look at backend terminal for error messages
5. **Verify ports** - Backend on 5000, Frontend on 5173

### ✅ Success Indicators

When everything is working, you should see:

**Backend Terminal:**
```
🚀 Server running on port 5000
✅ MongoDB Connected: localhost
```

**Frontend Terminal:**
```
VITE v5.4.21  ready in XXX ms
➜  Local:   http://localhost:5173/
```

**Browser:**
- No errors in console
- Products load with images
- Tables show on Floor View
- No "Failed to load" messages

### 🎯 Test Everything Works

After fixing, test these:

1. ✅ Login page works
2. ✅ Dashboard shows stats
3. ✅ Floor View shows 12 tables
4. ✅ Order Screen shows 15 products with images
5. ✅ Products page shows all items
6. ✅ Kitchen display works
7. ✅ Reports generate

If all these work, everything is fixed! 🎉
