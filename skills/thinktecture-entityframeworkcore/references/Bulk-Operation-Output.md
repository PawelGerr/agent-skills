# Bulk Operation Output (return the affected rows of bulk update and upsert)

The entity-based `BulkUpdateAsync` and `BulkInsertOrUpdateAsync` can return the rows
that they changed. Pass a projection `output`; the method then returns
`Task<List<TResult>>` with **one result per affected row** instead of `Task<int>`.
All four providers: **SQL Server** (`OUTPUT ... INTO @MergeOutput` of the `MERGE`
plus `SELECT`), **PostgreSQL** (`RETURNING`), **MySQL** (an extra
`SELECT ... FOR SHARE OF d` in the same transaction), **SQLite** (`RETURNING` on the
statement of each entity). The overloads without `output` have no additional cost.
Since 10.6.0 (EF Core 10) and 11.0.0 (EF Core 11).

Use it to read values that the database produced: identity values of inserted rows,
computed columns, `rowversion`; on SQL Server also the values before the operation
and the action per row.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`
(otherwise EF Core throws `InvalidOperationException`).
**Namespace:** `using Thinktecture;`

## API

```csharp
// provider-independent (BulkOperationsDbContextExtensions)
Task<List<TResult>> BulkUpdateAsync<T, TResult>(
   this DbContext ctx,
   IEnumerable<T> entities,
   IBulkUpdateOptions options,                                  // required
   Expression<Func<BulkOperationOutput<T>, TResult>> output,
   CancellationToken cancellationToken = default) where T : class;

Task<List<TResult>> BulkInsertOrUpdateAsync<T, TResult>(
   this DbContext ctx,
   IEnumerable<T> entities,
   IBulkInsertOrUpdateOptions options,                          // required
   Expression<Func<BulkOperationOutput<T>, TResult>> output,
   CancellationToken cancellationToken = default) where T : class;

// SQL Server only (SqlServerBulkOperationsDbContextExtensions)
Task<List<TResult>> BulkUpdateAsync<T, TResult>(this DbContext ctx, IEnumerable<T> entities,
   SqlServerBulkUpdateOptions options, Expression<Func<SqlServerMergeOutput<T>, TResult>> output,
   CancellationToken cancellationToken = default) where T : class;
Task<List<TResult>> BulkInsertOrUpdateAsync<T, TResult>(this DbContext ctx, IEnumerable<T> entities,
   SqlServerBulkInsertOrUpdateOptions options, Expression<Func<SqlServerMergeOutput<T>, TResult>> output,
   CancellationToken cancellationToken = default) where T : class;
```

- `BulkOperationOutput<T>.New` = the row after the operation.
- `SqlServerMergeOutput<T> : BulkOperationOutput<T>` adds `Old` (`deleted.*`, `T?`,
  `null` for an inserted row, never `null` in `BulkUpdateAsync`) and `Action`
  (`$action`: `SqlServerMergeAction.Insert` or `Update`).
- On SQL Server the **static type of the options** selects the overload:
  `SqlServerBulkUpdateOptions`/`SqlServerBulkInsertOrUpdateOptions` select the SQL
  Server overload (always returns `$action`); options typed as
  `IBulkUpdateOptions`/`IBulkInsertOrUpdateOptions` select the provider-independent
  overload (no `$action`, no `deleted.*`; the row is a plain `BulkOperationOutput<T>`,
  so a cast to `SqlServerMergeOutput<T>` fails).
- Options of another provider are converted, as in the overloads without `output`.

## Examples

```csharp
// PostgreSQL: NpgsqlBulkUpdateOptions, MySQL: MySqlBulkUpdateOptions, SQLite: SqliteBulkUpdateOptions
IBulkUpdateOptions updateOptions = new SqlServerBulkUpdateOptions();
var updated = await ctx.BulkUpdateAsync(customers, updateOptions, row => new { row.New.Id, row.New.Name });

// PostgreSQL: NpgsqlBulkInsertOrUpdateOptions, MySQL: MySqlBulkInsertOrUpdateOptions, SQLite: SqliteBulkInsertOrUpdateOptions
IBulkInsertOrUpdateOptions upsertOptions = new SqlServerBulkInsertOrUpdateOptions();
var upserted = await ctx.BulkInsertOrUpdateAsync(customers, upsertOptions, row => new { row.New.Id, row.New.Name });

// SQL Server: values before the operation and the action
var merged = await ctx.BulkInsertOrUpdateAsync(customers,
                                               new SqlServerBulkInsertOrUpdateOptions(),
                                               row => new { row.New.Id, OldName = row.Old == null ? null : row.Old.Name, row.Action });
```

### Generated SQL (`Customer { Guid Id; string Name }`, table `Customers`; temp table fill not shown)

```sql
-- SQL Server, provider-independent upsert (update: same without WHEN NOT MATCHED)
DECLARE @MergeOutput TABLE ([i1] uniqueidentifier NULL, [i2] nvarchar(max) NULL);
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
WHEN NOT MATCHED THEN
	INSERT ([Id], [Name])
	VALUES (s.[Id], s.[Name])
OUTPUT inserted.[Id], inserted.[Name] INTO @MergeOutput ([i1], [i2]);
SELECT [i1], [i2] FROM @MergeOutput;

-- SQL Server overload with Old and Action:
-- DECLARE @MergeOutput TABLE ([Action] nvarchar(10) NOT NULL, [i1] uniqueidentifier NULL, [d2] nvarchar(max) NULL);
-- OUTPUT $action, inserted.[Id], deleted.[Name] INTO @MergeOutput ([Action], [i1], [d2]);

-- PostgreSQL
UPDATE "Customers" AS d
SET "Name" = s."Name"
FROM "Customers_1" AS s
WHERE (d."Id" = s."Id")
RETURNING d."Id", d."Name";

INSERT INTO "Customers" ("Id", "Name")
SELECT "Id", "Name" FROM "Customers_1"
ON CONFLICT ("Id") DO UPDATE SET "Name" = EXCLUDED."Name"
RETURNING "Id", "Name";

-- MySQL upsert (update: the UPDATE and the first SELECT only)
UPDATE /*+ SET_VAR(sql_safe_updates = 0) */ `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` SET d.`Name` = s.`Name`;
SELECT d.`Id`, d.`Name` FROM `Customers` AS d WHERE EXISTS (SELECT 1 FROM `Customers_1` AS s WHERE d.`Id` = s.`Id`) FOR SHARE OF d;
DELETE /*+ SET_VAR(sql_safe_updates = 0) */ s FROM `Customers_1` AS s INNER JOIN `Customers` AS d ON d.`Id` = s.`Id`;
INSERT INTO `Customers` (`Id`, `Name`) SELECT s.`Id`, s.`Name` FROM `Customers_1` AS s ORDER BY s.`__ord`;
SELECT d.`Id`, d.`Name` FROM `Customers` AS d WHERE EXISTS (SELECT 1 FROM `Customers_1` AS s WHERE d.`Id` = s.`Id`) FOR SHARE OF d;

-- SQLite, one statement per entity
UPDATE "Customers"
SET "Name" = $p1 WHERE ("Id" = $p0)
RETURNING "Id", "Name";

INSERT INTO "Customers"("Id", "Name")
VALUES ($p0, $p1)
	ON CONFLICT("Id") DO
	UPDATE SET "Name" = $p1 WHERE ("Id" = $p0)
RETURNING "Id", "Name";
```

MySQL upsert: the first `SELECT` (updated rows) runs before the `DELETE`, which removes
the staging rows of the updated rows; the second `SELECT` returns the inserted rows.
When no column is left to update, the `UPDATE` and the first `SELECT` are skipped.

## The projection

- **Columns:** analyzed before the operation. Each member of `New` (SQL Server also
  `Old`) that the projection reads becomes a returned column; the other properties
  keep their default values.
- **Client code:** after the column selection the projection is compiled
  (`output.Compile()` per call) and runs on the client for every row; any code that
  an expression tree allows, not translated to SQL.
- **Whole entity:** `row.New` used as a value (`row => row.New`, a cast
  `(Derived)row.New`, `Map(row.New)`) or the row itself (`row => row`,
  `row => Map(row)`) loads **all** columns, because the library cannot look into
  called code.
- **No member** (`_ => 1`): still one result per row; the first primary key column
  is returned (keyless entity type: the first mapped property; a shadow key is read
  and discarded). This includes the provider-independent overload on SQL Server; the
  SQL Server-specific overloads (`SqlServerMergeOutput<T>`) return only `$action`.
- **Allowed members:** only scalar properties mapped to a column of the table. A
  navigation or another member throws `NotSupportedException` ("'…' is not a scalar
  property of the entity '…' that is mapped to a column of table '…'. Only such
  properties can be selected from the returned row.") **before the first statement**
  (nothing is written), also next to a whole entity.
- **Never use the `DbContext` inside the projection** (all providers). SQL Server,
  PostgreSQL, MySQL: the projection runs inside the critical section of the
  concurrency detector, so a context call throws `InvalidOperationException` when
  thread safety checks are enabled; with the checks disabled the data reader is still
  open on the connection. SQLite: the reader of the executor's `SqliteCommand` is
  open (not tested). Return plain values and use the context after the call.
- **`Old` (SQL Server):** check with `row.Old == null` / `row.Old != null` (reads no
  column; `$action` decides). Guard members in an upsert:
  `row.Old == null ? null : row.Old.Name`. `?.` (CS8072) and `is null` (CS8122) do not
  compile in an expression tree. `row.Old.Name` without a guard throws
  `NullReferenceException` for an inserted row **after the write**. `row.Old is T`,
  `row.Old ?? x` and `ReferenceEquals(row.Old, null)` load the whole `Old` entity.

## Result

- One result per affected row, not per input entity; a bulk update entity without
  a matching row gives no result. Empty input returns an empty list.
- Order undefined on every provider (not the input order).
- No correlation to the input entity: project the match-on properties (primary key
  or `KeyProperties`) and join the results with the input by them.
- `New` = row after the operation, including generated values (identity). Triggers:
  see below.
- Rows of owned entities are not returned (the `int` overloads count them).
- Insert-only upsert (`PropertiesToUpdate = IEntityPropertiesProvider.Empty`, an
  update set with key columns only, PostgreSQL `ConflictDoNothing = true`) returns
  only the inserted rows; this is the way to insert with output and skip existing
  rows.
- An upsert with default options used as "insert with output" overwrites existing
  rows.

## Whole entity

- Contains the non-shadow scalar properties of `T`, its base types and derived types
  that are mapped to a column of the table. Separately mapped owned types, shadow
  properties and navigations are not loaded.
- An entity with a complex property, or with an owned type stored in the same table
  (compared by `StoreObjectIdentifier`), throws `NotSupportedException` before the
  first statement. Select scalar properties instead; members of complex properties
  and owned types cannot be selected.
- Created with a parameterless constructor of any visibility, otherwise without a
  constructor call (field initializers do not run). Properties are written like EF
  Core's materializer (default `PreferField` writes the backing field). Value
  converters are applied. A database NULL resets the property.
- The returned entities are new instances; the `DbContext` does not track them and
  no tracked entity changes its state.

## TPH

- Member projection: no discriminator is read; the entity is `T`, or the first
  concrete derived type of an abstract `T`.
- Whole entity of a type with derived types (also a cast
  `((Circle)row.New).Radius`): the discriminator column is returned and selects the
  type; columns of properties that the type does not have are not set.
- Discriminator NULL or of no concrete type of the hierarchy of `T` (e.g. a sibling
  row matched by key): the entity is created as `T`. Abstract `T`:
  `InvalidOperationException` **after the write**.

## MySQL specifics

- Extra statement in the same transaction (own transaction without a caller
  transaction): `SELECT d.<cols> FROM <target> AS d WHERE EXISTS (SELECT 1 FROM
  <staging> AS s WHERE <keys>) FOR SHARE OF d` (keys `=`, nullable keys `<=>`).
- Locking read: returns the latest committed version, not the `REPEATABLE READ`
  snapshot; the rows are already locked by the `UPDATE`/`INSERT`. Under
  `READ COMMITTED` a row that another transaction inserted with a staged key between
  the statements can be returned. When the plan scans the target (e.g. no index on
  the target key columns), every scanned row is locked (until the end of a
  `REPEATABLE READ` transaction; not tested).
- **Upsert key:** every staging key column must be inserted and must not be
  store-generated (AUTO_INCREMENT), otherwise `NotSupportedException` ("MySQL cannot
  return the rows of an upsert whose key column … is generated by the database
  (AUTO_INCREMENT) or is not inserted, …") before the first statement. Reason:
  `LAST_INSERT_ID()` is not reliable for a multi-row `INSERT … SELECT` with
  `innodb_autoinc_lock_mode = 2`. Fix: match on another key that the upsert inserts
  (`KeyProperties`, e.g. a unique name); the result then contains the generated id.
  Bulk update has no such limit.
- A `BEFORE INSERT` or `BEFORE UPDATE` trigger that changes a key column hides the
  written row from the `SELECT` after the write.
- `FOR SHARE OF` needs MySQL 8.0.1 or newer. MariaDB supports only
  `LOCK IN SHARE MODE`, so the output overloads fail there with a syntax error (MariaDB
  is not tested).

```csharp
var options = new MySqlBulkInsertOrUpdateOptions
{
   KeyProperties = IEntityPropertiesProvider.Include<Product>(p => p.Name) // "Id" is AUTO_INCREMENT
};
var result = await ctx.BulkInsertOrUpdateAsync(products, options, row => new { row.New.Id, row.New.Name });
```

## SQL Server specifics

- `OUTPUT ... INTO @MergeOutput`, because SQL Server rejects `OUTPUT` without `INTO`
  when the target has an enabled trigger.
- The table variable declares `COLLATE` per string column from the EF Core model only;
  a collation of a `TableNameProvider` table that the model does not know is not
  applied (a table variable uses the database collation).
- A computed column that uses a function without `SCHEMABINDING` cannot be returned:
  "Column 'inserted.X' cannot be referenced in the OUTPUT clause because the column
  definition contains a subquery or references a function that performs user or
  system data access". Applies to a member projection and to a whole entity; leave
  the column out of the projection (not tested).
- A statement that writes into a table variable runs without a parallel plan; only
  the output overloads pay this (not tested).
- `rowversion` is declared as `binary(8)` and returned.

## Triggers

The returned row is not guaranteed to be the final row: SQL Server `OUTPUT` is taken
before `AFTER` triggers and does not reflect `INSTEAD OF` triggers; PostgreSQL
`RETURNING` contains only `BEFORE`-trigger changes; SQLite `RETURNING` does not
reflect `AFTER` triggers; the MySQL `SELECT` reads the final row (not tested). A SQL
Server trigger that returns a result set (server option
`disallow results from triggers` = 0) sends it before the `SELECT` from
`@MergeOutput`, so reading fails or maps the values of the trigger result set, after
the write (not tested).

## Duplicate keys in the input

- SQL Server: two entities that match the same row fail the `MERGE` with error 8672;
  nothing is returned and the row keeps its values (other cases:
  `Bulk-Insert-or-Update.md`, "SQL Server `MERGE`").
- PostgreSQL: the upsert fails with error 21000 (nothing written or returned); the
  bulk update updates the row once and returns it once.
- MySQL: the staging index rejects most duplicates (error 1062, see
  `Bulk-Update.md`, "MySQL duplicate keys"); for accepted duplicates each affected
  row is returned once.
- SQLite: one statement per entity in input order, so one result per entity, each
  with the values of its own statement.

## Errors and transactions

When the projection throws (after the write): SQL Server and PostgreSQL keep the rows
(no library transaction; the writing statement commits on its own). MySQL and SQLite
roll back their own transaction. Inside a caller transaction the rows stay in that
transaction on every provider.

## Not supported

- `BulkInsertAsync` has no output overload (`SqlBulkCopy`, COPY, multi-row INSERT or
  `MySqlBulkCopy`, SQLite INSERT). Use the insert-only upsert with output.
- No write-back of generated values into the input entities; return them through the
  projection.
- No correlation to the input; project the match-on properties.
- A custom `IBulkUpdateExecutor`/`IBulkInsertOrUpdateExecutor` without the output
  overload throws `NotSupportedException` ("The registered '…' of type '…' cannot
  return the rows of a bulk update." / "… bulk insert-or-update.") from the default
  interface method; implement `BulkUpdateAsync<T, TResult>` /
  `BulkInsertOrUpdateAsync<T, TResult>`. The SQL Server-specific overloads
  (`SqlServerMergeOutput<T>`) resolve `SqlServerBulkOperationExecutor` directly, so a
  replaced or decorated executor is not used by them.
