# Collection Parameters ("temp tables light")

Turn an in-memory collection into an `IQueryable<T>` that the database unfolds
into a rowset — pass a `List<Guid>`, `int[]`, or a list of small objects into a
query and `JOIN` / `Contains` against it. The collection is serialized to **one
JSON parameter**; there is **no `CREATE TABLE`, no bulk insert, and no disposal**.
No table-valued parameters (TVP) and no user-defined table type.

> **vs Temp Tables** — Temp tables give you a real, indexable, multi-column,
> primary-keyed table (DDL + bulk insert + `await using` cleanup). Collection
> parameters are lighter: a single query parameter, nothing to dispose. Prefer
> collection parameters for read-side `IN` / a single `JOIN`; reach for
> **Temp Tables** (`Temp-Tables.md`) when you need indexes, a PK, or to reuse a
> set across many queries.
>
> **vs EF Core's native `.Where(e => ids.Contains(e.Id))`**: the native
> translation depends on the provider, on the EF Core version and on
> `UseParameterizedCollectionMode`. SQL Server sends one JSON parameter
> (`OPENJSON`) with EF Core 8 and 9, and one parameter per value by default with
> EF Core 10 and newer. PostgreSQL sends one array parameter (`= ANY`). A
> collection parameter is one JSON parameter in every EF Core version, supports
> objects with several columns, and gives an `IQueryable<T>` for joins.

**SQL Server, PostgreSQL and MySQL only.** SQLite is **not** supported — SQLite
consumers should use **Temp Tables** (`Temp-Tables.md`) instead. SQL Server requires
JSON support (SQL Server 2016+ / Azure SQL). MySQL requires `JSON_TABLE` (MySQL
8.0.4+); for an older configured server version, the first use of the `DbContext`
throws `InvalidOperationException` (EF Core validates the options when it builds the
service provider).

**Enable:** `AddCollectionParameterSupport()` (on the `UseSqlServer` / `UseNpgsql` /
`UseMySql` sub-builder).
**Namespace:** `using Thinktecture;`

## Enabling support

```csharp
using Thinktecture;

services.AddDbContext<MyDbContext>(builder => builder
   // SQL Server
   .UseSqlServer(connectionString, sql => sql.AddCollectionParameterSupport())
   // PostgreSQL
   // .UseNpgsql(connectionString, npgsql => npgsql.AddCollectionParameterSupport())
   // MySQL
   // .UseMySql(connectionString, serverVersion, mySql => mySql.AddCollectionParameterSupport())
);
```

SQL Server and PostgreSQL expose the same signature; MySQL has no
`useDeferredSerialization`:

```csharp
// SQL Server
SqlServerDbContextOptionsBuilder AddCollectionParameterSupport(
   this SqlServerDbContextOptionsBuilder sqlServerOptionsBuilder,
   JsonSerializerOptions? jsonSerializerOptions = null,
   bool addCollectionParameterSupport = true,
   bool configureCollectionParametersForPrimitiveTypes = true,
   bool useDeferredSerialization = false);

// PostgreSQL
NpgsqlDbContextOptionsBuilder AddCollectionParameterSupport(
   this NpgsqlDbContextOptionsBuilder npgsqlOptionsBuilder,
   JsonSerializerOptions? jsonSerializerOptions = null,
   bool addCollectionParameterSupport = true,
   bool configureCollectionParametersForPrimitiveTypes = true,
   bool useDeferredSerialization = false);

// MySQL
MySqlDbContextOptionsBuilder AddCollectionParameterSupport(
   this MySqlDbContextOptionsBuilder builder,
   JsonSerializerOptions? jsonSerializerOptions = null,
   bool addCollectionParameterSupport = true,
   bool configureCollectionParametersForPrimitiveTypes = true);
```

- `jsonSerializerOptions` — pass your own `System.Text.Json` options (custom
  converters, naming policy) to control how values/objects are serialized into
  the JSON parameter.
- `configureCollectionParametersForPrimitiveTypes` (default `true`) —
  auto-registers scalar parameters for common primitives (`int`, `long`, `Guid`,
  `bool`, `decimal`, `string`, `DateTime`, …), so you usually don't need to
  register them yourself.
- `useDeferredSerialization` (default `false`) — when `false`, the collection is
  serialized eagerly at the moment `CreateScalar/ComplexCollectionParameter` is
  called; when `true`, serialization is deferred until the query actually
  executes.

## Step 0 (sometimes required): register the parameter type in `OnModelCreating`

Primitive scalar types are registered automatically (see flag above). You must
register explicitly for:

- **complex/object collections** — always (`ConfigureComplexCollectionParameter<T>`),
- **scalar types that need configuration** (precision, value converters, or
  custom types not covered by the primitive defaults).

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
   base.OnModelCreating(modelBuilder);

   // Scalar with extra configuration:
   modelBuilder.ConfigureScalarCollectionParameter<decimal>(builder =>
      builder.Property(e => e.Value).HasPrecision(10, 5));

   // Complex object (always required) — property names must match JSON:
   modelBuilder.ConfigureComplexCollectionParameter<ProductFilter>();
}
```

## API

```csharp
// Scalar collection (list of primitives) → IQueryable<T>.
IQueryable<T> CreateScalarCollectionParameter<T>(
   this DbContext ctx, IReadOnlyCollection<T> values, bool applyDistinct = true);

// Complex collection (list of objects) → IQueryable<T>.
IQueryable<T> CreateComplexCollectionParameter<T>(
   this DbContext ctx, IReadOnlyCollection<T> objects, bool applyDistinct = true)
   where T : class;
```

`applyDistinct` defaults to `true` — it adds `DISTINCT` over the unfolded rowset.
**Keep it `true`** unless you need duplicates: it yields markedly better
execution plans.

Model-builder registration:

```csharp
void ConfigureScalarCollectionParameter<T>(
   this ModelBuilder modelBuilder,
   Action<EntityTypeBuilder<ScalarCollectionParameter<T>>>? buildAction = null);

void ConfigureComplexCollectionParameter<T>(
   this ModelBuilder modelBuilder,
   Action<EntityTypeBuilder<T>>? buildAction = null) where T : class;
```

Key types:

| Type | Purpose |
|------|---------|
| `ScalarCollectionParameter<T>` | `record ScalarCollectionParameter<T>(T Value)` — the keyless entity backing a scalar parameter; you query the `T` directly, not this wrapper |
| `JsonCollectionParameter` (SQL Server) / `NpgsqlJsonCollectionParameter` (PostgreSQL) | internal: the JSON-serialized parameter sent to the DB (`OPENJSON` on SQL Server, JSON functions on PostgreSQL). Not used directly by consumers |

## Examples

### SQL Server — `WHERE Id IN (large list)`

```csharp
using Thinktecture;

List<Guid> productIds = GetIds(); // potentially thousands

IQueryable<Guid> idsParam = ctx.CreateScalarCollectionParameter(productIds);

var products = await ctx.Products
   .Where(p => idsParam.Contains(p.Id))
   .ToListAsync();
// → single JSON parameter unfolded via OPENJSON, not N inlined parameters
```

### SQL Server — `JOIN` against a list of objects

```csharp
using Thinktecture;

// Register once in OnModelCreating:
//   modelBuilder.ConfigureComplexCollectionParameter<ProductFilter>();
public record ProductFilter(Guid Id, int MinCount);

var filters = new[]
{
   new ProductFilter(id1, 10),
   new ProductFilter(id2, 50),
};

IQueryable<ProductFilter> filterParam = ctx.CreateComplexCollectionParameter(filters);

var matches = await ctx.Products
   .Join(filterParam,
         p => p.Id,
         f => f.Id,
         (p, f) => new { p.Name, f.MinCount })
   .Where(x => x.MinCount > 0)
   .ToListAsync();
```

### PostgreSQL — identical consumer code

The call shape is the same; only the enabling line differs.

```csharp
using Thinktecture;

// builder.UseNpgsql(conn, npgsql => npgsql.AddCollectionParameterSupport());

List<int> productIds = GetIds();

IQueryable<int> idsParam = ctx.CreateScalarCollectionParameter(productIds);

var products = await ctx.Products
   .Where(p => idsParam.Contains(p.Id))
   .ToListAsync();
```

```csharp
// Complex collection JOIN on PostgreSQL — same API as SQL Server.
var filterParam = ctx.CreateComplexCollectionParameter(filters);

var matches = await ctx.Products
   .Join(filterParam, p => p.Id, f => f.Id, (p, f) => new { p.Name, f.MinCount })
   .ToListAsync();
```

### Custom JSON serialization

Property names of the .NET type must match the JSON property names. With default
`System.Text.Json` they line up automatically; otherwise use
`[JsonPropertyName]` or pass `JsonSerializerOptions` to
`AddCollectionParameterSupport`.

```csharp
public record ProductFilter(
   [property: JsonPropertyName("Id")] Guid Id,
   int MinCount);

// or globally:
var jsonOptions = new JsonSerializerOptions { /* converters, naming policy */ };
builder.UseSqlServer(conn, sql => sql.AddCollectionParameterSupport(jsonOptions));
```

## Notes & pitfalls

- **SQL Server, PostgreSQL and MySQL only.** No SQLite support — use **Temp Tables** there.
- **Keep `applyDistinct: true`** (the default). It produces far better execution
  plans; only set `false` when you genuinely need duplicate rows.
- **Complex types must be registered** via `ConfigureComplexCollectionParameter<T>()`
  in `OnModelCreating`, and the type must be a reference type (`class`/`record`).
  Forgetting this throws at the call site.
- **Pass `IReadOnlyCollection<T>`** — `List<T>`, arrays, etc. work; a lazy
  `IEnumerable<T>` does not match the signature.
- **JSON property names must match** the .NET property names. Mismatches yield
  `null`/default columns silently; fix with `[JsonPropertyName]` or custom
  `JsonSerializerOptions`.
- **Reuse the returned `IQueryable<T>`** freely within the same `DbContext`; it's
  just a query, there's nothing to dispose (unlike a temp table reference).
- Behind the scenes: the collection becomes one JSON parameter, expanded by
  `OPENJSON` (SQL Server), PostgreSQL's JSON functions or `JSON_TABLE` (MySQL) —
  hence the single, cache-friendly parameter regardless of list size.
- **MySQL `JSON_TABLE`:** every column uses `PATH '…' ERROR ON ERROR`, so a value that
  does not fit the column type raises an error (3156, 3666 or 3669) instead of NULL; a
  JSON `null` and a missing property stay NULL. `decimal`, `TimeSpan`, `DateTime` and
  `DateTimeOffset` are serialized as strings, because `JSON_TABLE` reads numbers as
  DOUBLE and rejects the .NET formats. A `DateTimeOffset` is sent as its UTC value
  `yyyy-MM-dd HH:mm:ss.ffffff`, the form in which the provider stores it, so a
  comparison works in every session time zone; fractions below one microsecond are
  truncated. `byte[]` is not supported: the JSON contains Base64 text, which never equals a
  binary column. The string columns get the charset and collation of the model;
  a database with another collation needs the same collation in the model, otherwise
  comparisons fail with error 1267. A `Guid` collection with `GuidFormat=Binary16`
  raises error 3669. A parameter with a `_bin` collation compares case-sensitively
  with a `_ci` column and cannot use the index of that column. `EF.Parameter(list)` needs `EnablePrimitiveCollectionsSupport()` of the MySQL
  provider (Microting), also in a plain EF Core query; without it the query fails with
  "… Primitive collections support has not been enabled.". A captured list or a
  collection parameter works without this setting.
