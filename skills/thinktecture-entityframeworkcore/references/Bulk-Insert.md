# Bulk Insert (from in-memory entities)

Insert a large in-memory collection in one fast operation:
**SQL Server** uses `SqlBulkCopy`, **PostgreSQL** uses the binary `COPY`
protocol, **MySQL** uses prepared multi-row `INSERT` statements or `MySqlBulkCopy`
(chosen at registration), **SQLite** uses batched `INSERT`. Returns the number of
affected rows (including owned entities).

> This page is for inserting a collection you already hold in memory
> (`List<T>`, array, …). To insert the result of a LINQ query without a
> round-trip to the app, see `Bulk-Insert-from-Query.md`.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`.
**Namespace:** `using Thinktecture;`

## API

The method is on `DbContext` and is the **same for every provider**:

```csharp
Task<int> BulkInsertAsync<T>(
   this DbContext ctx,
   IEnumerable<T> entities,
   Expression<Func<T, object?>>? propertiesToInsert = null,
   CancellationToken cancellationToken = default) where T : class;

Task<int> BulkInsertAsync<T>(
   this DbContext ctx,
   IEnumerable<T> entities,
   IBulkInsertOptions options,
   CancellationToken cancellationToken = default) where T : class;
```

Only the **options type** differs per provider (all implement `IBulkInsertOptions`,
which exposes `PropertiesToInsert`, `TableNameProvider`, obsolete `TableName`/`Schema`):

| Provider | Options type | Notable extra properties |
|----------|--------------|--------------------------|
| SQL Server | `SqlServerBulkInsertOptions` | `BatchSize`, `BulkCopyTimeout`, `SqlBulkCopyOptions`, `EnableStreaming` |
| PostgreSQL | `NpgsqlBulkInsertOptions` | `CommandTimeout`, `Freeze` |
| MySQL | `MySqlBulkInsertOptions` | `CommandTimeout`, `MaxParametersPerStatement` |
| SQLite | `SqliteBulkInsertOptions` | `AutoIncrementBehavior` |

## Examples

### Simplest — insert everything

```csharp
using Thinktecture;

var products = new List<Product>
{
   new() { Id = 1, Name = "Widget", Price = 29.99m },
   new() { Id = 2, Name = "Gadget", Price = 49.99m },
};

int affected = await ctx.BulkInsertAsync(products);
```

### Insert only selected properties

Pass a projection of the properties to send. (All listed properties are
*included* — the projection selects which columns get written.)

```csharp
await ctx.BulkInsertAsync(products, p => new { p.Id, p.Name });
```

### With provider options

```csharp
// SQL Server — tune SqlBulkCopy
await ctx.BulkInsertAsync(products, new SqlServerBulkInsertOptions
{
   BatchSize = 5000,
   BulkCopyTimeout = TimeSpan.FromSeconds(30),
   PropertiesToInsert = IEntityPropertiesProvider.Include<Product>(p => new { p.Id, p.Name }),
});

// PostgreSQL — FREEZE is a perf win for freshly created/truncated tables
await ctx.BulkInsertAsync(products, new NpgsqlBulkInsertOptions
{
   Freeze = true,
   CommandTimeout = TimeSpan.FromSeconds(60),
});

// SQLite — control auto-increment handling
await ctx.BulkInsertAsync(products, new SqliteBulkInsertOptions
{
   AutoIncrementBehavior = SqliteAutoIncrementBehavior.KeepValueAsIs,
});

// MySQL — parameter budget of one multi-row INSERT (overrides the registration)
await ctx.BulkInsertAsync(products, new MySqlBulkInsertOptions
{
   MaxParametersPerStatement = 10_000,
   CommandTimeout = TimeSpan.FromSeconds(60),
});
```

### MySQL — choose the insert path at registration

```csharp
.UseMySql(connectionString, serverVersion, mySql => mySql
   .AddBulkOperationSupport(
      useBulkCopy: false,                 // default: multi-row INSERT; true: MySqlBulkCopy (LOAD DATA LOCAL INFILE)
      maxParametersPerStatement: 5_000))  // default 5,000; valid 1 to 65,535
```

The choice applies to every insert of the bulk operations: bulk insert, temp
tables and the staging tables of bulk update and upsert. There is no per-call
switch.

### Override the target table

```csharp
await ctx.BulkInsertAsync(products, new SqlServerBulkInsertOptions
{
   TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchivedProducts", "archive"),
});
```

`ForRootEntity` redirects the **root** table only and throws when the operation reaches
an owned type mapped to a separate table. On SQL Server and PostgreSQL, rows of the root
table may already be written at that point. SQLite rolls these rows back when the
operation runs in its own transaction. MySQL resolves and validates all
tables before the first write, so it writes no row. For owned types in separate tables, use `IBulkOperationTableNameProvider.Create`
or implement `IBulkOperationTableNameProvider`. The provider is called for the root entity
type and for every separately mapped owned entity type (nested included).

```csharp
// Appends "_Archive" to every model table name; no schema is emitted (pass t.GetSchema() to keep it).
var provider = IBulkOperationTableNameProvider.Create(t => new BulkOperationTableName(IBulkOperationTableNameProvider.Default.GetTableName(t).Name + "_Archive"));
await ctx.BulkInsertAsync(products, new SqlServerBulkInsertOptions { TableNameProvider = provider });

// A class for rules that need more than one expression.
sealed class ArchiveTables : IBulkOperationTableNameProvider
{
   public BulkOperationTableName GetTableName(IEntityType entityType)
   {
      // Root: FindOwnership() is null. Owned types: distinguish by navigation, never by ClrType.
      var navigation = entityType.FindOwnership()?.PrincipalToDependent?.Name;
      return new BulkOperationTableName(navigation is null ? "ArchivedProducts" : $"ArchivedProducts_{navigation}", "archive");
   }
}

await ctx.BulkInsertAsync(products, new SqlServerBulkInsertOptions { TableNameProvider = new ArchiveTables() });
```

### Table-per-hierarchy (TPH) entities

A collection typed as the base type of a TPH hierarchy may contain instances of all
types of the hierarchy. The entities need not be attached. Select a member of a
derived type through a cast (`as` works as well). Overview of all operations with inheritance: `Entity-Inheritance.md`.

```csharp
// Circle : Shape and Rectangle : Shape, one table "Shapes" with a discriminator
List<Shape> shapes =
[
   new Circle { Id = Guid.NewGuid(), Name = "c1", Radius = 3 },
   new Rectangle { Id = Guid.NewGuid(), Name = "r1", Width = 4, Height = 5 },
];

await ctx.BulkInsertAsync(shapes); // columns of all types + discriminator
await ctx.BulkInsertAsync(shapes, s => new { s.Id, s.Name, ((Circle)s).Radius,
                                              ((Rectangle)s).Width, ((Rectangle)s).Height });
```

## Notes & pitfalls

- **Enable the feature** (`AddBulkOperationSupport()`), or the method throws at
  runtime.
- The default `AutoIncrementBehavior` for SQLite is `SetZeroToNull` (a `0` key is
  treated as "let the DB assign it"). Use `KeepValueAsIs` to insert explicit `0`s.
- `Freeze = true` (PostgreSQL) is only safe for tables created/truncated in the
  same transaction — it bypasses MVCC visibility.
- Owned entities are inserted too and counted in the returned row count.
- **SQL Server identity column:** with the default `SqlBulkCopyOptions.Default`, SQL
  Server generates the value of an identity column and ignores the value of the
  entity; `SqlBulkCopyOptions.KeepIdentity` writes the value of the entity. The bulk
  insert returns the number of rows and does not set generated values on the
  entities. Bulk update and upsert return the number of affected rows, or the
  affected rows with a projection `output` (`Bulk-Operation-Output.md`).
- Complex types (`ComplexProperty`, class or struct, nested allowed), also
  nullable (optional) ones, are written like `SaveChanges`: a `null` value writes
  NULL into every member column, and the discriminator column of
  `HasDiscriminator()` gets the discriminator value (NULL for `null`). A required
  class complex property that is `null` on the entity writes NULL, and the
  database rejects it for NOT NULL columns.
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
  there, atomicity is the responsibility of the caller's transaction. SQLite runs the
  whole operation, including the owned tables, in its own transaction when the
  `DbContext` has no current transaction, and an error rolls this transaction back;
  inside a transaction of the caller, the written rows stay until the caller rolls back.
  MySQL starts its own transaction when the caller has none, see below.
- **MySQL multi-row INSERT:** rows per statement = `max(1, MaxParametersPerStatement / columns)`.
  The statement of a full batch is prepared once and executed for every full batch.
  MySqlConnector keeps a prepared statement on the connection until the connection is
  reset or closed. With `ConnectionReset=true` (the default), MySqlConnector releases the
  statements when the pooled connection is opened again. An idle connection in the pool
  keeps its statements until then or until it is closed. On a connection that stays open for a long
  time, or with `ConnectionReset=false`, many bulk inserts into tables with different
  names can reach the server limit `max_prepared_stmt_count` (16,382 by default,
  error 1461).
  `max_allowed_packet` is not estimated; a statement that is too large fails with the
  error of MySqlConnector, so lower `MaxParametersPerStatement` in that case.
- **MySQL bulk copy** (`useBulkCopy: true`) streams the rows. It needs
  `AllowLoadLocalInfile=true` in the connection string (otherwise
  `NotSupportedException` before any data is sent) and `local_infile=ON` on the
  server. It throws `InvalidOperationException` ("MySqlBulkCopy inserted n of m rows.
  …") for every warning of the level `Warning` or `Error` and for a row count
  difference; a `Note` (e.g. decimal rounding) is ignored. A duplicate key raises
  `MySqlException` "… only n was inserted" / "… only n were inserted"; an exception of the source collection
  during streaming (the enumeration, a property getter or a value converter) reaches the
  caller unchanged, and the connection and the transaction stay usable. The rows before
  the failing row are already loaded. Without a transaction of the caller, the library
  rolls back its own transaction. Inside a transaction of the caller, these rows stay in
  that transaction until the caller rolls it back. A `YEAR` column throws `NotSupportedException`.
  `CommandTimeout` limits the single `LOAD DATA` statement, that is the complete
  insert; on the default INSERT path it limits each statement. With `local_infile=OFF`
  on the server every call fails, and MySqlConnector keeps the data reader of the
  failed call and its entities in memory until the process ends. Enable `local_infile`
  on the server before you register bulk copy.
- **MySQL transactions:** without a transaction of the caller, the operation runs in
  its own transaction; inside a caller transaction or a `TransactionScope` it uses
  that one. A `TransactionScope` without `TransactionOptions` uses the isolation level
  `Serializable`, and MySqlConnector applies this level to the MySQL session, also for
  XA transactions. Therefore all statements inside such a scope run with SERIALIZABLE,
  which takes more locks. Pass `new TransactionOptions { IsolationLevel =
  IsolationLevel.ReadCommitted }` or another level to the `TransactionScope` to select
  the level.
- **MySQL schema:** MySQL has no schemas. With the provider default
  `SchemaBehavior = MySqlSchemaBehavior.Throw`, a table with a schema (model or
  `TableNameProvider`) throws `NotSupportedException` before the first statement.
  Set `SchemaBehavior` to `Ignore` or `Translate`, or remove the schema.
- The collection overload is **`DbContext.BulkInsertAsync(collection)`**. The
  similarly-named **`DbSet<T>.BulkInsertAsync(IQueryable source, map)`** is a
  *different* feature (insert from query) — see `Bulk-Insert-from-Query.md`.
- **Table-per-hierarchy (TPH)** (all providers; hierarchy mode = the entity type of
  `T` has a discriminator):
  - Columns: the default columns are the columns of `T`, its base types and its derived
    types. A column that two sibling types share is written once, and every row writes
    the property of its own type. A column that the type of a row does not have gets NULL.
  - Type of a row: resolved by the rule of `SaveChanges` (`FindRuntimeEntityType`): the CLR type
    or its nearest mapped base class, so an unmapped subclass is written as its nearest
    mapped type.
  - Discriminator: always written, also when `PropertiesToInsert` does not name it. The
    value is the model value of the type of the row; a CLR discriminator property and
    the change tracker are never read, so a wrong CLR value is replaced.
  - `Include`/`Exclude` accept `s => ((Derived)s).Member` (also `as`, also in an
    anonymous object). A member of one sibling selects the shared column. `Exclude` of
    a CLR discriminator throws `InvalidOperationException` ("… cannot be excluded …").
    A cast member that an entity type without a discriminator does not have throws
    `NotSupportedException`. A cast to an unmapped subclass selects the member of the
    nearest mapped base type of the subclass. This is the same rule as for the type of
    a row. The same rule holds for a `MemberInfo` passed to `Include(IReadOnlyList<MemberInfo>)` whose
    `ReflectedType` is a subclass or a proxy type, also without a discriminator. When the
    nearest mapped base type is not an entity type of the hierarchy, the selection throws
    `InvalidOperationException` ("… is not an entity type of the hierarchy of …"). A user-defined conversion or an unrelated cast
    keeps `NotSupportedException` ("Complex projections are not supported.").
  - A row whose type is not a concrete type of `T` (abstract type, or a sibling branch
    of a mid-level `T`) throws `InvalidOperationException` ("… is not a concrete entity
    type of …"). The check runs while the rows are streamed, so earlier rows are already
    sent. Atomicity as for every other source exception: PostgreSQL COPY aborts as a
    whole, an own transaction of the operation rolls back, a caller transaction keeps
    the sent rows until the caller rolls back, `SqlBulkCopy` without a transaction keeps
    the sent batches.
  - Owned types on `T` or its base types are written. An owned type declared on a
    derived type throws `NotSupportedException` ("The owned type '…' is declared on a
    derived type of '…'. …") before the first row. With an owned type on `T` or a base
    type, `Exclude` throws `NotSupportedException` ("The entity '…' must not contain
    owned entities."), as without inheritance; `Include` throws it for temp table
    columns (`PropertiesToInclude`) and key properties.
  - A root type that is not mapped to a table throws `InvalidOperationException`
    ("… is not mapped to a table.").
  - A replaced `IEntityDataReaderFactory` must implement the overload
    `Create<T>(DbContext, IEntityType, IEnumerable<T>, IReadOnlyList<PropertyWithNavigations>, bool)`;
    otherwise a TPH entity type throws `NotSupportedException`. Other entity types work
    with the overload without `IEntityType` alone.
  - A shadow property other than the discriminator is read through `ctx.Entry(entity)`
    (`DbContext-Lifetime-and-Change-Tracking.md`).
  - Only TPH is supported. TPT and TPC have no special handling and no check; they are
    handled like entity types without inheritance.
