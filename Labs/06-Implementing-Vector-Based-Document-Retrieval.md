# Lab 06 – Implementing Vector-Based Document Retrieval

## 1. Context

Retrieval embeds the user question and returns the nearest stored chunks. This lab builds a tiny in-memory index for two Northwind Retail passages and retrieves the best match for `What is the total of ORD-1001?`.

## 2. Goal

Create a .NET 10 console application named `DocumentRetriever`.

The application must print the retrieved chunk. The winning chunk must contain `ORD-1001`.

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
mkdir C:\LearnPath\Module09\Lab06
cd C:\LearnPath\Module09\Lab06
dotnet new console -n DocumentRetriever -f net10.0
cd DocumentRetriever
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

var chunks = new[]
{
    new { Id = "DOC-1", Text = "ORD-1001 Northwind Retail total 32.08" },
    new { Id = "DOC-2", Text = "SKU-MUG ceramic mug 7.08" }
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Embedding<float> query = await generator.GenerateAsync("What is the total of ORD-1001?");

string bestId = "";
string bestText = "";
double bestScore = double.NegativeInfinity;
foreach (var chunk in chunks)
{
    Embedding<float> embedding = await generator.GenerateAsync(chunk.Text);
    double score = Cosine(query.Vector.Span, embedding.Vector.Span);
    Console.WriteLine($"{chunk.Id} {score:0.000}");
    if (score > bestScore)
    {
        bestScore = score;
        bestId = chunk.Id;
        bestText = chunk.Text;
    }
}

Console.WriteLine($"Retrieved: {bestId} {bestText}");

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

static double Cosine(ReadOnlySpan<float> left, ReadOnlySpan<float> right)
{
    double dot = 0;
    double leftNorm = 0;
    double rightNorm = 0;
    for (int i = 0; i < left.Length; i++)
    {
        dot += left[i] * right[i];
        leftNorm += left[i] * left[i];
        rightNorm += right[i] * right[i];
    }

    return dot / (Math.Sqrt(leftNorm) * Math.Sqrt(rightNorm));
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

The scores vary. The retrieved line must contain `ORD-1001` and `32.08`.

## 7. Verification

1. Confirm both chunk scores are printed.
2. Confirm the retrieved chunk contains `ORD-1001`.
3. Change the question to `ceramic mug` and confirm `DOC-2` can win.
4. Restore the original question.
