# Car Rental Management System

A simple car rental API developed using .NET 8, ASP.NET Core Web API, Entity Framework Core and SQL Server.

## Requirements

- Visual Studio 2022
- .NET 8 SDK
- SQL Server
- SQL Server Management Studio (SSMS)

## Setup

1. Clone or download this repository.
2. Open `CarRentalSystem.sln` in Visual Studio.
3. Restore NuGet packages.
4. Open `src/CarRental.API/appsettings.json`.
5. Update the connection string according to your SQL Server instance.

Example:

```json
"ConnectionStrings": {
  "CarRental": "Server=localhost\\NUMANINSTANCE;Database=CarRentalDb;Trusted_Connection=True;TrustServerCertificate=True"
}
```

## Database Migration

Open Package Manager Console in Visual Studio:

**Tools → NuGet Package Manager → Package Manager Console**

Select `CarRental.Infrastructure` as the Default Project.

Run the following command to create the migration (only if migrations are not already included):

```powershell
Add-Migration InitialCreate -Project CarRental.Infrastructure -StartupProject CarRental.API -OutputDir Persistence\Migrations
```

Update the database:

```powershell
Update-Database -Project CarRental.Infrastructure -StartupProject CarRental.API
```

## Run the API

1. Set `CarRental.API` as the Startup Project.
2. Press `F5` or `Ctrl + F5`.
3. Open Swagger in your browser:

```text
https://localhost:<port>/swagger
```

Replace `<port>` with the port displayed when the application starts.

## Run Tests

Open Test Explorer in Visual Studio:

**Test → Test Explorer → Run All**

Or run from the solution directory:

```bash
dotnet test
```

