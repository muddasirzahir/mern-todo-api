# MERN Todo API

A simple REST API for a todo application built with **Node.js, Express, and MongoDB (Mongoose)**.

## Features

- Full CRUD operations for todos (`GET`, `POST`, `PUT`, `DELETE`)
- MongoDB persistence with Mongoose schemas & timestamps
- CORS enabled for frontend integration
- Environment-based config via `.env`

## Getting Started

```bash
npm install
cp .env.example .env   # add your MONGO_URI
npm run dev
```

Server runs on `http://localhost:5000`.

## API Endpoints

| Method | Route           | Description        |
| ------ | --------------- | ------------------ |
| GET    | `/api/todos`    | List all todos     |
| POST   | `/api/todos`    | Create a todo      |
| PUT    | `/api/todos/:id`| Update a todo      |
| DELETE | `/api/todos/:id`| Delete a todo      |
| GET    | `/api/health`   | Health check       |
