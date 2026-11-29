# Contributing to Jishnu Infotech Support Portal

Thank you for contributing to the Jishnu Infotech Support Portal codebase. This document outlines the standards, workflow, and verification guidelines.

---

## 🛠️ Development Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Jishnu-Support/jishnu-infotech-support.git
   cd jishnu-infotech-support
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment:**
   ```bash
   cp .env.example .env
   # Update DATABASE_URL with your PostgreSQL connection string
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```

---

## 🧪 Testing Guidelines

All pull requests must pass the automated test suite before merging.

* **Run tests:**
  ```bash
  npm test
  ```
* **Verify production build:**
  ```bash
  npm run build
  ```

Ensure all tests pass with zero warnings or errors.

---

## 🌿 Branching Strategy & Git Workflow

* `main`: Production-ready branch. Deploys to Bluehost VPS via Easypanel.
* `feature/<feature-name>`: New feature implementations.
* `fix/<bug-name>`: Bug fixes and patches.
* `docs/<topic>`: Documentation and guide updates.

### Commit Messages
Follow semantic commit formatting:
- `feat:` Adds a new user-facing capability
- `fix:` Patches a bug
- `refactor:` Code improvements without behavioral changes
- `test:` Adds or modifies unit tests
- `docs:` Documentation updates

---

## 🔒 Security Best Practices

* Never commit secret keys, passwords, or production database connection strings.
* Keep all sensitive configurations in `.env`.
* Sanitize all user inputs and ensure SQL queries use parameterized arguments (`$1`, `$2`).
