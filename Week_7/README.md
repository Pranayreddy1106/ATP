# Week 7 - MERN Bloggy App

## 📋 Project Overview

**Week 7** is an advanced full-stack project building a **complete blogging platform** using the **MERN stack** (MongoDB, Express, React, Node.js) with role-based access control and cloud image storage.

The MERN Bloggy App demonstrates enterprise-level web development practices including authentication, authorization, file uploads, and user management. This is a significant step up from Week 6, introducing security concepts and complex feature implementation.

## 🎯 Learning Objectives

By completing this project, you will learn:
- ✅ JWT-based authentication with secure cookies
- ✅ Role-based access control (3 user roles)
- ✅ File upload and cloud image storage (Cloudinary)
- ✅ Rich text editing for content creation
- ✅ State management for complex applications
- ✅ API architecture for role-based features
- ✅ Advanced middleware implementation
- ✅ Production deployment strategies
- ✅ Error handling and validation
- ✅ Real-time data synchronization

## 🏗️ Project Structure

```
Week_7/
├── Backend-BlogApp/                # Express.js API Server
│   ├── APIs/                       # Role-based API endpoints
│   ├── config/                     # Configuration (DB, Cloudinary)
│   ├── middlewares/                # Authentication, authorization
│   ├── models/                     # MongoDB schemas
│   ├── package.json
│   ├── server.js                   # Server entry point
│   ├── admin-req.http              # Admin API tests
│   ├── author-req.http             # Author API tests
│   ├── user-req.http               # User API tests
│   └── README.md                   # Backend documentation
├── Frontend-BlogApp/               # React + Vite Application
│   ├── src/
│   │   ├── components/             # Reusable UI components
│   │   ├── pages/                  # Page components
│   │   ├── stores/                 # State management
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/                     # Static assets
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   ├── eslint.config.js
│   └── README.md                   # Frontend documentation
└── README.md                       # This file
```

## 🚀 Quick Start Guide

### Prerequisites

- Node.js v14 or higher
- MongoDB Atlas account (cloud database)
- Cloudinary account (image storage)
- Backend running on port 5000
- Frontend running on port 5173

### Installation & Startup

#### Step 1: Configure Environment Variables

**Backend `.env`** (Week_7/Backend-BlogApp/.env):
```env
PORT=5000
DB_URL=your_mongodb_atlas_connection_string
JWT_SECRET=your_super_secret_jwt_key_here
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

#### Step 2: Start Backend Server

```bash
cd Week_7/Backend-BlogApp
npm install
node server.js
```

Backend running on: `http://localhost:5000`

#### Step 3: Start Frontend Application

```bash
cd Week_7/Frontend-BlogApp
npm install
npm run dev
```

Frontend running on: `http://localhost:5173`

### Alternative: Run Both Simultaneously

From Week_7 directory:
```bash
npm install concurrently --save-dev

# Add to package.json:
"dev": "concurrently \"cd Backend-BlogApp && node server.js\" \"cd Frontend-BlogApp && npm run dev\""

npm run dev
```

## 📂 Subdirectories

### Backend-BlogApp (`./Backend-BlogApp/`)
Advanced Express.js server featuring:
- **Authentication**: JWT tokens with secure cookies
- **Authorization**: Three user roles (User, Author, Admin)
- **APIs**: 30+ endpoints for different operations
- **File Uploads**: Cloudinary integration with Multer
- **Database**: MongoDB with Mongoose schemas
- **Middleware**: Custom auth and validation middleware

**Details**: See [Backend README](./Backend-BlogApp/README.md)

### Frontend-BlogApp (`./Frontend-BlogApp/`)
Modern React interface with:
- **Role-Based UI**: Different layouts for User/Author/Admin
- **Rich Editor**: Create blog posts with formatting
- **State Management**: Centralized store for app state
- **Real-Time Sync**: Live updates from backend
- **Responsive Design**: Mobile-first approach
- **User Auth**: Login/signup with role selection

**Details**: See [Frontend README](./Frontend-BlogApp/README.md)

## 👥 User Roles & Capabilities

### 👤 User (Reader)
- Browse published blog posts
- Read full blog content
- Comment on posts
- Like/bookmark articles
- View author profiles
- Search and filter blogs

**Endpoints**: 
- `GET /api/users/signup`
- `POST /api/users/login`
- `GET /api/blogs` (all published)
- `GET /api/blogs/:id` (specific blog)

### ✍️ Author (Writer)
- Create new blog posts
- Edit personal posts
- Delete personal posts
- Save drafts before publishing
- View post statistics
- Manage comments on their posts

**Endpoints**:
- `POST /api/authors/posts` (create)
- `PUT /api/authors/posts/:id` (edit)
- `DELETE /api/authors/posts/:id` (delete)
- `GET /api/authors/drafts` (view drafts)

### 🛡️ Admin (Moderator)
- View all users and posts
- Remove inappropriate content
- Ban/manage user accounts
- Change post publication status
- View system analytics
- Moderate comments

**Endpoints**:
- `GET /api/admin/users`
- `DELETE /api/admin/users/:id`
- `GET /api/admin/posts`
- `PUT /api/admin/posts/:id/status`

## 🛠️ Technology Stack

| Component | Technologies |
|-----------|---------------|
| **Frontend** | React 18, Vite, Tailwind CSS, Axios, React Router, React Quill, Zustand/Redux |
| **Backend** | Node.js, Express.js, MongoDB, Mongoose, JWT, Cloudinary, Multer |
| **Authentication** | JWT (secure cookies) |
| **Image Storage** | Cloudinary (cloud upload) |
| **State Management** | Zustand or Redux (depends on setup) |
| **Build Tools** | Vite, ESLint, npm |
| **Deployment** | Vercel |

## 📊 Repository Statistics

- **Primary Language**: JavaScript (85%)
- **Markup**: HTML (10.2%)
- **Styling**: CSS (4.8%)

## 🔐 Security Features

- **JWT Authentication**: Stateless, secure token-based auth
- **Secure Cookies**: HTTP-only cookies for token storage
- **Password Hashing**: Bcrypt for secure password storage
- **Role-Based Access**: Middleware validates user permissions
- **Input Validation**: Server-side validation of all requests
- **CORS Configuration**: Restricted cross-origin access
- **Environment Variables**: Sensitive data protected

## 🖼️ Key Features

### Image Management
- Upload images via Cloudinary
- Automatic image optimization
- Multiple image sizes for responsive design
- Secure image storage

### Content Creation
- Rich text editor with formatting options
- Save drafts automatically
- Schedule publication (optional)
- Multi-media support

### User Engagement
- Comment system with nested replies
- Like/bookmark functionality
- Real-time notifications
- Follow authors

### Admin Features
- Dashboard with analytics
- Content moderation tools
- User management system
- Performance metrics

## 📝 API Documentation

### Test Files Included

1. **user-req.http** - User/Reader operations
   - Signup, login, browse blogs, comment

2. **author-req.http** - Author/Writer operations
   - Create, edit, delete posts, view analytics

3. **admin-req.http** - Admin operations
   - Manage users, moderate content, view stats

Use with VS Code REST Client extension or Postman.

## 🚢 Deployment Guide

### Deploy to Vercel

1. **Push to GitHub**: Commit all changes
   ```bash
   git add .
   git commit -m "Week 7 - MERN Bloggy App"
   git push origin main
   ```

2. **Connect to Vercel**: https://vercel.com/import
   - Select GitHub repository
   - Choose project type

3. **Set Environment Variables** in Vercel:
   - `DB_URL`
   - `JWT_SECRET`
   - `CLOUDINARY_NAME`
   - `CLOUDINARY_API_KEY`
   - `CLOUDINARY_API_SECRET`

4. **Deploy**: Click Deploy

Both frontend and backend will deploy automatically with each git push.

## 📚 Prerequisites & Setup

### Required Accounts/Services

1. **MongoDB Atlas** (Free Tier Available)
   - Sign up: https://www.mongodb.com/cloud/atlas
   - Create cluster
   - Get connection string
   - Whitelist your IP

2. **Cloudinary** (Free Tier Available)
   - Sign up: https://cloudinary.com/
   - Get API credentials (name, key, secret)
   - Create upload preset (optional)

3. **Vercel** (Deployment)
   - Sign up: https://vercel.com
   - Connect GitHub account
   - Deploy projects

### Local Development

- Node.js v14+ installed
- npm or yarn package manager
- Code editor (VS Code recommended)
- Git for version control

## 🎓 Advanced Concepts Covered

### Backend Architecture
- MVC (Model-View-Controller) pattern
- Middleware pipeline design
- API versioning strategies
- Error handling hierarchies

### Frontend Architecture
- Smart vs. presentational components
- Custom hooks for logic reuse
- Context for global state
- Protected route components

### Database Design
- Schema relationships
- Indexing for performance
- Data validation at model level
- Transaction handling

### Security Best Practices
- Authentication flow security
- Password hashing algorithms
- Token expiration and refresh
- CORS and CSRF protection

## 🐛 Troubleshooting

### Common Issues

**Issue**: "Cannot find module" errors
```bash
# Solution: Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

**Issue**: MongoDB connection timeouts
- Check connection string format
- Verify IP is whitelisted in MongoDB Atlas
- Test connection string in MongoDB Compass

**Issue**: Cloudinary upload fails
- Verify API credentials are correct
- Check Cloudinary dashboard for usage limits
- Ensure file size is under limit

**Issue**: JWT token invalid
- Check JWT_SECRET matches on backend
- Verify token hasn't expired
- Clear browser cookies and re-login

## 🔗 Resources

- [MongoDB Documentation](https://docs.mongodb.com/)
- [Express.js Guide](https://expressjs.com/)
- [React Hooks Documentation](https://react.dev/reference/react)
- [Vite User Guide](https://vitejs.dev/)
- [JWT Introduction](https://jwt.io/)
- [Cloudinary Documentation](https://cloudinary.com/documentation)

## ✅ Project Checklist

- [ ] Backend server starts without errors
- [ ] Frontend loads and connects to backend
- [ ] User signup/login working
- [ ] Authors can create blog posts
- [ ] Images upload to Cloudinary successfully
- [ ] Role-based access control working
- [ ] Comments system functional
- [ ] Admin panel accessible to admins
- [ ] Responsive design on mobile
- [ ] Deployed on Vercel successfully

## 📊 What You'll Learn

By building this project, you'll understand:

**Full-Stack Development**
- Complete flow from database to UI
- Frontend-backend integration
- Deployment and DevOps basics

**Security**
- User authentication and authorization
- Secure password storage
- Token management

**Scalability**
- API design for growth
- Database optimization
- File storage solutions

**Best Practices**
- Code organization and structure
- Error handling patterns
- Testing strategies

## 🎯 Comparison: Week 6 vs Week 7

| Aspect | Week 6 | Week 7 |
|--------|--------|--------|
| **Complexity** | Beginner | Intermediate |
| **Users** | Single type | Multiple roles |
| **Auth** | Basic | JWT + Secure cookies |
| **Files** | No uploads | Cloud uploads (Cloudinary) |
| **Features** | CRUD basics | Complex workflows |
| **Deployment** | Simple | Production-ready |
| **Learning Focus** | Full-stack basics | Advanced patterns |

## 📄 License

Part of ATP Course - Week 7 Project

## 👨‍💻 Author

- **Student**: Pranayreddy1106
- **Repository**: ATP_24EG105C09
- **Project**: MERN Bloggy App

---

**Last Updated**: May 2026
**Status**: ✅ Complete

**Next Steps**: Deploy to Vercel and share with the community!
