# Lab 03 – Extracting Text from PDF, Word and Text Documents

## 1. Context

A model needs **plain text**. But companies store their knowledge in PDF and Word files. Such a file contains much more than text: fonts, positions, images, all in a special format. Getting the text out is called **extraction**.

> **Concept – a gift box.** The text is the gift. A `.txt` file is a gift without wrapping. A `.docx` file is a box (a ZIP archive) with a labelled gift inside. A `.pdf` file is made for printing: it only says "draw this letter at this place". You need the right tool for each wrapping.

| Format | Knows headings and paragraphs? | Typical problem |
|---|---|---|
| `.txt` | No | Wrong character encoding |
| `.docx` | Yes | Tables, comments |
| `.pdf` | Mostly not | Order of the text, scanned pages |

## 2. Goal

- See what happens if you read a PDF or Word file as text.
- Extract text with the right library, and keep headings.
- Recognise a scanned PDF without any text.
- Keep the meaning of a table.
- Notice wrong characters.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab03
cd C:\LearnPath\Module09\Lab03
dotnet new console -n TextExtraction -f net10.0
cd TextExtraction
dotnet add package DocumentFormat.OpenXml --version 3.5.1
dotnet add package PdfPig --version 0.1.16
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Samples.cs`

```csharp
using DocumentFormat.OpenXml;
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Wordprocessing;
using UglyToad.PdfPig.Content;
using UglyToad.PdfPig.Core;
using UglyToad.PdfPig.Fonts.Standard14Fonts;
using UglyToad.PdfPig.Writer;
using PageSize = UglyToad.PdfPig.Content.PageSize;       // both libraries have a class with this name

// Creates the sample files, so that you need no Word and no PDF program.
public static class Samples
{
    public static void Create()
    {
        Directory.CreateDirectory("files");

        using (WordprocessingDocument word = WordprocessingDocument.Create("files/warranty.docx", WordprocessingDocumentType.Document))
        {
            Paragraph Text(string t, string? style = null) => new(new ParagraphProperties(style is null ? null! : new ParagraphStyleId { Val = style }), new Run(new Text(t)));
            TableRow Row(params string[] cells) => new(cells.Select(c => new TableCell(Text(c))));
            MainDocumentPart main = word.AddMainDocumentPart();
            main.Document = new Document(new Body(
                Text("Warranty", "Heading1"), Text("Keep the invoice."),
                new Table(Row("Product", "Years"), Row("Kettle", "2"), Row("Mug", "0"))));
        }

        PdfDocumentBuilder pdf = new();
        PdfDocumentBuilder.AddedFont font = pdf.AddStandard14Font(Standard14Font.Helvetica);
        PdfPageBuilder page = pdf.AddPage(PageSize.A4);
        page.AddText("Delivery", 20, new PdfPoint(50, 780), font);
        page.AddText("Parcels arrive in 3 working days.", 11, new PdfPoint(50, 750), font);
        File.WriteAllBytes("files/delivery.pdf", pdf.Build());

        PdfDocumentBuilder scan = new();                       // a page without text plays the role of a scan
        scan.AddPage(PageSize.A4);
        File.WriteAllBytes("files/scan.pdf", scan.Build());
    }
}
```

### Step 2 – The naive way

> **Concept.** `File.ReadAllText` can read each file, but it does not understand each format. For a PDF or Word file, it returns the packaging and not the content.

**Create:** `Naive.cs`

```csharp
public static class Naive
{
    public static Task RunAsync()
    {
        Samples.Create();
        foreach (string file in new[] { "files/warranty.docx", "files/delivery.pdf" })
        {
            string text = File.ReadAllText(file);
            string start = new(text.Take(60).Select(c => c is >= ' ' and <= '~' ? c : '.').ToArray());
            Console.WriteLine($"{file}\n   starts with: {start}\n   contains the word 'Parcels' or 'invoice': {text.Contains("Parcels") || text.Contains("invoice")}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Naive.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
files/warranty.docx
   starts with: PK.........z.]h5fD............word/document.xml..Ok.0....}q.
   contains the word 'Parcels' or 'invoice': False
files/delivery.pdf
   starts with: %PDF-1.7.%.....1 0 obj.<</Type /Font /Subtype /Type1 /BaseFo
   contains the word 'Parcels' or 'invoice': False
```

There is **no error**. `ReadAllText` returns something, and you would create embeddings of nonsense. `PK` at the beginning shows that a Word file is really a ZIP archive.

### Step 3 – The right tool for each format

> **Concept.** Choose the extractor by file type, and return the same simple result for all. The rest of your pipeline does not need to know what the file was.

**Create:** `Extractor.cs`

```csharp
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Wordprocessing;
using UglyToad.PdfPig;
using UglyToad.PdfPig.DocumentLayoutAnalysis.TextExtractor;

public static class Extractor
{
    public static string Read(string path) => Path.GetExtension(path).ToLowerInvariant() switch
    {
        ".txt" or ".md" => File.ReadAllText(path),
        ".docx" => ReadWord(path),
        ".pdf" => ReadPdf(path),
        string other => throw new NotSupportedException($"No extractor for {other}")
    };

    private static string ReadWord(string path)
    {
        using WordprocessingDocument word = WordprocessingDocument.Open(path, isEditable: false);
        IEnumerable<Paragraph> paragraphs = word.MainDocumentPart!.Document!.Body!.Descendants<Paragraph>();
        return string.Join("\n", paragraphs.Select(p =>
            p.ParagraphProperties?.ParagraphStyleId?.Val?.Value?.StartsWith("Heading") == true ? $"# {p.InnerText}" : p.InnerText));   // keep headings
    }

    private static string ReadPdf(string path)
    {
        using PdfDocument pdf = PdfDocument.Open(path);
        return string.Join("\n", pdf.GetPages().Select(p => ContentOrderTextExtractor.GetText(p))).Trim();
    }

    public static Task RunAsync()
    {
        Samples.Create();
        foreach (string file in new[] { "files/warranty.docx", "files/delivery.pdf" })
            Console.WriteLine($"--- {file}\n{Read(file)}\n");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Extractor.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
--- files/warranty.docx
# Warranty
Keep the invoice.
Product
Years
Kettle
2
Mug
0

--- files/delivery.pdf
Delivery
Parcels arrive in 3 working days.
```

Word knows what a heading is, so we can mark it with `#`. That helps in Lab 04. A PDF knows only letters and positions. With two columns or footnotes, the order of the text can be wrong, so always look at some results yourself.

### Step 4 – Tables lose their meaning

> **Concept.** In the output above, the table became a list: *Product, Years, Kettle, 2, Mug, 0*. Which number belongs to which product? A person can guess, and a model may guess wrongly. Turn each row into a **sentence**.

**Create:** `Tables.cs`

```csharp
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Wordprocessing;

public static class Tables
{
    public static Task RunAsync()
    {
        Samples.Create();
        using WordprocessingDocument word = WordprocessingDocument.Open("files/warranty.docx", isEditable: false);
        string[][] rows = word.MainDocumentPart!.Document!.Body!.Descendants<TableRow>()
            .Select(r => r.Elements<TableCell>().Select(c => c.InnerText).ToArray()).ToArray();

        Console.WriteLine("simple text : " + string.Join(" ", rows.SelectMany(r => r)));
        foreach (string[] row in rows.Skip(1))                  // the first row contains the column names
            Console.WriteLine("as sentence : " + string.Join(", ", rows[0].Zip(row, (name, value) => $"{name}: {value}")));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Tables.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
simple text : Product Years Kettle 2 Mug 0
as sentence : Product: Kettle, Years: 2
as sentence : Product: Mug, Years: 0
```

Each line is now complete by itself, even if it is cut out of the document later.

### Step 5 – Check the result

> **Concept.** A **scanned** PDF is only a photo of a page. The extractor returns an empty text and no error. Such pages need **OCR** (text recognition) or a vision model. Broken characters (`�`) show a wrong **encoding**: the file was not saved as UTF-8.

**Create:** `CheckResult.cs`

```csharp
using System.Text;

public static class CheckResult
{
    private static string Judge(string text)
    {
        if (string.IsNullOrWhiteSpace(text)) return "NO TEXT: probably a scan, use OCR";
        if (text.Contains('\uFFFD')) return "BROKEN CHARACTERS: wrong encoding";
        return $"OK, {text.Split((char[]?)null, StringSplitOptions.RemoveEmptyEntries).Length} words";
    }

    public static Task RunAsync()
    {
        Samples.Create();
        File.WriteAllBytes("files/old.txt", Encoding.Latin1.GetBytes("Tea from Côte d'Ivoire"));       // an old encoding

        Console.WriteLine($"delivery.pdf: {Judge(Extractor.Read("files/delivery.pdf"))}");
        Console.WriteLine($"scan.pdf    : {Judge(Extractor.Read("files/scan.pdf"))}");
        Console.WriteLine($"old.txt     : {Judge(Extractor.Read("files/old.txt"))}");
        Console.WriteLine($"old.txt read as Latin-1: {File.ReadAllText("files/old.txt", Encoding.Latin1)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await CheckResult.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
delivery.pdf: OK, 7 words
scan.pdf    : NO TEXT: probably a scan, use OCR
old.txt     : BROKEN CHARACTERS: wrong encoding
old.txt read as Latin-1: Tea from Côte d'Ivoire
```

Without this check, the scan would enter your system as an empty document, and users would hear "I do not know" about a page that exists.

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

if (only is "all" or "1") await Naive.RunAsync();
if (only is "all" or "2") await Extractor.RunAsync();
if (only is "all" or "3") await Tables.RunAsync();
if (only is "all" or "4") await CheckResult.RunAsync();
```

## 6. Expected Output

No model is called, so your output should match (except for unreadable characters in part 1).

| Problem | Solution |
|---|---|
| PDF or Word read as text | A library for this format |
| Heading lost | Mark it, for example with `#` |
| Table | One sentence for each row |
| Empty result | Report it, use OCR |

## 7. Verification

1. Part 1: both files contain "no" known word.
2. Part 2: the heading starts with `#`.
3. Part 4: two of three files are reported.
4. **Try it.** Copy one of your own PDF files into `files` and extract it. Is the order of the text correct?
5. **Think.** Your PDF has a header "Confidential – Northwind" on each of 200 pages. What does it do to your search? (It is in every chunk and makes all of them a little more similar. Remove it.)

**Key takeaways**

- Each format needs its own extractor, and all return simple text.
- Keep structure: headings and table rows carry meaning.
- An empty or broken result is a finding, so report it.

Next: [Lab 04 – Implementing Document Chunking](04-Implementing-Document-Chunking.md)
