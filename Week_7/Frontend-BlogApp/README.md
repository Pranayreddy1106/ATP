# Week 7 - Frontend Blog App

This is the frontend for the MERN Blog Application, built with **React** using **Vite** as the build tool. It provides a modern, interactive interface for users to read, create, and manage blog posts.

## 📋 Overview

The frontend delivers a complete blogging experience with distinct user roles. Readers can browse and comment on posts, authors can create and edit their content, and admins have moderation capabilities. All data syncs in real-time with the backend server.

## 🏗️ Folder Structure

```
Frontend-BlogApp/
├── src/
│   ├── components/         # Reusable React components
│   │   ├── Header.jsx     # Navigation header
│   │   ├── BlogCard.jsx   # Blog post card
│   │   ├── LoginForm.jsx  # Authentication form
│   │   └── ...            # Other components
│   ├── pages/             # Full page components
│   │   ├── Home.jsx       # Home page
│   │   ├── BlogDetail.jsx # Single blog post view
│   │   ├── Dashboard.jsx  # Author dashboard
│   │   └── ...            # Other pages
│   ├── stores/            # State management (Zustand/Redux)
│   ├── App.jsx            # Main App component with routes
│   └── main.jsx           # Entry point
├── public/                # Static assets (images, icons)
├── index.html             # HTML entry point
├── package.json           # Dependencies and scripts
├── vite.config.js         # Vite bundler configuration
├── eslint.config.js       # Code style rules
├── replace.js             # Build utility
└── vercel.json            # Deployment configuration
```

## 🛠️ Key Components

### Components Directory (`src/components/`)
- **Header**: Navigation bar with user authentication status
- **BlogCard**: Reusable card displaying blog post preview
- **LoginForm**: User/Author/Admin login modal
- **EditorForm**: Rich text editor for creating posts
- **CommentSection**: Display and submit comments
- Other UI components

### Pages Directory (`src/pages/`)
- **Home**: Browse all published blog posts
- **BlogDetail**: Full blog post view with comments
- **Dashboard**: Author workspace to manage posts
- **Profile**: User profile and settings
- **AdminPanel**: Moderation and user management

### State Management (`src/stores/`)
- **Auth Store**: Current user and authentication state
- **Blog Store**: Blog posts and comments data
- **UI Store**: Theme, notifications, UI state

## 🚀 Getting Started

### Prerequisites
- Node.js installed
- Backend server running on `http://localhost:5000`

### Installation

1. Navigate to the frontend folder:
   ```bash
   cd Week_7/Frontend-BlogApp
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

The application will run on `http://localhost:5173`

## 📦 Dependencies

- **react**: Core UI library
- **react-router-dom**: Client-side routing
- **axios**: HTTP client for API calls
- **react-hook-form**: Form state management
- **tailwindcss**: Utility-first CSS framework
- **@tailwindcss/vite**: Vite integration for Tailwind
- **zustand/redux**: State management (choose based on setup)
- **react-quill**: Rich text editor
- **date-fns**: Date formatting utilities

## 💻 Available Scripts

- `npm run dev`: Start development server with hot reload
- `npm run build`: Build optimized production bundle
- `npm run preview`: Preview production build locally
- `npm run lint`: Check code quality with ESLint

## 🔐 Authentication Flow

1. **User Signup/Login**: Submit credentials to backend
2. **JWT Token**: Receive JWT token stored in secure cookie
3. **Protected Routes**: Middleware checks authentication before rendering pages
4. **Role-Based UI**: Different interfaces for User, Author, Admin roles
5. **Logout**: Clear authentication state and token

## 👥 User Roles & Features

### Readers (Users)
- Browse all published blog posts
- Read full blog content
- Comment on posts
- View author profiles
- Like/bookmark posts

### Authors
- Create new blog posts with rich text editor
- Edit and delete their own posts
- Save drafts before publishing
- View post analytics
- Respond to comments

### Admins
- Access moderation panel
- Remove inappropriate posts/comments
- Manage user accounts
- View system analytics

## 🎨 Styling & UI

- **Tailwind CSS**: Utility-first CSS for responsive design
- **Responsive**: Mobile-first, works on all screen sizes
- **Dark Mode**: Toggle between light/dark themes
- **Accessibility**: WCAG compliant components

## 🖼️ Rich Text Editor

- **React Quill**: Integrated rich text editor for creating blog posts
- **Formatting**: Bold, italic, lists, links, images, code blocks
- **Preview Mode**: See formatted content before publishing

## 🔗 API Communication

Communicates with backend via axios:
- Base URL: `http://localhost:5000/api`
- JWT token sent in Authorization header
- Automatic error handling and user feedback

## 📊 State Management

Uses centralized state management for:
- Current authenticated user
- Blog posts and filter state
- User notifications
- UI theme preferences

## 🚢 Deployment

Deployed on **Vercel** with automatic deployment on git push. Configure environment variables in Vercel dashboard.

## 📱 Features

- ✅ User authentication with JWT tokens
- ✅ Three distinct user roles (User, Author, Admin)
- ✅ Create, edit, delete blog posts
- ✅ Rich text editor for content creation
- ✅ Real-time comments system
- ✅ Search and filter functionality
- ✅ User profiles and author pages
- ✅ Responsive mobile design
- ✅ Dark/Light theme support
- ✅ Admin moderation panel

## 📚 Tech Stack

- **Framework**: React 18
- **Build Tool**: Vite (fast bundler)
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **State Management**: Zustand or Redux
- **Editor**: React Quill
- **Language**: JavaScript (ES6+) / JSX

## 🎯 Component Architecture

- **Smart Components**: Handle state and logic
- **Presentational Components**: Focused on UI rendering
- **Custom Hooks**: Reusable stateful logic
- **Context API**: For shared global state

## 🔧 Configuration Files

- **vite.config.js**: Build tool settings
- **eslint.config.js**: Code quality rules
- **tailwind.config.js**: Tailwind CSS customization
- **vercel.json**: Deployment configuration

---

**Language Composition**: JavaScript (85%), HTML (10.2%), CSS (4.8%)
