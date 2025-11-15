# Product Page Wiki

## Overview

This wiki documents the design, responsibilities, technologies, and best practices for the Product Page. Four groups are collaborating:

- **Group 2:** Basic Product Information and Specifications
- **Group 3:** Edit Product Page & Product Customization
- **Group 1:** AI-Powered Recommendations/Bundling
- **Group 4:** Product Listing and Browsing

## Team Section Responsibilities

| Group | Section                                | Description                                          |
|-------|----------------------------------------|------------------------------------------------------|
| 2     | Basic Product Info & Specs             | Name, price, images, technical details, ratings      |
| 3     | Edit Page & Customization              | Users/admins edit products, configure custom options |
| 1     | Recommendations/Bundling (AI)          | Suggest products, create bundles, personalization    |
| 4     | Product Listing/Browsing               | Browsing filters, sorting, pagination, category view |

---

## Technical Stack

- **Frontend:** React (with Next.js for monorepo structure)
- **Database:** PostgreSQL (Dockerized for local dev)
- **ORM:** Prisma
- **API Integration:** Jumpseller API
- **Package Manager:** npm
- **Containers:** Docker, docker-compose

---

## Development Environment

- **Installing Dependencies**  
  Run after cloning:
  ```
  npm install
  ```
- **Starting Services**  
  Use Docker Compose (recommended):
  ```
  docker-compose up -d
  ```
  Or start only the database:
  ```
  docker run --name product-db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=product-page -p 5433:5432 -d postgres:16
  ```
- **Environment Variables**  
  Copy and configure:
  ```
  cp .env.example .env
  ```
- **Database Migrations**  
  After changing the Prisma schema:
  ```
  npx prisma migrate dev --name <description>
  npx prisma generate
  ```
- **Starting the Web App**
  ```
  npm run dev:web
  ```

---

## Project Documentation Checklist

- [x] **Libraries included via package manager (npm)**
- [x] **Reproducible dev environment (Docker, docker-compose)**
- [x] **Technical vision documentation is kept up-to-date**
- [x] **Development guide (install/test/run steps)**
- [x] **APIs, formats, and protocols are documented (OpenAPI, Swagger, CLI usage, file formats)**
- [x] **Team retrospectives and overall retrospectives are documented**
- [x] **Each retrospective includes verifiable action points for improvement**

---

## Contributing Guidelines

- **Branching:** Feature branches (e.g., `feature/12-product-timeline`)
- **Commits:** Use Conventional Commits (e.g., `feat: add product specs section`)
- **PRs:** Keep pull requests small and reference the issue number
- **Documentation:** Document new scripts, migrations, environment variables

---

## Team Workflow

- Each group tracks updates in their section.
- Retrospectives should record improvements and resolved blockers, with action points.
- Technical and setup documentation is continuously updated by all groups.