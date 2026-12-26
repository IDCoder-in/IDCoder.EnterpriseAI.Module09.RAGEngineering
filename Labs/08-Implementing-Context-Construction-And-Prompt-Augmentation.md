# Lab 08 – Implementing Context Construction and Prompt Augmentation

## 1. Context

Retrieval returns one or more chunks. **Context construction** joins those chunks into a single context block. **Prompt augmentation** inserts that block into the model prompt so the answer stays grounded.

This lab retrieves two chunks, builds a numbered context, and prints the augmented prompt before calling the model.

## 2. Goal

Create a .NET 10 console application named `PromptAugmentation`.

The application must print an augmented prompt that contains `ORD-1001` and a non-empty model answer.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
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
mkdir C:\LearnPath\Module09\Lab08
cd C:\LearnPath\Module09\Lab08
dotnet new console -n PromptAugmentation -f net10.0
cd PromptAugmentation
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string[] retrieved =
[
    "ORD-1001 Northwind Retail total 32.08",
    "ORD-1001 packed at WH-NORTH"
];

string context = string.Join(Environment.NewLine, retrieved.Select((chunk, index) => $"[{index + 1}] {chunk}"));
string prompt = $"""
    Use only the context below.
    Context:
    {context}
    Question: Where was ORD-1001 packed, and what is the total?
    """;

Console.WriteLine("Augmented prompt:");
Console.WriteLine(prompt);

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(prompt);
Console.WriteLine("Answer:");
Console.WriteLine(response.Text);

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

The answer varies. The augmented prompt must include `[1] ORD-1001 Northwind Retail total 32.08` and `[2] ORD-1001 packed at WH-NORTH`.

## 7. Verification

1. Confirm the augmented prompt contains both retrieved chunks.
2. Confirm the answer is not empty.
3. Confirm the prompt tells the model to use only the context.
4. Remove one chunk and confirm the prompt changes.
