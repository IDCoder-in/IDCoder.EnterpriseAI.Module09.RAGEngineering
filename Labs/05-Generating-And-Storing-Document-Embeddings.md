# Lab 05 – Generating and Storing Document Embeddings

## 1. Context

You have clean chunks. Now each chunk gets an embedding, and you **store** it. The result is called an **index**.

> **Concept – the index of a book.** The register at the end of a book is made once by the publisher. Every reader uses it for years. Nobody writes a new register before looking up one word. Your vector index works in the same way: make it once, use it often.

What belongs into one entry?

| Field | Why |
|---|---|
| Text | The model must read it later. You **cannot** turn a vector back into text |
| Vector | For the search |
| Source | To show where the answer comes from, and to update |
| Model name | To never mix two models |

This lab stores the index in a **JSON file**, so that you can open it and look at it. Module 08, Lab 05 does the same with PostgreSQL.

## 2. Goal

- Compare "embed each time" with "store once".
- Look inside a stored entry.
- Update a document without leaving old parts behind.
- Notice when the embedding model has changed.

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
mkdir C:\LearnPath\Module09\Lab05
cd C:\LearnPath\Module09\Lab05
dotnet new console -n EmbeddingStore -f net10.0
cd EmbeddingStore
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

**Create:** `VectorFile.cs`

```csharp
using System.Text.Json;
using Microsoft.Extensions.AI;

public sealed record Entry(string Source, int Part, string Text, string Model, float[] Vector);

public sealed class VectorFile(string path, string model)
{
    public List<Entry> Entries { get; private set; } = File.Exists(path) ? JsonSerializer.Deserialize<List<Entry>>(File.ReadAllText(path))! : [];

    // Replaces ALL parts of this source.
    public async Task PutAsync(string source, string[] chunks)
    {
        GeneratedEmbeddings<Embedding<float>> vectors = await Embed.Generator.GenerateAsync(chunks);     // one call for all chunks
        Entries.RemoveAll(e => e.Source == source);
        for (int i = 0; i < chunks.Length; i++) Entries.Add(new(source, i + 1, chunks[i], model, vectors[i].Vector.ToArray()));
        File.WriteAllText(path, JsonSerializer.Serialize(Entries));
    }

    public async Task<Entry> SearchAsync(string question)
    {
        if (Entries.FirstOrDefault(e => e.Model != model) is Entry other)
            throw new InvalidOperationException($"The index was made with '{other.Model}', but the program uses '{model}'. Create the index again.");
        float[] q = await Embed.TextAsync(question);
        return Entries.MaxBy(e => Embed.Cosine(q, e.Vector)) ?? throw new InvalidOperationException("The index is empty.");
    }
}
```

### Step 2 – Embed each time, or store once

> **Concept.** Creating an embedding needs a model. Reading a stored one needs only a file. So do the expensive part once, save the result, and load it when the program starts.

**Create:** `StoreOnce.cs`

```csharp
using System.Diagnostics;

public static class StoreOnce
{
    public static async Task RunAsync()
    {
        string[] chunks = Enumerable.Range(1, 60).Select(i => $"Rule {i}: products of group {i} can be sent back within {i} days.").ToArray();
        await Embed.TextAsync("warm up");
        File.Delete("speed.json");

        Stopwatch watch = Stopwatch.StartNew();
        VectorFile index = new("speed.json", "model-a");
        await index.PutAsync("rules.txt", chunks);
        Console.WriteLine($"create the index          : {watch.ElapsedMilliseconds,5} ms");

        watch.Restart();
        VectorFile loaded = new("speed.json", "model-a");                 // like a new start of the program
        Entry hit = await loaded.SearchAsync("How long can I return products of group 7?");
        Console.WriteLine($"load it and answer a question: {watch.ElapsedMilliseconds,2} ms");
        Console.WriteLine($"best entry: {hit.Text}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await StoreOnce.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
create the index          :  2899 ms
load it and answer a question: 81 ms
best entry: Rule 7: products of group 7 can be sent back within 7 days.
```

The first line is the work that you save with each start and each question. (Look at the best entry too: is it really group 7? Numbers are a weak point of embeddings.)

### Step 3 – Look inside

> **Concept.** A vector alone is useless: nobody can read it, and you cannot turn it back into text. Each entry therefore also stores the text, the source, the part number and the model.

**Create:** `LookInside.cs`

```csharp
public static class LookInside
{
    public static async Task RunAsync()
    {
        File.Delete("index.json");
        VectorFile index = new("index.json", "model-a");
        await index.PutAsync("returns.txt", ["You can send products back within 14 days.", "The product must be unused."]);
        await index.PutAsync("delivery.txt", ["Parcels arrive in 3 working days."]);

        foreach (Entry e in index.Entries)
            Console.WriteLine($"{e.Source,-13} part {e.Part}  {e.Model}  [{string.Join(", ", e.Vector.Take(2).Select(n => n.ToString("0.00")))}, ... {e.Vector.Length} numbers]  {e.Text}");
        Console.WriteLine($"file size: {new FileInfo("index.json").Length / 1024} KB for {index.Entries.Sum(e => e.Text.Length)} characters of text");

        Entry hit = await index.SearchAsync("When does my order come?");
        Console.WriteLine($"answer source: {hit.Source}, part {hit.Part}: {hit.Text}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await LookInside.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
returns.txt   part 1  model-a  [0.03, 0.03, ... 768 numbers]  You can send products back within 14 days.
returns.txt   part 2  model-a  [0.01, -0.00, ... 768 numbers]  The product must be unused.
delivery.txt  part 1  model-a  [-0.02, 0.04, ... 768 numbers]  Parcels arrive in 3 working days.
file size: 28 KB for 102 characters of text
answer source: delivery.txt, part 1: Parcels arrive in 3 working days.
```

Open `index.json` in an editor. The vectors need far more space than the text. In a database they are stored as compact numbers, but the vectors stay the larger part.

### Step 4 – Update a document

> **Concept.** The new version of a document can have **fewer** chunks than the old one. If you only overwrite part 1, the old part 2 stays, and your assistant quotes a rule that no longer exists. So delete all parts of the source, and add the new ones.

**Create:** `Update.cs`

```csharp
public static class Update
{
    public static async Task RunAsync()
    {
        string[] old = ["Returns are possible within 14 days.", "Return shipping costs 4.90."], @new = ["Returns are possible within 30 days and free of charge."];

        // WRONG: overwrite part by part
        Dictionary<string, string> wrong = [];
        foreach (string[] version in new[] { old, @new })
            for (int i = 0; i < version.Length; i++) wrong[$"returns.txt#{i + 1}"] = version[i];
        Console.WriteLine("overwrite part by part:\n   " + string.Join("\n   ", wrong.Values));

        // RIGHT: replace the whole source
        File.Delete("update.json");
        VectorFile index = new("update.json", "model-a");
        await index.PutAsync("returns.txt", old);
        await index.PutAsync("returns.txt", @new);
        Console.WriteLine("replace the source:\n   " + string.Join("\n   ", index.Entries.Select(e => e.Text)));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Update.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
overwrite part by part:
   Returns are possible within 30 days and free of charge.
   Return shipping costs 4.90.
replace the source:
   Returns are possible within 30 days and free of charge.
```

In the first list, the old fee of 4.90 is still there, next to "free of charge". In a database, do the delete and the insert in **one transaction**, so that no user searches in between.

### Step 5 – Another model

> **Concept.** Vectors of two models are places on two different maps. They cannot be compared, even if they have the same length. So write the model name into each entry, and check it before the search.

**Create:** `OtherModel.cs`

```csharp
public static class OtherModel
{
    public static async Task RunAsync()
    {
        File.Delete("model.json");
        await new VectorFile("model.json", "model-a").PutAsync("returns.txt", ["Returns are possible within 14 days."]);
        foreach (string model in new[] { "model-a", "model-b" })
        {
            try { Console.WriteLine($"{model}: {(await new VectorFile("model.json", model).SearchAsync("How long can I return it?")).Text}"); }
            catch (InvalidOperationException ex) { Console.WriteLine($"{model}: {ex.Message}"); }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await OtherModel.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
model-a: Returns are possible within 14 days.
model-b: The index was made with 'model-a', but the program uses 'model-b'. Create the index again.
```

Without the stored model name, the program would compare vectors from two different maps. There would be no error, only bad results.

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

if (only is "all" or "1") await StoreOnce.RunAsync();
if (only is "all" or "2") await LookInside.RunAsync();
if (only is "all" or "3") await Update.RunAsync();
if (only is "all" or "4") await OtherModel.RunAsync();
```

## 6. Expected Output

Times and the numbers in the vectors depend on your computer and model.

## 7. Verification

1. Part 1: loading and searching is much faster than creating.
2. Part 3: the old fee disappears only when the source is replaced.
3. Part 4: the second model is refused.
4. **Try it.** Run part 2, then delete one entry in `index.json` by hand and search again.
5. **Think.** You want to change the embedding model of a running system with 1 million chunks. How do you do it without a break? (Build a second index next to the old one, and switch when it is ready.)

**Key takeaways**

- Create once, store, and use often.
- Store the text, the source and the model name with each vector.
- Replace a document completely, never in parts.

Next: [Lab 06 – Implementing Vector-Based Document Retrieval](06-Implementing-Vector-Based-Document-Retrieval.md)
