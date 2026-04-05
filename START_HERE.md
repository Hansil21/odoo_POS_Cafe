# 🚀 START HERE - Quick Setup Guide

## Error: "Failed to load products" / "Failed to load tables"

This means the backend server is not running. Follow these steps:

---

## ⚡ Quick Fix (3 Steps)

### Step 1: Start Backend Server
Open a terminal in the project folder and run:
```bash
cd backend
npm run dev
```

**Wait for this message:**
```
🚀 Server running on port 5000
✅ MongoDB Connected: localhost
```

### Step 2: Start Frontend Server
Open ANOTHER terminal and run:
```bash
cd frontend
npm run dev
```

**Wait for this message:**
```
VITE v5.4.21  ready in XXX ms
➜  Local:   http://localhost:5173/
```

### Step 3: Login
1. Open browser: http://localhost:5173
2. Login with:
   - **Email:** `admin@odooposcafe.com`
   - **Password:** `admin123`

**That's it!** Everything should work now.

---

## 🔍 If Still Not Working

### Check MongoDB is Running

**Windows:**
1. Press `Win + R`
2. Type `services.msc` and press Enter
3. Find "MongoDB Server"
4. Make sure Status is "Running"
5. If not, right-click → Start

### Reseed Database
If you see empty pages, reseed the database:
```bash
cd backend
node seed.js
```

You should see:
```
✅ MongoDB Connected
🗑️  Cleared existing data
👤 Admin user created
🍕 Products created
🪑 Tables created
✅ Seed data created successfully!
```

---

## ✅ What You Should See

After following the steps above:

1. **Dashboard** - Shows statistics
2. **Floor View** - Shows 12 tables
3. **Order Screen** - Shows 15 products with images
4. **Products Page** - Shows all menu items
5. **Kitchen Display** - Shows orders
6. **Reports** - Shows sales data

---

## 🆘 Quick Troubleshooting

### Backend won't start?
- Make sure MongoDB is running
- Check if port 5000 is free
- Run `npm install` in backend folder

### Frontend won't start?
- Check if port 5173 is free
- Run `npm install` in frontend folder

### Can't login?
- Make sure backend is running
- Reseed database: `cd backend && node seed.js`
- Use correct credentials (see Step 3 above)

### Still seeing errors?
- Close all terminals
- Restart backend (Step 1)
- Restart frontend (Step 2)
- Clear browser cache (Ctrl + Shift + Delete)
- Login again (Step 3)

---

## 📁 Project Structure

```
odoo-pos-cafe/
├── backend/          ← Start this first
│   ├── server.js
│   ├── seed.js
│   └── package.json
├── frontend/         ← Start this second
│   ├── src/
│   └── package.json
└── README.md
```

---

## 🎯 Remember

**Always run these 2 terminals:**
1. Backend: `cd backend && npm run dev`
2. Frontend: `cd frontend && npm run dev`

**Keep both running while using the app!**

---

## ✨ Features Available

Once everything is running:

- 🍕 15 Products with images
- 🪑 12 Tables
- 🛒 Shopping cart
- 💳 Multiple payment methods
- 👨‍🍳 Kitchen display
- 📊 Sales reports
- 🌙 Dark/Light theme
- 💱 Currency selector
- 📱 Fully responsive

---

## 📞 Need More Help?

Check these files:
- `TROUBLESHOOTING.md` - Detailed troubleshooting
- `DATA_FETCHING_GUIDE.md` - How data flows
- `FINAL_STATUS.md` - Complete feature list

---

**Happy coding! 🎉**
