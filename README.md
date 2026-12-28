# Zoo API

A REST API for managing zoos and animals, built with ASP.NET Core and Entity Framework Core on MySQL.

## Built with

- C# / .NET 6, ASP.NET Core Web API
- Entity Framework Core with the Pomelo MySQL provider

## Running locally

You need the .NET 6 SDK and a MySQL server.

1. Create the database:

   ```sql
   CREATE DATABASE uszoos;
   USE uszoos;
   CREATE TABLE Zoo (ZooID INT AUTO_INCREMENT PRIMARY KEY, ZooName VARCHAR(100), Location VARCHAR(100));
   CREATE TABLE Animal (AnimalID INT AUTO_INCREMENT PRIMARY KEY, AnimalName VARCHAR(100), SubSpecies VARCHAR(100));
   ```

2. Set your connection string without committing it:

   ```
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:MyConnection" "Server=127.0.0.1;Port=3306;Database=uszoos;User=<user>;Password=<password>"
   ```

3. Run it:

   ```
   dotnet run --project ZooAPI.csproj --launch-profile ZooAPI
   ```

The API listens on `http://localhost:5206`.

## Endpoints

| Method | Route | Does |
|---|---|---|
| GET | `/api/Zoos` | List all zoos |
| GET | `/api/Zoos/{id}` | Get one zoo |
| POST | `/api/Zoos` | Add a zoo |
| PUT | `/api/Zoos/{id}` | Update a zoo |
| DELETE | `/api/Zoos/{id}` | Delete a zoo |

`/api/Animals` supports the same five operations.

## Example

```
POST /api/Zoos
{ "zooName": "Queens Zoo", "location": "Queens" }
```

```json
{
  "statusCode": 201,
  "statusDescription": "Success: Zoo was created",
  "result": { "zooID": 3, "zooName": "Queens Zoo", "location": "Queens" }
}
```

Successful and not-found responses share this shape: `statusCode`, `statusDescription`, `result`.
