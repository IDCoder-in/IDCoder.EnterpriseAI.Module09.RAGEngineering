# Lab 11 – Building an Enterprise Knowledge Assistant

## 1. Context

A real assistant gets more than questions about documents. People say hello, ask for their order, continue a conversation, or need a person. This lab shows the **patterns** that turn a RAG function into an assistant. Each part is small and independent.

> **Concept – a reception desk.** The person at the reception does not answer everything alone. They look at each visitor and decide: a leaflet from the shelf (documents), a look into the computer (database), or a call to a colleague (person). The most important skill is to **choose the right way**.

| Message | Right way |
|---|---|
| "What is your return policy?" | Documents (RAG) |
| "Where is my order ORD-1002?" | Database |
| "I want to talk to a person" | Handover |
| "Hello!" | A fixed text |

## 2. Goal

- Choose the right way for each message.
- Answer exact questions from data and not from similar texts.
- Understand a follow-up question.
- Hand over to a person at the right moment.
- Collect feedback that helps you to improve.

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
mkdir C:\LearnPath\Module09\Lab11
cd C:\LearnPath\Module09\Lab11
dotnet new console -n KnowledgeAssistant -f net10.0
cd KnowledgeAssistant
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

### Step 2 – Choose the way (router)

> **Concept – router.** A router reads the message and returns **one word** from a fixed list. Clear cases are decided by C# (an order number, or the words "talk to"). Only the rest goes to the model. An `enum` makes sure that the model cannot invent a new way.

**Create:** `Router.cs`

```csharp
using System.ComponentModel;
using System.Text.Json.Serialization;
using System.Text.RegularExpressions;
using Microsoft.Extensions.AI;

[JsonConverter(typeof(JsonStringEnumConverter<Way>))]
public enum Way { Greeting, Documents, Order, Person }

public sealed record Choice([property: Description("""
    Greeting = the message only says hello or thank you.
    Person = the customer wants to talk to a person or to somebody, or complains angrily.
    Order = the customer asks where their own parcel or order is.
    Documents = a question about the rules or services of the shop.
    """)] Way Way);

public static class Router
{
    public static async Task<(Way Way, string By)> ChooseAsync(string message)
    {
        if (Regex.IsMatch(message, @"\bORD-\d{4}\b", RegexOptions.IgnoreCase)) return (Way.Order, "C#");
        if (Regex.IsMatch(message, @"\b(talk|speak) to\b", RegexOptions.IgnoreCase)) return (Way.Person, "C#");
        ChatResponse<Choice> r = await Ai.Chat.GetResponseAsync<Choice>($"Customer message:\n{message}\n\nChoose the way that fits this message.", Ai.Options(maxTokens: 30));
        return r.TryGetResult(out Choice? c) ? (c.Way, "model") : (Way.Person, "fallback");
    }

    public static async Task RunAsync()
    {
        foreach (string message in new[]
        {
            "Where is ORD-1002?", "Hello!", "Can I send a mug back?", "This is the third time! I want to talk to somebody.", "When does the shop open?"
        })
        {
            var (way, by) = await ChooseAsync(message);
            Console.WriteLine($"{way,-10} ({by,-5})  {message}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Router.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Order      (C#   )  Where is ORD-1002?
Greeting   (model)  Hello!
Documents  (model)  Can I send a mug back?
Person     (C#   )  This is the third time! I want to talk to somebody.
Documents  (model)  When does the shop open?
```

The angry message was a hard case: with the model alone, our small model chose `Order`. The clear phrase "talk to" makes a C# rule possible, and this rule is always right. If something goes wrong, the fallback is a **person** and not a guess.

### Step 3 – Data or documents

> **Concept.** The state of an order changes every hour. It belongs into a database, and C# reads it with an exact key. RAG would find the *rule* about delivery, but not *this* parcel.

**Create:** `DataOrDocuments.cs`

```csharp
using System.Text.RegularExpressions;

public static class DataOrDocuments
{
    private static readonly Dictionary<string, (string Customer, string State)> Orders = new()
    {
        ["ORD-1001"] = ("lena", "delivered on Monday"),
        ["ORD-1002"] = ("omar", "on the way, arrives on Friday")
    };

    private static string FromData(string message, string customer)
    {
        string id = Regex.Match(message, @"ORD-\d{4}", RegexOptions.IgnoreCase).Value.ToUpperInvariant();
        return Orders.TryGetValue(id, out var order) && order.Customer == customer ? $"{id} is {order.State}." : $"I cannot find {id} in your orders.";
    }

    public static async Task RunAsync()
    {
        const string message = "Where is ORD-1002?";
        Console.WriteLine($"documents (RAG)   : {(await Kb.SearchAsync(message, 1))[0].Text}");
        Console.WriteLine($"data, user omar   : {FromData(message, "omar")}");
        Console.WriteLine($"data, user lena   : {FromData(message, "lena")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await DataOrDocuments.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
documents (RAG)   : Delivery: Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90.
data, user omar   : ORD-1002 is on the way, arrives on Friday.
data, user lena   : I cannot find ORD-1002 in your orders.
```

Lena gets the same answer as for an order that does not exist. So nobody can find out which order numbers are real.

### Step 4 – Understand a follow-up question

> **Concept.** People write "And if I need it tomorrow?". The search does not know what "it" is. First turn the follow-up into a **complete question**, then search. Module 10, Lab 01 goes deeper.

**Create:** `FollowUp.cs`

```csharp
public static class FollowUp
{
    public static async Task RunAsync()
    {
        const string first = "How fast is the normal delivery?", followUp = "And if I need it tomorrow?";
        string complete = await Ai.AskAsync($"""
            Previous question: {first}
            New question: {followUp}

            Write the new question as one complete question that can be understood alone. Reply with the question only.
            """, maxTokens: 40);

        foreach (var (label, question) in new[] { ("as written", followUp), ("complete", complete) })
        {
            var hit = (await Kb.SearchAsync(question, 1))[0];
            Console.WriteLine($"{label,-11}: {question}\n   {hit.Score:0.000} {hit.Text}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await FollowUp.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
as written : And if I need it tomorrow?
   0.545 Returns: You can send products back within 14 days. The product must be unused.
complete   : And if I need it tomorrow, what are my options for expedited delivery options?
   0.630 Delivery: Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90.
```

### Step 5 – When to call a person

> **Concept.** A good assistant knows its limits. Define clear signs in C#: the customer asks for a person, nothing was found, or the same customer failed twice. Give the colleague a short **summary**, so that the customer does not have to start again.

**Create:** `Handover.cs`

```csharp
public static class Handover
{
    private static string? Reason(bool wantsPerson, double bestScore, int failed) =>
        wantsPerson ? "customer asks for a person"
        : failed >= 2 ? "two answers did not help"
        : bestScore < 0.5 ? "no fitting document"
        : null;

    public static async Task RunAsync()
    {
        Console.WriteLine($"normal question : {Reason(false, 0.80, 0) ?? "assistant answers"}");
        Console.WriteLine($"nothing found   : {Reason(false, 0.31, 0)}");
        Console.WriteLine($"failed twice    : {Reason(false, 0.80, 2)}");
        Console.WriteLine($"wants a person  : {Reason(true, 0.80, 0)}\n");

        const string chat = """
            Customer: My kettle leaks. I bought it 5 months ago.
            Assistant: Kettles have a guarantee of 2 years. Keep the invoice.
            Customer: I have the invoice, but the form on your page does not work!
            Customer: I want to talk to a person.
            """;
        Console.WriteLine("Note for the colleague: " + await Ai.AskAsync($"{chat}\n\nSummarise for a colleague in at most two short sentences: what is the problem, and what does the customer need now? Use only facts from the chat.", maxTokens: 80));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Handover.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
normal question : assistant answers
nothing found   : no fitting document
failed twice    : two answers did not help
wants a person  : customer asks for a person

Note for the colleague: The customer's kettle is leaking and they need to initiate a repair or replacement process due to a 2-year guarantee. They are currently having trouble with the online form and want to speak to a person to resolve their issue.
```

### Step 6 – Learn from feedback

> **Concept.** A thumbs-down alone does not help you. Store it **with** the question and the page that was used. Then you see *where* the problem is: a missing document, a wrong search, or a bad answer.

**Create:** `Feedback.cs`

```csharp
public static class Feedback
{
    private sealed record Vote(string Question, string Page, double Score, bool Helpful);

    public static Task RunAsync()
    {
        Vote[] votes =
        [
            new("How much is express delivery?", "Delivery", 0.80, true),
            new("Can I park at your shop?", "Opening hours", 0.59, false),
            new("Is there a car park?", "Opening hours", 0.52, false),
            new("How long is tea fresh?", "Storage", 0.82, true),
            new("Do you have a parking space?", "Opening hours", 0.55, false)
        ];
        Console.WriteLine($"only counting : {votes.Count(v => !v.Helpful)} of {votes.Length} answers did not help");
        foreach (var g in votes.Where(v => !v.Helpful).GroupBy(v => v.Page))
            Console.WriteLine($"with context  : {g.Count()} bad answers used '{g.Key}':\n   {string.Join("\n   ", g.Select(v => v.Question))}\n-> A page about parking is missing.");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Feedback.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
only counting : 3 of 5 answers did not help
with context  : 3 bad answers used 'Opening hours':
   Can I park at your shop?
   Is there a car park?
   Do you have a parking space?
-> A page about parking is missing.
```

Here the conclusion in the last line is written by us: a person reads the list and sees it in a second. Without the questions, nobody would.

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

if (only is "all" or "1") await Router.RunAsync();
if (only is "all" or "2") await DataOrDocuments.RunAsync();
if (only is "all" or "3") await FollowUp.RunAsync();
if (only is "all" or "4") await Handover.RunAsync();
if (only is "all" or "5") await Feedback.RunAsync();
```

## 6. Expected Output

The wording of the model parts can differ. Parts 2 and 5 are exact.

| Pattern | Solves |
|---|---|
| Router | One tool for everything |
| Data lookup | Exact and private information |
| Complete question | Follow-ups |
| Handover | Limits of the assistant |
| Feedback with context | Blind improvement |

## 7. Verification

1. Part 1: the order number is recognised without a model.
2. Part 2: Lena cannot see the order of Omar.
3. Part 3: compare the scores of the two questions.
4. **Try it.** Send "Thanks, bye!" and "My order is late!!!" to the router.
5. **Think.** In which order would you connect these parts in a real assistant? (Router → data or complete question → RAG → checks → handover if needed.)

**Key takeaways**

- An assistant is mostly normal C#. The model does small, clear jobs.
- Exact data comes from a database, rules come from documents.
- Plan the way to a person from the beginning.

Next: [Lab 12 – Implementing Incremental Document Indexing](12-Implementing-Incremental-Document-Indexing.md)
