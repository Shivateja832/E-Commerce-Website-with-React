# ⚡ QUICK REFERENCE CARD

## 🔧 QUICK COMMANDS

### Backend (Spring Boot)
```bash
# Navigate
cd backend

# Install & build
mvn clean install

# Run application
mvn spring-boot:run

# Run tests
mvn test

# Build JAR
mvn clean package
```

### Frontend (React)
```bash
# Navigate
cd frontend

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## 🌐 ACCESS POINTS

| Component | URL | Purpose |
|-----------|-----|---------|
| Frontend | http://localhost:5173 or 3000 | React app |
| Backend API | http://localhost:8080 | REST endpoints |
| H2 Console | http://localhost:8080/h2-console | Database |
| Swagger (optional) | http://localhost:8080/swagger-ui.html | API docs |

---

## 👤 TEST CREDENTIALS

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | admin123 |
| User | user | user123 |

---

## 📊 KEY FILES TO MODIFY

### Backend Configuration
File: `backend/src/main/resources/application.properties`
- JWT secret: `jwt.secret`
- JWT expiration: `jwt.expiration`
- Database: `spring.datasource.url`
- OAuth: `spring.security.oauth2.client.registration.*`

### Frontend Configuration
File: `frontend/src/services/api.js`
- API base URL: `API_BASE_URL`
- Add axios interceptors here

---

## 🔑 IMPORTANT ENDPOINTS

### Authentication
```
POST /api/auth/login
Body: { "username": "admin", "password": "admin123" }
Response: { "token": "...", "userId": 1, "role": "ADMIN" }
```

### Get Products
```
GET /api/products
Response: [ { "id": 1, "name": "...", "price": 99.99 }, ... ]
```

### Protected Request
```
GET /api/users/profile
Header: Authorization: Bearer {token}
```

---

## 🐛 COMMON ISSUES

| Issue | Solution |
|-------|----------|
| Port 8080 in use | Kill process or use different port |
| Port 5173 in use | Kill process or use different port |
| Login fails | Check user exists in database |
| Can't edit products | Ensure logged in as admin |
| CORS error | Check CORS config in backend |
| Token expired | Clear localStorage and re-login |

---

## 📈 PERFORMANCE TIPS

1. **Frontend**: Use React DevTools to check renders
2. **Backend**: Enable query logging in properties file
3. **Database**: Check query performance in H2 console
4. **Caching**: Implement Redis for production

---

## 🔐 SECURITY CHECKLIST

- [ ] Change JWT secret in production
- [ ] Use HTTPS in production
- [ ] Update CORS allowed-origins for production
- [ ] Remove H2 console in production
- [ ] Set strong database passwords
- [ ] Enable rate limiting

---

## 📱 API RESPONSE FORMATS

### Success Response
```json
{
  "id": 1,
  "username": "admin",
  "email": "admin@example.com",
  "role": "ADMIN"
}
```

### Error Response
```json
{
  "error": "Invalid credentials",
  "timestamp": "2026-03-23T10:30:00",
  "status": 401
}
```

---

## 🧪 TEST SCENARIOS

1. **Registration & Login**
   - Register new user → Login → Check dashboard

2. **Admin Feature**
   - Login as admin → Create product → Edit → Delete

3. **User Feature**
   - Login as user → View products → Can't edit (403 error)

4. **Profile Management**
   - Update profile → Change password → Verify changes

---

## 📚 DOCUMENTATION MAP

```
docs/
├── PROJECT_ROADMAP.md    ← Start here (big picture)
├── SETUP_GUIDE.md        ← How to run (specific steps)
├── TESTING_GUIDE.md      ← How to test (test cases)
├── OAUTH_SETUP.md        ← OAuth integration
└── README.md             ← Overall project info
```

---

## 🎯 DEVELOPMENT WORKFLOW

1. **Read** PROJECT_ROADMAP.md
2. **Follow** SETUP_GUIDE.md
3. **Run** backend and frontend
4. **Test** using TESTING_GUIDE.md
5. **Explore** source code
6. **Modify** as needed
7. **Check** H2 console for data

---

## 💾 DATABASE CHEAT SHEET

```sql
-- View all users
SELECT * FROM USERS;

-- View all products
SELECT * FROM PRODUCTS;

-- View all roles
SELECT * FROM ROLES;

-- Check user login
SELECT * FROM USERS WHERE USERNAME = 'admin';

-- Delete all products
DELETE FROM PRODUCTS;

-- Reset auto-increment
ALTER TABLE PRODUCTS ALTER COLUMN ID RESTART WITH 1;
```

---

## 🚀 NEXT STEPS

1. **Run the application** following SETUP_GUIDE.md
2. **Test features** using demo credentials
3. **Explore code** and understand structure
4. **Add features** (cart, checkout, reviews, etc.)
5. **Deploy** to cloud (AWS, Heroku, Azure)

---

## 🎓 LEARNING RESOURCES

### Backend
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Security](https://spring.io/projects/spring-security)
- [JWT Authentication](https://auth0.com/learn/json-web-tokens)

### Frontend
- [React Documentation](https://react.dev)
- [React Router](https://reactrouter.com/)
- [Axios](https://axios-http.com/)
- [Tailwind CSS](https://tailwindcss.com/)

---

**Last Updated**: 2026-03-23
**Version**: 1.0.0

Print this card for quick reference while developing! 📋
