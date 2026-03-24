# 👋 START HERE!

## 🎉 Welcome to Your E-Commerce Application!

Your complete e-commerce application is ready to use. This file will guide you through everything.

---

## ⚡ QUICK START (5 Minutes)

### Terminal 1: Start Backend
```bash
cd "E-Commerce website\backend"
mvn clean install
mvn spring-boot:run
```
**Wait for**: ✅ "Started ECommerceApiApplication..."

### Terminal 2: Start Frontend
```bash
cd "E-Commerce website\frontend"
npm install
npm run dev
```
**Wait for**: ✅ "Local: http://localhost:5173/"

### Browser: Open Application
```
http://localhost:5173
```

### Login: Try Demo Account
```
Username: admin
Password: admin123
```

---

## 📚 DOCUMENTATION FILES (Read in Order)

### 1. **This File** (👈 You are here!)
   - Quick overview
   - File navigation

### 2. **GETTING_STARTED.md** (← Read next!)
   - Step-by-step visual guide
   - Troubleshooting
   - Feature exploration

### 3. **README.md**
   - Project overview
   - Tech stack
   - Features list

### 4. **docs/SETUP_GUIDE.md**
   - Detailed setup instructions
   - API endpoints
   - Troubleshooting

### 5. **docs/TESTING_GUIDE.md**
   - Complete test cases
   - Test scenarios
   - Verification steps

### 6. **PROJECT_SUMMARY.md**
   - What was built
   - Completed features
   - Next steps

### 7. **QUICK_REFERENCE.md**
   - Commands cheat sheet
   - Important URLs
   - Database queries

### 8. **docs/OAUTH_SETUP.md** (Optional)
   - Google OAuth integration
   - Facebook OAuth integration

---

## 📂 WHAT'S INCLUDED?

```
✅ Backend (Spring Boot)
   - REST APIs
   - JWT Authentication
   - Database Setup
   - User Management
   - Product Management

✅ Frontend (React)
   - Login/Register Pages
   - Product Dashboard
   - User Profile
   - Admin Controls
   - Responsive Design

✅ Documentation (6+ files)
   - Setup guides
   - Testing procedures
   - API reference
   - OAuth guide

✅ Sample Data
   - Admin user (admin/admin123)
   - Regular user (user/user123)
   - 8 sample products
```

---

## 👤 TEST CREDENTIALS

| Role | Username | Password |
|------|----------|----------|
| **Admin** | admin | admin123 |
| **User** | user | user123 |

---

## 🚀 NEXT STEPS

### 👉 Step 1: Open Terminal
```bash
cd "E-Commerce website"
```

### 👉 Step 2: Start Both Servers
```bash
# Terminal 1
cd backend && mvn spring-boot:run

# Terminal 2
cd frontend && npm install && npm run dev
```

### 👉 Step 3: Visit Application
```
http://localhost:5173
```

### 👉 Step 4: Read Next Guide
```
Open: GETTING_STARTED.md
```

---

## 🌐 IMPORTANT URLS

| Service | URL | Purpose |
|---------|-----|---------|
| Frontend | http://localhost:5173 | React App |
| Backend | http://localhost:8080 | API Server |
| Database | http://localhost:8080/h2-console | View Data |

---

## 💡 TIPS

1. **Run Both Servers**: Keep backend and frontend running simultaneously
2. **Use Chrome/Firefox**: Recommended browsers for development
3. **Check Console**: Press F12 and check for any errors
4. **Read Error Messages**: They usually tell you the problem
5. **Keep Terminals Visible**: Shows helpful startup messages

---

## ⚠️ COMMON ISSUES

### "Port 8080 in use"
```
Solution: Stop other Java processes
On Windows: taskkill /PID <number> /F
On Mac/Linux: kill -9 <PID>
```

### "npm ERR! permission denied"
```
Solution: npm cache clean --force
Then: rm -rf node_modules package-lock.json
Then: npm install
```

### "Cannot find module"
```
Solution: npm install
Make sure you're in the frontend directory
```

---

## ✨ FEATURES TO TRY

### Admin (admin/admin123)
- ✅ View products
- ✅ Add new product
- ✅ Edit products
- ✅ Delete products

### User (user/user123)
- ✅ View products
- ✅ Update profile
- ✅ Change password
- ✅ View account settings

### All Users
- ✅ Login & Register
- ✅ View Profile
- ✅ Change Password
- ✅ Logout

---

## 📖 DOCUMENTATION NAVIGATION

| What You Want | File to Read |
|---------------|--------------|
| How to run | GETTING_STARTED.md |
| What was built | README.md |
| Detailed setup | docs/SETUP_GUIDE.md |
| How to test | docs/TESTING_GUIDE.md |
| OAuth setup | docs/OAUTH_SETUP.md |
| Quick commands | QUICK_REFERENCE.md |
| Project scope | PROJECT_SUMMARY.md |

---

## 🎯 YOUR JOURNEY

```
1. Read This File (START_HERE.md) ✅
   ↓
2. Read GETTING_STARTED.md
   ↓
3. Run Backend & Frontend
   ↓
4. Login & Explore
   ↓
5. Follow Testing Guide
   ↓
6. Explore Code
   ↓
7. Customize & Extend
```

---

## 🔐 SECURITY FEATURES

✅ **Encrypted Passwords** (Bcrypt)  
✅ **JWT Authentication** (24-hour tokens)  
✅ **Role-Based Access** (Admin vs User)  
✅ **Protected Routes** (Frontend & Backend)  
✅ **CORS Configured** (Secure cross-origin)  
✅ **Input Validation** (All inputs checked)  

---

## 🎓 WHAT YOU'LL LEARN

### Backend
- Spring Boot REST APIs
- JWT Token Management
- Database Design with JPA
- Role-Based Access Control
- Bcrypt Password Encryption

### Frontend
- React Hooks & Context API
- React Router Navigation
- Axios API Integration
- Tailwind CSS Styling
- Protected Components

### Full-Stack
- Frontend-Backend Communication
- User Authentication Flow
- Session Management
- CORS Configuration

---

## 🚀 READY TO START?

### Execute in Terminal:
```bash
# Navigate to project
cd "E-Commerce website"

# Start backend in Terminal 1
cd backend
mvn clean install
mvn spring-boot:run

# Start frontend in Terminal 2
cd frontend
npm install
npm run dev

# Open in Browser
http://localhost:5173
```

### Then:
1. Login with `admin` / `admin123`
2. Try the features
3. Read GETTING_STARTED.md for details
4. Have fun! 🎉

---

## ❓ QUESTIONS?

### "What if I get stuck?"
→ Check docs/SETUP_GUIDE.md or docs/TESTING_GUIDE.md

### "Where's the source code?"
→ Backend: `backend/src/main/java/com/ecommerce/`  
→ Frontend: `frontend/src/`

### "How do I add features?"
→ See docs/PROJECT_SUMMARY.md → Next Steps

### "Can I customize the UI?"
→ Yes! Edit `frontend/src/pages/` and `frontend/src/components/`

### "How do I add OAuth?"
→ Follow docs/OAUTH_SETUP.md

---

## 📞 SUPPORT

1. **Read the docs** - Most answers are there
2. **Check terminal logs** - Error messages are helpful
3. **Open browser console** (F12) - Frontend errors shown
4. **Check database** - Verify data at http://localhost:8080/h2-console
5. **Try again** - Sometimes restarting helps

---

## 🎉 LET'S GO!

Your e-commerce application is complete and ready to use.

**Next Action:**
```
Open Terminal → cd "E-Commerce website" → Read GETTING_STARTED.md
```

**Then follow the instructions to start your app**

---

**Created:** March 23, 2026  
**Status:** ✅ Ready to Use  
**Version:** 1.0.0

**Have fun building! 🚀**
