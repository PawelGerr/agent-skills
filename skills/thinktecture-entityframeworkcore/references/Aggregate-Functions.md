# Aggregate Functions (GROUP BY)

GROUP BY aggregate helpers for PostgreSQL and MySQL, exposed via `EF.Functions`. Require `using Thinktecture;`.
**Always available** on the PostgreSQL and MySQL providers — no setup/feature flag.
PostgreSQL: `NpgsqlAggregateDbFunctionsExtensions`; MySQL: `MySqlAggregateDbFunctionsExtensions`.

## Bitwise aggregates — `bit_or` / `bit_and` / `bit_xor`

| Method | SQL | Returns |
|--------|-----|---------|
| `EF.Functions.BitOr(g.Select(e => e.Col))`  | `bit_or(col)`  | bitwise OR of the group |
| `EF.Functions.BitAnd(g.Select(e => e.Col))` | `bit_and(col)` | bitwise AND of the group |
| `EF.Functions.BitXor(g.Select(e => e.Col))` | `bit_xor(col)` | bitwise XOR of the group (PostgreSQL 14+) |

Generic `BitOr<T>(IEnumerable<T>)` returning `T`. Supported `T`: `short`/`int`/`long`, their
nullable forms, and `[Flags]` enums backed by an integer type (the enum round-trips).

```csharp
var flagsPerOwner = await ctx.Objects
   .GroupBy(o => o.OwnerId)
   .Select(g => new
   {
      OwnerId = g.Key,
      Flags   = EF.Functions.BitOr(g.Select(e => e.Flags))   // bit_or(flags)
   })
   .ToListAsync();
```

```sql
SELECT o.owner_id, bit_or(o.flags)
FROM objects AS o
GROUP BY o.owner_id
```

### Rules / gotchas

- **GROUP BY form only** — there is no window (`OVER (...)`) form for these functions.
- Always call inside `GroupBy(...).Select(...)` passing `g.Select(e => e.Col)` (or `g` directly).
- `NULL`s are ignored; the result is `NULL` only when every value in the group is `NULL`.
- PostgreSQL: no cast is emitted; the input type is preserved and mapped back to your CLR type.
- MySQL: `BIT_OR`/`BIT_AND`/`BIT_XOR` return `BIGINT UNSIGNED`, so the library casts the
  result back to the input type, and a `CASE` returns `NULL` for a group without non-`NULL`
  values (MySQL itself returns 0 or all bits set). The CLR type round-trips as on PostgreSQL.
- MySQL: `DISTINCT` is dropped for `BitOr`/`BitAnd` (no effect) and throws
  `NotSupportedException` for `BitXor`.
- PostgreSQL and MySQL only. Calling these on SQL Server / SQLite will not translate.
