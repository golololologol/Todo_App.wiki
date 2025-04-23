# Todo App Wiki – Overview

Todo App is a task‑management system built on a .NET layered architecture. It demonstrates:
- Multi‑layer separation: Domain, Infrastructure, Application, Web API, Web UI
- CRUD operations for Users, Todo Lists, and Todo Tasks
- Data persistence with Entity Framework Core and PostgreSQL
- Containerized deployment using Docker & Docker Compose

## Core Features
- User registration and management  
- Create, view, update, and delete Todo Lists  
- Add, edit, and remove Tasks within lists  
- Simple, responsive web‑based UI  
- RESTful API for integrations  

## Component Roles
- **Domain**: Entities and service/repository interfaces  
- **Infrastructure**: EF Core DbContext, database mappings, repository implementations  
- **Application**: Business logic, DTOs, service implementations  
- **Web API**: ASP.NET Core controllers exposing JSON endpoints  
- **Web UI**: Razor Pages front‑end consuming the API  

## Documentation Pages
- [Architecture](Architecture.md) – Detailed layer breakdown  
- [Getting Started](Getting-Started.md) – Setup and run instructions  
- [API Endpoints](API-Endpoints.md) – Full endpoint reference
