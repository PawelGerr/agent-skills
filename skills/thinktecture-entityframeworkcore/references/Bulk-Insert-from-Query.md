# Bulk Insert (from a query)

Insert the result of a server-side LINQ query straight into a table, without a
round-trip to the app: generates `INSERT INTO target (cols) SELECT … FROM (subquery) AS s`.
Returns the number of affected rows.

> This page is for inserting the rows produced by an `IQueryable<TSource>`
> (another query, or a temp table). To insert a collection you already hold in
> memory (`List<T>`, array, …) via `SqlBulkCopy` / `COPY` / batched `INSERT`,
> see `Bulk-Insert.md`.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`.
**Namespace:** `using Thinktecture;`

## API

The method is on **`DbSet<TTarget>`** (not `DbContext`). The signature is
identical for every provider — only the `options` type differs:

```csharp
// SQL Server
Task<int> BulkInsertAsync<TTarget, TSource>(
   this DbSet<TTarget> target,
   IQueryable<TSource> sourceQuery,
   Func<InsertPropertyBuilder<TTarget, TSource>, InsertPropertyBuilder<TTarget, TSource>> mapPropertyCalls,
   SqlServerBulkInsertFromQueryOptions? options = null,
   CancellationToken cancellationToken = default)
   where TTarget : class
   where TSource : class;

// PostgreSQL — same shape, options: NpgsqlBulkInsertFromQueryOptions?
// MySQL      — same shape, options: MySqlBulkInsertFromQueryOptions?
// SQLite     — same shape, options: SqliteBulkInsertFromQueryOptions?
```

The `InsertPropertyBuilder<TTarget, TSource>` maps each target column to a source
value expression:

```csharp
InsertPropertyBuilder<TTarget, TSource> Map<TProp>(
   Expression<Func<TTarget, TProp>> targetColumnSelector,
   Expression<Func<TSource, TProp>> sourceValueSelector);
```

Options (`SqlServerBulkInsertFromQueryOptions` / `NpgsqlBulkInsertFromQueryOptions` /
`MySqlBulkInsertFromQueryOptions` / `SqliteBulkInsertFromQueryOptions`) expose only the
target-table override:

| Property | Purpose |
|----------|---------|
| `IBulkOperationTableNameProvider TableNameProvider` | Override the target table (defaults to `IBulkOperationTableNameProvider.Default`, i.e. the model table). Called for the target entity type only. `ForRootEntity(tableName, schema)`, `ForRootEntityWithDefaultSchema(tableName)` (model schema) or `ForRootEntityWithDefaultName(schema)` (model table name); a `null` schema means the database default, not the model schema |
| `string? TableName` / `string? Schema` | `[Obsolete]`: a `null` part keeps the model value; setting them replaces `TableNameProvider`, setting `TableNameProvider` clears them; the last assignment wins. Replace `TableName = "X"` by `ForRootEntityWithDefaultSchema("X")`, `Schema = "s"` by `ForRootEntityWithDefaultName("s")` and both by `ForRootEntity("X", "s")` |

## Examples

### Simplest — insert a projection of another query

Identical across SQL Server / PostgreSQL / MySQL / SQLite (only identifier quoting in the
generated SQL differs):

```csharp
using Thinktecture;

// Source: any server-side IQueryable<TSource>.
var sourceQuery = ctx.Products
   .Where(p => p.Discontinued)
   .Select(p => new { p.Id, p.Name, p.Price });

int affected = await ctx.Set<Product>().BulkInsertAsync(
   sourceQuery,
   builder => builder
      .Map(target => target.Id,    source => source.Id)
      .Map(target => target.Name,  source => source.Name)
      .Map(target => target.Price, source => source.Price));
```

Generates `INSERT INTO [Products] (...) SELECT s.[Id], s.[Name], s.[Price] FROM (<sourceQuery>) AS s`.

### Source can be a temp table

`tempTable.Query` (an `IQueryable<T>`) is a valid source — register the row type
via `ConfigureTempTableEntity<T>()` if it is temp-table-only (see `Temp-Tables.md`):

```csharp
await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(rows);

await ctx.Set<Product>().BulkInsertAsync(
   tempTable.Query,
   b => b.Map(t => t.Id, s => s.Id)
         .Map(t => t.Name, s => s.Name));
```

### Value selectors are full expressions

The source side of `Map` is not limited to a plain property — it accepts:

```csharp
await ctx.Set<Product>().BulkInsertAsync(
   sourceQuery,
   b => b
      .Map(t => t.Id,    s => s.Id)
      .Map(t => t.Name,  s => s.Name!.ToUpper())          // server function
      .Map(t => t.Count, s => s.Count * 2 + 1)            // arithmetic on source
      .Map(t => t.Note,  s => myCapturedVariable)         // captured variable → parameter
      .Map(t => t.Status, s => ProductStatus.Published)   // static member → parameter
      .Map(t => EF.Property<int>(t, "_privateField"),
           s => EF.Property<int>(s, "_privateField")));   // shadow / backing field
```

- Simple property access and `EF.Property<T>(...)` map to source columns.
- A comparison with `null` in the source query and in a value expression follows
  the null semantics of EF Core and renders `IS NULL`. A captured `null` is
  handled the same way. `UseRelationalNulls` is respected. A value selector whose
  client value is `null` is rendered as the literal `NULL` instead of a parameter.
  Two nullable columns are equal when both are `NULL`, as in C#, unless
  `UseRelationalNulls` is set.
- The parameters of the source query are bound with the type mappings of EF
  Core. Therefore the source query can compare a property with a value converter
  to a captured value. It can be a `FromSqlRaw` or `FromSql` query
  with arguments. It can use a collection parameter in every translation mode,
  including the JSON parameter that SQL Server uses for `EF.Parameter(list)`,
  for `ParameterTranslationMode.Parameter` and for more than about 2,100
  elements.
- A value selector that is evaluated completely on the client (a constant, a
  captured variable, a static member such as a smart-enum value,
  `captured == null ? 0 : captured.Count`, a `new` expression) is bound as a SQL
  parameter (`__insert_const_N`); a value converter of the target column is
  applied.
- The same source column or expression can be mapped to several target columns;
  every target column gets its own SELECT item.
- A `Distinct()` source is wrapped in a subquery (`FROM (SELECT DISTINCT ...) AS t0`),
  so it keeps its row set.
- A constant inside a larger expression is rendered as a SQL literal with the
  type mapping of the target column, so a value converter is applied (e.g. the
  branches of `f.Count > 15 ? Status.Published : Status.Draft`); a conditional
  inside the source query gets no target converter.
- Every subtree that does not use the lambda parameter `f` (e.g.
  `captured == null ? 0 : captured.Count`, `captured.Name.Trim()`) is evaluated
  once on the client as a whole (C# semantics). Members EF Core translates
  server-side (`DateTime.Now`) stay server-side. A conditional, `&&` or `||`
  whose test or left operand has no lambda parameter is decided on the client,
  and only the selected part is translated. `EF.Functions` methods are always
  translated to SQL; a query captured with the static type `IQueryable` is
  never executed (the value selector throws `InvalidOperationException`), but
  a query captured as `IEnumerable<T>` runs synchronously during translation,
  without the cancellation token, as a snapshot. Any other client evaluation
  failure throws `InvalidOperationException` ("The expression '…' cannot be
  evaluated on the client: …") with the original exception as inner exception.
- A captured collection with a lambda is evaluated on the client as well:
  `.Map(e => e.Count, f => items.Where(i => i.Active).Count())` is bound as
  `__insert_const_N`; `.Map(e => e.Count, f => items.Select(i => i.Id).Contains(f.Id) ? 1 : 0)`
  renders `CASE WHEN ... IN (...)` (one element renders `=`, an empty collection
  renders a false condition). A lambda that uses `f` is not evaluated and
  fails with EF Core's "could not be translated".
  An array (`int[]`, `Guid[]`, `string[]`) works the same way: `ids.Contains(f.Id) ? 1 : 0`
  renders `CASE WHEN ... IN (...)`, `items.Where(i => ids.Contains(i.Id)).Count()` is bound
  as `__insert_const_N`; C# 14 binds the call to `MemoryExtensions.Contains` and the library
  rewrites it to `Enumerable.Contains`. A comparer argument cannot be translated to SQL.
  A `null` element (`int?[] { 7, null }`) renders `IN (...) OR ... IS NULL` (only
  `IN (...)` with `UseRelationalNulls`); a `null` collection renders a false
  condition (the `else` branch); a `null` collection in a client-evaluated subtree
  (`ids!.Contains(5)`) throws `InvalidOperationException`.
- Arithmetic / method-call expressions are translated to SQL by EF Core.

### Complex types (since 10.6.0 and 11.0.0)

The target selector can go through complex properties (`ComplexProperty`, class or
struct, nested allowed), or it can name a whole complex property:

```csharp
await ctx.Set<Message>().BulkInsertAsync(
   tempTable.Query,
   b => b
      .Map(t => t.Id, s => s.Id)
      .Map(t => t.MessageTimestamp, s => s.MessageTimestamp)
      .Map(t => t.EffectiveMessage, s => s.EffectiveMessage)); // whole complex property

// single member instead: .Map(t => t.EffectiveMessage.ReceivedAt, s => s.EffectiveMessage.ReceivedAt)
```

- A whole complex property expands into one column per member, recursively for
  nested complex types.
- The value of a whole complex property is the source complex property, or a
  captured variable, a `new` expression or a captured collection with a lambda
  (e.g. `new BoundaryValueObject(7, 8)`,
  `boundaries.FirstOrDefault(b => b.Upper == 5)`) without the lambda parameter
  `f`. Such a value is evaluated on the client once per member column, so the
  expression must return the same value on every call.
- Nullable (optional) complex property, class or struct, as a whole: written
  like `SaveChanges`. A `null` value writes NULL into every member column, a
  non-null value writes the member values, and the discriminator column of
  `HasDiscriminator()` gets the discriminator value of the complex type (NULL for
  `null`). A source value (`.Map(t => t.OptionalBoundary, s => s.OptionalBoundary)`) copies the columns as they
  are, without CASE, also a partially filled source row. A nullable source value
  for a required target complex property is copied the same way, and the database
  rejects a `NULL` source row for NOT NULL columns. A captured variable or
  a `new` expression may be `null`. Nesting works in both directions (nullable
  inside required, required inside nullable). EF Core requires at least one
  required member or `HasDiscriminator()` for an optional complex type in table
  columns. The entity-based `BulkInsertAsync` writes it the same
  way; a required class complex property that is `null` on the entity writes NULL,
  and the database rejects it for NOT NULL columns.
- A conditional (`?:`) or a null-coalescing (`??`) value can choose between
  complex values (`s => boundary ?? s.OptionalBoundary`, `s => s.Count > 0 ? s.OptionalBoundary : null`, `s => s.OptionalBoundary ?? boundary`).
  When the condition uses only captured values, the selected branch is written.
  When the condition uses columns, every member column gets a `CASE` expression.
  A member access on such an expression as the value of a single member
  (`(boundary ?? s.Boundary).Lower` for the target `e.Boundary.Lower`) is not supported and throws
  `InvalidOperationException` ("Could not translate value expression") when the
  captured branch is selected. Write the conditional per member
  (`boundary == null ? s.Boundary.Lower : boundary.Lower`) or use the
  whole complex property.
- Members with a value converter work; a captured value is converted with the
  converter of the target column.
- A whole complex property skips members whose value the database generates
  (`GetBeforeSaveBehavior() == Ignore`, e.g. computed columns); map such a member
  explicitly to write it. When every writable member of a whole complex property
  is generated: `ArgumentException` "No column can be written, because every
  member of the selected complex properties is generated
  (PropertySaveBehavior.Ignore). Expression: <that selector>", also when other
  `Map` entries exist.
- `NotSupportedException`:
  - complex collection ("The complex collection '…' is not supported.");
  - a member through a nullable complex property, class or struct
    (`t => t.OptionalBoundary!.Upper`, `t => t.OptionalPair!.Value.ReceivedAt`):
    "The member '…' of '…' is a nullable complex property."; map the whole
    nullable complex property instead. Reason: EF Core reads a row whose complex
    property is NULL as `null` or reads the other required members as default
    values, so the single written value would be lost without an error;
  - target selector through a member that is not a complex property, e.g. a
    navigation ("The member '…' is not a complex property of '…'");
  - target selector that is not a member chain on the lambda parameter, e.g.
    `t => t.Count + 1` ("Only simple property access expressions (e => e.Property),
    member access through complex properties (e => e.ComplexProperty.Property) or
    EF.Property calls on the lambda parameter are supported.");
  - `EF.Property` not on the lambda parameter, e.g.
    `EF.Property<long>(t.EffectiveMessage, "ReceivedAt")` ("EF.Property is
    supported only on the lambda parameter, not through a complex property, a
    navigation or another expression."); use member access instead.
- `InvalidOperationException` "The property '…' is not a mapped property on '…'."
  for an unmapped member; for a complex member it names the complex type.
- `ArgumentException`:
  - captured `null` as the value of a whole required complex property (also a
    `null` captured `TimestampPair?` for a required struct complex property), or
    any member access on a captured `null`: "The member '…' of '…' cannot be read because the
    captured value is null."; pass a non-null value or map the members one by one.
    `n.Value` on a `null` `int?` throws it as well. A null guard prevents it
    (`captured == null ? 0 : captured.Count`, `nullableInt.HasValue ? 1 : 2`),
    also when a branch reads a column
    (`captured == null ? f.Count : captured.Count + f.Count`).
  - same target column mapped twice, also a whole complex property plus one of its
    members ("The target column '…' is mapped more than once."), on all providers.
- Nested complex types need settable or `init` members, because EF Core cannot
  bind a nested complex type to a constructor parameter.

### Override the target table

```csharp
await ctx.Set<Product>().BulkInsertAsync(
   sourceQuery,
   b => b.Map(t => t.Id, s => s.Id).Map(t => t.Name, s => s.Name),
   new SqlServerBulkInsertFromQueryOptions { TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchivedProducts", "archive") });
   // PostgreSQL: new NpgsqlBulkInsertFromQueryOptions { ... }
   // MySQL:      new MySqlBulkInsertFromQueryOptions { ... } (no schema, see the notes)
   // SQLite:     new SqliteBulkInsertFromQueryOptions { ... }
```

## Notes & pitfalls

- **Enable the feature** (`AddBulkOperationSupport()`), or the method throws at
  runtime.
- This is **`DbSet<TTarget>.BulkInsertAsync(IQueryable source, map)`** — a
  *different* API from `DbContext.BulkInsertAsync(collection)` (the in-memory
  variant, see `Bulk-Insert.md`). Calling `ctx.Set<T>()` first gives you the
  `DbSet`.
- You must configure **at least one** `Map` entry, otherwise it throws
  `ArgumentException`.
- The source must be a server-evaluable `IQueryable<TSource>`; its SQL and
  parameters are inlined as the `SELECT` subquery.
- Returns `Task<int>` — the number of inserted rows.
- **MySQL:** MySQL has no schemas. With the provider default `SchemaBehavior =
  MySqlSchemaBehavior.Throw`, a target table with a schema throws
  `NotSupportedException` before the statement runs; set `SchemaBehavior` to `Ignore`
  or `Translate`, or remove the schema. `EF.Parameter(list)` needs `EnablePrimitiveCollectionsSupport()` of the MySQL
  provider (Microting), also in a plain EF Core query; without it the query fails with
  "… Primitive collections support has not been enabled.". A captured list or a
  collection parameter works without this setting.
- **MySQL captured `TimeSpan`:** a `TimeSpan` that is rendered as a literal is written as
  `TIME '[-]HH:mm:ss.ffffff'` with the total hours (at least two digits) and always six
  fraction digits, so a negative value and a value of 24 hours or more keep their value.
  MySQL rounds the fraction to the column precision, as for a parameter. A value outside
  `-838:59:59` to `838:59:59` fails with error 1525. A value selector that is a single
  captured `TimeSpan` is bound as a parameter.
- For a temp-table source whose row type is registered only via
  `ConfigureTempTableEntity<T>()`, column names resolve correctly because the
  executor also looks the type up under its temp-table name.
