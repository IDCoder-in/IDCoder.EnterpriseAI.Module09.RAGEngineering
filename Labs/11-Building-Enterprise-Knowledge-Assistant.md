# Lab 11 – Building an Enterprise Knowledge Assistant

## 1. Context

The warehouse desk needs one HTTP API for the morning shift. An enterprise knowledge assistant combines SQL Server order facts, pgvector retrieval, role filters, prompt augmentation, and generation.

This lab hosts that assistant at:

- `GET /health`
- `POST /api/knowledge/ask`

A Warehouse user asks about `ORD-1001` and receives an answer plus citation `DOC-PACK`. A Finance user can ask about margin.

## 2. Goal

Create a .NET 10 Web API named `KnowledgeAssistantApi`.

When the API is running:

- `GET /health` returns HTTP 200
- `POST /api/knowledge/ask` with role `Warehouse` returns HTTP 200, a non-empty answer, and citation `DOC-PACK`
- The Warehouse answer must not include margin `4.20`

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-pgvector
docker start learnpath-ollama
$env:GROQ_API_KEY = "<your-groq-key>"
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module09\Lab11
cd C:\LearnPath\Module09\Lab11
dotnet new webapi -n KnowledgeAssistantApi -f net10.0 --use-controllers
cd KnowledgeAssistantApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\KnowledgeAssistantApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using KnowledgeAssistantApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using OpenAI.Embeddings;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());
builder.Services.AddSingleton<IEmbeddingGenerator<string, Embedding<float>>>(_ => CreateEmbeddingGenerator());
builder.Services.AddSingleton<KnowledgeStore>();

var app = builder.Build();
using (IServiceScope scope = app.Services.CreateScope())
{
    await scope.ServiceProvider.GetRequiredService<KnowledgeStore>().InitializeAsync();
}

app.MapControllers();
app.MapGet("/health", () => Results.Ok(new { status = "ready" }));
app.Run();

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}

static IEmbeddingGenerator<string, Embedding<float>> CreateEmbeddingGenerator()
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new EmbeddingClient("text-embedding-3-small", openAiKey).AsIEmbeddingGenerator();
    }

    return new EmbeddingClient(
        model: "nomic-embed-text",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIEmbeddingGenerator();
}
```

### Step 3 – Create the knowledge store

Create `Services\KnowledgeStore.cs`:

```csharp
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using Npgsql;
using Pgvector;

namespace KnowledgeAssistantApi.Services;

public sealed class KnowledgeStore(IEmbeddingGenerator<string, Embedding<float>> embeddings)
{
    private const string Sql = "Server=localhost,1433;Database=NorthwindKnowledge11;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Pg = "Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath";

    public async Task InitializeAsync()
    {
        await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindKnowledge11') IS NULL CREATE DATABASE [NorthwindKnowledge11];", master);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection sql = new(Sql);
        await sql.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.Orders') IS NULL
            CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, CustomerName nvarchar(80) NOT NULL, Total decimal(10,2) NOT NULL, Margin decimal(10,2) NOT NULL);
            MERGE dbo.Orders AS target
            USING (SELECT 'ORD-1001' AS OrderId, 'Northwind Retail' AS CustomerName, 32.08 AS Total, 4.20 AS Margin) AS source
            ON target.OrderId = source.OrderId
            WHEN MATCHED THEN UPDATE SET Total = source.Total, Margin = source.Margin
            WHEN NOT MATCHED THEN INSERT VALUES (source.OrderId, source.CustomerName, source.Total, source.Margin);
            """, sql);
        await seed.ExecuteNonQueryAsync();

        var chunks = new[]
        {
            new Chunk("DOC-PACK", "Warehouse", "Packing note for ORD-1001. Northwind Retail total 32.08. Packed at WH-NORTH lane B."),
            new Chunk("DOC-SOP", "Warehouse", "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright."),
            new Chunk("DOC-INV", "Finance", "Finance invoice for ORD-1001. Margin 4.20. Payment terms Net 15.")
        };

        Embedding<float> first = await embeddings.GenerateAsync(chunks[0].Text);
        NpgsqlDataSourceBuilder builder = new(Pg);
        builder.UseVector();
        await using NpgsqlDataSource dataSource = builder.Build();
        await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
        await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
        await connection.ReloadTypesAsync();
        await ExecuteAsync(connection, $"""
            DROP TABLE IF EXISTS knowledge_chunks_11;
            CREATE TABLE knowledge_chunks_11 (
                document_id text NOT NULL,
                role_name text NOT NULL,
                chunk_text text NOT NULL,
                embedding vector({first.Vector.Length}) NOT NULL
            );
            """);

        foreach (Chunk chunk in chunks)
        {
            Embedding<float> embedding = await embeddings.GenerateAsync(chunk.Text);
            await using NpgsqlCommand insert = new("INSERT INTO knowledge_chunks_11 (document_id, role_name, chunk_text, embedding) VALUES ($1, $2, $3, $4)", connection);
            insert.Parameters.AddWithValue(chunk.DocumentId);
            insert.Parameters.AddWithValue(chunk.Role);
            insert.Parameters.AddWithValue(chunk.Text);
            insert.Parameters.AddWithValue(new Vector(embedding.Vector.ToArray()));
            await insert.ExecuteNonQueryAsync();
        }
    }

    public async Task<string> ReadOrderFactAsync(string role)
    {
        await using SqlConnection sql = new(Sql);
        await sql.OpenAsync();
        await using SqlCommand command = new("SELECT OrderId, CustomerName, Total, Margin FROM dbo.Orders WHERE OrderId = 'ORD-1001'", sql);
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        await reader.ReadAsync();
        string fact = $"{reader.GetString(0)} {reader.GetString(1)} total {reader.GetDecimal(2):0.00}";
        if (role == "Finance")
        {
            fact += $" margin {reader.GetDecimal(3):0.00}";
        }

        return fact;
    }

    public async Task<Chunk> RetrieveAsync(string role, string question)
    {
        Embedding<float> query = await embeddings.GenerateAsync(question);
        NpgsqlDataSourceBuilder builder = new(Pg);
        builder.UseVector();
        await using NpgsqlDataSource dataSource = builder.Build();
        await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
        await using NpgsqlCommand search = new("""
            SELECT document_id, role_name, chunk_text
            FROM knowledge_chunks_11
            WHERE role_name = $1
            ORDER BY embedding <=> $2
            LIMIT 1
            """, connection);
        search.Parameters.AddWithValue(role);
        search.Parameters.AddWithValue(new Vector(query.Vector.ToArray()));
        await using NpgsqlDataReader reader = await search.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            throw new InvalidOperationException("No authorized passage was found.");
        }

        return new Chunk(reader.GetString(0), reader.GetString(1), reader.GetString(2));
    }

    private static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
    {
        await using NpgsqlCommand command = new(sql, connection);
        await command.ExecuteNonQueryAsync();
    }
}

public sealed record Chunk(string DocumentId, string Role, string Text);
```

### Step 4 – Create the controller

Create `Models\AskRequest.cs`:

```csharp
namespace KnowledgeAssistantApi.Models;

public sealed record AskRequest(string Role, string Question);
```

Create `Controllers\KnowledgeController.cs`:

```csharp
using KnowledgeAssistantApi.Models;
using KnowledgeAssistantApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace KnowledgeAssistantApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class KnowledgeController(KnowledgeStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost("ask")]
    public async Task<IActionResult> Ask(AskRequest request, CancellationToken cancellationToken)
    {
        if (request.Role is not ("Warehouse" or "Finance"))
        {
            return StatusCode(StatusCodes.Status403Forbidden);
        }

        string fact = await store.ReadOrderFactAsync(request.Role);
        Chunk hit = await store.RetrieveAsync(request.Role, request.Question);
        ChatResponse response = await chatClient.GetResponseAsync(
            $"""
            Answer only from this evidence. Cite [{hit.DocumentId}].
            SQL fact: {fact}
            Passage: {hit.Text}
            Question: {request.Question}
            """,
            cancellationToken: cancellationToken);

        return Ok(new
        {
            answer = response.Text,
            citation = hit.DocumentId,
            fact
        });
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5691
```

Wait until the API is listening. Then:

```powershell
curl.exe -i http://localhost:5691/health
```

Create `ask.json`:

```json
{
  "role": "Warehouse",
  "question": "What is the total of ORD-1001?"
}
```

```powershell
curl.exe -i -X POST http://localhost:5691/api/knowledge/ask -H "Content-Type: application/json" --data-binary "@ask.json"
```

## 6. Expected Output

`GET /health` returns HTTP 200.

The ask response varies. It must include citation `DOC-PACK`. The Warehouse fact must contain `32.08` and must not contain `4.20`.

## 7. Verification

1. Confirm `/health` returns 200.
2. Confirm the Warehouse request returns 200 and citation `DOC-PACK`.
3. Confirm the answer is not empty.
4. Send role `Unknown` and confirm the request is rejected.
5. Confirm a hosted key is not stored in source files.
