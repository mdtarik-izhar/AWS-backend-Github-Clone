# GitHub Clone – Backend 🚀

The backend API for a GitHub-inspired web application, built using Node.js, Express.js, MongoDB, and Mongoose.

This backend handles user authentication, repository-related operations, and communication between the frontend and database.

## 🌐 Live Backend

**Backend URL:**  
https://aws-backend-github-clone.onrender.com

**Frontend Application:**  
https://aws-frontend-github-clone.vercel.app/auth

## ✨ Features

- User Registration
- User Login and Authentication
- JWT-based Authentication
- User Profile Management
- Repository Management
- Fetch User Repositories
- Fetch All Repositories
- MongoDB Database Integration
- REST API Development
- Cloud Deployment using Render

## 🛠️ Tech Stack

**Backend**
- Node.js
- Express.js
- JavaScript
- REST APIs
- JWT Authentication

**Database**
- MongoDB Atlas
- Mongoose

**Cloud & Deployment**
- Render
- MongoDB Atlas
- AWS Services (where configured)

## 📂 Project Structure

```text
AWS-backend-Github-Clone/
│
├── config/
├── controllers/
├── middleware/
├── models/
├── routes/
├── index.js
├── package.json
├── package-lock.json
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/md-tarik-izhar/AWS-backend-Github-Clone.git
```

### 2. Navigate to the Project Directory

```bash
cd AWS-backend-Github-Clone
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend root directory.

Add the required environment variables:

```env
PORT=3002
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
```

Configure any additional AWS environment variables required by your backend code.

**Important:** Never upload your `.env` file or secret credentials to GitHub.

### 5. Start the Backend Server

```bash
node index.js
```

The backend server will start on the configured port.

## 🔗 API Endpoints

Base URL:

```text
https://aws-backend-github-clone.onrender.com
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/signup` | Register a new user |
| POST | `/login` | Authenticate an existing user |
| GET | `/repo/all` | Fetch all repositories |
| GET | `/repo/user/:userId` | Fetch repositories of a user |

*Note: These are the application endpoints currently identified; authentication and request requirements depend on the backend implementation.*

## 🚀 Deployment

The backend is deployed on **Render**.

- **Hosting:** Render
- **Database:** MongoDB Atlas
- **Runtime:** Node.js
- **Start Command:** `node index.js start`

## 👨‍💻 Developer

**Md Tarik Izhar**

- GitHub: https://github.com/md-tarik-izhar
- LinkedIn: https://www.linkedin.com/in/md-tarik-izhar/

## ⭐ Support

If you like this project, consider giving the repository a star on GitHub!

