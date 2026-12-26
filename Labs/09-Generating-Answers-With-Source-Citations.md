# Lab 09 – Generating Answers with Source Citations

## 1. Context

A knowledge answer should show where it came from. **Citations** attach chunk IDs such as `DOC-1` to the generated answer so a user can open the source.

This lab retrieves the `ORD-1001` chunk and asks the model to answer with a citation.

## 2. Goal

Create a .NET 10 console application named `CitedRagApp`.

The application must print an answer and a citation that includes `DOC-1`.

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
mkdir C:\LearnPath\Module09\Lab09
cd C:\LearnPath\Module09\Lab09
dotnet new console -n CitedRagApp -f net10.0
cd CitedRagApp
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var source = new { Id = "DOC-1", Text = "ORD-1001 Northwind Retail total 32.08" };
IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
    $"Answer from the source and cite it as [{source.Id}]. Source: {source.Text}. Question: What is the total of ORD-1001?");

string answer = response.Text ?? string.Empty;
if (!answer.Contains(source.Id, StringComparison.OrdinalIgnoreCase))
{
    answer = $"{answer} [{source.Id}]";
}

Console.WriteLine($"Answer: {answer}");
Console.WriteLine($"Citation: {source.Id}");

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

If the model omits the citation, the application appends `[DOC-1]` so the citation contract remains visible.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The answer varies. The output must include `DOC-1`.

## 7. Verification

1. Confirm the answer is not empty.
2. Confirm `DOC-1` is printed as the citation.
3. Confirm the source text contains `32.08`.
4. Confirm a hosted key is not stored in source files.
