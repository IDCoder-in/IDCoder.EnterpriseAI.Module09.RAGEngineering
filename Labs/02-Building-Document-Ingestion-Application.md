# Lab 02 – Building a Document Ingestion Application

## 1. Context

RAG starts when documents enter the system. **Ingestion** copies source files into a known folder and records the file name, size, and ingest time.

This lab ingests a Northwind Retail packing note for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `DocumentIngestion`.

When the application runs, it must write `ingested\packing-note.txt` and print the ingested file name.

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
mkdir C:\LearnPath\Module09\Lab02
cd C:\LearnPath\Module09\Lab02
dotnet new console -n DocumentIngestion -f net10.0
cd DocumentIngestion
```

### Step 2 – Replace Program.cs

```csharp
Directory.CreateDirectory("source");
Directory.CreateDirectory("ingested");

string sourcePath = Path.Combine("source", "packing-note.txt");
await File.WriteAllTextAsync(sourcePath, "ORD-1001 Northwind Retail total 32.08 packed at WH-NORTH.");

string ingestedPath = Path.Combine("ingested", Path.GetFileName(sourcePath));
File.Copy(sourcePath, ingestedPath, overwrite: true);

FileInfo info = new(ingestedPath);
Console.WriteLine($"Ingested: {info.Name}");
Console.WriteLine($"Bytes: {info.Length}");
Console.WriteLine($"Contains ORD-1001: {(await File.ReadAllTextAsync(ingestedPath)).Contains("ORD-1001")}");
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

The byte count can vary with line endings. The output must look similar to:

```text
Ingested: packing-note.txt
Bytes: 58
Contains ORD-1001: True
```

## 7. Verification

1. Confirm `ingested\packing-note.txt` exists.
2. Confirm the file contains `ORD-1001`.
3. Delete the `ingested` folder and rerun. The application must recreate the file.
4. Confirm the source file remains in `source`.
