# Lab 06 – Implementing Vector-Based Document Retrieval

## 1. Context

**Retrieval** decides which chunks the model will see. If the right chunk is missing, even the best model cannot answer correctly.

> **Concept – a good assistant before a meeting.** You have ten minutes and ask your assistant for the papers. If they bring too few, you miss a fact. If they bring the whole archive, you do not find it. A good assistant brings the **few right pages**, and says so if there are none.

The main settings:

| Setting | Question |
|---|---|
| **Top k** | How many chunks at most? |
| **Minimum score** | How similar must a chunk be? |
| **Neighbours** | Do I also need the text before and after? |
| **Variety** | Do my results say the same thing three times? |

## 2. Goal

- See what a different top k finds and costs.
- Reject questions without a fitting document.
- Add neighbouring chunks.
- Avoid repeated results.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), or an OpenAI API key. Groq has no embedding model in this LearnPath

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab06
cd C:\LearnPath\Module09\Lab06
dotnet new console -n DocumentRetrieval -f net10.0
cd DocumentRetrieval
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

### Step 2 – How many chunks?

> **Concept.** Some questions need one chunk, others need two. A small k misses facts, and a large k adds noise and cost.

**Create:** `TopK.cs`

```csharp
public static class TopK
{
    public static async Task RunAsync()
    {
        // This question needs TWO pages: the return period and the refund time.
        const string question = "How long do I have to return a mug, and when do I get my money back?";
        foreach (int k in new[] { 1, 2, 5 })
        {
            var hits = await Kb.SearchAsync(question, k);
            bool returns = hits.Any(h => h.Text.StartsWith("Returns")), refunds = hits.Any(h => h.Text.StartsWith("Refunds"));
            Console.WriteLine($"k={k}: {hits.Sum(h => h.Text.Length),3} characters, has both facts: {(returns && refunds ? "yes" : "no"),-3} [{string.Join(", ", hits.Select(h => h.Text.Split(':')[0]))}]");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await TopK.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
k=1:  79 characters, has both facts: no  [Refunds]
k=2: 158 characters, has both facts: yes [Refunds, Returns]
k=5: 371 characters, has both facts: yes [Refunds, Returns, Warranty, Storage, Delivery]
```

Three to five chunks are a common start.

### Step 3 – Nothing fits

> **Concept.** Vector search *always* returns the closest chunk, also for a question that has nothing to do with your documents. A **minimum score** allows the answer "nothing found". Then you do not even call the chat model.

**Create:** `MinimumScore.cs`

```csharp
public static class MinimumScore
{
    public static async Task RunAsync()
    {
        foreach (string question in new[] { "How much is express delivery?", "How do I keep my tea fresh?", "Can I park at your shop?", "Who is the president of France?" })
        {
            var (text, score) = (await Kb.SearchAsync(question, 1))[0];
            Console.WriteLine($"{score:0.000} {(score >= 0.5 ? "use " : "drop")} {question,-33} -> {text.Split(':')[0]}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await MinimumScore.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
0.801 use  How much is express delivery?     -> Delivery
0.821 use  How do I keep my tea fresh?       -> Storage
0.590 use  Can I park at your shop?          -> Opening hours
0.418 drop Who is the president of France?   -> Opening hours
```

Look at the parking question. The page about the shop is similar enough to pass, but it does not answer the question. The score says "same topic" and **not** "contains the answer". That is why the prompt also needs the rule "say that you do not know" (Lab 07).

### Step 4 – Bring the neighbours

> **Concept.** A small chunk is good for finding, but the needed fact is sometimes in the **next** sentence. So search with small chunks, and then add the chunk before and after.

**Create:** `Neighbours.cs`

```csharp
public static class Neighbours
{
    public static async Task RunAsync()
    {
        string[] parts =                                             // one document, cut into sentences
        [
            "This page is about damaged goods.", "Take a photo of the broken product.", "Send it to us within 48 hours.",
            "We then send you a new product.", "The old one does not have to be returned."
        ];
        float[] q = await Embed.TextAsync("My mug is broken, should I take a picture?");
        List<double> scores = [];
        foreach (string p in parts) scores.Add(Embed.Cosine(q, await Embed.TextAsync(p)));
        int best = scores.IndexOf(scores.Max());

        Console.WriteLine($"only the hit    : {parts[best]}");
        Console.WriteLine($"with neighbours : {string.Join(" ", parts[Math.Max(0, best - 1)..Math.Min(parts.Length, best + 2)])}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Neighbours.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
only the hit    : Take a photo of the broken product.
with neighbours : This page is about damaged goods. Take a photo of the broken product. Send it to us within 48 hours.
```

Only the second version contains the deadline of 48 hours, which the customer must know.

### Step 5 – Avoid repetition

> **Concept.** Large document collections repeat themselves: old versions, copies, similar mails. Then all top results say the same thing. Skip a result that is almost the same as one that you already have.

**Create:** `Variety.cs`

```csharp
public static class Variety
{
    public static async Task RunAsync()
    {
        string[] pages =
        [
            "You can send products back within 14 days.", "Products can be sent back within 14 days.", "You can send back products within 14 days.",
            "Refunds need the original invoice.", "Return parcels are free of charge."
        ];
        float[] q = await Embed.TextAsync("How do I send a product back?");
        List<(string Text, float[] Vector, double Score)> all = [];
        foreach (string p in pages) { float[] v = await Embed.TextAsync(p); all.Add((p, v, Embed.Cosine(q, v))); }
        var ranked = all.OrderByDescending(a => a.Score).ToList();

        List<(string Text, float[] Vector, double Score)> varied = [];
        foreach (var hit in ranked)
            if (varied.Count < 3 && varied.All(v => Embed.Cosine(v.Vector, hit.Vector) < 0.9)) varied.Add(hit);

        Console.WriteLine("simple top 3:\n   " + string.Join("\n   ", ranked.Take(3).Select(r => r.Text)));
        Console.WriteLine("without repetition:\n   " + string.Join("\n   ", varied.Select(r => r.Text)));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Variety.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
simple top 3:
   You can send products back within 14 days.
   You can send back products within 14 days.
   Products can be sent back within 14 days.
without repetition:
   You can send products back within 14 days.
   Return parcels are free of charge.
   Refunds need the original invoice.
```

The simple top 3 contains **one** fact, three times. The second list contains three different facts for the same number of chunks.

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

if (only is "all" or "1") await TopK.RunAsync();
if (only is "all" or "2") await MinimumScore.RunAsync();
if (only is "all" or "3") await Neighbours.RunAsync();
if (only is "all" or "4") await Variety.RunAsync();
```

## 6. Expected Output

Scores depend on the embedding model. The limits 0.5 and 0.9 fit `nomic-embed-text`. For another model you must find your own.

| Symptom | Try |
|---|---|
| Facts are missing | Larger k, neighbours |
| Answers about the wrong topic | Minimum score |
| Repeated content | Remove similar results |
| Codes are not found | Hybrid search (Module 08, Lab 09) |

## 7. Verification

1. Part 1: find the smallest k that contains both facts.
2. Part 2: the question about France is dropped.
3. Part 4: the second list has no repeated fact.
4. **Try it.** Write ten questions with the page you expect, and count how often it is on place 1 and in the top 3. This is your first evaluation (Module 10, Lab 10).
5. **Think.** Why not always use k = 20? (Cost, noise, and important text can be overlooked in the middle.)

**Key takeaways**

- Retrieval decides the quality of the whole system.
- A high score means "same topic", not "contains the answer".
- Search small, then add what is around it.

Next: [Lab 07 – Building Your First RAG Application](07-Building-First-RAG-Application.md)
