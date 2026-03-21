# Contributing to TeamWork

Thank you for your interest in contributing! This document outlines the process for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Branching Strategy](#branching-strategy)
- [Commit Convention](#commit-convention)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)

---

## Code of Conduct

Be respectful, inclusive, and constructive. Harassment or abusive behavior of any kind will not be tolerated.

---

## Getting Started

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/your-username/team_work_api.git
   cd team_work_api
   ```
3. **Add upstream** remote:
   ```bash
   git remote add upstream https://github.com/original-owner/team_work_api.git
   ```

---

## Development Setup

```bash
# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt

# Copy environment file
cp .env.example .env
# Edit .env and set your SECRET_KEY

# Run the development server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Visit http://localhost:8000/docs to explore the API.

---

## Branching Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Stable, production-ready code |
| `develop` | Integration branch for features |
| `feature/<name>` | New features |
| `fix/<name>` | Bug fixes |
| `chore/<name>` | Maintenance (deps, docs, refactors) |

Always branch off `develop`, not `main`.

---

## Commit Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(scope): short description

[optional body]
[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Examples:**
```
feat(tasks): add bulk status update endpoint
fix(auth): handle expired token gracefully
docs(readme): update setup instructions
```

---

## Pull Request Process

1. Sync with upstream before opening a PR:
   ```bash
   git fetch upstream
   git rebase upstream/develop
   ```
2. Make sure your code passes all existing tests:
   ```bash
   pytest test_api_functionality.py -v
   ```
3. Update documentation if your change affects the API or configuration.
4. Open a PR against the `develop` branch with a clear title and description.
5. Link any related issues using `Closes #<issue-number>`.

A maintainer will review your PR within a few business days.

---

## Reporting Bugs

Use the **Bug Report** issue template. Please include:
- Steps to reproduce
- Expected vs actual behaviour
- Environment (OS, Python version, etc.)
- Relevant logs or screenshots

---

## Suggesting Features

Use the **Feature Request** issue template. Describe:
- The problem you are trying to solve
- Your proposed solution
- Any alternatives you considered

---

*Thank you for making TeamWork better!*
