# 🔐 Secure Login System — JWT Authentication (MEAN Stack)

A full-stack authentication system with **Signup, Login, and a protected Dashboard**, secured using **JSON Web Tokens (JWT)**. Built with Angular 17 on the frontend and Node.js/Express + MongoDB on the backend.

---

## 🚀 Features

- 📝 User **Signup** with MongoDB persistence
- 🔑 User **Login** with JWT token generation on success
- 🛡️ **Route Guard** (`AuthGuard`) protecting the Dashboard from unauthenticated access
- 📡 **HTTP Interceptor** auto-attaching JWT tokens to every outgoing request
- ✅ **Token verification middleware** on the server side for protected API routes
- 🧩 Modular Angular architecture with dedicated components for each page
- 🔄 Shared data service for cross-component state management

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 17, TypeScript, RxJS |
| Backend | Node.js, Express.js |
| Database | MongoDB (Native Driver) |
| Auth | JSON Web Tokens (JWT) |
| Security | HTTP Interceptor, Route Guards, CORS |

---

## 📁 Project Structure

```
Login Page with Tokens/
├── src/                        # Angular 17 Frontend
│   └── app/
│       ├── login/              # Login page component
│       ├── signup/             # Signup page component
│       ├── dashboard/          # Protected dashboard component
│       ├── header/             # Header component
│       ├── footer/             # Footer component
│       ├── sharedata/          # Shared data service
│       ├── auth.guard.ts       # Route Guard (protects dashboard)
│       ├── auth.service.ts     # Auth logic & token storage
│       └── token-interceptor.service.ts  # HTTP Interceptor
└── Server/                     # Node.js + Express Backend
    ├── server.js               # Main server entry point
    ├── routes/
    │   └── api.js              # Auth routes (signup, login, dashboard)
    └── models/
        └── user.js             # MongoDB user model
```

---

## ⚙️ Setup & Run

### Prerequisites
- Node.js (v18+)
- MongoDB (running locally on port 27017)
- Angular CLI (`npm install -g @angular/cli`)

### Backend
```bash
cd Server
npm install
node server.js
# Server runs at http://localhost:6500
```

### Frontend
```bash
npm install
ng serve
# App runs at http://localhost:4200
```

---

## 🔗 API Endpoints

| Method | Endpoint | Auth Required | Description |
|--------|----------|--------------|-------------|
| POST | `/api/Insertsignupdata` | ❌ | Register new user |
| POST | `/api/login` | ❌ | Login & receive JWT token |
| GET | `/api/DashBoard` | ✅ JWT | Fetch protected dashboard data |

---

## 🔒 How JWT Auth Works

```
1. User signs up → data saved in MongoDB
2. User logs in → server validates credentials → generates JWT token
3. Token stored in browser (localStorage)
4. HTTP Interceptor attaches token to every request header
5. Route Guard checks token before allowing Dashboard access
6. Server verifyToken middleware validates token on protected routes
```

---

## 👨‍💻 Author

**Pratiksha Pare**  
GitHub: [@pratikshabpare](https://github.com/pratikshabpare)
