# Changelog

All notable changes to **TeamWork** are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2024-12-01

### Added
- **User Management** — registration, JWT login, profile management with role support (admin / manager / user)
- **Team Collaboration** — create teams, generate invite codes, join via code, member role management (admin/manager/member)
- **Project Management** — create and list projects scoped to teams
- **Task Management** — full CRUD with priority levels, status tracking, assignment, due dates, filtering and search
- **Kanban Board** — visual task board with drag-and-drop status columns
- **Task Comments** — threaded comments with edit/delete support
- **Task Attachments** — file uploads and external URL attachments
- **Task Relations** — parent/child subtasks, blocking dependencies, related task links with circular-dependency detection
- **Time Logging** — log and track hours spent per task
- **Notifications** — automatic notifications for assignments, status changes, and due-soon alerts with unread count tracking
- **Analytics Dashboard** — team and project-level productivity analytics
- **Export** — Excel (pandas + openpyxl) and PDF (ReportLab) exports with filters
- **Full-Stack UI** — server-rendered Jinja2 HTML frontend (login, register, dashboard, teams, projects, kanban, tasks, analytics)
- **Custom Swagger UI** — locally hosted, offline-capable API documentation at `/docs`
- **Alembic Migrations** — database schema versioning
- **JWT Bearer Authentication** across all protected endpoints

---

## [Unreleased]

### Planned
- WebSocket real-time notifications
- PostgreSQL production support
- Docker + Docker Compose setup
- OAuth2 social login (Google, GitHub)
- Email notifications
- Rate limiting middleware
- Comprehensive test coverage with pytest
