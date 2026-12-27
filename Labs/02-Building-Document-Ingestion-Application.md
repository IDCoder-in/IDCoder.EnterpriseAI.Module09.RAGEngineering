# Lab 02 – Building a Document Ingestion Application

## 1. Context

The warehouse desk drops packing notes into an inbox folder as soon as `ORD-1001` is packed. **Ingestion** copies each new file into a durable store and records the file name, customer, order, and ingest time in SQL Server.

This lab simulates that morning drop:

- `packing-note-ORD-1001.txt` for Northwind Retail
- `sop-cold-pack.txt` for warehouse handling
- `invoice-ORD-1001.txt` for finance

The application watches the inbox, ingests every file, and prints the SQL Server job log.

## 2. Goal

Create a .NET 10 console application named `DocumentIngestion`.

When SQL Server is running, the application must:

- Create database `NorthwindKnowledge02`
- Ingest the three inbox files
- Print `Ingested: 3`
- Print a SQL Server row for `packing-note-ORD-1001.txt`

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
```

If SQL Server does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module09\Lab02
cd C:\LearnPath\Module09\Lab02
dotnet new console -n DocumentIngestion -f net10.0
cd DocumentIngestion
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using Microsoft.Data.SqlClient;

const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
const string database = "NorthwindKnowledge02";
string connectionString = $"Server=localhost,1433;Database={database};User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

Directory.CreateDirectory("inbox");
Directory.CreateDirectory("store");

await File.WriteAllTextAsync(Path.Combine("inbox", "packing-note-ORD-1001.txt"),
    "Packing note. Order ORD-1001 for Northwind Retail. SKU-TEA 12.50 and SKU-MUG 7.08. Total 32.08. Packed at WH-NORTH.");
await File.WriteAllTextAsync(Path.Combine("inbox", "sop-cold-pack.txt"),
    "Warehouse SOP. Cold-pack SKU-TEA before sealing. Keep SKU-MUG upright. Record ORD-1001 on the packing desk log.");
await File.WriteAllTextAsync(Path.Combine("inbox", "invoice-ORD-1001.txt"),
    "Finance invoice. ORD-1001 Northwind Retail total 32.08. Margin 4.20. Do not share margin with Warehouse.");

await EnsureDatabaseAsync();
await EnsureTablesAsync();

int ingested = 0;
foreach (string sourcePath in Directory.GetFiles("inbox"))
{
    ingested += await IngestAsync(sourcePath) ? 1 : 0;
}

Console.WriteLine($"Ingested: {ingested}");
await PrintJobsAsync();

async Task EnsureDatabaseAsync()
{
    await using SqlConnection connection = new(master);
    await connection.OpenAsync();
    await using SqlCommand command = new($"""
        IF DB_ID('{database}') IS NULL CREATE DATABASE [{database}];
        """, connection);
    await command.ExecuteNonQueryAsync();
}

async Task EnsureTablesAsync()
{
    await using SqlConnection connection = new(connectionString);
    await connection.OpenAsync();
    await using SqlCommand command = new("""
        IF OBJECT_ID('dbo.IngestJobs') IS NULL
        CREATE TABLE dbo.IngestJobs (
            JobId int IDENTITY PRIMARY KEY,
            FileName nvarchar(260) NOT NULL,
            StoredPath nvarchar(400) NOT NULL,
            Status nvarchar(40) NOT NULL,
            IngestedAt datetime2 NOT NULL
        );
        """, connection);
    await command.ExecuteNonQueryAsync();
}

async Task<bool> IngestAsync(string sourcePath)
{
    string fileName = Path.GetFileName(sourcePath);
    string storedPath = Path.Combine("store", fileName);
    File.Copy(sourcePath, storedPath, overwrite: true);

    await using SqlConnection connection = new(connectionString);
    await connection.OpenAsync();
    await using SqlCommand command = new("""
        INSERT INTO dbo.IngestJobs (FileName, StoredPath, Status, IngestedAt)
        VALUES (@fileName, @storedPath, 'Ingested', SYSUTCDATETIME());
        """, connection);
    command.Parameters.AddWithValue("@fileName", fileName);
    command.Parameters.AddWithValue("@storedPath", storedPath);
    await command.ExecuteNonQueryAsync();
    Console.WriteLine($"Stored: {fileName}");
    return true;
}

async Task PrintJobsAsync()
{
    await using SqlConnection connection = new(connectionString);
    await connection.OpenAsync();
    await using SqlCommand command = new("""
        SELECT FileName, Status FROM dbo.IngestJobs ORDER BY JobId;
        """, connection);
    await using SqlDataReader reader = await command.ExecuteReaderAsync();
    while (await reader.ReadAsync())
    {
        Console.WriteLine($"SQL: {reader.GetString(0)} {reader.GetString(1)}");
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

```text
Stored: invoice-ORD-1001.txt
Stored: packing-note-ORD-1001.txt
Stored: sop-cold-pack.txt
Ingested: 3
SQL: invoice-ORD-1001.txt Ingested
SQL: packing-note-ORD-1001.txt Ingested
SQL: sop-cold-pack.txt Ingested
```

File order can vary. The output must include `Ingested: 3` and a SQL row for `packing-note-ORD-1001.txt`.

## 7. Verification

1. Confirm `store\packing-note-ORD-1001.txt` exists and contains `32.08`.
2. Confirm SQL Server database `NorthwindKnowledge02` contains three ingest jobs.
3. Drop a fourth file into `inbox` and rerun. The ingest count for that run is the number of files currently in `inbox`.
4. Confirm the original inbox files remain in place.
