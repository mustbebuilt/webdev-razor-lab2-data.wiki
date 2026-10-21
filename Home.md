# Lab 2: Data & Databases in ASP.NET Core Razor Pages

Welcome to the **Lab 2 Tutorial Wiki**! This lab guides you through connecting an SQLite database to an ASP.NET Core Razor Pages application using Entity Framework Core (EF Core), creating models, querying data using LINQ, building parameterized detail routes, and implementing dynamic search filters.

---

## Learning Objectives

By the end of this lab, you will be able to:
- **Object-Relational Mapping (ORM)**: Understand how EF Core acts as a bridge between C# strongly-typed objects and relational database tables.
- **SQLite Database Connection**: Configure SQLite connection strings and register `DbContext` with ASP.NET Core Dependency Injection.
- **Entity Models & DbContext**: Define entity models with data annotations and manage database sessions.
- **Asynchronous LINQ Queries**: Query data using `ToListAsync()`, `FindAsync()`, and LINQ aggregate methods.
- **Route Parameters**: Pass parameters between pages using `asp-route-id` and constrain route segments with `@page "{id:int}"`.
- **Dynamic Search Filtering**: Implement search with HTTP GET forms, `[BindProperty(SupportsGet = true)]`, and deferred LINQ query execution (`IQueryable<T>`).

---

## Prerequisites & Starter Code

Before beginning, ensure you have:
1. Completed **Lab 1** (Razor Pages setup, routing, layouts, expressions and PageModel properties).
2. **.NET 10 SDK** (or .NET 8.0+) installed on your machine.
3. Cloned the **Starter Repository**:

Fork and clone this repo to your copy of Visual Studio Code.

To run the application use:

```bash
dotnet run
```

For a 'hot reload' you can alteratively use:

```bash
dotnet watch run
```


---

## Lab Tutorial 

Follow through the lab guide (not MSSQL is provided as an alternative database choice)

| Step | Tutorial Page | Key Topics |
|:---:|:---|:---|
| **01** | **[[01.-SQLite-Database-Integration]]** | Install EF Core, seed `Data/staff.db`, and overview of EF Core architecture. |
| **02** | **[[02.-Data-Models]]** | Create strongly typed C# entity model `Staff.cs` with Data Annotations. |
| **03** | **[[03.-Connecting-to-the-Database]]** | Create `ApplicationDbContext.cs`, configure connection strings, and register DI in `Program.cs`. |
| **04** | **[[04.-Displaying-Data]]** | Inject `DbContext` into `PageModel`, query staff with LINQ, and render HTML tables in Razor. |
| **05** | **[[05.-Data-Routing-and-Details]]** | Create details page (`Pages/Staff/Details.cshtml`), route template `@page "{id:int}"`, fetch record with `FindAsync(id)`. |
| **06** | **[[06.-Searching-the-Data]]** | Search form (`method="get"`), `[BindProperty(SupportsGet = true)]`, dynamic `IQueryable<Staff>` LINQ filtering. |


### Reference & Supplementary Guides

| Topic | Guide | Description |
|:---|:---|:---|
| **LINQ for SQL Developers** | **[[91.-Linq-guide]]** | Overview of LINQ with SQL-to-LINQ equivalents for common `SELECT` queries, deferred execution, and cheat sheet. |
| **MSSQL Database Integration** | **[[90.-MSSQL-Database-Integration]]** | Guide for configuring Microsoft SQL Server, Azure SQL, or Docker container alternatives. |


---

## 🗄 Database Resources

The starter repository provides SQL scripts in the `resources/` folder:
- **`resources/staff-sqlite.sql`**: SQLite table schema and 6 sample employee records.
- **`resources/staff-mssql.sql`**: Microsoft SQL Server schema and seed data.

---

> **Looking for the HTTP Methods & Routing Demos?**  
> Interactive demonstrations of HTTP GET query strings, route parameters, and the Post-Redirect-Get (PRG) pattern are available in the dedicated companion repository: [webdev-razor-http-methods](https://github.com/mustbebuilt/webdev-razor-http-methods).

[➡️ Start Tutorial: Step 01 - SQLite Database Integration](01.-SQLite-Database-Integration)
