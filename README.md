# Task Manager

A full-stack task management application built with the MERN stack.

## Live Demo
https://task-manager-frontend-1o56.vercel.app

## Features
- User registration and login with JWT authentication
- Create, update and delete tasks
- Track task status — Pending, In Progress, Completed
- Secure password encryption with bcrypt
- Protected routes — each user sees only their own tasks

## Tech Stack
**Frontend:** React.js, Axios, React Router
**Backend:** Node.js, Express.js
**Database:** MongoDB Atlas
**Auth:** JWT + bcrypt
**Deployment:** Vercel (frontend) + Render (backend)

## Setup Instructions
1. Clone the repo
2. cd backend && npm install
3. Create .env file with MONGO_URI and JWT_SECRET
4. npm run dev
5. cd frontend && npm install && npm start
