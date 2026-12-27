# Lab 01 – Understanding RAG Architecture

## 1. Context

Northwind Retail runs a warehouse desk that answers questions such as `What is the total of ORD-1001?`. A chat model does not automatically know the live order row or the packing note that arrived this morning. **Retrieval-Augmented Generation (RAG)** retrieves those facts first, then asks the model to answer from that evidence.

The local Knowledge Operations Platform uses:

| Stage | Local component | Responsibility |
| --- | --- | --- |
| 1 Ingest | Inbox folder and SQL Server | Accept a new packing note, SOP, or invoice |
| 2 Extract | .NET extractors | Read text from `.txt`, `.docx`, and `.pdf` |
| 3 Chunk | .NET chunker | Split long documents into overlapping passages |
| 4 Embed | Ollama `nomic-embed-text` | Turn each passage into a vector |
| 5 Store | PostgreSQL with pgvector | Keep chunk text, metadata, and vectors |
| 6 Retrieve | pgvector plus SQL Server | Find passages and live order facts |
| 7 Generate | Groq, or Ollama `llama3.2:1b` | Answer only from the retrieved context |

Redis caches the last retrieval for a question so a repeated warehouse question does not re-embed immediately.

This lab starts the local services, proves each dependency is reachable, and prints the platform pipeline. Later labs implement each stage.

## 2. Goal

Create a .NET 10 console application named `RagArchitecture`.

When SQL Server, pgvector, Redis, and Ollama are running, the application must print:

```text
SQL Server: ready
PostgreSQL pgvector: ready
Redis: ready
Ollama: ready
1 Ingest
2 Extract
3 Chunk
4 Embed
5 Store
6 Retrieve
7 Generate
Scenario: ORD-1001 Northwind Retail total 32.08
```

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-pgvector
docker start learnpath-redis
docker start learnpath-ollama
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-pgvector -e POSTGRES_USER=learnpath -e POSTGRES_PASSWORD=LearnPath!2026 -e POSTGRES_DB=learnpath -p 5433:5432 pgvector/pgvector:pg16
docker run -d --name learnpath-redis -p 6379:6379 redis:7
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
docker exec learnpath-ollama ollama pull llama3.2:1b
```

Wait until SQL Server accepts connections. The first start can take about 20 seconds.

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab01
cd C:\LearnPath\Module09\Lab01
dotnet new console -n RagArchitecture -f net10.0
cd RagArchitecture
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
dotnet add package Npgsql --version 10.0.4
dotnet add package StackExchange.Redis --version 2.8.16
```

### Step 2 – Replace Program.cs

```csharp
using Microsoft.Data.SqlClient;
using Npgsql;
using StackExchange.Redis;

await CheckSqlServerAsync();
await CheckPgvectorAsync();
await CheckRedisAsync();
await CheckOllamaAsync();

string[] stages =
[
    "1 Ingest",
    "2 Extract",
    "3 Chunk",
    "4 Embed",
    "5 Store",
    "6 Retrieve",
    "7 Generate"
];

foreach (string stage in stages)
{
    Console.WriteLine(stage);
}

Console.WriteLine("Scenario: ORD-1001 Northwind Retail total 32.08");

static async Task CheckSqlServerAsync()
{
    await using SqlConnection connection = new(
        "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await connection.OpenAsync();
    await using SqlCommand command = new("SELECT 1", connection);
    await command.ExecuteScalarAsync();
    Console.WriteLine("SQL Server: ready");
}

static async Task CheckPgvectorAsync()
{
    await using NpgsqlConnection connection = new(
        "Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
    await connection.OpenAsync();
    await using NpgsqlCommand command = new("CREATE EXTENSION IF NOT EXISTS vector", connection);
    await command.ExecuteNonQueryAsync();
    Console.WriteLine("PostgreSQL pgvector: ready");
}

static async Task CheckRedisAsync()
{
    await using ConnectionMultiplexer redis = await ConnectionMultiplexer.ConnectAsync("localhost:6379");
    await redis.GetDatabase().PingAsync();
    Console.WriteLine("Redis: ready");
}

static async Task CheckOllamaAsync()
{
    using HttpClient http = new() { Timeout = TimeSpan.FromSeconds(15) };
    using HttpResponseMessage response = await http.GetAsync("http://localhost:11434/api/tags");
    response.EnsureSuccessStatusCode();
    Console.WriteLine("Ollama: ready");
}
```

The application does not generate an answer yet. It proves the local platform can reach every service the later RAG labs use.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
SQL Server: ready
PostgreSQL pgvector: ready
Redis: ready
Ollama: ready
1 Ingest
2 Extract
3 Chunk
4 Embed
5 Store
6 Retrieve
7 Generate
Scenario: ORD-1001 Northwind Retail total 32.08
```

## 7. Verification

1. Confirm all four services print `ready`.
2. Confirm the seven RAG stages print in order.
3. Stop Redis with `docker stop learnpath-redis` and rerun. The application must fail before the pipeline prints.
4. Start Redis again with `docker start learnpath-redis`.
5. Confirm no API key is stored in `Program.cs`.
