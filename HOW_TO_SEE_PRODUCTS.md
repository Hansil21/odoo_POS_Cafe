# How to See ProductList Component

## ✅ Setup Complete

ProductList is now added to your application!

---

## 🚀 How to Access

### Step 1: Start the Application
```bash
npm run dev
```

### Step 2: Login
- Go to: http://localhost:5173
- Email: `admin@odooposcafe.com`
- Password: `admin123`

### Step 3: View Products
After login, click **"Products"** in the navigation menu

Or go directly to: http://localhost:5173/products

---

## 📍 Navigation Menu

You'll see these menu items:
- Dashboard
- Floor View
- **Products** ← Click here!
- Kitchen
- Reports

---

## 🎯 What You'll See

The ProductList shows:
- ✅ 8 cafe items (Pizza, Burger, Coffee, Pasta)
- ✅ Product images
- ✅ Product names
- ✅ Prices
- ✅ "Add" button (when quantity is 0)
- ✅ Plus/Minus controls (when item is in cart)

---

## 🔧 Port Configuration

Frontend is already running on port **5173** (default Vite port)

Check `frontend/vite.config.js`:
```javascript
server: {
  port: 5173,  // ← Already set!
}
```

---

## ✅ Files Modified

1. **frontend/src/App.jsx** - Added ProductList route
2. **frontend/src/components/Layout.jsx** - Added Products menu item
3. **frontend/src/ProductList.jsx** - The component itself

---

## 🎨 Sample Products

The component shows:
1. Margherita Pizza - $12.99
2. Pepperoni Pizza - $14.99
3. Classic Burger - $9.99
4. Chicken Burger - $8.99
5. Espresso - $3.99
6. Cappuccino - $4.99
7. Latte - $4.99
8. Spaghetti Carbonara - $11.99

---

**Ready to view! Start the app and click "Products" in the menu.**
