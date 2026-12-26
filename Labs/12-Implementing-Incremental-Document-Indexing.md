# Lab 12 – Implementing Incremental Document Indexing

## 1. Context

Rebuilding every embedding after one file change is wasteful. **Incremental indexing** updates only new or changed documents and leaves the rest of the index in place.

This lab stores document hashes. A second run with the same files skips unchanged documents. A changed file is reindexed.

## 2. Goal

Create a .NET 10 console application named `IncrementalIndexer`.

When the application runs twice:

- The first run indexes `packing-note.txt`
- The second run skips the unchanged file
- After the file changes, the next run reindexes it

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab12
cd C:\LearnPath\Module09\Lab12
dotnet new console -n IncrementalIndexer -f net10.0
cd IncrementalIndexer
```

### Step 2 – Replace Program.cs

```csharp
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;

Directory.CreateDirectory("docs");
Directory.CreateDirectory("index");
string documentPath = Path.Combine("docs", "packing-note.txt");
string indexPath = Path.Combine("index", "hashes.json");

if (!File.Exists(documentPath))
{
    await File.WriteAllTextAsync(documentPath, "ORD-1001 Northwind Retail total 32.08");
}

Dictionary<string, string> hashes = File.Exists(indexPath)
    ? JsonSerializer.Deserialize<Dictionary<string, string>>(await File.ReadAllTextAsync(indexPath)) ?? []
    : [];

string hash = Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(await File.ReadAllTextAsync(documentPath))));
if (hashes.TryGetValue("packing-note.txt", out string? existing) && existing == hash)
{
    Console.WriteLine("Skipped unchanged packing-note.txt");
}
else
{
    hashes["packing-note.txt"] = hash;
    await File.WriteAllTextAsync(indexPath, JsonSerializer.Serialize(hashes));
    Console.WriteLine("Indexed packing-note.txt");
}
```

The first run creates the document and indexes it. Later runs compare hashes.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
dotnet run
```

Then change the document and run again:

```powershell
Set-Content .\docs\packing-note.txt "ORD-1001 Northwind Retail total 32.08 packed"
dotnet run
```

## 6. Expected Output

```text
Indexed packing-note.txt
Skipped unchanged packing-note.txt
Indexed packing-note.txt
```

## 7. Verification

1. Confirm the first run indexes the file.
2. Confirm the second run skips the unchanged file.
3. Confirm a changed file is indexed again.
4. Confirm `index\hashes.json` stores the latest hash.
