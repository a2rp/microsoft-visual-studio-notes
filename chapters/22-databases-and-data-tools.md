# Chapter 22: Databases and Data Tools

Visual Studio includes tools that help you connect application code to data stores, inspect database objects, and run queries. The exact database explorer and providers depend on the Visual Studio edition, installed extensions, database engine, and project type. A local SQL Server or SQLite database is convenient for learning, but production systems need deliberate choices about access, backups, migrations, and credentials.

## Learning goals

- Distinguish a database, table, row, column, and query.
- Use a supported data provider or ORM from a Visual Studio project.
- Understand connection strings and protect credentials.
- Recognize migrations as versioned schema changes.
- Inspect data safely and debug data access.

## Database fundamentals

A relational database stores structured data in tables. A table has columns such as `Id` and `Title`, and rows contain individual records. A primary key identifies a row. A foreign key links related rows. SQL queries read or modify data. A database server manages access, storage, and concurrent connections; a local file database has a different operational model.

For example, a reading list might use a `Books` table with an integer `Id`, a required `Title`, and an optional `Author`. If a book can have several tags, a separate tag table and a linking table can model that many-to-many relationship.

## Connect a project

Choose a database based on the application and learning goal. Add an appropriate provider package through NuGet, follow the provider's current setup documentation, and keep the connection string in configuration appropriate to the environment. Local development secrets should not be committed. Production credentials belong in an approved secret store or deployment configuration.

An Entity Framework Core context represents a session with the database. A simplified example:

~~~csharp
using Microsoft.EntityFrameworkCore;

public sealed class Book
{
    public int Id { get; set; }
    public required string Title { get; set; }
    public string? Author { get; set; }
}

public sealed class LibraryContext(DbContextOptions<LibraryContext> options)
    : DbContext(options)
{
    public DbSet<Book> Books => Set<Book>();
}
~~~

The C# `required` keyword and primary-constructor syntax require a compatible language version. If your project targets an older version, use a conventional constructor and property initialization. Register the context with the provider and connection string as documented for the selected database.

## Query data

Use asynchronous database operations in web requests so the server can handle other work while waiting for I/O. Pass cancellation tokens through application layers when appropriate. Keep queries bounded: load only the columns and rows needed, and paginate large lists.

~~~csharp
var books = await db.Books
    .AsNoTracking()
    .OrderBy(book => book.Title)
    .Take(20)
    .ToListAsync(cancellationToken);
~~~

`AsNoTracking` is useful for read-only results because the context does not need to track changes. `Take` limits the result count. For user-supplied filters, use the ORM's parameterized query APIs; never construct SQL by concatenating raw input.

## Schema changes and migrations

When your model changes, a migration can describe the database schema change. Review the generated migration before applying it. Development databases can often be recreated; production databases require a planned, tested migration and a backup/recovery strategy. Do not run destructive changes against a shared or production database just to test a tutorial.

Migration commands depend on your project structure and tooling. Use the current Entity Framework Core documentation for the exact commands and ensure the correct startup and data projects are selected.

## Visual Studio data tools

Depending on installed components and database engine, Visual Studio may offer SQL Server Object Explorer, Server Explorer, query editors, or external database tools. Use them to inspect schemas and run read-only queries while learning. The IDE's data window is a client; it does not replace understanding the database server, permissions, or query effects.

Before running an update or delete query, inspect the target rows with a corresponding select and confirm the transaction or environment. Back up important data.

## Common problems

- **Connection fails:** confirm server/instance, database name, network access, authentication method, and provider.
- **Login denied:** check user permissions and secret source; do not paste a password into committed configuration.
- **Table not found:** verify the selected database, schema, and migration state.
- **Slow query:** inspect generated SQL, indexes, result size, and query plan with suitable database tools.
- **Migration targets wrong project:** verify startup project, data project, and environment configuration.
- **Duplicate records:** use appropriate unique constraints and handle concurrency in application logic.

## Exercises

1. Draw a simple schema for books and tags. Mark primary and foreign keys.
2. Use a local development database and insert three sample records.
3. Write a query that returns the first ten books ordered by title.
4. Change a model by adding a publication year, then inspect the generated migration before applying it locally.
5. Search the repository for connection strings and identify which values must stay out of version control.

### Exercise answers

1. One valid model has `Books(Id, Title, Author)`, `Tags(Id, Name)`, and `BookTags(BookId, TagId)`. `BookTags` has foreign keys to both parent tables and typically a composite unique key.
2. The exact process depends on the selected provider. Use its local setup guide and keep the sample records disposable.
3. Order ascending by title and apply a limit of ten, using the syntax appropriate to the database or ORM.
4. Review the migration's added nullable/non-nullable column and default behavior. Apply it only to the local learning database and verify the resulting schema.
5. Store passwords, API keys, and private host details in local user secrets or an approved secret store. A non-secret local sample connection string may be committed only when appropriate.

## Challenge: searchable reading list

Build an endpoint or desktop screen that searches books by a title prefix, returns no more than 20 results, and orders them by title. Add a database migration for a suitable index only after checking whether it helps the chosen query and provider. Test empty, partial, and no-match searches.

### Challenge solution outline

Normalize and validate the search input, build the filter with parameterized ORM expressions, order results, and apply pagination or a limit before materializing them. Inspect generated SQL and query plan for the real provider. Add an index only when the query pattern and data volume justify it. Tests should cover expected results and ensure user input is treated as data, not executable SQL.

## Chapter checklist

- [ ] I can explain relational tables and keys.
- [ ] I keep database credentials out of committed files.
- [ ] I use bounded, parameterized queries.
- [ ] I inspect and test schema migrations before applying them to shared environments.

## Further reading

- [Entity Framework Core documentation](https://learn.microsoft.com/ef/core/)
- [EF Core database providers](https://learn.microsoft.com/ef/core/providers/)
- [EF Core migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/)
- [SQL Server documentation](https://learn.microsoft.com/sql/)
