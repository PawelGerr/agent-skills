# Bulk Operation Output (return the affected rows of bulk update and upsert)

The entity-based `BulkUpdateAsync` and `BulkInsertOrUpdateAsync` can return the rows
that they changed. Pass a projection `output`; the method then returns
`Task<List<TResult>>` with **one result per affected row** instead of `Task<int>`.
All four providers: **SQL Server** (`OUTPUT` of the `MERGE`; `OUTPUT ... INTO
@MergeOutput` plus `SELECT` when the model declares a trigger), **PostgreSQL** (`RETURNING`), **MySQL** (an extra
`SELECT ... FOR SHARE OF d` in the same transaction), **SQLite** (`RETURNING` on the
statement of each entity). The overloads without `output` have no additional cost.
Since 10.6.0 (EF Core 10) and 11.0.0 (EF Core 11).

Use it to read values that the database produced: identity values of inserted rows,
computed columns, `rowversion`; on SQL Server also the values before the operation
and the action per row. `row.RowNumber` (zero-based input position) assigns a result
to its input entity.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`
(otherwise EF Core throws `InvalidOperationException`). With lazy-loading proxies, use
`AddBulkOperationSupport(configureTempTablesForPrimitiveTypes: false)`, otherwise the
model cannot be built.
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
- `BulkOperationOutput<T>.RowNumber` (`int`) = zero-based position of the input entity
  that wrote the row, in enumeration order. Loaded only when the projection reads it or
  uses the row itself (`row => row`, `row => Map(row)`).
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

### Assign generated ids to the input entities (all providers)

```csharp
// Product { int Id (generated); required string Name (unique index); decimal Price }
IBulkInsertOrUpdateOptions options = new SqlServerBulkInsertOrUpdateOptions   // or Npgsql…/MySql…/Sqlite…
{
   PropertiesToInsert = IEntityPropertiesProvider.Exclude<Product>(p => p.Id),
   PropertiesToUpdate = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties = IEntityPropertiesProvider.Include<Product>(p => p.Name)
};
var results = await ctx.BulkInsertOrUpdateAsync(products, options, row => new { row.RowNumber, row.New.Id });
foreach (var r in results) products[r.RowNumber].Id = r.Id;   // products: List<Product>
```

Key rule for `RowNumber` in an **upsert**: SQL Server, SQLite: any key, also the
generated id. PostgreSQL, MySQL: every key property must be inserted and must not be
nullable (e.g. an alternate key), so the generated id cannot be the key; otherwise
`NotSupportedException` before the first statement. Bulk update: any key on all
providers.

### Generated SQL (`Customer { Guid Id; string Name }`, table `Customers`; temp table fill not shown)

```sql
-- SQL Server, provider-independent upsert (update: same without WHEN NOT MATCHED)
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
WHEN NOT MATCHED THEN
	INSERT ([Id], [Name])
	VALUES (s.[Id], s.[Name])
OUTPUT inserted.[Id], inserted.[Name];
-- with RowNumber (temp table column [__ThinktectureRowNumber] int NULL):
-- OUTPUT inserted.[Id], inserted.[Name], s.[__ThinktectureRowNumber];
-- SQL Server overload with Old and Action:
-- OUTPUT $action, inserted.[Id], deleted.[Name];

-- SQL Server, the model declares a trigger (DECLARE before and SELECT after the MERGE, one batch)
-- DECLARE @MergeOutput TABLE ([i1] uniqueidentifier NULL, [i2] nvarchar(max) NULL);
-- OUTPUT inserted.[Id], inserted.[Name] INTO @MergeOutput ([i1], [i2]);
-- SELECT [i1], [i2] FROM @MergeOutput;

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

-- PostgreSQL with RowNumber: temp table column
-- "__ThinktectureRowNumber" integer GENERATED ALWAYS AS IDENTITY (START WITH 0 MINVALUE 0 CYCLE)
-- update: RETURNING d."Id", d."Name", s."__ThinktectureRowNumber";
-- upsert:
WITH "__ThinktectureBulkOperationOutput" ("r0", "r1", "k0") AS (
INSERT INTO "Customers" ("Id", "Name")
SELECT "Id", "Name" FROM "Customers_1"
ON CONFLICT ("Id") DO UPDATE SET "Name" = EXCLUDED."Name"
RETURNING "Id", "Name", "Id"
)
SELECT o."r0", o."r1", s."__ThinktectureRowNumber" FROM "__ThinktectureBulkOperationOutput" AS o LEFT JOIN "Customers_1" AS s ON (o."k0" = s."Id");

-- MySQL upsert (update: the UPDATE and the first SELECT only)
UPDATE /*+ SET_VAR(sql_safe_updates = 0) */ `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` SET d.`Name` = s.`Name`;
SELECT d.`Id`, d.`Name` FROM `Customers` AS d WHERE EXISTS (SELECT 1 FROM `Customers_1` AS s WHERE d.`Id` = s.`Id`) FOR SHARE OF d;
DELETE /*+ SET_VAR(sql_safe_updates = 0) */ s FROM `Customers_1` AS s INNER JOIN `Customers` AS d ON d.`Id` = s.`Id`;
INSERT INTO `Customers` (`Id`, `Name`) SELECT s.`Id`, s.`Name` FROM `Customers_1` AS s ORDER BY s.`__ord`;
SELECT d.`Id`, d.`Name` FROM `Customers` AS d WHERE EXISTS (SELECT 1 FROM `Customers_1` AS s WHERE d.`Id` = s.`Id`) FOR SHARE OF d;

-- MySQL with RowNumber: the first statement before the first write, and this form of each SELECT
SELECT `__ord` FROM `Customers_1` ORDER BY `__ord`;
SELECT d.`Id`, d.`Name`, s.`__ord` FROM `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` FOR SHARE OF d;

-- SQLite, one statement per entity (RowNumber does not change it)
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
  `Old`) that the projection reads becomes a returned column; constructor-bound
  properties are loaded as well; every other property has the default value of its
  type (see "Creation of the entity").
- **Client code:** after the column selection the projection is compiled
  (`output.Compile()` per call) and runs on the client for every row; any code that
  an expression tree allows, not translated to SQL.
- **Whole entity:** `row.New` used as a value (`row => row.New`, a cast
  `(Derived)row.New`, `Map(row.New)`) or the row itself (`row => row`,
  `row => Map(row)`) loads **all** columns, because the library cannot look into
  called code.
- **Whole row** (`row => row`, `row => Map(row)`) also loads `RowNumber` with its costs
  and limits (PostgreSQL upsert: the CTE form). Use `row => Map(row.New)` when the
  position is not needed.
- **No member of `New`** (`_ => 1`, `row => row.RowNumber`): still one result per row; the first primary key column
  is returned (keyless entity type: the first mapped property; a shadow key is read
  and discarded), plus the constructor-bound properties. This includes the provider-independent overload on SQL Server; the
  SQL Server-specific overloads (`SqlServerMergeOutput<T>`) return only `$action` (and
  the position when it is read).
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
- **`Old` (SQL Server):** check with `row.Old == null` / `row.Old != null` (`$action`
  decides; the check alone loads only the constructor-bound properties of `Old`). Guard members in an upsert:
  `row.Old == null ? null : row.Old.Name`. `?.` (CS8072) and `is null` (CS8122) do not
  compile in an expression tree. `row.Old.Name` without a guard throws
  `NullReferenceException` for an inserted row **after the write**. `row.Old is T`,
  `row.Old ?? x` and `ReferenceEquals(row.Old, null)` load the whole `Old` entity.

## Result

- One result per affected row, not per input entity; a bulk update entity without
  a matching row gives no result. Empty input returns an empty list.
- Order undefined on every provider (not the input order); sort by `RowNumber` for the
  input order.
- `RowNumber` assigns a result to its input entity; without it a result has no
  reference to the input.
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
  that are mapped to a column of the table, also indexer properties. Separately mapped
  owned types, shadow properties and navigations are not loaded (a constructor-bound
  shadow property is passed to the constructor).
- An entity with a complex property, or with an owned type stored in the same table
  (compared by `StoreObjectIdentifier`), throws `NotSupportedException` before the
  first statement. Select scalar properties instead; members of complex properties
  and owned types cannot be selected.
- The returned entities are new instances; the `DbContext` does not track them and
  no tracked entity changes its state.

### Creation of the entity (whole entity and member projection)

- EF Core's materializer creates the entity, as in a no-tracking query: the constructor
  of the entity type runs, value converters, `IMaterializationInterceptor` and proxies
  apply (proxies: not tested).
- Constructor-bound properties, also those of required complex types, are always loaded.
- An unread property has the default value of its type, so the value of a field
  initializer is replaced. Unread optional complex property: `null`; unread required
  complex property: an instance with default member values. A database NULL gives
  `null` or the default value of the type.
- Exceptions **after the write**: (1) a setter that rejects the default value of an
  unread property, with `PropertyAccessMode.Property` or without a backing field (the
  default access mode writes the backing field); (2) TPH: a validating constructor when
  the created type differs from the type of the row, because the columns of the created
  type are NULL (member projection: `T` or the first concrete derived type of an abstract
  `T`; whole entity: fallback to `T` for a sibling row or an unknown discriminator);
  (3) entity splitting: a constructor-bound property without a column in the table of the
  operation gets the default value.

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
- `RowNumber`: the sorted `__ord` values of the staging table are read once before the
  first write; the `SELECT` joins the staging table and returns `s.__ord`; the position
  is the rank of the value. `auto_increment_increment`/`auto_increment_offset` have no
  effect. Cost: one more statement, one BIGINT per input entity over the network, 8
  bytes per input entity in memory. The join returns one result per matching staging row,
  so duplicate TEXT/BLOB/JSON keys can give more results than affected rows (see
  "Duplicate keys in the input").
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
  An upsert with `RowNumber` also rejects a nullable key property. Bulk update has no
  limit for its key.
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

- **Triggers:** SQL Server rejects `OUTPUT` without `INTO` when the target has an enabled
  trigger (error 334, before a row is written). Declare the trigger in the model, as for
  `SaveChanges`: `ToTable(t => t.HasTrigger("TR_…"))`, or
  `ToTable(t => t.UseSqlOutputClause(false))`. The rows then go through the table variable
  `@MergeOutput`. Applies to the SQL Server overloads and to the provider-independent
  overloads, not to the `int` overloads. The declaration for the table of the entity in
  the model decides, also with a `TableNameProvider`; in a TPH hierarchy any entity type
  of the table can declare it.
- **Locks:** with direct `OUTPUT`, the `MERGE` of a large result runs, and holds its locks,
  until the client has read the rows; the projection runs during this time, so a slow
  projection blocks other connections longer. Fix: a fast projection, or the table
  variable through `ToTable(t => t.UseSqlOutputClause(false))`, whose `MERGE` is complete
  before the first row is read. A caller transaction holds the locks until its end in both
  forms (observed on SQL Server 2022).
- **Cancellation** while the rows are read (not tested): with the table variable the
  `MERGE` is complete and the rows stay written. With direct `OUTPUT` the outcome depends
  on the size of the result: a `MERGE` that still sends rows is aborted (no row written);
  a result that fits into the network buffers lets the `MERGE` complete first, so the
  rows stay written. Use a transaction when a defined result is needed.
- Table variable only: it declares `COLLATE` per string column from the EF Core model only;
  a collation of a `TableNameProvider` table that the model does not know is not
  applied (a table variable uses the database collation).
- A computed column that uses a function without `SCHEMABINDING` cannot be returned:
  "Column 'inserted.X' cannot be referenced in the OUTPUT clause because the column
  definition contains a subquery or references a function that performs user or
  system data access". Applies to a member projection and to a whole entity; leave
  the column out of the projection (does not help for a constructor-bound property, which
  is always loaded; not tested).
- A `MERGE` with an `OUTPUT` clause runs without a parallel plan, with and without the
  table variable (observed on SQL Server 2022); only the output overloads pay this.
- Table variable only: `rowversion` is declared as `binary(8)` and returned.

## Triggers

The returned row is not guaranteed to be the final row: SQL Server `OUTPUT` is taken
before `AFTER` triggers and does not reflect `INSTEAD OF` triggers; PostgreSQL
`RETURNING` contains only `BEFORE`-trigger changes; SQLite `RETURNING` does not
reflect `AFTER` triggers; the MySQL `SELECT` reads the final row (not tested). A SQL
Server trigger that returns a result set (server option
`disallow results from triggers` = 0) sends it before the `SELECT` from
`@MergeOutput`, so reading fails or maps the values of the trigger result set, after
the write (not tested).

PostgreSQL upsert with `RowNumber`: when a `BEFORE INSERT` trigger or the column type of
the target changes a key value, the returned row matches no input entity →
`InvalidOperationException` ("PostgreSQL returned a row of the upsert that matches no
input entity by its key, …") **after the write**; the rows stay written.

## Duplicate keys in the input

- SQL Server: two entities that match the same row fail the `MERGE` with error 8672;
  nothing is returned and the row keeps its values (other cases:
  `Bulk-Insert-or-Update.md`, "SQL Server `MERGE`").
- PostgreSQL: the upsert fails with error 21000 (nothing written or returned); the
  bulk update updates the row once with one arbitrary duplicate and returns it once
  (`RowNumber` = that duplicate). `ConflictDoNothing` with `RowNumber`: one result per
  input entity with the key; the skipped one gets the row that the other one wrote.
- MySQL: the staging index rejects most duplicates (error 1062, see
  `Bulk-Update.md`, "MySQL duplicate keys"); accepted duplicates (key with a
  NULL part, TEXT/BLOB/JSON key): each affected row once without `RowNumber`. With
  `RowNumber`: bulk update one result per duplicate; upsert of two new entities with the
  same TEXT/BLOB/JSON key (no unique index in the target) one result per pair (4 for 2);
  upsert of such duplicates that match one existing row: one result per duplicate.
- SQLite: one statement per entity in input order, so one result per entity, each
  with the values and the position of its own statement.

## Errors and transactions

The projection runs while the returned rows are read: after the write, except for SQL
Server with direct `OUTPUT` and a large result, where the `MERGE` can still send rows.
When the projection throws: SQL Server and PostgreSQL keep the rows
(no library transaction; the writing statement commits on its own; SQL Server with and
without the table variable). MySQL and SQLite
roll back their own transaction. Inside a caller transaction the rows stay in that
transaction on every provider.

## Not supported

- `BulkInsertAsync` has no output overload (`SqlBulkCopy`, COPY, multi-row INSERT or
  `MySqlBulkCopy`, SQLite INSERT). Use the insert-only upsert with output.
- No write-back of generated values into the input entities; return them through the
  projection and assign them with `RowNumber`.
- `RowNumber` in an upsert with a nullable key property (PostgreSQL, MySQL):
  `NotSupportedException` ("The position of the input entity ('RowNumber') cannot be
  returned for an upsert whose key property '…' is nullable, …").
- `RowNumber` in an upsert whose key column is not inserted (PostgreSQL):
  `NotSupportedException` ("PostgreSQL cannot return 'RowNumber' for an upsert whose key
  column '…' is not inserted, …"). Without `RowNumber` it works. MySQL rejects such a key
  for every upsert with output.
- Reserved column name `__ThinktectureRowNumber` (SQL Server, PostgreSQL): a property
  that is mapped to it throws `NotSupportedException` when `RowNumber` is used.
- `RowNumber` with a reused temp table (SQL Server, PostgreSQL; `TempTableOptions` with
  `DropTableOnDispose = false` and `TruncateTableIfExists = true` on an open connection)
  that an operation without `RowNumber` created: the position column is missing, so the
  operation fails before the target is written. SQL Server: `InvalidOperationException`
  ("The given ColumnName '__ThinktectureRowNumber' does not match up with any column in
  data source."); PostgreSQL: `PostgresException` 42703. Fix: an own temp table name for
  the operations with `RowNumber` (`TempTableOptions.TableNameProvider`), or drop the
  table before the operation. A table that an operation with
  `RowNumber` created also works for later operations without it.
- `RowNumber` with a custom `ISqlServerTempTableCreator`/`INpgsqlTempTableCreator`
  that builds the table itself: the position column is missing, so the operation fails with the same
  exceptions before the target is written. Fix: the creator of the library, or no
  `RowNumber`.
- `RowNumber` on PostgreSQL needs version 10 or newer (identity column).
- A custom `IBulkUpdateExecutor`/`IBulkInsertOrUpdateExecutor` without the output
  overload throws `NotSupportedException` ("The registered '…' of type '…' cannot
  return the rows of a bulk update." / "… bulk insert-or-update.") from the default
  interface method; implement `BulkUpdateAsync<T, TResult>` /
  `BulkInsertOrUpdateAsync<T, TResult>`. The SQL Server-specific overloads
  (`SqlServerMergeOutput<T>`) resolve `SqlServerBulkOperationExecutor` directly, so a
  replaced or decorated executor is not used by them.
