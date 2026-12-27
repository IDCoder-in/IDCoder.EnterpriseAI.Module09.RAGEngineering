# Lab 08 – Implementing Context Construction and Prompt Augmentation

## 1. Context

A useful warehouse answer needs more than one passage. **Context construction** gathers the live SQL Server order, the top retrieved chunks, and the caller role, then **prompt augmentation** places those facts into a strict instruction block before generation.

This lab builds that prompt for a Warehouse user asking about `ORD-1001`. Finance margin must stay out of the Warehouse prompt.

## 2. Goal

Create a .NET 10 console application named `PromptAugmentation`.

The application must print an augmented prompt that contains `ORD-1001`, `32.08`, and `Warehouse`. The prompt must not contain `4.20`. It must then print a non-empty answer.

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
mkdir C:\LearnPath\Module09\Lab08
cd C:\LearnPath\Module09\Lab08
dotnet new console -n PromptAugmentation -f net10.0
cd PromptAugmentation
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
string role = "Warehouse";
string question = "What is the total of ORD-1001 and where was it packed?";
string orderFact = await ReadOrderAsync();
List<string> passages = await RetrieveAsync(role, question, 2);

string prompt = $"""
    You are the Northwind knowledge assistant.
    Role: {role}
    Answer only from the evidence below. If the evidence is missing, say you do not know.
    SQL fact: {orderFact}
    Passages:
    - {string.Join("\n- ", passages)}
    Question: {question}
    """;

Console.WriteLine("Prompt:");
Console.WriteLine(prompt);

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(prompt);
Console.WriteLine($"Answer: {response.Text}");

static async Task SeedSqlAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindKnowledge08') IS NULL CREATE DATABASE [NorthwindKnowledge08];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindKnowledge08;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Orders') IS NULL
        CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, CustomerName nvarchar(80) NOT NULL, Total decimal(10,2) NOT NULL, Margin decimal(10,2) NOT NULL);
        MERGE dbo.Orders AS target
        USING (SELECT 'ORD-1001' AS OrderId, 'Northwind Retail' AS CustomerName, 32.08 AS Total, 4.20 AS Margin) AS source
        ON target.OrderId = source.OrderId
        WHEN MATCHED THEN UPDATE SET Total = source.Total, Margin = source.Margin
        WHEN NOT MATCHED THEN INSERT VALUES (source.OrderId, source.CustomerName, source.Total, source.Margin);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

static async Task<string> ReadOrderAsync()
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindKnowledge08;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand command = new("SELECT OrderId, CustomerName, Total FROM dbo.Orders WHERE OrderId = 'ORD-1001'", db);
    await using SqlDataReader reader = await command.ExecuteReaderAsync();
    await reader.ReadAsync();
    return $"{reader.GetString(0)} {reader.GetString(1)} total {reader.GetDecimal(2):0.00}";
}

static async Task<List<string>> RetrieveAsync(string role, string question, int take)
{
    var chunks = new[]
    {
        new Chunk("Warehouse", "Packing note for ORD-1001. Northwind Retail total 32.08. Packed at WH-NORTH lane B."),
        new Chunk("Warehouse", "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright."),
        new Chunk("Finance", "Finance invoice for ORD-1001. Margin 4.20. Payment terms Net 15.")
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
        DROP TABLE IF EXISTS knowledge_chunks_08;
        CREATE TABLE knowledge_chunks_08 (role_name text NOT NULL, chunk_text text NOT NULL, embedding vector({first.Vector.Length}) NOT NULL);
        """);

    foreach (Chunk chunk in chunks)
    {
        Embedding<float> embedding = await embeddings.GenerateAsync(chunk.Text);
        await using NpgsqlCommand insert = new("INSERT INTO knowledge_chunks_08 (role_name, chunk_text, embedding) VALUES ($1, $2, $3)", connection);
        insert.Parameters.AddWithValue(chunk.Role);
        insert.Parameters.AddWithValue(chunk.Text);
        insert.Parameters.AddWithValue(new Vector(embedding.Vector.ToArray()));
        await insert.ExecuteNonQueryAsync();
    }

    Embedding<float> query = await embeddings.GenerateAsync(question);
    await using NpgsqlCommand search = new("""
        SELECT chunk_text FROM knowledge_chunks_08
        WHERE role_name = $1
        ORDER BY embedding <=> $2
        LIMIT $3
        """, connection);
    search.Parameters.AddWithValue(role);
    search.Parameters.AddWithValue(new Vector(query.Vector.ToArray()));
    search.Parameters.AddWithValue(take);

    List<string> passages = [];
    await using NpgsqlDataReader reader = await search.ExecuteReaderAsync();
    while (await reader.ReadAsync())
    {
        passages.Add(reader.GetString(0));
    }

    return passages;
}

static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
{
    await using NpgsqlCommand command = new(sql, connection);
    await command.ExecuteNonQueryAsync();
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

sealed record Chunk(string Role, string Text);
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

The prompt must contain `Warehouse`, `ORD-1001`, and `32.08`. It must not contain `4.20`. The answer varies and must be non-empty.

## 7. Verification

1. Confirm the printed prompt contains `Role: Warehouse`.
2. Confirm the prompt contains `32.08`.
3. Confirm the prompt does not contain `4.20`.
4. Confirm the answer is not empty.
