# Project Wiki

This wiki documents the architecture, responsibilities, technologies, development workflow, and API standards for the Product Page project.  
It includes an overview of team responsibilities, package management, reproducible environments, technical vision, development procedures, and API/format documentation.

---

## Overview

This repository is developed by Class 2 Group 2 focusing on Basic Product Information and Specifications for the Product Page, obtained from Jumpseller.

Section | Description
-- | --
Basic Product Info & Specs | Product details (name, price, images, technical specs), dummy actions (wishlist, chat with buyer, proceed to buy)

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
docker run --name t2-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=gyokeres \
  -e POSTGRES_DB=product-page \
  -p 5432:5432 \
  -d postgres:15
```

### 2. Install dependencies

The project uses pnpm as package manager:

```bash
pnpm install
```

### 3. Environment Variables

Create/update the .env file in the project root and ensure it contains:

```bash
DATABASE_URL="postgresql://postgres:gyokeres@localhost:5432/product-page"
```

Ensure database configuration is correct.

### 4. Prisma migrations & seed (dev database)

Apply the schema to the dev database:
```bash
npx prisma db push --schema=./prisma/schema.prisma
```

### 5. API & frontend in development

Still inside apps/mips_product_page:

#### Database API (terminal 1):
```bash
cd apps/mips_backend
$env:DATABASE_URL="postgresql://postgres:gyokeres@localhost:5432/product-page"
$env:PORT="3103"
pnpm dev
```

#### Frontend (terminal 2):
```bash
cd apps/mips_product_page
$env:REACT_APP_API_BASE="http://localhost:3103/api"
pnpm dev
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

## [DEPLOYMENT LINK](https://t2-web-1063861730054.europe-west1.run.app/)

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

# Sprint 2 Retrospective (Team 2)

We started by reviewing the infrastructure documentation at https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/Infrastructure#how-to-integrate to identify the repositories included in the new infrastructure.

First, we updated the gateway in routes.json to connect our deployment with the main site (https://github.com/FEUP-MEIC-DS-2025-26/MIPS-Gateway-Routes/blob/main/routes.json). Then, we cloned the frontend repository (https://github.com/FEUP-MEIC-DS-2025-26/MIPS-Frontend-Host-Module-Federation) and created the feat/product-page branch to add our frontend, as seen in the commit history (https://github.com/FEUP-MEIC-DS-2025-26/MIPS-Frontend-Host-Module-Federation/commits/feat/product-page/).

Afterward, we proceeded with setting up the Pub/Sub and integrating the reviews microservice.

However, all of these tasks were completed with some difficulty and frustration. We faced communication issues and a lack of clarity regarding some details on how the integration with the main website was going to proceed. Additionally, we encountered general setbacks, such as the GitHub Actions outage and unexpected modifications to the dummy products in the Jumpseller database.

For the next step, more integrations with more microservices are expected.

---

# Maintaining This Documentation

To keep this wiki accurate:

- Update this document when architecture or dependencies change.  
- API updates must modify the OpenAPI spec.  
- PRs must include **documentation-update** when relevant.  
- New developers must be able to onboard using this page alone.

---

