# Lab 04 – Implementing Document Chunking

## 1. Context

A warehouse SOP and packing note are too long to embed as one vector. **Chunking** splits extracted text into overlapping passages so retrieval can return the paragraph that actually mentions `ORD-1001`.

This lab loads three extracted documents, splits them into chunks of at most 180 characters with 40 characters of overlap, and stores every chunk in SQL Server with the source file and role.

## 2. Goal

Create a .NET 10 console application named `DocumentChunker`.

When the application runs, it must print at least four chunks. One chunk must contain `ORD-1001`. SQL Server must store the chunk rows.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab04
cd C:\LearnPath\Module09\Lab04
dotnet new console -n DocumentChunker -f net10.0
cd DocumentChunker
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using Microsoft.Data.SqlClient;

const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
const string database = "NorthwindKnowledge04";
string connectionString = $"Server=localhost,1433;Database={database};User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

var documents = new[]
{
    new SourceDocument("DOC-PACK", "Warehouse",
        "Packing note for ORD-1001. Northwind Retail ordered SKU-TEA at 12.50 and SKU-MUG at 7.08. The order total is 32.08. WH-NORTH packed the order at 09:14 and staged it on lane B. The packing desk must keep the tea cold-pack sleeve with the mug carton."),
    new SourceDocument("DOC-SOP", "Warehouse",
        "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright. Record every packed order on the desk log. If the order total is missing, stop the lane and call the supervisor before the courier pickup."),
    new SourceDocument("DOC-INV", "Finance",
        "Finance invoice for ORD-1001. Northwind Retail total 32.08. Margin 4.20. Payment terms Net 15. Warehouse staff must not see margin or payment terms.")
};

await EnsureDatabaseAsync();
int chunkCount = 0;
foreach (SourceDocument document in documents)
{
    int index = 0;
    foreach (string chunk in Chunk(document.Text, 180, 40))
    {
        chunkCount++;
        await SaveChunkAsync(document, index, chunk);
        Console.WriteLine($"{document.Id}-{index}: {chunk}");
        index++;
    }
}

Console.WriteLine($"Chunks: {chunkCount}");

static IEnumerable<string> Chunk(string text, int size, int overlap)
{
    int start = 0;
    while (start < text.Length)
    {
        int length = Math.Min(size, text.Length - start);
        yield return text.Substring(start, length).Trim();
        if (start + length >= text.Length)
        {
            yield break;
        }

        start += size - overlap;
    }
}

async Task EnsureDatabaseAsync()
{
    await using SqlConnection masterConnection = new(master);
    await masterConnection.OpenAsync();
    await using (SqlCommand createDb = new($"IF DB_ID('{database}') IS NULL CREATE DATABASE [{database}];", masterConnection))
    {
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection connection = new(connectionString);
    await connection.OpenAsync();
    await using SqlCommand createTable = new("""
        IF OBJECT_ID('dbo.DocumentChunks') IS NULL
        CREATE TABLE dbo.DocumentChunks (
            ChunkId nvarchar(40) NOT NULL PRIMARY KEY,
            DocumentId nvarchar(40) NOT NULL,
            RoleName nvarchar(40) NOT NULL,
            ChunkText nvarchar(max) NOT NULL
        );
        DELETE FROM dbo.DocumentChunks;
        """, connection);
    await createTable.ExecuteNonQueryAsync();
}

async Task SaveChunkAsync(SourceDocument document, int index, string chunk)
{
    await using SqlConnection connection = new(connectionString);
    await connection.OpenAsync();
    await using SqlCommand command = new("""
        INSERT INTO dbo.DocumentChunks (ChunkId, DocumentId, RoleName, ChunkText)
        VALUES (@chunkId, @documentId, @roleName, @chunkText);
        """, connection);
    command.Parameters.AddWithValue("@chunkId", $"{document.Id}-{index}");
    command.Parameters.AddWithValue("@documentId", document.Id);
    command.Parameters.AddWithValue("@roleName", document.Role);
    command.Parameters.AddWithValue("@chunkText", chunk);
    await command.ExecuteNonQueryAsync();
}

sealed record SourceDocument(string Id, string Role, string Text);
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

The exact chunk text depends on the overlap. The output must include a chunk that contains `ORD-1001` and a final line similar to:

```text
Chunks: 6
```

The chunk count must be at least 4.

## 7. Verification

1. Confirm at least four chunks print.
2. Confirm one chunk contains `ORD-1001` and `32.08`.
3. Confirm SQL Server table `DocumentChunks` contains the same number of rows as the printed chunk count.
4. Confirm finance chunks keep role `Finance`.
