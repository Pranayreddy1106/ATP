# Week 6 - Backend Server

This is the backend server for the Employee Demo App project, built with **Node.js** and **Express**, connected to **MongoDB**.

## 📋 Overview

The backend server provides RESTful API endpoints for managing employee data. It handles all server-side logic, database operations, and API requests from the frontend.

## 🏗️ Folder Structure

```
backend/
├── API/                 # API route handlers and endpoints
├── models/             # MongoDB data models and schemas
├── .gitignore          # Git ignore file
├── package.json        # Project dependencies and scripts
├── server.js           # Main server entry point
└── vercel.json         # Deployment configuration for Vercel
```

## 🛠️ Key Components

### Models Directory (`models/`)
- Contains MongoDB schema definitions
- Defines the structure of data stored in the database
- Includes validation rules and data types

### API Directory (`API/`)
- Contains route handlers for different endpoints
- Implements CRUD operations (Create, Read, Update, Delete)
- Handles business logic for API requests

### Server Configuration (`server.js`)
- Initializes the Express application
- Sets up middleware (CORS, JSON parsing)
- Connects to MongoDB
- Starts the server on a specified port (default: 3000)

## 🚀 Getting Started

### Prerequisites
- Node.js installed
- MongoDB connection string (from MongoDB Atlas or local MongoDB)

### Installation

1. Navigate to the backend folder:
   ```bash
   cd Week_6/backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file and configure:
   ```env
   PORT=3000
   DB_URL=your_mongodb_connection_string
   ```

4. Start the server:
   ```bash
   node server.js
   ```

The server will run on `http://localhost:3000`

## 📦 Dependencies

- **express**: Web framework for building APIs
- **mongoose**: MongoDB object modeling
- **dotenv**: Environment variable management
- **cors**: Enable cross-origin requests

## 🔌 API Endpoints

The backend exposes various endpoints for:
- Employee CRUD operations
- Data validation and processing
- Database interactions

## 📝 Environment Variables

- `PORT`: Server port (default: 3000)
- `DB_URL`: MongoDB connection string

## 🚢 Deployment

The `vercel.json` file enables deployment on Vercel. Configure environment variables in Vercel dashboard before deploying.

## 📚 Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **Language**: JavaScript (ES6 modules)

---

**Language Composition**: JavaScript (85%), HTML (10.2%), CSS (4.8%)

