# Lab 12 – Implementing Incremental Document Indexing

## 1. Context

Documents change every day. If the index does not change with them, the assistant gives yesterday's answers. The simple solution is to build everything again each night. With 100,000 documents, that is slow and expensive, although only 20 of them have changed.

> **Concept – incremental indexing.** Compare the folder with the index, and do only the difference. It is like a shopping list: you do not empty the whole fridge and buy everything again. You look at what is **missing**, what is **bad** and what must be **thrown away**.

| Situation | Action |
|---|---|
| In the folder, not in the index | **Add** |
| In both, with different content | **Change** |
| In both, with the same content | Nothing |
| Only in the index | **Delete** |

## 2. Goal

- Compare a full rebuild with an incremental run.
- Recognise changes by content and not by date.
- See what happens if you forget deleted files.
- Save even more by comparing single chunks.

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
mkdir C:\LearnPath\Module09\Lab12
cd C:\LearnPath\Module09\Lab12
dotnet new console -n IncrementalIndexing -f net10.0
cd IncrementalIndexing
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

**Create:** `Index.cs`

```csharp
using System.Security.Cryptography;
using System.Text;

public static class Index
{
    public static string Hash(string text) => Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(text)))[..8];

    // What must be done? A pure comparison: no model, no change.
    public static (List<string> Add, List<string> Change, List<string> Delete, int Same) Compare(
        Dictionary<string, string> files, Dictionary<string, string> indexedHashes)
    {
        List<string> add = [], change = [];
        int same = 0;
        foreach (var (name, text) in files)
        {
            if (!indexedHashes.TryGetValue(name, out string? old)) add.Add(name);
            else if (old != Hash(text)) change.Add(name);
            else same++;
        }
        return (add, change, indexedHashes.Keys.Except(files.Keys).ToList(), same);
    }
}
```

### Step 2 – Find the difference

> **Concept.** Store a **hash** (a fingerprint) of each document in the index. Then a simple comparison of two lists tells you what is new, changed, deleted or the same. No model is needed.

**Create:** `Difference.cs`

```csharp
public static class Difference
{
    public static Task RunAsync()
    {
        Dictionary<string, string> yesterday = new()
        {
            ["returns.txt"] = "Returns within 14 days.", ["delivery.txt"] = "Delivery in 3 days.", ["summer-sale.txt"] = "20 % off until August."
        };
        Dictionary<string, string> hashes = yesterday.ToDictionary(f => f.Key, f => Index.Hash(f.Value));

        Dictionary<string, string> today = new()
        {
            ["returns.txt"] = "Returns within 30 days.",             // changed
            ["delivery.txt"] = "Delivery in 3 days.",                // the same
            ["gifts.txt"] = "Gift wrapping costs 2.00."              // new; the summer sale was deleted
        };
        foreach (var (label, files) in new[] { ("today", today), ("nothing happened", yesterday) })
        {
            var d = Index.Compare(files, hashes);
            Console.WriteLine($"{label}: add [{string.Join(", ", d.Add)}] change [{string.Join(", ", d.Change)}] delete [{string.Join(", ", d.Delete)}] same {d.Same}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Difference.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
today: add [gifts.txt] change [returns.txt] delete [summer-sale.txt] same 1
nothing happened: add [] change [] delete [] same 3
```

Why a hash and not the date of the file? A copy or a backup changes the date without changing the text. A hash looks only at the content.

### Step 3 – Full rebuild or difference

> **Concept.** The work should depend on the number of **changes**, and not on the number of documents. We change 1 and add 1 of about 80 documents, and measure both ways.

**Create:** `FullOrDifference.cs`

```csharp
using System.Diagnostics;

public static class FullOrDifference
{
    public static async Task RunAsync()
    {
        Dictionary<string, string> files = Enumerable.Range(1, 80).ToDictionary(i => $"doc{i}.txt", i => $"Document {i}: rule number {i} of our company handbook.");
        Dictionary<string, string> hashes = files.ToDictionary(f => f.Key, f => Index.Hash(f.Value));
        await Embed.TextAsync("warm up");
        files["doc7.txt"] = "Document 7: this rule was changed today.";
        files["doc81.txt"] = "Document 81: a new rule.";

        Stopwatch watch = Stopwatch.StartNew();
        foreach (string text in files.Values) await Embed.TextAsync(text);
        Console.WriteLine($"full rebuild: {files.Count,2} embeddings, {watch.ElapsedMilliseconds,5} ms");

        watch.Restart();
        var d = Index.Compare(files, hashes);
        foreach (string name in d.Add.Concat(d.Change)) await Embed.TextAsync(files[name]);
        Console.WriteLine($"difference  : {d.Add.Count + d.Change.Count,2} embeddings, {watch.ElapsedMilliseconds,5} ms");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await FullOrDifference.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
full rebuild: 81 embeddings,  3339 ms
difference  :  2 embeddings,    68 ms
```

With a hosted model you also save the money for the other 79 texts.

### Step 4 – The forgotten delete

> **Concept.** Adding and changing feels natural. Deleting is often forgotten, because nothing seems to be broken. But the deleted document lives on in the index, and the assistant still uses it.

**Create:** `ForgottenDelete.cs`

```csharp
public static class ForgottenDelete
{
    public static async Task RunAsync()
    {
        Dictionary<string, string> index = new() { ["summer-sale.txt"] = "Summer sale: 20 percent off on all mugs.", ["delivery.txt"] = "Delivery takes 3 working days." };
        string[] folder = ["delivery.txt"];                                   // the sale is over, the file was deleted

        foreach (bool withDelete in new[] { false, true })
        {
            if (withDelete) foreach (string gone in index.Keys.Except(folder).ToList()) index.Remove(gone);
            float[] q = await Embed.TextAsync("Is there a discount on mugs?");
            (string Text, double Score) best = ("", -1);
            foreach (string text in index.Values)
            {
                double s = Embed.Cosine(q, await Embed.TextAsync(text));
                if (s > best.Score) best = (text, s);
            }
            Console.WriteLine($"{(withDelete ? "with delete   " : "without delete")}: {best.Score:0.000} {(best.Score >= 0.5 ? best.Text : "nothing found")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await ForgottenDelete.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
without delete: 0.793 Summer sale: 20 percent off on all mugs.
with delete   : 0.311 nothing found
```

> **A safety rule.** If the folder is suddenly empty, probably the network drive is missing and not all your documents. Stop if a run wants to delete more than, for example, 20 percent of the index, and ask a person.

### Step 5 – Compare chunks

> **Concept.** A handbook has 200 chunks, and somebody corrects one sentence. With a hash for the **file**, you embed 200 chunks again. With a hash for each **chunk**, only one.

**Create:** `ChunkLevel.cs`

```csharp
public static class ChunkLevel
{
    public static Task RunAsync()
    {
        string[] before = Enumerable.Range(1, 200).Select(i => $"Paragraph {i}: text of rule {i}.").ToArray();
        string[] corrected = [.. before];
        corrected[41] = "Paragraph 42: corrected text of rule 42.";
        string[] inserted = ["Paragraph 0: a new introduction.", .. before];

        HashSet<string> known = before.Select(Index.Hash).ToHashSet();
        foreach (var (label, chunks) in new[] { ("one sentence corrected", corrected), ("new paragraph at the top", inserted) })
            Console.WriteLine($"{label,-25}: file hash -> {chunks.Length} new embeddings | chunk hash -> {chunks.Count(c => !known.Contains(Index.Hash(c)))}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await ChunkLevel.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
one sentence corrected   : file hash -> 200 new embeddings | chunk hash -> 1
new paragraph at the top : file hash -> 201 new embeddings | chunk hash -> 1
```

This works because we cut at paragraphs. With chunks of a fixed length, one new sentence at the top moves **all** borders, and every chunk is different. This is one more reason for natural borders (Lab 04).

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

if (only is "all" or "1") await Difference.RunAsync();
if (only is "all" or "2") await FullOrDifference.RunAsync();
if (only is "all" or "3") await ForgottenDelete.RunAsync();
if (only is "all" or "4") await ChunkLevel.RunAsync();
```

## 6. Expected Output

Parts 1 and 4 are exact. Times and scores depend on your computer and model.

| When do you need a full rebuild? | Why |
|---|---|
| New embedding model | Old vectors do not fit any more |
| New way of chunking or cleaning | All chunks change |
| Only new documents | Not needed |

## 7. Verification

1. Part 1: each of the four situations appears once.
2. Part 2: only two embeddings are created.
3. Part 3: the old sale appears only without the delete.
4. **Try it.** In part 1, rename `delivery.txt` to `shipping.txt`. What does the comparison say? (One delete and one add.)
5. **Think.** The program stops in the middle of a run. When may you store the new hash? (Only after the vectors are saved. Then the next run repeats the open work.)

**Key takeaways**

- Compare first, then do only what is needed.
- Deleting is as important as adding.
- A hash for each chunk saves the most.

You have finished Module 09. Module 10 improves each step of this pipeline.
