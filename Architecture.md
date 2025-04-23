## Layers
- **Domain**: Entities, value objects, repository & service interfaces  
- **Infrastructure**: EF Core DbContext, PostgreSQL mappings & repo implementations  
- **Application**: DTOs, service implementations, business logic  
- **Web API**: ASP.NET Core controllers exposing JSON endpoints  
- **Web UI**: Razor Pages (or SPA) consuming the API  

## Tech Stack
- .NET 6  
- ASP.NET Core  
- Entity Framework Core  
- PostgreSQL  
- Docker & Docker Compose  
- (Optional) React or Razor Pages for UI

## Folder Structure
```
/Todo_App
│
├─ Domain/
├─ Infrastructure/
├─ Application/
├─ Todo.Web.Api/
├─ Todo.Web/
└─ wiki/
   ├─ Overview.md
   ├─ Architecture.md
   ├─ Getting-Started.md
   └─ API-Endpoints.md
```
