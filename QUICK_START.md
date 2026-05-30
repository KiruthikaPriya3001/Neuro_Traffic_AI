# Quick Start Guide - Simple Backend

## ✅ Fixed: No More Build Tools Required!

The backend now uses **lowdb** (pure JavaScript) instead of better-sqlite3. No Visual Studio or build tools needed!

## Installation & Run

### Step 1: Install Backend Dependencies

```bash
cd backend
npm install
```

This will install all dependencies **without** requiring Visual Studio build tools.

### Step 2: Start Backend Server

```bash
cd backend
npm start
``` 

You should see:
```
🚀 Neuro Traffic API Server running on http://localhost:3001
📡 API endpoint: http://localhost:3001/api
🔐 Default credentials: admin / admin123
✅ Database ready
✅ Default admin user created: admin/admin123
```

### Step 3: Start Frontend (in another terminal)

```bash
# In the project root folder
npm run dev
```

### Step 4: Login

- Open: http://localhost:5173
- Username: `admin`
- Password: `admin123`

## What Changed?

- ✅ **Removed**: `better-sqlite3` (required Visual Studio)
- ✅ **Added**: `lowdb` (pure JavaScript, no compilation)
- ✅ **Simplified**: Logger (console-based, no file system)
- ✅ **Removed**: Heavy dependencies (helmet, winston, rate-limit, multer, sharp)

## Database

The database is now stored as a simple JSON file:
- Location: `backend/data/db.json`
- No setup required - created automatically
- Easy to backup/restore

## Troubleshooting

### If npm install fails:
1. Delete `node_modules` folder: `rm -rf node_modules` (Mac/Linux) or `rmdir /s node_modules` (Windows)
2. Delete `package-lock.json`
3. Run `npm install` again

### If backend won't start:
- Check if port 3001 is available
- Make sure you're in the `backend` directory
- Check console for error messages

### Database reset:
- Delete `backend/data/db.json`
- Restart backend (will recreate with default admin user)

## That's It!

The backend is now simple and works without any build tools. Just install and run! 🚀

