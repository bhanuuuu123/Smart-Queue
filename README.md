# Smart Queue Management System

Project: Government Office Smart Queue Management

## Overview
A full-stack application where citizens can book service tokens online, track queue progress, and manage booking history.

Backend:
- Node.js + Express
- MongoDB + Mongoose
- JWT auth
- Booking transaction logic with atomic operations

Frontend:
- React
- Tailwind CSS
- Context API for auth and queue state

## Folder structure
- `client/` — React frontend
- `server/` — Express API and MongoDB models

## Quick Start (Backend)
1. Change into server folder:
   - `cd "d:\\smark queue\\server"`
2. Install dependencies:
   - `npm install`
3. Create `.env` file with:
   ```ini
   MONGODB_URI=mongodb://localhost:27017/smark_queue
   JWT_SECRET=your_secret_here
   CLIENT_URL=http://localhost:5173
   ```
4. Seed sample data:
   - `npm run seed`
5. Run server in dev mode:
   - `npm run dev`
6. Health check:
   - GET `http://localhost:5000/api/health`

## Quick Start (Frontend)
1. Change into frontend folder:
   - `cd "d:\\smark queue\\client"`
2. Ensure `package.json` is present and install dependencies:
   - `npm install`
3. Start app:
   - `npm run dev`
4. Points to describe your API proxy if using Vite or create-react-app:
   - Vite: `vite.config.js` may set proxy to `/api` to backend `http://localhost:5000`

## Notes
- Auth requires registration/login endpoints under `/api/auth`.
- Queue token endpoints under `/api/tokens`.
- Client already uses `Bearer` token flow via `AuthContext`.

## API endpoints (core)
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `PUT /api/auth/update`
- `GET /api/tokens/services`
- `GET /api/tokens/slots/:serviceId/:date`
- `POST /api/tokens/book`
- `GET /api/tokens/my-tokens`
- `PUT /api/tokens/:tokenId/cancel`
- `GET /api/tokens/queue/:serviceId`
