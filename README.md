# ToDo gRPC Service

A small to-do service built with ASP.NET Core and gRPC. The same service methods are also available as a REST/JSON API through gRPC JSON transcoding, so clients can use either one.

**Stack:** .NET 10, gRPC, EF Core, SQL Server

## Features

- Create, read, list, update and delete to-do items
- One contract, [`todo.proto`](ToDoGrpc/Protos/todo.proto), defines both the gRPC and the REST API
- Input checks that return standard gRPC status codes, which transcoding maps to HTTP status codes
- Data stored in SQL Server, with EF Core migrations

## API

| gRPC method | REST endpoint | Description |
|---|---|---|
| `CreateToDo` | `POST /v1/todo` | Create an item |
| `ReadToDo` | `GET /v1/todo/{id}` | Get one item |
| `ListToDo` | `GET /v1/todo` | List all items |
| `UpdateToDo` | `PUT /v1/todo` | Update an item (the ID goes in the body) |
| `DeleteToDo` | `DELETE /v1/todo/{id}` | Delete an item |

| Case | gRPC status | HTTP status |
|---|---|---|
| Missing title or description, or an invalid ID | `INVALID_ARGUMENT` | 400 |
| Item does not exist | `NOT_FOUND` | 404 |

## Run it locally

You need the .NET 10 SDK and SQL Server. The default connection string in `ToDoGrpc/appsettings.json` uses a local SQL Server with Windows authentication.

```bash
git clone https://github.com/maimohammedfathi/gRPCProject.git
cd gRPCProject
dotnet tool install --global dotnet-ef
dotnet ef database update --project ToDoGrpc
dotnet run --project ToDoGrpc
```

- REST: `http://localhost:5231`
- gRPC: `https://localhost:7180` (gRPC needs HTTPS here; run `dotnet dev-certs https --trust` once if the certificate is not trusted)

### Try it over REST

Create an item:

```bash
curl -X POST http://localhost:5231/v1/todo -H "Content-Type: application/json" -d '{"title":"Learn gRPC","description":"Read the docs"}'
```

List all items:

```bash
curl http://localhost:5231/v1/todo
```

### Try it over gRPC

With [grpcurl](https://github.com/fullstorydev/grpcurl), from the repository root:

```bash
grpcurl -insecure -import-path ToDoGrpc -proto Protos/todo.proto localhost:7180 todoit.ToDoIt/ListToDo
```

## Project structure

```
ToDoGrpc/
  Protos/       Service contracts
  Services/     gRPC service implementations
  Data/         EF Core DbContext
  Models/       Database entity
  Migrations/   EF Core migrations
```

## Possible improvements

- Automated tests
- Paging for the list endpoint
- A fixed set of status values instead of free text
- Authentication
