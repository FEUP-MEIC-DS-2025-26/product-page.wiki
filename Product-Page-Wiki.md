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
  mips_host
  mips_product_page
  mips_shopping_cart
  web
prisma/
docker-compose.yml
docker-compose.dev.yml
package.json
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

This guide covers setup, compilation, running, and testing.

## 1. Install Dependencies

```bash
npm install
```

## 2. Environment Variables

```bash
cp .env.example .env
```

Ensure database configuration is correct.

## 3. Start Backend Infrastructure

```bash
docker compose -f docker-compose.dev.yml up --build
```

## 4. Database Migrations

When modifying `schema.prisma`:

```bash
npx prisma migrate dev --name <description>
npx prisma generate
```

## 5. Running Applications

Run the full system:

```bash
npm run dev
```

Or per micro-frontend:

```bash
npm --prefix apps/mips_host run dev
npm --prefix apps/mips_product_page run dev
npm --prefix apps/mips_shopping_cart run dev
```

## 6. Compile / Build

Build everything:

```bash
npm run build
```

Build a specific app:

```bash
npm --prefix apps/mips_product_page run build
```

## 7. Testing

If tests exist:

```bash
npm test
```

Tests typically live under:

```
<app>/__tests__/
```

---

# APIs, Formats & Protocols

## OpenAPI & Swagger

Backend APIs must be documented using **OpenAPI 3**.

Documentation lives in:

```
docs/api/openapi.yaml
```


### Example OpenAPI Snippet

```yaml
paths:
  /api/products/{id}:
    get:
      summary: Get product by ID
```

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

# Sprint 1 Retrospective:

During this sprint, we achieved several positive outcomes: Jumpseller became fully operational, we successfully migrated the frontend to React, built pipelines, carried out tests, and completed the deployment.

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

