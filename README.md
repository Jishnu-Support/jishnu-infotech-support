<div align="center">

  <img src="public/jishnu-infotech-logo.png" alt="Jishnu Infotech Logo" width="340" />

  # Jishnu Infotech — Enterprise Support Portal

  <p align="center">
    <b>A high-performance customer service desk, multi-tenant SLA & Turnaround Time (TAT) engine, and Consultant workload orchestrator.</b>
  </p>

  <p align="center">
    <a href="https://jitsupport.jishnuinfotech.com"><img src="https://img.shields.io/badge/Production-Live%20Portal-10B981?style=for-the-badge&logo=traefik&logoColor=white" alt="Live Production"></a>
    <img src="https://img.shields.io/badge/Node.js-20.x%20%7C%2022.x-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node Version">
    <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL 17">
    <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 18">
    <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
    <img src="https://img.shields.io/badge/Tests-35%20Passing-brightgreen?style=for-the-badge&logo=vitest&logoColor=white" alt="Tests Passing">
    <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  </p>

  <p align="center">
    <a href="#-overview">Overview</a> •
    <a href="#-key-features">Key Features</a> •
    <a href="#-system-architecture">Architecture</a> •
    <a href="#-tech-stack">Tech Stack</a> •
    <a href="#-getting-started">Getting Started</a> •
    <a href="#-environment-configuration">Configuration</a> •
    <a href="#-production-deployment">Deployment</a> •
    <a href="#-api-reference">API</a> •
    <a href="#-documentation-hub">Docs</a>
  </p>

</div>

---

## 🌟 Overview

The **Jishnu Infotech Support Portal** is an enterprise-grade service desk engineered to manage multi-tenant client support lifecycles with absolute transparency, automated SLA monitoring, and intelligent consultant workload distribution.

The platform provides two dedicated, role-tailored entry points:

1. **Client Portal:** Empowers client organizations and their employees to self-register, open service requests, track live Turnaround Time (TAT) countdowns, communicate with assigned consultants in real-time, and download verified attachments.
2. **Consultant & Admin Portal:** A unified operations command center for Jishnu Infotech specialists to triage queues, claim tickets, manage priorities, converse via internal notes vs. client-visible replies, monitor organizational SLAs, and generate workload analytics.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🏢 **Multi-Tenant Scoping** | Client companies are strictly isolated. Company Admins can oversee team tickets and manage members, while regular clients view only their own requests. |
| ⏱️ **Intelligent TAT Engine** | Automated SLA tracking with configurable targets (e.g., 4h response / 48h resolution), overnight pause, weekend suspension, and holiday exclusion. |
| 🔄 **Smart Consultant Routing** | Auto-assigns incoming tickets based on primary/secondary consultant priority weights, actively breaking ties by lowest open workload. |
| 📎 **Secure Attachment Vault** | Multi-file upload support (PDF, PNG, JPG, WebP up to 10 MB each) with binary MIME signature validation and authenticated access control. |
| 💬 **Dual-Stream Communication** | Seamless ticket conversation stream with support for client-visible responses and private, internal-only consultant notes. |
| 📊 **Executive Analytics & CSV** | 7-, 30-, and 90-day interactive performance reports tracking volume, backlog, response velocity, consultant workload, and SLA compliance. |
| 👤 **Interactive Profile & Security** | In-app user profile drawer with real-time password changes, role credentials inspection, and one-click secure sign-out. |
| 📱 **PWA & Mobile-First Design** | Fully responsive layout optimized for mobile screens, tablet displays, and desktop workstations. |

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    subgraph Users ["Client & Consultant Access"]
        Client["📱 Client Browser / Mobile Web"]
        Agent["💻 Consultant / Super Admin Workstation"]
    end

    subgraph ReverseProxy ["Edge & Security Layer"]
        Traefik["🛡️ Traefik Reverse Proxy (SSL / HTTPS)"]
    end

    subgraph AppContainer ["Docker App Container (:3001)"]
        ViteBundle["⚡ Vite Static Client Bundle (React 18)"]
        ExpressAPI["🚀 Express.js REST API & Authz"]
        TATEngine["⏱️ TAT & Business Hours Engine"]
        RouterEngine["🔄 Automated Ticket Routing Engine"]
    end

    subgraph DataStorage ["Persistent Storage Layer"]
        Postgres[("🐘 PostgreSQL 17 Database<br/>(jit_support)")]
        Volume[("📁 Persistent Volume<br/>(/app/data/attachments)")]
    end

    Client -->|HTTPS :443| Traefik
    Agent -->|HTTPS :443| Traefik
    Traefik -->|HTTP :3001| ExpressAPI
    ExpressAPI --- ViteBundle
    ExpressAPI --> TATEngine
    ExpressAPI --> RouterEngine
    ExpressAPI -->|SQL Queries| Postgres
    ExpressAPI -->|Read/Write Files| Volume
```

---

## 💻 Tech Stack

<div align="center">

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Tailwind CSS, Lucide Icons, Vite, DOMPurify |
| **Backend** | Node.js 22 LTS, Express.js, TypeScript, AsyncLocalStorage |
| **Database** | PostgreSQL 17 (Relational data, Foreign Key constraints, Indexes) |
| **Security** | Bcrypt password hashing, JWT stateless authentication, Helmet.js headers |
| **Testing** | Node.js native test runner (`node:test`), 35+ automated unit tests |
| **DevOps & Hosting**| Docker, Docker Compose, Easypanel, Bluehost VPS, Traefik |

</div>

---

## 🚀 Getting Started

### Prerequisites

* **Node.js:** `v20.19.x`, `v22.12.x`+, or `v24.x`
* **Package Manager:** `npm` (v10+)
* **Database:** PostgreSQL 17 (or compatible local instance)

### Local Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Jishnu-Support/jishnu-infotech-support.git
   cd jishnu-infotech-support
   ```

2. **Install project dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment settings:**
   ```bash
   # Windows PowerShell
   Copy-Item .env.example .env

   # Linux / macOS
   cp .env.example .env
   ```

4. **Prepare the database:**
   Ensure PostgreSQL is running locally and create a database named `jit_support`:
   ```sql
   CREATE DATABASE jit_support;
   ```

5. **Start development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

---

## ⚙️ Environment Configuration

| Variable | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `DATABASE_URL` | **Yes** | — | PostgreSQL connection string (`postgresql://user:pass@host:5432/jit_support`) |
| `NODE_ENV` | No | `development` | Environment mode (`development` or `production`) |
| `PORT` | No | `3001` | Port number the backend server listens on |
| `JWT_SECRET` | **Yes** | — | Cryptographically random secret key of at least 32 characters |
| `APP_BASE_URL` | No | `http://localhost:5173` | Public HTTPS domain URL (e.g. `https://jitsupport.jishnuinfotech.com`) |
| `SEED_CONSULTANT_USERNAME`| No | — | Initial Super Admin username on empty database |
| `SEED_CONSULTANT_PASSWORD`| No | — | Initial Super Admin password (minimum 8 characters) |
| `SMTP_HOST` / `SMTP_PORT` | No | — | Outbound email settings for notifications & password resets |
| `IMAP_HOST` / `IMAP_USER` | No | — | Inbound email polling settings for ticket creation from email |

---

## 🧪 Testing & Quality Assurance

The codebase includes an extensive automated test suite covering access control, company scoping, TAT calculation, routing priority, and password validation:

```bash
# Run unit test suite
npm test

# Run TypeScript type check and production bundle build
npm run build
```

---

## 🚢 Production Deployment

The platform is designed to be hosted seamlessly in a containerized environment (e.g., **Bluehost VPS via Easypanel**):

1. **PostgreSQL Service:** Deploy a native PostgreSQL 17 service (`jit`) with private networking.
2. **App Service:** Deploy an application container built from the root `Dockerfile`.
3. **Persistent Volume:** Mount a persistent volume at `/app/data/attachments` to retain uploaded documents across container updates.
4. **Domain & SSL:** Route your target domain (`jitsupport.jishnuinfotech.com`) to port `3001` with automated Let's Encrypt SSL certificate provisioning.

For the step-by-step migration and VPS procurement manual, check the [Bluehost Deployment Guide](docs/BLUEHOST_DEPLOYMENT_GUIDE.md).

---

## 📡 API Reference

<details>
<summary><b>View Core REST Endpoints</b></summary>

<br/>

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Authenticate user & return session | Public |
| `POST` | `/api/auth/logout` | Terminate session & clear cookies | Authenticated |
| `GET` | `/api/auth/me` | Fetch active user credentials & role | Authenticated |
| `POST` | `/api/auth/change-password` | Update current user's password | Authenticated |
| `GET` | `/api/tickets` | List tickets scoped to user role | Authenticated |
| `POST` | `/api/tickets` | Open a new support ticket | Client / Admin |
| `GET` | `/api/tickets/:id` | Fetch full ticket conversation & history | Authorized |
| `POST` | `/api/tickets/:id/messages` | Append reply or internal note | Authorized |
| `GET` | `/api/reports?days=30` | Generate aggregate performance metrics | Admins Only |
| `GET` | `/api/notifications` | Fetch unread user alerts & notifications | Authenticated |

</details>

---

## 📚 Documentation Hub

* 📖 **[Platform User Guide](docs/PLATFORM_GUIDE.md):** Complete role-by-role workflows for Clients, Consultants, and Super Admins.
* 🌐 **[Bluehost VPS Deployment Guide](docs/BLUEHOST_DEPLOYMENT_GUIDE.md):** Production setup and Easypanel orchestration.
* 🗄️ **[Database Schema & Blueprint](docs/DATABASE_SCHEMA_AND_BLUEPRINT.md):** Relational data model, indexes, and ERD breakdown.
* 💾 **[Backup & Disaster Recovery Guide](docs/BACKUP_GUIDE.md):** PostgreSQL automated dumps and attachment preservation.

---

<div align="center">
  <sub>© 2026 Jishnu Infotech Private Limited. All rights reserved.</sub>
</div>
