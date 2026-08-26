
# Architecture & Technical Direction

## Overview

The project uses a monorepo structure.

The application is divided into separate frontend, backend, and shared database concerns while remaining inside a single repository.

The current structure is:

```text
multi-vendor-saas
│
├── apps
│   │
│   ├── web
│   │   └── Next.js
│   │
│   └── api
│       └── Node.js + Express.js
│
├── packages
│   │
│   └── db
│       └── PostgreSQL + Drizzle
│
├── docker-compose.yml
├── package.json
└── pnpm-workspace.yaml
```

---

# Monorepo

The project uses a pnpm workspace-based monorepo.

The monorepo provides:

* Centralized dependency management.
* Shared tooling.
* Shared TypeScript configuration where needed.
* A single project repository.
* Easier coordination between frontend and backend.
* The ability to add shared packages later.

The project does not currently introduce unnecessary workspace packages.

Packages should be extracted only when a real shared concern appears.

---

# Web Application

The frontend lives in:

```text
apps/web
```

The application uses Next.js.

The frontend is responsible for:

* Customer-facing storefronts.
* Authentication flows.
* Vendor interfaces.
* Administrative interfaces.
* Cart and checkout UI.
* Order views.
* Product browsing.
* Server-Sent Events consumption where required.

The frontend communicates with the backend API for business operations.

Business rules should not depend solely on frontend enforcement.

---

# API

The backend lives in:

```text
apps/api
```

The API uses Node.js and Express.js.

The backend is responsible for:

* Authentication.
* Authorization.
* Domain business logic.
* Database access.
* Checkout processing.
* Stock updates.
* Order creation.
* Vendor operations.
* Administrative operations.
* SSE event delivery.

The backend is the source of truth for business rules.

---

# Database

The project uses PostgreSQL.

PostgreSQL is responsible for:

* Persistent domain data.
* Transactions.
* Constraints.
* Concurrency control.
* Atomic checkout operations.

The local database runs through Docker.

Conceptually:

```text
Application
     │
     ▼
Drizzle ORM
     │
     ▼
PostgreSQL
```

---

# Drizzle ORM

Drizzle is used for:

* Database schema definition.
* Type-safe queries.
* Migrations.
* Database access from the API.

The database package currently lives at:

```text
packages/db
```

This keeps database configuration and schema concerns separate from the API application.

The API consumes the database package rather than independently defining database configuration.

---

# Local Development

The current local development environment includes:

```text
Frontend
→ Next.js

Backend
→ Node.js + Express.js

Database
→ PostgreSQL through Docker
```

The development environment can be started from the repository root.

The root scripts orchestrate the workspace applications.

The exact scripts and commands are maintained in the repository rather than duplicated throughout this documentation.

---

# High-Level Request Flow

A typical request follows:

```text
Browser
   │
   ▼
Next.js Application
   │
   ▼
Express API
   │
   ▼
Business Logic
   │
   ▼
Drizzle ORM
   │
   ▼
PostgreSQL
```

The frontend should not directly perform domain database operations.

The backend owns business logic and data access.

---

# Real-Time Updates

The current real-time direction uses Server-Sent Events.

SSE is suitable for server-to-client updates such as:

* New vendor orders.
* Order status updates.
* Other server-originated notifications.

Conceptually:

```text
Server Event
      │
      ▼
SSE Connection
      │
      ├── Vendor Dashboard
      └── Other relevant clients
```

The POC does not introduce WebSockets without a requirement for bidirectional real-time communication.

SSE implementation details, connection scaling, and event infrastructure will be addressed when the feature is implemented.

The initial requirement is to introduce a meaningful real-time capability without prematurely building distributed event infrastructure.

---

# Object Storage

Files should not be stored directly inside PostgreSQL.

Object storage is intended for:

* Product images.
* Product videos where supported.
* Other future uploaded assets.

The database stores metadata and references to stored objects.

Conceptually:

```text
Client
   │
   ▼
Object Storage
   │
   ▼
Stored File
   │
   ▼
URL / Metadata
   │
   ▼
PostgreSQL
```

The exact upload flow will be decided during implementation.

---

# Deployment Direction

The current POC deployment direction is:

```text
Next.js
→ Vercel

Express API
→ Render

PostgreSQL
→ Supabase

Object Storage
→ Supabase Storage
```

This direction is selected to reduce infrastructure complexity during the POC stage.

The goal is to deploy a working system before introducing cloud infrastructure complexity.

---

# Future Deployment Evolution

The architecture can later evolve toward a more infrastructure-oriented deployment model.

Potential future directions include:

* AWS.
* Containerized application deployment.
* Managed databases.
* Dedicated object storage.
* CDN.
* Load balancing.
* Caching.
* Background workers.
* Message queues.
* Distributed event infrastructure.

These capabilities are intentionally not part of the initial POC architecture.

The project should first establish correct domain behavior before solving hypothetical scaling problems.

---

# Architecture Principles

The current architecture follows these principles:

### Start simple

Do not introduce infrastructure before there is a real requirement.

### Backend owns business rules

Frontend restrictions are not security or authorization.

### Database protects data consistency

Critical operations such as checkout rely on PostgreSQL transactions and constraints.

### Separate concerns

Frontend, API, and database responsibilities remain distinct.

### Evolve when necessary

The architecture should be extendable without prematurely implementing distributed systems.