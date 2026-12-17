# Bulk Insert-or-Update / Upsert (from in-memory entities)

Insert rows that do not exist yet and update the rows that exist, in one operation.
SQL Server, PostgreSQL and MySQL stage the collection in a temp table; SQLite writes
the target directly. **SQL Server** uses a `MERGE`, **PostgreSQL** uses
`INSERT … ON CONFLICT … DO UPDATE`, **MySQL** uses `UPDATE … JOIN`, `DELETE` and
`INSERT … SELECT` over a staging temp table, **SQLite** uses
`INSERT … ON CONFLICT(<keys>) DO UPDATE` statements (`DO NOTHING` when no column is
left to update). Returns the number of affected rows (inserted + updated). Owned entity
types: only inlined ones, and only on SQLite (see the notes below).

> This page is for upserting a collection you already hold in memory
> (`List<T>`, array, …). For a pure insert use `Bulk-Insert.md`; for a pure
> update use `Bulk-Update.md`. To update rows from a server-side LINQ query, see
> `Bulk-Update-from-Query.md`.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`.
**Namespace:** `using Thinktecture;`

## API

The method is on `DbContext` and is the **same for every provider**:

```csharp
Task<int> BulkInsertOrUpdateAsync<T>(
   this DbContext ctx,
   IEnumerable<T> entities,
   Expression<Func<T, object?>>? propertiesToInsert = null,
   Expression<Func<T, object?>>? propertiesToUpdate = null,
   Expression<Func<T, object?>>? propertiesToMatchOn = null,
   CancellationToken cancellationToken = default) where T : class;

Task<int> BulkInsertOrUpdateAsync<T>(
   this DbContext ctx,
   IEnumerable<T> entities,
   IBulkInsertOrUpdateOptions options,
   CancellationToken cancellationToken = default) where T : class;
```

- `propertiesToInsert` — columns written for **new** rows. `null` ⇒ all properties.
- `propertiesToUpdate` — columns written for **existing** rows. `null` ⇒ all
  properties. Pass `IEntityPropertiesProvider.Empty` (options only) to skip the
  UPDATE entirely (insert-only / "do nothing on conflict").
- `propertiesToMatchOn` — the **match key** that decides insert-vs-update. `null`
  ⇒ the entity's primary key. In the options object this is `KeyProperties`.

Only the **options type** differs per provider (all implement
`IBulkInsertOrUpdateOptions`, which exposes `PropertiesToInsert`,
`PropertiesToUpdate`, `KeyProperties`, `TableNameProvider`, obsolete `TableName`/`Schema`):

| Provider | Options type | Notable extra properties |
|----------|--------------|--------------------------|
| SQL Server | `SqlServerBulkInsertOrUpdateOptions` | `MergeTableHints`, `TempTableOptions` (`BatchSize`, `EnableStreaming`, `BulkCopyTimeout`, `SqlBulkCopyOptions`) |
| PostgreSQL | `NpgsqlBulkInsertOrUpdateOptions` | `ConflictDoNothing`, `TempTableOptions` |
| MySQL | `MySqlBulkInsertOrUpdateOptions` | `CommandTimeout`, `MaxParametersPerStatement` (fill of the staging table), `TempTableOptions` (`TableNameProvider`: name of the staging table) |
| SQLite | `SqliteBulkInsertOrUpdateOptions` | `AutoIncrementBehavior` |

## Examples

### Simplest — upsert everything, match on the primary key

```csharp
using Thinktecture;

var products = new List<Product>
{
   new() { Id = 1, Name = "Widget", Price = 19.99m },   // exists -> updated
   new() { Id = 2, Name = "Gadget", Price = 39.99m },   // new    -> inserted
};

int affected = await ctx.BulkInsertOrUpdateAsync(products);
```

### Select insert / update / match columns

```csharp
await ctx.BulkInsertOrUpdateAsync(
   products,
   propertiesToInsert: p => new { p.Id, p.Name, p.Price },
   propertiesToUpdate: p => p.Price,   // only Price refreshed on existing rows
   propertiesToMatchOn: p => p.Id);
```

### With provider options

```csharp
// SQL Server — subset of columns + match key, MERGE hints, temp-table tuning
await ctx.BulkInsertOrUpdateAsync(products, new SqlServerBulkInsertOrUpdateOptions
{
   PropertiesToInsert = IEntityPropertiesProvider.Include<Product>(p => new { p.Id, p.Name, p.Price }),
   PropertiesToUpdate = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties      = IEntityPropertiesProvider.Include<Product>(p => p.Id),
   MergeTableHints    = { SqlServerTableHintLimited.RowLock }, // HoldLock is in the list by default
   TempTableOptions   = { BatchSize = 5_000, EnableStreaming = true },
});

// PostgreSQL — INSERT ... ON CONFLICT DO UPDATE
await ctx.BulkInsertOrUpdateAsync(products, new NpgsqlBulkInsertOrUpdateOptions
{
   PropertiesToUpdate = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties      = IEntityPropertiesProvider.Include<Product>(p => p.Id),
});

// SQLite
await ctx.BulkInsertOrUpdateAsync(products, new SqliteBulkInsertOrUpdateOptions
{
   PropertiesToUpdate    = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties         = IEntityPropertiesProvider.Include<Product>(p => p.Id),
   AutoIncrementBehavior = SqliteAutoIncrementBehavior.KeepValueAsIs,
});

// MySQL — staging table + UPDATE ... JOIN, DELETE, INSERT ... SELECT
await ctx.BulkInsertOrUpdateAsync(products, new MySqlBulkInsertOrUpdateOptions
{
   PropertiesToUpdate = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties      = IEntityPropertiesProvider.Include<Product>(p => p.Id),
});
```

### Insert-only (skip the update on conflict)

Provide **zero** properties to update — the UPDATE part is skipped entirely, so
existing rows are left untouched and only new rows are inserted:

```csharp
await ctx.BulkInsertOrUpdateAsync(products, new SqlServerBulkInsertOrUpdateOptions
{
   PropertiesToUpdate = IEntityPropertiesProvider.Empty,
});
```

This is the `INSERT … ON CONFLICT DO NOTHING` of the library for an in-memory
collection: new keys are inserted, existing keys are skipped without an error, and
the result is the number of inserted rows. The plain `BulkInsertAsync` does not skip
existing keys. SQL Server: `MERGE` without `WHEN MATCHED`. PostgreSQL and SQLite:
`ON CONFLICT (<keys>) DO NOTHING`, which needs a unique index or constraint on the
key columns (PostgreSQL error 42P10 otherwise). MySQL: the `UPDATE` is skipped.
An update set with only key columns counts as empty, so an entity that has only key
columns (e.g. a many-to-many join entity) is inserted only. Before 10.6.0, PostgreSQL
rejected an empty update set with error 42601; use `ConflictDoNothing` there.

On PostgreSQL the dedicated `ConflictDoNothing` flag does the same via
`ON CONFLICT … DO NOTHING` and ignores `PropertiesToUpdate`:

```csharp
await ctx.BulkInsertOrUpdateAsync(products, new NpgsqlBulkInsertOrUpdateOptions
{
   ConflictDoNothing = true,   // silently skip conflicting rows instead of updating
});
```

### Override the target table

```csharp
await ctx.BulkInsertOrUpdateAsync(products, new SqlServerBulkInsertOrUpdateOptions
{
   TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchivedProducts", "archive"),
});
```

Bulk upsert writes the **root** table only (owned types in separate tables are not
supported, see the notes below), so `ForRootEntity` covers the table override.
`IBulkOperationTableNameProvider.Create(getTableName)` and a custom
`IBulkOperationTableNameProvider` work as well; they are called for the root entity type.

### Return the affected rows

```csharp
// PostgreSQL: NpgsqlBulkInsertOrUpdateOptions, MySQL: MySqlBulkInsertOrUpdateOptions, SQLite: SqliteBulkInsertOrUpdateOptions
IBulkInsertOrUpdateOptions options = new SqlServerBulkInsertOrUpdateOptions();

// Task<List<TResult>>: one result per inserted or updated row
var upserted = await ctx.BulkInsertOrUpdateAsync(customers, options, row => new { row.New.Id, row.New.FirstName });

// SQL Server overload (options typed as SqlServerBulkInsertOrUpdateOptions): Old is null for an inserted row
var merged = await ctx.BulkInsertOrUpdateAsync(customers, new SqlServerBulkInsertOrUpdateOptions(),
                                               row => new { row.New.Id, OldName = row.Old == null ? null : row.Old.FirstName, row.Action });
```

All four providers. An insert-only upsert (`PropertiesToUpdate =
IEntityPropertiesProvider.Empty`, PostgreSQL `ConflictDoNothing`) returns only the
inserted rows. MySQL: every key column of an upsert with output must be inserted and
must not be AUTO_INCREMENT, otherwise `NotSupportedException` before the first
statement; match on another key (`KeyProperties`) to get generated ids back.
`row.RowNumber` is the zero-based position of the input entity, e.g. to assign generated
ids; on PostgreSQL and MySQL the upsert key must then be inserted and not nullable. SQL
Server: the model must declare the triggers of the table (`HasTrigger`), otherwise error
334.
Generated SQL, rules and limits: `Bulk-Operation-Output.md`.

### Table-per-hierarchy (TPH) entities

Overview of all operations with inheritance: `Entity-Inheritance.md`.

```csharp
// Circle : Shape and Rectangle : Shape, one table "Shapes" with a discriminator
List<Shape> shapes =
[
   new Circle { Id = existingCircleId, Name = "c1", Radius = 5 },
   new Rectangle { Id = Guid.NewGuid(), Name = "r1", Width = 6, Height = 7 },
];

// insert part writes the discriminator, update part never sets it
await ctx.BulkInsertOrUpdateAsync(shapes);
await ctx.BulkInsertOrUpdateAsync(shapes,
                                  propertiesToInsert: s => new { s.Id, s.Name, ((Circle)s).Radius,
                                                                 ((Rectangle)s).Width, ((Rectangle)s).Height },
                                  propertiesToUpdate: s => ((Circle)s).Radius);
```

## Notes & pitfalls

- **PostgreSQL system columns** (`xmin` through `[Timestamp] uint`/`IsRowVersion()`, `tableoid`)
  are not written and are not used as a concurrency token: an entity with an outdated
  value overwrites the row without an exception. Use `SaveChanges` for the check.
- **Enable the feature** (`AddBulkOperationSupport()`), or the method throws at
  runtime.
- The **match key** decides insert vs. update: `propertiesToMatchOn` on the
  convenience overload, `KeyProperties` on the options object. `null`/unset ⇒ the
  entity's primary key.
- `PropertiesToInsert` and `PropertiesToUpdate` are independent — list the insert
  columns and the (typically smaller) set of columns to refresh on existing rows
  separately. Use `IEntityPropertiesProvider.Exclude<T>(…)` to keep all but a few.
- **Insert-only:** set `PropertiesToUpdate = IEntityPropertiesProvider.Empty`
  (all providers) or `ConflictDoNothing = true` (PostgreSQL only).
- The mechanism differs by provider: SQL Server `MERGE` (entities staged in a temp
  table), PostgreSQL `INSERT … ON CONFLICT … DO UPDATE`, MySQL three statements
  over a staging temp table, SQLite `INSERT … ON CONFLICT(<keys>) DO UPDATE`
  statements (`DO NOTHING` when no column is left to update). The return value is
  the total affected rows (inserted + updated).
- **MySQL statements:** the staging table is built like in `Bulk-Update.md`. Then
  (1) `UPDATE target AS d INNER JOIN staging AS s ON <keys> SET …` (skipped when no
  column is left to update), (2) `DELETE s FROM staging AS s INNER JOIN target AS d
  ON <keys>`, (3) `INSERT INTO target (…) SELECT … FROM staging AS s ORDER BY
  s.__ord`. The return value is the matched rows of (1) plus the inserted rows of (3).
  The input order is kept, because InnoDB checks foreign keys row by row, so a parent
  before its child works. Without a caller transaction the operation runs in its own
  transaction.
- **MySQL default update set:** with `PropertiesToUpdate = null`, all properties except
  the key properties and the primary key are updated (a deliberate difference to
  PostgreSQL, which sets the primary key column when `KeyProperties` is another key).
  An explicit `PropertiesToUpdate` may update the primary key when it is not a key
  property of the operation.
- **MySQL keys:** the key columns need no unique index in the target table; the rows are
  matched by a join, like a `MERGE` on SQL Server.
- **MySQL generated keys:** several new rows with an `AUTO_INCREMENT` key value 0 get
  generated ids. For such a key the staging table has no key index, so duplicate ids
  in the input are not detected there: duplicates of an existing id update that row once,
  duplicates of a new id other than 0 fail with error 1062 at the target key. Other
  duplicate keys raise `MySqlException` 1062, except for a key with a NULL part or a
  TEXT/BLOB/JSON key (see `Bulk-Update.md`). Duplicates with a NULL key part that match
  an existing row update it once; those that match no row are all inserted when the
  target indexes allow it. A row that several duplicates update gets the values of one
  of them (MySQL does not document which) and is counted once in the result.
- **MySQL limits:** an existing row that is updated to reference a new row of the same
  input fails with error 1452 (the UPDATE runs before the INSERT); a concurrent insert
  of the same key between UPDATE and INSERT fails with error 1062; when the INSERT
  fails inside a caller transaction, the UPDATE stays in that transaction. XA
  transactions, schemas and owned types behave like in `Bulk-Update.md`.
- The table override only changes the **target** table; column names are still
  resolved from the EF Core model.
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
  SQLite runs the whole operation in its own transaction when the `DbContext` has no
  current transaction, and an error rolls this transaction back; inside a transaction
  of the caller, the written rows stay until the caller rolls back. MySQL starts its
  own transaction when the caller has none.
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
  - SQLite: inlined `OwnsOne` works. Separate `OwnsOne` and `OwnsMany` throw
    `NotSupportedException` ("The owned type property '…' is selected for bulk-insert-or-update but
    there are no properties for performing the update.") before the target table is
    written.
  Shadow property values are read through `ctx.Entry(entity)` of the `DbContext` that
  runs the operation; the entity does not have to be added or attached
  (`DbContext-Lifetime-and-Change-Tracking.md`).
  **Workaround:** bulk **insert** supports owned types, so for an upsert split the
  work — `BulkInsertAsync` the new rows and update existing rows' owned columns via
  EF Core's native `ExecuteUpdateAsync` — or restructure the owned type into scalar
  properties.
- **Table-per-hierarchy (TPH)** (all providers): the insert part follows
  `Bulk-Insert.md` (the discriminator is always written with the model value), the
  update part follows `Bulk-Update.md` (the discriminator is never set;
  `PropertiesToUpdate` that includes a CLR discriminator throws
  `InvalidOperationException`; `Exclude` of it has no effect for the update part). A
  shared column that `PropertiesToInsert` selects through one sibling and
  `PropertiesToUpdate` through the other appears once in every statement. Key members
  (`KeyProperties`/`propertiesToMatchOn`) follow the rule of `Bulk-Update.md`. The type of
  the existing row is not checked (caller responsibility). An upsert through a derived
  `T` with an owned type on a base type throws `NotSupportedException` on SQL Server,
  PostgreSQL and MySQL (SQL Server, PostgreSQL: "Temp tables don't support owned entities."; MySQL: "MySQL bulk update and upsert do not support owned entities mapped to separate tables." for a separate table, "Temp tables don't support owned entities." for an
  inlined owned type); SQLite writes the
  inlined owned type of the base type. An owned type
  declared on a derived type throws `NotSupportedException` on all providers. A row
  whose type is not a concrete type of `T` throws `InvalidOperationException`; SQL
  Server, PostgreSQL and MySQL fill the staging temp table first, so the target table
  is unchanged; SQLite has already written the earlier rows (its own transaction rolls
  them back, a caller transaction keeps them).
- **SQL Server `MERGE`:**
  - The entities are written into a temp table with `SqlBulkCopy`. Then one
    `MERGE INTO target WITH (HOLDLOCK) AS d USING #temp AS s ON (d.Key = s.Key)
    WHEN MATCHED THEN UPDATE SET … WHEN NOT MATCHED THEN INSERT (…) VALUES (…);`
    changes the target. The bulk update runs the same `MERGE` without the insert branch.
  - The return value is the row count of the `MERGE`: updated rows plus inserted rows.
    Generated values (for example identity values) are not written back into the
    entities. The output overloads return them (`Bulk-Operation-Output.md`).
  - `HOLDLOCK` is the default table hint: `MergeTableHints` already contains it, so add
    only other hints. `new SqlServerBulkInsertOrUpdateOptions(holdLockDuringMerge: false)`
    or `MergeTableHints.Remove(SqlServerTableHintLimited.HoldLock)` removes it. Options of
    another type that are passed to the SQL Server upsert are converted with `HOLDLOCK`,
    as for the bulk update; version 10.x converts them for the upsert without it. Adding `HoldLock` again emits the hint twice; SQL Server accepts it, but
    the entry is not needed.
  - Identity key: with the default column lists the `MERGE` throws `SqlException`
    "Cannot insert explicit value for identity column in table '…' when IDENTITY_INSERT
    is set to OFF.". Set `PropertiesToInsert` without the identity column, for example
    `IEntityPropertiesProvider.Include<Customer>(c => new { c.FirstName, c.LastName })`.
  - Key comparison: `d.[Key] = s.[Key]`. For a nullable key property the condition also
    matches two NULL values (`OR d.[Key] IS NULL AND s.[Key] IS NULL`), so an entity
    with a NULL key updates the rows whose key is NULL. When such a row exists, the
    entity is not inserted as a new row. The key columns need no unique index in the
    target table (the rows are matched by a join).
  - Duplicate keys in the input are not rejected, because the temp table has no primary
    key by default. Two entities that match the same row: SQL Server error 8672, the row
    keeps its values. Two new entities with the same primary key: error 2627 at the
    primary key of the target, no row is inserted. Two new entities with the same value
    of a non-unique key: both are inserted. One entity that matches several rows through
    a non-unique key: all matching rows are updated, nothing is inserted. When
    `TempTableOptions.PrimaryKeyCreation` creates a primary key on the key columns,
    duplicate keys in the input fail before the `MERGE` runs: when the temp table is
    filled or when its primary key is created. This includes several new entities with
    Id 0 for an identity key. Deduplicate the input by the key before the call.
  - Transactions: the library starts no transaction on SQL Server. `SqlBulkCopy` and the
    `MERGE` use the current transaction of the `DbContext`. Without a caller transaction
    only the single `MERGE` changes the target, and SQL Server executes it as one atomic
    statement. Bulk insert and upsert take part in an ambient `TransactionScope` created
    with `TransactionScopeAsyncFlowOption.Enabled`; a scope without `Complete()` rolls
    them back.
  - The upsert is one `MERGE`. A bulk update and a following bulk insert are
    two operations: the caller needs a transaction for atomicity and must split the list,
    because `BulkInsertAsync` does not skip existing keys.
- **SQL Server `TempTableOptions.SqlBulkCopyOptions`:** the default is `KeepIdentity`.
  Since 10.6.0 and 11.0.0 the library always adds `KeepIdentity` to the value, so the
  temp table keeps the key values of the entities, also with other flags (for example
  `SqlBulkCopyOptions.TableLock`). An older version uses the value as it is. The
  prerelease versions up to 10.6.0-beta05 and 11.0.0-beta03 use the value as it is as
  well. With such a version, keep the flag
  (`SqlBulkCopyOptions.KeepIdentity | SqlBulkCopyOptions.TableLock`), because without
  it SQL Server generates new values for a key column that is an identity column (for
  example an `int` key by convention, or `UseIdentityColumn()`), and the `MERGE` then
  matches other rows or no rows, without an error. With `PropertiesToInsert` without the
  identity column, an entity that matches no row is inserted, and the target table
  generates its identity value.
- **SQL Server, custom `IEntityPropertiesProvider` as `PropertiesToUpdate`, entity type
  without a discriminator:** the `MERGE` update set comes from its update list
  (`GetPropertiesForUpdate`), the staging temp table from the temp table lists
  (`GetPropertiesForTempTable`) of `PropertiesToInsert` and `PropertiesToUpdate`. When
  `PropertiesToInsert` is set and an update column is in neither temp table list, the
  `MERGE` fails with "Invalid column name" (without `PropertiesToInsert` the temp table
  has all columns). Return every update column also in the temp table and insert lists;
  the built-in `Include`/`Exclude` do this. TPH entity types are not affected.
