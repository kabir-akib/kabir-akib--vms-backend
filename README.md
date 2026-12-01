# Stark Group Vehicle Management System (VMS) — Backend

## Overview
A Java Spring Boot application providing REST APIs for the Stark Group Vehicle Management System. It handles authentication, vehicle management, business logic, and database operations.

## Features
- User Authentication and Login
- Protected REST API Endpoints
- Vehicle CRUD Operations
- Duplicate Vehicle Number Validation
- Input Validation and Error Handling
- MySQL Database Integration

## Technology Stack
- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Maven
- MySQL
- REST API

## API Endpoints

**Base URL:** `http://localhost:8080`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/login` | User Login |
| POST | `/api/v1/auth/logout` | User Logout |
| GET | `/api/v1/auth/me` | Get Current User |
| Various | `/api/v1/vehicles` | Vehicle Management |

## Database
The application uses MySQL with the database name `vms_db`.

Configure database credentials through environment variables:

- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`

Do not commit database credentials or other secrets.

## Run Locally

**Prerequisites:** Java JDK, MySQL Server, and Maven (or Maven Wrapper).

1. Clone the repository.
2. Create a MySQL database named `vms_db`.
3. Configure the required database environment variables.
4. Run the application:

```bash
.\mvnw.cmd spring-boot:run
```

The backend runs on port `8080` by default.

## Testing

Run the test suite:

```bash
.\mvnw.cmd test
```

## Live Backend

**Backend URL:** https://kabir-akib-vms-backend.onrender.com

## Related Repository

**Frontend:** https://github.com/kabir-akib/kabir-akib--vms-frontend

**Live Website:** https://stark-vms-netlify-app.netlify.app

---

Developed as part of the Stark
