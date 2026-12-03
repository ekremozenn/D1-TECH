<h1 align="center">D1-TECH · Place Management API</h1>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Core-Web_API-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/EF_Core-8.0-68217A?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
</p>

A layered **ASP.NET Core 8 Web API** for managing places and their details, secured with **JWT bearer authentication** and role-based authorization. It is built around a reusable **generic CRUD repository**, so new entities get full create/read/update/delete support with very little code.

## ✨ Features

- 🔐 **JWT authentication** with role-based access (`Admin`)
- 🧱 **Generic CRUD repository** – bulk create, update and delete, get by id, filtering, "contains" search and ordering
- 🔗 **Cross-table operations** – create, update and delete a place together with its related details in one request
- 📦 **Consistent responses** – every endpoint returns a `GenericResponseDto<T>`
- 🛡️ **Global exception middleware** for centralized error handling
- 🗺️ **AutoMapper** for entity ↔ DTO mapping
- 📖 **Swagger UI** with Bearer token support
- 🗄️ **EF Core migrations** applied automatically on startup

## 🏗️ Architecture

```
D1-TECH
├── D1-Tech.Application     → Web API: controllers, middleware, DI setup, Program.cs
├── D1-Tech.Service         → Business services, generic & page repositories
├── D1-Tech.Infrastructure  → EF Core DbContext, migrations, AutoMapper profiles
└── D1-Tech.Core            → Entities, DTOs, interfaces, constants
```

Dependencies point inward: `Application → Service / Infrastructure → Core`.

## 🚀 Getting Started

**Requirements:** .NET 8 SDK, SQL Server (LocalDB works)

```bash
git clone https://github.com/ekremozenn/D1-TECH.git
cd D1-TECH
dotnet run --project D1-Tech.Application
```

1. Set the `TechDB` connection string and `AppSettings:Secret` in `D1-Tech.Application/appsettings.json` (or with user secrets).
2. The database is created and migrated automatically on first run.
3. Open Swagger at `https://localhost:<port>/swagger`.

## 📡 Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/get-login-screen` | Log in and receive a JWT |
| `GET` | `/api/placeController/get-all-place` | List places |
| `GET` | `/api/placeController/get-by-id-place` | Get a place by id |
| `GET` | `/api/placeController/get-contains-place` | Search places |
| `POST` | `/api/placeController/create-many-place` | Create places in bulk |
| `PUT` | `/api/placeController/update-many-place` | Update places in bulk |
| `DELETE` | `/api/placeController/delete-many-place` | Delete places in bulk |
| `POST` / `PUT` / `DELETE` | `/api/placeController/*-cross-place` | Manage a place together with its details |

Place-detail endpoints follow the same pattern under `/api/placeDetailController` (e.g. `get-all-placeDetail`).

## 🛠️ Tech Stack

C# · .NET 8 · ASP.NET Core Web API · Entity Framework Core · SQL Server · AutoMapper · JWT · Swagger
