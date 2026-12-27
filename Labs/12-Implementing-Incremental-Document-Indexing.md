# Lab 12 – Implementing Incremental Document Indexing

## 1. Context

The packing desk drops a revised note while the shift is still running. Rebuilding every embedding after one file change is wasteful. **Incremental indexing** hashes each file, updates only new or changed documents, and leaves the rest of the index in place.

This lab hosts a near-real-time worker:

1. Seed SQL Server and pgvector with the original `ORD-1001` packing note.
2. Watch the `inbox` folder.
3. When `packing-note-ORD-1001.txt` changes, re-extract, re-embed, and upsert only that document.
4. Ask the knowledge API again and confirm the new lane is available.

## 2. Goal

Create a .NET 10 Web API named `IncrementalKnowledgeApi`.

When the API is running:

- The first index stores the original packing note with lane `B`
- After the inbox file changes to lane `C`, the worker reindexes that file
- `POST /api/knowledge/ask` returns a passage that contains `lane C`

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
mkdir C:\LearnPath\Module09\Lab12
cd C:\LearnPath\Module09\Lab12
dotnet new webapi -n IncrementalKnowledgeApi -f net10.0 --use-controllers
cd IncrementalKnowledgeApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\IncrementalKnowledgeApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using IncrementalKnowledgeApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using OpenAI.Embeddings;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());
builder.Services.AddSingleton<IEmbeddingGenerator<string, Embedding<float>>>(_ => CreateEmbeddingGenerator());
builder.Services.AddSingleton<IncrementalIndexer>();
builder.Services.AddHostedService<InboxWatcher>();

var app = builder.Build();
await app.Services.GetRequiredService<IncrementalIndexer>().InitializeAsync();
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

### Step 3 – Create the incremental indexer

Create `Services\IncrementalIndexer.cs`:

```csharp
using System.Security.Cryptography;
using System.Text;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using Npgsql;
using Pgvector;

namespace IncrementalKnowledgeApi.Services;

public sealed class IncrementalIndexer(IEmbeddingGenerator<string, Embedding<float>> embeddings)
{
    private const string Sql = "Server=localhost,1433;Database=NorthwindKnowledge12;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Pg = "Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath";
    public string InboxPath { get; } = Path.Combine(AppContext.BaseDirectory, "inbox");

    public async Task InitializeAsync()
    {
        Directory.CreateDirectory(InboxPath);
        string packingNote = Path.Combine(InboxPath, "packing-note-ORD-1001.txt");
        if (!File.Exists(packingNote))
        {
            await File.WriteAllTextAsync(packingNote, "Packing note for ORD-1001. Northwind Retail total 32.08. Staged on lane B.");
        }

        await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindKnowledge12') IS NULL CREATE DATABASE [NorthwindKnowledge12];", master);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection sql = new(Sql);
        await sql.OpenAsync();
        await using SqlCommand table = new("""
            IF OBJECT_ID('dbo.DocumentHashes') IS NULL
            CREATE TABLE dbo.DocumentHashes (
                FileName nvarchar(260) PRIMARY KEY,
                ContentHash nvarchar(64) NOT NULL,
                IndexedAt datetime2 NOT NULL
            );
            """, sql);
        await table.ExecuteNonQueryAsync();

        Embedding<float> probe = await embeddings.GenerateAsync("probe");
        NpgsqlDataSourceBuilder builder = new(Pg);
        builder.UseVector();
        await using NpgsqlDataSource dataSource = builder.Build();
        await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
        await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
        await connection.ReloadTypesAsync();
        await ExecuteAsync(connection, $"""
            CREATE TABLE IF NOT EXISTS knowledge_chunks_12 (
                file_name text PRIMARY KEY,
                chunk_text text NOT NULL,
                embedding vector({probe.Vector.Length}) NOT NULL
            );
            """);

        await IndexInboxAsync();
    }

    public async Task IndexInboxAsync()
    {
        foreach (string path in Directory.GetFiles(InboxPath, "*.txt"))
        {
            await IndexFileAsync(path);
        }
    }

    public async Task IndexFileAsync(string path)
    {
        string fileName = Path.GetFileName(path);
        string text = await File.ReadAllTextAsync(path);
        string hash = Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(text)));

        await using SqlConnection sql = new(Sql);
        await sql.OpenAsync();
        await using (SqlCommand existing = new("SELECT ContentHash FROM dbo.DocumentHashes WHERE FileName = @fileName", sql))
        {
            existing.Parameters.AddWithValue("@fileName", fileName);
            string? current = (string?)await existing.ExecuteScalarAsync();
            if (string.Equals(current, hash, StringComparison.OrdinalIgnoreCase))
            {
                Console.WriteLine($"Skipped unchanged: {fileName}");
                return;
            }
        }

        Embedding<float> embedding = await embeddings.GenerateAsync(text);
        NpgsqlDataSourceBuilder builder = new(Pg);
        builder.UseVector();
        await using NpgsqlDataSource dataSource = builder.Build();
        await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
        await using (NpgsqlCommand upsert = new("""
            INSERT INTO knowledge_chunks_12 (file_name, chunk_text, embedding)
            VALUES ($1, $2, $3)
            ON CONFLICT (file_name) DO UPDATE SET chunk_text = EXCLUDED.chunk_text, embedding = EXCLUDED.embedding
            """, connection))
        {
            upsert.Parameters.AddWithValue(fileName);
            upsert.Parameters.AddWithValue(text);
            upsert.Parameters.AddWithValue(new Vector(embedding.Vector.ToArray()));
            await upsert.ExecuteNonQueryAsync();
        }

        await using SqlCommand saveHash = new("""
            MERGE dbo.DocumentHashes AS target
            USING (SELECT @fileName AS FileName, @hash AS ContentHash) AS source
            ON target.FileName = source.FileName
            WHEN MATCHED THEN UPDATE SET ContentHash = source.ContentHash, IndexedAt = SYSUTCDATETIME()
            WHEN NOT MATCHED THEN INSERT (FileName, ContentHash, IndexedAt) VALUES (source.FileName, source.ContentHash, SYSUTCDATETIME());
            """, sql);
        saveHash.Parameters.AddWithValue("@fileName", fileName);
        saveHash.Parameters.AddWithValue("@hash", hash);
        await saveHash.ExecuteNonQueryAsync();
        Console.WriteLine($"Indexed: {fileName}");
    }

    public async Task<string> RetrieveAsync(string question)
    {
        Embedding<float> query = await embeddings.GenerateAsync(question);
        NpgsqlDataSourceBuilder builder = new(Pg);
        builder.UseVector();
        await using NpgsqlDataSource dataSource = builder.Build();
        await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
        await using NpgsqlCommand search = new("SELECT chunk_text FROM knowledge_chunks_12 ORDER BY embedding <=> $1 LIMIT 1", connection);
        search.Parameters.AddWithValue(new Vector(query.Vector.ToArray()));
        return (string?)await search.ExecuteScalarAsync() ?? string.Empty;
    }

    private static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
    {
        await using NpgsqlCommand command = new(sql, connection);
        await command.ExecuteNonQueryAsync();
    }
}
```

Create `Services\InboxWatcher.cs`:

```csharp
namespace IncrementalKnowledgeApi.Services;

public sealed class InboxWatcher(IncrementalIndexer indexer) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using FileSystemWatcher watcher = new(indexer.InboxPath, "*.txt")
        {
            NotifyFilter = NotifyFilters.LastWrite | NotifyFilters.FileName | NotifyFilters.Size,
            EnableRaisingEvents = true
        };

        watcher.Changed += async (_, args) => await SafeIndexAsync(args.FullPath);
        watcher.Created += async (_, args) => await SafeIndexAsync(args.FullPath);

        while (!stoppingToken.IsCancellationRequested)
        {
            await Task.Delay(1000, stoppingToken);
        }
    }

    private async Task SafeIndexAsync(string path)
    {
        try
        {
            await Task.Delay(300);
            await indexer.IndexFileAsync(path);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Index failed: {ex.Message}");
        }
    }
}
```

### Step 4 – Create the controller

Create `Models\AskRequest.cs`:

```csharp
namespace IncrementalKnowledgeApi.Models;

public sealed record AskRequest(string Question);
```

Create `Controllers\KnowledgeController.cs`:

```csharp
using IncrementalKnowledgeApi.Models;
using IncrementalKnowledgeApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace IncrementalKnowledgeApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class KnowledgeController(IncrementalIndexer indexer, IChatClient chatClient) : ControllerBase
{
    [HttpPost("ask")]
    public async Task<IActionResult> Ask(AskRequest request, CancellationToken cancellationToken)
    {
        string passage = await indexer.RetrieveAsync(request.Question);
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Answer only from this passage.\nPassage: {passage}\nQuestion: {request.Question}",
            cancellationToken: cancellationToken);

        return Ok(new { answer = response.Text, passage });
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5692
```

Wait until the API prints that it is listening and the original packing note is indexed.

Create `ask.json`:

```json
{
  "question": "Which lane is ORD-1001 staged on?"
}
```

```powershell
curl.exe -s -X POST http://localhost:5692/api/knowledge/ask -H "Content-Type: application/json" --data-binary "@ask.json"
```

The first passage must contain `lane B`.

Find the inbox folder. For `dotnet run`, it is usually under `bin\Debug\net10.0\inbox`. Update the packing note:

```powershell
Set-Content -Path .\bin\Debug\net10.0\inbox\packing-note-ORD-1001.txt -Value "Packing note for ORD-1001. Northwind Retail total 32.08. Staged on lane C." -Encoding utf8
```

Wait about 3 seconds, then ask again:

```powershell
curl.exe -s -X POST http://localhost:5692/api/knowledge/ask -H "Content-Type: application/json" --data-binary "@ask.json"
```

## 6. Expected Output

The first ask passage contains `lane B`. After the file change, the API prints `Indexed: packing-note-ORD-1001.txt` and the next passage contains `lane C`. Answers vary and must be non-empty.

## 7. Verification

1. Confirm `/health` returns 200.
2. Confirm the first passage contains `lane B`.
3. Change the inbox file to lane `C` and confirm the worker reindexes it.
4. Confirm the second passage contains `lane C`.
5. Restart the API without changing the file and confirm the unchanged hash is skipped.
