# Lab 04 – Implementing Document Chunking

## 1. Context

A document can have 100 pages. An answer often needs only three sentences. So we cut each document into small parts, called **chunks**. Each chunk gets its own embedding.

> **Concept – slices of bread.** You do not eat a whole loaf at once. Slices that are too thick do not fit into your mouth, and crumbs do not hold any butter. A good chunk has the right size: **one topic, understandable by itself**.

| Chunks too small | Chunks too large |
|---|---|
| "It takes 1 day." (What takes 1 day?) | Five topics in one vector, a weak match |
| Many parts needed for one answer | More tokens, higher cost |

## 2. Goal

- See how a simple cut destroys sentences.
- Repair it with overlap and with natural borders.
- Measure how the chunk size changes the search.
- Give each chunk its context.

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
mkdir C:\LearnPath\Module09\Lab04
cd C:\LearnPath\Module09\Lab04
dotnet new console -n DocumentChunking -f net10.0
cd DocumentChunking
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

**Create:** `Handbook.cs`

```csharp
public static class Handbook
{
    public const string Text = """
        # Delivery
        Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90. We send a tracking number by email.

        # Returns
        You can send products back within 14 days. The product must be unused. The money is back on your account 5 days after we receive the product.

        # Warranty
        Kettles have a guarantee of 2 years. Keep the invoice. We do not repair damage from falling.
        """;
}
```

### Step 2 – Cut after a fixed length

> **Concept.** The simplest method counts characters and cuts, for example after every 90. It works with every text, but it does not care about words or sentences.

**Create:** `FixedSize.cs`

```csharp
public static class FixedSize
{
    public static List<string> Split(string text, int size, int overlap = 0)
    {
        if (overlap >= size) throw new ArgumentException("The overlap must be smaller than the size.");      // otherwise an endless loop
        List<string> chunks = [];
        for (int start = 0; start < text.Length; start += size - overlap)
        {
            chunks.Add(text.Substring(start, Math.Min(size, text.Length - start)).ReplaceLineEndings(" ").Trim());
            if (start + size >= text.Length) break;
        }
        return chunks;
    }

    public static Task RunAsync()
    {
        Console.WriteLine("size 90, no overlap");
        foreach (string c in Split(Handbook.Text, 90).Take(4)) Console.WriteLine($"   [{c}]");
        Console.WriteLine("size 90, overlap 40");
        foreach (string c in Split(Handbook.Text, 90, 40).Take(4)) Console.WriteLine($"   [{c}]");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await FixedSize.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
size 90, no overlap
   [# Delivery Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90.]
   [We send a tracking number by email.  # Returns You can send products back within 14 da]
   [ys. The product must be unused. The money is back on your account 5 days after we receive]
   [the product.  # Warranty Kettles have a guarantee of 2 years. Keep the invoice. We do n]
size 90, overlap 40
   [# Delivery Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90.]
   [ess delivery takes 1 day and costs 9.90. We send a tracking number by email.  # Returns]
   [tracking number by email.  # Returns You can send products back within 14 days. The pr]
   [end products back within 14 days. The product must be unused. The money is back on your ac]
```

Without overlap, words and facts are cut into two pieces, and neither chunk contains the complete fact.

> **Concept – overlap.** Each chunk repeats the end of the previous one. A sentence that is cut in one chunk is more often complete in the next. The price: more chunks and repeated text.

### Step 3 – Cut at natural borders

> **Concept.** The author has already divided the text: into sections, paragraphs and sentences. Use these borders. A section about one topic is usually the best chunk.

**Create:** `BySection.cs`

```csharp
public sealed record Chunk(string Title, string Text);

public static class BySection
{
    public static List<Chunk> Split(string document) =>
        document.Split("# ", StringSplitOptions.RemoveEmptyEntries)
            .Select(s => s.Trim().Split('\n', 2))
            .Where(p => p.Length == 2)
            .Select(p => new Chunk(p[0].Trim(), p[1].Trim())).ToList();

    public static Task RunAsync()
    {
        foreach (Chunk c in Split(Handbook.Text)) Console.WriteLine($"[{c.Title}] {c.Text}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await BySection.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
[Delivery] Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90. We send a tracking number by email.
[Returns] You can send products back within 14 days. The product must be unused. The money is back on your account 5 days after we receive the product.
[Warranty] Kettles have a guarantee of 2 years. Keep the invoice. We do not repair damage from falling.
```

**What changed?** Each chunk is complete and has one topic. This works only if your extraction kept the headings (Lab 03). If a section is very long, cut it again at its sentences.

### Step 4 – How size changes the search

> **Concept.** A small chunk has one clear topic, so its vector is sharp. A large chunk contains more facts, but its vector is a mixture. Which size is better depends on the question, so we compare three sizes.

**Create:** `SizeAndSearch.cs`

```csharp
using System.Text.RegularExpressions;

public static class SizeAndSearch
{
    public static async Task RunAsync()
    {
        string[] sentences = BySection.Split(Handbook.Text).SelectMany(c => Regex.Split(c.Text, @"(?<=\.)\s+")).ToArray();
        string[] sections = BySection.Split(Handbook.Text).Select(c => c.Text).ToArray();

        foreach (string question in new[] { "How much is express delivery?", "My kettle fell down. Will you repair it?" })
        {
            float[] q = await Embed.TextAsync(question);
            Console.WriteLine($"Q: {question}");
            foreach (var (label, chunks) in new[] { ("sentence", sentences), ("section", sections), ("whole text", [Handbook.Text]) })
            {
                (string Text, double Score) best = ("", -1);
                foreach (string c in chunks)
                {
                    double score = Embed.Cosine(q, await Embed.TextAsync(c));
                    if (score > best.Score) best = (c, score);
                }
                string shown = best.Text.ReplaceLineEndings(" ");
                Console.WriteLine($"   {label,-10} {best.Score:0.000}  {(shown.Length > 95 ? shown[..95] + "..." : shown)}");
            }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await SizeAndSearch.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Q: How much is express delivery?
   sentence   0.845  Express delivery takes 1 day and costs 9.90.
   section    0.756  Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90. We send a tracki...
   whole text 0.636  # Delivery Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90. We se...
Q: My kettle fell down. Will you repair it?
   sentence   0.651  We do not repair damage from falling.
   section    0.736  Kettles have a guarantee of 2 years. Keep the invoice. We do not repair damage from falling.
   whole text 0.615  # Delivery Parcels arrive in 3 working days. Express delivery takes 1 day and costs 9.90. We se...
```

**Read the output.** There is no size that always wins. For the first question, the single **sentence** matches best. For the second, the **section** is better: the sentence "We do not repair damage from falling" does not mention a kettle, but its section does. The **whole text** has the lowest score both times, because it mixes three topics. A good start for many documents is one section or 200 to 400 words. Then test with your own questions.

### Step 5 – A chunk must stand alone

> **Concept.** A chunk loses its surroundings. "It costs 9.90" says nothing if you do not know what "it" is. Add the **title** (and the document name) to the text before you create the embedding.

**Create:** `WithTitle.cs`

```csharp
public static class WithTitle
{
    public static async Task RunAsync()
    {
        (string Title, string Text)[] chunks =
        [
            ("Express delivery", "It takes 1 day and costs 9.90."),
            ("Gift wrapping", "It takes 1 day and costs 2.00.")
        ];
        float[] q = await Embed.TextAsync("How much is express delivery?");
        foreach (var (title, text) in chunks)
            Console.WriteLine($"{text,-34} alone {Embed.Cosine(q, await Embed.TextAsync(text)):0.000}   with title '{title}' {Embed.Cosine(q, await Embed.TextAsync($"{title}: {text}")):0.000}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WithTitle.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
It takes 1 day and costs 9.90.     alone 0.525   with title 'Express delivery' 0.816
It takes 1 day and costs 2.00.     alone 0.532   with title 'Gift wrapping' 0.526
```

Without a title, the two chunks are nearly equal, and the search must guess. With the title, the right one is clearly ahead. Module 10, Lab 07 continues this idea.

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

if (only is "all" or "1") await FixedSize.RunAsync();
if (only is "all" or "2") await BySection.RunAsync();
if (only is "all" or "3") await SizeAndSearch.RunAsync();
if (only is "all" or "4") await WithTitle.RunAsync();
```

## 6. Expected Output

Parts 1 and 2 are exact. The scores of parts 3 and 4 depend on the embedding model.

| Method | Good | Bad |
|---|---|---|
| Fixed size | Works with every text | Cuts sentences |
| Fixed size + overlap | Fewer lost facts | Repeats text |
| Sections / paragraphs | One topic each | Needs structure |

## 7. Verification

1. Part 1: find a word that is cut in the version without overlap.
2. Part 2: three chunks with three titles.
3. Part 4: the title makes the difference visible.
4. **Try it.** Set the size in part 1 to 300 and to 30. What happens to the number of chunks and to the content?
5. **Think.** Your documents are contracts with numbered paragraphs. Where do you cut? (At the paragraphs, and you keep the number as the title.)

**Key takeaways**

- One chunk, one topic, understandable alone.
- Prefer natural borders to a fixed length.
- Add the title to each chunk.

Next: [Lab 05 – Generating and Storing Document Embeddings](05-Generating-And-Storing-Document-Embeddings.md)
