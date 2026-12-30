<div align="center">

# Team Work Platform

### Full-Stack Team Collaboration & Project Management Platform

*Built with FastAPI · SQLAlchemy · JWT · Jinja2 · Vanilla JS*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-CC2927?style=for-the-badge&logo=databricks&logoColor=white)](https://sqlalchemy.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
</div>

---

**Team Work Platform** is a production-ready, full-stack team collaboration platform that combines a RESTful API backend with a rich server-rendered frontend. Designed for engineering teams who need to manage projects, track tasks, collaborate asynchronously, and measure productivity — all in one place.

> Kanban boards · Task dependencies · Time tracking · Analytics · Export to Excel & PDF — served from a single deployable Python process.

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [Frontend Pages](#-frontend-pages)
- [API Reference](#-api-reference)
- [Authentication](#-authentication)
- [Project Structure](#-project-structure)
- [Running Tests](#-running-tests)
- [Contributing](#-contributing)
- [License](#-license)

---

## Overview

Team Work Platform is a **monolithic full-stack application** where a single FastAPI process serves both the REST API and the HTML frontend. The backend exposes a versioned REST API (`/api/v1/...`) consumed by Vanilla JS in server-rendered Jinja2 templates. There is no build step — clone, install, run.

**Who is this for?**
- Small-to-medium engineering teams needing a self-hosted, zero-dependency project tracker
- Developers who want to study a clean FastAPI project with real-world patterns (JWT auth, Alembic migrations, file uploads, PDF/Excel export, notification system)

---

## 📸 Screenshots

### Main Dashboard

![Main Dashboard](screenshots/maindashboard.png)

### Dashboard with Notifications

![Dashboard Notifications](screenshots/maindashboardnotification.png)

### Projects Page

![Projects Page](screenshots/projectspage.png)

### Kanban Board

![Kanban Board](screenshots/kanbanboard.png)

### Analytics Board

![Analytics Board](screenshots/analyticsboard.png)

---

## 🚀 Features

| Category | Highlights |
|----------|-----------|
| **Auth** | JWT Bearer tokens, bcrypt password hashing, role-based access (admin / manager / user) |
| **Teams** | Create teams, unique invite codes, join by code, member role management, invite regeneration |
| **Projects** | Team-scoped projects, access control, pagination |
| **Tasks** | Full CRUD, 4 priority levels, 5 status stages, assignment, due dates, rich filtering & search |
| **Kanban** | Drag-and-drop style Kanban board per project |
| **Comments** | Threaded task comments with edit/delete |
| **Attachments** | File uploads + external URL links per task |
| **Relations** | Parent/child subtasks, blocking dependencies, related tasks — with circular-dependency detection |
| **Time Logs** | Log and review hours spent per task |
| **Notifications** | Auto-triggered on assignment/status change/due-soon; unread count badge; mark-read & clear-all |
| **Analytics** | Team & project-level productivity dashboard |
| **Export** | One-click Excel (pandas + openpyxl) and PDF (ReportLab) export with filters |
| **Docs** | Offline-capable custom Swagger UI at `/docs` |

---

## 🛠️ Tech Stack

### Backend
| Layer | Technology |
|-------|-----------|
| Framework | **FastAPI 0.104.1** (async, OpenAPI 3.1) |
| ORM | **SQLAlchemy 2.0** (declarative models, relationships) |
| Database | **SQLite** (dev) — swappable to PostgreSQL via `DATABASE_URL` |
| Migrations | **Alembic** |
| Auth | **python-jose** (JWT) + **passlib/bcrypt** |
| Validation | **Pydantic v2** (schemas & settings) |
| Templating | **Jinja2 3.1** |
| Export | **pandas + openpyxl** (Excel), **ReportLab** (PDF) |
| Server | **Uvicorn** (ASGI) |

### Frontend
| Layer | Technology |
|-------|-----------|
| Markup | HTML5 (Jinja2 server-rendered) |
| Styling | CSS3 (custom design, no framework dependency) |
| Interactivity | Vanilla JavaScript (Fetch API for all AJAX calls) |
| Icons | FontAwesome / inline SVG |

---

## 🏗️ Architecture

```
Browser
  │
  ├─ GET /login, /dashboard, /kanban …  ──►  Jinja2 Templates (HTML)
  │                                            Vanilla JS ──► Fetch API
  │
  └─ /api/v1/*  ──►  FastAPI Routers  ──►  SQLAlchemy ORM  ──►  SQLite DB
                          │
                      JWT Auth Middleware
```

All HTML pages are served at top-level routes (`/login`, `/dashboard`, `/teams`, etc.) by FastAPI's Jinja2 template engine. The JS in each page calls the REST API on the same origin — no CORS issues, no separate frontend server needed.

---

## ⚡ Quick Start

### Prerequisites
- Python 3.10+
- pip

### 1 — Clone

```bash
git clone https://github.com/mahmoud0x01/Team-Work-platform.git
cd Team-Work-platform
```

### 2 — Virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows
```

### 3 — Install dependencies

```bash
pip install -r requirements.txt
```

### 4 — Configure environment

```bash
cp .env.example .env
# Open .env and set a strong SECRET_KEY
```

### 5 — Run

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

| URL | Description |
|-----|-------------|
| http://localhost:8000/login | App login page |
| http://localhost:8000/dashboard | Main dashboard |
| http://localhost:8000/docs | Interactive API docs (Swagger UI) |
| http://localhost:8000/health | Health check endpoint |

---

## ⚙️ Configuration

All settings are driven by environment variables (or a `.env` file). See `.env.example` for the full list.

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | *(must set)* | JWT signing secret — **change before deploying** |
| `DATABASE_URL` | `sqlite:///./teamwork.db` | SQLAlchemy database URL |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | JWT token lifetime in minutes |
| `APP_ENV` | `development` | `development` \| `production` \| `testing` |

> ⚠️ **Never commit your `.env` file.** It is listed in `.gitignore`.

---

## 🖥️ Frontend Pages

| Route | Page |
|-------|------|
| `/login` | Login |
| `/register` | Registration |
| `/dashboard` | Overview dashboard |
| `/teams` | My teams list |
| `/team-detail` | Team detail & members |
| `/join-team` | Join team via invite code |
| `/projects` | Projects list |
| `/project-detail` | Project detail |
| `/tasks` | Task list with filters |
| `/task-detail` | Full task view (comments, attachments, relations, time logs) |
| `/kanban` | Kanban board |
| `/analytics` | Analytics & productivity charts |

---

## 📚 API Reference

> Full interactive documentation available at **`/docs`** when the server is running.

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/auth/login` | Login — returns JWT token |

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/users/` | Register new user |
| `GET` | `/api/v1/users/me` | Get current user profile |

### Teams
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/teams/` | Create a team |
| `GET` | `/api/v1/teams/` | List all teams |
| `GET` | `/api/v1/teams/my-teams` | List current user's teams |
| `GET` | `/api/v1/teams/{id}` | Get team by ID |
| `POST` | `/api/v1/teams/join` | Join team by ID |
| `POST` | `/api/v1/teams/join-by-code` | Join team via invite code |
| `GET` | `/api/v1/teams/{id}/members` | List team members |
| `PATCH` | `/api/v1/teams/{id}/members/{uid}/role` | Update member role |
| `POST` | `/api/v1/teams/{id}/regenerate-invite` | Regenerate invite code |

### Projects
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/projects/` | Create a project |
| `GET` | `/api/v1/projects/` | List accessible projects |
| `GET` | `/api/v1/projects/{id}` | Get project by ID |

### Tasks
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/tasks/` | Create a task |
| `GET` | `/api/v1/tasks/` | List tasks (filters: project, status, priority, assignee) |
| `GET` | `/api/v1/tasks/my-tasks` | Tasks assigned to me |
| `GET` | `/api/v1/tasks/created-by-me` | Tasks I created |
| `GET` | `/api/v1/tasks/{id}` | Get task details |
| `PUT` | `/api/v1/tasks/{id}` | Update task |
| `DELETE` | `/api/v1/tasks/{id}` | Delete task |

### Task Comments
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/tasks/{id}/comments` | Add comment |
| `GET` | `/api/v1/tasks/{id}/comments` | Get comments |
| `PUT` | `/api/v1/tasks/comments/{id}` | Edit comment |
| `DELETE` | `/api/v1/tasks/comments/{id}` | Delete comment |

### Task Attachments
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/tasks/{id}/attachments/upload` | Upload file |
| `POST` | `/api/v1/tasks/{id}/attachments/link` | Add URL link |
| `GET` | `/api/v1/tasks/{id}/attachments` | List attachments |
| `DELETE` | `/api/v1/tasks/attachments/{id}` | Delete attachment |

### Task Relations
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/tasks/{id}/relations` | Create relation |
| `GET` | `/api/v1/tasks/{id}/relations` | List relations |
| `DELETE` | `/api/v1/tasks/{id}/relations/{target_id}` | Remove relation |
| `GET` | `/api/v1/tasks/{id}/subtasks` | Get subtasks |
| `GET` | `/api/v1/tasks/{id}/blocked-tasks` | Get blocked tasks |
| `GET` | `/api/v1/tasks/{id}/dependencies` | Get dependencies |

### Time Logs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/tasks/{id}/time-logs` | Log time |
| `GET` | `/api/v1/tasks/{id}/time-logs` | Get time logs |
| `DELETE` | `/api/v1/tasks/time-logs/{id}` | Delete time log |

### Export
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/tasks/export/excel` | Export tasks to `.xlsx` |
| `GET` | `/api/v1/tasks/export/pdf` | Export tasks to `.pdf` |

### Notifications
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/notifications/` | Get notifications |
| `GET` | `/api/v1/notifications/unread-count` | Unread count |
| `PATCH` | `/api/v1/notifications/{id}/read` | Mark as read |
| `DELETE` | `/api/v1/notifications/{id}` | Delete notification |
| `DELETE` | `/api/v1/notifications/` | Clear all notifications |

### Statistics
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/tasks/member/{user_id}/task-count` | Task count per member |

---

## 🔐 Authentication

All protected endpoints require a JWT Bearer token in the `Authorization` header:

```
Authorization: Bearer <your_jwt_token>
```

**Login example:**

```bash
curl -X POST "http://localhost:8000/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "yourpassword"}'
```

Response:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

**Authenticated request example:**

```bash
curl -X GET "http://localhost:8000/api/v1/users/me" \
  -H "Authorization: Bearer <your_jwt_token>"
```

---

## 📁 Project Structure

```
team_work_api/
├── .github/
│   ├── workflows/
│   │   └── ci.yml                  # GitHub Actions CI (test + lint)
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── app/
│   ├── core/
│   │   ├── config.py               # Pydantic settings (.env support)
│   │   ├── database.py             # SQLAlchemy engine & session
│   │   ├── dependencies.py         # FastAPI JWT auth dependencies
│   │   └── security.py             # JWT encode/decode, password hashing
│   ├── models/
│   │   ├── user.py                 # User, UserRole
│   │   ├── team.py                 # Team, TeamMember
│   │   ├── project.py              # Project
│   │   ├── task.py                 # Task, TaskComment, TaskAttachment, task_relationships
│   │   ├── notification.py         # Notification, NotificationType
│   │   └── timelog.py              # TimeLog
│   ├── routers/
│   │   ├── auth.py                 # POST /auth/login
│   │   ├── users.py                # User registration & profile
│   │   ├── teams.py                # Team CRUD & membership
│   │   ├── projects.py             # Project CRUD
│   │   ├── tasks.py                # Task CRUD + comments/attachments/relations/timelogs/export
│   │   ├── notifications.py        # Notification management
│   │   └── frontend.py             # Jinja2 HTML page routes
│   ├── schemas/
│   │   ├── auth.py                 # LoginRequest, Token
│   │   ├── user.py                 # UserCreate, UserResponse
│   │   ├── team.py                 # TeamCreate, TeamResponse, JoinTeamRequest
│   │   ├── project.py              # ProjectCreate, ProjectResponse
│   │   ├── task.py                 # Task*, TaskComment*, TaskAttachment*, TaskRelation*
│   │   ├── notification.py         # NotificationResponse
│   │   └── timelog.py              # TimeLogCreate, TimeLogResponse
│   └── templates/                  # Jinja2 HTML templates (full-stack frontend)
│       ├── base.html
│       ├── login.html
│       ├── register.html
│       ├── dashboard.html
│       ├── teams.html / team-detail.html / join-team.html
│       ├── projects.html / project-detail.html
│       ├── tasks.html / task-detail.html
│       ├── kanban.html
│       └── analytics.html
├── alembic/                        # Database migrations
├── static/
│   └── swagger-ui/                 # Locally hosted Swagger UI assets
├── uploads/
│   └── .gitkeep                    # Task attachment uploads (git-ignored)
├── main.py                         # Application entry point
├── requirements.txt                # Python dependencies
├── .env.example                    # Environment variable template
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

---

## 🧪 Running Tests

```bash
# Activate virtual environment first
source .venv/bin/activate

# Run the test suite
pytest test_api_functionality.py -v
```

See [`TESTING_GUIDE.md`](TESTING_GUIDE.md) for detailed testing instructions and manual test scenarios.

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the full workflow including branching strategy, commit conventions, and the PR process.

**Quick steps:**
1. Fork the repo and create a branch from `develop`
2. Make your changes and add/update tests
3. Ensure `pytest test_api_functionality.py -v` passes
4. Open a Pull Request against `develop`

---

## 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of notable changes.

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built with passion using **FastAPI** · **SQLAlchemy** · **Python**

*If this project helped you, consider giving it a ⭐ on GitHub*

</div>
