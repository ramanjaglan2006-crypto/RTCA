<![CDATA[<div align="center">

# 💬 RTCA — Real Time Chat Application

### A Full-Stack MERN Chat App with Real-Time Messaging, Online Status & 30+ Themes

![MERN Real Time Chat App](./frontend/public/screenshot-for-readme.png)

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://socket.io/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)

---

**RTCA** is a production-ready, real-time chat application built with the **MERN stack** (MongoDB, Express, React, Node.js). It features instant messaging powered by **Socket.io**, secure authentication with **JWT**, image sharing via **Cloudinary**, and a beautiful UI with **30+ customizable themes**.

[🚀 Getting Started](#-getting-started) •
[✨ Features](#-features) •
[🛠️ Tech Stack](#️-tech-stack) •
[📂 Project Structure](#-project-structure) •
[🐳 Docker Deployment](#-docker-deployment)

</div>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 💬 **Real-Time Messaging** | Instant message delivery using Socket.io WebSockets |
| 🟢 **Online User Status** | See who's online in real-time with live indicators |
| 🔐 **Secure Authentication** | JWT-based login/signup with encrypted passwords (bcrypt) |
| 🖼️ **Image Sharing** | Send images in chat & update profile pictures via Cloudinary |
| 🎨 **30+ Themes** | Switch between 30+ beautiful DaisyUI themes (dark, light, cyberpunk, etc.) |
| 👤 **User Profiles** | View and update your profile with custom avatars |
| 📱 **Responsive Design** | Fully responsive UI — works great on desktop, tablet & mobile |
| 🐳 **Docker Ready** | One-command deployment with Docker Compose |
| ☸️ **Kubernetes Support** | Production-grade K8s manifests included |
| 🔄 **CI/CD Pipeline** | Jenkins pipeline for automated testing & deployment |
| 🏥 **Health Checks** | Built-in health endpoint for monitoring |
| 🔔 **Toast Notifications** | Elegant success/error notifications with react-hot-toast |

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|-----------|---------|
| **React 18** | UI library for building component-based interfaces |
| **Vite** | Lightning-fast build tool and dev server |
| **TailwindCSS** | Utility-first CSS framework for rapid styling |
| **DaisyUI** | Beautiful component library with 30+ themes |
| **Zustand** | Lightweight state management |
| **Socket.io Client** | Real-time WebSocket communication |
| **React Router v6** | Client-side routing and navigation |
| **Axios** | HTTP client for API requests |
| **Lucide React** | Beautiful icon library |

### Backend
| Technology | Purpose |
|-----------|---------|
| **Node.js** | JavaScript runtime for server-side logic |
| **Express.js** | Fast, minimal web framework |
| **MongoDB** | NoSQL database for storing users & messages |
| **Mongoose** | Elegant MongoDB object modeling |
| **Socket.io** | Real-time bidirectional event-based communication |
| **JWT** | Secure token-based authentication |
| **bcrypt.js** | Password hashing and encryption |
| **Cloudinary** | Cloud-based image storage and management |
| **Cookie Parser** | Secure HTTP-only cookie handling |

### DevOps & Deployment
| Technology | Purpose |
|-----------|---------|
| **Docker** | Containerization for consistent environments |
| **Docker Compose** | Multi-container orchestration |
| **Kubernetes** | Container orchestration for production |
| **Jenkins** | CI/CD automation pipeline |
| **Nginx** | Reverse proxy & static file serving |

---

## 📂 Project Structure

```
📦 RTCA/
├── 📄 package.json              # Root package.json with build & start scripts
├── 📄 docker-compose.yml        # Docker multi-container setup
├── 📄 Jenkinsfile               # CI/CD pipeline configuration
├── 📄 LICENSE                   # MIT License
│
├── 🔧 backend/
│   ├── 📄 package.json          # Backend dependencies
│   ├── 🐳 Dockerfile            # Backend container config
│   └── 📂 src/
│       ├── 📄 index.js          # 🚀 Server entry point
│       ├── 📂 controllers/      # Request handlers
│       │   ├── auth.controller.js
│       │   └── message.controller.js
│       ├── 📂 models/           # MongoDB schemas
│       │   ├── user.model.js
│       │   └── message.model.js
│       ├── 📂 routes/           # API route definitions
│       │   ├── auth.route.js
│       │   ├── message.route.js
│       │   └── health.route.js
│       ├── 📂 lib/              # Utility modules
│       │   ├── db.js            # MongoDB connection
│       │   ├── socket.js        # Socket.io setup
│       │   ├── cloudinary.js    # Image upload config
│       │   └── utils.js         # Helper functions (JWT)
│       ├── 📂 middleware/       # Express middleware
│       │   └── auth.middleware.js
│       └── 📂 seeds/            # Database seeding
│           └── user.seed.js
│
├── 🎨 frontend/
│   ├── 📄 package.json          # Frontend dependencies
│   ├── 📄 index.html            # HTML entry point
│   ├── 🐳 Dockerfile            # Frontend container config
│   ├── 📄 vite.config.js        # Vite configuration
│   ├── 📄 tailwind.config.js    # Tailwind + DaisyUI themes
│   └── 📂 src/
│       ├── 📄 App.jsx           # Root component with routing
│       ├── 📄 main.jsx          # React DOM entry
│       ├── 📄 index.css         # Global styles
│       ├── 📂 pages/            # Page components
│       │   ├── HomePage.jsx
│       │   ├── LoginPage.jsx
│       │   ├── SignUpPage.jsx
│       │   ├── ProfilePage.jsx
│       │   └── SettingsPage.jsx
│       ├── 📂 components/       # Reusable UI components
│       │   ├── Navbar.jsx
│       │   ├── Sidebar.jsx
│       │   ├── ChatContainer.jsx
│       │   ├── ChatHeader.jsx
│       │   ├── MessageInput.jsx
│       │   ├── NoChatSelected.jsx
│       │   ├── AuthImagePattern.jsx
│       │   └── 📂 skeletons/   # Loading skeletons
│       ├── 📂 store/            # Zustand state management
│       │   ├── useAuthStore.js
│       │   ├── useChatStore.js
│       │   └── useThemeStore.js
│       ├── 📂 lib/              # Utility modules
│       │   ├── axios.js
│       │   └── utils.js
│       └── 📂 constants/        # App constants & themes list
│
└── ☸️ k8s/                      # Kubernetes manifests
    ├── namespace.yaml
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── backend-secrets.yaml
    ├── frontend-deployment.yaml
    ├── frontend-service.yaml
    ├── frontend-configmap.yaml
    ├── mongodb-deployment.yaml
    ├── mongodb-service.yaml
    ├── mongo-pvc.yaml
    └── kind-config.yaml
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- **Node.js** (v18 or higher) → [Download](https://nodejs.org/)
- **MongoDB** (local or [MongoDB Atlas](https://www.mongodb.com/atlas) free cluster)
- **Git** → [Download](https://git-scm.com/)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/ramanjaglan2006-crypto/RTCA.git
cd RTCA
```

### 2️⃣ Set Up Environment Variables

Create a `.env` file in the **root directory**:

```env
# Database Configuration
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/chatApp?retryWrites=true&w=majority

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key

# Server Configuration
PORT=5001
NODE_ENV=development

# Cloudinary Configuration (for image uploads)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

> 💡 **Tip:** Sign up for a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster and [Cloudinary](https://cloudinary.com/) account.

### 3️⃣ Install Dependencies

```bash
# Install backend dependencies
npm install --prefix backend

# Install frontend dependencies
npm install --prefix frontend
```

### 4️⃣ Run the Application

**Start the backend** (from project root):
```bash
npm run dev --prefix backend
```

**Start the frontend** (in a new terminal):
```bash
npm run dev --prefix frontend
```

### 5️⃣ Open in Browser

```
🌐 Frontend:  http://localhost:5173
🔧 Backend:   http://localhost:5001
🏥 Health:    http://localhost:5001/health
```

---

## 🐳 Docker Deployment

Deploy the entire stack with a single command:

```bash
# Build and start all services
docker-compose up -d --build

# View running containers
docker-compose ps

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

**Services:**
| Service | Port | Description |
|---------|------|-------------|
| Frontend | `8080` | React app served via Nginx |
| Backend | `5001` | Express API + Socket.io |
| MongoDB | `27017` | Database |

---

## ☸️ Kubernetes Deployment

```bash
# Create namespace
kubectl apply -f k8s/namespace.yaml

# Deploy all resources
kubectl apply -f k8s/

# Check pod status
kubectl get pods -n chatapp
```

---

## 🔌 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/signup` | Register a new user |
| `POST` | `/api/auth/login` | Login with credentials |
| `POST` | `/api/auth/logout` | Logout and clear cookies |
| `PUT` | `/api/auth/update-profile` | Update user profile |
| `GET` | `/api/auth/check` | Check authentication status |

### Messages
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/messages/users` | Get all users for sidebar |
| `GET` | `/api/messages/:id` | Get messages with a specific user |
| `POST` | `/api/messages/send/:id` | Send a message to a user |

### Health
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Server health check |

---

## 🎨 Available Themes

This app supports **30+ beautiful themes** powered by DaisyUI! Switch themes from the **Settings** page:

`light` · `dark` · `cupcake` · `bumblebee` · `emerald` · `corporate` · `synthwave` · `retro` · `cyberpunk` · `valentine` · `halloween` · `garden` · `forest` · `aqua` · `lofi` · `pastel` · `fantasy` · `wireframe` · `black` · `luxury` · `dracula` · `cmyk` · `autumn` · `business` · `acid` · `lemonade` · `night` · `coffee` · `winter` · `dim` · `nord` · `sunset`

---

## 🙌 Author

**Raman Jaglan**

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">

### ⭐ If you found this project helpful, give it a star!

**Made with ❤️ using the MERN Stack**

</div>
]]>
