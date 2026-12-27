# Lab 06 – Implementing Vector-Based Document Retrieval

## 1. Context

A warehouse user asks `What is the total of ORD-1001?`. Retrieval embeds that question and returns the nearest stored chunks from PostgreSQL. Redis then caches the winning chunk id so the same question can be answered again without another vector search.

This lab indexes the Northwind knowledge chunks, retrieves the best match, and prints both the pgvector hit and the Redis cache hit.

## 2. Goal

Create a .NET 10 console application named `DocumentRetriever`.

The application must print a retrieved chunk that contains `ORD-1001`. A second lookup of the same question must print `Cache: hit`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-pgvector
docker start learnpath-redis
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab06
cd C:\LearnPath\Module09\Lab06
dotnet new console -n DocumentRetriever -f net10.0
cd DocumentRetriever
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
dotnet add package StackExchange.Redis --version 2.8.16
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using Npgsql;
using OpenAI;
using OpenAI.Embeddings;
using Pgvector;
using StackExchange.Redis;

var chunks = new[]
{
    new Chunk("DOC-PACK-0", "Warehouse", "Packing note for ORD-1001. Northwind Retail total 32.08. SKU-TEA 12.50 and SKU-MUG 7.08."),
    new Chunk("DOC-SOP-0", "Warehouse", "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright."),
    new Chunk("DOC-CAFE-0", "Warehouse", "Contoso Cafe restock note for SKU-TEA. No mug on this delivery.")
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
await using ConnectionMultiplexer redis = await ConnectionMultiplexer.ConnectAsync("localhost:6379");
IDatabase cache = redis.GetDatabase();

NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
builder.UseVector();
await using NpgsqlDataSource dataSource = builder.Build();
await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
await IndexAsync(connection, generator, chunks);

string question = "What is the total of ORD-1001?";
Chunk first = await RetrieveAsync(connection, generator, cache, question);
Console.WriteLine($"Retrieved: {first.Id} {first.Text}");

Chunk second = await RetrieveAsync(connection, generator, cache, question);
Console.WriteLine($"Retrieved again: {second.Id}");

static async Task IndexAsync(
    NpgsqlConnection connection,
    IEmbeddingGenerator<string, Embedding<float>> generator,
    Chunk[] chunks)
{
    Embedding<float> first = await generator.GenerateAsync(chunks[0].Text);
    await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
    await connection.ReloadTypesAsync();
    await ExecuteAsync(connection, $"""
        DROP TABLE IF EXISTS knowledge_chunks_06;
        CREATE TABLE knowledge_chunks_06 (
            chunk_id text PRIMARY KEY,
            role_name text NOT NULL,
            chunk_text text NOT NULL,
            embedding vector({first.Vector.Length}) NOT NULL
        );
        """);

    await InsertAsync(connection, chunks[0], first.Vector.ToArray());
    foreach (Chunk chunk in chunks.Skip(1))
    {
        Embedding<float> embedding = await generator.GenerateAsync(chunk.Text);
        await InsertAsync(connection, chunk, embedding.Vector.ToArray());
    }
}

static async Task<Chunk> RetrieveAsync(
    NpgsqlConnection connection,
    IEmbeddingGenerator<string, Embedding<float>> generator,
    IDatabase cache,
    string question)
{
    string cacheKey = $"rag:retrieve:{question}";
    RedisValue cached = await cache.StringGetAsync(cacheKey);
    if (cached.HasValue)
    {
        Console.WriteLine("Cache: hit");
        return await LoadAsync(connection, cached.ToString());
    }

    Console.WriteLine("Cache: miss");
    Embedding<float> query = await generator.GenerateAsync(question);
    await using NpgsqlCommand search = new("""
        SELECT chunk_id, role_name, chunk_text
        FROM knowledge_chunks_06
        ORDER BY embedding <=> $1
        LIMIT 1
        """, connection);
    search.Parameters.AddWithValue(new Vector(query.Vector.ToArray()));
    await using NpgsqlDataReader reader = await search.ExecuteReaderAsync();
    await reader.ReadAsync();
    Chunk match = new(reader.GetString(0), reader.GetString(1), reader.GetString(2));
    await cache.StringSetAsync(cacheKey, match.Id, TimeSpan.FromMinutes(10));
    return match;
}

static async Task<Chunk> LoadAsync(NpgsqlConnection connection, string chunkId)
{
    await using NpgsqlCommand command = new("SELECT chunk_id, role_name, chunk_text FROM knowledge_chunks_06 WHERE chunk_id = $1", connection);
    command.Parameters.AddWithValue(chunkId);
    await using NpgsqlDataReader reader = await command.ExecuteReaderAsync();
    await reader.ReadAsync();
    return new Chunk(reader.GetString(0), reader.GetString(1), reader.GetString(2));
}

static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
{
    await using NpgsqlCommand command = new(sql, connection);
    await command.ExecuteNonQueryAsync();
}

static async Task InsertAsync(NpgsqlConnection connection, Chunk chunk, float[] embedding)
{
    await using NpgsqlCommand insert = new("INSERT INTO knowledge_chunks_06 (chunk_id, role_name, chunk_text, embedding) VALUES ($1, $2, $3, $4)", connection);
    insert.Parameters.AddWithValue(chunk.Id);
    insert.Parameters.AddWithValue(chunk.Role);
    insert.Parameters.AddWithValue(chunk.Text);
    insert.Parameters.AddWithValue(new Vector(embedding));
    await insert.ExecuteNonQueryAsync();
}

static IEmbeddingGenerator<string, Embedding<float>> CreateGenerator()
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

sealed record Chunk(string Id, string Role, string Text);
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The winning chunk should be the packing note.

```text
Cache: miss
Retrieved: DOC-PACK-0 Packing note for ORD-1001. Northwind Retail total 32.08. SKU-TEA 12.50 and SKU-MUG 7.08.
Cache: hit
Retrieved again: DOC-PACK-0
```

If the SOP ranks first, the retrieved text must still contain `ORD-1001` or warehouse packing instructions. The cache lines must still show miss then hit.

## 7. Verification

1. Confirm the first retrieval prints `Cache: miss`.
2. Confirm the retrieved text is not empty.
3. Confirm the second retrieval prints `Cache: hit`.
4. Confirm Redis and pgvector are both used.
