# Week 6 - Employee Demo App

## 📋 Project Overview

**Week 6** focuses on building a complete full-stack web application using the **MERN stack** (MongoDB, Express, React, Node.js). The Employee Demo App is a comprehensive project that demonstrates how frontend and backend work together seamlessly.

This is a production-ready application showcasing modern web development practices with a React-based UI, Express API server, and MongoDB database integration.

## 🎯 Learning Objectives

By completing this project, you will learn:
- ✅ Setting up a full-stack development environment
- ✅ Building REST APIs with Express.js
- ✅ Creating interactive React components with Vite
- ✅ Database design and MongoDB operations
- ✅ Client-server communication with Axios
- ✅ Form handling with react-hook-form
- ✅ Styling with Tailwind CSS
- ✅ Deployment on Vercel
- ✅ Running frontend and backend simultaneously with concurrently

## 🏗️ Project Structure

```
Week_6/
├── backend/                    # Node.js + Express server
│   ├── API/                   # REST API endpoints
│   ├── models/                # MongoDB schemas
│   ├── package.json
│   ├── server.js              # Server entry point
│   └── vercel.json            # Deployment config
├── frontend/                  # React + Vite application
│   ├── src/                   # React components and pages
│   ├── public/                # Static assets
│   ├── package.json
│   ├── vite.config.js
│   ├── vercel.json            # Deployment config
│   └── index.html
├── package.json               # Root dependencies
├── eslint.config.js           # Code style rules
├── vite.config.js             # Frontend build config
├── index.html                 # Main HTML
├── req.http                   # API test requests
└── README.md                  # This file
```

## 🚀 Quick Start Guide

### Option 1: Simultaneous Execution (Recommended)

Run both frontend and backend with a single command:

```bash
# From Week_6 directory
npm install concurrently --save-dev

# Add this to package.json scripts:
"dev": "concurrently \"cd backend && node server.js\" \"cd frontend && npm run dev\""

# Run both:
npm run dev
```

**Access the application:**
- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3000`

### Option 2: Manual Setup (For Learning)

#### Start Backend
```bash
cd backend
npm install
# Create .env file with PORT and DB_URL
node server.js
```
Backend runs on `http://localhost:3000`

#### Start Frontend (New Terminal)
```bash
cd frontend
npm install
npm run dev
```
Frontend runs on `http://localhost:5173`

## 📂 Subdirectories

### Backend (`./backend/`)
Complete backend server implementation with:
- Express.js REST API
- MongoDB integration via Mongoose
- Route handlers for CRUD operations
- Database models for data structure

**Details**: See [Backend README](./backend/README.md)

### Frontend (`./frontend/`)
Interactive React user interface featuring:
- Vite for lightning-fast development
- Responsive design with Tailwind CSS
- React Router for navigation
- Form handling with react-hook-form
- HTTP requests with Axios

**Details**: See [Frontend README](./frontend/README.md)

## 🛠️ Technology Stack

| Layer | Technologies |
|-------|---------------|
| **Frontend** | React 18, Vite, Tailwind CSS, React Router, Axios |
| **Backend** | Node.js, Express.js, MongoDB, Mongoose |
| **Authentication** | JWT (JSON Web Tokens) |
| **Deployment** | Vercel (Frontend & Backend) |
| **Build Tools** | Vite, ESLint, npm |

## 📊 Repository Statistics

- **Primary Language**: JavaScript (85%)
- **Markup**: HTML (10.2%)
- **Styling**: CSS (4.8%)

## 🔗 Live Deployment

**Frontend**: [https://emp-app-frontend-v2.vercel.app/](https://emp-app-frontend-v2.vercel.app/)

## 📝 API Testing

Use the provided `req.http` file with:
- VS Code REST Client extension
- Postman
- Insomnia

Sample requests included for all common operations.

## 🎓 Key Concepts Covered

### Frontend Development
- React Hooks (useState, useEffect, useContext)
- Component composition and reusability
- State management basics
- Responsive design patterns
- Form validation

### Backend Development
- RESTful API design
- HTTP methods (GET, POST, PUT, DELETE)
- Middleware implementation
- Database operations (CRUD)
- Error handling

### Full-Stack Integration
- Client-server communication
- Environment configuration
- Deployment strategies
- Development vs. production builds

## 📚 Prerequisites

Before starting, ensure you have:
- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- **Git** (for version control)
- **MongoDB** account (Atlas for cloud) - [Sign up](https://www.mongodb.com/cloud/atlas)
- **Code Editor** (VS Code recommended)

## 🚢 Deployment Guide

### Deploy Backend (Node.js Server)

1. Push code to GitHub
2. Connect repository to Vercel
3. Set environment variables:
   - `PORT`
   - `DB_URL` (MongoDB connection string)
4. Deploy

### Deploy Frontend (React App)

1. Push code to GitHub
2. Connect repository to Vercel
3. Configure build settings (usually automatic with Vite)
4. Deploy

Both are automatically redeployed on git push to main branch.

## 🐛 Troubleshooting

### Common Issues

**CORS Errors**
- Ensure backend is running
- Check CORS configuration in Express
- Verify frontend API URL matches backend

**MongoDB Connection Issues**
- Verify connection string in `.env`
- Check IP whitelist in MongoDB Atlas
- Ensure network connection is stable

**Port Already in Use**
- Kill process: `lsof -ti:3000 | xargs kill -9` (port 3000)
- Or change port in `.env`

**Module Not Found**
- Run `npm install` in respective directory
- Clear node_modules: `rm -rf node_modules && npm install`

## 📖 Learning Resources

- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com/)
- [MongoDB Manual](https://docs.mongodb.com/manual/)
- [Vite Documentation](https://vitejs.dev/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)

## ✅ Project Checklist

- [ ] Backend server running successfully
- [ ] Frontend loads without errors
- [ ] Can create employee records
- [ ] Can read/fetch employee data
- [ ] Can update employee information
- [ ] Can delete employee records
- [ ] Frontend communicates with backend
- [ ] All styling looks responsive
- [ ] Deployed on Vercel

## 🤝 Contributing

For improvements or bug fixes:
1. Create a new branch
2. Make changes
3. Test thoroughly
4. Commit with clear messages
5. Push and create a pull request

## 📄 License

This project is part of ATP Course - Week 6 Assignment

## 👨‍💻 Author

- **Student**: Pranayreddy1106
- **Repository**: ATP_24EG105C09
- **Submission**: Week 6 Project

---

**Last Updated**: May 2026
**Status**: ✅ Complete
