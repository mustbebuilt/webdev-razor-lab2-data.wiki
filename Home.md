# Lab 2: Data & Databases in ASP.NET Core Razor Pages

Welcome to the **Lab 2 Tutorial Wiki**! This module guides you through connecting an SQLite database to an ASP.NET Core Razor Pages application using Entity Framework Core (EF Core), creating models, querying data using LINQ, building parameterized detail routes, implementing dynamic search filters, and mastering HTTP request patterns.

---

## 🎯 Learning Objectives

By the end of this lab, you will be able to:
- **Object-Relational Mapping (ORM)**: Understand how EF Core acts as a bridge between C# strongly-typed objects and relational database tables.
- **SQLite Database Connection**: Configure SQLite connection strings and register `DbContext` with ASP.NET Core Dependency Injection.
- **Entity Models & DbContext**: Define entity models with data annotations and manage database sessions.
- **Asynchronous LINQ Queries**: Query data using `ToListAsync()`, `FindAsync()`, and LINQ aggregate methods.
- **Route Parameters**: Pass parameters between pages using `asp-route-id` and constrain route segments with `@page "{id:int}"`.
- **Dynamic Search Filtering**: Implement search with HTTP GET forms, `[BindProperty(SupportsGet = true)]`, and deferred LINQ query execution (`IQueryable<T>`).
- **HTTP Methods & PRG Pattern**: Understand GET vs POST, route parameters vs query strings, and prevent duplicate submissions with the **Post-Redirect-Get (PRG)** pattern and `[TempData]`.

---

## 🛠 Prerequisites & Starter Code

Before beginning, ensure you have:
1. Completed **Lab 1** (Razor Pages setup, routing, layouts, expressions, and PageModel properties).
2. **.NET 10 SDK** (or .NET 8.0+) installed on your machine.
3. Visual Studio Code with the **C# Dev Kit** extension.
4. Cloned the **Starter Repository**:

```bash
git clone https://github.com/mustbebuilt/webdev-razor-lab2-data.git
cd webdev-razor-lab2-data
dotnet run
```

---

## 📖 Lab Tutorial Modules

Work through the following tutorials in sequence:

| Step | Tutorial Page | Key Topics |
|:---:|:---|:---|
| **06** | **[[06.-SQLite-Database-Integration]]** | Install EF Core, seed `Data/staff.db`, create `Staff.cs` & `ApplicationDbContext.cs`, register DI, render staff table. |
| **07** | **[[07.-MSSQL-Database-Integration]]** | *(Alternative)* Connect to Microsoft SQL Server / Azure SQL / Docker using EF Core migrations. |
| **08** | **[[08.-Data-Routing-and-Details]]** | Create details page (`Pages/Staff/Details.cshtml`), route template `@page "{id:int}"`, fetch record with `FindAsync(id)`. |
| **08a** | **[[08a.-Searching-the-Data]]** | Search form (`method="get"`), `[BindProperty(SupportsGet = true)]`, dynamic `IQueryable<Staff>` LINQ filtering. |
| **08b** | **[[08b.-HTTP-Methods-and-Routing]]** | Interactive demos: GET query strings, route params vs query strings, multiple route params, and POST / PRG pattern. |

---

## 🗄 Database Resources

The starter repository provides SQL scripts in the `resources/` folder:
- **`resources/staff-sqlite.sql`**: SQLite table schema and 6 sample employee records.
- **`resources/staff-mssql.sql`**: Microsoft SQL Server schema and seed data.

---

[➡️ Start Tutorial: Step 06 - SQLite Database Integration](06.-SQLite-Database-Integration)
