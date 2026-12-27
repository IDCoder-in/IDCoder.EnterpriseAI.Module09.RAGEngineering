# Lab 05 – Generating and Storing Document Embeddings

## 1. Context

After chunking, each passage needs an embedding. The Knowledge Operations Platform embeds warehouse and finance chunks with Ollama `nomic-embed-text`, unless `OPENAI_API_KEY` is set. It stores the chunk text, role, and vector in PostgreSQL with pgvector so later questions can search the corpus.

This lab indexes the `ORD-1001` packing, SOP, and invoice chunks.

## 2. Goal

Create a .NET 10 console application named `EmbeddingStore`.

When pgvector and the embedding model are available, the application must store at least three chunks and print a vector length greater than 0.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-pgvector
docker start learnpath-ollama
```

If the containers do not exist yet:

```powershell
docker run -d --name learnpath-pgvector -e POSTGRES_USER=learnpath -e POSTGRES_PASSWORD=LearnPath!2026 -e POSTGRES_DB=learnpath -p 5433:5432 pgvector/pgvector:pg16
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab05
cd C:\LearnPath\Module09\Lab05
dotnet new console -n EmbeddingStore -f net10.0
cd EmbeddingStore
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using Npgsql;
using OpenAI;
using OpenAI.Embeddings;
using Pgvector;

var chunks = new[]
{
    new Chunk("DOC-PACK-0", "DOC-PACK", "Warehouse", "Packing note for ORD-1001. Northwind Retail total 32.08. SKU-TEA 12.50 and SKU-MUG 7.08. Packed at WH-NORTH."),
    new Chunk("DOC-SOP-0", "DOC-SOP", "Warehouse", "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright. Record ORD-1001 on the desk log."),
    new Chunk("DOC-INV-0", "DOC-INV", "Finance", "Finance invoice for ORD-1001. Northwind Retail total 32.08. Margin 4.20. Payment terms Net 15.")
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Embedding<float> first = await generator.GenerateAsync(chunks[0].Text);
int dimensions = first.Vector.Length;
Console.WriteLine($"Vector length: {dimensions}");

NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
builder.UseVector();
await using NpgsqlDataSource dataSource = builder.Build();
await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();

await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
await connection.ReloadTypesAsync();
await ExecuteAsync(connection, $"""
    DROP TABLE IF EXISTS knowledge_chunks_05;
    CREATE TABLE knowledge_chunks_05 (
        chunk_id text PRIMARY KEY,
        document_id text NOT NULL,
        role_name text NOT NULL,
        chunk_text text NOT NULL,
        embedding vector({dimensions}) NOT NULL
    );
    """);

await InsertAsync(connection, chunks[0], first.Vector.ToArray());
foreach (Chunk chunk in chunks.Skip(1))
{
    Embedding<float> embedding = await generator.GenerateAsync(chunk.Text);
    await InsertAsync(connection, chunk, embedding.Vector.ToArray());
}

await using NpgsqlCommand count = new("SELECT COUNT(*) FROM knowledge_chunks_05", connection);
long stored = (long)(await count.ExecuteScalarAsync() ?? 0L);
Console.WriteLine($"Stored chunks: {stored}");

static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
{
    await using NpgsqlCommand command = new(sql, connection);
    await command.ExecuteNonQueryAsync();
}

static async Task InsertAsync(NpgsqlConnection connection, Chunk chunk, float[] embedding)
{
    await using NpgsqlCommand insert = new("""
        INSERT INTO knowledge_chunks_05 (chunk_id, document_id, role_name, chunk_text, embedding)
        VALUES ($1, $2, $3, $4, $5)
        """, connection);
    insert.Parameters.AddWithValue(chunk.Id);
    insert.Parameters.AddWithValue(chunk.DocumentId);
    insert.Parameters.AddWithValue(chunk.Role);
    insert.Parameters.AddWithValue(chunk.Text);
    insert.Parameters.AddWithValue(new Vector(embedding));
    await insert.ExecuteNonQueryAsync();
    Console.WriteLine($"Embedded: {chunk.Id}");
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

sealed record Chunk(string Id, string DocumentId, string Role, string Text);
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

The vector length depends on the embedding model. `nomic-embed-text` prints `768`.

```text
Vector length: 768
Embedded: DOC-PACK-0
Embedded: DOC-SOP-0
Embedded: DOC-INV-0
Stored chunks: 3
```

## 7. Verification

1. Confirm `Vector length` is greater than 0.
2. Confirm `Stored chunks: 3`.
3. Confirm table `knowledge_chunks_05` exists in the pgvector database.
4. Confirm embeddings use OpenAI or Ollama, not Groq.
