# Lab 02 – Building a Document Ingestion Application

## 1. Context

Before you can search documents, they must enter your system. This first step is called **ingestion**: finding files, checking them, and writing down where they came from.

> **Concept – the reception of a library.** New books do not go directly to the shelf. At the reception, somebody checks: Do we already have this book? Is it damaged? Then they write a card with title, author and date. Without this reception, the library soon has three copies of one book and none of another, and nobody knows why.

It sounds boring, and it decides about the quality of everything that follows: **bad documents in, bad answers out**.

## 2. Goal

- Compare "just read the files" with a recorded ingestion.
- Recognise duplicates by content and not by name.
- Sort out bad files without stopping the others.
- Clean the text before it is stored.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab02
cd C:\LearnPath\Module09\Lab02
dotnet new console -n DocumentIngestion -f net10.0
cd DocumentIngestion
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Inbox.cs`

```csharp
public static class Inbox
{
    public const string Folder = "inbox";

    // Creates the same test files for each run.
    public static void Create()
    {
        if (Directory.Exists(Folder)) Directory.Delete(Folder, recursive: true);
        Directory.CreateDirectory(Folder);
        File.WriteAllText($"{Folder}/returns.txt", "Returns: You can send products back within 14 days.");
        File.WriteAllText($"{Folder}/returns (copy).txt", "Returns: You can send products back within 14 days.");
        File.WriteAllText($"{Folder}/delivery.txt", "Delivery:   Parcels arrive\r\n\r\n\r\n in 3 working days.\t\r\nPage 1 of 1");
        File.WriteAllText($"{Folder}/empty.txt", "   ");
        File.WriteAllBytes($"{Folder}/photo.jpg", [0xFF, 0xD8, 0xFF, 0x00]);
        File.WriteAllText($"{Folder}/huge.txt", new string('x', 200_000));
    }
}
```

### Step 2 – Just read, or record

> **Concept – metadata.** *Data about the document*: its source, when it arrived, how long it is. You need it later to show the source of an answer, to update a document, and to delete it.

**Create:** `Record.cs`

```csharp
public sealed record Document(string Id, string Source, DateTime LoadedAt, string Text);

public static class Record
{
    public static Task RunAsync()
    {
        Inbox.Create();
        string onlyText = File.ReadAllText("inbox/returns.txt");
        Console.WriteLine($"WITHOUT a record: {onlyText}");
        Console.WriteLine("   Where is it from? How old is it? Which file must I update? -> unknown\n");

        Document document = new("returns", "inbox/returns.txt", new DateTime(2026, 5, 4), onlyText);
        Console.WriteLine($"WITH a record   : {document.Text}\n   id: {document.Id}, source: {document.Source}, loaded: {document.LoadedAt:yyyy-MM-dd}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Record.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
WITHOUT a record: Returns: You can send products back within 14 days.
   Where is it from? How old is it? Which file must I update? -> unknown

WITH a record   : Returns: You can send products back within 14 days.
   id: returns, source: inbox/returns.txt, loaded: 2026-05-04
```

### Step 3 – Find duplicates

> **Concept – fingerprint (hash).** A hash function turns any content into a short code. The same content always gives the same code. If one character changes, the code is completely different. So you can compare two files without looking at the names. A duplicate in the index would take a place in each search result and push out useful pages.

**Create:** `Duplicates.cs`

```csharp
using System.Security.Cryptography;

public static class Duplicates
{
    public static string Hash(string text) => Convert.ToHexString(SHA256.HashData(System.Text.Encoding.UTF8.GetBytes(text)))[..12];

    public static Task RunAsync()
    {
        Inbox.Create();
        Dictionary<string, string> seen = [];
        foreach (string file in new[] { "returns.txt", "returns (copy).txt", "delivery.txt" })
        {
            string hash = Hash(File.ReadAllText($"{Inbox.Folder}/{file}"));
            Console.WriteLine($"{file,-20} {hash} {(seen.TryGetValue(hash, out string? first) ? $"DUPLICATE of {first}" : "new")}");
            seen.TryAdd(hash, file);
        }
        Console.WriteLine($"\none character changed: {Hash("Returns: You can send products back within 14 days.")} -> {Hash("Returns: You can send products back within 14 days!")}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Duplicates.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
returns.txt          8A52C5BB55E5 new
returns (copy).txt   8A52C5BB55E5 DUPLICATE of returns.txt
delivery.txt         27442B0CE221 new

one character changed: 8A52C5BB55E5 -> 31424373B660
```

This finds **exact** duplicates. Two versions of a text with small differences have different hashes. For those, compare their embeddings.

### Step 4 – Bad files must not stop the others

> **Concept.** In a folder with 1,000 files, some are broken. If the program stops at file 17, 983 good files are missing. Handle **each file separately**, and write a report about the rejected ones.

**Create:** `BadFiles.cs`

```csharp
public static class BadFiles
{
    public static string? Problem(string path)
    {
        FileInfo file = new(path);
        if (!file.Exists) return "file does not exist";
        if (file.Extension.ToLowerInvariant() is not (".txt" or ".md")) return $"type {file.Extension} is not supported";
        if (file.Length > 100_000) return $"too large ({file.Length / 1000} KB)";
        return string.IsNullOrWhiteSpace(File.ReadAllText(path)) ? "no text" : null;
    }

    public static Task RunAsync()
    {
        Inbox.Create();
        int accepted = 0;
        List<string> report = [];
        foreach (string path in Directory.GetFiles(Inbox.Folder).Order())
        {
            try
            {
                if (Problem(path) is string problem) { report.Add($"{Path.GetFileName(path)}: {problem}"); continue; }
                accepted++;
            }
            catch (IOException ex) { report.Add($"{Path.GetFileName(path)}: {ex.Message}"); }       // for example: opened by another program
        }
        Console.WriteLine($"accepted: {accepted}\nrejected: {report.Count}\n   {string.Join("\n   ", report)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await BadFiles.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
accepted: 3
rejected: 3
   empty.txt: no text
   huge.txt: too large (200 KB)
   photo.jpg: type .jpg is not supported
```

Somebody must **read** this report. If `photo.jpg` contains the new price list, the assistant will otherwise not know it, and nobody will know why.

### Step 5 – Clean the text

> **Concept.** Documents contain noise: many spaces, empty lines, "Page 1 of 1". Noise becomes a part of the embedding and of the prompt. Remove it, but never change the content.

**Create:** `Clean.cs`

```csharp
using System.Text.RegularExpressions;

public static class Clean
{
    public static string Apply(string text)
    {
        text = Regex.Replace(text, @"^Page \d+ of \d+\s*$", "", RegexOptions.Multiline);
        return Regex.Replace(text, @"\s+", " ").Trim();
    }

    public static Task RunAsync()
    {
        Inbox.Create();
        string raw = File.ReadAllText("inbox/delivery.txt");
        Console.WriteLine($"before ({raw.Length}): {raw.Replace("\r", "\\r").Replace("\n", "\\n").Replace("\t", "\\t")}");
        Console.WriteLine($"after  ({Apply(raw).Length}): {Apply(raw)}");
        Console.WriteLine($"prices stay: {Apply("Price:   9.90  EUR")}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Clean.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
before (65): Delivery:   Parcels arrive\r\n\r\n\r\n in 3 working days.\t\r\nPage 1 of 1
after  (43): Delivery: Parcels arrive in 3 working days.
prices stay: Price: 9.90 EUR
```

> This simple version also removes paragraph breaks. If you cut documents at paragraphs (Lab 04), keep the empty lines and clean up only the spaces inside a line.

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

if (only is "all" or "1") await Record.RunAsync();
if (only is "all" or "2") await Duplicates.RunAsync();
if (only is "all" or "3") await BadFiles.RunAsync();
if (only is "all" or "4") await Clean.RunAsync();
```

## 6. Expected Output

No model is called, so your output should match exactly.

| Without this step | Result later |
|---|---|
| Metadata | Answers without a source |
| Duplicate check | The same page three times in the results |
| Rejection report | Missing knowledge that nobody notices |
| Cleaning | Weaker embeddings, more tokens |

## 7. Verification

1. Part 2: the copy is found although it has another name.
2. Part 3: three files are accepted and three rejected.
3. **Try it.** Combine all steps in one loop: check, clean, hash, record. How many documents are left? (2)
4. **Try it.** Change one character in the copy. Is it still a duplicate?
5. **Think.** Should you calculate the hash before or after cleaning? (After. Then two files that differ only in spaces are duplicates too.)

**Key takeaways**

- Record the source of each document from the beginning.
- Recognise duplicates by content.
- One bad file must never stop the others, and never disappear silently.

Next: [Lab 03 – Extracting Text from PDF, Word and Text Documents](03-Extracting-Text-From-PDF-Word-And-Text.md)
