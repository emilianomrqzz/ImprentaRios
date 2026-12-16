# Imprenta Ríos

![Build: not configured](https://img.shields.io/badge/build-not%20configured-lightgrey) ![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk) ![License: not specified](https://img.shields.io/badge/license-not%20specified-lightgrey)

[English](README.md) | [Español](README.es.md)

A web application for managing print shop orders and supporting daily operations: customers, designs, production schedules, inventory, workshop, and maintenance.

## Technologies

- **Frontend:** React, TypeScript, Vite, and Axios.
- **Backend:** Java 21, Spring Boot, and Spring Security.
- **Database:** MongoDB.
- **Authentication:** JWT with permissions based on employee roles.

## Features

- Manage orders and customers, and track each order's status.
- Register and view designs. **Files are not uploaded to the server**; only their names and technical details are stored.
- Manage delivery calendars and production schedules.
- View assignments and report job progress.
- Track supplies, materials, and inventory movements.
- Register machinery and maintenance.
- Role-based access for Owner, Secretary, Design, and Manufacturing.

## Repository structure

```text
.
├── imprenta-frontend/
│   └── src/
│       ├── components/   # Reusable components
│       ├── context/      # Session state
│       ├── hooks/        # Reusable screen logic
│       ├── pages/        # Screens
│       ├── routes/       # Application routes
│       ├── services/     # HTTP communication with the backend
│       ├── types/        # TypeScript data types
│       └── utils/        # Helper functions
└── imprenta-backend/
    └── src/main/java/.../
        ├── auth/         # JWT and security
        ├── calendarizacion/
        ├── inventario/
        ├── mantenimiento/
        ├── pedidos/
        ├── usuarios/
        ├── config/
        └── exceptions/
```

In the backend, **controllers** receive HTTP requests, **services** apply business rules, and **repositories** access MongoDB. DTOs represent data coming into and going out of the API.

## Development requirements

- Java 21.
- Node.js and npm, compatible with the project's Vite version.
- A local MongoDB instance or an instance reachable through a URI.

## Configuration

The backend environment template is located at `imprenta-backend/.env.example`. From the repository root, create the backend environment file:

**Windows PowerShell**

```powershell
Copy-Item .\imprenta-backend\.env.example .\imprenta-backend\.env
```

**macOS or Linux**

```sh
cp imprenta-backend/.env.example imprenta-backend/.env
```

Edit `imprenta-backend/.env` and set `APP_JWT_SECRET` to a random key of at least 32 characters. To create the initial accounts, set passwords for `APP_ADMIN_PASSWORD` and, if needed, `APP_SECRETARIA_PASSWORD`. The backend does not create those accounts when their passwords are empty.

Create the frontend environment file as well:

**Windows PowerShell**

```powershell
Copy-Item .\imprenta-frontend\.env.example .\imprenta-frontend\.env.local
```

**macOS or Linux**

```sh
cp imprenta-frontend/.env.example imprenta-frontend/.env.local
```

Environment files contain local configuration and must not be committed. The `.env.example` files are templates.

## Run locally

Start MongoDB first. In a terminal, start the backend from its directory:

**Windows PowerShell**

```powershell
Set-Location .\imprenta-backend
.\mvnw.cmd spring-boot:run
```

**macOS or Linux**

```sh
cd imprenta-backend
./mvnw spring-boot:run
```

In another terminal, install dependencies and start the frontend:

**Windows PowerShell**

```powershell
Set-Location .\imprenta-frontend
npm ci
npm run dev
```

**macOS or Linux**

```sh
cd imprenta-frontend
npm ci
npm run dev
```

Vite serves the frontend and forwards requests beginning with `/api` to the backend at `http://localhost:8080`. The web application is available at the local address reported by Vite, usually `http://localhost:5173`.

## Frontend and backend communication

Screens use the services in `imprenta-frontend/src/services/` to call the REST API. Axios, centralized in `services/api.ts`, sets the base URL, attaches the JWT, and handles expired sessions.

For example, `GET /api/pedidos` retrieves orders, and `PATCH /api/pedidos/{id}/estado` changes an order's status. The backend validates the request, runs the business logic, reads or updates MongoDB, and returns a JSON response.

Login uses `POST /api/empleados/login`. The frontend stores the returned token and sends it in subsequent requests as `Authorization: Bearer ...`.

Frontend routes restrict screens by role to guide navigation. **The backend also enforces data authorization** with Spring Security; hiding or restricting a screen in the browser does not replace that protection.

## Validation

Run the frontend checks from `imprenta-frontend/`:

**Windows PowerShell**

```powershell
npm run build
npm run lint
```

**macOS or Linux**

```sh
npm run build
npm run lint
```

Run the backend tests from `imprenta-backend/`:

**Windows PowerShell**

```powershell
.\mvnw.cmd test
```

**macOS or Linux**

```sh
./mvnw test
```

## Team

Emiliano Márquez Esquer

José Adolfo Ortega Ruiz

María José Enriquez Lara

Chris Fitch Lopez

Dana Lucía Ríos Rendón

## Course

Capstone Project
