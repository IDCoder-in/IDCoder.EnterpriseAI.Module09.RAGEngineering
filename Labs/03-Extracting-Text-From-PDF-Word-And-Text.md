# Lab 03 – Extracting Text from PDF, Word and Text Documents

## 1. Context

The warehouse inbox receives mixed file types for the same order:

- A `.txt` packing note from the desk scanner
- A `.docx` SOP from operations
- A `.pdf` invoice from finance

A RAG pipeline must extract plain text from each file before chunking. This lab creates those three `ORD-1001` documents, extracts the text, and stores the extracts in SQL Server.

## 2. Goal

Create a .NET 10 console application named `DocumentExtractor`.

When the application runs, it must print extracted text from the text, Word, and PDF files. Each extract must contain `ORD-1001`. SQL Server must store three extract rows.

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
mkdir C:\LearnPath\Module09\Lab03
cd C:\LearnPath\Module09\Lab03
dotnet new console -n DocumentExtractor -f net10.0
cd DocumentExtractor
dotnet add package PdfPig --version 0.1.16
dotnet add package DocumentFormat.OpenXml --version 3.5.1
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using DocumentFormat.OpenXml;
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Wordprocessing;
using Microsoft.Data.SqlClient;
using UglyToad.PdfPig;
using UglyToad.PdfPig.Content;
using UglyToad.PdfPig.Core;
using UglyToad.PdfPig.Fonts.Standard14Fonts;
using UglyToad.PdfPig.Writer;

const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
const string database = "NorthwindKnowledge03";
string connectionString = $"Server=localhost,1433;Database={database};User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

Directory.CreateDirectory("docs");
string textPath = Path.Combine("docs", "packing-note-ORD-1001.txt");
string wordPath = Path.Combine("docs", "sop-cold-pack.docx");
string pdfPath = Path.Combine("docs", "invoice-ORD-1001.pdf");

await File.WriteAllTextAsync(textPath, "Packing note. Order ORD-1001 for Northwind Retail. Total 32.08. Packed at WH-NORTH.");
CreateWord(wordPath, "Warehouse SOP. Cold-pack SKU-TEA for ORD-1001. Keep SKU-MUG upright.");
CreatePdf(pdfPath, "Finance invoice. ORD-1001 Northwind Retail total 32.08.");

await EnsureDatabaseAsync();
await SaveExtractAsync("packing-note-ORD-1001.txt", "Warehouse", await File.ReadAllTextAsync(textPath));
await SaveExtractAsync("sop-cold-pack.docx", "Warehouse", ReadWord(wordPath));
await SaveExtractAsync("invoice-ORD-1001.pdf", "Finance", ReadPdf(pdfPath));
await PrintExtractsAsync();

static void CreateWord(string path, string text)
{
    using WordprocessingDocument document = WordprocessingDocument.Create(path, WordprocessingDocumentType.Document);
    MainDocumentPart main = document.AddMainDocumentPart();
    main.Document = new Document(new Body(new Paragraph(new Run(new Text(text)))));
    main.Document.Save();
}

static string ReadWord(string path)
{
    using WordprocessingDocument document = WordprocessingDocument.Open(path, false);
    return document.MainDocumentPart?.Document?.Body?.InnerText ?? string.Empty;
}

static void CreatePdf(string path, string text)
{
    PdfDocumentBuilder builder = new();
    PdfDocumentBuilder.AddedFont font = builder.AddStandard14Font(Standard14Font.Helvetica);
    PdfPageBuilder page = builder.AddPage(UglyToad.PdfPig.Content.PageSize.A4);
    page.AddText(text, 12, new PdfPoint(40, 750), font);
    File.WriteAllBytes(path, builder.Build());
}

static string ReadPdf(string path)
{
    using PdfDocument document = PdfDocument.Open(path);
    return string.Join(" ", document.GetPages().Select(page => page.Text));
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
        IF OBJECT_ID('dbo.DocumentExtracts') IS NULL
        CREATE TABLE dbo.DocumentExtracts (
            ExtractId int IDENTITY PRIMARY KEY,
            FileName nvarchar(260) NOT NULL,
            RoleName nvarchar(40) NOT NULL,
            ExtractedText nvarchar(max) NOT NULL
        );
        DELETE FROM dbo.DocumentExtracts;
        """, connection);
    await createTable.ExecuteNonQueryAsync();
}

async Task SaveExtractAsync(string fileName, string roleName, string text)
{
    await using SqlConnection connection = new(connectionString);
    await connection.OpenAsync();
    await using SqlCommand command = new("""
        INSERT INTO dbo.DocumentExtracts (FileName, RoleName, ExtractedText)
        VALUES (@fileName, @roleName, @text);
        """, connection);
    command.Parameters.AddWithValue("@fileName", fileName);
    command.Parameters.AddWithValue("@roleName", roleName);
    command.Parameters.AddWithValue("@text", text);
    await command.ExecuteNonQueryAsync();
}

async Task PrintExtractsAsync()
{
    await using SqlConnection connection = new(connectionString);
    await connection.OpenAsync();
    await using SqlCommand command = new("SELECT FileName, ExtractedText FROM dbo.DocumentExtracts ORDER BY ExtractId;", connection);
    await using SqlDataReader reader = await command.ExecuteReaderAsync();
    while (await reader.ReadAsync())
    {
        Console.WriteLine($"{reader.GetString(0)}: {reader.GetString(1)}");
    }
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

Each printed line must contain `ORD-1001`. PDF spacing can vary.

```text
packing-note-ORD-1001.txt: Packing note. Order ORD-1001 for Northwind Retail. Total 32.08. Packed at WH-NORTH.
sop-cold-pack.docx: Warehouse SOP. Cold-pack SKU-TEA for ORD-1001. Keep SKU-MUG upright.
invoice-ORD-1001.pdf: Finance invoice. ORD-1001 Northwind Retail total 32.08.
```

## 7. Verification

1. Confirm all three extracts contain `ORD-1001`.
2. Confirm the packing note extract contains `32.08`.
3. Confirm SQL Server table `DocumentExtracts` contains three rows.
4. Confirm the PDF extract also contains `32.08`.
