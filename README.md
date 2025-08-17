# 🚀 Project Dashboard

A role-based project management dashboard with authentication,
reporting, and Kanban board functionality. Built with **React**,
**Material UI**, and modern tooling for performance, scalability, and
clean development workflows.

------------------------------------------------------------------------

## 📦 Installation

Make sure you have **Node.js** and **npm** installed.

``` bash
# Install dependencies
npm install
```

------------------------------------------------------------------------

## ▶️ Development

``` bash
# Start development server
npm run dev
```

------------------------------------------------------------------------

## 🏗 Build

``` bash
# Build for production
npm run build
```

------------------------------------------------------------------------

## ✅ Testing

``` bash
# Run unit and component tests
npm test
```

------------------------------------------------------------------------

## 📁 Project Structure

    src/
    ├── components/         # Shared components (Sidebar, RequireRole, etc.)
    ├── context/            # Authentication and user context
    ├── features/
    │   ├── dashboard/      # Dashboard modules (User Mgmt, Profile, Reports, etc.)
    │   └── projects/       # Kanban board

------------------------------------------------------------------------

## 🌐 Libraries Used

-   **React** --- UI framework\
-   **react-router-dom** --- Routing & navigation\
-   **@mui/material** --- Material UI for responsive design\
-   **@mui/icons-material** --- Icons for Material UI\
-   **react-hook-form** --- Form handling & validation\
-   **recharts** --- Charting & analytics\
-   **axios** --- API/data fetching\
-   **redux-toolkit** (optional) --- State management\
-   **jest** --- Testing framework\
-   **@testing-library/react** --- Component testing utilities\
-   **eslint** --- Code linting\
-   **prettier** --- Code formatting\
-   **webpack/vite** --- Build tool\
-   **vercel / netlify-cli** --- Deployment tools

------------------------------------------------------------------------

## 💡 Features

-   🔒 **Protected Routes** by role (Admin / Manager / Employee)\
-   🔑 **Authentication** (Login, Logout, Password Change)\
-   👥 **User Management** (CRUD for user list)\
-   📌 **Project & Task Management** (CRUD, Kanban with drag & drop)\
-   📰 **Recent Activity Feed**\
-   🔔 **Notifications** (real-time via WebSockets / polling)\
-   🎨 **Responsive UI & Theme Switcher** (Light/Dark)\
-   📊 **Reporting & Analytics** (Charts for tasks, productivity,
    project status)\
-   👤 **Profile Management** (view & edit)\
-   ⚠️ **Error Handling** on forms & API actions

------------------------------------------------------------------------

## 🛠 Setup Notes

-   Requires **Node.js** and **npm** installed\
-   Configure `.env` file for backend API endpoints if required\
-   All feature modules & components are **fully modular and reusable**

------------------------------------------------------------------------

## 🚀 Deployment

You can deploy easily using **Vercel** or **Netlify**:

``` bash
# For Vercel
vercel:
https://enterprise-work-management-2.vercel.app
