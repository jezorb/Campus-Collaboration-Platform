
# Campus Collaboration Platform

A production-ready MERN stack platform that enables students to securely share academic resources, communicate in real time, and collaborate efficiently within their campus community.

Built with scalability, security, and performance in mind, the platform integrates real-time messaging, secure authentication, email verification, intelligent caching, and efficient file management.

---

## 🚀 Features

### 📚 Academic Resource Sharing
- Upload and manage academic notes
- Download shared resources
- Categorize notes by subject and semester
- Search and filter uploaded content

### 💬 Real-Time Communication
- One-to-one real-time messaging
- Instant message delivery using Socket.IO
- Online user tracking

### 🔐 Secure Authentication
- JWT-based Authentication
- Password hashing using bcrypt
- Protected API routes
- Persistent login sessions

### 📧 Email Verification
- User registration verification
- Automated email notifications
- Note update notifications via NodeMailer

### ⚡ Performance Optimization
- Redis-backed session caching
- Optimized MongoDB queries
- Low-latency communication using WebSockets

### 📂 File Management
- Secure file uploads with Multer
- Organized storage for academic resources
- File validation before upload

---

# 🏗 Architecture

```
                 React Frontend
                        │
                        │ REST APIs
                        ▼
              Express + Node.js Backend
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
    MongoDB          Redis         Socket.IO
(Database)      (Caching)     (Real-time Chat)
```

---

# 🛠 Tech Stack

## Frontend
- React.js
- JavaScript
- HTML5
- CSS3

## Backend
- Node.js
- Express.js

## Database
- MongoDB

## Authentication
- JWT
- bcrypt

## Real-Time Communication
- Socket.IO

## Caching
- Redis

## File Upload
- Multer

## Email Services
- NodeMailer

---

# 🌿 Repository Structure

This repository is maintained using **two separate branches**.

## `frontend`

Contains the complete React application.

### Includes

- User Authentication
- Dashboard
- Resource Upload Interface
- Chat Interface
- User Profile
- Responsive UI

---

## `backend`

Contains the Express.js server.

### Includes

- Authentication APIs
- Notes APIs
- Chat APIs
- Redis Integration
- MongoDB Models
- Socket.IO Server
- Email Verification
- File Upload APIs

---

# 📦 REST API Highlights

### Authentication

- Register
- Login
- Verify Email
- Logout

### Notes

- Upload Notes
- Update Notes
- Delete Notes
- Search Notes
- Download Notes

### Users

- User Profile
- Update Profile

### Chat

- Send Message
- Receive Messages
- Online Users

---

# 🔒 Security Features

- JWT Authentication
- Password Hashing (bcrypt)
- Protected Routes
- Input Validation
- Secure File Uploads
- Email Verification
- Environment Variables

---

# ⚡ Performance Optimizations

- Redis Session Caching
- Optimized MongoDB Queries
- Socket.IO WebSocket Communication
- Lazy Loading Components

---

# 📁 Branches

| Branch | Description |
|---------|-------------|
| `frontend` | React.js client application |
| `backend` | Express.js + MongoDB backend server |

---

# 🚀 Getting Started

## Clone the repository

```bash
git clone https://github.com/jezorb/Campus-Collaboration-Platform.git
```

---

## Frontend Setup

```bash
git checkout frontend

npm install

npm start
```

Runs on

```
http://localhost:3000
```

---

## Backend Setup

```bash
git checkout backend

npm install

npm run dev
```

Runs on

```
http://localhost:5000
```

---

# 🔑 Environment Variables

Create a `.env` file in the backend directory.

```env
PORT=5000

MONGO_URI=your_mongodb_uri

JWT_SECRET=your_jwt_secret

REDIS_URL=your_redis_connection

EMAIL_USER=your_email

EMAIL_PASS=your_email_password

CLIENT_URL=http://localhost:3000
```

---

# 📈 Project Highlights

- 🚀 Production-ready MERN architecture
- 👨‍🎓 Designed for secure campus-wide collaboration
- 💬 Real-time messaging powered by Socket.IO
- 📚 Academic resource sharing platform
- 🔐 JWT-secured authentication system
- ⚡ Redis-backed session caching
- 📧 Automated email verification & notifications
- 📂 Scalable file upload system using Multer
- 🛠 15+ RESTful APIs

---

# 🎯 Future Improvements

- Group Chats
- AI-powered Note Recommendation
- Google OAuth Login
- Push Notifications
- Admin Dashboard
- Advanced Search Filters
- Note Rating & Comments
- Mobile Application

---

# 👨‍💻 Author

**Yatul**

- GitHub: https://github.com/jezorb
- LinkedIn: https://linkedin.com/in/yatuljaat0212

---

## ⭐ If you found this project useful, consider giving it a star!
