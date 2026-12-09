# Entity Inheritance (TPH) in bulk operations and temp tables

The entity-based bulk operations and the temp tables support entity inheritance
with the mapping **table-per-hierarchy (TPH)**: the base type and all derived
types are stored in one table, and a **discriminator** column stores the type of
each row. One call writes a collection that is typed as the base type and contains
instances of the base type and of its derived types. TPT and TPC are not supported.
The support for TPH exists since version 10.6.0 (EF Core 10) and 11.0.0
(EF Core 11).

**Enable:** `AddBulkOperationSupport()` in `UseSqlServer/UseNpgsql/UseMySql/UseSqlite`.
**Namespace:** `using Thinktecture;`

| Operation (SQL Server, PostgreSQL, MySQL, SQLite) | Full rules |
|---------|-----------|
| `ctx.BulkInsertAsync(entities, …)` | `Bulk-Insert.md` (TPH section and notes) |
| `ctx.BulkUpdateAsync(entities, …)` | `Bulk-Update.md` (TPH section and notes) |
| `ctx.BulkInsertOrUpdateAsync(entities, …)` | `Bulk-Insert-or-Update.md` (TPH section and notes) |
| `ctx.BulkInsertIntoTempTableAsync(entities, …)`, `ctx.CreateTempTableAsync<T>(…)` | `Temp-Tables.md` (TPH section and notes) |

The query-based operations (`DbSet<T>.BulkUpdateAsync(IQueryable …)`,
`DbSet<T>.BulkInsertAsync(IQueryable …)`) have no special handling for TPH.

## Model of the examples

```csharp
public class Shape { public Guid Id { get; set; } public string Name { get; set; } }
public class Circle : Shape { public int Radius { get; set; } public string? Color { get; set; } }
public class Rectangle : Shape { public int Width { get; set; } public int Height { get; set; } public string? Color { get; set; } }

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
   modelBuilder.Entity<Shape>(builder =>
                              {
                                 builder.ToTable("Shapes");
                                 builder.HasDiscriminator<string>("Discriminator")
                                        .HasValue<Shape>("Shape")
                                        .HasValue<Circle>("Circle")
                                        .HasValue<Rectangle>("Rectangle");
                              });

   // shared column: both properties use the column "Color"
   modelBuilder.Entity<Circle>().Property(c => c.Color).HasColumnName("Color");
   modelBuilder.Entity<Rectangle>().Property(r => r.Color).HasColumnName("Color");
}
```

## Examples

```csharp
List<Shape> shapes =
[
   new Circle { Id = circleId, Name = "c1", Radius = 3, Color = "red" },
   new Rectangle { Id = rectangleId, Name = "r1", Width = 4, Height = 5, Color = "blue" },
];

// insert: columns of all types of the hierarchy + discriminator (model value of each row's type)
await ctx.BulkInsertAsync(shapes);
await ctx.BulkInsertAsync(shapes, s => new { s.Id, s.Name, ((Circle)s).Radius }); // + discriminator

// update: all columns except key and discriminator; a column the row's type lacks is set to NULL
await ctx.BulkUpdateAsync(shapes);
await ctx.BulkUpdateAsync(shapes, propertiesToUpdate: s => new { s.Name, ((Circle)s).Radius });

// upsert: insert part writes the discriminator, update part never sets it
await ctx.BulkInsertOrUpdateAsync(shapes,
                                  propertiesToUpdate: s => new { s.Name, ((Circle)s).Radius },
                                  propertiesToMatchOn: s => s.Id);

// temp table, all-in-one: columns of the hierarchy + discriminator; Query returns each row as its own type
await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(shapes);
List<Shape> loaded = await tempTable.Query.ToListAsync(); // a Circle and a Rectangle

// temp table, two-step
await using var emptyTempTable = await ctx.CreateTempTableAsync<Shape>(new TempTableCreationOptions());
await ctx.BulkInsertIntoTempTableAsync(shapes, emptyTempTable);
```

## How it works

- Hierarchy mode applies when the entity type of `T` has a discriminator. The
  entities need not be attached.
- Columns: the default columns are the columns of `T`, its base types and its
  derived types. A column that the type of a row does not have gets NULL.
- Type of a row: the rule of `SaveChanges` (CLR type or its nearest mapped base
  class), so an unmapped subclass or a proxy is written as its nearest mapped type.
- Discriminator: insert, the insert part of an upsert and temp tables always write
  it with the model value of the type of the row; a CLR discriminator property is
  never read. Update and the update part of an upsert never set it.
  `PropertiesToUpdate` with a CLR discriminator throws `InvalidOperationException`;
  `Exclude` of a CLR discriminator throws `InvalidOperationException` for insert and
  temp table lists and has no effect for update lists.
- Shared column: two sibling properties mapped to one column appear once in every
  statement; every row writes the property of its own type.
- Members of derived types: `PropertiesToInsert`, `PropertiesToUpdate`,
  `IEntityPropertiesProvider.Include`/`Exclude` accept `s => ((Derived)s).Member`
  and `(s as Derived)!.Member`, also inside an anonymous object. A member of one
  sibling selects the shared column.
- Key members (`KeyProperties`, `propertiesToMatchOn`, `IPrimaryKeyPropertiesProvider`
  of a temp table) must be declared on `T` or a base type of `T`. They also work
  through a cast (`s => ((Circle)s).Id`) or a `MemberInfo` reflected through a derived
  type, an unmapped subclass or a proxy type. A key member declared on a derived type
  throws `NotSupportedException` ("… cannot be used as a key property …").

## Rules and limits

- Type of an existing row: not checked. An entity with another type than its row
  keeps the old discriminator, and the columns are written as described; the caller
  is responsible.
- Invalid rows: an entity whose type is not a concrete type of `T` (abstract type,
  sibling branch of a mid-level `T`) throws `InvalidOperationException` while the
  rows are sent. Bulk insert and temp tables: earlier rows are already sent, with
  the atomicity of every other source exception. Bulk update and upsert on SQL
  Server, PostgreSQL and MySQL fill a temp table first, so the target is unchanged;
  SQLite writes row by row (its own transaction rolls back, a caller transaction
  keeps the rows until the caller rolls back).
- Owned types on `T` or a base type follow the rules without inheritance: bulk insert
  writes them; bulk update and upsert throw `NotSupportedException` on SQL Server,
  PostgreSQL and MySQL (SQL Server, PostgreSQL: "Temp tables don't support owned entities."; MySQL: "MySQL bulk update and upsert do not support owned entities mapped to separate tables." for a separate
  table, "Temp tables don't support owned entities." for an inlined owned type); SQLite bulk
  update and upsert write the inlined owned types; temp tables do not support owned
  types. An owned type declared on a derived type throws `NotSupportedException`
  before the first statement on all providers.
- Returned rows (`BulkUpdateAsync`/`BulkInsertOrUpdateAsync` with `output`,
  `Bulk-Operation-Output.md`): a member projection (`row => row.New.Name`) reads no
  discriminator; a whole entity (`row => row.New`, a cast `((Circle)row.New).Radius`)
  also returns the discriminator, which selects the type of each entity. A
  discriminator of no concrete type of the hierarchy of `T` (e.g. a sibling row)
  creates `T`; an abstract `T` throws `InvalidOperationException` after the write.
- A shadow property other than the discriminator is read through `ctx.Entry(entity)`
  (`DbContext-Lifetime-and-Change-Tracking.md`).
- A TPH root type that is not mapped to a table throws `InvalidOperationException`
  ("… is not mapped to a table.").
- A replaced `IEntityDataReaderFactory` must implement the overload with
  `IEntityType`; otherwise a TPH entity type throws `NotSupportedException`.
- TPT and TPC have no special handling and no check; they are handled like entity
  types without inheritance.
