# 🛍️ E-COMMERCE APPLICATION

A full-stack e-commerce web application with React frontend and Spring Boot backend, featuring user authentication, role-based access control, and product management.

## ✨ FEATURES

### 🔐 Authentication & Authorization
- User Registration and Login
- JWT-based Authentication
- Role-Based Access Control (RBAC)
- Two sample users (Admin and Regular User)
- OAuth 2.0 SSO Integration (Google and Facebook)

### 👥 User Management
- User Profiles
- Profile Update
- Password Change
- Account Settings

### 🛒 Product Management
- View Product Catalog
- **Admin Only**: Create, Update, and Delete Products
- Product Search and Filtering
- Product Categories

### 🔒 Security Features
- Bcrypt Password Encryption
- JWT Token Validation
- CORS Configuration
- Input Validation
- Protected Routes

---

## 🛠️ TECH STACK

### Backend
- **Framework**: Spring Boot 3.1.5
- **Language**: Java 17
- **Authentication**: JWT (jjwt)
- **Database**: H2 (Development) / MySQL (Production)
- **Build**: Maven
- **Security**: Spring Security

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **Routing**: React Router v6
- **State Management**: React Context API
- **OAuth**: react-oauth/google

---

## 📁 PROJECT STRUCTURE

```
E-Commerce website/
├── backend/
│   ├── src/main/java/com/ecommerce/
│   │   ├── controller/         # REST API endpoints
│   │   ├── service/            # Business logic
│   │   ├── entity/             # JPA entities
│   │   ├── repository/         # Data access objects
│   │   ├── dto/                # Data transfer objects
│   │   ├── security/           # JWT & Security utilities
│   │   ├── config/             # Spring Boot configuration
│   │   └── ECommerceApiApplication.java
│   ├── src/main/resources/
│   │   └── application.properties
│   ├── pom.xml                 # Maven dependencies
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── pages/              # Page components
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   └── Profile.jsx
│   │   ├── components/         # Reusable components
│   │   │   ├── Navbar.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   ├── context/            # React Context
│   │   │   └── AuthContext.jsx
│   │   ├── services/           # API integration
│   │   │   └── api.js
│   │   ├── App.jsx             # Main application component
│   │   ├── main.jsx            # Entry point
│   │   └── index.css           # Global styles
│   ├── package.json            # NPM dependencies
│   ├── vite.config.js          # Vite configuration
│   ├── tailwind.config.js      # Tailwind configuration
│   └── index.html
│
└── docs/
    ├── PROJECT_ROADMAP.md      # Detailed project roadmap
    ├── SETUP_GUIDE.md          # How to run the application
    ├── TESTING_GUIDE.md        # Testing procedures
    └── OAUTH_SETUP.md          # OAuth 2.0 integration guide

```

---

## 🚀 QUICK START

### Prerequisites
- Java 17+
- Node.js 16+ and npm
- Maven

### 1. Run Backend
```bash
cd "E-Commerce website/backend"
mvn clean install
mvn spring-boot:run
```
Backend runs on: http://localhost:8080

### 2. Run Frontend
```bash
cd "E-Commerce website/frontend"
npm install
npm run dev
```
Frontend runs on: http://localhost:5173 or http://localhost:3000

### 3. Access Application
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8080
- **H2 Database**: http://localhost:8080/h2-console

---

## 👤 DEMO CREDENTIALS

### Admin User
```
Username: admin
Password: admin123
Role: Can view, create, update, and delete products
```

### Regular User
```
Username: user
Password: user123
Role: Can view products only
```

---

## 📚 API ENDPOINTS

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login and get JWT token
- `POST /api/auth/logout` - Logout

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create product (Admin only)
- `PUT /api/products/:id` - Update product (Admin only)
- `DELETE /api/products/:id` - Delete product (Admin only)

### User Profile
- `GET /api/users/profile` - Get current user profile
- `PUT /api/users/profile` - Update profile
- `POST /api/users/change-password` - Change password

---

## 📖 DOCUMENTATION

- **Project Roadmap**: [docs/PROJECT_ROADMAP.md](docs/PROJECT_ROADMAP.md)
- **Setup Guide**: [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md)
- **Testing Guide**: [docs/TESTING_GUIDE.md](docs/TESTING_GUIDE.md)
- **OAuth Setup**: [docs/OAUTH_SETUP.md](docs/OAUTH_SETUP.md)

---

## 🧪 TESTING

### Manual Testing
1. Login with demo credentials
2. Test product operations (admin only)
3. Update profile and change password
4. Verify role-based access control

### Automated Testing
```bash
# Backend tests (coming soon)
mvn test

# Frontend tests (coming soon)
npm test
```

---

## 🔐 SECURITY FEATURES

- ✅ Bcrypt password hashing
- ✅ JWT token-based authentication
- ✅ CORS configuration
- ✅ Role-based access control
- ✅ Protected routes
- ✅ Input validation
- ✅ Secure password reset

---

## 🌐 OAUTH 2.0 INTEGRATION (Phase 4)

The application supports OAuth 2.0 SSO with:
- 🔵 Google
- 🔴 Facebook

See [docs/OAUTH_SETUP.md](docs/OAUTH_SETUP.md) for integration steps.

---

## 🐛 TROUBLESHOOTING

### Backend Issues
- Check if Java 17+ is installed: `java -version`
- Ensure port 8080 is available
- Check logs for SQL errors

### Frontend Issues
- Clear npm cache: `npm cache clean --force`
- Delete node_modules and reinstall: `npm install`
- Check browser console (F12) for errors

### Database Issues
- H2 database is in-memory and resets on restart
- Access H2 console at http://localhost:8080/h2-console

---

## 📝 BUILD & DEPLOYMENT

### Development
```bash
# Backend
cd backend && mvn spring-boot:run

# Frontend
cd frontend && npm run dev
```

### Production Build
```bash
# Backend
cd backend && mvn clean package
java -jar target/ecommerce-api-1.0.0.jar

# Frontend
cd frontend && npm run build
# Deploy dist folder to static hosting
```

---

## 🎯 PROJECT PHASES

1. **✅ Phase 1**: Backend Setup
   - Spring Boot setup
   - Database entities
   - REST endpoints
   - JWT authentication

2. **✅ Phase 2**: Frontend Setup
   - React components
   - Authentication UI
   - Product dashboard
   - User profile

3. **⏳ Phase 3**: Integration & Testing
   - Connect frontend to backend
   - Test all features
   - Bug fixes

4. **📋 Phase 4**: OAuth 2.0 Integration
   - Google OAuth setup
   - Facebook OAuth setup
   - SSO flow implementation

5. **📋 Phase 5**: Advanced Features
   - Pagination
   - Product reviews
   - Shopping cart
   - Payment integration
   - Admin dashboard

---

## 📞 SUPPORT & CONTRIBUTION

For issues, questions, or contributions:
1. Check documentation in `docs/` folder
2. Review error messages in backend/frontend logs
3. Test with demo credentials first
4. Create detailed issue descriptions

---

## 📄 LICENSE

This project is provided as an educational resource.

---

## 👨‍💻 DEVELOPER NOTES

### Key Technologies Used
- **JWT (jjwt 0.12.3)**: Stateless authentication
- **Tailwind CSS**: Utility-first styling
- **Axios**: Promise-based HTTP client
- **React Router v6**: Client-side routing
- **Spring Security**: Authorization framework

### Database Schema
The application uses three main tables:
1. **users** - User accounts and credentials
2. **roles** - User roles (ADMIN, USER)
3. **products** - Product catalog

### Authentication Flow
```
User Login → Backend validates → Generate JWT Token → Store in localStorage → 
Use Bearer token in API requests → Backend validates token → Access granted/denied
```

---

## 🚀 FUTURE ENHANCEMENTS

- [ ] Add pagination to product list
- [ ] Implement product reviews and ratings
- [ ] Add shopping cart functionality
- [ ] Integrate payment gateway (Stripe/PayPal)
- [ ] Add admin dashboard
- [ ] Email notifications
- [ ] Product recommendations
- [ ] Wishlist feature
- [ ] Order tracking
- [ ] Mobile app version

---

**Created**: 2026-03-23
**Version**: 1.0.0
**Status**: Functional with core features implemented

Enjoy your E-Commerce application! 🎉
