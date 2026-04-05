# Data Fetching Guide - Odoo POS Cafe

## Database Structure

### Collections in MongoDB (`odoo-pos` database)

1. **users** - User accounts (admin, staff)
2. **products** - Menu items with variants and add-ons
3. **tables** - Restaurant tables with status
4. **orders** - Customer orders with items
5. **sessions** - POS session tracking

## Data Flow by Page

### 1. Login/Register Pages
- **API**: `POST /api/auth/login`, `POST /api/auth/register`
- **Data**: User credentials
- **Storage**: JWT token in localStorage via Zustand
- **Error Handling**: Toast notifications for invalid credentials

### 2. Dashboard Page
- **API**: `GET /api/reports/sales`
- **Data Fetched**:
  - Total sales amount
  - Total orders count
  - Top products with revenue
  - Order history
- **Refresh**: On component mount
- **Error Handling**: Shows error toast, displays 0 values on failure

### 3. Floor View Page
- **API**: `GET /api/tables`
- **Data Fetched**:
  - All tables with status (available/occupied/reserved)
  - Table capacity
  - Current order reference
- **Refresh**: On component mount
- **Error Handling**: Shows error toast, empty grid on failure

### 4. Order Screen Page
- **APIs**: 
  - `GET /api/products` - All menu items
  - `GET /api/tables/:id` - Specific table info
- **Data Fetched**:
  - Products with images, prices, variants, add-ons
  - Table information
- **Cart**: Managed by Zustand store (local state)
- **Refresh**: On component mount, when tableId changes
- **Error Handling**: 
  - Products: Shows error toast
  - Table: Falls back to default table name if not found

### 5. Kitchen Display Page
- **API**: `GET /api/reports/kitchen`
- **Data Fetched**:
  - Orders with status: confirmed, preparing
  - Order items with quantities
  - Table information
- **Refresh**: Every 10 seconds (auto-refresh)
- **Error Handling**: Shows error toast, continues polling

### 6. Reports Page
- **API**: `GET /api/reports/sales?startDate=&endDate=&period=`
- **Data Fetched**:
  - Filtered sales data
  - Top products by revenue
  - Order statistics
- **Filters**: Period, date range
- **Export**: PDF and Excel generation
- **Refresh**: When filters change
- **Error Handling**: Shows error toast

### 7. Products Page
- **API**: `GET /api/products`
- **Data Fetched**:
  - All products with full details
  - Images, item codes, variants, add-ons
- **Cart**: Local state (not connected to global cart)
- **Refresh**: On component mount
- **Error Handling**: Shows error toast, loading spinner

### 8. Terminal Page
- **API**: 
  - `GET /api/sessions/current` - Active session
  - `POST /api/sessions/open` - Open new session
  - `PATCH /api/sessions/:id/close` - Close session
- **Data Fetched**:
  - Current session info
  - Session statistics
- **Refresh**: On component mount
- **Error Handling**: Shows no session message if none active

## Authentication Flow

1. User logs in → JWT token stored in Zustand
2. Token added to all API requests via axios interceptor
3. Protected routes check for token
4. Backend middleware validates token
5. User data available in `useAuthStore`

## Error Handling Strategy

### Frontend
- All API calls wrapped in try-catch
- Toast notifications for user-facing errors
- Console.error for debugging
- Loading states during fetch
- Fallback UI for failed data loads

### Backend
- 500 errors for server issues
- 404 errors for not found
- 400 errors for validation
- Proper error messages in response

## Data Refresh Patterns

### Manual Refresh
- Dashboard: On mount
- Floor View: On mount
- Order Screen: On mount, on table change
- Reports: On filter change
- Products: On mount

### Auto Refresh
- Kitchen Display: Every 10 seconds
- Session data: On session actions

### Real-time Updates
- Cart: Zustand state updates
- Order items: Optimistic UI updates

## Testing Data Fetch

### 1. Verify Database
```bash
# Connect to MongoDB
mongosh mongodb://localhost:27017/odoo-pos

# Check collections
show collections

# Count documents
db.products.countDocuments()  # Should be 15
db.tables.countDocuments()    # Should be 12
db.users.countDocuments()     # Should be 1
```

### 2. Test API Endpoints
```bash
# Login first to get token
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@odooposcafe.com","password":"admin123"}'

# Test products endpoint
curl http://localhost:5000/api/products \
  -H "Authorization: Bearer YOUR_TOKEN"

# Test tables endpoint
curl http://localhost:5000/api/tables \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### 3. Frontend Testing
1. Open browser DevTools → Network tab
2. Login to application
3. Navigate to each page
4. Verify API calls succeed (200 status)
5. Check Console for errors
6. Verify data displays correctly

## Common Issues & Solutions

### Issue: "Failed to load products"
- **Cause**: Backend not running or database empty
- **Solution**: 
  1. Start backend: `cd backend && npm run dev`
  2. Reseed database: `cd backend && node seed.js`

### Issue: "Table not found"
- **Cause**: Invalid table ID in URL
- **Solution**: Navigate from Floor View, not direct URL

### Issue: "No active session"
- **Cause**: No POS session opened
- **Solution**: Click "Open Session" on Terminal page

### Issue: Empty dashboard/reports
- **Cause**: No orders in database
- **Solution**: Create test orders through Order Screen

### Issue: Authentication errors
- **Cause**: Token expired or invalid
- **Solution**: Logout and login again

## Data Seeding

The seed script (`backend/seed.js`) creates:
- 1 admin user
- 15 products (with variants and add-ons)
- 12 tables

Run seed script:
```bash
cd backend
node seed.js
```

## API Response Examples

### Products
```json
[
  {
    "_id": "...",
    "itemCode": "PIZ001",
    "name": "Margherita Pizza",
    "category": "Pizza",
    "basePrice": 299,
    "image": "https://...",
    "variants": [
      { "name": "Small", "price": 299 },
      { "name": "Medium", "price": 449 }
    ],
    "addons": [
      { "name": "Extra Cheese", "price": 50 }
    ]
  }
]
```

### Tables
```json
[
  {
    "_id": "...",
    "number": 1,
    "name": "Table 1",
    "capacity": 4,
    "status": "available",
    "currentOrder": null
  }
]
```

### Orders
```json
[
  {
    "_id": "...",
    "orderNumber": "ORD-1234567890",
    "table": { ... },
    "items": [
      {
        "product": { ... },
        "name": "Pizza",
        "quantity": 2,
        "price": 299,
        "status": "pending"
      }
    ],
    "total": 598,
    "paymentStatus": "pending"
  }
]
```

## Performance Optimization

1. **Pagination**: Not implemented (suitable for small datasets)
2. **Caching**: Browser caches API responses
3. **Lazy Loading**: Images loaded on demand
4. **Debouncing**: Search/filter inputs debounced
5. **Memoization**: React components memoized where needed

## Security

1. All routes protected with JWT authentication
2. Passwords hashed with bcrypt
3. CORS enabled for frontend origin
4. Environment variables for sensitive data
5. Input validation on backend

## Monitoring

Check these for data flow issues:
1. Browser Console - Frontend errors
2. Network Tab - API calls and responses
3. Backend Terminal - Server logs
4. MongoDB Compass - Database state
