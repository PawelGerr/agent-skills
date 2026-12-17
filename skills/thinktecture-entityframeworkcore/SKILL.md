---
name: thinktecture-entityframeworkcore
description: >-
  Use when writing or reviewing C# Entity Framework Core code that uses the
  Thinktecture.EntityFrameworkCore packages — bulk insert/update/upsert (also of
  table-per-hierarchy (TPH) inheritance with base and derived entities, and
  returned rows of bulk update/upsert via OUTPUT, RETURNING or a SELECT
  (MySQL)), bulk
  insert/update from a query, temp tables, collection parameters, window
  functions (RowNumber / NTile / aggregates), table hints, nested transactions,
  truncate, multi-tenant databases, runtime schema changes, or migration helpers
  (include columns, clustered PK, IF [NOT] EXISTS) on SQL Server, PostgreSQL,
  MySQL, or SQLite.
---

# Thinktecture.EntityFrameworkCore

A set of EF Core extension packages that add high-performance and convenience
features missing from EF Core itself: **bulk operations**, **temp tables**,
**collection parameters**, **window functions**, **table hints**, **nested
(virtual) transactions**, **dedicated truncate**, **per-tenant databases**, and
**runtime schema changes**.

This skill teaches you (the AI agent) how to **consume** these packages in an
application. It is Markdown guidance only — there is no code to run.

> The library targets **EF Core 11** and **.NET 11**. The extension methods for
> application code live in the root `Thinktecture` namespace, so a single
> `using Thinktecture;` unlocks the entire API surface.

---

## 1. Installation — pick the package for your provider

Install **one** provider package. Each one transitively pulls in the shared
`BulkOperations` and `Relational` layers — do **not** add those by hand.

| Provider | NuGet package | Pulls in |
|----------|---------------|----------|
| SQL Server | `Thinktecture.EntityFrameworkCore.SqlServer` | `…BulkOperations` → `…Relational` + `Microsoft.EntityFrameworkCore.SqlServer` |
| PostgreSQL | `Thinktecture.EntityFrameworkCore.PostgreSQL` | `…BulkOperations` → `…Relational` + `Npgsql.EntityFrameworkCore.PostgreSQL` |
| MySQL (Microting; MariaDB is not tested) | `Thinktecture.EntityFrameworkCore.MySql` | `…BulkOperations` → `…Relational` + `Microting.EntityFrameworkCore.MySql` |
| SQLite | `Thinktecture.EntityFrameworkCore.Sqlite` | `…Sqlite.Core` → `…BulkOperations` → `…Relational` + `Microsoft.EntityFrameworkCore.Sqlite` |

Reference `Thinktecture.EntityFrameworkCore.Sqlite.Core` directly only when the
application brings its own SQLite build: it uses `Microsoft.EntityFrameworkCore.Sqlite.Core`,
which has no native SQLite library. There is no CLI tool and no dotnet tool.

### Versions

Since version 7.0, the major version of the packages equals the major version of EF Core.
Versions 1.x, 2.x, 3.x and 4.x target EF Core 2.2, 3.1, 5 and 6.
- 9.x: EF Core 9, `net8.0` (since 9.1.0 also `net9.0`); SqlServer, Sqlite.
- 10.x: EF Core 10, `net10.0`; SqlServer, Sqlite, Sqlite.Core since 10.0.1,
  PostgreSQL since 10.1.0, MySql since 10.6.0; TPH since 10.6.0.
- 11.x: EF Core 11, `net11.0`; SqlServer, PostgreSQL, MySql, Sqlite, Sqlite.Core.
- From version 7.3 to 10.x, `AddRowNumberSupport` is an obsolete alias of
  `AddWindowFunctionsSupport`. The packages `…Testing`, `…SqlServer.Testing` and
  `…Sqlite.Testing` exist up to version 10.x. Version 11.0 removed the alias and these
  packages.

This skill describes the newest major version.

---

## 2. Setup — enable the features you use

Features are **opt-in**. You enable them on the provider's options builder inside
`UseSqlServer` / `UseNpgsql` / `UseMySql` / `UseSqlite`, or on the outer
`DbContextOptionsBuilder` for the provider-agnostic ones. **A feature that is not
enabled here will throw or silently fail at the call site** — this is the #1
consumer mistake.

```csharp
using Thinktecture; // required for every extension below

services.AddDbContext<MyDbContext>(builder => builder
   .UseSqlServer(connectionString, sql => sql
      .AddBulkOperationSupport()      // bulk insert/update/upsert + temp tables
      .AddWindowFunctionsSupport()    // RowNumber, NTile, windowed aggregates
      .AddCollectionParameterSupport()// pass collections as a query parameter
      .AddTableHintSupport())         // WithTableHints(NoLock, …)  [SQL Server only]
   .AddNestedTransactionSupport());   // provider-agnostic, on the outer builder
```

### Feature-flag → provider availability

| Options-builder method | SQL Server | PostgreSQL | MySQL | SQLite | Enables |
|------------------------|:---:|:---:|:---:|:---:|---------|
| `AddBulkOperationSupport()` | ✔ | ✔ | ✔ ³ | ✔ | Bulk insert/update/upsert, temp tables, truncate |
| `AddWindowFunctionsSupport()` | ✔ | ✔ | ✔ | ✔ ² | `EF.Functions.RowNumber/NTile/…`; does not change `Skip`/`Take`; from version 7.3 to 10.x on SQL Server and SQLite: obsolete alias `AddRowNumberSupport()` |
| `AddCollectionParameterSupport()` | ✔ | ✔ | ✔ | — | Scalar/JSON collection parameters |
| `AddTableHintSupport()` | ✔ | — | — | — | `query.WithTableHints(…)` |
| `AddTenantDatabaseSupport<TFactory>()` | ✔ | — | — | — | Per-tenant database names |
| `AddNestedTransactionSupport()` ¹ | ✔ | ✔ | ✔ | ✔ | Virtual nested transactions |
| `AddSchemaRespectingComponents()` ¹ | ✔ | ✔ | ✔ ⁴ | ✔ | Change default schema at runtime |
| `UseThinktecture{Provider}MigrationsSqlGenerator()` | ✔ | ✔ | — | — | Migration helpers (include cols, clustered PK, IF [NOT] EXISTS) |

¹ Provider-agnostic — call on the outer `DbContextOptionsBuilder`, not the
provider sub-builder.

² On **SQLite**, window functions are limited to `RowNumber` and `NTile`; the
windowed aggregates (`Sum`/`Average`/`Min`/`Max`) are available on **SQL Server,
PostgreSQL and MySQL** only.

³ On **MySQL**, the registration also decides the insert path of every bulk
operation: `AddBulkOperationSupport(useBulkCopy: false, maxParametersPerStatement: 5_000)`.
The default is multi-row `INSERT` statements with at most `maxParametersPerStatement`
parameters (1 to 65,535). `useBulkCopy: true` uses `MySqlBulkCopy`, which needs
`AllowLoadLocalInfile=true` in the connection string and `local_infile=ON` on the
server (→ references/Bulk-Insert.md).

⁴ MySQL has no schemas. The provider option `SchemaBehavior` decides what happens
with a schema; with the default `Throw`, the bulk operations of this library throw
`NotSupportedException` for a table with a schema (→ references/Runtime-Schema.md).

`AddBulkOperationSupport()` and `AddCollectionParameterSupport()` take a
`configureTempTablesForPrimitiveTypes` / `configureCollectionParametersForPrimitiveTypes`
flag (default `true`) that auto-registers temp-table/collection mappings for
primitive types like `int`, `string`, `Guid`.

### Minimal end-to-end example (zero to working)

Two pieces must line up: the **feature flag** (options) and the **call site**.
A plain bulk insert into a regular entity needs nothing else:

```csharp
using Thinktecture;

class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
   public DbSet<Product> Products => Set<Product>();
}

services.AddDbContext<AppDbContext>(builder => builder
   .UseSqlServer(connectionString, sql => sql.AddBulkOperationSupport()));

// Call site — no OnModelCreating change required for a regular entity:
await ctx.BulkInsertAsync(products);   // → references/Bulk-Insert.md
```

A **third** piece — model registration in `OnModelCreating` — is required only
for features that introduce new entity shapes: temp tables
(`modelBuilder.ConfigureTempTableEntity<T>()` → references/Temp-Tables.md) and complex
collection parameters (`ConfigureComplexCollectionParameter<T>()` →
references/Collection-Parameters.md). Each reference file calls out its own setup step.

---

## 3. Feature catalog → reference files

Read the matching file in `references/` before generating non-trivial code.

Provider availability for each feature is in the matrices in §2 and §6.

| Feature | Reference |
|---------|-----------|
| Bulk insert (from in-memory entities) | `references/Bulk-Insert.md` |
| Bulk update (from in-memory entities) | `references/Bulk-Update.md` |
| Bulk insert-or-update (upsert) | `references/Bulk-Insert-or-Update.md` |
| Return the affected rows of bulk update and upsert (projection `output`, `Task<List<TResult>>`; `row.RowNumber` = position of the input entity; SQL Server also `Old` and `Action`; since 10.6.0 and 11.0.0) | `references/Bulk-Operation-Output.md` |
| Entity inheritance: table-per-hierarchy (TPH) entities (base and derived types, discriminator) in bulk insert/update/upsert and temp tables (since 10.6.0 and 11.0.0) | `references/Entity-Inheritance.md` (overview), `references/Bulk-Insert.md` (rules), `references/Bulk-Update.md`, `references/Bulk-Insert-or-Update.md`, `references/Temp-Tables.md` |
| Bulk **insert from a query** | `references/Bulk-Insert-from-Query.md` |
| Bulk **update from a query** | `references/Bulk-Update-from-Query.md` |
| Temp tables | `references/Temp-Tables.md` |
| Collection parameters ("temp tables light") | `references/Collection-Parameters.md` |
| Window functions (RowNumber/NTile/aggregates) | `references/Window-Functions.md` |
| Aggregate functions (GROUP BY: `bit_or`/`bit_and`/`bit_xor`) | `references/Aggregate-Functions.md` |
| Table hints (`NOLOCK`, …) | `references/Table-Hints.md` |
| Nested (virtual) transactions | `references/Nested-Transactions.md` |
| DbContext lifetime, change tracking, detached (disconnected) entities | `references/DbContext-Lifetime-and-Change-Tracking.md` |
| Truncate table | `references/Truncate-Table.md` |
| Per-tenant / cross-database queries | `references/Multi-Tenant-Databases.md` |
| Change default schema at runtime | `references/Runtime-Schema.md` |
| Migration helpers (include cols, clustered PK, IF [NOT] EXISTS, identity) | `references/Migrations.md` |

---

## 4. Choosing the right approach

Several features overlap. Pick deliberately:

### Writing many rows

```
Source of the rows?
├─ In-memory collection (List<T>, array) you already have
│   ├─ Insert only ............... ctx.BulkInsertAsync(entities)            → references/Bulk-Insert.md
│   ├─ Update only ............... ctx.BulkUpdateAsync(entities)            → references/Bulk-Update.md
│   └─ Insert-or-update ......... ctx.BulkInsertOrUpdateAsync(entities)     → references/Bulk-Insert-or-Update.md
│       └─ Skip existing keys (INSERT … ON CONFLICT DO NOTHING): PropertiesToUpdate = IEntityPropertiesProvider.Empty
└─ The result of a LINQ query (server-side, no round-trip to the app)
    ├─ Insert .................... dbSet.BulkInsertAsync(sourceQuery, map)  → references/Bulk-Insert-from-Query.md
    └─ Update .................... dbSet.BulkUpdateAsync(sourceQuery, …)    → references/Bulk-Update-from-Query.md
```

- **A list with base and derived entities** (since 10.6.0 and 11.0.0; TPH
  inheritance, e.g. `List<Shape>` with `Circle` and `Rectangle`): use the same
  in-memory methods with one call for the whole list. The discriminator is
  written from the model and never updated; select members of derived types
  through a cast (`s => ((Circle)s).Radius`).
  TPT and TPC are not supported → references/Entity-Inheritance.md
- **The rows are needed back** (generated ids, computed columns, `rowversion`;
  SQL Server also the old values and the action): pass a projection to
  `ctx.BulkUpdateAsync(entities, options, row => new { row.New.Id, … })` or
  `ctx.BulkInsertOrUpdateAsync(entities, options, row => …)` (all providers; one
  result per affected row, order undefined). Add `row.RowNumber` (zero-based input
  position) to assign the values to the input entities; on PostgreSQL and MySQL an
  upsert then needs a key that is inserted and not nullable (e.g. an alternate key,
  not the generated id). `BulkInsertAsync` returns no rows: use the insert-only
  upsert (`PropertiesToUpdate = IEntityPropertiesProvider.Empty`) with output
  → references/Bulk-Operation-Output.md
- **Bulk from data** (`SqlBulkCopy` / COPY / batched INSERT; MySQL: multi-row
  INSERT or `MySqlBulkCopy`) is the fastest way to push a large in-memory
  collection into the database.
- **Detached entities:** the bulk operations never add or attach the entities and
  never change their state. Detached entities, for example entities that are mapped
  from DTOs, need no `Attach`. The exception is the owner of an owned type in a
  separate table (shadow key), which must be tracked
  → references/DbContext-Lifetime-and-Change-Tracking.md
- **Upsert versus update plus insert:** on SQL Server the upsert is one `MERGE`.
  A bulk update and a following bulk insert are two operations: they need a caller
  transaction to be atomic, and the insert does not skip existing keys. To insert
  only the new keys and skip the existing rows, use the upsert with
  `PropertiesToUpdate = IEntityPropertiesProvider.Empty` (all providers)
  → references/Bulk-Insert-or-Update.md
- **Bulk from query** keeps everything server-side
  (`INSERT … SELECT …` / `UPDATE … FROM …`) — use it when the source rows come
  from the database itself; no data travels to the app and back. Since 10.6.0 and 11.0.0 the
  target selector of `Set`/`Map` can go through complex properties
  (`e => e.Complex.Member`) or name a whole complex property (`e => e.Complex`),
  also a nullable complex property (a `null` value writes NULL into every member
  column).
- **EF Core's native `ExecuteUpdateAsync`/`ExecuteDeleteAsync`** is the right
  choice for a *single-table* set-based update with a simple `Where`. Reach for
  **Bulk-Update-from-Query** instead when the update must **join another query**
  (set target columns from a related source set) or needs composite-key joins.

### Passing a list into a query (e.g. `WHERE Id IN (…)`)

```
What does the query need from the list?
├─ A list of primitive values
│  in one query ................ EF Core's native  .Where(e => ids.Contains(e.Id))
├─ A join against a list, or
│  objects with several columns;
│  no index needed ............. Collection Parameters  → references/Collection-Parameters.md
│                                (ctx.CreateScalarCollectionParameter<T>() /
│                                 CreateComplexCollectionParameter<T>())
└─ A primary key or index, or
   the set in several queries .. Temp Tables  → references/Temp-Tables.md
```

- **Collection parameters** ("temp tables light") need **no `CREATE TABLE`** and
  no disposal — they serialize the list into a single query parameter that the
  database unfolds into a rowset. Best for read-side `JOIN` / `IN` against a list
  (not a table-valued parameter; no user-defined table type).
- **Temp tables** are heavier (DDL + bulk insert + cleanup via
  `await using`) but give you a real, indexable, multi-column table you can join,
  update, and reuse across multiple queries in the same context.

### Deleting all rows of a table

Use the dedicated **`TruncateTableAsync<T>()`** (→ `Truncate-Table.md`), not
`ExecuteDeleteAsync()` — truncate is dramatically faster and resets identity.
Caveats: on **SQL Server**, `TRUNCATE` fails if the table is referenced by a
foreign key; on **PostgreSQL**, pass `cascade: true` to truncate an
FK-referenced table; on **SQLite** it falls back to `DELETE FROM`. On **MySQL**,
`TRUNCATE` fails for an FK-referenced table (error 1701) and commits the current
transaction implicitly, so `TruncateTableAsync<T>()` throws inside a transaction;
`TruncateTableAsync<T>(throwOnTransaction: false)` truncates and commits.

---

## 5. Common pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Feature not enabled in options | `InvalidOperationException` / method missing at runtime | Add the matching `Add…Support()` in `UseXxx(...)` (§2) |
| `AddRowNumberSupport()` after the update to version 11 | CS1061, the method does not exist | Call `AddWindowFunctionsSupport()` (→ references/Window-Functions.md) |
| Temp-table / collection entity not registered | `ArgumentException: The provided type T is not known…`, or column names wrong | Call `modelBuilder.ConfigureTempTableEntity<T>()` / `ConfigureTempTable<…>()` in `OnModelCreating` (→ references/Temp-Tables.md) |
| Querying a temp table after it's disposed | `Invalid object name '#…'` | Keep the `await using` scope open while you query `.Query` |
| Using a feature on the wrong provider | Compile error or `NotSupportedException` | Check the provider matrices in §2 and §6 and the per-feature reference |
| Expecting `BulkInsertAsync(query, …)` to take a `List<T>` | Wrong overload / compile error | `DbContext.BulkInsertAsync(collection)` vs `DbSet.BulkInsertAsync(IQueryable source, map)` are different APIs (§4) |
| Forgetting `using Thinktecture;` | Extension methods not found | Add the single `using Thinktecture;` |
| Window function used directly in `Where` | EF cannot translate / client evaluation | Project the window result, call `.AsSubQuery()`, then `Where` on it (→ references/Window-Functions.md) |
| Windowed aggregate on SQLite | `Sum`/`Average`/`Min`/`Max` fail to translate | SQLite supports only `RowNumber`/`NTile`; compute the aggregate with a correlated subquery or in application code, or run on SQL Server/PostgreSQL/MySQL for native windowed aggregates |
| Owned types in bulk **update**/**upsert** | SQL Server/PostgreSQL/MySQL: `NotSupportedException` ("Temp tables don't support owned entities"; MySQL for separate tables: "MySQL bulk update and upsert do not support owned entities mapped to separate tables."); SQLite upsert with owned types in separate tables: `NotSupportedException` ("…no properties for performing the update") | Bulk insert supports owned entities on all providers. SQLite bulk update supports all owned kinds, SQLite upsert only inlined ones. Otherwise update those columns via native `ExecuteUpdateAsync`, or flatten the owned type into scalar properties (→ references/Bulk-Update.md, references/Bulk-Insert-or-Update.md) |
| TPH collection with an instance whose entity type is not a concrete type of `T` (abstract type, sibling branch of a mid-level `T`) | `InvalidOperationException` ("… is not a concrete entity type of …") while the rows are streamed; earlier rows are already sent | Type the collection as a common base type, or filter the input; use a transaction for atomicity (→ references/Entity-Inheritance.md, references/Bulk-Insert.md) |
| TPH `PropertiesToUpdate` that includes a CLR discriminator | `InvalidOperationException` ("… is the discriminator. It is read-only after it has been saved …") | Remove the discriminator; it is never updated (→ references/Entity-Inheritance.md, references/Bulk-Update.md) |
| TPH `Exclude` of a CLR discriminator in `PropertiesToInsert` or a temp table | `InvalidOperationException` ("… cannot be excluded, because it is written for every row of a table-per-hierarchy (TPH) mapping.") | Keep the discriminator; it is always written with the model value (→ references/Entity-Inheritance.md, references/Bulk-Insert.md) |
| TPH key member (`KeyProperties`/`propertiesToMatchOn`, `IPrimaryKeyPropertiesProvider` of a temp table) that is declared on a derived type, e.g. `((Circle)x).Radius` | `NotSupportedException` ("… cannot be used as a key property …") | Use a key member that is declared on `T` or a base type of `T`; it also works through a cast (`((Circle)x).Id`) (→ references/Entity-Inheritance.md, references/Bulk-Update.md) |
| Cast member `((Derived)x).Member` that an entity type without a discriminator (TPT, TPC, plain class hierarchy) does not have | `NotSupportedException` ("Members of derived types are supported for entity types with a table-per-hierarchy (TPH) mapping only. …") | Use members of `T`; only TPH is supported (→ references/Entity-Inheritance.md, references/Bulk-Insert.md) |
| TPH owned type declared on a derived type | `NotSupportedException` ("The owned type '…' is declared on a derived type of '…'. …") before the first statement | Declare the owned type on the type of the collection or a base type, or write these rows with `SaveChanges` (→ references/Entity-Inheritance.md, references/Bulk-Insert.md) |
| TPH bulk update/upsert or temp table through a derived `T` with an owned type on a base type | `NotSupportedException`: bulk update and upsert on SQL Server/PostgreSQL ("Temp tables don't support owned entities.") and MySQL ("MySQL bulk update and upsert do not support owned entities mapped to separate tables." for a separate table, "Temp tables don't support owned entities." for an inlined owned type) (SQLite update and upsert write the inlined owned columns); "Temp tables don't support owned entities." for a temp table (`BulkInsertIntoTempTableAsync`, `CreateTempTableAsync`) on all providers, also SQLite | Same workaround as for owned types of `T` (→ references/Entity-Inheritance.md, references/Bulk-Update.md, references/Temp-Tables.md) |
| Cast member `((Derived)x).Member` whose nearest mapped base type is not an entity type of the hierarchy (an unmapped subclass resolves to its nearest mapped base type) | `InvalidOperationException` ("… is not an entity type of the hierarchy of …") | Cast to an entity type of the hierarchy (→ references/Entity-Inheritance.md, references/Bulk-Insert.md) |
| TPH root type that is not mapped to a table | `InvalidOperationException` ("… is not mapped to a table.") | Map the hierarchy to a table (→ references/Entity-Inheritance.md, references/Bulk-Insert.md) |
| Replaced `IEntityDataReaderFactory` that implements only the overload without `IEntityType`, used for a TPH entity type | `NotSupportedException` ("… must implement the overload 'Create<T>(DbContext, IEntityType, …)' …") | Implement the overload with `IEntityType` (→ references/Entity-Inheritance.md, references/Bulk-Insert.md) |
| SQL Server upsert of an entity type without a discriminator, with `PropertiesToInsert` set and a custom `IEntityPropertiesProvider` as `PropertiesToUpdate` whose update column is in neither temp table list (`GetPropertiesForTempTable`) | `SqlException` "Invalid column name" from the `MERGE`; TPH entity types are not affected | Return every update column also in the temp table and insert lists (→ references/Bulk-Insert-or-Update.md) |
| SQL Server upsert of an entity with an identity key and the default column lists | `SqlException` "Cannot insert explicit value for identity column in table '…' when IDENTITY_INSERT is set to OFF." | Set `PropertiesToInsert` without the identity column (→ references/Bulk-Insert-or-Update.md) |
| Duplicate keys in the input of a SQL Server bulk update/upsert | `SqlException` 8672 from the `MERGE` when two entities match the same row (the row keeps its values); 2627 when two new entities have the same primary key (no row is inserted) | Deduplicate the input before the call (→ references/Bulk-Insert-or-Update.md) |
| Library version before 10.6.0, or a prerelease version up to 10.6.0-beta05 or 11.0.0-beta03: `TempTableOptions.SqlBulkCopyOptions` without `KeepIdentity` in a SQL Server bulk update/upsert of an entity whose key is an identity column (for example an `int` key by convention, or `UseIdentityColumn()`) | Other rows or no rows are updated, without an error | Update the package (since 10.6.0 and 11.0.0 the library always adds `KeepIdentity`), or keep `SqlBulkCopyOptions.KeepIdentity` (→ references/Bulk-Update.md) |
| SQL Server `BulkInsertIntoTempTableAsync` of an entity whose key is an identity column, with the default `SqlBulkCopyOptions.Default` | The temp table contains generated key values instead of the values of the entities, without an error; a join by the key matches other rows or no rows | Set `SqlBulkCopyOptions = SqlBulkCopyOptions.KeepIdentity` on `SqlServerTempTableBulkInsertOptions` (→ references/Temp-Tables.md) |
| Reading generated ids from the entities after a bulk insert, update or upsert | The ids keep their old value; the operations never write values back into the entities | Bulk update and upsert: use the overload with a projection `output`, e.g. `row => new { row.RowNumber, row.New.Id }`, and assign the values with `entities[r.RowNumber].Id = r.Id`; bulk insert: use the insert-only upsert with `output`, query the rows again by another key, or generate the keys on the client (for example `Guid`) (→ references/Bulk-Operation-Output.md) |
| MySQL upsert with `output` whose key column is store-generated (AUTO_INCREMENT) or is not in the insert list | `NotSupportedException` ("MySQL cannot return the rows of an upsert whose key column … is generated by the database (AUTO_INCREMENT) or is not inserted, …") before the first statement | Match on a key that the upsert inserts and that the database does not generate (`KeyProperties`, e.g. a unique name); the result then contains the generated id. Otherwise call the overload without `output` (→ references/Bulk-Operation-Output.md) |
| Whole-entity projection of an output overload (`row => row.New`, `row => row`, `row => Map(row.New)`, `row => Map(row)`) for an entity with a complex property or an owned type in the same table | `NotSupportedException` before the first statement | Select scalar properties (`row => new { row.New.Id, … }`); members of complex properties and owned types cannot be selected. Separately mapped owned types, shadow properties and navigations are not loaded (→ references/Bulk-Operation-Output.md) |
| Output overload (SQL Server, also the provider-independent one) on a table with an enabled trigger that the model does not declare | `SqlException` error 334 before a row is written | Declare the trigger: `ToTable(t => t.HasTrigger("TR_…"))`, or `ToTable(t => t.UseSqlOutputClause(false))` (→ references/Bulk-Operation-Output.md) |
| PostgreSQL upsert with `output` that uses `RowNumber` (also `row => Map(row)`) and a key column that is not inserted (e.g. a generated id) | `NotSupportedException` ("PostgreSQL cannot return 'RowNumber' for an upsert whose key column '…' is not inserted, …") before the first statement | Match on a key that the upsert inserts (`KeyProperties`), or do not use `RowNumber` (`row => row.New.Id`, `row => Map(row.New)`) (→ references/Bulk-Operation-Output.md) |
| PostgreSQL or MySQL upsert with `output` that uses `RowNumber` (also `row => Map(row)`) and a nullable key property | `NotSupportedException` ("The position of the input entity ('RowNumber') cannot be returned for an upsert whose key property '…' is nullable, …") before the first statement | Match on key properties that are not nullable, or do not use `RowNumber` (→ references/Bulk-Operation-Output.md) |
| PostgreSQL system column (`xmin` through `[Timestamp] uint`/`IsRowVersion()`, `tableoid`) in `KeyProperties`/`propertiesToMatchOn` of a bulk update | `NotSupportedException` ("The PostgreSQL system column '…' cannot be used as a key property of a bulk update.") before the first statement | Match on ordinary columns; use `SaveChanges` for a concurrency check, because bulk update and upsert ignore the token (→ references/Bulk-Update.md) |
| Reading or joining a mapped PostgreSQL system column (`xmin`, `tableoid`) of `tempTable.Query` | No exception, but the value belongs to the temp table, so a join on `{ Id, Version }` gives a wrong result | Store the original value in an ordinary column of a separate temp-table entity (→ references/Temp-Tables.md) |
| Property mapped to the column `__ThinktectureRowNumber` and an output overload that uses `RowNumber` (SQL Server, PostgreSQL) | `NotSupportedException` ("The position of the input entity ('RowNumber') cannot be returned, because the property '…' is mapped to the column '…', …") before the first statement | Map the property to another column, or do not use `RowNumber` (→ references/Bulk-Operation-Output.md) |
| Output overload for an entity with a setter that rejects the default value (`PropertyAccessMode.Property` or no backing field), and a projection that does not read this property | The exception of the setter **after the write** | Read the property in the projection, or let EF Core write the backing field (the default access mode) (→ references/Bulk-Operation-Output.md) |
| Whole-entity projection of an output overload for an abstract TPH `T`, and a returned row whose discriminator belongs to no concrete type of the hierarchy of `T` (NULL, sibling type) | `InvalidOperationException` ("… is abstract, so no entity can be created for the row.") **after the write** | Project members instead of the whole entity (no discriminator is read), or use a concrete `T`; a concrete `T` gets an entity of type `T` for such a row (→ references/Bulk-Operation-Output.md, references/Entity-Inheritance.md) |
| Projection of an output overload that uses the `DbContext` | SQL Server, PostgreSQL, MySQL: `InvalidOperationException` of the concurrency detector (thread safety checks enabled); with the checks disabled the data reader of the statement is still open on the connection; SQLite: the reader of the executor's command is open (not tested) | Return plain values from the projection and use the context after the call (→ references/Bulk-Operation-Output.md) |
| Separately mapped owned type with a shadow key (the default mapping) and a detached owner in a bulk insert | When several owned navigations use the CLR type of the owned type: `InvalidOperationException` ("The entity type '…' uses a shared type and the supplied entity is currently not being tracked. …") | Track the owner in every case: `ctx.Add` the owner before the call; afterwards `ChangeTracker.Clear()` or dispose the context, because the owner stays `Added` (→ references/DbContext-Lifetime-and-Change-Tracking.md) |
| Tracked copies of rows that a bulk operation changed | Stale values; a later `SaveChanges` writes the modified properties of the tracked copy over the bulk change, or "another instance with the same key value is already being tracked" on attach | `AsNoTracking()` for the read, or `ChangeTracker.Clear()` after the bulk write (→ references/DbContext-Lifetime-and-Change-Tracking.md) |
| Values of a nullable shadow property that were not set through `ctx.Entry(entity)` of the `DbContext` that runs the operation | NULL is written without an error | Set the values with `ctx.Entry(entity).Property(name).CurrentValue` before the call |
| Overriding the table with `TableName`/`Schema` or a `ForRootEntity*` factory when owned types are mapped to separate tables | `InvalidOperationException` ("override the table of the root entity only"); the obsolete `TableName`/`Schema` also raise CS0618 | Set `TableNameProvider` instead (`IBulkOperationTableNameProvider.Create(t => ...)` or an own implementation); it is called for the root entity type and for every separately mapped owned type (→ references/Bulk-Insert.md) |
| Replacing the obsolete `TableName = "X"` by `ForRootEntity("X")` | The schema of the EF Core model is dropped and the operation writes to the database default schema | `ForRootEntityWithDefaultSchema("X")` keeps the model schema; `ForRootEntityWithDefaultName(schema)` replaces `Schema` alone; `ForRootEntity(name, schema)` replaces both; for a temp table entity use `ForRootEntity(name, schema)`, because `ForRootEntityWithDefaultSchema` throws there (→ references/Bulk-Insert.md) |
| Query-based `Set`/`Map` target selector through a member that is not a complex property (e.g. a navigation) | `NotSupportedException` ("The member '…' is not a complex property of '…'") | Select a property of the entity or a member through `ComplexProperty` members only (→ references/Bulk-Update-from-Query.md, references/Bulk-Insert-from-Query.md) |
| Query-based `Set`/`Map` of a complex collection, or of a single member through a nullable complex property (e.g. `e => e.OptionalBoundary!.Upper`) | `NotSupportedException` ("The complex collection '…' is not supported" / "The member '…' of '…' is a nullable complex property") | A complex collection is not supported. For a member through a nullable complex property, set the whole nullable complex property instead, because the single written value is lost when EF Core reads a row whose complex property is NULL (→ references/Bulk-Update-from-Query.md) |
| Query-based `Set`/`Map` target selector that is not a member chain on the lambda parameter (e.g. `e => e.Count + 1`, a method call, or `EF.Property` on a complex property) | `NotSupportedException` ("Only simple property access expressions (e => e.Property), member access through complex properties (e => e.ComplexProperty.Property) or EF.Property calls on the lambda parameter are supported" / "EF.Property is supported only on the lambda parameter, not through a complex property, a navigation or another expression") | Select a property or a complex member by member access; call `EF.Property` on the lambda parameter only (→ references/Bulk-Update-from-Query.md) |
| Query-based `Set`/`Map` of the same target column twice, also a whole complex property plus one of its members | `ArgumentException` ("The target column '…' is set more than once" / "The target column '…' is mapped more than once") on all providers | Set a whole complex property or its members, not both (→ references/Bulk-Update-from-Query.md, references/Bulk-Insert-from-Query.md) |
| Query-based `Set`/`Map` with a captured `null` as the value of a whole required (non-nullable) complex property (a nullable complex property accepts `null` and writes NULL), or a member access on a captured `null` without a null guard (e.g. `e.Name == captured.Name`) | `ArgumentException` ("The member '…' of '…' cannot be read because the captured value is null" / "The expression cannot be evaluated because a captured value is null") | Set the members one by one or pass a non-null value; add a null guard (`captured == null ? 0 : captured.Count`, `captured == null \|\| e.Name == captured.Name`; a test without the lambda parameter is decided on the client), or check for `null` before the call (→ references/Bulk-Update-from-Query.md) |
| Query-based `Set`/`Map` value whose client-side evaluation throws for a reason other than a captured `null` (e.g. a captured method call that throws) | `InvalidOperationException` ("The expression '…' cannot be evaluated on the client: …", original exception as inner exception) | Fix the captured value or the method it calls, or compute the value before the call (→ references/Bulk-Update-from-Query.md, references/Bulk-Insert-from-Query.md) |
| Query-based `Set`/`Map` of a whole complex property whose writable members are all generated by the database (`GetBeforeSaveBehavior() == Ignore`, e.g. computed columns); checked per entry | `ArgumentException` ("No column can be written, because every member of the selected complex properties is generated (PropertySaveBehavior.Ignore)") | Set the generated members explicitly or remove the whole-property `Set`/`Map` (→ references/Bulk-Update-from-Query.md, references/Bulk-Insert-from-Query.md) |
| Query-based `Set`/`Map` of a single member whose value is a member access on a conditional or coalesce over complex values (e.g. `.Set(e => e.Boundary.Lower, (e, s) => (boundary ?? s.Boundary).Lower)`) | `InvalidOperationException` ("Could not translate value expression") when the captured branch is selected | Write the conditional per member (`boundary == null ? s.Boundary.Lower : boundary.Lower`), or set the whole complex property; a conditional or a coalesce for a whole complex property is supported (→ references/Bulk-Update-from-Query.md) |
| Query-based `Set`/`Map` value or `filter` with `ids.Contains(f.Id, comparer)` (a comparer argument together with a column) | `InvalidOperationException` ("Could not translate filter expression" / "Could not translate value expression") | Drop the comparer: `ids.Contains(f.Id)` renders `IN (...)`. A comparer works only in a subtree without `e`/`f`, which is evaluated on the client (`ids.Contains(3, comparer)`) (→ references/Bulk-Update-from-Query.md, references/Bulk-Insert-from-Query.md) |
| Lambda over a captured collection that uses the lambda parameter `e`/`f` (e.g. `items.Where(i => i.Id == f.Id).Any()`) | EF Core `InvalidOperationException` ("... could not be translated ...") | Keep `e`/`f` outside the lambda (`items.Select(i => i.Id).Contains(f.Id)` renders `IN (...)`), or join a temp table / use a collection parameter in the source query (→ references/Bulk-Update-from-Query.md, references/Bulk-Insert-from-Query.md, references/Temp-Tables.md) |
| Truncating an FK-referenced table | `TRUNCATE` fails (SQL Server; MySQL error 1701) | Remove/disable the FK, or use PostgreSQL `cascade: true`; SQLite uses `DELETE FROM` and is unaffected |
| MySQL `TruncateTableAsync<T>()` inside a transaction (also a `TransactionScope`) | `InvalidOperationException` ("TRUNCATE TABLE commits the current transaction in MySQL. …") | Complete the transaction first, or call `TruncateTableAsync<T>(throwOnTransaction: false)`, which commits the transaction implicitly; pass the argument by name when the PostgreSQL package is referenced as well (CS0121) (→ references/Truncate-Table.md) |
| MySQL table with a schema (model schema or `TableNameProvider`) while the provider option `SchemaBehavior` is `Throw` (the default) | `NotSupportedException` ("… but MySQL has no schemas. Set 'SchemaBehavior' in 'UseMySql' …") before the first statement | Remove the schema, or set `SchemaBehavior` to `MySqlSchemaBehavior.Ignore` or `Translate` (→ references/Bulk-Insert.md, references/Runtime-Schema.md) |
| MySQL bulk update/upsert inside a `TransactionScope` with `UseXaTransactions=true` (the MySqlConnector default) | `NotSupportedException` ("Bulk update and upsert cannot run inside an XA transaction …"), inner `MySqlException` 4091 | Set `UseXaTransactions=false`, use a `DbContext` transaction, or set `xa_detach_on_prepare=OFF` on the server (→ references/Bulk-Update.md) |
| MySQL `useBulkCopy: true` without `AllowLoadLocalInfile=true`, or bulk copy rows with warnings | `NotSupportedException` ("… requires 'AllowLoadLocalInfile=true' …"); `InvalidOperationException` ("MySqlBulkCopy inserted n of m rows. …") | Add `AllowLoadLocalInfile=true` and enable `local_infile` on the server; fix the values that MySQL truncates or rejects (→ references/Bulk-Insert.md) |
| MySQL `maxParametersPerStatement` / `MaxParametersPerStatement` outside 1 to 65,535 | `ArgumentOutOfRangeException` | Use a value between 1 and 65,535 (default 5,000) (→ references/Bulk-Insert.md) |
| Duplicate keys in the input of a MySQL bulk update/upsert | `MySqlException` 1062 (with bulk copy: "… only n was/were inserted"); not detected for a NULL key part, a TEXT/BLOB/JSON key, or an AUTO_INCREMENT key in upsert | Deduplicate the input before the call (→ references/Bulk-Update.md) |
| MySQL upsert that updates an existing row to reference a new row of the same input | `MySqlException` 1452 (foreign key), because the UPDATE runs before the INSERT | Upsert the referenced rows in an earlier call (→ references/Bulk-Insert-or-Update.md) |
| MySQL temp table or collection parameter joined to a table with another collation than the model | `MySqlException` 1267 ("Illegal mix of collations") | Configure the collation of the database in the model (`modelBuilder.UseCollation(...)` or per entity/property) (→ references/Temp-Tables.md) |
| MySQL temp table referenced twice in one statement (self-join, `EXISTS`, `UNION`) | `MySqlException` 1137 ("Can't reopen table") | Split the query, or copy the rows into a second temp table (→ references/Temp-Tables.md) |
| MySQL temp table whose name equals a table of the model (e.g. `DefaultTempTableNameProvider` for a regular entity) | `NotSupportedException` ("The temporary table name '…' is the name of a table of the model. …") before the first statement, because a MySQL temporary table hides the table with the same name | Keep `ReusingTempTableNameProvider` (the default), use a temp table entity, or use an `ITempTableNameProvider` that returns a name that is not a table of the model (→ references/Temp-Tables.md) |
| MySQL temp table without a primary key while `sql_require_primary_key=ON` (`BulkInsertValuesIntoTempTableAsync`, keyless entities) | `MySqlException` 3750 | Set `PrimaryKeyCreation = IPrimaryKeyPropertiesProvider.AdaptiveForced` (NOT NULL columns, `HasMaxLength` on strings, distinct rows), or use an entity with a key (→ references/Temp-Tables.md) |
| MySQL collection parameter of `byte[]` values | No error, but no value matches a binary column, because the JSON contains Base64 text | `byte[]` is not supported in MySQL collection parameters; use a temp table instead (→ references/Collection-Parameters.md) |
| MySQL `TransactionScope` without `TransactionOptions` | All statements in the scope run with SERIALIZABLE (more locks, lock wait timeouts, deadlocks), also with XA | Pass `new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted }` or another level to the scope (→ references/Bulk-Insert.md) |
| MySQL query-based bulk update whose source query has a subquery on the target table | `MySqlException` 1093 ("You can't specify target table … for update in FROM clause") | Remove the subquery on the target from the source query (→ references/Bulk-Update-from-Query.md) |
| Many MySQL bulk inserts into tables with different names on one long-lived connection, or with `ConnectionReset=false` | `MySqlException` 1461 (`max_prepared_stmt_count`), because MySqlConnector keeps prepared statements until the connection is reset | Keep `ConnectionReset=true`, avoid many distinct table names on long-lived connections, or use `useBulkCopy: true` (→ references/Bulk-Insert.md) |
| `IfNotExists()`/`IfExists()` on `CreateIndex`/`DropIndex` of a SQL Server full-text index | `NotSupportedException` during SQL generation | Omit the check for full-text indexes; a full-text index cannot be found by its name (→ references/Migrations.md) |

---

## 6. Provider feature matrix (quick reference)

| Feature | SQL Server | PostgreSQL | MySQL | SQLite |
|---------|:---:|:---:|:---:|:---:|
| Bulk Insert / Update / Upsert | ✔ | ✔ | ✔ | ✔ |
| Bulk Insert / Update from Query | ✔ | ✔ | ✔ | ✔ |
| Return the affected rows of bulk update / upsert (`output`) | ✔ | ✔ | ✔ ³ | ✔ |
| Input position (`RowNumber`) of the returned rows | ✔ | ✔ ⁴ | ✔ ³ ⁴ | ✔ |
| TPH inheritance in entity-based bulk operations and temp tables | ✔ | ✔ | ✔ | ✔ |
| Temp Tables | ✔ | ✔ | ✔ | ✔ |
| Collection Parameters | ✔ | ✔ | ✔ | — |
| Window Functions | ✔ | ✔ | ✔ | ✔ ¹ |
| Bitwise Aggregates (`BitOr`/`BitAnd`/`BitXor`) | — | ✔ | ✔ | — |
| Table Hints | ✔ | — | — | — |
| Nested Transactions | ✔ | ✔ | ✔ | ✔ |
| Tenant Databases | ✔ | — | — | — |
| Truncate Table | ✔ | ✔ | ✔ | ✔ |
| Runtime Schema Change | ✔ | ✔ | ✔ ² | ✔ |
| Migrations `IfExists()`/`IfNotExists()` | ✔ | ✔ | — | — |

¹ SQLite window functions are limited to `RowNumber`/`NTile` — see the §2
footnote for details.

² MySQL has no schemas; see footnote ⁴ in §2.

³ MySQL reads the rows with an extra `SELECT … FOR SHARE OF d` in the same
transaction; not for an upsert whose key column is store-generated or not
inserted.

⁴ `RowNumber` in an upsert: PostgreSQL not with a key column that is not
inserted or with a nullable key property; MySQL not with a nullable key
property (in addition to ³).

For current documentation snippets you can also use the **Context7
MCP** server with library id `/pawelgerr/thinktecture.entityframeworkcore`.
