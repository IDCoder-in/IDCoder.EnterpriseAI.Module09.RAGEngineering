# Lab 07 – Building Your First RAG Application

## 1. Context

A RAG application retrieves passages, then asks a chat model to answer from those passages. This lab loads live `ORD-1001` facts from SQL Server, retrieves the nearest packing chunk from pgvector, and asks Groq, OpenAI, or Ollama to answer from that combined context.

Chat prefers Groq when `GROQ_API_KEY` is set. Embeddings use OpenAI or Ollama.

## 2. Goal

Create a .NET 10 console application named `FirstRagApp`.

The application must print the SQL Server order total `32.08`, the retrieved context, and a non-empty answer about `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-pgvector
docker start learnpath-ollama
$env:GROQ_API_KEY = "<your-groq-key>"
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab07
cd C:\LearnPath\Module09\Lab07
dotnet new console -n FirstRagApp -f net10.0
cd FirstRagApp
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
using OpenAI.Chat;
using OpenAI.Embeddings;
using Pgvector;

await SeedSqlAsync();
string orderFact = await ReadOrderAsync();
Console.WriteLine($"SQL: {orderFact}");

IEmbeddingGenerator<string, Embedding<float>> embeddings = CreateEmbeddingGenerator();
string context = await RetrieveAsync(embeddings, "What is the total of ORD-1001?");
Console.WriteLine($"Context: {context}");

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
    $"""
    Answer only from this context.
    SQL fact: {orderFact}
    Retrieved passage: {context}
    Question: What is the total of ORD-1001?
    """);
Console.WriteLine($"Answer: {response.Text}");

static async Task SeedSqlAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindKnowledge07') IS NULL CREATE DATABASE [NorthwindKnowledge07];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindKnowledge07;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Orders') IS NULL
        CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, CustomerName nvarchar(80) NOT NULL, Total decimal(10,2) NOT NULL);
        MERGE dbo.Orders AS target
        USING (SELECT 'ORD-1001' AS OrderId, 'Northwind Retail' AS CustomerName, 32.08 AS Total) AS source
        ON target.OrderId = source.OrderId
        WHEN MATCHED THEN UPDATE SET CustomerName = source.CustomerName, Total = source.Total
        WHEN NOT MATCHED THEN INSERT (OrderId, CustomerName, Total) VALUES (source.OrderId, source.CustomerName, source.Total);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

static async Task<string> ReadOrderAsync()
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindKnowledge07;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand command = new("SELECT OrderId, CustomerName, Total FROM dbo.Orders WHERE OrderId = 'ORD-1001'", db);
    await using SqlDataReader reader = await command.ExecuteReaderAsync();
    await reader.ReadAsync();
    return $"{reader.GetString(0)} {reader.GetString(1)} total {reader.GetDecimal(2):0.00}";
}

static async Task<string> RetrieveAsync(IEmbeddingGenerator<string, Embedding<float>> embeddings, string question)
{
    var chunks = new[]
    {
        "Packing note for ORD-1001. Northwind Retail total 32.08. Packed at WH-NORTH.",
        "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright.",
        "Contoso Cafe restock note for SKU-TEA."
    };

    Embedding<float> first = await embeddings.GenerateAsync(chunks[0]);
    NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
    builder.UseVector();
    await using NpgsqlDataSource dataSource = builder.Build();
    await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
    await using (NpgsqlCommand enable = new("CREATE EXTENSION IF NOT EXISTS vector", connection))
    {
        await enable.ExecuteNonQueryAsync();
    }

    await connection.ReloadTypesAsync();
    await using (NpgsqlCommand reset = new($"""
        DROP TABLE IF EXISTS knowledge_chunks_07;
        CREATE TABLE knowledge_chunks_07 (chunk_text text NOT NULL, embedding vector({first.Vector.Length}) NOT NULL);
        """, connection))
    {
        await reset.ExecuteNonQueryAsync();
    }

    await InsertAsync(connection, chunks[0], first.Vector.ToArray());
    foreach (string chunk in chunks.Skip(1))
    {
        Embedding<float> embedding = await embeddings.GenerateAsync(chunk);
        await InsertAsync(connection, chunk, embedding.Vector.ToArray());
    }

    Embedding<float> query = await embeddings.GenerateAsync(question);
    await using NpgsqlCommand search = new("SELECT chunk_text FROM knowledge_chunks_07 ORDER BY embedding <=> $1 LIMIT 1", connection);
    search.Parameters.AddWithValue(new Vector(query.Vector.ToArray()));
    return (string?)await search.ExecuteScalarAsync() ?? string.Empty;
}

static async Task InsertAsync(NpgsqlConnection connection, string text, float[] embedding)
{
    await using NpgsqlCommand insert = new("INSERT INTO knowledge_chunks_07 (chunk_text, embedding) VALUES ($1, $2)", connection);
    insert.Parameters.AddWithValue(text);
    insert.Parameters.AddWithValue(new Vector(embedding));
    await insert.ExecuteNonQueryAsync();
}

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

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The answer varies. The output must include:

```text
SQL: ORD-1001 Northwind Retail total 32.08
```

The context line must contain `ORD-1001`. The answer must be non-empty.

## 7. Verification

1. Confirm the SQL line contains `32.08`.
2. Confirm the retrieved context contains `ORD-1001`.
3. Confirm the answer is not empty.
4. Confirm chat uses Groq, OpenAI, or Ollama.
5. Confirm embeddings use OpenAI or Ollama.
