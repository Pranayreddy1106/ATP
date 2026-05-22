# Week 6 - Frontend Application

This is the frontend for the Employee Demo App project, built with **React** using **Vite** as the build tool.

## 📋 Overview

The frontend provides a modern, interactive user interface for the Employee Demo App. It communicates with the backend server to fetch and display employee data, allowing users to perform CRUD operations.

## 🏗️ Folder Structure

```
frontend/
├── src/                    # React source code
│   ├── components/        # Reusable React components
│   ├── pages/            # Page components
│   ├── App.jsx           # Main App component
│   └── main.jsx          # Entry point
├── public/               # Static assets
├── .gitignore            # Git ignore file
├── index.html            # HTML entry point
├── package.json          # Project dependencies and scripts
├── vite.config.js        # Vite configuration
├── eslint.config.js      # ESLint configuration
└── vercel.json           # Deployment configuration for Vercel
```

## 🛠️ Key Components

### Source Directory (`src/`)
- **components/**: Reusable React components for UI elements
- **pages/**: Full-page components for different routes
- **App.jsx**: Root component with routing setup
- **main.jsx**: Application entry point that mounts React app to DOM

### Build Configuration
- **vite.config.js**: Vite bundler configuration for fast development and optimized builds
- **eslint.config.js**: Code quality and style guidelines

### Static Assets (`public/`)
- Images, icons, and other static files
- Served directly without processing

## 🚀 Getting Started

### Prerequisites
- Node.js installed
- Backend server running on `http://localhost:3000`

### Installation

1. Navigate to the frontend folder:
   ```bash
   cd Week_6/frontend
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

- **react**: UI library for building components
- **react-router-dom**: Client-side routing
- **axios**: HTTP client for API requests
- **react-hook-form**: Form state management
- **tailwindcss**: Utility-first CSS framework
- **@tailwindcss/vite**: Vite plugin for Tailwind CSS

## 💻 Available Scripts

- `npm run dev`: Start development server
- `npm run build`: Build for production
- `npm run preview`: Preview production build locally
- `npm run lint`: Run ESLint to check code quality

## 🎨 Styling

The project uses **Tailwind CSS** for utility-first styling. Customize styles by modifying Tailwind configuration.

## 🔗 API Communication

The frontend communicates with the backend using **axios** for HTTP requests. Base URL should be configured to match your backend server address.

## 🚢 Deployment

The `vercel.json` file enables deployment on Vercel. The frontend can be easily deployed for production use.

**Deployment Link**: [https://emp-app-frontend-v2.vercel.app/](https://emp-app-frontend-v2.vercel.app/)

## 📚 Tech Stack

- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **Language**: JavaScript (ES6+) / JSX

## 🎯 Features

- Responsive design for all screen sizes
- Real-time data synchronization with backend
- Form validation using react-hook-form
- Smooth routing between pages
- Modern UI with Tailwind CSS

---

**Language Composition**: JavaScript (85%), HTML (10.2%), CSS (4.8%)
