# Project Wiki

This wiki documents the architecture, responsibilities, technologies, development workflow, and API standards for the Product Page project.  
It includes an overview of team responsibilities, package management, reproducible environments, technical vision, development procedures, and API/format documentation.

---

## Overview

This project is developed collaboratively by multiple groups focusing on different sections of the Product Page.

### Groups Contributing to This Repository

- **Class 2 Group 1:** AI-Powered Recommendations/Bundling  
- **Class 2 Group 2:** Basic Product Information and Specifications  
- **Class 2 Group 3:** Edit Product Page & Product Customization  
- **Class 2 Group 4:** Product Listing and Browsing  

---

## Team Section Responsibilities

| Group | Section                                | Description |
|-------|----------------------------------------|-------------|
| 1     | Recommendations/Bundling (AI)          | Suggest products and generate bundled offers |
| 2     | Basic Product Info & Specs             | Product details (name, price, images, technical specs), actions (wishlist, chat with buyer, proceed to buy) |
| 3     | Edit Page & Customization              | Seller product page editing and customization options |
| 4     | Product Listing/Browsing               | Product listing pages, search filters, browsing UI |

---

## Table of Contents

- [Technical Stack](#technical-stack)
- [Libraries & Package Managers](#libraries--package-managers)
- [Reproducible Development Environment](#reproducible-development-environment)
- [Technical Vision & Architecture](#technical-vision--architecture)
- [Development Guide](#development-guide)
- [APIs, Formats & Protocols](#apis-formats--protocols)
- [Maintaining This Documentation](#maintaining-this-documentation)

---

# Technical Stack

- **Frontend:** React (with Next.js for monorepo structure)  
- **Micro-Frontend Architecture:** Module Federation  
- **Database:** PostgreSQL (Dockerized)  
- **ORM:** Prisma  
- **API Integration:** Jumpseller API  
- **Package Manager:** npm  
- **Containers:** Docker, docker-compose  

---

# Libraries & Package Managers

The organization supports different package managers—**npm, ivy, pip, composer**—but **this repository currently uses only npm**.

### npm (JavaScript / Node.js)

Used by all micro-frontends and backend systems.

Key libraries:

- React  
- React-DOM  
- React Router  
- @mui/material  
- @mui/icons-material  
- @module-federation/rsbuild-plugin  
- Backend: Next.js, Prisma  

---

# Reproducible Development Environment

The project relies on containerized tooling to ensure identical setups for all developers.

## Docker & Docker Compose

Two compose files exist:

- `docker-compose.dev.yml` — local development (recommended)  
- `docker-compose.yml` — production-like test environment  

### Start development environment

```bash
docker compose -f docker-compose.dev.yml up --build
```

Background mode:

```bash
docker compose -f docker-compose.dev.yml up -d --build
```

### Starting **only** the database manually

```bash
docker run --name product-db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=product-page \
  -p 5433:5432 \
  -d postgres:16
```

---

# Technical Vision & Architecture

This documentation must always reflect the current state of the system.

## Monorepo Structure

```
apps/
├─ mips_backend/
│  └─ src/
├─ mips_host/
├─ mips_product_page/
│  └─ src/
│     ├─ api/
│     └─ components/
├─ mips_shopping_cart/
cypress/
prisma/

```

## Module Federation Architecture

- Each micro-frontend builds independently and exposes modules.  
- `mips_host` loads MFEs dynamically at runtime.  
- Shared libraries (React, React-DOM, MUI) must use identical versions across all apps.  
- Remotes should fail gracefully without breaking the host.

## Architecture Maintenance Policy

The **Technical Vision** section must be updated whenever:

- Micro-frontend communication changes  
- Shared dependency versions change  
- Architectural boundaries shift  
- A new app/module is added  

PRs must include label: **architecture-update**.

---

# Development Guide

This guide covers how to run the project in **development** and how to prepare it for a **production-like environment**.

## Development (Local)

### 1. Start PostgreSQL (local dev)

Run a local PostgreSQL instance in Docker:

```bash
docker run --name product-db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=product-page \
  -p 5433:5432 \
  -d postgres:16
```

### 2. Install dependencies

The project uses pnpm as package manager:

```bash
pnpm install
```

### 3. Environment Variables

Create/update the .env file in the project root and ensure it contains:

```bash
DATABASE_URL="postgresql://postgres:postgres@localhost:5433/product-page?schema=public"
```

Ensure database configuration is correct.

### 4. Prisma migrations & seed (dev database)

From the Product Page app:

```bash
pnpm prisma migrate dev
pnpm prisma db seed

cd apps/mips_product_page
```

These commands apply the schema to the dev database and seed initial data.

### 5. API & frontend in development

Still inside apps/mips_product_page:

#### Database API (terminal 1):
```bash
pnpm run dev:api
```

#### Frontend (terminal 2):
```bash
pnpm run dev
```

#### Jumpseller API (terminal 3):
Create an .env file in mips_backend:
```bash
JUMPSELLER_LOGIN= REQUEST JUMPSELLER CREDENTIALS TO HEAD TEACHER
JUMPSELLER_TOKEN= REQUEST JUMPSELLER CREDENTIALS TO HEAD TEACHER
JUMPSELLER_SHOP_URL=made-in-portugal.jumpseller.com
PORT=3002
```
And then run:
```bash
cd apps/mips_backend
pnpm install
pnpm run dev 
```

The API and frontend will run concurrently in dev mode.

### 6. OpenAPI / Swagger (dev tooling)

To visualise the openapi.yaml locally with Swagger UI:

```bash
docker run -p 8080:8080 \
  -e SWAGGER_JSON=/openapi.yaml \
  -v ${PWD}/openapi.yaml:/openapi.yaml \
  swaggerapi/swagger-ui
```

Then open in the browser:
```bash
http://localhost:8080
```

### 7. Tests (dev)

The project includes unit/integration tests and Cypress tests:

```bash
pnpm test      # unit/integration tests
pnpm cy:open   # open Cypress UI
```

Typical test location:
```bash
apps/mips_product_page/src/__tests__/
```

---

# APIs, Formats & Protocols

## OpenAPI & Swagger

All backend API specifications are documented using OpenAPI 3.0.

The API contract lives in:

```bash
openapi.yaml
```

This file defines all endpoints used by the Product Page, including:
- product listing
- product details
- product recommendations

It specifies the following for each endpoint:
- route path
- HTTP method
- request parameters
- request body (if applicable)
- response schemas
- data types
- example responses
- error codes

## Viewing the API Documentation (Swagger UI)

You can view the OpenAPI specification using Swagger UI.

### Option 1 — Local Swagger UI (Docker)

Run:

```bash
docker run -p 8080:8080 -e SWAGGER_JSON=/openapi.yaml -v ${PWD}/openapi.yaml:/openapi.yaml swaggerapi/swagger-ui
```

Then open in a browser:

```bash
http://localhost:8080
```

### Option 2 — Online Swagger Editor

1. Go to: https://editor.swagger.io  
2. Paste or import the content of "openapi.yaml"

Both options render the full interactive API documentation.

## Example OpenAPI Snippet

paths:
  /api/products/{id}:
    get:
      summary: Get product by ID
      responses:
        '200':
          description: Successful response

---

## Formats

| Format | Purpose |
|--------|---------|
| **JSON** | Request/response payloads |
| **YAML** | OpenAPI specifications |
| **SQL** | Database migrations via Prisma |
| **MD** | Documentation |

---

## Protocols

- **HTTP/HTTPS** — API interactions  
- **JSON** — primary data exchange format  
- **Module Federation runtime protocol** — front-end integration  

---

## CLI Usage

Frequently used commands:

```bash
npm run dev
npm run build
npm test
docker compose up --build
npx prisma migrate dev
```

---

# Sprint 1 Retrospective (Team 2)

During this sprint, we achieved several positive outcomes: Jumpseller became fully operational, we successfully migrated the frontend to React, built pipelines.

The less positive outcomes were the tests, which where working until the integration with Jumpseller, so we have to redo them in the next sprint. We also tried to deploy to Google Cloud but unfortunately we couldn't deploy the API until the end of this sprint, so we are going to deploy it in the next one.

Nevertheless, there were aspects that could have gone better. The information regarding Jumpseller was not publicly available, which meant we had to rely on another group and this caused delays. Furthermore, we only gained access to the assessment parameters very close to the end of the sprint, as they were not communicated during lectures or practical sessions, and we only noticed their publication on Moodle at the last minute.

For the next sprint, it will be essential to ask the lecturers to align their expectations with us more clearly, in order to avoid delays and ensure greater transparency and efficiency in teamwork.

---

# Maintaining This Documentation

To keep this wiki accurate:

- Update this document when architecture or dependencies change.  
- API updates must modify the OpenAPI spec.  
- PRs must include **documentation-update** when relevant.  
- New developers must be able to onboard using this page alone.

---

