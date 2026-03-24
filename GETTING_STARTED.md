# 🚀 GETTING STARTED - VISUAL GUIDE

## 📍 YOU ARE HERE
```
E-Commerce website/
├── README.md ..................... ← You should read this first!
├── PROJECT_SUMMARY.md ............ ← Complete project overview
├── QUICK_REFERENCE.md ............ ← Quick commands
├── GETTING_STARTED.md ............ ← THIS FILE
│
├── backend/ ....................... ← Spring Boot application
├── frontend/ ....................... ← React application
└── docs/
    ├── PROJECT_ROADMAP.md
    ├── SETUP_GUIDE.md ............. ← Follow this step-by-step
    ├── TESTING_GUIDE.md
    └── OAUTH_SETUP.md
```

---

## ⏱️ TIME REQUIRED
- **First Run**: 10-15 minutes
- **Complete Setup**: 30-45 minutes
- **Full Testing**: 1-2 hours

---

## 📋 STEP-BY-STEP GUIDE

### STEP 1️⃣: PREREQUISITES CHECK (5 minutes)

Before starting, verify you have:

```bash
# Check Java
java -version
# Expected: Java version 17 or higher

# Check Node.js
node -v && npm -v
# Expected: Node 16+, npm 8+

# Check Maven (optional, but helpful)
mvn -v
# Expected: Apache Maven 3.6+
```

**✅ All good?** Continue to Step 2

**❌ Missing something?** 
- Install Java: https://www.oracle.com/java/technologies/downloads/
- Install Node.js: https://nodejs.org/
- Install Maven: https://maven.apache.org/

---

### STEP 2️⃣: START BACKEND (5-10 minutes)

#### 2.1: Open Terminal #1
```bash
cd "E-Commerce website\backend"
```

#### 2.2: Build & Run
```bash
# Download dependencies and compile
mvn clean install

# Start the server
mvn spring-boot:run
```

#### 2.3: Wait for Confirmation
```
Look for this message in terminal:
✅ "Started ECommerceApiApplication in X.XXX seconds"
```

**✅ Backend running?** Continue to Step 3

---

### STEP 3️⃣: START FRONTEND (5-10 minutes)

#### 3.1: Open Terminal #2 (Keep Backend Terminal Open!)
```bash
cd "E-Commerce website\frontend"
```

#### 3.2: Install Dependencies
```bash
npm install
```

#### 3.3: Start Development Server
```bash
npm run dev
```

#### 3.4: Wait for Confirmation
```
Look for this message:
✅ "Local: http://localhost:5173/"
```

**✅ Frontend running?** Continue to Step 4

---

### STEP 4️⃣: ACCESS APPLICATION (2 minutes)

#### Open in Browser
```
http://localhost:5173
or
http://localhost:3000
```

You should see the **Login Page** 🎉

---

### STEP 5️⃣: TEST LOGIN (5 minutes)

#### Option A: Admin Login
1. **Username**: `admin`
2. **Password**: `admin123`
3. Click **"Sign in"**
4. You should see the **Product Dashboard**

#### Option B: User Login
1. **Username**: `user`
2. **Password**: `user123`
3. Click **"Sign in"**
4. You should see the **Product Dashboard** (without Edit/Delete buttons)

---

### STEP 6️⃣: EXPLORE FEATURES (10 minutes)

#### ✅ As Admin:
- [ ] View products
- [ ] Click "Add New Product"
- [ ] Fill in product details
- [ ] Click "Save"
- [ ] Click "Edit" on a product
- [ ] Click "Delete" on a product

#### ✅ As Regular User:
- [ ] View products
- [ ] Notice you can't edit or delete
- [ ] Click "Profile"
- [ ] Update profile information
- [ ] Change password

#### ✅ Both:
- [ ] Click "Profile" to view details
- [ ] Click "Logout"
- [ ] Try logging in again

---

## 📊 WHAT YOU SHOULD SEE

### When Backend Starts ✅
```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_|\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 
Started ECommerceApiApplication in 8.234 seconds
2026-03-23 10:15:45.123 INFO  - H2 Database started
2026-03-23 10:15:45.234 INFO  - Data initialization completed
```

### When Frontend Starts ✅
```
VITE v5.0.0  ready in 245 ms

➜  Local:   http://localhost:5173/
➜  press h to show help
```

---

## 🐛 TROUBLESHOOTING

### Backend Won't Start
```
Error: Address already in use: 8080

Solution: Kill the process using port 8080
On Windows: 
  netstat -ano | findstr :8080
  taskkill /PID <PID> /F

Or use different port in application.properties:
  server.port=8081
```

### Frontend Won't Start
```
Error: ENOENT: no such file or directory

Solution:
  npm cache clean --force
  rm -rf node_modules package-lock.json
  npm install
  npm run dev
```

### Can't Connect Backend & Frontend
```
Error: CORS error or 404 Not Found

Check:
  ✅ Backend is running on port 8080
  ✅ Frontend is running on port 5173
  ✅ API URL in src/services/api.js points to 8080
```

### Login Fails
```
Error: Invalid credentials

Verify:
  ✅ Using correct username: admin or user
  ✅ Using correct password: admin123 or user123
  ✅ Backend is running
  ✅ Check H2 database for users
```

---

## 🔍 HOW TO VERIFY EVERYTHING WORKS

### Check Backend Status
- Go to: http://localhost:8080
- You should see "Whitelabel Error Page" (that's OK!)
- Go to: http://localhost:8080/h2-console
- You should see the H2 database interface

### Check Database
```
URL: http://localhost:8080/h2-console
User: sa
Password: (leave blank)

Run: SELECT * FROM USERS;
You should see admin and user rows
```

### Check API Connection
```
In browser console (F12):
Go to Network tab → Click any request → Check if 
Authorization header is present with Bearer token
```

---

## 📚 DOCUMENTATION ROADMAP

After you get the app running:

1. **Read Next**: PROJECT_SUMMARY.md
   - Understand what was built

2. **Then Read**: docs/TESTING_GUIDE.md
   - Complete test cases
   - Verify all features

3. **Explore**: Backend & Frontend Code
   - Understand architecture
   - Learn patterns used

4. **Optional**: docs/OAUTH_SETUP.md
   - Add Google/Facebook login

---

## ✨ QUICK WINS (What to Try First)

### 1. Admin Creates Product (2 minutes)
```
1. Login as admin
2. Click "Add New Product"
3. Fill: Name, Price, Category
4. Click "Save"
5. See product in list!
```

### 2. Admin Edits Product (2 minutes)
```
1. Login as admin
2. Click "Edit" on any product
3. Change the price
4. Click "Save"
5. See updated price!
```

### 3. User Can't Edit (1 minute)
```
1. Logout
2. Login as user
3. Notice "Edit" and "Delete" buttons are hidden
4. Only "View" mode available
5. RBAC works! ✅
```

### 4. Update Your Profile (2 minutes)
```
1. Login as any user
2. Click "Profile"
3. Click "Edit Profile"
4. Change your name
5. Click "Save"
6. See changes! ✅
```

### 5. Change Password (2 minutes)
```
1. Still on Profile page
2. Scroll to "Change Password"
3. Enter current password
4. Enter new password (twice)
5. Click "Change Password"
6. Success message appears ✅
```

---

## 🎯 SUCCESS CHECKLIST

After following this guide, you should be able to:

- [ ] **Backend started** - Terminal shows "Started ECommerceApiApplication"
- [ ] **Frontend started** - Terminal shows "Local: http://localhost:5173"
- [ ] **Accessed app** - Browser shows login page
- [ ] **Admin login** - Logged in as admin successfully
- [ ] **Product list** - Can see list of products
- [ ] **Admin functions** - Can add/edit/delete products
- [ ] **User login** - Logged in as user successfully
- [ ] **RBAC works** - User can't see edit/delete buttons
- [ ] **Profile works** - Can view and update profile
- [ ] **Password change** - Can change password successfully

**All checked?** 🎉 **CONGRATULATIONS! Your app is working!**

---

## 🚀 WHAT'S NEXT?

### Immediate
- [ ] Complete TESTING_GUIDE.md
- [ ] Test all features thoroughly
- [ ] Explore the code structure

### Next Week
- [ ] Customize styling
- [ ] Add more sample products
- [ ] Explore database

### Future
- [ ] Add OAuth 2.0 (see OAUTH_SETUP.md)
- [ ] Deploy to cloud
- [ ] Add shopping cart
- [ ] Add checkout
- [ ] Add reviews

---

## 💡 HELPFUL TIPS

1. **Keep terminals open and visible**
   - You need both backend and frontend running

2. **Use F12 in browser**
   - Network tab to debug API calls
   - Console tab for JavaScript errors

3. **Check backend logs**
   - All API calls are logged in terminal

4. **Check H2 database**
   - Verify data is being saved correctly

5. **Read error messages**
   - They usually tell you exactly what's wrong

---

## 📞 STILL STUCK?

### Common Issues
| Issue | Solution | Docs |
|-------|----------|------|
| Port in use | Kill process or use different port | QUICK_REFERENCE |
| Login fails | Check user exists in DB | TESTING_GUIDE |
| CORS error | Backend not running or wrong URL | SETUP_GUIDE |
| Token issues | Clear localStorage, login again | QUICK_REFERENCE |

---

## ⏭️ AFTER YOU'RE DONE

1. **Share your process**: What worked, what was confusing?
2. **Try modifications**: Change colors, add products, customize
3. **Learn the code**: Understand each component
4. **Deploy it**: Get it on the internet
5. **Keep building**: Add features, improve it

---

**Ready to start?** 

Go to your terminal and run:
```bash
cd backend && mvn spring-boot:run
```

in one terminal, and:
```bash
cd frontend && npm install && npm run dev
```

in another. Then visit http://localhost:5173 and enjoy! 🎉

---

**Happy Building! 🚀**

Created: March 23, 2026
