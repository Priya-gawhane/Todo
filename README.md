# Todo App with JWT Authentication

A full-stack todo application built with FastAPI (backend) and Next.js (frontend), featuring JWT authentication, SQLAlchemy ORM, and a modern UI with animations.

##  Features

-  User Registration & Login with JWT Authentication
-  Create, Read, Update, Delete (CRUD) Todos
-  Mark todos as complete/incomplete
-  Edit todo title and description
-  Secure password hashing with bcrypt
-  Protected routes with authentication middleware
-  Modern UI with Tailwind CSS
-  Smooth animations and transitions
-  Responsive design

##  Tech Stack

### Backend
- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - ORM for database operations
- **SQLite** - Database (easily switchable to PostgreSQL/MySQL)
- **PyJWT** - JSON Web Token authentication
- **Passlib** - Password hashing
- **Uvicorn** - ASGI server

### Frontend
- **Next.js** - React framework (Pages Router)
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client for API requests

##  Prerequisites

Before you begin, ensure you have the following installed:
- **Python 3.8+** - [Download Python](https://www.python.org/downloads/)
- **Node.js 16+** - [Download Node.js](https://nodejs.org/)
- **npm or yarn** - Comes with Node.js

##  Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd todo-app
```

### 2. Backend Setup

#### Step 2.1: Navigate to backend directory
```bash
cd backend
```

#### Step 2.2: Create virtual environment
```bash
# On Mac/Linux
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate
```

#### Step 2.3: Install dependencies
```bash
pip install -r requirements.txt
```

#### Step 2.4: Create `.env` file
Create a `.env` file in the `backend/` directory:

```env
DATABASE_URL=sqlite:///./todo.db
SECRET_KEY=your-super-secret-key-change-this-in-production-use-random-string
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

** Important:** Change the `SECRET_KEY` to a random secure string in production!

Generate a secure secret key:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

#### Step 2.5: Run the backend server
```bash
python -m app.main
```

The backend API will be running at: **http://localhost:8000**

API Documentation available at: **http://localhost:8000/docs**

### 3. Frontend Setup

Open a **new terminal** and navigate to the frontend directory:

#### Step 3.1: Navigate to frontend directory
```bash
cd frontend
```

#### Step 3.2: Install dependencies
```bash
npm install
```

#### Step 3.3: Create `.env.local` file
Create a `.env.local` file in the `frontend/` directory:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

#### Step 3.4: Run the frontend server
```bash
npm run dev
```

The frontend will be running at: **http://localhost:3000**

##  Usage

### 1. Register a New Account
1. Go to http://localhost:3000
2. Click "Register" or navigate to `/register`
3. Fill in username, email, and password
4. Click "Register" button
5. You'll be automatically logged in and redirected to the dashboard

### 2. Login
1. Go to http://localhost:3000/login
2. Enter your username and password
3. Click "Sign in"
4. You'll be redirected to the dashboard

### 3. Manage Todos
- **Create Todo**: Fill in the form at the top of the dashboard
- **Edit Todo**: Click the "Edit" button on any todo
- **Complete Todo**: Click the checkbox to mark as complete
- **Delete Todo**: Click the "Delete" button

### 4. Logout
Click the "Logout" button in the top-right corner

##  Project Structure

```
todo-app/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI app entry point
│   │   ├── database.py          # Database configuration
│   │   ├── models.py            # SQLAlchemy models
│   │   ├── schemas.py           # Pydantic schemas
│   │   ├── auth.py              # Authentication logic
│   │   └── routers/
│   │       ├── __init__.py
│   │       ├── auth.py          # Auth endpoints
│   │       └── todos.py         # Todo endpoints
│   ├── .env                     # Environment variables
│   ├── requirements.txt         # Python dependencies
│   └── todo.db                  # SQLite database (auto-created)
│
└── frontend/
    ├── pages/
    │   ├── _app.tsx             # Next.js app wrapper
    │   ├── index.tsx            # Home page (redirects)
    │   ├── login.tsx            # Login page
    │   ├── register.tsx         # Register page
    │   └── dashboard.tsx        # Dashboard page
    ├── components/
    │   ├── TodoForm.tsx         # Create todo form
    │   ├── TodoItem.tsx         # Single todo item
    │   └── TodoList.tsx         # Todo list container
    ├── lib/
    │   ├── api.ts               # API client
    │   └── auth.ts              # Auth helpers
    ├── types/
    │   └── index.ts             # TypeScript types
    ├── styles/
    │   └── globals.css          # Global styles
    ├── .env.local               # Environment variables
    ├── package.json             # Node dependencies
    └── tsconfig.json            # TypeScript config
```

##  API Endpoints

### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - Login user
- `GET /auth/me` - Get current user (requires auth)

### Todos
- `GET /todos/` - Get all todos for current user (requires auth)
- `POST /todos/` - Create new todo (requires auth)
- `GET /todos/{id}` - Get specific todo (requires auth)
- `PUT /todos/{id}` - Update todo (requires auth)
- `DELETE /todos/{id}` - Delete todo (requires auth)

##  Authentication Flow

1. User registers or logs in
2. Backend validates credentials and returns JWT token
3. Frontend stores token in localStorage
4. Token is automatically added to all API requests via Axios interceptor
5. Backend validates token on protected routes
6. If token expires or is invalid, user is redirected to login

##  Troubleshooting

### Backend Issues

**Problem: `ImportError: cannot import name 'sessionmaker'`**
```bash
pip uninstall sqlalchemy
pip install sqlalchemy==2.0.23
```

**Problem: `ModuleNotFoundError: No module named 'app'`**
```bash
# Make sure you're running from the backend directory
cd backend
python -m app.main
```

**Problem: Database errors**
```bash
# Delete the database and restart
rm todo.db
python -m app.main
```

### Frontend Issues

**Problem: `Module not found: Can't resolve '../styles/globals.css'`**
```bash
# Create the missing file
mkdir styles
touch styles/globals.css
```

**Problem: `App Router and Pages Router both match path`**
```bash
# Delete the app/ folder (we're using Pages Router)
rm -rf app
```

**Problem: CORS errors**
- Check that backend CORS settings include `http://localhost:3000`
- Verify `.env.local` has correct `NEXT_PUBLIC_API_URL`

##  Production Deployment

### Backend Deployment (Railway/Render/Heroku)

1. **Update `.env` for production:**
```env
DATABASE_URL=postgresql://user:password@host:5432/dbname
SECRET_KEY=<generate-strong-random-key>
```

2. **Create `Procfile`:**
```
web: uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

3. **Update CORS in `app/main.py`:**
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-frontend-domain.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Frontend Deployment (Vercel/Netlify)

1. **Update `.env.local` to `.env.production`:**
```env
NEXT_PUBLIC_API_URL=https://your-backend-domain.com
```

2. **Build and deploy:**
```bash
npm run build
# Deploy to Vercel
vercel deploy --prod
```

##  Environment Variables

### Backend (.env)
| Variable | Description | Example |
|----------|-------------|---------|
| DATABASE_URL | Database connection string | `sqlite:///./todo.db` |
| SECRET_KEY | JWT secret key | Random secure string |
| ALGORITHM | JWT algorithm | `HS256` |
| ACCESS_TOKEN_EXPIRE_MINUTES | Token expiration time | `30` |

### Frontend (.env.local)
| Variable | Description | Example |
|----------|-------------|---------|
| NEXT_PUBLIC_API_URL | Backend API URL | `http://localhost:8000` |

##  Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

##  Acknowledgments

- FastAPI documentation
- Next.js documentation
- Tailwind CSS
- SQLAlchemy
