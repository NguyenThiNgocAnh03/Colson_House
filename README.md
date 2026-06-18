# Colson Hotel — Local Development & Test Environment

This repository contains the local development environment for the **Colson Hotel** project. It is structured as a decoupled monorepo with a Laravel backend API and a React (Vite) frontend SPA.

---

## 💻 Tech Stack

- **Backend**: Laravel 11+ (PHP 8.5)
- **Frontend**: React 19 (Vite, Vanilla CSS)
- **Database**: SQLite (local) / MySQL or PostgreSQL (staging/production)
- **CORS Policy**: Configured to restrict origin requests dynamically based on the environment.
- **Dependency Security**: Scanned and verified using `composer audit` and `npm audit`.

---

## 📁 Repository Structure

```text
Colson_Hotel/
├── backend/            # Laravel Backend API
│   ├── app/            # Controllers, Models, Middleware, etc.
│   ├── config/         # System settings (including CORS, Sanctum, Database)
│   ├── database/       # Migrations & Seeders
│   ├── routes/         # API routing (routes/api.php)
│   ├── .env.example    # Environment variable placeholders
│   └── ...
├── frontend/           # React Frontend SPA
│   ├── src/            # Source code (Components, CSS, assets)
│   ├── public/         # Static assets
│   ├── .env.example    # Environment variable placeholders for Vite
│   └── ...
├── README.md           # Main documentation
└── .gitignore          # Root Git ignore rules
```

---

## 🚀 Local Setup Guide

Follow these steps to set up and run the environment on your local machine.

### Prerequisites
Make sure you have the following installed on your system:
- **Git**
- **PHP 8.5+** (ensure SQLite extensions `pdo_sqlite` and `sqlite3` are enabled in your `php.ini`)
- **Composer 2.x**
- **Node.js (v24+) & npm**

### 1. Clone & Initialize Branches
```bash
git clone <repository-url> Colson_Hotel
cd Colson_Hotel
git checkout develop
```

### 2. Backend Setup
1. Open a terminal and navigate to the `backend` folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   composer install
   ```
3. Create the local `.env` file from the example:
   ```bash
   copy .env.example .env
   ```
4. Generate the application encryption key:
   ```bash
   php artisan key:generate
   ```
5. Ensure a database file exists and run migrations:
   ```bash
   php artisan migrate
   ```
6. Start the local server:
   ```bash
   php artisan serve
   ```
   *The backend will be accessible at `http://localhost:8000`.*

### 3. Frontend Setup
1. Open a new terminal and navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```
2. Install node dependencies:
   ```bash
   npm install
   ```
3. Create the local `.env` file:
   ```bash
   copy .env.example .env
   ```
4. Start the frontend development server:
   ```bash
   npm run dev
   ```
   *The frontend will be accessible at `http://localhost:5173`.*

---

## 🌿 Git Branching & Workflow Strategy

We follow a strict branching policy to maintain code quality:

- **`main`**: Production release branch. No direct commits allowed. Code must be fully tested.
- **`develop`**: Current integration/staging branch. Interns push features here via Pull Requests.
- **`feature/*`**: Individual features (e.g., `feature/room-booking`). Branched off `develop`, merged back to `develop` after code review and test passes.
- **`bugfix/*`**: Bug fixes for staging branch (`develop`).
- **`hotfix/*`**: Immediate patches for production bugs, branched off `main` and merged to both `main` and `develop`.

---

## 🔒 Security Guidelines & Requirements

1. **Secrets Management**:
   - Never commit `.env` files. Ensure they remain listed in `.gitignore`.
   - Update `.env.example` when adding new configuration variables.
2. **Database Security**:
   - Always write database queries using Eloquent ORM or prepared statements to prevent SQL injections.
   - Do not concatenate inputs into query strings.
3. **Generic Error Messages**:
   - In staging and production, disable debug mode in `.env`:
     ```env
     APP_DEBUG=false
     ```
   - Do not expose file paths, stack traces, or system specs to end users.
4. **Input Validation**:
   - All server-side requests must validate incoming parameters before business logic execution (e.g., using Laravel Form Requests).
5. **HTTPS Enforcement**:
   - All environments must enforce HTTPS (using TLS termination or Laravel middleware/configurations) when handling user credentials or personal data.
