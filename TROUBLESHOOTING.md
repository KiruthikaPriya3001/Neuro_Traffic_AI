# Troubleshooting Guide

## Login Issues

### "Failed to fetch" Error

This error means the frontend cannot connect to the backend API. Follow these steps:

#### 1. Check if Backend Server is Running

**Terminal 1 - Start Backend:**
```bash
cd backend
npm install  # If not already installed
npm run dev
```

You should see:
```
🚀 Neuro Traffic API Server running on http://localhost:3001
📡 API endpoint: http://localhost:3001/api
🔐 Default credentials: admin / admin123
✅ Default admin user created: admin/admin123
```

#### 2. Check Backend Port

The backend should run on port **3001**. If you see an error about port already in use:

- Check what's using port 3001: `netstat -ano | findstr :3001` (Windows) or `lsof -i :3001` (Mac/Linux)
- Change port in `backend/.env`: `PORT=3002`
- Update frontend `.env`: `VITE_API_URL=http://localhost:3002/api`

#### 3. Verify API URL

Check `project/.env` file exists and has:
```
VITE_API_URL=http://localhost:3001/api
```

If `.env` doesn't exist, create it:
```bash
cp .env.example .env
```

#### 4. Check CORS Configuration

The backend should allow requests from `http://localhost:5173`. Check `backend/server.js` CORS settings.

#### 5. Test Backend Directly

Open browser and go to:
```
http://localhost:3001/health
```

You should see:
```json
{
  "status": "healthy",
  "timestamp": "...",
  "database": "connected"
}
```

#### 6. Check Browser Console

Open browser DevTools (F12) → Console tab. Look for:
- CORS errors
- Network errors
- Failed fetch requests

#### 7. Database Issues

If admin user doesn't exist, initialize database:

```bash
cd backend
npm run init-db
```

Or delete database to recreate:
```bash
# Windows
del backend\data\traffic.db

# Mac/Linux
rm backend/data/traffic.db
```

Then restart backend server.

## Common Issues

### Backend Won't Start

**Error: Cannot find module**
```bash
cd backend
npm install
```

**Error: Port already in use**
- Change PORT in `backend/.env`
- Or kill process using port 3001

**Error: Database locked**
- Close any database viewers
- Restart backend server

### Frontend Can't Connect

**Check:**
1. Backend is running on correct port
2. `.env` file has correct `VITE_API_URL`
3. Restart frontend dev server after changing `.env`
4. Check browser console for errors

### Login Credentials Don't Work

**Default credentials:**
- Username: `admin`
- Password: `admin123`

**If login fails:**
1. Check backend logs for errors
2. Verify admin user exists in database
3. Run `npm run init-db` in backend folder
4. Check password hash in database

### Database Errors

**Reset database:**
```bash
# Delete database file
rm backend/data/traffic.db  # Mac/Linux
del backend\data\traffic.db  # Windows

# Restart backend (will recreate database)
cd backend
npm run dev
```

## Quick Fix Checklist

- [ ] Backend server is running (`npm run backend:dev`)
- [ ] Frontend server is running (`npm run dev`)
- [ ] `.env` file exists with correct `VITE_API_URL`
- [ ] Backend port matches frontend API URL
- [ ] Database file exists in `backend/data/`
- [ ] Admin user exists (check backend startup logs)
- [ ] No CORS errors in browser console
- [ ] Backend health check works (`http://localhost:3001/health`)

## Still Having Issues?

1. Check backend logs in `backend/logs/` directory
2. Check browser console for detailed errors
3. Verify all dependencies are installed:
   ```bash
   npm install
   cd backend && npm install
   ```
4. Try restarting both servers
5. Clear browser cache and localStorage

