## Overview

This wiki documents the design, responsibilities, technologies, and best practices for the Product Page. Four groups are currently on this repository collaborating:

- **Class 2 Group 1:** AI-Powered Recommendations/Bundling
- **Class 2 Group 2:** Basic Product Information and Specifications
- **Class 2 Group 3:** Edit Product Page & Product Customization
- **Class 2 Group 4:** Product Listing and Browsing

## Team Section Responsibilities

| Group | Section                                | Description                                          |
|-------|----------------------------------------|------------------------------------------------------|
| 1     | Recommendations/Bundling (AI)          | Suggest products and create bundles                  |
| 2     | Basic Product Info & Specs             | Product exposition (Name, price, images, technical details, etc), Action Buttons (Add to wishlist, Chat with Buyer, Proceed to Buy)               |
| 3     | Edit Page & Customization              | Sellers' product page edit action, Product personalization section |
| 4     | Product Listing/Browsing               | Listing of products and Browsing filters             |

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