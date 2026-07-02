# 🛍️ Thrift Kadai — E-Commerce Website

A complete full-stack thrift fashion e-commerce website with admin panel.

## 🚀 How to Run

### Prerequisites
- Node.js (v16 or higher) — https://nodejs.org

### Step 1 — Install Dependencies
```bash
cd backend
npm install
```

### Step 2 — Start the Server
```bash
npm start
```
Or for auto-restart on file changes:
```bash
npm run dev
```

### Step 3 — Open in Browser
- **Website:** http://localhost:3000
- **Admin Panel:** http://localhost:3000/admin

## 🔐 Admin Login
- **Username:** `admin`
- **Password:** `admin123`

## 📁 Project Structure
```
thrift-kadai/
├── frontend/          # Public website
│   ├── index.html     # Main homepage
│   ├── css/style.css  # Styles
│   └── js/main.js     # Frontend JS
├── admin/
│   └── index.html     # Admin login + dashboard
├── backend/
│   ├── server.js      # Express server
│   ├── routes/
│   │   ├── auth.js    # Login/logout API
│   │   └── products.js # Products CRUD API
│   └── data/
│       └── db.js      # In-memory database
└── uploads/           # Product images stored here
```

## ✅ Features
- Beautiful dark luxury design with gold accents
- Product listing with search & filters
- WhatsApp enquiry integration
- Instagram & YouTube links
- Admin panel with JWT authentication
- Rate limiting (3 attempts → 15 min lockout)
- Product CRUD (Add/Edit/Delete/View)
- Image upload for products
- Mobile responsive

## 🔧 VS Code Tips
1. Install the "Live Server" extension for hot-reloading
2. Install "REST Client" to test APIs
3. Open terminal with Ctrl+` and run `cd backend && npm start`

## 📈 To Connect Real Database (MongoDB)
Replace `backend/data/db.js` with MongoDB using `mongoose`
```bash
npm install mongoose
```
