# SkillSwap Backend

Spring Boot REST API configured for **Microsoft SQL Server (MSSQL)** with **Spring Data JPA** and **Flyway** migrations.

## Tech Stack
- Java 21 (compatible with JDK 21+)
- Spring Boot 3.5.0
- Spring Web, Spring Data JPA, Bean Validation
- Microsoft SQL Server JDBC Driver (`mssql-jdbc`)
- Flyway (`flyway-core`, `flyway-sqlserver`)
- Maven

## Project Structure
```text
backend/
├── pom.xml
├── .env.example
└── src/
    ├── main/
    │   ├── java/com/skillswap/backend/
    │   │   ├── SkillSwapApplication.java
    │   │   ├── config/          # CORS and app configuration
    │   │   ├── controller/      # REST controllers
    │   │   ├── dto/             # Request/response records & ApiResponse wrapper
    │   │   ├── entity/          # JPA entities & BaseEntity
    │   │   ├── exception/       # Custom exceptions & GlobalExceptionHandler
    │   │   ├── repository/      # Spring Data JPA repositories
    │   │   └── service/         # Business logic services
    │   └── resources/
    │       ├── application.yml
    │       ├── application-dev.yml
    │       └── db/migration/
    │           └── V1__init.sql
    └── test/
        ├── java/com/skillswap/backend/
        │   └── SkillSwapApplicationTests.java
        └── resources/
            └── application-test.yml
```

## Database Setup (MSSQL)
1. Ensure SQL Server is running and TCP/IP is enabled on port `1433`.
2. Create the database:
   ```sql
   CREATE DATABASE SkillSwapDb;
   ```
3. Set environment variables (see `.env.example`):
   - `DB_HOST` (default: `localhost`)
   - `DB_PORT` (default: `1433`)
   - `DB_NAME` (default: `SkillSwapDb`)
   - `DB_USERNAME` (default: `sa`)
   - `DB_PASSWORD` (required)

## Running Locally
```powershell
cd backend
$env:DB_PASSWORD = "YourStrong@Password123"
mvn spring-boot:run
```

Health check endpoint: `GET http://localhost:8080/api/v1/health`
