# Quiz Management System (MERN-style with MySQL)

Full-stack quiz platform with Admin & User roles.

**Stack:** React (Vite) · Node.js · Express · MySQL · JWT · bcrypt · Axios

---

## 📁 Structure

```
quiz-management-system/
├── backend/        # Node + Express + MySQL REST API
└── frontend/       # React (Vite) SPA
```

---

## 🚀 Installation

### 1. Prerequisites
- Node.js 18+
- MySQL 8+
- npm

### 2. Database Setup
```bash
mysql -u root -p < backend/sql/schema.sql
```
This creates the `quiz_db` database, 5 tables, and seeds a default admin:
- **Email:** `admin@quiz.com`
- **Password:** `admin123`

### 3. Backend
```bash
cd backend
cp .env.example .env      # then edit DB credentials & JWT_SECRET
npm install
npm run dev               # http://localhost:5000
```

### 4. Frontend
```bash
cd frontend
npm install
npm run dev               # http://localhost:5173
```

---

## 🔐 Default Accounts
| Role  | Email             | Password   |
|-------|-------------------|------------|
| Admin | admin@quiz.com    | admin123   |

Create user accounts via the Signup page.

---

## 📡 API Endpoints

### Auth (`/api/auth`)
| Method | Route        | Description       |
|--------|--------------|-------------------|
| POST   | `/signup`    | Register new user |
| POST   | `/login`     | Login, returns JWT |
| GET    | `/me`        | Current user (auth) |

### Quizzes (`/api/quizzes`)
| Method | Route           | Access  |
|--------|-----------------|---------|
| GET    | `/`             | Auth    |
| GET    | `/:id`          | Auth    |
| POST   | `/`             | Admin   |
| PUT    | `/:id`          | Admin   |
| DELETE | `/:id`          | Admin   |

### Questions (`/api/questions`)
| Method | Route                  | Access |
|--------|------------------------|--------|
| GET    | `/quiz/:quizId`        | Auth   |
| POST   | `/`                    | Admin  |
| PUT    | `/:id`                 | Admin  |
| DELETE | `/:id`                 | Admin  |

### Results (`/api/results`)
| Method | Route                | Access |
|--------|----------------------|--------|
| POST   | `/submit`            | Auth   |
| GET    | `/my`                | Auth   |
| GET    | `/attempt/:id`       | Auth   |
| GET    | `/all`               | Admin  |

### Users (`/api/users`)
| Method | Route   | Access |
|--------|---------|--------|
| GET    | `/`     | Admin  |

---

## 🗄️ Database Schema (5 tables)

1. **users** — user_id, name, email, password, role, created_at
2. **quizzes** — quiz_id, title, description, timer_minutes, created_by, created_at
3. **questions** — question_id, quiz_id, question_text, option_a..d, correct_option
4. **quiz_attempts** — attempt_id, user_id, quiz_id, score, total_questions, attempted_at
5. **user_answers** — answer_id, attempt_id, question_id, selected_option, is_correct

See `backend/sql/schema.sql`.

---

## 🧪 Test with Postman
Import requests using the base URL `http://localhost:5000/api`. Set header
`Authorization: Bearer <token>` after login.

---

## ✨ Features

**User**
- Signup / Login (JWT)
- Browse quizzes
- Take quiz with countdown timer (auto-submit on timeout)
- Instant score + review answers
- Attempt history

**Admin**
- Dashboard stats (users, quizzes, attempts)
- Create / edit / delete quizzes
- Manage questions per quiz
- View all users & all attempts

---

## 🛡️ Security
- bcrypt password hashing (10 rounds)
- JWT auth middleware
- Role-based route protection
- Env vars for secrets

---

## 📦 Suitable for resume
Beginner-friendly, clean folder structure, REST API conventions, JWT auth pattern.
