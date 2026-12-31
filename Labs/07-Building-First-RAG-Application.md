# Lab 07 – Building Your First RAG Application

## 1. Context

Now you connect the parts: search (Lab 06) and a chat model. The bridge between them is the **prompt**.

```text
question ─▶ search ─▶ good enough? ──no──▶ "I do not know" (no model call)
                          │ yes
                          ▼
              prompt with rules + source + question ─▶ model ─▶ answer
```

> **Concept – grounding.** An answer is *grounded* if everything in it comes from the given source. You ask for it with a clear rule: "Use only the source." Without this rule, the model mixes your facts with things that it remembers or invents, and you cannot see the difference.

## 2. Goal

- Write a RAG function in a few lines.
- Compare a prompt with and without grounding rules.
- Handle questions without an answer, in two places.
- See that a wrong search leads to a wrong answer.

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
mkdir C:\LearnPath\Module09\Lab07
cd C:\LearnPath\Module09\Lab07
dotnet new console -n FirstRag -f net10.0
cd FirstRag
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

### Step 2 – The complete RAG function

> **Concept.** A RAG function has three steps: search the pages, build a prompt from rules, sources and question, and call the model. A check after the search saves the call if nothing fits.

**Create:** `Rag.cs`

```csharp
public static class Rag
{
    public const string Rules = """
        You answer customers of a tea shop.
        Use only the facts in the sources. Do not add other facts.
        A rule for "products" is valid for each product that we sell, for example a mug.
        If the sources do not contain the answer, reply exactly: I do not know.
        Answer in one or two short sentences.
        """;

    public static async Task<string> AnswerAsync(string question, int top = 2)
    {
        var hits = (await Kb.SearchAsync(question, top)).Where(h => h.Score >= 0.5).ToList();     // 1. retrieve
        if (hits.Count == 0) return "I do not know. (no source found, model not called)";

        string prompt = $"Sources:\n{string.Join("\n", hits.Select(h => $"- {h.Text}"))}\n\nQuestion: {question}";   // 2. augment
        return await Ai.AskAsync(prompt, Rules, maxTokens: 80);                                      // 3. generate
    }

    public static async Task RunAsync()
    {
        foreach (string question in new[] { "How long do I have to return a mug?", "How much is express delivery?", "How long does tea stay fresh?" })
            Console.WriteLine($"Q: {question}\nA: {await AnswerAsync(question)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Rag.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Q: How long do I have to return a mug?
A: You can return a mug within 14 days if it is unused.

Q: How much is express delivery?
A: Express delivery costs 9.90.

Q: How long does tea stay fresh?
A: Tea stays fresh for 18 months when kept dry and dark.
```

Look at the third rule in the prompt. Our page speaks about *products*, and the customer asks about a *mug*. Without this rule, our small model answered "I do not know", because the word *mug* is not in the page. If your model refuses too often, tell it how general the sources are.

This is a complete RAG application. Everything after this makes it better, not different.

### Step 3 – With and without rules

> **Concept.** Giving the source is not enough. You must also say **how** to use it, and what to do if the answer is missing.

**Create:** `WithRules.cs`

```csharp
public static class WithRules
{
    public static async Task RunAsync()
    {
        string source = Kb.Pages[2];                          // the delivery page
        foreach (string question in new[] { "Do you deliver to Norway, and what does it cost?", "Which company brings the parcels?" })
        {
            string prompt = $"Sources:\n- {source}\n\nQuestion: {question}";
            Console.WriteLine($"Q: {question}");
            Console.WriteLine($"   without rules: {(await Ai.AskAsync(prompt, maxTokens: 80)).ReplaceLineEndings(" ")}");
            Console.WriteLine($"   with rules   : {await Ai.AskAsync(prompt, Rag.Rules, maxTokens: 80)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await WithRules.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Q: Do you deliver to Norway, and what does it cost?
   without rules: Based on the information provided in the sources, it does not specify delivery details for Norway. The information given is about delivery services in China, including the time it takes for parcels to arrive and the cost for express delivery. Therefore, I don't have the specific details about delivery to Norway. For accurate information about delivery services to Norway, you would need to check with the relevant delivery service provider or Alibaba
   with rules   : I do not know.
Q: Which company brings the parcels?
   without rules: Based on the information provided in the sources, the company that brings the parcels is not explicitly named. However, the delivery details suggest that the company offers both standard delivery (3 working days) and express delivery (1 day, with an additional cost of 9.90).   Given the details, it seems like the company is Alibaba, as they are known for their extensive delivery services, including
   with rules   : I do not know.
```

The page says nothing about Norway or the delivery company. Without rules, our model **invented** details: it wrote about China and even named a company, although neither is in the source. With rules, it is short and honest. (A larger model invents less, but the rules are still needed.)

### Step 4 – Two gates for "I do not know"

> **Concept.** There are two different cases:
>
> 1. The search finds **nothing similar**. The program answers by itself: free and safe.
> 2. The search finds something **similar without the answer**. Then only the rule in the prompt helps.

**Create:** `TwoGates.cs`

```csharp
public static class TwoGates
{
    public static async Task RunAsync()
    {
        foreach (string question in new[] { "Who is the president of France?", "Can I park at your shop?", "Is the shop open on Saturday?" })
        {
            var best = (await Kb.SearchAsync(question, 1))[0];
            Console.WriteLine($"Q: {question}\n   best page: {best.Text.Split(':')[0]} ({best.Score:0.000})\n   A: {await Rag.AnswerAsync(question)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await TwoGates.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Q: Who is the president of France?
   best page: Opening hours (0.418)
   A: I do not know. (no source found, model not called)
Q: Can I park at your shop?
   best page: Opening hours (0.590)
   A: I do not know.
Q: Is the shop open on Saturday?
   best page: Opening hours (0.820)
   A: Yes, the shop is open on Saturday as its opening hours are from 9 to 18, Monday to Saturday.
```

### Step 5 – Wrong page, wrong answer

> **Concept.** The model trusts the source. If the search brings an old or wrong page, the answer is wrong, friendly and confident. So when an answer is wrong, **look at the sources first** and only then at the prompt.

**Create:** `WrongPage.cs`

```csharp
public static class WrongPage
{
    public static async Task RunAsync()
    {
        const string question = "How long is the guarantee for a kettle?";
        foreach (var (label, page) in new[]
        {
            ("correct page", "Warranty: Kettles have a guarantee of 2 years."),
            ("old page", "Warranty (from 2019): Kettles have a guarantee of 6 months."),
            ("other topic", "Storage: Keep tea dry and dark. It stays fresh for 18 months.")
        })
            Console.WriteLine($"{label,-13}: {await Ai.AskAsync($"Sources:\n- {page}\n\nQuestion: {question}", Rag.Rules, maxTokens: 60)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WrongPage.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
correct page : The guarantee for a kettle is 2 years.
old page     : Warranty is 6 months.
other topic  : I do not know.
```

The prompt and the model were the same in all three cases.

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

if (only is "all" or "1") await Rag.RunAsync();
if (only is "all" or "2") await WithRules.RunAsync();
if (only is "all" or "3") await TwoGates.RunAsync();
if (only is "all" or "4") await WrongPage.RunAsync();
```

## 6. Expected Output

The wording depends on the model. The facts must come from the pages.

| Answer is wrong because | Repair |
|---|---|
| The correct page was not found | Search, chunks (Labs 04, 06) |
| The page is old | Ingestion (Labs 02, 12) |
| The page was right, the answer was not | Prompt, or a larger model |

## 7. Verification

1. Part 1: check each number against `Kb.cs`.
2. Part 3: the question about France causes no model call.
3. Part 4: the old page leads to a wrong answer.
4. **Try it.** Print the complete prompt in `AnswerAsync`. This is the most useful habit in RAG development.
5. **Try it.** Ask a question in another language. Does the search still find the page?

**Key takeaways**

- RAG is a search, a prompt and one model call.
- Rules for the source are as important as the source.
- Check the sources first when an answer is wrong.

Next: [Lab 08 – Implementing Context Construction and Prompt Augmentation](08-Implementing-Context-Construction-And-Prompt-Augmentation.md)
