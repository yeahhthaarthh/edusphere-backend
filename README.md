# EduSphere Backend

Python/FastAPI backend for the EduSphere question-paper archive — a CBSE Class XII Informatics Practices school project. Serves papers, PDFs, admin auth, and dashboard stats to the frontend.

## ✨ What's included

- **SQLite database** — papers, admin accounts, and sessions
- **Admin sign-in / sign-out** with `HttpOnly` session cookies
- **Public endpoints** — paper listing and PDF view/download
- **Admin dashboard** — metrics and exam coverage stats
- **Admin paper CRUD** — create, edit, delete papers
- **PDF validation** with 20 MB upload limit
- **Passwords hashed with scrypt** — never stored in plaintext

## 🛠 Tech stack

- **Python 3.10+** (recommended)
- **FastAPI** — API framework
- **SQLite** — database
- **uvicorn** — ASGI server

## 🚀 Quick start

```bash
# 1. Clone the repo
git clone <your-friends-repo-url>
cd edusphere-backend

# 2. Create and activate a virtual environment
python -m venv .venv

# Windows:
.venv\Scripts\activate

# Linux / macOS:
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Set environment variables

Create a `.env` or export these before starting:

| Variable | Purpose |
|----------|---------|
| `ADMIN_EMAIL` | Initial administrator email |
| `ADMIN_PASSWORD` | Initial administrator password |
| `SECRET_KEY` | Long random secret (set this in production) |
| `COOKIE_SECURE` | `true` when serving over HTTPS |
| `DATA_DIR` | Persistent directory for SQLite DB and PDFs |
| `CORS_ORIGINS` | Comma-separated frontend origins |

### Run the server

```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

Interactive API docs: `http://localhost:8000/docs`

## 📡 API routes

| Route | Method | Access | Description |
|-------|--------|--------|-------------|
| `/api/health` | GET | Public | Health check |
| `/api/session` | GET | Public | Check session |
| `/api/auth/login` | POST | Public | JSON `{ "email": "...", "password": "..." }` |
| `/api/auth/logout` | POST | Public | Sign out |
| `/api/auth/forgot-password` | POST | Public | Placeholder (email not configured) |
| `/api/papers` | GET | Public | List papers |
| `/api/papers/{id}` | GET | Public | Paper details |
| `/api/papers/{id}/file` | GET | Public | View PDF (`?download=1` to download) |
| `/api/admin/dashboard` | GET | Admin | Dashboard metrics |
| `/api/admin/stats` | GET | Admin | Exam coverage stats |
| `/api/admin/papers` | POST | Admin | Create paper (multipart form) |
| `/api/admin/papers/{id}` | PUT | Admin | Edit paper (multipart form) |
| `/api/admin/papers/{id}` | DELETE | Admin | Delete paper |

## 🔗 Frontend integration

Frontend: https://714cbf9b-edusphere-frontend.shankaryatharth240.workers.dev/

> **Important:** The uploaded frontend files are built/minified chunks using TanStack Start server functions. This backend cannot replace those server-function calls automatically. Update the frontend's server-function wrappers to call these `/api/...` routes using `fetch` with `credentials: "include"`, and point the frontend at this backend origin. Existing PDF links already use `/api/papers/{id}/file`.

## 🌐 Production notes

- Deploy the Python service and frontend with a **persistent disk for `DATA_DIR`**; otherwise SQLite and uploaded PDFs may be lost on redeploy.
- Use **HTTPS** and set `COOKIE_SECURE=true`.

## 🎓 School project

Built as a CBSE Class XII Informatics Practices project — student-built, non-commercial, for academic use only.

---

*Paste this into your repo's root as `README.md`.*