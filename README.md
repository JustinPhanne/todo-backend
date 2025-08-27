# To-Do Backend (Node.js + Express + MongoDB)

## Overview
This is the backend service for the To-Do application.  
It provides a REST API to create, read, update, and delete tasks stored in MongoDB.

## Tech Stack
- Node.js
- Express.js
- MongoDB Atlas + Mongoose
- CORS enabled for frontend connection

## Routes
- `GET /` → Health check
- `GET /tasks` → List all tasks
- `POST /tasks` → Add new task
- `PUT /tasks/:id` → Update task completion
- `DELETE /tasks/:id` → Delete a task

## Setup
1. Clone repo  
2. Install dependencies:  
   ```bash
   npm install
