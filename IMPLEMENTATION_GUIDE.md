# SmartQueue - Enhanced Features Implementation Guide

## 🎉 What's New?

### 1. **Token-Based Waiting Response System**
The system now displays a customizable waiting message to all users. This message is configurable by the admin panel.

**Features:**
- Prominent display at the top of the user dashboard
- Color-coded status (Amber/Blue/Green/Red)
- Custom title, message, and description
- Real-time updates without page reload

### 2. **Admin Login & Management Panel**
Admins now have access to an enhanced admin panel to manage waiting messages.

**Default Admin Credentials (⚠️ Change in Production):**
- Email: `admin@smartqueue.gov`
- Password: `admin@123`

**Admin Features:**
- ✏️ **Edit Waiting Message**: Customize the waiting message displayed to all users
- 🎨 **Theme Color**: Choose between Amber, Blue, Green, or Red based on service status
- 🔐 **Token Management**: Continue managing the queue with advance/complete features
- 💾 **Auto-save**: All changes are persisted to the database

### 3. **Email Confirmation on Registration**
When users register, they automatically receive a confirmation email.

**Email Features:**
- ✨ Professional HTML email template
- 📋 Confirmation of successful registration
- ⏳ Status indicator showing "WAITING" state
- 📧 Next steps and account information
- 🔔 Encouragement to start booking services

### 4. **Enhanced UI & UX**
- 🎨 Modern gradient backgrounds and animations
- 📱 Improved responsive design
- ✨ Better visual hierarchy with cards and sections
- 🌈 Color-coded status indicators
- ⚡ Smooth transitions and hover effects
- 🎯 Clearer call-to-action buttons

---

## 🚀 Setup & Installation

### Backend Setup

1. **Navigate to server directory:**
   ```bash
   cd "d:\smark queue\server"
   ```

2. **Install dependencies (including new nodemailer):**
   ```bash
   npm install
   ```

3. **Create `.env` file from template:**
   - Copy `.env.example` to `.env`
   - Update the following fields:
     ```
     MONGODB_URI=mongodb://localhost:27017/smark_queue
     JWT_SECRET=your_secret_key
     EMAIL_USER=your-email@gmail.com
     EMAIL_PASSWORD=your-app-password
     ```

4. **Setup Gmail App Password (for sending emails):**
   - Go to https://myaccount.google.com/apppasswords
   - Select Mail and Windows Computer (or your device)
   - Google will display a 16-character app password
   - Use this password in `EMAIL_PASSWORD` in `.env`

5. **Run the server:**
   ```bash
   npm run dev
   ```
   - Server runs on http://localhost:5000
   - MongoDB connection will be established
   - Services will be seeded automatically
   - Admin user will be created automatically

### Frontend Setup

1. **Navigate to client directory:**
   ```bash
   cd "d:\smark queue\client"
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm run dev
   ```
   - Client runs on http://localhost:5173

---

## 📋 How to Use the New Features

### For Regular Users:

1. **View Waiting Message:**
   - The waiting message is displayed at the top of your dashboard
   - It shows current service status and estimated wait time
   - Message is refreshed when you log in

2. **Register & Get Confirmation:**
   - Register with your email
   - Check your email inbox for confirmation
   - Email confirms registration success and waiting status
   - Start booking services immediately

3. **Book & Track:**
   - Browse available government services
   - Select dates and time slots
   - Book tokens and track queue position

### For Admin Users:

1. **Login as Admin:**
   - Email: `admin@smartqueue.gov`
   - Password: `admin@123` (change immediately in production)

2. **Access Admin Panel:**
   - Located in the right sidebar below stats
   - Two main sections: Token Management and Waiting Message

3. **Manage Waiting Message:**
   - Click "✎ Edit" button in the Waiting Message section
   - Update:
     - **Title**: Main status headline
     - **Message**: Main instruction/notification
     - **Description**: Additional details (e.g., estimated wait time)
     - **Color Theme**: Select Amber/Blue/Green/Red
   - Click "💾 Save Changes"
   - Message updates in real-time for all users

4. **Manage Tokens:**
   - View all waiting and in-progress tokens
   - Click "Advance →" to move token to next status
   - Status flow: Waiting → In Progress → Completed

---

## 🔧 API Endpoints

### Waiting Message Endpoints

**Get Waiting Message (Public):**
```
GET /api/waiting-message
```
Response:
```json
{
  "message": {
    "_id": "...",
    "title": "Service Currently Waiting",
    "message": "Your service request is in waiting state...",
    "description": "Average wait time is 15-20 minutes.",
    "color": "amber"
  }
}
```

**Update Waiting Message (Admin Only):**
```
PUT /api/admin/waiting-message
Authorization: Bearer {token}
```
Body:
```json
{
  "title": "New Title",
  "message": "New message",
  "description": "New description",
  "color": "blue"
}
```

### Authentication Endpoints

**Register (Enhanced):**
```
POST /api/auth/register
```
- Now sends confirmation email automatically
- Response includes registration success message

---

## 📧 Email Configuration

### Gmail Setup (Recommended):

1. Enable 2-Step Verification:
   - Visit https://myaccount.google.com/security
   - Enable 2-Step Verification

2. Generate App Password:
   - Go to https://myaccount.google.com/apppasswords
   - Select "Mail" and your device/OS
   - Google generates a 16-character password
   - Copy this password to `EMAIL_PASSWORD` in `.env`

### Alternative Email Providers:

You can modify the email transporter in `server.js` to use:
- SendGrid
- Mailgun
- Office 365
- Custom SMTP server

---

## 🔒 Security Recommendations

1. **Change Default Admin Password:**
   - After first login, create a new admin account
   - Delete the default admin@smartqueue.gov account

2. **Environment Variables:**
   - Never commit `.env` to version control
   - Use `.env` in `.gitignore`
   - For production, use environment variable management

3. **Email Security:**
   - Use Gmail App Passwords (not main password)
   - For production, use enterprise email service
   - Consider adding email verification links

4. **JWT Secret:**
   - Generate a strong random string
   - Change from default "supersecret"
   - Use same secret across all instances

---

## 📊 Database Models

### New Model: WaitingMessage
```javascript
{
  title: String,
  message: String,
  description: String,
  color: String ('amber'|'blue'|'green'|'red'),
  updatedBy: ObjectId (ref: User),
  updatedAt: Date
}
```

### Updated Model: User
```javascript
{
  // ... existing fields
  registrationType: String, // 'email' or 'gmail'
  createdAt: Date
}
```

---

## 🐛 Troubleshooting

### Email Not Sending:

1. **Check Gmail App Password:**
   - Verify 2-Step Verification is enabled
   - Regenerate app password if needed
   - Ensure correct password in `.env`

2. **Check Email Configuration:**
   - Verify `EMAIL_USER` and `EMAIL_PASSWORD` in `.env`
   - Check MongoDB connection logs

3. **Enable Less Secure Apps (Old Method):**
   - Visit https://myaccount.google.com/lesssecureapps
   - Enable "Allow less secure app access"
   - (Not recommended - use App Passwords instead)

### Admin Panel Not Showing:

1. Verify you're logged in as admin
2. Check user role in MongoDB:
   ```javascript
   db.users.findOne({ email: 'admin@smartqueue.gov' })
   // Should show: role: 'Admin'
   ```

### Waiting Message Not Updating:

1. Verify MongoDB connection
2. Check browser console for API errors
3. Refresh page to reload waiting message

---

## 📈 Features to Consider Adding

- Email templates customization
- Message scheduling (e.g., different messages at different times)
- Multi-language support
- SMS notifications
- Advanced analytics dashboard
- Draft messages before publishing
- Message history/audit log

---

## 🎯 Production Checklist

- [ ] Change admin password
- [ ] Update JWT_SECRET to strong random value
- [ ] Setup production email service
- [ ] Configure CORS properly for production domain
- [ ] Enable HTTPS
- [ ] Setup database backups
- [ ] Configure rate limiting
- [ ] Setup monitoring and alerts
- [ ] Review and test email templates
- [ ] Test admin panel with multiple admins

---

## 📞 Support

For issues or questions, check:
1. Terminal logs for error messages
2. Browser console for frontend errors
3. MongoDB logs for database issues
4. Email service configuration

---

**Version:** 1.0.0  
**Last Updated:** April 2026  
**Status:** Ready for Production
