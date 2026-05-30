# Setup Guide - Neuro Traffic Management System

## Prerequisites

- Node.js 18+ and npm
- Git

## Installation

### 1. Install Frontend Dependencies

```bash
npm install
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
cd ..
```

Or use the combined command:
```bash
npm run install:all
```

### 3. Environment Setup

Copy the example environment files:

```bash
cp .env.example .env


- **Username:** `admin`
- **Password:** `admin123`

## Features Implemented

✅ Backend API with Express.js
✅ SQLite Database with schema
✅ JWT Authentication & Authorization
✅ Role-based Access Control (Admin, Operator, Viewer)
✅ Comprehensive Error Handling
✅ Input Validation
✅ Logging & Monitoring (Winston)
✅ Image Validation & Compression
✅ API Integration
✅ Error Boundaries
✅ Mobile Responsive Design
✅ Security Headers (Helmet)
✅ Rate Limiting
✅ Analytics Endpoints
✅ Audit Logging

## Project Structure

```
project/
├── backend/              # Backend API
│   ├── config/          # Database, logger config
│   ├── middleware/      # Auth, validation, error handling
│   ├── routes/          # API routes
│   └── server.js        # Main server file
├── src/
│   ├── components/      # React components
│   ├── services/        # API service
│   └── utils/           # Utilities
└── package.json
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user

### Detections
- `POST /api/detections` - Create detection
- `GET /api/detections` - Get all detections (paginated)
- `GET /api/detections/stats/summary` - Get statistics
- `GET /api/detections/:id` - Get detection by ID

### Analytics
- `GET /api/analytics/dashboard` - Dashboard analytics
- `GET /api/analytics/accuracy` - Accuracy metrics
- `GET /api/analytics/traffic-flow` - Traffic flow data
- `GET /api/analytics/export` - Export data (admin only)

## Testing

Run type checking:
```bash
npm run typecheck
```

Run linting:
```bash
npm run lint
```

## Production Build

Build frontend:
```bash
npm run build
```

Start backend:
```bash
npm run backend:start
```

## Troubleshooting

### Backend won't start
- Check if port 3001 is available
- Verify database directory exists: `backend/data/`
- Check backend logs in `backend/logs/`

### Frontend can't connect to API
- Verify backend is running on port 3001
- Check `VITE_API_URL` in `.env`
- Check CORS settings in backend

### Database errors
- Delete `backend/data/traffic.db` to reset database
- Check file permissions on database directory

## Next Steps

See `DISADVANTAGES_AND_IMPROVEMENTS.md` for areas that still need development (excluding real-time camera integration as requested).

