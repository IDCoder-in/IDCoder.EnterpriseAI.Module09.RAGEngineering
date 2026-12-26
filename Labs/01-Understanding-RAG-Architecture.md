# Lab 01 – Understanding RAG Architecture

## 1. Context

A chat model does not automatically know Northwind Retail documents. **Retrieval-Augmented Generation (RAG)** retrieves relevant passages first, then asks the model to answer from those passages.

The pipeline is:

1. Ingest documents.
2. Extract text.
3. Chunk the text.
4. Embed and store the chunks.
5. Retrieve the nearest chunks for a question.
6. Generate an answer from the retrieved context.

This lab prints that pipeline and a sample retrieved chunk for `ORD-1001`. It does not call a model.

## 2. Goal

Create a .NET 10 console application named `RagArchitecture`.

When the application runs, it must print the six RAG stages and the retrieved chunk for `ORD-1001`.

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
mkdir C:\LearnPath\Module09\Lab01
cd C:\LearnPath\Module09\Lab01
dotnet new console -n RagArchitecture -f net10.0
cd RagArchitecture
```

### Step 2 – Replace Program.cs

```csharp
string[] stages =
[
    "1 Ingest",
    "2 Extract",
    "3 Chunk",
    "4 Embed",
    "5 Retrieve",
    "6 Generate"
];

foreach (string stage in stages)
{
    Console.WriteLine(stage);
}

var chunks = new[]
{
    new { Id = "DOC-1", Text = "ORD-1001 Northwind Retail total 32.08" },
    new { Id = "DOC-2", Text = "SKU-MUG ceramic mug 7.08" }
};

var retrieved = chunks.First(chunk => chunk.Text.Contains("ORD-1001", StringComparison.OrdinalIgnoreCase));
Console.WriteLine($"Retrieved: {retrieved.Id} {retrieved.Text}");
```

The retrieve step uses a simple text match here. Later labs replace that match with embeddings.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
1 Ingest
2 Extract
3 Chunk
4 Embed
5 Retrieve
6 Generate
Retrieved: DOC-1 ORD-1001 Northwind Retail total 32.08
```

## 7. Verification

1. Confirm all six stages print in order.
2. Confirm the retrieved chunk contains `ORD-1001` and `32.08`.
3. Change the question match to `SKU-MUG` and confirm `DOC-2` is retrieved.
4. Restore the original match.
