# Lab 05 – Generating and Storing Document Embeddings

## 1. Context

After chunking, each passage needs an embedding. The application stores the chunk text, metadata, and vector so retrieval can search later.

This lab embeds two Northwind Retail chunks and writes them to `store\chunks.json`. Chat can still use Groq. Embeddings use OpenAI or Ollama.

## 2. Goal

Create a .NET 10 console application named `EmbeddingStore`.

The application must write `store\chunks.json` with two chunks and print a vector length greater than 0.

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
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
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text.Json;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

var chunks = new[]
{
    new { Id = "DOC-1", Text = "ORD-1001 Northwind Retail total 32.08" },
    new { Id = "DOC-2", Text = "SKU-MUG ceramic mug 7.08" }
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
List<object> stored = [];
int length = 0;
foreach (var chunk in chunks)
{
    Embedding<float> embedding = await generator.GenerateAsync(chunk.Text);
    length = embedding.Vector.Length;
    stored.Add(new { chunk.Id, chunk.Text, Embedding = embedding.Vector.ToArray() });
}

Directory.CreateDirectory("store");
await File.WriteAllTextAsync(Path.Combine("store", "chunks.json"), JsonSerializer.Serialize(stored));
Console.WriteLine($"Stored chunks: {stored.Count}");
Console.WriteLine($"Vector length {length}");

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

The vector length varies by model. The output must look similar to:

```text
Stored chunks: 2
Vector length 768
```

## 7. Verification

1. Confirm `store\chunks.json` exists.
2. Confirm two chunks were stored.
3. Confirm the vector length is greater than 0.
4. Confirm the JSON contains `ORD-1001`.
