# 💬 ChatHub - MERN Real-Time Chat Application

A full-stack real-time chat application built with the **MERN stack** (MongoDB, Express, React, Node.js) and **Socket.io**.

---

## ✨ Features

- 🔐 **Authentication** — Register/Login with JWT tokens
- 💬 **Real-time messaging** with Socket.io
- 🏠 **Chat Rooms** — Create and join multiple rooms
- 📜 **Chat History** — Messages stored in MongoDB and loaded on join
- 👥 **Online Presence** — See who's online in each room
- ⌨️ **Typing Indicators** — Live "user is typing..." indicators
- 🔔 **System Messages** — Join/leave notifications
- 📱 **Responsive UI** — Works on desktop and mobile

---

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, React Router v6, Socket.io Client |
| Backend | Node.js, Express.js, Socket.io |
| Database | MongoDB with Mongoose |
| Auth | JWT (JSON Web Tokens) + bcryptjs |
| Styling | Custom CSS with CSS Variables |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v16+ — [Download](https://nodejs.org/)
- **MongoDB** — [Local install](https://www.mongodb.com/docs/manual/installation/) or [MongoDB Atlas (free cloud)](https://www.mongodb.com/atlas)

---

### 1. Clone / Extract the Project

```bash
cd chat-app
```

### 2. Set Up Environment Variables

**Server:**
```bash
cd server
cp .env.example .env
```

Edit `server/.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/chatapp
JWT_SECRET=your_super_secret_key_here
CLIENT_URL=http://localhost:3000
```

**Client:**
```bash
cd ../client
cp .env.example .env
```

Edit `client/.env`:
```env
REACT_APP_SERVER_URL=http://localhost:5000
```

### 3. Install Dependencies

```bash
# From root folder
npm run install-all
```

Or manually:
```bash
# Root
npm install

# Server
cd server && npm install

# Client
cd ../client && npm install
```

### 4. Start the Application

**Development (both server + client):**
```bash
# From root folder
npm run dev
```

Or separately:

```bash
# Terminal 1 - Server
cd server && npm run dev

# Terminal 2 - Client
cd client && npm start
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

---

## 📁 Project Structure

```
chat-app/
├── server/                     # Backend (Node.js + Express)
│   ├── index.js                # Entry point
│   ├── models/
│   │   ├── User.js             # User schema
│   │   ├── Room.js             # Room schema
│   │   └── Message.js          # Message schema
│   ├── routes/
│   │   ├── auth.js             # Auth endpoints
│   │   ├── rooms.js            # Room endpoints
│   │   └── messages.js         # Message endpoints
│   ├── middleware/
│   │   └── auth.js             # JWT middleware
│   ├── socket/
│   │   └── socketHandler.js    # Socket.io events
│   └── .env.example
│
├── client/                     # Frontend (React)
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── App.js              # Routes & providers
│       ├── index.js            # Entry point
│       ├── index.css           # Global styles
│       ├── context/
│       │   ├── AuthContext.js  # Auth state
│       │   └── SocketContext.js# Socket connection
│       └── pages/
│           ├── LoginPage.js
│           ├── RegisterPage.js
│           └── ChatPage.js     # Main chat UI
│
└── package.json                # Root scripts
```

---

## 🌐 Deployment

### MongoDB Atlas (Free Cloud DB)
1. Create account at [mongodb.com/atlas](https://mongodb.com/atlas)
2. Create a free cluster
3. Get connection string and update `MONGODB_URI` in server `.env`

### Render.com (Free Hosting)
1. Push code to GitHub
2. Create a **Web Service** for the server
3. Create a **Static Site** for `client/build`
4. Set environment variables in Render dashboard

### Vercel + Railway
- Deploy client to Vercel
- Deploy server to Railway
- Update `REACT_APP_SERVER_URL` and `CLIENT_URL` accordingly

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/me` | Get current user |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/rooms` | Get all rooms |
| POST | `/api/rooms` | Create room |
| POST | `/api/rooms/:id/join` | Join room |
| POST | `/api/rooms/:id/leave` | Leave room |
| GET | `/api/messages/room/:id` | Get room messages |

## 🔌 Socket Events

| Event | Direction | Description |
|-------|-----------|-------------|
| `room:join` | Client → Server | Join a chat room |
| `room:leave` | Client → Server | Leave a chat room |
| `message:send` | Client → Server | Send a message |
| `message:new` | Server → Client | New message received |
| `typing:start` | Client → Server | User started typing |
| `typing:stop` | Client → Server | User stopped typing |
| `user:online` | Server → Client | User came online |
| `user:offline` | Server → Client | User went offline |

---

## 📄 License

MIT — Free for personal and commercial use.
