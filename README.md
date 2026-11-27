<div align="center">

# ⚡ SkillzShare

### Learn together. Share what you know. Grow through collaboration.

A student-focused skill exchange platform where learners connect with peers, discover **mutual skill matches**, collaborate, and exchange knowledge.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20SkillzShare-00BFFF?style=for-the-badge)](https://skillzshare.vercel.app/)
[![Backend](https://img.shields.io/badge/API-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://skillzshare-backend.onrender.com/docs)

</div>

---

## 📌 About

**SkillzShare** makes peer-to-peer learning easier by helping students find people who can teach what they want to learn—and who are interested in learning something they can teach in return.

Instead of relying on one-way tutorials, users can build a learning connection around shared interests and complementary skills.

## ✨ Features

- **Account registration and login** – Create an account with email and password.
- **Personal profiles** – Add your name, college/university, skills you offer, and skills you want to learn.
- **Skill management** – Add, browse, and update offered skills and learning interests.
- **Mutual skill matching** – Find students whose interests align with the skills you offer, while they offer skills you want to learn.
- **Collaboration requests** – Send requests, include a message, optionally schedule a session, and manage request statuses.
- **Messaging** – Exchange messages with other learners and view conversation threads.
- **Responsive interface** – A dark, animated interface with navigation for profiles, matches, collaborations, and messages.

## 🔄 How It Works

1. **Create your account**  
   Register with your details and college/university information.

2. **List your skills**  
   Add the skills you can share and the skills you want to develop.

3. **Discover a match**  
   SkillzShare looks for a mutual exchange: you can offer something the other student wants, and they can offer something you want.

4. **Request to collaborate**  
   Send a collaboration request and coordinate a learning session.

5. **Learn and exchange knowledge**  
   Continue the conversation through the messaging feature and learn from each other.

## 🧰 Tech Stack

| Area | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Database driver / pooling | Psycopg 3, psycopg-pool |
| Authentication | OAuth2 password flow, JWT |
| Password security | Passlib, bcrypt |
| API validation | Pydantic |
| Deployment | Vercel (frontend), Render (backend) |

## 🏗️ Project Structure

```text
skill-swap/
├── frontend/
│   ├── index.html       # Application pages and interface
│   ├── styles.css       # Styling, layout, and animations
│   └── app.js           # Frontend logic and API communication
│
├── backend/
│   ├── app/
│   │   ├── main.py      # FastAPI application and router registration
│   │   ├── config.py    # Environment-based configuration
│   │   ├── db.py        # PostgreSQL connection pool and cursors
│   │   ├── auth_tokens.py
│   │   ├── security.py
│   │   ├── routes/
│   │   │   ├── auth.py
│   │   │   ├── users.py
│   │   │   ├── skills.py
│   │   │   ├── user_skills.py
│   │   │   ├── user_interests.py
│   │   │   ├── match_candidates.py
│   │   │   ├── collab_requests.py
│   │   │   └── messages.py
│   │   └── utils/
│   │       └── audit.py
│   └── requirements.txt
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later
- PostgreSQL database
- Git
- A modern web browser

### 1. Clone the repository

```bash
git clone https://github.com/Sara-Elena-Saji/skill-swap.git
cd skill-swap
```

### 2. Set up the backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

**Windows (PowerShell)**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file inside the `backend/` directory:

```env
DATABASE_URL=postgresql://USERNAME:PASSWORD@HOST:5432/DATABASE_NAME
JWT_SECRET=replace_with_a_long_random_secret
JWT_ALG=HS256
JWT_EXPIRE_MINUTES=60
CORS_ORIGINS=http://localhost:5500
```

Replace the database URL and secret with your own values. Keep `.env` private and do not commit credentials.

> **Database note:** The backend expects a PostgreSQL database with the tables and constraints used by the application (`users`, `skills`, `user_skills`, `user_interests`, `match_candidates`, `collab_requests`, `messages`, and the audit data used by the backend). This repository snapshot does not include a schema or migration file, so the database schema must be provisioned separately before starting the API.

### 4. Run the backend

From the `backend/` directory:

```bash
uvicorn app.main:app --reload --port 8000
```

The API will be available at:

- API: `http://localhost:8000`
- Interactive API documentation: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/healthz`

### 5. Run the frontend

The frontend is a static HTML/CSS/JavaScript application. In a separate terminal, from the project root, start a local static server:

```bash
python -m http.server 5500 --directory frontend
```

Then open:

```text
http://localhost:5500
```

**Connecting the local frontend to the local backend:** `frontend/app.js` currently defines the deployed backend URL in the `API_BASE` constant. To use your local API, change it to:

```javascript
const API_BASE = "http://localhost:8000";
```

The backend CORS configuration must also allow the local frontend origin.

## 🔌 API Overview

The FastAPI application groups its endpoints into these route areas:

| Route prefix | Purpose |
|---|---|
| `/auth` | Login and current-user information |
| `/users` | User registration and profile records |
| `/skills` | Skill catalogue |
| `/user-skills` | Skills offered by users |
| `/user-interests` | Skills users want to learn |
| `/match-candidates` | Match candidate records |
| `/collab-requests` | Collaboration requests and status updates |
| `/messages` | Direct messages and conversation threads |
| `/healthz` | API health check |

Explore the complete request and response schemas through the interactive [Swagger API documentation](https://skillzshare-backend.onrender.com/docs).

## 🌐 Live Application

- **Frontend:** https://skillzshare.vercel.app/
- **Backend API:** https://skillzshare-backend.onrender.com/
- **API documentation:** https://skillzshare-backend.onrender.com/docs

## 🔮 Future Improvements

Potential areas to extend the project include:

- Real-time messaging and notifications.
- More detailed match ranking and filtering.
- Session reminders and calendar integration.
- Profile images and richer learner profiles.
- Automated database migrations and expanded test coverage.

## 👩‍💻 Author

**Sara Elena Saji**

- GitHub: [@Sara-Elena-Saji](https://github.com/Sara-Elena-Saji)
- Project: [SkillzShare](https://github.com/Sara-Elena-Saji/skill-swap)

---

<div align="center">

**SkillzShare — Your skills can help someone else's journey.**

</div>
