# Practical 11 - Smart Campus Service Portal

**Student:** Vansh Lalwani  
**Enrollment No.:** 92410103154  
**Subject:** 01CE1523 - .NET Technologies  
**Experiment 11:** Develop Smart Campus Service Portal - Feature Extension (Integrate MVC + Database + API).

## Technology
- ASP.NET Core MVC (.NET 8)
- Entity Framework Core 8
- SQLite database
- REST API endpoints

## Features
- Dashboard with total, pending and completed request counts.
- Recent campus service requests.
- Create service requests with model validation.
- Update request status and delete requests.
- REST API to list, retrieve and create requests as JSON.
- SQLite database created automatically and seeded with two sample requests.

## Run locally
1. Install the .NET 8 SDK.
2. From this project folder, run:
   ```bash
   dotnet restore
   dotnet run
   ```
3. Open the local URL printed by ASP.NET Core.
4. Visit `/api/requests` to view the service request API response in JSON.

## Database
The connection string in `appsettings.json` uses a local SQLite file named `campus.db`. EF Core creates the database on first run using `EnsureCreated()`.
