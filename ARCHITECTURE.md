# 🏗️ System Architecture - Enhanced SmartQueue

## System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         SmartQueue System                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────────────┐              ┌──────────────────────┐     │
│  │   Frontend (React)   │              │   Backend (Express)  │     │
│  │   http://localhost   │◄────────────►│  http://localhost    │     │
│  │        :5173         │   REST API   │       :5000          │     │
│  └──────────────────────┘              └──────────────────────┘     │
│         │                                      │                     │
│         │                                      │                     │
│         └──────────────────┬───────────────────┘                     │
│                            │                                         │
│                            ▼                                         │
│                   ┌─────────────────┐                                │
│                   │    MongoDB      │                                │
│                   │  Collections:   │                                │
│                   │  - Users        │                                │
│                   │  - Services     │                                │
│                   │  - Tokens       │                                │
│                   │  - Transactions │                                │
│                   │  - WaitMessages │◄── NEW!                        │
│                   └─────────────────┘                                │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

                              ▼

                    ┌──────────────────┐
                    │   Gmail SMTP     │
                    │  (Email Service) │
                    │      NEW!        │
                    └──────────────────┘
```

---

## Data Flow Diagram

### Registration & Email Flow:
```
User Registration
      │
      ▼
POST /api/auth/register
      │
      ├─► Validate email (unique)
      │
      ├─► Hash password (bcryptjs)
      │
      ├─► Create User document in MongoDB
      │   (with registrationType, createdAt)
      │
      ├─► Generate JWT token
      │
      ├─► Send confirmation email (async)
      │   ├─► Connect to Gmail SMTP
      │   ├─► Render HTML template
      │   ├─► Send to user email
      │   └─► Log success/error
      │
      └─► Return user + token to frontend
           │
           ▼
      Show success message ✨
      Auto-dismiss after 8s
```

### Waiting Message Management Flow:
```
┌─────────────────────────────────────────────────────────────┐
│                    Main Dashboard (All Users)                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Fetch: GET /api/waiting-message (on page load)            │
│         │                                          │         │
│         ▼                                          ▼         │
│  Return current message              Display: ⏳ [Message]  │
│  {                                   - Title                 │
│    _id, title, message,             - Message               │
│    description, color                - Description           │
│  }                                   - Color theme           │
│                                                              │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ ADMIN SECTION (only if role === 'Admin')                ││
│  ├─────────────────────────────────────────────────────────┤│
│  │                                                          ││
│  │  [✎ Edit Button]                                        ││
│  │      │                                                   ││
│  │      ▼                                                   ││
│  │  Form appears:                                          ││
│  │  - Title input                                          ││
│  │  - Message textarea                                     ││
│  │  - Description input                                    ││
│  │  - Color selector dropdown                              ││
│  │                                                          ││
│  │  [💾 Save Changes]                                      ││
│  │      │                                                   ││
│  │      ▼                                                   ││
│  │  PUT /api/admin/waiting-message                         ││
│  │          │                                               ││
│  │          ├─► Verify role === 'Admin'                    ││
│  │          │                                               ││
│  │          ├─► Update/Create WaitingMessage doc           ││
│  │          │   - Set title, message, description          ││
│  │          │   - Set color                                ││
│  │          │   - Set updatedBy (admin user_id)            ││
│  │          │   - Set updatedAt (current date)             ││
│  │          │                                               ││
│  │          └─► Return updated message                     ││
│  │               │                                          ││
│  │               ▼                                          ││
│  │  Update frontend state ✓                                ││
│  │  Show success toast ✓                                   ││
│  │                                                          ││
│  │  All users see update on next refresh ✓                 ││
│  │                                                          ││
│  └─────────────────────────────────────────────────────────┘│
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Hierarchy

```
App
├─ LoginPage
│  ├─ Email/Password form
│  └─ Register/Login toggle
│
└─ Dashboard (Protected)
   ├─ Navbar
   │  ├─ Logo & Title
   │  ├─ User Info
   │  └─ Logout button
   │
   ├─ WaitingMessageDisplay (NEW)
   │  └─ Color-coded message box
   │
   └─ MainContent (Grid Layout)
      ├─ LeftSection (2/3)
      │  ├─ BookingCard
      │  │  ├─ ServiceSelector
      │  │  ├─ DateSelector
      │  │  ├─ SlotSelector
      │  │  └─ ConfirmButton
      │  │
      │  └─ MyTokensCard
      │     └─ TokenList
      │
      └─ RightSection (1/3)
         ├─ StatsCard
         │
         └─ AdminPanel (if isAdmin) (ENHANCED)
            ├─ TokenManagementCard (existing)
            │
            └─ WaitingMessageCard (NEW)
                ├─ Title display
                ├─ Edit button toggle
                ├─ [Form or Preview]
                ├─ Color selector
                └─ Save button
```

---

## API Endpoints Map

```
Authentication Routes:
├─ POST   /api/auth/register        ← Creates user + sends email
├─ POST   /api/auth/login           ← User login
└─ GET    /api/auth/me              ← Get current user

Token Management Routes:
├─ GET    /api/tokens/services       ← List all services
├─ GET    /api/tokens/slots/:id/:date ← Available slots
├─ POST   /api/tokens/book           ← Book a token
├─ GET    /api/tokens/my-tokens      ← User's tokens
└─ PUT    /api/tokens/:id/cancel     ← Cancel token

Admin Routes:
├─ GET    /api/admin/tokens          ← All active tokens
├─ PUT    /api/admin/tokens/:id/advance ← Advance token
├─ GET    /api/admin/waiting-message ← Get current message (admin)
└─ PUT    /api/admin/waiting-message ← Update message (admin)

Public Routes:
└─ GET    /api/waiting-message       ← Get current message (public) ✨ NEW!

Service Management:
└─ POST   /api/tokens/services/create ← Create custom service
```

---

## Database Schema Changes

### Users Collection (Updated)
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  password: String (hashed),
  phone: String,
  role: String, // 'Citizen' or 'Admin'
  registrationType: String, // NEW! 'email' or 'gmail'
  tokenBookings: [ObjectId], // ref: Token
  createdAt: Date // NEW!
}
```

### WaitingMessage Collection (NEW)
```javascript
{
  _id: ObjectId,
  title: String,
  message: String,
  description: String,
  color: String, // 'amber' | 'blue' | 'green' | 'red'
  updatedBy: ObjectId, // ref: User (admin who updated)
  updatedAt: Date,
  __v: Number (version)
}
```

### Other Collections (Unchanged)
- Services
- Tokens
- Transactions

---

## Security Architecture

```
┌────────────────────────────────────────────────────────────┐
│                   Security Layers                          │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  Layer 1: Authentication                                   │
│  ├─► JWT Token validation                                  │
│  ├─► Password hashing (bcryptjs)                           │
│  └─► Token expiration (7 days)                             │
│                                                             │
│  Layer 2: Authorization                                    │
│  ├─► Role-based access (Admin vs Citizen)                  │
│  ├─► Admin-only endpoints protected                        │
│  └─► User can only manage own tokens                       │
│                                                             │
│  Layer 3: Data Protection                                  │
│  ├─► Unique email validation                               │
│  ├─► Input validation on all endpoints                     │
│  ├─► CORS configuration                                    │
│  └─► Environment variables for secrets                     │
│                                                             │
│  Layer 4: Email Security                                   │
│  ├─► App-specific password (Gmail)                         │
│  ├─► SMTP encryption (TLS)                                 │
│  └─► No credentials in code                                │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

---

## Email Send Process

```
User Registers
      │
      ▼
Server receives registration
      │
      ▼
Validate & hash password
      │
      ▼
Save to MongoDB
      │
      ▼
Initialize Nodemailer ──► Connect to Gmail SMTP
      │                       │
      ▼                       ▼
Render HTML template ◄── Load credentials from .env
      │
      ▼
Create email options:
├─► From: EMAIL_USER
├─► To: user.email
├─► Subject: ✨ Welcome to SmartQueue
└─► HTML: Professional template
      │
      ▼
Send via SMTP
      │
      ├─► Success: Log message
      │
      └─► Error: Log error (non-blocking)
      │
      ▼
Return JWT to user
(Email sending happens in background)
```

---

## Authentication Flow

```
┌─────────────────┐
│ User Input      │
│ Email/Password  │
└────────┬────────┘
         │
         ▼
    /api/auth/register OR /api/auth/login
         │
         ▼
    Validate credentials
         │
    ┌────┴────┐
    │          │
    ▼          ▼
 Success    Failure
    │          │
    ▼          ▼
Generate  Return 401
JWT Token Error
    │
    ▼
Set token in
localStorage
    │
    ▼
Add to axios
Authorization
header
    │
    ▼
Protected routes
now accessible
```

---

## Admin Message Update Sequence

```
Admin Views Dashboard
         │
         ▼
GET /api/waiting-message
         │
         ▼
Display current message
with "✎ Edit" button
         │
         ▼
Admin clicks Edit
         │
         ▼
Show editable form
         │
         ▼
Admin edits fields:
├─ Change title
├─ Change message
├─ Change description
└─ Select new color
         │
         ▼
Admin clicks Save
         │
         ▼
PUT /api/admin/waiting-message
         │
    ┌────┴─────────────────────┐
    ▼                          ▼
Verify Admin      Check MongoDB
role === 'Admin'  for existing doc
    │                         │
    ├─ Success ──────────────┘
    │        │
    ▼        ▼
 Update/Create document
 └─ title
 └─ message
 └─ description
 └─ color
 └─ updatedBy (admin._id)
 └─ updatedAt (now)
         │
         ▼
Return updated doc
         │
         ▼
Frontend updates state
         │
         ▼
Show success toast ✓
         │
         ▼
All users see update
on next page load
```

---

## File Structure

```
smark queue/
├── README.md (original)
├── IMPLEMENTATION_GUIDE.md (NEW)
├── CHANGES_SUMMARY.md (NEW)
├── QUICK_START.md (NEW)
├── IMPLEMENTATION_COMPLETE.md (NEW)
│
├── server/
│  ├── server.js (UPDATED)
│  ├── package.json (UPDATED)
│  ├── .env.example (NEW)
│  └── .env (create from example)
│
└── client/
   ├── src/
   │  └── App.jsx (UPDATED)
   └── package.json
```

---

## Development vs Production

### Development Environment:
```
Frontend:   http://localhost:5173 (Vite dev server)
Backend:    http://localhost:5000 (Express with nodemon)
Database:   mongodb://localhost:27017 (local MongoDB)
Email:      Gmail App Password (personal account)
CORS:       Allows localhost:5173
JWT Secret: Default (change immediately)
```

### Production Environment:
```
Frontend:   https://app.yourdomain.com (Build + serve)
Backend:    https://api.yourdomain.com (Docker/PM2)
Database:   MongoDB Atlas or Cloud DB
Email:      Enterprise email service
CORS:       Allows yourdomain.com only
JWT Secret: Strong random value
```

---

**This architecture ensures:**
- ✅ Scalability
- ✅ Security
- ✅ Maintainability
- ✅ Real-time updates
- ✅ Professional email delivery
- ✅ Admin control
- ✅ User experience
