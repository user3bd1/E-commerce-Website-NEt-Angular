# E-Commerce Website — .NET & Angular

A full-stack e-commerce web application with an **ASP.NET Core API** and an **Angular client**, organised with a clean-architecture style solution (`API`, `Core`, `Infrastructure`, `client`). Shoppers can browse the catalogue, manage a basket, and go through checkout.

<!-- Screenshots: add shop, product detail, basket and checkout screenshots in docs/screenshots/ and link them here. -->

## Features

- Product catalogue served by the .NET API
- Shopping basket with a dedicated cart/basket service
- Checkout flow
- Layered back end: API → Core (domain) → Infrastructure (data/services)
- Docker Compose setup for local services

## Tech stack

- C# · ASP.NET Core
- Angular 21 (Angular CLI, Vitest for unit tests)
- Docker Compose (SQL Server and Redis)

## Project structure

```text
skinet/
  API/              ASP.NET Core Web API (controllers, DTOs, startup)
  Core/             Domain entities and interfaces
  Infrastructure/   Data access and service implementations
  client/           Angular application
  docker-compose.yml
  skinet.sln
```

## Getting started

### Prerequisites

- .NET SDK (version matching the solution)
- Node.js + Angular CLI (`npm install -g @angular/cli`)
- Docker (optional, for Compose services)

### Run the API

```bash
cd skinet
dotnet restore
dotnet run --project API
```

### Run the Angular client

```bash
cd skinet/client
npm install
ng serve
```

Open `http://localhost:4200/`. The app reloads automatically when source files change.

### Configuration

Docker Compose reads the SQL Server SA password from `skinet/.env` (copy `skinet/.env.example` and set `MSSQL_SA_PASSWORD`). The committed `appsettings.Development.json` contains only a `CHANGE_ME` placeholder — override the API connection string locally with the `ConnectionStrings__DefaultConnection` environment variable using the same password. Never commit a real password.

### Tests

```bash
cd skinet/client
ng test
```

## Notes

- The solution follows the “Skinet” e-commerce structure (API, Core, Infrastructure and Angular client). Work added on top includes the cart service and the basket and checkout functionality.
- When the API is running locally, explore its endpoints through the Swagger UI exposed by the API project.

## Roadmap

- [ ] Order history and user accounts
- [ ] Payment provider integration in test mode
- [ ] CI build for API and client
