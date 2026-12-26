# Lab 11 – Building an Enterprise Knowledge Assistant

## 1. Context

An enterprise knowledge assistant combines retrieval, authorization, prompt augmentation, and generation behind one HTTP API. A warehouse user asks a question and receives an answer plus a citation.

This lab hosts that assistant at `POST /api/knowledge/ask`.

## 2. Goal

Create a .NET 10 Web API named `KnowledgeAssistantApi`.

When the API is running, `POST /api/knowledge/ask` with role `Warehouse` must return HTTP 200, a non-empty answer, and citation `DOC-PUBLIC`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module09\Lab11
cd C:\LearnPath\Module09\Lab11
dotnet new webapi -n KnowledgeAssistantApi -f net10.0 --use-controllers
cd KnowledgeAssistantApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\KnowledgeAssistantApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Register IChatClient

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
app.MapControllers();
app.Run();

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

### Step 3 – Create the controller

Create `Models\AskRequest.cs`:

```csharp
namespace KnowledgeAssistantApi.Models;

public sealed record AskRequest(string Role, string Question);
```

Create `Controllers\KnowledgeController.cs`:

```csharp
using KnowledgeAssistantApi.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace KnowledgeAssistantApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class KnowledgeController(IChatClient chatClient) : ControllerBase
{
    private static readonly (string Id, string Role, string Text)[] Documents =
    [
        ("DOC-PUBLIC", "Warehouse", "ORD-1001 Northwind Retail total 32.08"),
        ("DOC-FINANCE", "Finance", "ORD-1001 margin 4.20")
    ];

    [HttpPost("ask")]
    public async Task<IActionResult> Ask(AskRequest request, CancellationToken cancellationToken)
    {
        var allowed = Documents.Where(document => document.Role == request.Role).ToArray();
        if (allowed.Length == 0)
        {
            return Forbid();
        }

        var source = allowed[0];
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Answer from this source and cite [{source.Id}]. Source: {source.Text}. Question: {request.Question}",
            cancellationToken: cancellationToken);

        return Ok(new
        {
            answer = response.Text,
            citation = source.Id
        });
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5610
```

Create `ask.json`:

```json
{
  "role": "Warehouse",
  "question": "What is the total of ORD-1001?"
}
```

```powershell
curl.exe -i -X POST http://localhost:5610/api/knowledge/ask -H "Content-Type: application/json" --data-binary "@ask.json"
```

## 6. Expected Output

The answer varies. The response must include citation `DOC-PUBLIC`.

## 7. Verification

1. Confirm the Warehouse request returns 200 and citation `DOC-PUBLIC`.
2. Confirm the answer is not empty.
3. Send role `Unknown` and confirm the request is rejected.
4. Confirm a hosted key is not stored in source files.
