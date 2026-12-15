# Bulk Update (from in-memory entities)

Update a large in-memory collection in one fast operation. The rows are pushed
into a temp table and then applied to the target table: **SQL Server** uses a
`MERGE`, **PostgreSQL** uses `UPDATE … FROM <temp table>`, **MySQL** uses
`UPDATE … INNER JOIN <staging temp table>`, **SQLite** uses batched `UPDATE`
statements. Returns the number of affected rows (MySQL: matched rows). (Owned
entity types: SQLite only — see the notes below.)

> This page is for updating a collection you already hold in memory
> (`List<T>`, array, …) — every entity carries the new values. To update rows
> from the result of a server-side LINQ query (no round-trip to the app, set
> target columns from a related source set), see `Bulk-Update-from-Query.md`.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`.
**Namespace:** `using Thinktecture;`

## API

The method is on `DbContext` and is the **same for every provider**:

```csharp
Task<int> BulkUpdateAsync<T>(
   this DbContext ctx,
   IEnumerable<T> entities,
   Expression<Func<T, object?>>? propertiesToUpdate = null,
   Expression<Func<T, object?>>? propertiesToMatchOn = null,
   CancellationToken cancellationToken = default) where T : class;

Task<int> BulkUpdateAsync<T>(
   this DbContext ctx,
   IEnumerable<T> entities,
   IBulkUpdateOptions options,
   CancellationToken cancellationToken = default) where T : class;
```

- `propertiesToUpdate` — which columns to write. `null` ⇒ all properties.
- `propertiesToMatchOn` — the **match key** (the `JOIN`/`ON` columns). `null` ⇒
  the entity's primary key. In the options object this is the `KeyProperties`
  property.

Only the **options type** differs per provider (all implement `IBulkUpdateOptions`,
which exposes `PropertiesToUpdate`, `KeyProperties`, `TableNameProvider`, obsolete `TableName`/`Schema`):

| Provider | Options type | Notable extra properties |
|----------|--------------|--------------------------|
| SQL Server | `SqlServerBulkUpdateOptions` | `MergeTableHints`, `TempTableOptions` (`BatchSize`, `EnableStreaming`, `BulkCopyTimeout`, `SqlBulkCopyOptions`) |
| PostgreSQL | `NpgsqlBulkUpdateOptions` | `TempTableOptions` |
| MySQL | `MySqlBulkUpdateOptions` | `CommandTimeout`, `MaxParametersPerStatement` (fill of the staging table), `TempTableOptions` (`TableNameProvider`: name of the staging table) |
| SQLite | `SqliteBulkUpdateOptions` | `AutoIncrementBehavior` |

## Examples

### Simplest — update everything, match on the primary key

```csharp
using Thinktecture;

var products = new List<Product>
{
   new() { Id = 1, Name = "Widget", Price = 19.99m },
   new() { Id = 2, Name = "Gadget", Price = 39.99m },
};

int affected = await ctx.BulkUpdateAsync(products);
```

### Update only selected columns

The first projection selects the columns to **write**:

```csharp
// only Price is sent to the DB; match still uses the primary key
await ctx.BulkUpdateAsync(products, p => p.Price);

// equivalent with an anonymous type for multiple columns
await ctx.BulkUpdateAsync(products, p => new { p.Name, p.Price });
```

### Custom match key

```csharp
// update Price, but match rows on Sku instead of the primary key
await ctx.BulkUpdateAsync(
   products,
   propertiesToUpdate: p => p.Price,
   propertiesToMatchOn: p => p.Sku);
```

### With provider options

```csharp
// SQL Server — select columns + match key, tune the temp-table bulk copy
await ctx.BulkUpdateAsync(products, new SqlServerBulkUpdateOptions
{
   PropertiesToUpdate = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties      = IEntityPropertiesProvider.Include<Product>(p => p.Id),
   MergeTableHints    = { SqlServerTableHintLimited.RowLock }, // HoldLock is in the list by default
   TempTableOptions   =
   {
      BatchSize = 5_000,
      EnableStreaming = true,
      BulkCopyTimeout = TimeSpan.FromSeconds(30),
   },
});

// PostgreSQL
await ctx.BulkUpdateAsync(products, new NpgsqlBulkUpdateOptions
{
   PropertiesToUpdate = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties      = IEntityPropertiesProvider.Include<Product>(p => p.Id),
});

// SQLite
await ctx.BulkUpdateAsync(products, new SqliteBulkUpdateOptions
{
   PropertiesToUpdate    = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties         = IEntityPropertiesProvider.Include<Product>(p => p.Id),
   AutoIncrementBehavior = SqliteAutoIncrementBehavior.KeepValueAsIs,
});

// MySQL
await ctx.BulkUpdateAsync(products, new MySqlBulkUpdateOptions
{
   PropertiesToUpdate        = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties             = IEntityPropertiesProvider.Include<Product>(p => p.Id),
   MaxParametersPerStatement = 10_000,
});
```

### Exclude a few columns instead of listing all of them

```csharp
await ctx.BulkUpdateAsync(products, new SqlServerBulkUpdateOptions
{
   PropertiesToUpdate = IEntityPropertiesProvider.Exclude<Product>(p => p.CreatedAt),
});
```

### Override the target table

```csharp
await ctx.BulkUpdateAsync(products, new SqlServerBulkUpdateOptions
{
   TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchivedProducts", "archive"),
});
```

`ForRootEntity` redirects the **root** table only and throws when the operation reaches
an owned type mapped to a separate table. Without a transaction of the caller, SQLite
rolls back the rows that were written before. Inside a transaction of the caller, these
rows stay until the caller rolls back. For owned types in separate tables, use `IBulkOperationTableNameProvider.Create`
or implement `IBulkOperationTableNameProvider`. The provider is called for the root entity
type and for every separately mapped owned entity type (nested included).
SQL Server, PostgreSQL and MySQL reject owned types, so the provider is called for the root
entity type only; SQLite also writes separately mapped owned types.

```csharp
// Appends "_Archive" to every model table name; no schema is emitted (pass t.GetSchema() to keep it).
var provider = IBulkOperationTableNameProvider.Create(t => new BulkOperationTableName(IBulkOperationTableNameProvider.Default.GetTableName(t).Name + "_Archive"));
await ctx.BulkUpdateAsync(products, new SqliteBulkUpdateOptions { TableNameProvider = provider });

// A class for rules that need more than one expression.
sealed class ArchiveTables : IBulkOperationTableNameProvider
{
   public BulkOperationTableName GetTableName(IEntityType entityType)
   {
      // Root: FindOwnership() is null. Owned types: distinguish by navigation, never by ClrType.
      var navigation = entityType.FindOwnership()?.PrincipalToDependent?.Name;
      return new BulkOperationTableName(navigation is null ? "ArchivedProducts" : $"ArchivedProducts_{navigation}");
   }
}

await ctx.BulkUpdateAsync(products, new SqliteBulkUpdateOptions { TableNameProvider = new ArchiveTables() }); // owned types: SQLite only
```

### Return the affected rows

```csharp
// PostgreSQL: NpgsqlBulkUpdateOptions, MySQL: MySqlBulkUpdateOptions, SQLite: SqliteBulkUpdateOptions
IBulkUpdateOptions options = new SqlServerBulkUpdateOptions();

// Task<List<TResult>>: one result per updated row, only the read columns are returned
var updated = await ctx.BulkUpdateAsync(customers, options, row => new { row.New.Id, row.New.FirstName });
```

All four providers. The options are required. On SQL Server, options typed as
`SqlServerBulkUpdateOptions` select an overload whose row also has `Old` (never
`null` in a bulk update) and `Action`. Order undefined; `row.RowNumber` is the zero-based
position of the input entity. The projection must not use the `DbContext`. SQL Server:
the model must declare the triggers of the table (`HasTrigger`), otherwise error 334.
Generated SQL, rules and limits: `Bulk-Operation-Output.md`.

### Table-per-hierarchy (TPH) entities

Overview of all operations with inheritance: `Entity-Inheritance.md`.

```csharp
// Circle : Shape and Rectangle : Shape, one table "Shapes" with a discriminator
List<Shape> shapes =
[
   new Circle { Id = circleId, Name = "c1", Radius = 5 },
   new Rectangle { Id = rectangleId, Name = "r1", Width = 6, Height = 7 },
];

await ctx.BulkUpdateAsync(shapes); // all columns except keys and discriminator
await ctx.BulkUpdateAsync(shapes, propertiesToUpdate: s => new { s.Name, ((Circle)s).Radius });
```

## Notes & pitfalls

- **PostgreSQL system columns** (`xmin` through `[Timestamp] uint`/`IsRowVersion()`, `tableoid`)
  are not written and are not used as a concurrency token: an entity with an outdated
  value overwrites the row without an exception. Use `SaveChanges` for the check.
  A system column in `KeyProperties` throws `NotSupportedException` before the first
  statement.
- **Enable the feature** (`AddBulkOperationSupport()`), or the method throws at
  runtime.
- The **match key** is `propertiesToMatchOn` on the convenience overload, and
  `KeyProperties` on the options object — same thing. `null`/unset ⇒ the entity's
  primary key.
- `propertiesToUpdate` / `PropertiesToUpdate` lists the columns to **write**; use
  `IEntityPropertiesProvider.Exclude<T>(…)` to write everything except a few.
- The mechanism differs by provider: SQL Server runs a `MERGE` (entities go into a
  temp table first), PostgreSQL runs `UPDATE … FROM <temp table>`, MySQL runs
  `UPDATE … INNER JOIN <staging temp table>`, SQLite issues batched `UPDATE`
  statements. The return value is the number of affected rows.
- **SQL Server `MERGE`:** the same `MERGE` as the upsert, without the insert branch
  (`WHEN NOT MATCHED`). `MergeTableHints` contains `HoldLock` by default. A nullable key
  also matches two NULL values. Duplicate keys in the input are not rejected: two
  entities that match the same row fail with SQL Server error 8672 (the row keeps its
  values); one entity that matches several rows through a non-unique key updates all of
  them. Details in `Bulk-Insert-or-Update.md` ("SQL Server `MERGE`").
- **SQL Server `TempTableOptions.SqlBulkCopyOptions`:** the default is `KeepIdentity`.
  Since 10.6.0 and 11.0.0 the library always adds `KeepIdentity` to the value, so the
  temp table keeps the key values of the entities, also with other flags (for example
  `SqlBulkCopyOptions.TableLock`). An older version uses the value as it is. The
  prerelease versions up to 10.6.0-beta05 and 11.0.0-beta03 use the value as it is as
  well. With such a version, keep the flag
  (`SqlBulkCopyOptions.KeepIdentity | SqlBulkCopyOptions.TableLock`), because without
  it SQL Server generates new values for a key column that is an identity column (for
  example an `int` key by convention, or `UseIdentityColumn()`), and the `MERGE` then
  matches other rows or no rows, without an error.
- **MySQL staging:** ``CREATE TEMPORARY TABLE <table>_<n> (__ord BIGINT NOT NULL
  AUTO_INCREMENT PRIMARY KEY[, UNIQUE (keys)]) SELECT <columns> FROM <target> LIMIT 0``
  copies type, charset, collation and NOT NULL of the target columns; the rows are
  inserted with the registered insert path (multi-row INSERT or `MySqlBulkCopy`);
  then one `UPDATE target AS d INNER JOIN staging AS s ON <keys> SET …`; the staging
  table is dropped also after an error. `__ord` satisfies `sql_require_primary_key=ON`.
  The `UPDATE` (and the `DELETE` of the upsert) carries the hint
  `/*+ SET_VAR(sql_safe_updates = 0) */` against error 1175 under `sql_safe_updates=ON`.
  MySQL supports the hint from 8.0.3 on; MariaDB and older MySQL versions do not, so
  there these statements can fail with error 1175 (not tested).
  Without a caller transaction the operation runs in its own transaction.
- **MySQL result:** the number of matched rows, also of unchanged rows; the provider
  always uses `UseAffectedRows=False`. `ArgumentException` when no non-key column is
  left to update.
- **MySQL duplicate keys in the input:** `UNIQUE (keys)` raises `MySqlException` 1062
  (with bulk copy: "… only n was/were inserted"). Not detected (a target row that
  several duplicates match is updated once and counted once; it gets the values of one
  of them, MySQL does not document which): a key with a NULL part,
  and a TEXT/BLOB/JSON key (no index is possible). A key wider than 3,072 bytes fails
  with error 1071.
- **MySQL XA:** inside a `TransactionScope` with `UseXaTransactions=true` (the
  MySqlConnector default) and the server default `xa_detach_on_prepare=ON`, MySQL
  rejects the staging table with error 4091; the operation throws
  `NotSupportedException` (inner `MySqlException`). Fix: `UseXaTransactions=false`,
  a `DbContext` transaction, or `xa_detach_on_prepare=OFF`.
- **MySQL staging name:** `ReusingTempTableNameProvider` names the staging table
  `<model table>_<n>` by default. The table override (`TableNameProvider`) changes
  only the target table. `TempTableOptions.TableNameProvider` (an
  `ITempTableNameProvider`) of `MySqlBulkUpdateOptions` and
  `MySqlBulkInsertOrUpdateOptions` sets the staging name, for example when the model
  table name holds a placeholder or is too long. The copy constructors copy it. No
  built-in provider returns a fixed name: implement `ITempTableNameProvider` with a
  lease whose `Dispose` does nothing. A name equal to the target table or to a table
  of the model (case-insensitive) throws `NotSupportedException` before the first
  statement of the operation, because a
  MySQL temporary table hides the table with the same name for the connection. Use a
  stable name: every new name is a new prepared `INSERT` on the connection, so a new
  name per call (GUID) can reach `max_prepared_stmt_count` (error 1461).
- **MySQL other limits:** when the override table or a model table is named exactly
  like the default staging table (`<model table>_<n>`, e.g. model tables `Orders` and
  `Orders_1`), the operation throws `NotSupportedException` before its first
  statement; fix with `TempTableOptions.TableNameProvider`. A very long name fails
  with error 1059; a
  default expression of a staged column that references an unstaged column fails
  with error 1054. When a table with the staging name already exists on the connection
  (for example a temp table with `DropTableOnDispose = false`), the `CREATE` fails with
  error 1050 and the operation does not drop that table. A table with a schema throws `NotSupportedException` while the
  provider option `SchemaBehavior` is `Throw` (the default). Not tested: MariaDB,
  MySQL below 8.0.19, GTID with statement-based binary logging, bulk copy into a table
  without insertable columns.
- The table override only changes the **target** table; column names are still
  resolved from the EF Core model, so the override target must have compatible
  columns.
- Override tables via `TableNameProvider` (`IBulkOperationTableNameProvider.GetTableName(IEntityType)`
  returning `BulkOperationTableName(Name, Schema)`). Built-in: `IBulkOperationTableNameProvider.Default`
  (model tables, the default of `TableNameProvider`), `ForRootEntity(tableName, schema)`
  (root only; throws when the operation reaches an owned type in a separate table),
  `ForRootEntityWithDefaultSchema(tableName)` (root only; fixed name, model schema; throws for
  temp table entities),
  `ForRootEntityWithDefaultName(schema)` (root only; model name, fixed schema; throws for temp
  table entities) and `Create(getTableName)` (calls the delegate for every entity type).
  A `null` schema means the database default, not the model schema.
- `TableName`/`Schema` are `[Obsolete]` (CS0618): root table only, a `null` part keeps the
  model value, throw when the operation reaches an owned type in a separate table. Setting
  `TableName`/`Schema` replaces `TableNameProvider`, setting `TableNameProvider` clears
  them, and the last assignment wins. Replace `TableName = "X"` by
  `ForRootEntityWithDefaultSchema("X")`, `Schema = "s"` by `ForRootEntityWithDefaultName("s")`
  and both by `ForRootEntity("X", "s")`; `ForRootEntity("X")` drops the model schema.
  `TableName` alone on a temp table entity uses `entityType.GetSchema()`, but
  `ForRootEntityWithDefaultSchema` throws for it; use `ForRootEntity(tableName, schema)` there.
- **Transactions:** On SQL Server and PostgreSQL no transaction is added by the library;
  the target table is changed by one statement (see the `MERGE` bullet for SQL Server).
  SQLite runs the whole operation, including the owned tables, in its own transaction
  when the `DbContext` has no current transaction, and an error rolls this transaction
  back; inside a transaction of the caller, the written rows stay until the caller
  rolls back. MySQL starts its own transaction when the caller has none.
- Complex types (`ComplexProperty`, class or struct, nested allowed), also
  nullable (optional) ones, are written like `SaveChanges`: a `null` value writes
  NULL into every member column, and the discriminator column of
  `HasDiscriminator()` gets the discriminator value (NULL for `null`). A required
  class complex property that is `null` on the entity writes NULL, and the
  database rejects it for NOT NULL columns.
- **Owned entity types** (verified by tests per provider):
  - SQL Server / PostgreSQL: not supported for any owned kind (inlined, separate
    `OwnsOne`, `OwnsMany`). Throws `NotSupportedException` ("Temp tables don't support
    owned entities.") before the target table is written.
  - MySQL: not supported for any owned kind. Throws `NotSupportedException` before the
    first statement: "MySQL bulk update and upsert do not support owned entities mapped
    to separate tables." or "Temp tables don't support owned entities." (inlined).
  - SQLite: inlined `OwnsOne`, separate `OwnsOne` and `OwnsMany` are updated (owned rows
    by their primary key; owned entities must be tracked, e.g. loaded with the owner).
    The root table needs at least one column besides the key, otherwise the generated
    `UPDATE` has an empty `SET` and fails with a syntax error.
  Shadow property values are read through `ctx.Entry(entity)` of the `DbContext` that
  runs the operation; the entity does not have to be added or attached (except the
  owner of an owned type in a separate table, see
  `DbContext-Lifetime-and-Change-Tracking.md`).
  **Workaround:** update the owned/mapped columns separately with EF Core's native
  `ExecuteUpdateAsync` (a single-table set-based update), or restructure the model
  so those columns are regular scalar properties rather than an owned type.
- To update from a server-side query instead of in-memory data (e.g. set target
  columns from a joined source set), use **`DbSet<T>.BulkUpdateAsync(IQueryable source, …)`**
  — a different API — see `Bulk-Update-from-Query.md`.
- **Table-per-hierarchy (TPH)** (all providers): column union, type of a row and cast
  members as in `Bulk-Insert.md`. Update rules:
  - A row whose type is not a concrete type of `T` throws `InvalidOperationException`.
    SQL Server, PostgreSQL and MySQL fill the staging temp table first, so the target
    table is unchanged. SQLite writes the target rows one after another: the rows before
    the invalid row are written; its own transaction rolls them back, a caller
    transaction keeps them until the caller rolls back.
  - A full update sets all columns of the union except keys and discriminator. In a
    full and a partial update, a column that the type of a row does not have is set
    to NULL.
  - The discriminator is never updated (EF Core: read-only after save).
    `PropertiesToUpdate` that includes a CLR discriminator throws
    `InvalidOperationException` ("… is the discriminator. It is read-only after it has
    been saved …"). `Exclude` of a CLR discriminator has no effect.
  - A member in `KeyProperties`/`propertiesToMatchOn` must be declared on `T` or a base
    type of `T`; it also works through a cast (`s => ((Circle)s).Id`) or a `MemberInfo`
    of a derived type, an unmapped subclass or a proxy type. A member declared on a
    derived type throws `NotSupportedException` ("… cannot be used as a key property …").
  - The type of the existing row is not checked. An entity with another type than its
    row keeps the old discriminator, and the columns are written as above; the caller
    is responsible for passing the type of the existing row.
  - Owned types of the base types of `T` take part: an update through a derived `T`
    with an owned type on a base type throws `NotSupportedException` on SQL Server,
    PostgreSQL and MySQL (SQL Server, PostgreSQL: "Temp tables don't support owned entities."; MySQL: "MySQL bulk update and upsert do not support owned entities mapped to separate tables." for a
    separate table, "Temp tables don't support owned entities." for an inlined owned type); SQLite updates
    them. An owned type declared on a derived type throws `NotSupportedException` on all
    providers before the first statement.
  - Only TPH is supported; TPT and TPC have no special handling and no check.
