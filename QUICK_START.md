# ⚡ Quick Start Guide - SmartQueue with New Features

## 5-Minute Setup

### Step 1: Backend Preparation

```bash
# Navigate to server directory
cd "d:\smark queue\server"

# Install dependencies (includes new nodemailer)
npm install

# Create .env file from template
copy .env.example .env

# Edit .env file with your Gmail credentials
# Open .env and update:
# - EMAIL_USER=your-email@gmail.com
# - EMAIL_PASSWORD=your-16-char-app-password
```

**Get Gmail App Password:**
1. Go to https://myaccount.google.com/apppasswords
2. Select "Mail" and your device/OS
3. Copy the 16-character password
4. Paste into EMAIL_PASSWORD in .env

### Step 2: Start Backend

```bash
npm run dev
```

**You should see:**
```
Mongo connected
✅ Services seeded
✅ Admin user seeded
✅ Waiting message seeded
Server up
```

### Step 3: Frontend Preparation

```bash
# In a new terminal, navigate to client
cd "d:\smark queue\client"

# Install dependencies
npm install

# Start frontend
npm run dev
```

**You should see:**
```
VITE v4.x.x  ready in 1234 ms
➜  Local:   http://localhost:5173/
```

### Step 4: Test the System

1. **Open Browser:** http://localhost:5173

2. **Try Admin Login:**
   - Email: `admin@smartqueue.gov`
   - Password: `admin@123`
   - ✅ Should see admin panel on right side

3. **Test Waiting Message:**
   - Look at top of dashboard
   - See "Service Currently Waiting" box
   - Click "✎ Edit" to customize
   - Change message and save
   - ✅ Message should update instantly

4. **Test Registration:**
   - Click "Register" tab on login page
   - Fill in details with any email
   - Click "Create Account"
   - ✅ Should see success message
   - ✅ Check email for confirmation

---

## 🎨 Admin Features

### Edit Waiting Message

1. Login as admin
2. Scroll down to "⏳ Waiting Message" section
3. Click "✎ Edit" button
4. Update:
   - **Title:** Main heading
   - **Message:** Main text
   - **Description:** Additional info
   - **Theme:** Pick a color
5. Click "💾 Save Changes"
6. ✅ All users will see updated message

### Theme Colors

- **🟡 Amber:** Warning/Caution status
- **🔵 Blue:** Information status
- **🟢 Green:** Success/Good status
- **🔴 Red:** Urgent status

---

## 📧 Email Confirmation

When users register:
- ✅ Confirmation email sent automatically
- ✅ Professional HTML template with styling
- ✅ Shows registration date and waiting status
- ✅ Includes next steps

**Email will say:**
- "Your account has been successfully created"
- "Your request is currently in waiting state"
- "Average processing time: 24-48 hours"

---

## 🔐 First Production Setup

### Change Admin Password

1. Login to app
2. In code or database, update admin password:
   ```bash
   # Option 1: Create new admin in MongoDB
   db.users.insertOne({
     name: "Production Admin",
     email: "admin@yourdomain.gov",
     password: bcrypt.hash("NewSecurePassword123!", 12),
     phone: "1234567890",
     role: "Admin"
   })
   ```

3. Delete or disable default admin

### Update Email Configuration

1. Use production email service instead of Gmail
2. Update in `server.js` email service config
3. Options:
   - SendGrid
   - Mailgun
   - Office 365
   - Custom SMTP

### Security Checklist

- [ ] Changed admin password
- [ ] Updated JWT_SECRET
- [ ] Configured production email
- [ ] Enabled HTTPS
- [ ] Set proper CORS origin
- [ ] Tested email sending
- [ ] Tested admin panel
- [ ] Verified waiting message display

---

## 🆘 Troubleshooting

### Issue: "Cannot find module 'nodemailer'"

**Solution:**
```bash
cd server
npm install nodemailer
```

### Issue: "Email not sending"

**Checklist:**
- [ ] Gmail 2-Step Verification enabled
- [ ] App Password generated (not main password)
- [ ] Email in .env matches your Gmail
- [ ] App password in .env (16 characters)
- [ ] MongoDB running
- [ ] Server logs show no errors

### Issue: "Admin panel not visible"

**Check:**
- Login as admin user (admin@smartqueue.gov)
- Check database: `db.users.findOne({ email: 'admin@smartqueue.gov' })`
- Verify `role: 'Admin'` field exists

### Issue: "Waiting message not showing"

**Check:**
- Refresh browser page
- Check browser console for errors
- MongoDB connection working
- WaitingMessage collection exists in DB

### Issue: "Port 5000 already in use"

**Solution:**
```bash
# Kill process using port 5000
# Windows:
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Or change port in server.js:
# app.listen(5001, ...)
```

---

## 📱 Feature Walkthrough

### For Users:
1. Register with email ✅
2. Receive confirmation email ✅
3. See waiting message ✅
4. Browse services ✅
5. Book tokens ✅
6. Track queue ✅

### For Admin:
1. Login as admin ✅
2. View waiting message ✅
3. Edit message ✅
4. Change theme color ✅
5. Manage tokens ✅
6. See last update info ✅

---

## 🚀 Example Workflow

```
Time 09:00 AM
├─ User opens app
├─ Sees: "⏳ Service Currently Waiting - Average wait: 15-20 min"
├─ Browses services
└─ Books a token

Time 09:30 AM
├─ Admin logs in
├─ Sees: 45 users waiting
├─ Clicks "✎ Edit" on waiting message
├─ Updates: "⏳ High Volume - Wait time: 30 minutes"
├─ Changes theme to "Red - Urgent"
└─ Clicks "Save"

Time 09:31 AM
└─ All users see update instantly ✅

Time 10:00 AM
├─ Queue moving faster
├─ Admin updates: "⏳ Wait time improved: 15 minutes"
├─ Changes theme to "Amber - Caution"
└─ All users see positive update ✅
```

---

## 📞 Getting Help

**Check these files:**
1. `IMPLEMENTATION_GUIDE.md` - Detailed documentation
2. `CHANGES_SUMMARY.md` - What was changed
3. `server/.env.example` - Configuration help
4. Terminal logs - Error messages
5. Browser console - Frontend errors

**Key Log Messages:**
- ✅ "Mongo connected" - Database OK
- ✅ "Services seeded" - Services created
- ✅ "Admin user seeded" - Admin ready
- ✅ "Server up" - Backend ready
- ✅ "Confirmation email sent" - Email working

---

## 📚 Next Steps

1. ✅ Get system running
2. ✅ Test all features
3. ✅ Customize messages
4. ✅ Change default passwords
5. ✅ Deploy to production
6. ✅ Monitor email delivery
7. ✅ Collect user feedback

---

## 💡 Tips & Tricks

**Quick Message Updates:**
- Use emoji in titles for quick visual updates
- Change colors based on service status
- Update description with estimated wait times
- Keep messages concise and clear

**Admin Pro Tips:**
- Collapse waiting message after updating for cleaner view
- Update message during peak hours
- Monitor token queue regularly
- Test email configuration early

**User-Friendly Messages:**
- Good: "⏳ Service Busy - Est. wait: 20 mins"
- Better: "⏳ Service Busy - Est. wait: 20 mins - Thanks for your patience!"
- Best: "⏳ Service Busy - Est. wait: 20 mins - Thanks for your patience! Current position in queue shown below →"

---

**Ready to go! 🎉**

Start with Step 1 above and you'll have everything running in 5 minutes.

Questions? Check the docs or terminal logs.
