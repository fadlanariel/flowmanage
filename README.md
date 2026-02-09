# FlowManage

FlowManage is a project and task management web application.  
This repository contains the **frontend** implementation built with **React + Vite**, focusing on clean architecture, API-driven state, and a polished user experience.

---

## ✨ Features

### Authentication
- Login & Register pages
- JWT-based authentication
- Token persistence using `localStorage`
- Protected routes with auth guards
- Automatic redirect handling on refresh

### Projects
- View project list with pagination
- Create new projects via modal form
- Edit projects in modal
- Delete projects with confirmation dialog
- Navigate to project detail page

### Tasks
- View tasks per project (paginated)
- Create tasks (default status: `TODO`)
- Edit tasks (title, description, status)
- Delete tasks with confirmation modal
- Task statuses:
  - `TODO` (red)
  - `DOING` (yellow)
  - `DONE` (green)

### UI / UX
- Responsive layout
- Global navbar (auth-aware)
- Modal-based create/edit flows
- Loading states, empty states, error handling
- Consistent design across pages

---

## 🧪 Notes & Design Decisions

- No UI framework (Tailwind, MUI, etc.) used — all styles are handcrafted
- Modals are implemented using pure CSS + React state
- API integration is centralized via Axios
- Strict TypeScript typing for safer refactors
- Designed to mirror real-world SaaS patterns

---

## 🔮 Planned Improvements

- Refresh token support
- Form validation feedback
- Toast notifications
- Accessibility improvements
- Deployment (Docker / Vercel / Nginx)

---

## 📄 License

This project is for learning, portfolio, and demonstration purposes.