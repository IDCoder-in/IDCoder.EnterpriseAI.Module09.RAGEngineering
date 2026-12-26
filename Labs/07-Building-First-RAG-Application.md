# Lab 07 – Building Your First RAG Application

## 1. Context

A RAG application retrieves passages, then asks a chat model to answer from those passages. This lab retrieves the `ORD-1001` chunk and asks Groq, OpenAI, or Ollama to answer from that context.

## 2. Goal

Create a .NET 10 console application named `FirstRagApp`.

The application must print the retrieved context and a non-empty answer about `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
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
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using OpenAI.Embeddings;

var chunks = new[]
{
    "ORD-1001 Northwind Retail total 32.08",
    "SKU-MUG ceramic mug 7.08"
};

IEmbeddingGenerator<string, Embedding<float>> embeddings = CreateEmbeddingGenerator();
string question = "What is the total of ORD-1001?";
string context = await RetrieveAsync(embeddings, chunks, question);
Console.WriteLine($"Context: {context}");

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
    $"Answer only from this context.\nContext: {context}\nQuestion: {question}");
Console.WriteLine($"Answer: {response.Text}");

static async Task<string> RetrieveAsync(
    IEmbeddingGenerator<string, Embedding<float>> embeddings,
    string[] chunks,
    string question)
{
    Embedding<float> query = await embeddings.GenerateAsync(question);
    string best = chunks[0];
    double bestScore = double.NegativeInfinity;
    foreach (string chunk in chunks)
    {
        Embedding<float> embedding = await embeddings.GenerateAsync(chunk);
        double score = Cosine(query.Vector.Span, embedding.Vector.Span);
        if (score > bestScore)
        {
            bestScore = score;
            best = chunk;
        }
    }

    return best;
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

The answer varies. The context line must contain `ORD-1001`. The answer must be non-empty.

## 7. Verification

1. Confirm the retrieved context contains `ORD-1001`.
2. Confirm the answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
4. Confirm embeddings use OpenAI or Ollama.
