# Lab 09 – Generating Answers with Source Citations

## 1. Context

A warehouse supervisor needs to know which document supported an answer. **Citations** attach the source id to each retrieved passage and require the model to cite those ids in the answer.

This lab retrieves the top two Warehouse passages for `ORD-1001` and asks the model to answer with citations such as `[DOC-PACK]`.

## 2. Goal

Create a .NET 10 console application named `CitedRagApp`.

The application must print the retrieved citations and a non-empty answer. The citation list must include `DOC-PACK`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-pgvector
docker start learnpath-ollama
$env:GROQ_API_KEY = "<your-groq-key>"
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab09
cd C:\LearnPath\Module09\Lab09
dotnet new console -n CitedRagApp -f net10.0
cd CitedRagApp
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
using OpenAI.Chat;
using OpenAI.Embeddings;
using Pgvector;

List<Hit> hits = await RetrieveAsync("What is the total of ORD-1001?", 2);
foreach (Hit hit in hits)
{
    Console.WriteLine($"Citation: [{hit.DocumentId}] {hit.Text}");
}

string evidence = string.Join("\n", hits.Select(hit => $"[{hit.DocumentId}] {hit.Text}"));
IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
    $"""
    Answer only from the evidence. Cite every source id you use, for example [DOC-PACK].
    Evidence:
    {evidence}
    Question: What is the total of ORD-1001?
    """);
Console.WriteLine($"Answer: {response.Text}");

static async Task<List<Hit>> RetrieveAsync(string question, int take)
{
    var chunks = new[]
    {
        new Hit("DOC-PACK", "Packing note for ORD-1001. Northwind Retail total 32.08. Packed at WH-NORTH."),
        new Hit("DOC-SOP", "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright."),
        new Hit("DOC-CAFE", "Contoso Cafe restock note for SKU-TEA.")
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
        DROP TABLE IF EXISTS knowledge_chunks_09;
        CREATE TABLE knowledge_chunks_09 (document_id text NOT NULL, chunk_text text NOT NULL, embedding vector({first.Vector.Length}) NOT NULL);
        """);

    foreach (Hit chunk in chunks)
    {
        Embedding<float> embedding = await embeddings.GenerateAsync(chunk.Text);
        await using NpgsqlCommand insert = new("INSERT INTO knowledge_chunks_09 (document_id, chunk_text, embedding) VALUES ($1, $2, $3)", connection);
        insert.Parameters.AddWithValue(chunk.DocumentId);
        insert.Parameters.AddWithValue(chunk.Text);
        insert.Parameters.AddWithValue(new Vector(embedding.Vector.ToArray()));
        await insert.ExecuteNonQueryAsync();
    }

    Embedding<float> query = await embeddings.GenerateAsync(question);
    await using NpgsqlCommand search = new("SELECT document_id, chunk_text FROM knowledge_chunks_09 ORDER BY embedding <=> $1 LIMIT $2", connection);
    search.Parameters.AddWithValue(new Vector(query.Vector.ToArray()));
    search.Parameters.AddWithValue(take);

    List<Hit> hits = [];
    await using NpgsqlDataReader reader = await search.ExecuteReaderAsync();
    while (await reader.ReadAsync())
    {
        hits.Add(new Hit(reader.GetString(0), reader.GetString(1)));
    }

    return hits;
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

sealed record Hit(string DocumentId, string Text);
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

The answer varies. The citation list must include `DOC-PACK`. The answer must be non-empty.

```text
Citation: [DOC-PACK] Packing note for ORD-1001. Northwind Retail total 32.08. Packed at WH-NORTH.
```

## 7. Verification

1. Confirm at least one citation line contains `DOC-PACK`.
2. Confirm the answer is not empty.
3. Confirm the prompt asks the model to cite source ids.
4. Confirm chat uses Groq, OpenAI, or Ollama.
