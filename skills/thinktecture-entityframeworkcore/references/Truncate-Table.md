# Truncate Table

Remove **all** rows from a table in one dedicated operation. On SQL Server,
PostgreSQL and MySQL this issues `TRUNCATE TABLE` (a minimally-logged metadata operation
that also **resets the identity/auto-increment seed**); on SQLite — which has no
`TRUNCATE` — it issues a single `DELETE FROM <table>`.

> Prefer this over EF Core's `ExecuteDeleteAsync()` when you want to clear the
> **entire** table: `TRUNCATE` is dramatically faster (it deallocates pages
> instead of logging per-row deletes) and resets the identity seed.
> `ExecuteDeleteAsync()` is the right tool only when you need a **conditional**
> delete (a `Where` filter) — `TruncateTableAsync` takes no predicate.

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`.
**Namespace:** `using Thinktecture;`

## API

The provider-agnostic methods are on `DbContext`:

```csharp
Task TruncateTableAsync<T>(
   this DbContext ctx,
   CancellationToken cancellationToken = default) where T : class;

Task TruncateTableAsync(
   this DbContext ctx,
   Type type,
   CancellationToken cancellationToken = default);
```

PostgreSQL adds two extra overloads with a `cascade` flag (in the same
`Thinktecture` namespace, via `NpgsqlBulkOperationsDbContextExtensions`):

```csharp
Task TruncateTableAsync<T>(
   this DbContext ctx,
   bool cascade,
   CancellationToken cancellationToken = default) where T : class;

Task TruncateTableAsync(
   this DbContext ctx,
   Type type,
   bool cascade,
   CancellationToken cancellationToken = default);
```

MySQL adds two overloads with a `throwOnTransaction` flag (namespace `Thinktecture`,
class `MySqlBulkOperationsDbContextExtensions`); the flag has no default value:

```csharp
Task TruncateTableAsync<T>(
   this DbContext ctx,
   bool throwOnTransaction,
   CancellationToken cancellationToken = default) where T : class;

Task TruncateTableAsync(
   this DbContext ctx,
   Type type,
   bool throwOnTransaction,
   CancellationToken cancellationToken = default);
```

On MySQL, `TRUNCATE TABLE` commits the current transaction implicitly. Therefore the
provider-agnostic `TruncateTableAsync<T>()` throws `InvalidOperationException` when a
transaction is active (the `DbContext` transaction, `Transaction.Current` or an enlisted
transaction). `throwOnTransaction: false` truncates anyway and MySQL commits the
transaction. When the PostgreSQL package is referenced as well, pass the flag by name
(`throwOnTransaction: false`), otherwise the call is ambiguous with `cascade` (CS0121).

## Examples

### Clear a table

```csharp
using Thinktecture;

await ctx.TruncateTableAsync<Product>();
```

SQL Server / PostgreSQL:

```sql
TRUNCATE TABLE [dbo].[Products];
```

SQLite (no `TRUNCATE` in SQLite):

```sql
DELETE FROM "Products";
```

### Truncate by runtime `Type`

```csharp
await ctx.TruncateTableAsync(typeof(Product));
```

### PostgreSQL — `CASCADE`

PostgreSQL refuses to truncate a table that has foreign-key references from
other tables unless `CASCADE` is given. Pass `cascade: true` to also truncate
the dependent tables:

```csharp
await ctx.TruncateTableAsync<Product>(cascade: true);
```

```sql
TRUNCATE TABLE "Products" CASCADE;
```

## Notes & pitfalls

- **Enable the feature** (`AddBulkOperationSupport()`), or the method throws at
  runtime.
- **No filter.** `TruncateTableAsync` always clears the whole table. For a
  conditional delete use EF Core's native `ExecuteDeleteAsync()` with a `Where`.
- **Resets identity/auto-increment** (SQL Server & PostgreSQL `TRUNCATE`). On
  SQLite the operation is a `DELETE`, so it is *not* minimally logged and does
  not reset `AUTOINCREMENT` the same way — don't rely on identity reset there.
- **Foreign keys:** SQL Server `TRUNCATE` fails if the table is referenced by a
  foreign key. PostgreSQL needs `cascade: true` to truncate referenced tables.
  MySQL fails with error 1701, also when the referencing table is empty (so the owner
  of an owned type in a separate table cannot be truncated); MySQL has no `CASCADE`.
  SQLite (via `DELETE`) still enforces FK constraints if enabled.
- **MySQL transactions not detected:** a raw `START TRANSACTION` or `autocommit=0`, a
  direct `EnlistTransaction` with `UseXaTransactions=false`, and a `TransactionScope`
  without `TransactionScopeAsyncFlowOption.Enabled` after a thread switch. `TRUNCATE`
  commits them without an error. Inside XA (`UseXaTransactions=true`) MySQL rejects
  `TRUNCATE` with error 1399.
- **MySQL schema:** with the provider default `SchemaBehavior = Throw`, a table with a
  schema throws `NotSupportedException`.
- The MySQL `throwOnTransaction` overloads call the MySQL executor directly; a
  custom `ITruncateTableExecutor` registration applies only to the provider-agnostic
  methods.
- Truncating an already-empty table is a no-op and does not throw.
