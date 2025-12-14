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

- **Frontend:** React (with Rsbuild for performance)
- **Micro-Frontend Architecture:** Module Federation (Rsbuild Plugin)
- **Database:** PostgreSQL (Dockerized)
- **ORM:** Prisma
- **API Integration:** Jumpseller API
- **Observability:** OpenTelemetry (Jaeger for visualization)
- **Package Manager:** pnpm
- **Containers:** Docker, docker-compose

---

# Libraries & Package Managers

### pnpm (JavaScript / Node.js)

Used by all micro-frontends and backend systems within the monorepo structure.

Key libraries:
- **Frontend**: React, React-DOM, @mui/material, @module-federation/rsbuild-plugin
- **Backend**: Next.js, Express, Prisma
- **Observability**: @opentelemetry/sdk-node, @opentelemetry/sdk-trace-web

---

# Reproducible Development Environment

The project relies on containerized tooling to ensure identical setups for all developers.

## Docker & Docker Compose

Two compose files exist:
- docker-compose.dev.yml — Local development (Hot Reload, Debugging, Telemetry).
- docker-compose.yml — Production preview (Static builds, optimized images).

### Start development environment (Recommended)

This starts the Database, Redis, Backend, Frontend (with HMR) and Jaeger.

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
/
├─ apps/
│  ├─ mips_backend/       # Express API
│  │  └─ src/
│  ├─ mips_product_page/  # React Micro-Frontend (Remote)
│  │  └─ src/
│  │     ├─ api/
│  │     └─ components/
│  └─ mips_host/          # Container App (Host)
├─ cypress/
├─ prisma/                # Shared Database Schema
├─ docker-compose.dev.yml
└─ docker-compose.yml

```

# Module Federation Architecture

- Each micro-frontend builds independently and exposes modules.
- `mips_product_page` acts as a Remote.
- Shared libraries (React, React-DOM, MUI) use singleton versions to avoid conflicts.
- `publicPath: 'auto'` is configured to ensure assets load correctly in production environments.

## Observability & Telemetry
The project uses OpenTelemetry to trace requests across the Frontend and Backend.
- **Collector**: Jaeger (running in Docker)
- **Trace Propagation**: W3C Trace Context (headers are automatically injected in fetch requests).

### How to view Traces
1. Ensure `docker-compose.dev.yml` is running.
2. Generate traffic by navigating in the Frontend (http://localhost:3001).
3. Open Jaeger UI at http://localhost:16686.
4. Select `mips_product_page` or `mips_backend` in the "Service" dropdown and click "Find Traces".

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

## [DEPLOYMENT FRONTEND LINK](https://t2-web-1063861730054.europe-west1.run.app/)
## [MIPS FRONTEND LINK](https://microfrontend-host-1054126107932.europe-west1.run.app/product/32863784)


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

# Sprint 3 Retrospective (Team 2)

In this sprint we added more test coverage, implemented dark/light mode, and got the reviews' average indicator operational. The História field now fetches its content correctly, and we created a fallback mockup for the page for products not found. The split-screen UI was developed, and we successfully integrated various microservices from other teams like the wishlist, product reporting, bundle recommendations, user authentication, chat with vendor, product certification and product customization.

The timing of microservices integrations could have been more strategic. Integrations came later in the sprint than ideal, compressing the testing window and limiting our ability to identify integration issues comprehensively, leading to some frustration.

---

# Maintaining This Documentation

To keep this wiki accurate:

- Update this document when architecture or dependencies change.  
- API updates must modify the OpenAPI spec.  
- PRs must include **documentation-update** when relevant.  
- New developers must be able to onboard using this page alone.

---

