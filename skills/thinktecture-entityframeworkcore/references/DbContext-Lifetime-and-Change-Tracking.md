# DbContext Lifetime and Change Tracking

The bulk operations, the temp tables and the *from-query* operations write to the
database directly and return the number of affected rows (bulk update and upsert:
or the affected rows with a projection `output`, see `Bulk-Operation-Output.md`;
the returned entities are not tracked). This page describes
how these operations interact with the change tracker of EF Core and how to manage the lifetime
of the `DbContext`.

## Rules

- No bulk operation calls `Add` or `Attach`, and no bulk operation changes the state
  of an entity. `ChangeTracker.Clear()` is not required for a bulk operation to be
  correct.
- Statements per provider:

  | Operation | SQL Server | PostgreSQL | MySQL | SQLite |
  |-----------|-----------|-----------|-------|--------|
  | Bulk insert | `SqlBulkCopy` | `COPY` (binary import) | multi-row `INSERT` or `MySqlBulkCopy` | batched `INSERT` |
  | Bulk update | temp table + `MERGE` | temp table + `UPDATE … FROM` | temp table + `UPDATE … JOIN` | `UPDATE` |
  | Bulk insert-or-update | temp table + `MERGE` | temp table + `INSERT … SELECT … ON CONFLICT` | temp table + `UPDATE … JOIN`, `DELETE`, `INSERT … SELECT` | `INSERT … ON CONFLICT` |
  | From query | `UPDATE … FROM (…)` / `INSERT … SELECT` | `UPDATE … FROM (…)` / `INSERT … SELECT` | `UPDATE … JOIN (…)` / `INSERT … SELECT` | `UPDATE … FROM (…)` / `INSERT … SELECT` |

- **Detached (disconnected) entities:** the entities do not have to be attached or
  added. They can be new instances, for example instances that are mapped from DTOs.
  After the call, the state of a detached entity is still `Detached`. The one
  exception is the owner of an owned type in a separate table (see below).
- **Two cases read the change tracker:**
  - **Shadow properties.** The values are read through `ctx.Entry(entity)` of the
    `DbContext` that runs the operation. Set them with
    `ctx.Entry(entity).Property("Name").CurrentValue = value` on that `DbContext`
    before the call; `Add` or `Attach` is not required. The entity stays `Detached`.
    When the values of a nullable shadow property were not set, NULL is written
    without an error. EF Core creates a change tracker entry for every such entity,
    so use a short-lived `DbContext` or call `ChangeTracker.Clear()`. The TPH
    discriminator is not read from the change tracker (`Entity-Inheritance.md`).
  - **Owned types in separate tables.** Such an owned type has a shadow key by
    default, and the key is read through the change tracker. The owner must be
    tracked before a bulk insert, for example with `ctx.Add(owner)`. When several owned
    navigations use the CLR type of the owned type and the owner is not tracked, EF Core
    throws `InvalidOperationException` ("The entity type '…' uses a shared type and the
    supplied entity is currently not being tracked. …"). Track the owner in every case.
    The library does not change the state: an added owner is still `Added` after the
    bulk insert. A later `SaveChanges` on the same `DbContext` tries to insert the rows
    again and fails with a `DbUpdateException` because of a duplicate key when the
    application sets the key value. Call `ChangeTracker.Clear()` or dispose the
    `DbContext` after the bulk insert.
- Prefer a short-lived `DbContext` per unit of work (the scoped DI lifetime).

## Examples

```csharp
// Detached entities from DTOs: no Attach, no Update. The instances stay Detached.
var customers = dtos.Select(dto => new Customer { Id = dto.Id, Name = dto.Name }).ToList();
await ctx.BulkInsertOrUpdateAsync(customers);

// Shadow property: set the value on the DbContext that runs the operation.
var product = new Product { Id = id, Name = "Name" };
ctx.Entry(product).Property("CreatedBy").CurrentValue = "importer";
await ctx.BulkInsertAsync(new[] { product });

// Owned type in a separate table: track the owner, clear the tracker afterwards.
ctx.Add(order);
await ctx.BulkInsertAsync(new[] { order });
ctx.ChangeTracker.Clear(); // otherwise a later SaveChanges tries to insert the rows again

// Read the rows back without the identity map.
var rows = await ctx.Customers.AsNoTracking().ToListAsync();
```

## Notes & pitfalls

- **Mixing bulk operations with `SaveChanges`:** entities that are already tracked
  for the changed rows are stale after a bulk write. A later `SaveChanges` can
  overwrite the bulk changes or throw a concurrency exception. Call
  `ChangeTracker.Clear()` (or reload the entities) after the bulk write.
- **Re-querying rows you just bulk-modified:** a tracking query returns the old,
  tracked instance instead of the database values, and an attach throws "another
  instance with the same key value is already being tracked". Use `AsNoTracking()`
  for the read, or clear the tracker first.
- **Temp tables:** a keyless temp table entity (the default) is never tracked. The
  query of `BulkInsertIntoTempTableAsync` has `AsNoTracking()` for an entity with a
  primary key. A query that you build yourself over a table of `CreateTempTableAsync`
  is a tracking query for an entity with a primary key, so add `AsNoTracking()`.
  Prefer keyless classes made for temp tables (`Temp-Tables.md`).
- **From query:** the source query runs on the server and is never materialized, so
  its tracking behavior has no effect. Tracked copies of the changed rows are stale
  afterwards, as for every bulk write.
- **Long-lived contexts:** a `DbContext` that runs many tracking queries keeps every
  tracked entity. Call `ChangeTracker.Clear()` between batches or use
  `AsNoTracking()`.
- `DbContext` is not thread-safe. Never share one instance across threads.
