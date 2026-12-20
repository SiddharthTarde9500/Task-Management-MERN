# Task Management System

A full-stack MERN (MongoDB, Express.js, React.js, Node.js) application designed to help users organize, manage, and track their daily tasks efficiently.

## 🚀 Live Demo

- **Frontend:** https://task-management-mern-ivory.vercel.app
- **Backend:** https://task-management-mern-6pwt.onrender.com

> Note: The deployed frontend and backend are available, but the hosted MongoDB Atlas connection is currently experiencing an issue. Some authentication and database-dependent features may not work in the deployed version. The application can be tested locally using a correctly configured MongoDB connection.

## ✨ Features

- **User Authentication:** User registration and login.
- **Task Management:** Create, view, update, and delete tasks.
- **Task Organization:** Organize tasks using categories and boards.
- **Task Filtering:** Filter tasks based on selected time periods.
- **Analytics Dashboard:** View task-related analytics.
- **User Settings:** Manage user profile information.
- **Responsive Interface:** User-friendly React-based frontend.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB Atlas | Cloud database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication |
| CSS | User interface styling |
| Git & GitHub | Version control |
| Vercel | Frontend deployment |
| Render | Backend deployment |
| Code0 | AI-assisted development |

## 🏗️ Project Architecture

The application follows a client-server architecture.

```text
                User
                  |
                  v
          React Frontend
             (Vercel)
                  |
             HTTP Requests
                  |
                  v
         Express.js Backend
              (Render)
                  |
          REST API Routes
                  |
                  v
          Mongoose Models
                  |
                  v
           MongoDB Atlas
```

### Project Structure

```text
Task_Management/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── server.js
│   └── package.json
│
└── README.md
```

*Note: Adjust the folder structure above if your actual repository contains additional or differently named folders.*

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the project:

- Node.js and npm
- MongoDB Atlas account or a local MongoDB installation
- Git

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd Task_Management
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=9000
MONGODB_URI=your_mongodb_connection_string
FRONTEND_URL=http://localhost:5173
JWT_SECRET=your_secure_random_secret
```

Replace the placeholder values with your actual configuration.

Start the backend:

```bash
npm run dev
```

If the development script is unavailable, use:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
VITE_BACKEND_URL=http://localhost:9000
VITE_FRONTEND_URL=http://localhost:5173
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed by Vite in your terminal.

> Make sure the frontend URL in the backend configuration matches the actual local frontend origin.

## 🔌 Backend API Routes

The backend provides REST API endpoints organized into the following route groups:

| Route | Purpose |
|---|---|
| `/api/auth` | User registration and login |
| `/api/user` | User profile and board operations |
| `/api/task` | Task-related operations |
| `/api/analytics` | Task analytics |

Examples of implemented endpoints include:

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/user/profile`
- `POST /api/task/add`
- `GET /api/task/all`

Refer to the backend route files for the complete API implementation.

## 🧪 Testing

The application should be tested for the following workflows:

1. User registration and login.
2. Creating a new task.
3. Retrieving all tasks.
4. Updating task details.
5. Deleting a task.
6. Organizing tasks into boards and categories.
7. Viewing analytics.
8. Updating user profile information.

API responses and database changes should be verified during testing.

## 🤖 AI-Assisted Development with Code0

Code0 was used as a development assistant during selected implementation and debugging activities.

| Activity | How Code0 Helped | Independent Verification |
|---|---|---|
| Backend setup | Assisted with understanding backend configuration and dependencies. | Checked server startup and installed packages. |
| MongoDB integration | Assisted with database configuration and connection troubleshooting. | Verified MongoDB Atlas connection through backend logs. |
| API debugging | Helped investigate API-related errors. | Tested API requests and checked browser console/network responses. |
| Frontend-backend integration | Assisted with identifying environment variable and API URL configuration issues. | Verified generated API URLs and tested requests. |
| Deployment troubleshooting | Assisted with investigating CORS and deployment configuration. | Checked Vercel browser console and Render logs. |

**My learning:** Code0 helped accelerate debugging and configuration tasks. I independently reviewed the changes, executed commands, tested application workflows, and investigated errors rather than relying blindly on AI-generated suggestions.

## ⚠️ Known Limitations

- The deployed backend is currently experiencing a MongoDB Atlas connectivity issue.
- Authentication and database-dependent operations on the hosted application may fail until the database connection is restored.
- Local execution requires correctly configured environment variables and a working MongoDB connection.

## 🔒 Security Notes

- Environment files containing credentials are excluded from version control.
- Never commit MongoDB credentials or JWT secrets.
- Use secure environment variables for deployment.
- Use appropriate MongoDB database permissions.

## 👨‍💻 Author

**Siddharth Tarde**

B.Tech – Artificial Intelligence and Data Science

## 📄 License

This project is intended for educational and learning purposes.
