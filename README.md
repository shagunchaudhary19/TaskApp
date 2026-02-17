# Scalable Web App with Authentication & Dashboard

A modern, scalable web application built with a **Next.js** frontend and **Node.js/Express** backend. Features secure JWT authentication, a protected dashboard, and a drag-and-drop style task manager.

## 🚀 Features

*   **Authentication**: Secure Signup and Login using JWT and HTTP-only standards (implementation pending HTTP-only cookie, currently using localStorage for assignment scope).
*   **Dashboard**: Protected route accessible only to authenticated users.
*   **Task Management**: CRUD operations (Create, Read, Update, Delete) for tasks.
*   **Responsive Design**: Built with TailwindCSS for mobile and desktop.
*   **Backend API**: RESTful API with Express and MongoDB.

## 🛠️ Tech Stack

### Frontend
*   **Framework**: Next.js 14 (App Router)
*   **Language**: TypeScript
*   **Styling**: TailwindCSS
*   **State/Auth**: React Context API
*   **HTTP Client**: Axios

### Backend
*   **Runtime**: Node.js
*   **Framework**: Express.js
*   **Database**: MongoDB (Mongoose ODM)
*   **Auth**: JSON Web Tokens (JWT), Bcryptjs

## 📦 Prerequisites

*   Node.js (v18+)
*   MongoDB (Local instance running on port 27017 or Atlas URI)

## 🔧 Installation & Setup

1.  **Clone the repository**
    ```bash
    git clone https://github.com/shagunchaudhary19/TaskApp.git
    cd TaskApp
    ```

2.  **Setup Backend**
    ```bash
    cd server
    npm install
    
    # Create .env file
    echo "PORT=5000" > .env
    echo "MONGODB_URI=mongodb://localhost:27017/webapp" >> .env
    echo "JWT_SECRET=your_super_secret_key" >> .env
    
    # Start Backend
    npm run dev
    ```

3.  **Setup Frontend** (Open a new terminal)
    ```bash
    cd client
    npm install
    
    # Start Frontend
    npm run dev
    ```

4.  **Access the App**
    *   Frontend: `http://localhost:3000`
    *   Backend API: `http://localhost:5000`

## 🧪 API Endpoints

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| POST | `/api/auth/register` | Register a new user | No |
| POST | `/api/auth/login` | Login user & get token | No |
| GET | `/api/auth/me` | Get current user profile | Yes |
| GET | `/api/tasks` | Get all tasks for user | Yes |
| POST | `/api/tasks` | Create a new task | Yes |
| PUT | `/api/tasks/:id` | Update a task | Yes |
| DELETE | `/api/tasks/:id` | Delete a task | Yes |

## 🛡️ Security Measures

*   **Password Hashing**: Bcrypt used for hashing passwords before storage.
*   **JWT Authorizaton**: Stateless authentication mechanism.
*   **Input Validation**: Mongoose schema validation and frontend form validation.
*   **Protected Routes**: Higher-Order Components (HOC) and Context for route protection.

## 📂 Project Structure

```
├── client/                 # Next.js Frontend
│   ├── src/app/            # App Router Pages
│   ├── src/context/        # Auth Context
│   └── src/utils/          # API & Helpers
│
└── server/                 # Express Backend
    ├── models/             # Mongoose Models
    ├── routes/             # API Routes
    └── middleware/         # Auth Middleware
```
