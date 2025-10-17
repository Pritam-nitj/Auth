Full-Stack Authentication Web App

This is a complete MERN stack (MongoDB, Express, React, Node.js) web application that provides user authentication functionality, including user signup, login, and logout. It features a secure backend with JWT (JSON Web Tokens) and a modern frontend built with Vite and styled with Tailwind CSS.

✨ Features

User Signup: New users can create an account with a full name, username, password, and gender.

User Login: Existing users can log in with their username and password.

Secure Authentication: Uses JWT stored in HTTP-only cookies for secure session management.

Password Hashing: Passwords are securely hashed using bcryptjs before being stored in the database.

Responsive Frontend: The user interface is built with React and Tailwind CSS, making it responsive and mobile-friendly.

API Proxying: The Vite development server is configured to proxy API requests to the backend, avoiding CORS issues during development.

🛠️ Tech Stack

Backend

Node.js: JavaScript runtime environment.

Express.js: Web framework for Node.js.

MongoDB: NoSQL database for storing user data.

Mongoose: ODM library for MongoDB and Node.js.

JSON Web Token (JWT): For creating secure access tokens.

bcryptjs: For hashing user passwords.

cookie-parser: Middleware to parse cookie header.

dotenv: For managing environment variables.

Frontend

React.js: JavaScript library for building user interfaces.

Vite: Next-generation frontend tooling for a faster and leaner development experience.

Tailwind CSS: A utility-first CSS framework for rapid UI development.

🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

Prerequisites

Make sure you have the following installed on your system:

Node.js (v14 or later)

npm (Node Package Manager)

MongoDB (or a MongoDB Atlas account)

Installation & Setup

Clone the repository:

git clone [https://github.com/your-username/auth-web-app.git](https://github.com/your-username/auth-web-app.git)
cd auth-web-app


Set up the Backend:

# Navigate to the backend directory
cd backend

# Install dependencies
npm install

# Create a .env file in the backend directory
touch .env


Add the following environment variables to your .env file. Replace the placeholder values with your actual data.

PORT=5000
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
JWT_SECRET=YOUR_SUPER_SECRET_JWT_KEY


Set up the Frontend:

# Navigate to the frontend directory from the root
cd ../frontend

# Install dependencies
npm install


Running the Application

You'll need to run both the backend and frontend servers in separate terminals.

Start the Backend Server:

# In the /backend directory
npm run dev


The server should now be running on http://localhost:5000.

Start the Frontend Development Server:

# In the /frontend directory
npm run dev


The React application will be available at http://localhost:3000.

📁 Project Structure

The project is organized into two main directories: backend and frontend.

/auth-web-app
├── /backend
│   ├── /controllers      # Logic for handling requests
│   ├── /db               # Database connection logic
│   ├── /models           # Mongoose data models
│   ├── /routes           # API route definitions
│   ├── /utils            # Utility functions (e.g., token generation)
│   ├── .env              # Environment variables
│   ├── package.json
│   └── server.js         # Main server entry point
│
└── /frontend
    ├── /src
    │   ├── App.jsx       # Main React component
    │   ├── index.css     # Tailwind CSS setup
    │   └── main.jsx      # React entry point
    ├── index.html        # Main HTML file
    ├── package.json
    ├── tailwind.config.js
    └── vite.config.js    # Vite configuration with proxy


📝 API Endpoints

All API routes are prefixed with /api/auth.

POST /api/auth/signup: Register a new user.

POST /api/auth/login: Log in an existing user.

POST /api/auth/logout: Log out the current user and clear the session cookie.