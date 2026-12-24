# SkillSwap

Full-stack web application built with a **React + TypeScript + Vite** frontend and a **Spring Boot + Microsoft SQL Server (MSSQL)** backend.

## Repository Structure
```text
SkillSwap_Project/
├── frontend/    # React 19, TypeScript, Vite
└── backend/     # Spring Boot 3.5, Spring Data JPA, Flyway, MSSQL
```

## Prerequisites
- **Node.js** (LTS) and **npm**
- **Java 21+** and **Maven 3.9+**
- **Microsoft SQL Server** running on `localhost:1433`

## Getting Started

### 1. Backend (Spring Boot + MSSQL)
1. Create the database in SQL Server:
   ```sql
   CREATE DATABASE SkillSwapDb;
   ```
2. Configure environment variables (see [`backend/.env.example`](backend/.env.example)):
   ```powershell
   $env:DB_PASSWORD = "YourStrong@Password123"
   ```
3. Run the API:
   ```powershell
   cd backend
   mvn spring-boot:run
   ```
   Health check: `GET http://localhost:8080/api/v1/health`

See [`backend/README.md`](backend/README.md) for more details.

### 2. Frontend (React + Vite)
```powershell
cd frontend
npm install
npm run dev
```
The dev server runs at `http://localhost:5173`.
