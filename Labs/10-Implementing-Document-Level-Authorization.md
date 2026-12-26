# Lab 10 – Implementing Document-Level Authorization

## 1. Context

Not every employee may read every document. **Document-level authorization** filters retrieved chunks by the caller's role before generation.

This lab stores a public packing note and a finance note. A `Warehouse` user may retrieve only the packing note.

## 2. Goal

Create a .NET 10 console application named `AuthorizedRetrieval`.

When the application runs as role `Warehouse`, the retrieved document must be `DOC-PUBLIC` and must not include the finance note.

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
mkdir C:\LearnPath\Module09\Lab10
cd C:\LearnPath\Module09\Lab10
dotnet new console -n AuthorizedRetrieval -f net10.0
cd AuthorizedRetrieval
```

### Step 2 – Replace Program.cs

```csharp
string role = "Warehouse";
var documents = new[]
{
    new { Id = "DOC-PUBLIC", Role = "Warehouse", Text = "ORD-1001 Northwind Retail total 32.08" },
    new { Id = "DOC-FINANCE", Role = "Finance", Text = "ORD-1001 margin 4.20" }
};

var allowed = documents.Where(document => document.Role == role || document.Role == "Public").ToArray();
foreach (var document in allowed)
{
    Console.WriteLine($"Allowed: {document.Id} {document.Text}");
}

if (allowed.Any(document => document.Id == "DOC-FINANCE"))
{
    throw new InvalidOperationException("Finance document leaked to Warehouse.");
}

Console.WriteLine($"Role {role} retrieved {allowed.Length} document(s).");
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
Allowed: DOC-PUBLIC ORD-1001 Northwind Retail total 32.08
Role Warehouse retrieved 1 document(s).
```

## 7. Verification

1. Confirm only `DOC-PUBLIC` is printed for `Warehouse`.
2. Confirm the finance margin is not printed.
3. Change the role to `Finance` and confirm `DOC-FINANCE` becomes visible.
4. Restore the `Warehouse` role.
