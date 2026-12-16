# ⚡ TaskFlow — Team Task Manager

A full-stack team task management app with role-based access control, built with **Node.js + Express + MongoDB** (backend) and **React + Vite** (frontend), deployed on **Vercel**.

[![Live Demo](https://img.shields.io/badge/Live-Demo-black?logo=vercel)](https://taskflow-chi-pied-50.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Source-181717?logo=github)](https://github.com/itsarpit01/taskflow)

---

## 🔗 Links

- **Live URL:** https://taskflow-chi-pied-50.vercel.app
- **GitHub:** https://github.com/itsarpit01/taskflow

---

## ✨ Features

### Authentication
- JWT-based signup/login with bcrypt password hashing
- Persistent sessions (7-day token)
- Protected routes on both frontend and backend

### Role-Based Access Control

| Feature | Admin | Member |
|---|---|---|
| View all projects | ✅ | ❌ (own only) |
| Create projects | ✅ | ✅ |
| Manage project members | ✅ (project admin) | ❌ |
| Create/edit tasks | ✅ | ✅ (own/assigned) |
| Delete tasks | ✅ | ✅ (own tasks) |
| User management panel | ✅ | ❌ |
| Change user roles | ✅ | ❌ |

### Projects
- Create, update, archive projects
- Add/remove team members with roles (admin/member)
- Project-level stats: total, todo, in progress, review, done, overdue

### Tasks
- Create tasks with title, description, status, priority, assignee, due date
- **Kanban view** (To Do, In Progress, Review, Done)
- **List view** (sortable table)
- Filter by status and priority
- Inline task editing via modal
- Comment threads on tasks

### Dashboard
- Personal task overview
- Overdue task alerts
- Task status breakdown
- Recent project activity

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express.js (MVC) |
| Database | MongoDB Atlas (Mongoose) |
| Auth | JWT (jsonwebtoken) + bcrypt |
| Validation | Zod |
| Frontend | React 18, React Router v6 |
| Bundler | Vite |
| Styling | Custom CSS (no framework) |
| Deployment | Vercel (static frontend + serverless API) |

---

## 🚀 Deployment on Vercel

The frontend is served as a static Vite build and the Express API runs as a **Vercel Serverless Function** under `/api/*`, so both live on the same domain (no CORS setup needed).

> ⚠️ **Database note:** Vercel's filesystem is read-only/ephemeral, so file-based databases like SQLite will not persist. Use **MongoDB Atlas** (free M0 tier).

### Step 1: Set up MongoDB Atlas
1. Create a free cluster at [mongodb.com/atlas](https://www.mongodb.com/atlas).
2. **Database Access** → create a database user (username + password).
3. **Network Access** → add IP `0.0.0.0/0` (Vercel uses dynamic IPs).
4. **Connect → Drivers** → copy the connection string:
   ```
   mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/taskflow?retryWrites=true&w=majority
   ```

### Step 2: Prepare the project for Vercel

**a) Create `api/index.js` at the repo root** (the serverless entry point):
```js
// api/index.js
const app = require('../backend/server');
module.exports = app;
```

**b) Export the app from `backend/server.js`** and only listen when run locally:
```js
// backend/server.js (end of file)
const PORT = process.env.PORT || 3001;

if (require.main === module) {
  app.listen(PORT, () => console.log(`API running on http://localhost:${PORT}`));
}

module.exports = app;
```

**c) Cache the MongoDB connection** (serverless functions are re-invoked frequently):
```js
// backend/db.js
const mongoose = require('mongoose');

let cached = global._mongoose || (global._mongoose = { conn: null, promise: null });

async function connectDB() {
  if (cached.conn) return cached.conn;
  if (!cached.promise) {
    cached.promise = mongoose.connect(process.env.MONGODB_URI).then((m) => m);
  }
  cached.conn = await cached.promise;
  return cached.conn;
}

module.exports = connectDB;
```
Call `await connectDB()` in a middleware before your routes:
```js
app.use(async (req, res, next) => {
  try { await connectDB(); next(); } catch (e) { next(e); }
});
```

**d) Add `vercel.json` at the repo root:**
```json
{
  "installCommand": "npm install && npm install --prefix frontend",
  "buildCommand": "npm run build --prefix frontend",
  "outputDirectory": "frontend/dist",
  "rewrites": [
    { "source": "/api/(.*)", "destination": "/api" },
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

**e) Root `package.json`** must list the backend dependencies (express, mongoose, jsonwebtoken, bcryptjs, zod, cors, dotenv) so the serverless function can resolve them.

**f) Frontend API base URL** — use a relative path so it works on any domain:
```js
// frontend/src/api.js
const BASE_URL = import.meta.env.VITE_API_URL || '/api';
```

### Step 3: Push to GitHub
```bash
git init
git add .
git commit -m "Prepare TaskFlow for Vercel"
git branch -M main
git remote add origin https://github.com/itsarpit01/taskflow.git
git push -u origin main
```

### Step 4: Import the project on Vercel
1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. Click **Add New → Project** and import the `taskflow` repository.
3. Leave **Framework Preset** as *Other* (settings come from `vercel.json`).
4. Add the environment variables below, then click **Deploy**.

### Step 5: Environment variables

In **Project → Settings → Environment Variables**:

| Name | Example | Description |
|---|---|---|
| `MONGODB_URI` | `mongodb+srv://user:pass@cluster0.xxxxx.mongodb.net/taskflow` | MongoDB Atlas connection string |
| `JWT_SECRET` | `a-long-random-string-32-chars-min` | Secret used to sign JWTs |
| `NODE_ENV` | `production` | Runtime mode |

After adding or changing variables, **redeploy** (Deployments → ⋯ → Redeploy) so they take effect.

### Step 6: Verify
- Open your Vercel URL, e.g. `https://taskflow-chi-pied-50.vercel.app`
- Health check: `https://<your-app>.vercel.app/api/auth/me` should return `401` (not a 404 or 500)
- Sign up, create a project and add a task

Every push to `main` triggers an automatic production deployment; pull requests get their own preview URLs.

### Troubleshooting

| Problem | Fix |
|---|---|
| `404` on `/api/...` | Check that `api/index.js` exists at the repo **root** and the `/api` rewrite is in `vercel.json` |
| `404` on page refresh (e.g. `/projects`) | Make sure the catch-all rewrite to `/index.html` is present |
| `500` / `MongooseServerSelectionError` | Atlas Network Access must allow `0.0.0.0/0`; check `MONGODB_URI` and the DB user's password (URL-encode special characters) |
| `Cannot find module 'express'` | Add backend dependencies to the root `package.json` |
| `JWT secret` / auth errors | Set `JWT_SECRET` in Vercel and redeploy |
| Blank page | Verify `outputDirectory` is `frontend/dist` and the build passes locally with `npm run build` |
| Slow first request | Serverless cold start; the next requests are fast |

---

## 💻 Local Development

### Prerequisites
- Node.js 18+
- npm
- A MongoDB URI (local MongoDB or Atlas)

### Setup
```bash
# Clone the repo
git clone https://github.com/itsarpit01/taskflow.git
cd taskflow

# Install backend dependencies
cd backend && npm install

# Install frontend dependencies
cd ../frontend && npm install
```

### Environment file
Create `backend/.env`:
```
MONGODB_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=your-super-secret-key-minimum-32-chars
PORT=3001
```

### Run (two terminals)

**Terminal 1 — Backend:**
```bash
cd backend
node server.js
# API runs on http://localhost:3001
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
# App runs on http://localhost:5173
```

For local development, set `VITE_API_URL=http://localhost:3001/api` in `frontend/.env` (or configure a Vite proxy for `/api`).

### Demo Accounts (auto-created on first boot)

| Email | Password | Role |
|---|---|---|
| aman@gmail.com | password1234 | Admin |
| sumit@gmail.com | password1234 | Member |
| abhi@gmail.com | password1234 | Member |

---

## 📡 REST API Reference

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user |

### Projects
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/projects` | Any | List accessible projects |
| POST | `/api/projects` | Any | Create project |
| GET | `/api/projects/:id` | Member | Get project details |
| PUT | `/api/projects/:id` | Project Admin | Update project |
| DELETE | `/api/projects/:id` | Project Admin | Delete project |
| POST | `/api/projects/:id/members` | Project Admin | Add member |
| DELETE | `/api/projects/:id/members/:uid` | Project Admin | Remove member |

### Tasks
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/projects/:id/tasks` | Member | List tasks (filterable) |
| POST | `/api/projects/:id/tasks` | Member | Create task |
| PUT | `/api/projects/:id/tasks/:tid` | Member/Creator | Update task |
| DELETE | `/api/projects/:id/tasks/:tid` | Creator/Admin | Delete task |
| GET | `/api/projects/:id/tasks/:tid/comments` | Member | List comments |
| POST | `/api/projects/:id/tasks/:tid/comments` | Member | Add comment |

### Dashboard & Admin
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/dashboard` | Any | Personal dashboard data |
| GET | `/api/users` | Admin | List all users |
| PUT | `/api/users/:id/role` | Admin | Change user role |

---

## 📁 Project Structure

```
taskflow/
├── api/
│   └── index.js             # Vercel serverless entry (exports Express app)
├── backend/
│   ├── middleware/
│   │   └── auth.js          # JWT auth + RBAC middleware
│   ├── models/              # Mongoose schemas
│   ├── routes/
│   │   ├── auth.js          # Login/signup routes
│   │   ├── projects.js      # Project CRUD + members
│   │   ├── tasks.js         # Task CRUD + comments
│   │   └── dashboard.js     # Dashboard + admin routes
│   ├── db.js                # Cached MongoDB connection
│   ├── autoSeed.js          # Demo data on first boot
│   └── server.js            # Express app (exported for Vercel)
├── frontend/
│   └── src/
│       ├── context/
│       │   └── AuthContext.jsx
│       ├── components/
│       │   └── Layout.jsx
│       ├── pages/
│       │   ├── Auth.jsx
│       │   ├── Dashboard.jsx
│       │   ├── Projects.jsx
│       │   ├── ProjectDetail.jsx
│       │   └── UserPages.jsx
│       ├── api.js           # Fetch wrapper
│       ├── App.jsx          # Router
│       └── main.jsx
├── vercel.json              # Vercel build + rewrites config
├── package.json             # Root dependencies + scripts
└── README.md
```

---

## 🗄️ Data Models (MongoDB Collections)

```
users          { name, email, password (hashed), role, createdAt }
projects       { name, description, owner (ref User), status, members[{ user, role, joinedAt }], createdAt }
tasks          { title, description, project (ref), assignee (ref), creator (ref), status, priority, dueDate, createdAt, updatedAt }
task_comments  { task (ref), user (ref), content, createdAt }
```

---

## 📝 License
MIT
