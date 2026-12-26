# SymptomsChecker

SymptomsChecker is an ASP.NET Core 8 API that combines Google Gemini, text embeddings, symptom-to-specialist matching, and a doctor lookup service to turn a free-text symptom description into a specialist recommendation and a list of matching doctors.

> **Medical disclaimer:** This project is a technical demonstration and does not provide medical diagnosis or professional medical advice. For urgent or concerning symptoms, contact a qualified healthcare professional or emergency service.

## Features

- User creation and lookup endpoints
- Gemini-powered extraction of symptoms, suggested specialist, and urgency
- Symptom embedding and cosine-similarity matching against a medical taxonomy
- RAG-style doctor lookup with a general-practitioner fallback
- Swagger/OpenAPI documentation
- SQL Server or PostgreSQL database configuration
- Docker and Railway deployment support
- CORS enabled for cross-origin API clients

## Technology

- .NET 8 / ASP.NET Core
- Entity Framework Core 9
- SQL Server or PostgreSQL
- FluentValidation
- Google Gemini API
- Nomic embedding API
- Swashbuckle (Swagger)
- Docker

## Repository layout

The primary application is under `App.Api/`:

```text
App.Api/
  Controllers/       HTTP endpoints
  Configuration/     Dependency injection and database setup
  Middleware/        Central exception handling
  Validation/        Request validators
  wwwroot/           Generated symptom embedding data
  App.Application/   Application services and interfaces
  App.Domain/        Domain entities and enums
  App.Infrastructure/Data access and repositories
  App.Services.Test/ xUnit test project
```

The repository also contains a top-level copy of the application project structure. Use `App.Api/` for development and Docker builds.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server or PostgreSQL
- A Google Gemini API key
- A Nomic embedding API key
- Docker, if running in a container

## Configuration

Create or update `App.Api/appsettings.Development.json`, or provide environment variables. Do not commit API keys or database credentials.

| Key | Environment variable | Description |
|---|---|---|
| `DatabaseProvider` | `DatabaseProvider` | `SqlServer` or `PostgreSQL` |
| `ConnectionStrings:MasterConnection` | `ConnectionStrings__MasterConnection` | Master database connection string |
| `Gemini:ApiKey` | `Gemini__ApiKey` | Google Gemini API key |
| `Gemini:Endpoint` | `Gemini__Endpoint` | Gemini `generateContent` endpoint |
| `HuggingFace:ApiKey` | `HuggingFace__ApiKey` | Nomic embedding API credential |
| `HuggingFace:ModelId` | `HuggingFace__ModelId` | Optional embedding model identifier |

Example environment variables:

```bash
export DatabaseProvider=SqlServer
export ConnectionStrings__MasterConnection='Server=localhost;Database=SymptomsChecker;User Id=sa;Password=<password>;TrustServerCertificate=True'
export Gemini__ApiKey='<gemini-api-key>'
export Gemini__Endpoint='https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent'
export HuggingFace__ApiKey='<nomic-api-key>'
```

The service currently loads precomputed embeddings from `App.Api/wwwroot/symptom_embeddings.json`. Database doctor records are implemented by an in-memory repository in `App.Infrastructure/Repository/DoctorRepository.cs`.

## Run locally

Restore and run from the API directory:

```bash
cd App.Api
dotnet restore App.Api.sln
dotnet run --project App.Api.csproj
```

The HTTP launch profile uses `http://localhost:5274`. Swagger is available at:

```text
http://localhost:5274/swagger
```

You can also run the solution from the repository root:

```bash
dotnet restore App.Api/App.Api.sln
dotnet run --project App.Api/App.Api.csproj
```

## API endpoints

### Analyze symptoms

```http
POST /api/AISymptomsMapping?symptoms=chest%20pain%20and%20shortness%20of%20breath
```

Returns the suggested specialist, urgency level, matching doctors, and a user-friendly summary.

### Generate embeddings

```http
POST /api/AISymptomsMapping/GenerateAndSaveEmbeddingsFile
```

Rebuilds the symptom embedding file using the configured embedding provider.

### Create a user

```http
POST /api/User
Content-Type: application/json

{
  "email": "user@example.com",
  "firstName": "Alex",
  "lastName": "Morgan",
  "password": "replace-me",
  "role": 0,
  "status": 1
}
```

The valid numeric values for `role` and `status` are defined in `App.Domain/Enums/UserRole.cs` and `App.Domain/Enums/UserStatus.cs`.

### List users

```http
GET /api/User
```

## Build and test

Build the solution:

```bash
dotnet build App.Api/App.Api.sln
```

Run tests:

```bash
dotnet test App.Api/App.Api.sln
```

The included test project currently contains a placeholder test.

## Docker

Build from the repository root:

```bash
docker build -t symptoms-checker .
```

Run with required configuration:

```bash
docker run --rm -p 8080:8080 \
  -e ASPNETCORE_URLS=http://+:8080 \
  -e Gemini__ApiKey='<gemini-api-key>' \
  -e Gemini__Endpoint='https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent' \
  -e HuggingFace__ApiKey='<nomic-api-key>' \
  symptoms-checker
```

Swagger will be available at `http://localhost:8080/swagger` for a local container run.
