# Vcino - SaaS Condominium Management Platform

Vcino is a multi-tenant SaaS for condominium management, designed with a Clean Architecture approach within a TurboRepo + pnpm Monorepo.

## 🏗 Architecture Overview

The project is structured into **Apps** (services and frontends) and **Libs** (shared code), strictly separated by domain.

### 📂 Apps (`/apps`)

Each application is a deployable unit:

#### Backends (NestJS)
*   **`auth-service`**: Central Authentication Service (JWT, Identity). The only service that issues tokens.
*   **`admin-api`**: Super Admin API for SaaS management (Tenants, Subscriptions).
*   **`management-api`**: Condo Management API (Accounting, CRM for Managers).
*   **`resident-api`**: Resident Portal API (Payments, QR Access).

#### Frontends (Next.js)
*   **`admin-web`**: Dashboard for SaaS Owners.
*   **`management-web`**: Dashboard for Building Administrators.
*   **`resident-web`**: Mobile-first portal for Residents/Owners.

### 📚 Libs (`/libs`)

Shared libraries consumed by apps and other libs:

*   **`database`**: Prisma Client and schema definitions.
*   **`server-common`**: Shared logic for NestJS (Guards, Interceptors, Filters).
*   **`auth-client`**: Passport strategies to validate JWT in APIs (consumed by `*-api`).
*   **`ui-kit`**: React Component Library / Design System.
*   **`client-hooks`**: Shared React hooks (`useAuth`, etc.).
*   **`shared-dto`**: DTOs and types shared between backend and frontend (Zod, Class-Validator).
*   **`shared-types`**: Global enums, interfaces, and constants.

## 🚀 Getting Started

### Prerequisites
*   Node.js v18+
*   pnpm v8+ (`npm i -g pnpm`)
*   Docker & Docker Compose

### Custom Setup (IMPORTANT)
**Note**: If you see `apps/api-auth` folder, please manually rename it to `apps/auth-service` as the automation script might have been blocked by OS file locks.

### Installation

1.  **Install dependencies**:
    ```bash
    pnpm install
    # or use the provided script (if environment supports bash)
    ./init-project.sh
    ```

2.  **Environment Variables**:
    Copy the example `.env` file:
    ```bash
    cp .env.example .env
    ```
    Adjust the values if needed (database credentials, ports).

3.  **Database Setup**:
    Start the infrastructure (Postgres & Redis):
    ```bash
    docker-compose up -d postgres redis
    ```
    Generate the Prisma client:
    ```bash
    pnpm db:generate
    ```
    Push the schema to the database (dev mode):
    ```bash
    pnpm db:push
    ```

### Running the Project

#### Development Mode (All Apps)
Run all applications in parallel using Turbo:
```bash
pnpm dev
```
This will start all NestJS and Next.js applications in watch mode.

#### Docker Compose (Full Stack)
To spin up the entire stack including Nginx, Backend APIs, Frontends, and Database:
```bash
docker-compose up --build
```

Access the services via local domains (configured in `nginx/nginx.conf`):
*   **Auth**: `http://auth.vcino.local`
*   **SaaS Admin**: `http://saas.vcino.local`
*   **Condo Manager**: `http://condo.vcino.local`
*   **Resident Portal**: `http://portal.vcino.local`

*(Note: Add these domains to your `/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts` pointing to `127.0.0.1`)*

## 🛠 Tech Stack

*   **Monorepo**: TurboRepo + pnpm workspaces
*   **Backend**: NestJS, Prisma, PostgreSQL
*   **Frontend**: Next.js 14+ (App Router), TailwindCSS, React
*   **Infrastructure**: Docker, Nginx, Redis

## 🤝 Contributing

1.  Create a feature branch.
2.  Commit changes using Conventional Commits.
3.  Open a Pull Request.

---
**Vcino Team** - 2026
