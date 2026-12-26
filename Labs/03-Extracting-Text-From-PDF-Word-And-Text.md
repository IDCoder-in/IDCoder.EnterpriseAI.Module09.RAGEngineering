# Lab 03 – Extracting Text from PDF, Word and Text Documents

## 1. Context

Ingested files are not always plain text. A RAG pipeline must extract text from:

- `.txt` with `File.ReadAllText`
- `.docx` with DocumentFormat.OpenXml
- `.pdf` with PdfPig

This lab creates one file of each type for `ORD-1001` and prints the extracted text.

## 2. Goal

Create a .NET 10 console application named `DocumentExtractor`.

When the application runs, it must print extracted text from the text, Word, and PDF files. Each extract must contain `ORD-1001`.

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
mkdir C:\LearnPath\Module09\Lab03
cd C:\LearnPath\Module09\Lab03
dotnet new console -n DocumentExtractor -f net10.0
cd DocumentExtractor
dotnet add package PdfPig --version 0.1.16
dotnet add package DocumentFormat.OpenXml --version 3.5.1
```

### Step 2 – Replace Program.cs

```csharp
using DocumentFormat.OpenXml;
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Wordprocessing;
using UglyToad.PdfPig;
using UglyToad.PdfPig.Content;
using UglyToad.PdfPig.Core;
using UglyToad.PdfPig.Fonts.Standard14Fonts;
using UglyToad.PdfPig.Writer;

Directory.CreateDirectory("docs");
string textPath = Path.Combine("docs", "order.txt");
string wordPath = Path.Combine("docs", "order.docx");
string pdfPath = Path.Combine("docs", "order.pdf");
const string sentence = "ORD-1001 Northwind Retail total 32.08";

await File.WriteAllTextAsync(textPath, sentence);
CreateWord(wordPath, sentence);
CreatePdf(pdfPath, sentence);

Console.WriteLine($"TXT: {await File.ReadAllTextAsync(textPath)}");
Console.WriteLine($"DOCX: {ReadWord(wordPath)}");
Console.WriteLine($"PDF: {ReadPdf(pdfPath)}");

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

```text
TXT: ORD-1001 Northwind Retail total 32.08
DOCX: ORD-1001 Northwind Retail total 32.08
PDF: ORD-1001 Northwind Retail total 32.08
```

PDF extract spacing can vary. Each line must contain `ORD-1001`.

## 7. Verification

1. Confirm all three extracts contain `ORD-1001`.
2. Confirm `docs\order.txt`, `docs\order.docx`, and `docs\order.pdf` exist.
3. Delete the `docs` folder and rerun. The application must recreate the files.
4. Confirm the PDF extract also contains `32.08`.
