## Prerequisites
- .NET 6 SDK  
- Docker & Docker Compose  
- (Optional) Node.js & npm for SPA

## Local Build & Run
1. `dotnet restore`  
2. `dotnet build`  
3. Update `appsettings.json` with your PostgreSQL connection.  
4. Migrate database:
   ```bash
   dotnet ef database update \
     --project Infrastructure/ \
     --startup-project Todo.Web.Api/
   ```  
5. Run services:
   ```bash
   dotnet run --project Todo.Web.Api/
   dotnet run --project Todo.Web/
   ```

## Docker
```bash
docker-compose up --build
```
- API → http://localhost:5000  
- UI  → http://localhost:5001
