# Lab 04 – Implementing Document Chunking

## 1. Context

A long document is too large to embed as one vector. **Chunking** splits the text into smaller passages that retrieval can return.

This lab splits a Northwind Retail note into chunks of at most 40 characters and prints each chunk.

## 2. Goal

Create a .NET 10 console application named `DocumentChunker`.

When the application runs, it must print at least two chunks. One chunk must contain `ORD-1001`.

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
mkdir C:\LearnPath\Module09\Lab04
cd C:\LearnPath\Module09\Lab04
dotnet new console -n DocumentChunker -f net10.0
cd DocumentChunker
```

### Step 2 – Replace Program.cs

```csharp
string document = "ORD-1001 Northwind Retail total 32.08. SKU-TEA 12.50. SKU-MUG 7.08. Packed at WH-NORTH.";
List<string> chunks = Chunk(document, 40);

for (int i = 0; i < chunks.Count; i++)
{
    Console.WriteLine($"Chunk {i + 1}: {chunks[i]}");
}

static List<string> Chunk(string text, int size)
{
    List<string> chunks = [];
    for (int index = 0; index < text.Length; index += size)
    {
        chunks.Add(text.Substring(index, Math.Min(size, text.Length - index)).Trim());
    }

    return chunks;
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The exact split depends on the 40-character window. The output must include more than one chunk, and one chunk must contain `ORD-1001`.

## 7. Verification

1. Confirm at least two chunks are printed.
2. Confirm one chunk contains `ORD-1001`.
3. Change the chunk size to `200` and confirm a single chunk is printed.
4. Restore the chunk size to `40`.
