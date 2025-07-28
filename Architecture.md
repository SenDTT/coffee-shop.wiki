
---

## **3️⃣ Architecture (`Architecture.md`)**

```markdown
# 🏗 Architecture Overview

This project is built with a **microservices-style architecture** using Docker and MongoDB.

---

## 🔑 Main Components

- **Frontend (Next.js)** – Handles UI, routing, and seasonal themes
- **Backend (Express)** – Manages APIs for products, orders, authentication
- **Database (MongoDB)** – Stores users, products, orders, and blog posts
- **CI/CD Pipeline** – GitHub Actions for automated testing and deployment
- **Authentication** – Secure login using JWT and role-based access control

---

## 🗂 Folder Structure
coffee-shop/
├── backend/ # Express API
├── frontend/ # Next.js app
├── docker-compose.yml
├── docs/ # Documentation
└── scripts/ # Utility scripts


---

## 📦 CI/CD Pipeline
- Linting and testing on pull requests
- Docker image builds and pushes
- Auto-deployment to AWS and Vercel

