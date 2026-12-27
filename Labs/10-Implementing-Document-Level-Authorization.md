# Lab 10 – Implementing Document-Level Authorization

## 1. Context

Not every employee may read every document. **Document-level authorization** stores roles in SQL Server and filters pgvector retrieval by the caller's role before generation.

This lab stores a Warehouse packing note and a Finance invoice. A `Warehouse` user may retrieve only the packing note. A `Finance` user may retrieve the invoice margin.

## 2. Goal

Create a .NET 10 console application named `AuthorizedRetrieval`.

When the application runs as role `Warehouse`, the retrieved document must be `DOC-PACK` and must not include `4.20`. When it runs as role `Finance`, the retrieved document must be `DOC-INV`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-pgvector
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab10
cd C:\LearnPath\Module09\Lab10
dotnet new console -n AuthorizedRetrieval -f net10.0
cd AuthorizedRetrieval
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using Npgsql;
using OpenAI;
using OpenAI.Embeddings;
using Pgvector;

await SeedUsersAsync();
await IndexAsync();

Hit warehouse = await RetrieveAsync("Warehouse", "What is the total of ORD-1001?");
Console.WriteLine($"Warehouse: {warehouse.DocumentId} {warehouse.Text}");

Hit finance = await RetrieveAsync("Finance", "What is the margin of ORD-1001?");
Console.WriteLine($"Finance: {finance.DocumentId} {finance.Text}");

static async Task SeedUsersAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindKnowledge10') IS NULL CREATE DATABASE [NorthwindKnowledge10];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindKnowledge10;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.KnowledgeUsers') IS NULL
        CREATE TABLE dbo.KnowledgeUsers (UserName nvarchar(40) PRIMARY KEY, RoleName nvarchar(40) NOT NULL);
        MERGE dbo.KnowledgeUsers AS target
        USING (VALUES ('warehouse.desk', 'Warehouse'), ('finance.desk', 'Finance')) AS source(UserName, RoleName)
        ON target.UserName = source.UserName
        WHEN MATCHED THEN UPDATE SET RoleName = source.RoleName
        WHEN NOT MATCHED THEN INSERT VALUES (source.UserName, source.RoleName);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

static async Task IndexAsync()
{
    var chunks = new[]
    {
        new Hit("DOC-PACK", "Warehouse", "Packing note for ORD-1001. Northwind Retail total 32.08. Packed at WH-NORTH."),
        new Hit("DOC-INV", "Finance", "Finance invoice for ORD-1001. Margin 4.20. Payment terms Net 15.")
    };

    IEmbeddingGenerator<string, Embedding<float>> embeddings = CreateEmbeddingGenerator();
    Embedding<float> first = await embeddings.GenerateAsync(chunks[0].Text);
    NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
    builder.UseVector();
    await using NpgsqlDataSource dataSource = builder.Build();
    await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
    await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
    await connection.ReloadTypesAsync();
    await ExecuteAsync(connection, $"""
        DROP TABLE IF EXISTS knowledge_chunks_10;
        CREATE TABLE knowledge_chunks_10 (
            document_id text NOT NULL,
            role_name text NOT NULL,
            chunk_text text NOT NULL,
            embedding vector({first.Vector.Length}) NOT NULL
        );
        """);

    foreach (Hit chunk in chunks)
    {
        Embedding<float> embedding = await embeddings.GenerateAsync(chunk.Text);
        await using NpgsqlCommand insert = new("INSERT INTO knowledge_chunks_10 (document_id, role_name, chunk_text, embedding) VALUES ($1, $2, $3, $4)", connection);
        insert.Parameters.AddWithValue(chunk.DocumentId);
        insert.Parameters.AddWithValue(chunk.Role);
        insert.Parameters.AddWithValue(chunk.Text);
        insert.Parameters.AddWithValue(new Vector(embedding.Vector.ToArray()));
        await insert.ExecuteNonQueryAsync();
    }
}

static async Task<Hit> RetrieveAsync(string role, string question)
{
    IEmbeddingGenerator<string, Embedding<float>> embeddings = CreateEmbeddingGenerator();
    Embedding<float> query = await embeddings.GenerateAsync(question);
    NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
    builder.UseVector();
    await using NpgsqlDataSource dataSource = builder.Build();
    await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
    await using NpgsqlCommand search = new("""
        SELECT document_id, role_name, chunk_text
        FROM knowledge_chunks_10
        WHERE role_name = $1
        ORDER BY embedding <=> $2
        LIMIT 1
        """, connection);
    search.Parameters.AddWithValue(role);
    search.Parameters.AddWithValue(new Vector(query.Vector.ToArray()));
    await using NpgsqlDataReader reader = await search.ExecuteReaderAsync();
    await reader.ReadAsync();
    return new Hit(reader.GetString(0), reader.GetString(1), reader.GetString(2));
}

static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
{
    await using NpgsqlCommand command = new(sql, connection);
    await command.ExecuteNonQueryAsync();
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

sealed record Hit(string DocumentId, string Role, string Text);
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

```text
Warehouse: DOC-PACK Packing note for ORD-1001. Northwind Retail total 32.08. Packed at WH-NORTH.
Finance: DOC-INV Finance invoice for ORD-1001. Margin 4.20. Payment terms Net 15.
```

## 7. Verification

1. Confirm the Warehouse line contains `DOC-PACK` and `32.08`.
2. Confirm the Warehouse line does not contain `4.20`.
3. Confirm the Finance line contains `DOC-INV` and `4.20`.
4. Confirm SQL Server stores the two desk users.
