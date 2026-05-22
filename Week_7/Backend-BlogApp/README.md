# Week 7 - Backend Blog App

This is the backend server for the MERN Blog Application, built with **Node.js**, **Express**, and **MongoDB**. It provides comprehensive REST APIs for managing users, authors, and blog posts.

## 📋 Overview

The backend implements a complete API for the blogging platform with role-based access control. It handles user authentication via JWT tokens, manages blog post creation and editing, and stores all data in MongoDB cloud.

## 🏗️ Folder Structure

```
Backend-BlogApp/
├── APIs/                   # API route handlers organized by role
├── config/                 # Configuration files (DB, Cloudinary)
├── middlewares/            # Custom middleware (auth, validation)
├── models/                 # MongoDB schemas for Users, Posts, etc.
├── package.json           # Project dependencies and scripts
├── server.js              # Main server entry point
├── admin-req.http         # Admin API test requests
├── author-req.http        # Author API test requests
└── user-req.http          # User API test requests
```

## 🛠️ Key Components

### APIs Directory (`APIs/`)
- **User APIs**: Authentication, profile management, reading blogs
- **Author APIs**: Create, edit, delete posts; manage drafts
- **Admin APIs**: Manage users, moderate content, system administration

### Models Directory (`models/`)
- **User Model**: User authentication and profile data
- **Post Model**: Blog post structure with metadata
- **Comment Model**: User comments on blog posts
- MongoDB schema definitions with validation

### Middleware Directory (`middlewares/`)
- **Authentication Middleware**: JWT token verification
- **Authorization Middleware**: Role-based access control (user, author, admin)
- **Validation Middleware**: Request data validation

### Configuration Directory (`config/`)
- **Database Connection**: MongoDB connection setup
- **Cloudinary Config**: Image upload service configuration
- **Environment Variables**: Application settings

### Server Configuration (`server.js`)
- Express application initialization
- CORS configuration
- Middleware setup (body parsing, authentication)
- Route registration
- Port configuration (default: 5000)

## 🔐 Authentication & Authorization

- **JWT Tokens**: Secure authentication using JWT with cookies
- **Role-Based Access**: Three roles - User (reader), Author (writer), Admin (moderator)
- **Protected Routes**: Middleware ensures only authorized users access endpoints

## 🚀 Getting Started

### Prerequisites
- Node.js installed
- MongoDB Atlas account and connection string
- Cloudinary account for image uploads

### Installation

1. Navigate to the backend folder:
   ```bash
   cd Week_7/Backend-BlogApp
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file:
   ```env
   PORT=5000
   DB_URL=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   CLOUDINARY_NAME=your_cloudinary_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   ```

4. Start the server:
   ```bash
   node server.js
   ```

The server will run on `http://localhost:5000`

## 📦 Core Dependencies

- **express**: Web framework for REST APIs
- **mongoose**: MongoDB object modeling
- **jsonwebtoken**: JWT authentication
- **bcryptjs**: Password hashing
- **cloudinary**: Image upload and storage
- **multer**: File upload middleware
- **dotenv**: Environment variable management
- **cors**: Cross-origin request handling

## 🔌 API Endpoints Overview

### User Endpoints
- `POST /api/users/signup` - Register new user
- `POST /api/users/login` - User login
- `GET /api/blogs` - Fetch all blog posts
- `GET /api/blogs/:id` - Get single blog post

### Author Endpoints
- `POST /api/authors/posts` - Create new blog post
- `PUT /api/authors/posts/:id` - Edit blog post
- `DELETE /api/authors/posts/:id` - Delete blog post
- `GET /api/authors/drafts` - View draft posts

### Admin Endpoints
- `GET /api/admin/users` - List all users
- `DELETE /api/admin/users/:id` - Remove user
- `GET /api/admin/posts` - Manage all posts
- `PUT /api/admin/posts/:id/status` - Change post status

## 🖼️ Image Management

Uses **Cloudinary** with **Multer** for:
- Blog post featured images
- User profile pictures
- Comment attachments
- Automatic image optimization

## 📊 Database Schema

### User Schema
- Email, password (hashed)
- Profile information
- Role (user/author/admin)
- Created/Updated timestamps

### Post Schema
- Title, content (rich text)
- Featured image URL
- Author reference
- Published status
- Like count, comments

### Comment Schema
- Content, author
- Post reference
- Like count

## 🚢 Deployment

The backend is designed for cloud deployment on platforms like Vercel, Heroku, or AWS.

## 📝 Testing API Endpoints

Use the included `.http` files with REST clients (VS Code REST Client, Postman):
- `user-req.http` - Test user operations
- `author-req.http` - Test author operations
- `admin-req.http` - Test admin operations

## 🎯 Features

- ✅ User authentication with JWT tokens
- ✅ Role-based access control (3 roles)
- ✅ Cloud image upload via Cloudinary
- ✅ MongoDB for persistent storage
- ✅ Secure password hashing
- ✅ CORS support for frontend integration
- ✅ Comprehensive error handling

## 📚 Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Cloud)
- **Authentication**: JWT (JSON Web Tokens)
- **Image Storage**: Cloudinary
- **File Upload**: Multer
- **Language**: JavaScript (ES6 modules)

---

**Language Composition**: JavaScript (85%), HTML (10.2%), CSS (4.8%)
