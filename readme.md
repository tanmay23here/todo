# Todo List App

> A full-stack containerized Todo List application built with React, Node.js, and PostgreSQL — managed entirely with Docker Compose.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Docker Commands](#docker-commands)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

A simple yet production-ready **Todo List** application featuring:

-  Create, read, update, and delete todos
-  Mark todos as complete / incomplete
-  Categorize todos with labels
-  Filter by status (All / Active / Completed)
-  Persistent storage with PostgreSQL
-  RESTful API backend
-  Fully Dockerized — one command to run everything

---

## Tech Stack

| Layer     | Technology          |
|-----------|---------------------|
| Frontend  | React + Vite        |
| Backend   | Node.js + Express   |
| Database  | PostgreSQL 15       |
| Cache     | Redis               |
| Proxy     | Nginx               |
| Container | Docker + Compose    |

---

## Prerequisites

Before you begin, ensure you have the following installed:

- [Docker](https://docs.docker.com/get-docker/) `>= 24.x`
- [Docker Compose](https://docs.docker.com/compose/install/) `>= 2.x`

---

## Project Structure

```
todo-app/
├── .env.example                  # Example environment variables
├── .dockerignore                 # Files excluded from Docker build context
├── docker-compose.yml            # Base Compose configuration
├── docker-compose.dev.yml        # Development overrides (hot reload, debug)
├── docker-compose.prod.yml       # Production overrides (optimized builds)
│
├── frontend/                     # React frontend
│   ├── Dockerfile
│   ├── vite.config.js
│   ├── package.json
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── components/
│       │   ├── TodoList.jsx      # Renders list of todos
│       │   ├── TodoItem.jsx      # Single todo row with actions
│       │   ├── TodoForm.jsx      # Add / edit todo form
│       │   └── FilterBar.jsx     # All / Active / Completed filter
│       └── services/
│           └── api.js            # Axios API client
│
├── backend/                      # Express REST API
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── index.js              # Entry point
│       ├── routes/
│       │   └── todos.js          # Todo CRUD routes
│       ├── controllers/
│       │   └── todoController.js
│       ├── models/
│       │   └── todo.js           # Sequelize / pg model
│       └── middleware/
│           └── errorHandler.js
│
├── nginx/                        # Reverse proxy
│   ├── Dockerfile
│   └── nginx.conf                # Routes /api → backend, / → frontend
│
├── db/                           # Database setup
│   └── init.sql                  # Initial schema + seed data
│
└── scripts/                      # Utility scripts
    ├── start.sh                  # Start all services
    └── seed.sh                   # Seed database with sample todos
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/todo-app.git
cd todo-app
```

### 2. Set up environment variables

```bash
cp .env.example .env
# Open .env and fill in your values (especially DB_PASSWORD)
```

### 3. Build and start all containers

```bash
docker compose up --build
```

Once running, open your browser at:

- **App** → `http://localhost:80`
- **API** → `http://localhost:3001/api/todos`

---

## Environment Variables

| Variable          | Description                        | Default        |
|-------------------|------------------------------------|----------------|
| `FRONTEND_PORT`   | Port for the React dev server      | `5173`         |
| `BACKEND_PORT`    | Port for the Express API           | `3001`         |
| `DB_HOST`         | PostgreSQL container hostname      | `db`           |
| `DB_PORT`         | PostgreSQL port                    | `5432`         |
| `DB_NAME`         | Database name                      | `tododb`       |
| `DB_USER`         | Database user                      | `todo_user`    |
| `DB_PASSWORD`     | Database password                  | *(required)*   |
| `REDIS_HOST`      | Redis container hostname           | `redis`        |
| `REDIS_PORT`      | Redis port                         | `6379`         |
| `NODE_ENV`        | App environment                    | `development`  |
| `JWT_SECRET`      | Secret for auth tokens (if used)   | *(required)*   |

> ⚠️ Never commit your `.env` file to version control.

---

## Usage

### Development (with hot reload)

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

Changes to `frontend/src` and `backend/src` will reflect instantly without rebuilding.

### Production

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Run database migrations / seed

```bash
docker compose exec backend node src/migrate.js
bash scripts/seed.sh
```

---

## API Endpoints

Base URL: `http://localhost:3001/api`

| Method   | Endpoint          | Description                  |
|----------|-------------------|------------------------------|
| `GET`    | `/todos`          | Get all todos                |
| `GET`    | `/todos/:id`      | Get a single todo            |
| `POST`   | `/todos`          | Create a new todo            |
| `PUT`    | `/todos/:id`      | Update a todo                |
| `PATCH`  | `/todos/:id/done` | Toggle completion status     |
| `DELETE` | `/todos/:id`      | Delete a todo                |

**Example — Create a todo:**

```bash
curl -X POST http://localhost:3001/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries", "category": "personal"}'
```

---

## Docker Commands

| Command                                  | Description                          |
|------------------------------------------|--------------------------------------|
| `docker compose up --build`              | Build images and start all services  |
| `docker compose down`                    | Stop and remove containers           |
| `docker compose down -v`                 | Also remove volumes (wipes DB)       |
| `docker compose logs -f backend`         | Follow backend logs                  |
| `docker compose logs -f frontend`        | Follow frontend logs                 |
| `docker compose exec backend sh`         | Shell into the backend container     |
| `docker compose exec db psql -U todo_user -d tododb` | Open PostgreSQL shell |
| `docker compose ps`                      | List all running containers          |
| `docker compose restart backend`         | Restart only the backend service     |

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/add-due-dates`)
3. Commit your changes (`git commit -m 'feat: add due date support'`)
4. Push to the branch (`git push origin feature/add-due-dates`)
5. Open a Pull Request

Please follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.

---

## License

This project is licensed under the [MIT License](LICENSE).