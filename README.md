# Campus Collaboration Platform

A production-ready MERN stack application that enables students to securely share academic resources, collaborate in real time, and communicate through an integrated messaging system.

## 🚀 Features

- 🔐 Secure user authentication using JWT
- 📧 Email verification with NodeMailer
- 📚 Upload, manage, and download academic resources
- 💬 Real-time one-to-one messaging using Socket.IO
- 📂 File upload support with Multer
- ⚡ Redis-backed session caching
- 🔍 Search and filter notes by subject and category
- 👤 User profile management
- 📱 Responsive UI for desktop and mobile

---

## 🛠 Tech Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Authentication & Security
- JWT Authentication
- bcrypt

### Additional Technologies
- Redis
- Socket.IO
- Multer
- NodeMailer

---

## 📂 Project Structure

```
Campus-Collaboration/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── sockets/
│   ├── utils/
│   └── server.js
│
├── .env
├── README.md
└── package.json
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/campus-collaboration-platform.git
```

```bash
cd campus-collaboration-platform
```

### Install dependencies

Backend

```bash
cd server
npm install
```

Frontend

```bash
cd client
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file inside the server directory.

```env
PORT=5000

MONGO_URI=your_mongodb_connection

JWT_SECRET=your_secret_key

REDIS_URL=your_redis_url

EMAIL_USER=your_email

EMAIL_PASSWORD=your_email_password

CLIENT_URL=http://localhost:3000
```

---

## ▶️ Running the Project

Backend

```bash
npm run dev
```

Frontend

```bash
npm start
```

---

## 📌 API Highlights

### Authentication

- Register
- Login
- Email Verification
- JWT Authentication

### Notes

- Upload Notes
- Delete Notes
- Update Notes
- Search Notes
- Download Notes

### Chat

- Real-time Messaging
- Online Users
- Message History

### User

- Profile Management
- View Uploaded Resources

---

## 🔒 Security Features

- Password hashing using bcrypt
- JWT-based authentication
- Protected API routes
- Email verification before account activation
- Input validation
- Secure file uploads

---

## ⚡ Performance Optimizations

- Redis caching for faster session management
- Socket.IO for low-latency messaging
- Optimized MongoDB queries
- Lazy loading on frontend

---

## 📸 Screenshots

_Add screenshots of the application here._

---

## 🎯 Future Improvements

- Group Chats
- Video Calling
- AI-powered Note Recommendations
- Google OAuth Login
- Notification System
- Advanced Search Filters
- Admin Dashboard

---

## 👨‍💻 Author

**Yatul**

- GitHub: https://github.com/jezorb
- LinkedIn: https://linkedin.com/in/yatuljaat0212

---

## 📄 License

This project is licensed under the MIT License.
