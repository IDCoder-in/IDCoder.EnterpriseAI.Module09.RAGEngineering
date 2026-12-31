# Lab 01 – Understanding RAG Architecture

## 1. Context

A chat model knows a lot about the world, and nothing about your company. **RAG** (Retrieval-Augmented Generation) solves this in three steps:

```text
question ─▶ 1. RETRIEVE the fitting pages ─▶ 2. AUGMENT the prompt with them ─▶ 3. GENERATE the answer
```

> **Concept – an open-book exam.** Without RAG, a student answers from memory. If they do not remember, they guess. With RAG, the student may look up the right page of the book first and then answer. The student did not become smarter. They have the right page in front of them.

Behind this are two processes:

| When | Steps | Labs |
|---|---|---|
| **Before** (once for each document) | Load → extract text → cut into chunks → embed → store | 02 – 05 |
| **For each question** | Embed the question → search → build the prompt → answer | 06 – 09 |

## 2. Goal

- Compare the answer of a model alone with a RAG answer.
- Understand why you do not simply send all documents.
- Change the knowledge without touching the model.
- Know questions for which RAG is the wrong tool.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
docker exec learnpath-ollama ollama pull nomic-embed-text
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

Groq has no embedding model. With only a Groq key, the lab uses Groq for chat and local Ollama for embeddings.

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab01
cd C:\LearnPath\Module09\Lab01
dotnet new console -n RagIdea -f net10.0
cd RagIdea
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

**Create:** `Embed.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Embed
{
    public static IEmbeddingGenerator<string, Embedding<float>> Generator { get; } = Create();

    public static async Task<float[]> TextAsync(string text) =>
        (await Generator.GenerateAsync(text)).Vector.ToArray();

    // 1.0 = same direction (same meaning), near 0 = unrelated.
    public static double Cosine(float[] a, float[] b)
    {
        double dot = 0, lengthA = 0, lengthB = 0;
        for (int i = 0; i < a.Length; i++)
        {
            dot += a[i] * b[i];
            lengthA += a[i] * a[i];
            lengthB += b[i] * b[i];
        }
        return dot / (Math.Sqrt(lengthA) * Math.Sqrt(lengthB));
    }

    private static IEmbeddingGenerator<string, Embedding<float>> Create()
    {
        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return new OpenAIClient(openAiKey)
                .GetEmbeddingClient("text-embedding-3-small").AsIEmbeddingGenerator();

        OpenAIClientOptions local = new() { Endpoint = new Uri("http://localhost:11434/v1") };
        return new OpenAIClient(new ApiKeyCredential("ollama"), local)
            .GetEmbeddingClient("nomic-embed-text").AsIEmbeddingGenerator();
    }
}
```

`Embed.cs` is plumbing. It picks an embedding provider (OpenAI, otherwise local Ollama) and offers `Embed.TextAsync(text)` and `Embed.Cosine(a, b)`.

**Create:** `Kb.cs`

```csharp
// A small knowledge base with its vectors. In a real project this is a vector database (Module 08).
public static class Kb
{
    public static readonly string[] Pages =
    [
        "Returns: You can send products back within 14 days. The product must be unused.",
        "Refunds: The money is back on your account 5 days after we receive the product.",
        "Delivery: Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90.",
        "Warranty: Kettles have a guarantee of 2 years. Keep the invoice.",
        "Storage: Keep tea dry and dark. It stays fresh for 18 months.",
        "Payment: We accept card and bank transfer.",
        "Opening hours: The shop is open from 9 to 18, Monday to Saturday."
    ];
    private static float[][]? _vectors;

    public static async Task<List<(string Text, double Score)>> SearchAsync(string question, int top)
    {
        _vectors ??= (await Embed.Generator.GenerateAsync(Pages)).Select(e => e.Vector.ToArray()).ToArray();
        float[] q = await Embed.TextAsync(question);
        return Pages.Select((p, i) => (p, Embed.Cosine(q, _vectors[i]))).OrderByDescending(x => x.Item2).Take(top).ToList();
    }
}
```

### Step 2 – Without and with the right page

> **Concept.** Without RAG, the prompt contains only the question. With RAG, it also contains a **source** and the instruction to use it. Look for the three comments `retrieve`, `augment` and `generate` in the code.

**Create:** `ClosedOrOpenBook.cs`

```csharp
public static class ClosedOrOpenBook
{
    public static async Task<string> RagAsync(string question)
    {
        string page = (await Kb.SearchAsync(question, 1))[0].Text;             // 1. retrieve
        string prompt = $"""
            Answer the question in one short sentence. Use only this source.
            If the source does not contain the answer, reply: I do not know.

            Source: {page}

            Question: {question}
            """;                                                                // 2. augment
        return await Ai.AskAsync(prompt, maxTokens: 60);                        // 3. generate
    }

    public static async Task RunAsync()
    {
        foreach (string question in new[] { "What does express delivery cost at Northwind Tea?", "How long is the guarantee for a kettle from Northwind Tea?" })
        {
            Console.WriteLine($"Q      : {question}");
            Console.WriteLine($"WITHOUT: {await Ai.AskAsync(question + " Answer in one short sentence.", maxTokens: 60)}");
            Console.WriteLine($"WITH   : {await RagAsync(question)}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await ClosedOrOpenBook.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Q      : What does express delivery cost at Northwind Tea?
WITHOUT: I don't have specific information about express delivery costs at Northwind Tea, as I don't have details about Northwind Tea's pricing policies.
WITH   : Express delivery at Northwind Tea costs 9.90.

Q      : How long is the guarantee for a kettle from Northwind Tea?
WITHOUT: I do not have specific information about the guarantee period for a kettle from Northwind Tea, as this information is not provided in my knowledge base.
WITH   : The guarantee for a kettle from Northwind Tea is 2 years.
```

**What changed?** The model is the same. Only the answers `WITH` contain our real values (9.90 and 2 years). They come from the page and not from the memory of the model.

### Step 3 – Why not send everything?

> **Concept.** You could put all documents into every prompt. With seven short pages this works. With 10,000 pages it does not fit into the context window, and you would pay for all of them with each question. Retrieval sends only what is needed.

**Create:** `EverythingOrOne.cs`

```csharp
using Microsoft.Extensions.AI;

public static class EverythingOrOne
{
    public static async Task RunAsync()
    {
        const string question = "How long does tea stay fresh?";
        string one = (await Kb.SearchAsync(question, 1))[0].Text;
        foreach (var (label, source) in new[] { ("all 7 pages", string.Join("\n", Kb.Pages)), ("1 page", one) })
        {
            ChatResponse r = await Ai.Chat.GetResponseAsync($"Answer in one short sentence. Use only this source.\n\n{source}\n\nQuestion: {question}", Ai.Options(maxTokens: 60));
            Console.WriteLine($"{label,-12} {r.Usage?.InputTokenCount,4} input tokens -> {r.Text.Trim()}");
        }
        Console.WriteLine($"With 10,000 pages of this size: about {10_000 * 20:0} tokens for each question");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await EverythingOrOne.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
all 7 pages   176 input tokens -> Tea stays fresh for 18 months.
1 page         66 input tokens -> Tea stays fresh for 18 months when kept dry and dark.
With 10,000 pages of this size: about 200000 tokens for each question
```

### Step 4 – New knowledge in one second

> **Concept.** Training a model again is slow and expensive. With RAG, you change a **document**, and the next answer uses it. No model was changed.

**Create:** `NewKnowledge.cs`

```csharp
public static class NewKnowledge
{
    private static async Task<string> AskAsync(string source) => await Ai.AskAsync(
        $"Answer in one short sentence. Use only this source.\n\nSource: {source}\n\nQuestion: What does express delivery cost?", maxTokens: 60);

    public static async Task RunAsync()
    {
        const string page = "Delivery: Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90.";
        Console.WriteLine("Monday : " + await AskAsync(page));
        Console.WriteLine("Tuesday: " + await AskAsync(page.Replace("9.90", "12.50")));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await NewKnowledge.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Monday : Express delivery costs 9.90.
Tuesday: Express delivery costs 12.50.
```

### Step 5 – When RAG is the wrong tool

> **Concept.** RAG finds **a few similar texts**. It cannot count, sum or compare *all* records, and it does not know live data. For these, use a database query.

**Create:** `WrongTool.cs`

```csharp
public static class WrongTool
{
    public static async Task RunAsync()
    {
        string[] orders = Enumerable.Range(1, 40).Select(i => $"Order ORD-{1000 + i}: {(i % 4 == 0 ? "late" : "on time")}").ToArray();

        float[] q = await Embed.TextAsync("How many orders are late?");
        List<(string Text, double Score)> scored = [];
        foreach (string o in orders) scored.Add((o, Embed.Cosine(q, await Embed.TextAsync(o))));
        string source = string.Join("\n", scored.OrderByDescending(s => s.Score).Take(3).Select(s => s.Text));

        Console.WriteLine($"RAG sees only 3 of 40 orders:\n{source}");
        Console.WriteLine("RAG answer : " + await Ai.AskAsync($"Use only this source.\n{source}\n\nHow many orders are late? Reply with the number only.", maxTokens: 10));
        Console.WriteLine($"C# answer  : {orders.Count(o => o.EndsWith("late"))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WrongTool.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
RAG sees only 3 of 40 orders:
Order ORD-1008: late
Order ORD-1004: late
Order ORD-1028: late
RAG answer : 3
C# answer  : 10
```

The RAG answer can be at most 3, because it never saw the other orders. It does not tell you that.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await ClosedOrOpenBook.RunAsync();
if (only is "all" or "2") await EverythingOrOne.RunAsync();
if (only is "all" or "3") await NewKnowledge.RunAsync();
if (only is "all" or "4") await WrongTool.RunAsync();
```

## 6. Expected Output

The wording depends on the model. The numbers in the answers should come from the pages.

| Question | Tool |
|---|---|
| "What is your return policy?" | RAG |
| "How many orders are late?" | Database query |
| "Where is my order?" | Database query for this order |
| "Write a friendly text" | Model alone |

## 7. Verification

1. Part 1: the answers with RAG contain 9.90 and 2 years.
2. Part 2: one page needs far fewer tokens.
3. Part 3: the second answer contains the new price.
4. **Try it.** Ask `RagAsync("Do you have a parking space?")`. Does it admit that it does not know?
5. **Think.** Which of the three steps failed if the answer is wrong, but the correct page was found? (Generation. If the wrong page was found: retrieval.)

**Key takeaways**

- RAG = find the right page, put it into the prompt, answer.
- Knowledge lives in documents, so it is easy to change.
- RAG reads a few texts. It does not count or calculate.

Next: [Lab 02 – Building a Document Ingestion Application](02-Building-Document-Ingestion-Application.md)
