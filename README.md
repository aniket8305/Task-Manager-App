# 📝 Task Manager App

A full-stack **MERN (MongoDB, Express.js, React, Node.js)** application that helps users manage their daily tasks efficiently. The application features secure user authentication, task creation, updating, deletion, and status tracking through an intuitive interface.

---

## 🚀 Features

- 🔐 User Authentication (JWT)
- 👤 User Registration & Login
- ➕ Create New Tasks
- ✏️ Edit Existing Tasks
- ✅ Mark Tasks as Completed
- 🗑️ Delete Tasks
- 📋 View All Personal Tasks
- 🔒 Protected Routes
- 🌐 MongoDB Atlas Integration
- 📱 Responsive User Interface

---

## 🛠️ Tech Stack

### Frontend
- React.js
- CSS3
- Axios

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- JSON Web Tokens (JWT)
- bcrypt.js

---

## 📂 Project Structure

```
Task-Manager-App
│
├── backend
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── utils
│   ├── app.js
│   └── package.json
│
├── frontend
│   ├── public
│   ├── src
│   └── package.json
│
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/aniket8305/Task-Manager-App.git
```

Navigate into the project

```bash
cd Task-Manager-App
```

---

## Install Dependencies

### Backend

```bash
cd backend
npm install
```

### Frontend

```bash
cd ../frontend
npm install
```

---

## Environment Variables

Create a `.env` file inside the `backend` folder.

Example:

```env
PORT=5000
MONGODB_URL=your_mongodb_connection_string
ACCESS_TOKEN_SECRET=your_secret_key
```

---

## Running the Application

### Start Backend

```bash
cd backend
npm run dev
```

### Start Frontend

```bash
cd frontend
npm start
```

The application will be available at:

```
Frontend : http://localhost:3000
Backend  : http://localhost:5000
```

---

## Screenshots

You can add screenshots here.

### Login

```
/screenshots/login.png
```

### Dashboard

```
/screenshots/dashboard.png
```

### Add Task

```
/screenshots/add-task.png
```

---

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/user/signup` | Register a new user |
| POST | `/user/login` | Login user |

### Tasks

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/task` | Get all tasks |
| POST | `/task` | Create task |
| PUT | `/task/:id` | Update task |
| DELETE | `/task/:id` | Delete task |

---

## Future Improvements

- 🔍 Search Tasks
- 📅 Due Dates
- 🏷️ Task Categories
- 🌙 Dark Mode
- 📊 Dashboard Analytics
- 📱 Progressive Web App (PWA)
- 📌 Task Priorities
- 📤 Email Notifications

---

## Author

**Aniket Sarkar**

GitHub: https://github.com/aniket8305

---

## License

This project is licensed under the MIT License.
