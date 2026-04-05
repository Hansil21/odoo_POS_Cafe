# Odoo POS Cafe - Setup Guide

## Quick Start

### 1. Install Dependencies

```bash
npm run install-all
```

This will install dependencies for root, backend, and frontend.

### 2. Setup MongoDB

Option A: Local MongoDB
- Install MongoDB from https://www.mongodb.com/try/download/community
- Start MongoDB service
- Default connection: `mongodb://localhost:27017/odoo-pos-cafe`

Option B: MongoDB Atlas (Cloud)
- Create free account at https://www.mongodb.com/cloud/atlas
- Create a cluster
- Get connection string
- Update `backend/.env` with your connection string

### 3. Configure Environment Variables

Backend (`backend/.env`):
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/odoo-pos-cafe
JWT_SECRET=odoo_pos_cafe_secret_key_2024_production
EMAIL_USER=odooposcafe@gmail.com
EMAIL_PASS=izehbcuvlrzyobgx
NODE_ENV=development
```

Frontend (`frontend/.env`):
```
VITE_API_URL=http://localhost:5000/api
```

### 4. Seed Database

```bash
cd backend
node seed.js
```

This creates:
- Admin user (admin@odooposcafe.com / admin123)
- Sample products (Pizza, Pasta, Burger, Coffee, Water)
- 12 tables

### 5. Start Application

From root directory:
```bash
npm run dev
```

Or start separately:

Backend:
```bash
cd backend
npm run dev
```

Frontend:
```bash
cd frontend
npm run dev
```

### 6. Access Application

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api

## Default Login

```
Email: admin@odooposcafe.com
Password: admin123
```

## Features Checklist

✅ JWT Authentication
✅ Multi-currency with auto-detection
✅ Dark/Light theme toggle
✅ Floor view with table management
✅ Product ordering system
✅ Cart with live updates
✅ Multiple payment methods (Cash, Card, UPI)
✅ UPI QR payment flow (India only)
✅ Email receipts via Nodemailer
✅ Kitchen Display System with stages
✅ Sales reports with charts
✅ Export to PDF/Excel
✅ Responsive design
✅ Smooth animations (Framer Motion)

## Tech Stack

- Frontend: React 18 + Vite
- Styling: Tailwind CSS
- Animations: Framer Motion
- State: Zustand
- Backend: Node.js + Express
- Database: MongoDB + Mongoose
- Auth: JWT
- Email: Nodemailer
- Charts: Recharts
- Export: jsPDF, xlsx

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running
- Check connection string in `.env`
- For Atlas, whitelist your IP address

### Email Not Sending
- Verify Gmail credentials in `.env`
- Enable "Less secure app access" or use App Password
- Check spam folder

### Port Already in Use
- Change PORT in `backend/.env`
- Update VITE_API_URL in `frontend/.env`

## Production Deployment

### Backend
1. Set `NODE_ENV=production`
2. Use strong JWT_SECRET
3. Configure MongoDB Atlas
4. Deploy to Heroku/Railway/Render

### Frontend
1. Build: `npm run build`
2. Deploy `dist` folder to Vercel/Netlify
3. Update API URL to production backend

## Contact

📧 odooposcafe@gmail.com
📞 +91 9313568334
