# Rental Management API

An ASP.NET Core Web API for keeping track of rental property: landlords, buildings,
apartments, tenants, leases, rent payments and maintenance requests. There is no
front end; you call the endpoints directly or through Swagger UI.

## What it does

- Creating a landlord also creates an ASP.NET Core Identity user from an email and
  password, and the landlord row shares that user's id.
- Buildings have an address (city and country required). Apartments belong to a building
  and a landlord; unit numbers are stored in upper case and must be unique within a building.
- Leases link an apartment to a tenant, with a start date, an optional end date, a rent
  amount, an optional deposit and a payment frequency (daily to yearly).
- A lease is active until its end date passes. Only active leases can have their rent or
  payment frequency changed. Terminating a lease sets its end date to today, and renewing
  requires a new end date later than the current one.
- Money is an amount plus a 3-letter currency code. Rent increases and deposit changes
  must use the same currency as the rent.
- Payments are recorded against a lease with an amount, date, method and notes.
- Maintenance requests have a category, priority (Low to Emergency) and status
  (Open, Scheduled, Closed). Completing one closes it and records optional labor and
  parts costs; a closed request can't be scheduled or completed again.
- Tables use row versions, so concurrent edits fail instead of overwriting each other.

## How it's built

C# on .NET 9, with Entity Framework Core and SQL Server. The solution has three projects:

- `Business` - domain entities, value objects (`Money`, `Address`), services and repository
  interfaces. Services return a `Result` with an error type instead of throwing.
- `Infrastructure` - the EF Core `AppDbContext`, entity configurations, migrations,
  repositories and the Identity service.
- `Presentation` - API controllers and request contracts, with Swagger in development.

## Running it

1. Change `DefaultConnection` in `Presentation/appsettings.json` and
   `Presentation/appsettings.Development.json` to point at your SQL Server.
2. Create the database from the migrations:
   `dotnet ef database update --project Infrastructure --startup-project Presentation`
3. Run the API with `dotnet run --project Presentation` and open `/swagger`.
