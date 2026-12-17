# Bulk Update (from a query)

Update a table by joining it to the result of a server-side LINQ query, without a
round-trip to the app. **SQL Server** generates
`UPDATE t SET … FROM target INNER JOIN (subquery) AS s ON …`; **PostgreSQL** and
**SQLite** generate `UPDATE target AS t SET … FROM (subquery) AS s WHERE …`;
**MySQL** generates `UPDATE target AS t INNER JOIN <source> AS s ON … SET … [WHERE …]`.
Returns the number of affected rows (MySQL: matched rows).

> This page is for updating from another query/temp table. To update a
> collection you already hold in memory (`List<T>`, array, …), see
> `Bulk-Update.md`. For a *single-table* set-based update with a simple `Where`,
> prefer EF Core's native `ExecuteUpdateAsync` — reach for this API when the
> update must **join another query** (set target columns from a related source
> set) or needs **composite-key** joins.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`.
**Namespace:** `using Thinktecture;`

## API

The method is on **`DbSet<TTarget>`** (not `DbContext`). The signature is
identical for every provider — only the `options` type differs:

```csharp
// SQL Server
Task<int> BulkUpdateAsync<TTarget, TSource, TResult>(
   this DbSet<TTarget> target,
   IQueryable<TSource> sourceQuery,
   Expression<Func<TTarget, TResult?>> targetKeySelector,
   Expression<Func<TSource, TResult?>> sourceKeySelector,
   Func<SetPropertyBuilder<TTarget, TSource>, SetPropertyBuilder<TTarget, TSource>> setPropertyCalls,
   Expression<Func<TTarget, TSource, bool>>? filter = null,
   SqlServerBulkUpdateFromQueryOptions? options = null,
   CancellationToken cancellationToken = default)
   where TTarget : class
   where TSource : class;

// PostgreSQL — same shape, options: NpgsqlBulkUpdateFromQueryOptions?
// MySQL      — same shape, options: MySqlBulkUpdateFromQueryOptions?
// SQLite     — same shape, options: SqliteBulkUpdateFromQueryOptions?
```

The `SetPropertyBuilder<TTarget, TSource>` assigns each target property a value
expression (which may reference **both** target `e` and source `f`):

```csharp
SetPropertyBuilder<TTarget, TSource> Set<TProp>(
   Expression<Func<TTarget, TProp>> targetPropertySelector,
   Expression<Func<TTarget, TSource, TProp>> valueSelector);
```

Options (`SqlServerBulkUpdateFromQueryOptions` / `NpgsqlBulkUpdateFromQueryOptions` /
`MySqlBulkUpdateFromQueryOptions` / `SqliteBulkUpdateFromQueryOptions`) expose only the
target-table override:

| Property | Purpose |
|----------|---------|
| `IBulkOperationTableNameProvider TableNameProvider` | Override the target table (defaults to `IBulkOperationTableNameProvider.Default`, i.e. the model table). Called for the target entity type only. `ForRootEntity(tableName, schema)`, `ForRootEntityWithDefaultSchema(tableName)` (model schema) or `ForRootEntityWithDefaultName(schema)` (model table name); a `null` schema means the database default, not the model schema. Only the target table is redirected; a source query over the model table of the target keeps reading the model table, while the target parameter of the `filter` and of the value expressions refers to the override table |
| `string? TableName` / `string? Schema` | `[Obsolete]`: a `null` part keeps the model value; setting them replaces `TableNameProvider`, setting `TableNameProvider` clears them; the last assignment wins. Replace `TableName = "X"` by `ForRootEntityWithDefaultSchema("X")`, `Schema = "s"` by `ForRootEntityWithDefaultName("s")` and both by `ForRootEntity("X", "s")` |

## Examples

### Simplest — single-key join, copy source values

Identical across SQL Server / PostgreSQL / MySQL / SQLite (only the generated SQL shape /
quoting differs):

```csharp
using Thinktecture;

var sourceQuery = ctx.Set<ProductUpdateDto>(); // any server-side IQueryable<TSource>

int affected = await ctx.Set<Product>().BulkUpdateAsync(
   sourceQuery,
   target => target.Id,     // join key on target
   source => source.Id,     // join key on source
   builder => builder
      .Set(e => e.Name,  (e, f) => f.Name)
      .Set(e => e.Count, (e, f) => f.Count));
```

### Composite key (anonymous type)

Key selectors support single **and** composite keys; build a composite key with
an anonymous type — the member names must match on both sides:

```csharp
await ctx.Set<Product>().BulkUpdateAsync(
   sourceQuery,
   e => new { e.Id, e.Name },
   f => new { f.Id, f.Name },
   builder => builder.Set(e => e.Count, (e, f) => f.Count));
```

The source key may map differently named columns, since you control the projection:

```csharp
var sourceQuery = ctx.Products.Select(p => new { Identifier = p.Id, Number = p.Count });

await ctx.Set<Product>().BulkUpdateAsync(
   sourceQuery,
   e => e.Id,
   f => f.Identifier,
   builder => builder.Set(e => e.Count, (e, f) => f.Number));
```

### Optional `filter` — restrict which rows update

The `filter` is `Expression<Func<TTarget, TSource, bool>>` and can reference
**both** target and source. Rows that match the join but fail the filter are left
untouched (it adds a `WHERE` / extra `ON` condition):

```csharp
await ctx.Set<Product>().BulkUpdateAsync(
   sourceQuery,
   e => e.Id,
   f => f.Id,
   builder => builder.Set(e => e.Name, (e, f) => f.Name),
   filter: (e, f) => e.Count < f.Count);        // target & source compared

// also valid: filter referencing only the target, a captured variable,
// or arithmetic across both, e.g. (e, f) => e.Count + f.Count > 15
```

### Value expressions are full expressions

The `Set` value selector accepts more than plain source properties:

```csharp
await ctx.Set<Product>().BulkUpdateAsync(
   sourceQuery,
   e => e.Id,
   f => f.Id,
   builder => builder
      .Set(e => e.Name,   (e, f) => f.Name)                  // source property
      .Set(e => e.Count,  (e, f) => e.Count + f.Count * 2)   // arithmetic over target & source
      .Set(e => e.Total,  (e, f) => 42)                      // constant → SQL literal
      .Set(e => e.Note,   (e, f) => myCapturedVariable)      // captured variable
      .Set(e => e.Status, (e, f) => ProductStatus.Published) // static member / smart-enum
      .Set(e => EF.Property<int>(e, "_privateField"),
           (e, f) => EF.Property<int>(f, "_privateField"))); // shadow / backing field
```

- Simple property access and `EF.Property<T>(...)` map to columns.
- A comparison with `null` in the source query, in `filter` and in a value
  expression follows the null semantics of EF Core and renders `IS NULL`. A
  captured `null` is handled the same way. `UseRelationalNulls` is respected.
  Two nullable columns (`e.Name == s.Name`) are equal when both are `NULL`, as
  in C#, unless `UseRelationalNulls` is set. Key selectors: a single key never
  matches when it is `NULL`; for a composite key, a part that is `NULL` on both
  sides matches, unless `UseRelationalNulls` is set.
- The parameters of the source query are bound with the type mappings of EF
  Core. Therefore the source query can compare a property with a value converter
  to a captured value. It can be a `FromSqlRaw` or `FromSql` query
  with arguments. It can use a collection parameter in every translation mode,
  including the JSON parameter that SQL Server uses for `EF.Parameter(list)`,
  for `ParameterTranslationMode.Parameter` and for more than about 2,100
  elements.
- Every subtree that does not use the lambda parameters `e`/`f` (constants, captured variables, static
  members, `captured == null ? 0 : captured.Count`, `captured.Name.Trim()`) is
  evaluated once on the client as a whole (C# semantics) and rendered as a SQL
  literal with the type mapping of the target column, so a value converter (e.g.
  smart enums) is applied, also for a client value inside a translated expression
  (a branch of `f.Count > 15 ? Status.Published : Status.Draft`); a conditional
  inside the source query gets no target converter. Members EF Core
  translates server-side (`DateTime.Now`) stay server-side. Any other client evaluation failure throws
  `InvalidOperationException` ("The expression '…' cannot be evaluated on the
  client: …") with the original exception as inner exception.
- A captured collection with a lambda is evaluated on the client as well:
  `filter: (e, f) => items.Select(i => i.Id).Contains(f.Id)` renders
  `IN (...)` with literals (one element renders `=`, an empty collection renders
  a false condition), `.Set(e => e.Count, (e, f) => items.Where(i => i.Active).Count())`
  writes the count. A lambda that uses `e` or `f` (`items.Where(i => i.Id == f.Id)`)
  is not evaluated and fails with EF Core's "could not be translated".
  An array (`int[]`, `Guid[]`, `string[]`) works the same way: `ids.Contains(f.Id)`
  renders `IN (...)`; inside a captured lambda (`items.Where(i => ids.Contains(i.Id)).Count()`)
  it is evaluated on the client. C# 14 binds the call to `MemoryExtensions.Contains`
  and the library rewrites it to `Enumerable.Contains` (also `SequenceEqual`).
  A comparer argument (`ids.Contains(f.Id, comparer)`) cannot be translated to SQL.
  A `null` element (`int?[] { 7, null }`) renders `IN (...) OR ... IS NULL` (only
  `IN (...)` with `UseRelationalNulls`); a `null` collection renders a false
  condition (no row); a `null` collection in a client-evaluated subtree
  (`ids!.Contains(5)`) throws `InvalidOperationException`.
- Arithmetic / method-call expressions are translated to SQL by EF Core.
- The only SQL parameters of the `UPDATE` come from the source query.

### Complex types (since 10.6.0 and 11.0.0)

The target selector can go through complex properties (`ComplexProperty`, class or
struct, nested allowed), or it can name a whole complex property:

```csharp
await ctx.Set<Message>().BulkUpdateAsync(
   tempTable.Query,
   e => new { e.Id, e.MessageTimestamp },
   f => new { f.Id, f.MessageTimestamp },
   b => b.Set(e => e.EffectiveMessage.ReceivedAt, (e, f) => f.EffectiveMessage.ReceivedAt)); // single member

// whole complex property, value from the source
b => b.Set(e => e.EffectiveMessage, (e, f) => f.EffectiveMessage)

// whole complex property, value from a captured variable
var effectiveMessage = new TimestampPair(7, 8);
b => b.Set(e => e.EffectiveMessage, (e, f) => effectiveMessage)
```

- A whole complex property expands into one `SET` assignment per member column,
  recursively for nested complex types.
- The value of a whole complex property is the source complex property, or a
  captured variable, a `new` expression or a captured collection with a lambda
  (e.g. `new BoundaryValueObject(7, 8)`,
  `boundaries.FirstOrDefault(b => b.Upper == 5)`) without the lambda parameter
  `e`/`f`. Such a value is evaluated on the client once per member column, so the
  expression must return the same value on every call.
- Nullable (optional) complex property, class or struct, as a whole: written
  like `SaveChanges`. A `null` value writes NULL into every member column, a
  non-null value writes the member values, and the discriminator column of
  `HasDiscriminator()` gets the discriminator value of the complex type (NULL for
  `null`). A source value (`.Set(e => e.OptionalBoundary, (e, s) => s.OptionalBoundary)`) copies the columns as they
  are, without CASE, also a partially filled source row. A nullable source value
  for a required target complex property is copied the same way, and the database
  rejects a `NULL` source row for NOT NULL columns. A captured variable or
  a `new` expression may be `null`. Nesting works in both directions (nullable
  inside required, required inside nullable). EF Core requires at least one
  required member or `HasDiscriminator()` for an optional complex type in table
  columns. The entity-based `BulkUpdateAsync` writes it the same
  way; a required class complex property that is `null` on the entity writes NULL,
  and the database rejects it for NOT NULL columns.
- A conditional (`?:`) or a null-coalescing (`??`) value can choose between
  complex values (`(e, s) => boundary ?? s.OptionalBoundary`, `(e, s) => s.Count > 0 ? s.OptionalBoundary : e.OptionalBoundary`, `(e, s) => s.OptionalBoundary ?? e.OptionalBoundary`).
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
  (`GetBeforeSaveBehavior() == Ignore`, e.g. computed columns); set such a member
  explicitly to write it. When every writable member of a whole complex property
  is generated: `ArgumentException` "No column can be written, because every
  member of the selected complex properties is generated
  (PropertySaveBehavior.Ignore). Expression: <that selector>", also when other
  `Set` entries exist.
- `NotSupportedException`:
  - complex collection ("The complex collection '…' is not supported.");
  - a member through a nullable complex property, class or struct
    (`e => e.OptionalBoundary!.Upper`, `e => e.OptionalPair!.Value.ReceivedAt`):
    "The member '…' of '…' is a nullable complex property."; set the whole
    nullable complex property instead. Reason: EF Core reads a row whose complex
    property is NULL as `null` or reads the other required members as default
    values, so the single written value would be lost without an error;
  - target selector through a member that is not a complex property, e.g. a
    navigation ("The member '…' is not a complex property of '…'");
  - target selector that is not a member chain on the lambda parameter, e.g.
    `e => e.Count + 1` ("Only simple property access expressions (e => e.Property),
    member access through complex properties (e => e.ComplexProperty.Property) or
    EF.Property calls on the lambda parameter are supported.");
  - `EF.Property` not on the lambda parameter, e.g.
    `EF.Property<long>(e.EffectiveMessage, "ReceivedAt")` ("EF.Property is
    supported only on the lambda parameter, not through a complex property, a
    navigation or another expression."); use member access instead.
- `InvalidOperationException` "The property '…' is not a mapped property on '…'."
  for an unmapped member; for a complex member it names the complex type.
- `ArgumentException`:
  - captured `null` as the value of a whole required complex property (also a
    `null` captured `TimestampPair?` for a required struct complex property), or
    any member access on a captured `null` (also in `filter`): "The member '…' of '…' cannot be read
    because the captured value is null."; pass a non-null value or set the members
    one by one. `n.Value` on a `null` `int?` throws it as well. A null guard
    prevents it (`captured == null ? 0 : captured.Count`,
    `nullableInt.HasValue ? 1 : 2`), also when the guarded part reads a column
    (`captured == null || e.Name == captured.Name` updates all rows for a `null`
    `captured`), because a conditional, `&&` or `||` whose test or left operand
    has no lambda parameter is decided on the client. `EF.Functions` methods are
    always translated to SQL; a query captured with the static type `IQueryable`
    is never executed (the value selector throws `InvalidOperationException`),
    but a query captured as `IEnumerable<T>` runs synchronously during
    translation, without the cancellation token, as a snapshot.
  - same target column set twice, also a whole complex property plus one of its
    members ("The target column '…' is set more than once."), on all providers.
- Nested complex types need settable or `init` members, because EF Core cannot
  bind a nested complex type to a constructor parameter.

### Source can be a temp table

`tempTable.Query` is a valid source. For a temp-table-only row type, register it
via `ConfigureTempTableEntity<T>()` (see `Temp-Tables.md`) so its column names
resolve correctly:

```csharp
await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(rows);

await ctx.Set<Product>().BulkUpdateAsync(
   tempTable.Query,
   e => e.Id,
   f => f.Id,
   b => b.Set(e => e.Count, (e, f) => e.Count + f.Count));
```

### Override the target table

```csharp
await ctx.Set<Product>().BulkUpdateAsync(
   sourceQuery, e => e.Id, f => f.Id,
   b => b.Set(e => e.Name, (e, f) => f.Name),
   options: new SqlServerBulkUpdateFromQueryOptions { TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("Products_Staging", "dbo") });
   // PostgreSQL: new NpgsqlBulkUpdateFromQueryOptions { ... }
   // MySQL:      new MySqlBulkUpdateFromQueryOptions { ... } (no schema, see the notes)
   // SQLite:     new SqliteBulkUpdateFromQueryOptions { ... }
```

## Notes & pitfalls

- **Enable the feature** (`AddBulkOperationSupport()`), or the method throws at
  runtime.
- This is **`DbSet<TTarget>.BulkUpdateAsync(IQueryable source, …)`** — a
  *different* API from `DbContext.BulkUpdateAsync(collection)` (the in-memory
  variant, see `Bulk-Update.md`). Call `ctx.Set<T>()` first to get the `DbSet`.
- You must configure **at least one** `Set` assignment, otherwise it throws
  `ArgumentException`.
- **When to use this vs alternatives:** join another query / composite-key join →
  this API; single-table simple `Where` → EF Core native `ExecuteUpdateAsync`;
  a collection in memory → `Bulk-Update.md`.
- The `filter` and the `Set` value expressions share the same translator.
- SQL Server emits `UPDATE t SET … FROM target INNER JOIN (subquery) AS s ON …`;
  PostgreSQL/SQLite emit `UPDATE target AS t SET … FROM (subquery) AS s WHERE …`;
  MySQL emits `UPDATE target AS t INNER JOIN <source> AS s ON … SET … [WHERE filter]`
  and needs no staging table, so the XA limit of `Bulk-Update.md` does not apply.
  A source query over the target table must not contain a subquery on the target
  table, for example `ctx.Customers.Where(c => ctx.Customers.Any(o => o.Score > c.Score))`.
  MySQL merges the source into the `UPDATE` statement and then rejects the statement
  with error 1093 ("You can't specify target table ... for update in FROM clause").
  A source over the target table without such a subquery works.
- **MySQL:** MySQL has no schemas. With the provider default `SchemaBehavior =
  MySqlSchemaBehavior.Throw`, a target table with a schema throws
  `NotSupportedException` before the statement runs; set `SchemaBehavior` to `Ignore`
  or `Translate`, or remove the schema. A captured date or time value keeps the
  fractional seconds of a column type such as `datetime(6)`.
  `EF.Parameter(list)` needs `EnablePrimitiveCollectionsSupport()` of the MySQL
  provider (Microting), also in a plain EF Core query; without it the query fails with
  "… Primitive collections support has not been enabled.". A captured list or a
  collection parameter works without this setting.
- **MySQL captured `TimeSpan`:** a `TimeSpan` that is rendered as a literal is written as
  `TIME '[-]HH:mm:ss.ffffff'` with the total hours (at least two digits) and always six
  fraction digits, so a negative value and a value of 24 hours or more keep their value.
  MySQL rounds the fraction to the column precision, as for a parameter. A value outside
  `-838:59:59` to `838:59:59` fails with error 1525.
- Returns `Task<int>` — the number of updated rows (`0` if the filter excludes
  everything).
