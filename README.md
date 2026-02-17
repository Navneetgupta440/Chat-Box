# 🗨️ Chatter Box

A modern, real-time chat application built with **React + Vite** on the frontend and **Node.js + Socket.IO** on the backend. Features a dark, premium UI with warm ember tones.

> **Developed by [Navneet Gupta](https://github.com/Navneetgupta440)** — Full-Stack Developer (MERN) | Java Developer | Data Analytics Enthusiast

---

## 🚀 Features

| Feature | Description |
|---|---|
| 🔐 **JWT Authentication** | Secure register/login with hashed passwords |
| 💬 **Real-time Messaging** | Instant delivery via Socket.IO |
| 🟢 **Online/Offline Status** | Live presence indicators |
| ✍️ **Typing Indicators** | See when someone is composing |
| ✅ **Message Delivery Status** | Pending → Delivered → Read ticks |
| 📜 **Message History** | Paginated message loading |
| 🗑️ **Delete Messages** | Remove your own messages |
| 🔔 **Unread Counts** | Badge counters per conversation |
| 📱 **Responsive Design** | Mobile-first, works on all screen sizes |
| 🎨 **Premium Dark UI** | Ink & ember color palette with smooth animations |

---

## 📁 Project Structure

```
chatter-box/
├── frontend/               ← React + Vite app
│   ├── src/
│   │   ├── components/
│   │   │   ├── Avatar.jsx          ← User avatar with online indicator
│   │   │   ├── ChatWindow.jsx      ← Main chat interface
│   │   │   ├── MessageBubble.jsx   ← Individual message with status
│   │   │   ├── MessageInput.jsx    ← Input bar with typing detection
│   │   │   ├── ProtectedRoute.jsx  ← Auth guard
│   │   │   ├── Sidebar.jsx         ← User list sidebar
│   │   │   └── TypingIndicator.jsx ← Animated typing dots
│   │   ├── context/
│   │   │   ├── AuthContext.jsx     ← Authentication state
│   │   │   └── SocketContext.jsx   ← Socket.IO connection
│   │   ├── hooks/
│   │   │   └── useChat.js          ← Chat logic hook
│   │   ├── pages/
│   │   │   ├── Chat.jsx            ← Main chat page
│   │   │   ├── Login.jsx           ← Login page
│   │   │   └── Register.jsx        ← Register page
│   │   └── utils/
│   │       └── api.js              ← Axios instance with interceptors
│   ├── index.html
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── backend/                ← Node.js + Express server
│   ├── controllers/
│   │   ├── authController.js       ← Register, login, profile
│   │   ├── messageController.js    ← CRUD for messages
│   │   └── userController.js       ← User queries
│   ├── middleware/
│   │   └── auth.js                 ← JWT verification (HTTP + Socket)
│   ├── models/
│   │   ├── Message.js              ← Message schema
│   │   └── User.js                 ← User schema with bcrypt
│   ├── routes/
│   │   ├── auth.js
│   │   ├── messages.js
│   │   └── users.js
│   ├── utils/
│   │   └── socketHandler.js        ← Socket.IO event handlers
│   └── server.js                   ← Express + Socket.IO entry point
│
├── package.json            ← Root scripts (concurrently)
└── README.md
```

---

## 🛠️ Getting Started

### Prerequisites

- **Node.js** v14 or higher
- **MongoDB** installed and running locally (or MongoDB Atlas URI)
- **npm** or **yarn**

---

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/Navneetgupta440/Chatter-Box.git
cd chatter-box
```

**2. Install all dependencies**
```bash
npm run install:all
```

Or manually:
```bash
# Root
npm install

# Frontend
cd frontend && npm install

# Backend
cd ../backend && npm install
```

**3. Configure environment variables**

Backend `.env` (already created, edit as needed):
```env
PORT=3000
MONGO_URI=mongodb://localhost:27017/chatterbox
JWT_SECRET=your_super_secret_key_change_in_production
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

Frontend `.env`:
```env
VITE_API_URL=http://localhost:3000/api
VITE_SOCKET_URL=http://localhost:3000
```

---

### Running the Application

**Option 1: Run both simultaneously (from root)**
```bash
npm run dev
```

**Option 2: Run separately**

Terminal 1 (Backend):
```bash
cd backend
npm run dev       # with hot reload (nodemon)
# or
npm start         # without hot reload
```

Terminal 2 (Frontend):
```bash
cd frontend
npm run dev
```

**Access the app:**
- 🌐 Frontend: `http://localhost:5173`
- 🔌 Backend API: `http://localhost:3000/api`
- 💓 Health check: `http://localhost:3000/api/health`

---

## 🔌 API Reference

### Auth Endpoints
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login and get JWT |
| GET | `/api/auth/me` | Get current user (auth required) |
| PUT | `/api/auth/profile` | Update profile (auth required) |

### User Endpoints
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users` | Get all users (with optional `?search=`) |
| GET | `/api/users/:id` | Get user by ID |
| GET | `/api/users/contacts` | Get conversation contacts |

### Message Endpoints
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/messages/:userId` | Get messages with a user |
| POST | `/api/messages` | Send a message (REST fallback) |
| DELETE | `/api/messages/:messageId` | Delete own message |
| GET | `/api/messages/unread` | Get unread counts per user |

### Socket.IO Events

**Client → Server:**
| Event | Payload | Description |
|---|---|---|
| `message:send` | `{ receiverId, content, tempId }` | Send a message |
| `typing:start` | `{ receiverId }` | Start typing |
| `typing:stop` | `{ receiverId }` | Stop typing |
| `message:read` | `{ senderId, messageIds }` | Mark as read |
| `message:delete` | `{ messageId, receiverId }` | Delete a message |

**Server → Client:**
| Event | Payload | Description |
|---|---|---|
| `message:received` | Message object | Incoming message |
| `message:sent` | Message object | Confirmation of sent message |
| `message:delivered` | `{ messageId, deliveredAt }` | Delivery receipt |
| `message:read` | `{ messageIds, readAt }` | Read receipt |
| `message:deleted` | `{ messageId }` | Message was deleted |
| `typing:start` | `{ userId, username }` | User started typing |
| `typing:stop` | `{ userId }` | User stopped typing |
| `user:online` | `{ userId, isOnline }` | Presence change |
| `users:online` | `[userId, ...]` | List of online users |

---

## 🎨 Design System

The UI uses a custom ink/ember design palette:
- **Ink** — Dark warm-brown scale (backgrounds, borders)
- **Ember** — Warm orange accent (CTAs, sent messages, brand)
- **Sage** — Muted green (online status, success states)
- **Fonts**: Syne (display), DM Sans (body), JetBrains Mono (code)

---

## 👨‍💻 About the Developer

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/Navneetgupta440">
        <img src="https://avatars.githubusercontent.com/u/175081496?v=4" width="100" style="border-radius:50%" alt="Navneet Gupta"/>
        <br/>
        <b>Navneet Gupta</b>
      </a>
    </td>
    <td>
      <p>👋 Hi, I'm Navneet Gupta!</p>
      <p>🎓 Computer Science & Engineering undergraduate</p>
      <p>💻 Full-Stack Developer (MERN) | Java Developer</p>
      <p>📊 Data Analytics Enthusiast</p>
      <p>📚 Strong foundation in Data Structures & Algorithms</p>
      <p>🌱 Currently improving skills in backend development, Java frameworks, and UI/UX-based system design fundamentals.</p>
      <p>📍 Greater Delhi Area &nbsp;|&nbsp; 🏫 Accurate College</p>
    </td>
  </tr>
</table>

### 🌐 Connect with Me

[![GitHub](https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Navneetgupta440)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/navneet-gupta-4a1644297/)
[![X / Twitter](https://img.shields.io/badge/X-black?style=for-the-badge&logo=X&logoColor=white)](https://x.com/@RNGupta440)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:indiagupta33@gmail.com)
[![Netlify](https://img.shields.io/badge/Netlify-000000?style=for-the-badge&logo=netlify&logoColor=#00C7B7)](https://app.netlify.com/teams/navneetgupta440/projects)

### 💻 Tech Stack

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat&logo=javascript&logoColor=%23F7DF1E)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=flat&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=flat&logo=css3&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=flat&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=flat&logo=express&logoColor=%2361DAFB)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=flat&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=flat&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=flat&logo=git&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=flat&logo=firebase)
![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=flat&logo=netlify&logoColor=#00C7B7)
![Render](https://img.shields.io/badge/Render-%46E3B7.svg?style=flat&logo=render&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=flat&logo=google-cloud&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=flat&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/power_bi-F2C811?style=flat&logo=powerbi&logoColor=black)

### 📊 GitHub Stats

![Navneet's GitHub Stats](https://github-readme-stats.vercel.app/api?username=Navneetgupta440&theme=dark&hide_border=false&include_all_commits=true&count_private=true)
![GitHub Streak](https://nirzak-streak-stats.vercel.app/?user=Navneetgupta440&theme=dark&hide_border=false)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Navneetgupta440&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

---

## 🤝 Contributing

1. Fork this repository
2. Create your branch: `git checkout -b feature/YourFeature`
3. Commit your changes: `git commit -m "Add YourFeature"`
4. Push to the branch: `git push origin feature/YourFeature`
5. Submit a Pull Request

---

## 📄 License

Licensed under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️ by <a href="https://github.com/Navneetgupta440">Navneet Gupta</a></p>
