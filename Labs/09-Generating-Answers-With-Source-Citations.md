# Lab 09 – Generating Answers with Source Citations

## 1. Context

"Returns are possible within 14 days." Is that true? Without a source, the user can only believe it. With `[1] returns.txt`, they can **check** it.

> **Concept – footnotes.** A good article has footnotes. They do not make the text true, but everybody can look it up. A citation in RAG has the same job. And just like a footnote, it can be **wrong**: a model can invent a source or name the wrong one. So the program must check each citation.

## 2. Goal

- Compare an answer without and with citations.
- Receive citations as data, not as text.
- Check that the cited source exists, and that the quote is really in it.
- Handle an answer without a source.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab09
cd C:\LearnPath\Module09\Lab09
dotnet new console -n SourceCitations -f net10.0
cd SourceCitations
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

**Create:** `Sources.cs`

```csharp
public static class Sources
{
    public static readonly Dictionary<int, (string File, string Text)> All = new()
    {
        [1] = ("returns.txt", "You can send products back within 14 days."),
        [2] = ("delivery.txt", "Express delivery takes 1 day and costs 9.90."),
        [3] = ("warranty.txt", "Kettles have a guarantee of 2 years.")
    };
    public static string AsText => string.Join("\n", All.Select(s => $"[{s.Key}] {s.Value.Text}"));
}
```

### Step 2 – Without and with a source

> **Concept.** Give each source a number, and ask the model to write the number behind its answer. Your program knows which file belongs to the number.

**Create:** `WithSource.cs`

```csharp
using System.Text.RegularExpressions;

public static class WithSource
{
    public static async Task RunAsync()
    {
        foreach (string question in new[] { "How long can I return a product?", "What does express delivery cost?" })
        {
            string without = await Ai.AskAsync($"{Sources.AsText}\n\nQuestion: {question}\nAnswer in one short sentence. Do not mention the sources.", maxTokens: 60);
            string with = await Ai.AskAsync($"{Sources.AsText}\n\nQuestion: {question}\nReply in this form: one short sentence, then the number of the source in brackets.\nExample: Tea stays fresh for 18 months. [4]", maxTokens: 60);
            string readable = Regex.Replace(with, @"\[(\d+)\]", m => Sources.All.TryGetValue(int.Parse(m.Groups[1].Value), out var s) ? $"[{s.File}]" : "[unknown source]");
            Console.WriteLine($"Q: {question}\n   without : {without}\n   with    : {with}\n   for user: {readable}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WithSource.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Q: How long can I return a product?
   without : You can return a product within 14 days.
   with    : You can return a product within 14 days. [1]
   for user: You can return a product within 14 days. [returns.txt]
Q: What does express delivery cost?
   without : Express delivery costs 9.90.
   with    : Express delivery takes 1 day and costs 9.90. [2]
   for user: Express delivery takes 1 day and costs 9.90. [delivery.txt]
```

The model gets only short **numbers**. C# replaces them with the file name. So the model cannot misspell a name or invent a link.

### Step 3 – Citations as data

> **Concept.** Searching for `[1]` in a text is fragile. Ask for a **typed response** (Module 06) with three fields: the exact **quote**, the source number, and the answer. Then C# can check everything.
>
> The **order** matters. A model writes from top to bottom. If it must copy the quote first, it writes the answer *after* it has found the fact.

**Create:** `TypedAnswer.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public sealed record CitedAnswer(
    [property: Description("The sentence from the sources that answers the question, copied word for word, without the number. Write none if no sentence answers it")] string Quote,
    [property: Description("Number of the source of this sentence. Write 0 if the quote is none")] int Source,
    [property: Description("The answer to the question in one short sentence")] string Answer);

public static class TypedAnswer
{
    public static async Task<CitedAnswer?> AskAsync(string question)
    {
        ChatResponse<CitedAnswer> r = await Ai.Chat.GetResponseAsync<CitedAnswer>(
            $"Sources:\n{Sources.AsText}\n\nQuestion: {question}", Ai.Options(maxTokens: 150));
        return r.TryGetResult(out CitedAnswer? result) ? result : null;
    }

    public static async Task RunAsync()
    {
        foreach (string question in new[] { "How long can I return a product?", "How long is the guarantee for a kettle?" })
        {
            CitedAnswer? a = await AskAsync(question);
            Console.WriteLine($"Q: {question}\n   answer: {a?.Answer}\n   source: {a?.Source}\n   quote : {a?.Quote}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await TypedAnswer.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Q: How long can I return a product?
   answer: 14 days
   source: 1
   quote : You can send products back within 14 days.
Q: How long is the guarantee for a kettle?
   answer: 2 years
   source: 3
   quote : Kettles have a guarantee of 2 years.
```

### Step 4 – Check each citation

> **Concept.** Three simple checks need no AI:
>
> 1. Does the source **exist**?
> 2. Is the quote **really** in this source?
> 3. Are the **numbers** in the answer also in the quote?

We test the checks with prepared answers, so that you see each case.

**Create:** `CheckCitation.cs`

```csharp
using System.Text.RegularExpressions;

public static class CheckCitation
{
    private static string Simple(string s) => Regex.Replace(s.ToLowerInvariant(), @"[^a-z0-9.]+", " ").Trim(' ', '.');

    public static string Check(CitedAnswer a)
    {
        if (a.Source == 0) return "NO SOURCE";
        if (!Sources.All.TryGetValue(a.Source, out var source)) return $"REJECTED: source {a.Source} does not exist";
        if (Simple(a.Quote).Length == 0 || !Simple(source.Text).Contains(Simple(a.Quote))) return $"REJECTED: the quote is not in {source.File}";
        string[] numbers = Regex.Matches(a.Answer, @"\d+(\.\d+)?").Select(m => m.Value).ToArray();
        string? wrong = numbers.FirstOrDefault(n => !Regex.IsMatch(a.Quote, $@"(?<![\d.]){Regex.Escape(n)}(?![\d])"));
        return wrong is null ? $"OK, see {source.File}" : $"REJECTED: the number {wrong} is not in the quote";
    }

    public static Task RunAsync()
    {
        foreach (CitedAnswer a in new CitedAnswer[]
        {
            new("You can send products back within 14 days.", 1, "You have 14 days."),
            new("You can send products back within 14 days.", 7, "You have 14 days."),
            new("Returns are free of charge.", 1, "Returns are free."),
            new("You can send products back within 14 days.", 1, "You have 30 days.")
        })
            Console.WriteLine($"{a.Answer,-18} [{a.Source}] '{a.Quote}'\n   -> {Check(a)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await CheckCitation.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
You have 14 days.  [1] 'You can send products back within 14 days.'
   -> OK, see returns.txt
You have 14 days.  [7] 'You can send products back within 14 days.'
   -> REJECTED: source 7 does not exist
Returns are free.  [1] 'Returns are free of charge.'
   -> REJECTED: the quote is not in returns.txt
You have 30 days.  [1] 'You can send products back within 14 days.'
   -> REJECTED: the number 30 is not in the quote
```

### Step 5 – Everything together, also without a source

> **Concept.** Now connect the steps: ask for data, check it in C#, and show the answer only if the check is OK. The case "there is no source" is a normal result and not an error.

**Create:** `Together.cs`

```csharp
public static class Together
{
    public static async Task RunAsync()
    {
        foreach (string question in new[] { "What does express delivery cost?", "Do you have a shop in Paris?" })
        {
            CitedAnswer? a = await TypedAnswer.AskAsync(question);
            string check = a is null ? "NO ANSWER" : CheckCitation.Check(a);
            Console.WriteLine($"Q: {question}\n   check: {check}\n   shown: {(check.StartsWith("OK") ? $"{a!.Answer} ({Sources.All[a.Source].File})" : "I found no reliable source for this question.")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Together.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Q: What does express delivery cost?
   check: OK, see delivery.txt
   shown: 9.90 (delivery.txt)
Q: Do you have a shop in Paris?
   check: NO SOURCE
   shown: I found no reliable source for this question.
```

The user sees an answer only if it passed all checks. Everything else becomes an honest message.

> **What the checks cannot do.** They prove that the quote exists. They do not prove that the answer *understood* it correctly. Module 10, Lab 11 goes further.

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

if (only is "all" or "1") await WithSource.RunAsync();
if (only is "all" or "2") await TypedAnswer.RunAsync();
if (only is "all" or "3") await CheckCitation.RunAsync();
if (only is "all" or "4") await Together.RunAsync();
```

## 6. Expected Output

Part 3 is exact. The wording of the other parts depends on the model.

| Check | Finds |
|---|---|
| Source exists | Invented sources |
| Quote is in the source | Invented quotes, wrong source |
| Numbers are in the quote | Changed facts |

## 7. Verification

1. Part 1: the last line shows a file name and no number.
2. Part 3: three of four answers are rejected, each for another reason.
3. Part 4: the question about Paris gets no invented answer.
4. **Try it.** Add a fifth prepared answer with a correct quote but the wrong source number.
5. **Think.** Why does the program and not the model write the file name? (Then it can never be invented.)

**Key takeaways**

- A citation lets people check the answer.
- Models can cite wrongly, so check with code.
- Give the model numbers, and add names and links yourself.

Next: [Lab 10 – Implementing Document-Level Authorization](10-Implementing-Document-Level-Authorization.md)
