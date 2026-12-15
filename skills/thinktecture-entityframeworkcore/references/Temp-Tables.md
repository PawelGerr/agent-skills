# Temp Tables

Create a real, indexable, multi-column temporary table, fill it via bulk insert,
and `JOIN`/query against it from LINQ. Two workflows:

- **All-in-one** — `BulkInsertIntoTempTableAsync` creates the table *and* fills
  it, returning an `ITempTableQuery<T>` whose `.Query` you use immediately.
- **Two-step** — `CreateTempTableAsync<T>` makes an empty table
  (`ITempTableReference`); insert into it later, possibly in several batches.

The temp table is dropped automatically when the returned reference is disposed
(`await using`). Names are auto-suffixed to avoid collisions.

> Lighter alternative: if you only need to pass a list into a query (`IN` / a
> single `JOIN`) and don't need DDL/indexes, prefer **Collection Parameters**
> (`Collection-Parameters.md`).

**Enable:** `AddBulkOperationSupport()`.
**Namespace:** `using Thinktecture;`

## Step 0 (required): register the temp-table entity in `OnModelCreating`

Without this the API throws `ArgumentException: The provided type T is not known…`
or resolves wrong column names. Do this **once** in your `DbContext`.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
   base.OnModelCreating(modelBuilder);

   // Custom entity used only as a temp table.
   // NOTE: this registers it as KEYLESS by default (no PK/index).
   // Pass isKeyless: false if you JOIN on a column and want it indexed/keyed.
   modelBuilder.ConfigureTempTableEntity<MyTempRow>();

   // Scalar/value temp tables (one or two columns):
   modelBuilder.ConfigureTempTable<int>();          // TempTable<int>
   modelBuilder.ConfigureTempTable<int, string>();  // TempTable<int, string>
}
```

`configureTempTablesForPrimitiveTypes` (default `true` on
`AddBulkOperationSupport`) already registers common primitives, so you often
only need `ConfigureTempTableEntity<T>()` for your own row types.

A value converter on the column
(`modelBuilder.ConfigureTempTable<MyStruct>(b => b.Property(t => t.Column1).HasConversion<MyConverter>())`)
is applied on insert and on read, like for entity properties.

## API

```csharp
// All-in-one (create + insert): returns a queryable temp table.
Task<ITempTableQuery<T>> BulkInsertIntoTempTableAsync<T>(
   this DbContext ctx, IEnumerable<T> entities,
   Expression<Func<T, object?>>? propertiesToInsert = null,
   CancellationToken ct = default) where T : class;

Task<ITempTableQuery<T>> BulkInsertIntoTempTableAsync<T>(
   this DbContext ctx, IEnumerable<T> entities,
   ITempTableBulkInsertOptions? options, CancellationToken ct = default) where T : class;

// Scalar values (1 or 2 columns) — uses the built-in TempTable<...> records.
Task<ITempTableQuery<TColumn1>> BulkInsertValuesIntoTempTableAsync<TColumn1>(
   this DbContext ctx, IEnumerable<TColumn1> values,
   ITempTableBulkInsertOptions? options = null, CancellationToken ct = default);

Task<ITempTableQuery<TempTable<TColumn1, TColumn2>>> BulkInsertValuesIntoTempTableAsync<TColumn1, TColumn2>(
   this DbContext ctx, IEnumerable<(TColumn1, TColumn2)> values,
   ITempTableBulkInsertOptions? options = null, CancellationToken ct = default);

// Two-step: create an empty table, insert later.
Task<ITempTableReference> CreateTempTableAsync<T>(
   this DbContext ctx, ITempTableCreationOptions options, CancellationToken ct = default) where T : class;

Task BulkInsertIntoTempTableAsync<T>(
   this DbContext ctx, IEnumerable<T> entities, ITempTableReference tempTable,
   ITempTableBulkInsertOptions? options = null, CancellationToken ct = default) where T : class;
```

Key types:

| Type | Purpose |
|------|---------|
| `ITempTableQuery<T>` | `IQueryable<T> Query`, `int NumberOfInsertedRows`, plus `Name`; disposable |
| `ITempTableReference` | `string Name`; `IAsyncDisposable` — drops the table on dispose |
| `TempTable<T1>`, `TempTable<T1,T2>` | built-in records for scalar temp tables |

Options per provider (all configure name, PK creation, drop-on-dispose,
truncate-if-exists):

| Provider | Creation options | Bulk-insert options |
|----------|------------------|---------------------|
| SQL Server | `SqlServerTempTableCreationOptions` (`UseDefaultDatabaseCollation`) | `SqlServerTempTableBulkInsertOptions` |
| PostgreSQL | `NpgsqlTempTableCreationOptions` (`SplitCollationComponents`) | `NpgsqlTempTableBulkInsertOptions` (`MomentOfPrimaryKeyCreation`, `Freeze`) |
| MySQL | `TempTableCreationOptions` | `MySqlTempTableBulkInsertOptions` (`MaxParametersPerStatement`, `CommandTimeout`) |
| SQLite | `TempTableCreationOptions` | `SqliteTempTableBulkInsertOptions` (`AutoIncrementBehavior`) |

## Examples

### All-in-one + join against your own data

```csharp
using Thinktecture;

var rows = new List<MyTempRow> { new(1, "a"), new(2, "b") };

await using ITempTableQuery<MyTempRow> temp =
   await ctx.BulkInsertIntoTempTableAsync(rows);

var joined = await ctx.Products
   .Join(temp.Query, p => p.Id, t => t.Id, (p, t) => new { p.Name, t.Label })
   .ToListAsync();

// temp table is dropped here, at the end of the await using scope
```

### Scalar values (the common `WHERE Id IN (…)` need)

```csharp
var ids = new[] { 1, 2, 3, 4 };

await using var temp = await ctx.BulkInsertValuesIntoTempTableAsync(ids);

var products = await ctx.Products
   .Where(p => temp.Query.Contains(p.Id))
   .ToListAsync();
```

### Two-step (create empty, insert in batches)

```csharp
var options = new SqlServerTempTableCreationOptions { DropTableOnDispose = true };

await using ITempTableReference temp =
   await ctx.CreateTempTableAsync<MyTempRow>(options);

await ctx.BulkInsertIntoTempTableAsync(batch1, temp);
await ctx.BulkInsertIntoTempTableAsync(batch2, temp);

var all = await ctx.Set<MyTempRow>()
   .FromSql($"SELECT * FROM [{temp.Name}]")
   .ToListAsync();
```

> The `[...]` identifier quoting is SQL-Server-specific (PostgreSQL/SQLite use
> `"..."`, MySQL uses `` `...` ``), and the row type passed to `Set<T>()`/`FromSql` must be a mapped
> queryable entity (e.g. registered via `ConfigureTempTableEntity<T>()`).

### PostgreSQL

```csharp
await using var temp = await ctx.BulkInsertIntoTempTableAsync(rows,
   new NpgsqlTempTableBulkInsertOptions
   {
      MomentOfPrimaryKeyCreation = MomentOfNpgsqlPrimaryKeyCreation.AfterBulkInsert,
   });
```

### Table-per-hierarchy (TPH) entities

A regular TPH entity type works without `ConfigureTempTableEntity<T>()`. Overview of all operations with inheritance: `Entity-Inheritance.md`.

```csharp
// Circle : Shape and Rectangle : Shape, one table "Shapes" with a discriminator
List<Shape> shapes = [ new Circle { Id = Guid.NewGuid(), Name = "c1", Radius = 3 },
                       new Rectangle { Id = Guid.NewGuid(), Name = "r1", Width = 4, Height = 5 } ];

await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(shapes);
List<Shape> loaded = await tempTable.Query.ToListAsync(); // a Circle and a Rectangle
```

## Notes & pitfalls

- **PostgreSQL system columns** (`xmin` through `[Timestamp] uint`/`IsRowVersion()`, `tableoid`):
  `.Query` returns the system columns of the temp table, not the values of the
  inserted entities. A join or a comparison on such a property gives a wrong result
  without an exception. Store the original value in an ordinary column of a separate
  temp-table entity.
- Complex types (`ComplexProperty`, class or struct, nested allowed) in the row
  type are flattened into one column per member, with the configured column names
  (EF Core default `Complex_Member`, or `HasColumnName`). `.Query` reads them back.
  On SQL Server, PostgreSQL and MySQL a string member honors `UseCollation`.
  The member columns of a nullable (optional) complex property are created as
  NULL columns. A `null` value is inserted as NULL into every member column and
  `.Query` reads it back as `null`. The discriminator column of
  `HasDiscriminator()` gets the discriminator value (NULL for `null`). A required
  class complex property that is `null` on the entity is inserted as NULL, and the
  database rejects it for NOT NULL columns.

- **Always `await using`** the returned reference/query — otherwise the temp
  table is not dropped, and (with `DropTableOnDispose = false`) name suffixes
  accumulate.
- **Naming (`TableNameProvider`):** `ReusingTempTableNameProvider` (the default) names
  the table `<table name>_<n>` and reuses the number after the temp table is disposed.
  `DefaultTempTableNameProvider` uses the table name of the entity without a suffix.
- **Don't query `.Query` after the scope exits** — the table is gone
  (`Invalid object name '#…'`).
- Reusing a table reference across inserts is fine; set
  `TruncateTableIfExists = true` if you intend to refill an existing one.
- `ConfigureTempTableEntity<T>()` registers the row type as **keyless by
  default** (`isKeyless: true`) — the temp table is created without a primary key
  or index. If you `JOIN`/filter on a column and want it indexed, pass
  `isKeyless: false` (and configure the key via the optional `buildAction`).
  Whether/when the PK is physically created is further controlled by the
  bulk-insert options' `PrimaryKeyCreation`.
- **SQL Server identity column:** with the default `SqlBulkCopyOptions.Default`, SQL
  Server generates the value of an identity column of the temp table (for example an
  `int` key by convention, or `UseIdentityColumn()`) and ignores the value of the
  entity. Set `SqlBulkCopyOptions = SqlBulkCopyOptions.KeepIdentity` on
  `SqlServerTempTableBulkInsertOptions` to write the value of the entity, for example
  when a query joins the temp table by this column.
- **MySQL:** `CREATE TEMPORARY TABLE` (per connection), removed with `DROP TEMPORARY
  TABLE IF EXISTS`. The rows are inserted with the insert path of the registration
  (multi-row INSERT or `MySqlBulkCopy`, see `Bulk-Insert.md`).
  `Advanced.UsePropertiesToInsertForTempTableCreation` defaults to `false`, like on
  the other providers.
- **MySQL charset and collation:** string columns get the charset and collation of the
  EF Core model (property, complex member, entity type or model; default `utf8mb4`
  with `utf8mb4_0900_ai_ci`), like the provider migrations. If the database tables use
  another collation, configure it in the model (`modelBuilder.UseCollation(...)`),
  otherwise joins fail with error 1267 ("Illegal mix of collations").
- **MySQL cannot reference a temp table twice in one statement** (self-join, `EXISTS`,
  `UNION` over the same temp table): error 1137 "Can't reopen table". Split the query
  or copy the rows into a second temp table.
- **MySQL XA:** inside a `TransactionScope` with `UseXaTransactions=true` (the
  MySqlConnector default), MySQL rejects `CREATE TEMPORARY TABLE` with error 4091 while
  the server setting `xa_detach_on_prepare` is `ON` (the default). With
  `UseXaTransactions=false`, temp tables work inside a `TransactionScope`.
- **MySQL temp table name equals a model table:** a MySQL temporary table hides the
  regular table with the same name for the connection, so queries and `SaveChanges`
  would use the temp table. `CreateTempTableAsync` and `BulkInsertIntoTempTableAsync`
  throw `NotSupportedException` before the first statement in this case, for example
  with `DefaultTempTableNameProvider` for a regular entity (case-insensitive compare;
  only tables are checked, not views). Use `ReusingTempTableNameProvider` (the
  default), a temp table entity, or another `ITempTableNameProvider` that returns a
  name that is not a table of the model.
- **MySQL `sql_require_primary_key=ON`** (common on managed services): a temp table
  without a primary key fails with error 3750. This affects
  `BulkInsertValuesIntoTempTableAsync` and keyless entities with the default
  `PrimaryKeyCreation`. Set `PrimaryKeyCreation = IPrimaryKeyPropertiesProvider.AdaptiveForced`
  (all columns become the primary key; they must be NOT NULL, a `string` needs
  `HasMaxLength`, and the rows must be distinct), otherwise use an entity with a key.
- **MySQL details:** a literal default of a TEXT/BLOB/JSON column is written as
  `DEFAULT (literal)`, and a string default value with a line break is written as a
  quoted literal that contains the line break; a `TimeSpan` default value is written as
  `'[-]HH:mm:ss.ffffff'` with the total hours, so a negative value and a value of 24 hours or
  more keep their value; an `AUTO_INCREMENT` column of a temp table entity must be part
  of the primary key (`NotSupportedException` otherwise); a temp table has no schema.
- **Table-per-hierarchy (TPH)** (all providers): the temp table has the columns of `T`,
  its base types and its derived types (a shared column once) and always the
  discriminator, also with `PropertiesToInsert` and
  `UsePropertiesToInsertForTempTableCreation = true`. The discriminator value is the
  model value of the type of the row. `tempTable.Query` reads every row back as its
  own type; for a derived `T` it filters on the discriminator. Cast members, invalid
  rows and their atomicity as in `Bulk-Insert.md`; `Exclude` of a CLR discriminator
  throws `InvalidOperationException`; a member of the primary key of the temp table
  (`IPrimaryKeyPropertiesProvider`) must be declared on `T` or a base type of `T`, also
  through a cast (`IPrimaryKeyPropertiesProvider.From<Shape>(s => ((Circle)s).Id)`); a
  member declared on a derived type throws `NotSupportedException`. All types of one hierarchy share one sequence
  of temp table names, so two temp tables of two types get different names on one
  connection. Owned types of the base types of `T` count as owned types of `T`, so
  they throw "Temp tables don't support owned entities."; an owned type on a derived
  type throws `NotSupportedException` as well. A shadow property other than the
  discriminator is read through `ctx.Entry(entity)`
  (`DbContext-Lifetime-and-Change-Tracking.md`). Only TPH is supported.
