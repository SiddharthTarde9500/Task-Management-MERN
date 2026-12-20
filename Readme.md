# Task Management System

A full-stack MERN Task Management System designed to help users organize, manage, track, and monitor their daily tasks through an interactive and user-friendly interface.

The application provides user authentication, task management, task organization, and analytics to make personal task management easier and more efficient.

## 1. Features and Functionality

### User Authentication
- User registration and login.
- Secure authentication using JWT.
- User-specific task management.

### Task Management
- Create new tasks.
- View all tasks.
- Update existing tasks.
- Delete tasks.
- Manage task details and status.

### Task Organization
- Organize tasks into categories.
- Track task progress.
- View and manage individual tasks.
- Access tasks through dedicated task pages.

### Dashboard and Analytics
- View task-related information.
- Monitor task statistics.
- Track overall task progress.

### User Interface
- Interactive React-based interface.
- Responsive design.
- Easy navigation between application sections.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB Atlas | Cloud database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication |
| HTML & CSS | UI structure and styling |
| Git & GitHub | Version control |
| Vercel | Frontend deployment |
| Render | Backend deployment |
| Code0 | AI-assisted development |

## 3. Application Architecture

The application follows a client-server architecture using the MERN stack.

```text
              USER
                |
                v
       React.js Frontend
                |
                | HTTP Requests
                v
       Express.js Backend
                |
                v
          API Routes
                |
                v
       Controllers / Logic
                |
                v
         Mongoose ODM
                |
                v
          MongoDB Atlas
```

### Architecture Overview

**Frontend:**
- Developed using React.js.
- Handles user interactions and application views.
- Communicates with backend APIs using HTTP requests.

**Backend:**
- Developed using Node.js and Express.js.
- Handles authentication, task operations, and business logic.
- Provides REST API endpoints.

**Database:**
- MongoDB Atlas stores application data.
- Mongoose handles database operations and data modeling.

## 4. Project Structure

```text
Task_Management/
│
├── backend/
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   ├── middleware/
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── .env
│
├── README.md
└── LICENSE
```

*Note: Adjust the folder structure above if your actual repository uses different folder names.*

## 5. Setup and Installation

### Prerequisites

Make sure you have installed:

- Node.js and npm
- MongoDB Atlas account
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Task_Management
```

### Step 2: Backend Setup

Open the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=9000
MONGODB_URI=your_mongodb_atlas_connection_string
FRONTEND_URL=http://localhost:5173
JWT_SECRET=your_jwt_secret
```

Replace the placeholder values with your actual configuration.

### Step 3: Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend directory:

```env
VITE_BACKEND_URL=http://localhost:9000
VITE_FRONTEND_URL=http://localhost:5173
```

## 6. Running the Application

### Start Backend

From the backend directory:

```bash
npm run dev
```

If the development script is unavailable, use the start script configured in `package.json`.

The backend runs on:

```text
http://localhost:9000
```

### Start Frontend

From the frontend directory:

```bash
npm run dev
```

The frontend is accessible at:

```text
http://localhost:5173
```

Open the frontend URL in your browser to use the application.

## 7. Screenshots and Demonstration

Add screenshots of the following application pages:

| Screenshot | Description |
|---|---|
| Login Page | User authentication interface |
| Registration Page | New user registration |
| Dashboard | Main application dashboard |
| Task Management | Task creation and management |
| Analytics | Task statistics and progress |

### Application Links

- **Frontend:** https://task-management-mern-ivory.vercel.app/
- **Backend:** https://task-management-mern-6pwt.onrender.com
- **GitHub Repository:** YOUR_GITHUB_REPOSITORY_URL

*Note: Add actual screenshots to a `screenshots/` folder in your repository and embed them here. The hosted application currently has a MongoDB Atlas connectivity issue affecting authentication, so verify the live application before presenting it as fully functional.*

## 8. AI-Assisted Development Experience – Code0

During the development of this project, I used the **Code0 VS Code Extension** as an AI-powered development assistant.

Code0 helped me understand the existing application, work with different components, develop and understand APIs, integrate the database, debug errors, improve code structure, and verify application functionality.

I used Code0 as a support tool throughout development while reviewing its suggestions and independently checking the implementation.

**Tool:** [Code0 – VS Code Extension](https://marketplace.visualstudio.com/items?itemName=frigga.code0)

### How I Used Code0

- **Application Understanding:** Used Code0 to understand the existing project structure, frontend-backend communication, React components, Express routes, and overall application workflow.
- **Component Development:** Used Code0 assistance to understand and improve React components, frontend functionality, component logic, and user interaction.
- **API Creation:** Used Code0 to assist with Express.js REST API implementation, route handling, request/response structures, and backend logic.
- **Database Integration:** Used Code0 to understand Mongoose models, MongoDB Atlas configuration, database connection setup, and environment variables.
- **Debugging:** Used Code0 to investigate frontend errors, backend API issues, CORS configuration, and deployment-related problems.
- **Refactoring:** Used Code0 suggestions to review code structure, improve readability, and identify opportunities to make implementation cleaner.
- **Testing:** Used Code0 to identify important test scenarios and verify API behavior, authentication flows, and task management functionality.

## 9. Specific Code0 Development Activities

The following activities describe how Code0 assisted during the development process.

| No. | Development Activity | Code0 Assistance | Independent Verification | Final Outcome |
|---|---|---|---|---|
| 1 | Application Understanding and Component Development | Used Code0 to analyze the existing React project structure, understand component responsibilities, and work with frontend components. | Reviewed component files, imports, props, hooks, and actual browser behavior. | Improved understanding of the frontend architecture and component interactions. |
| 2 | Backend API Development | Used Code0 to understand Express routes, API methods, request handling, authentication endpoints, and backend implementation. | Tested API requests and inspected HTTP status codes and responses. | Improved understanding and implementation of REST API functionality. |
| 3 | MongoDB Atlas Integration | Used Code0 to assist with Mongoose configuration, database connectivity, environment variables, and database-related errors. | Verified the database connection locally and checked application database operations. | Established a working local connection with MongoDB Atlas. |
| 4 | Debugging and Refactoring | Used Code0 to investigate frontend-backend communication issues, CORS errors, environment configuration, and possible code improvements. | Checked browser developer tools, terminal output, source files, and server logs. | Resolved frontend API URL and CORS configuration issues and improved debugging understanding. |
| 5 | Testing and Deployment Troubleshooting | Used Code0 to identify important testing scenarios and investigate issues encountered during deployment. | Tested authentication and task workflows, checked API responses, and reviewed Render deployment logs. | Identified the remaining hosted MongoDB connectivity issue and documented the limitation. |

### Independent Verification and Learning

I did not treat AI-generated suggestions as automatically correct.

I independently:
- Reviewed the generated or suggested code before applying changes.
- Checked frontend components and backend implementation.
- Tested API endpoints and inspected responses.
- Verified MongoDB Atlas connectivity locally.
- Used browser developer tools to investigate frontend errors.
- Checked deployment logs to understand production issues.

**Key Takeaway:** Using Code0 helped me work more efficiently, understand unfamiliar parts of the codebase, and troubleshoot development issues. It also helped me strengthen my practical understanding of full-stack application development.

## 10. Testing

The following major workflows should be tested before submission:

- User registration.
- User login.
- Task creation.
- Viewing tasks.
- Updating task details.
- Deleting tasks.
- Frontend-backend API communication.
- MongoDB database connectivity.
- Error handling for invalid requests.

## 11. Known Limitations

- Hosted authentication currently depends on resolving the MongoDB Atlas connection issue between Render and the database.
- The local application can be tested using a correctly configured MongoDB Atlas connection.
- Production database connectivity should be verified before considering the hosted application fully operational.

## 12. Future Improvements

- Add advanced task filtering and searching.
- Improve task notifications and reminders.
- Add task priority management.
- Improve analytics and reporting.
- Add automated backend and frontend tests.
- Improve production monitoring and error handling.

## 13. License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 14. Author

**Siddharth Tarde**

B.Tech – Artificial Intelligence and Data Science

GitHub: YOUR_GITHUB_PROFILE_URL
