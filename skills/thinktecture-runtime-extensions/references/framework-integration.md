# Framework Integration

How generated types plug into **JSON** (System.Text.Json, Newtonsoft.Json), **MessagePack**,
**ASP.NET Core** (model binding), **Swashbuckle/OpenAPI**, and **EF Core**. This file collects the
registration mechanics shared by all families; the per-family reference files
(`smart-enums.md`, `value-objects.md`, `discriminated-unions.md`) only point here. For *custom*
representations (non-key formats, single-column persistence of multi-member types, keyless/ad-hoc
types) see `references/object-factories.md` — this file covers the **built-in, key-based** path.

## The two activation models

For every serializer there are two ways to turn integration on:

1. **Reference the integration package** from the project that *contains* the types (direct or
   transitive). This activates extra code generation that flags each type with the serializer's
   attribute (`[JsonConverter]`, `[MessagePackFormatter]`, …) — **zero wiring**. This is the simplest
   and recommended path.
2. **Register a converter/resolver/provider** with the serializer's settings. Use when you can't or
   don't want to add the package to the type's project — install it wherever the settings are
   configured instead.

**The usual cause of "I added the attribute but (de)serialization didn't happen" is a missing
integration package** (model 1) *and* no manual registration (model 2). Verify one of the two is in
place before debugging further.

> **Object factories are different:** the auto-activation above applies to the **key-based** path.
> `[ObjectFactory<T>]` integration is **never** turned on by a package reference alone — you must set
> its flags explicitly (`UseForSerialization`, `UseForModelBinding`, `UseWithEntityFramework`; all
> default off). A keyless enum or ad-hoc union with a factory but no flags set serializes/binds
> nowhere. See `object-factories.md`.

| Concern | Package | Manual registration (model 2) |
|---|---|---|
| System.Text.Json | `Thinktecture.Runtime.Extensions.Json` | `ThinktectureJsonConverterFactory` → `JsonSerializerOptions.Converters` |
| Newtonsoft.Json | `Thinktecture.Runtime.Extensions.Newtonsoft.Json` | `ThinktectureNewtonsoftJsonConverterFactory` → `JsonSerializerSettings.Converters` |
| MessagePack | `Thinktecture.Runtime.Extensions.MessagePack` | `ThinktectureMessageFormatterResolver.Instance` in a `CompositeResolver` |
| ASP.NET Core | `Thinktecture.Runtime.Extensions.AspNetCore` | `ThinktectureModelBinderProvider` → MVC `ModelBinderProviders` |
| OpenAPI | `Thinktecture.Runtime.Extensions.Swashbuckle` | `AddThinktectureOpenApiFilters()` on the service collection |
| EF Core | `Thinktecture.Runtime.Extensions.EntityFrameworkCore9/10/11` | `UseThinktectureValueConverters()` / `AddThinktectureValueConverters()` |

## JSON

```csharp
// System.Text.Json — minimal API
builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.Converters.Add(new ThinktectureJsonConverterFactory()));

// System.Text.Json — MVC
services.AddMvc().AddJsonOptions(o =>
    o.JsonSerializerOptions.Converters.Add(new ThinktectureJsonConverterFactory()));

// Newtonsoft.Json — MVC
services.AddMvc().AddNewtonsoftJson(o =>
    o.SerializerSettings.Converters.Add(new ThinktectureNewtonsoftJsonConverterFactory()));
```

- **Keyed Smart Enums / simple Value Objects** serialize as their key automatically once a package is
  referenced (or a factory registered) — no `[ObjectFactory<T>]` needed.
- **Zero-allocation JSON (string keys, System.Text.Json only):** automatic; the generated
  converter and `ThinktectureJsonConverterFactory` both pick the span-based path. Opt out per type
  with `DisableSpanBasedJsonConversion = true`, or at runtime via the factory's
  `skipSpanBasedDeserialization` predicate.
- **What System.Text.Json reads (for the next two bullets):** a type with an object factory for
  System.Text.Json (`[ObjectFactory<T>]` whose `UseForSerialization` includes `SystemTextJson`) is
  read as `T`; every other keyed type as its key type; every other complex Value Object as a JSON
  object.
- **JSON `null` (System.Text.Json):** never reaches the factory, so no validation runs. Class (Smart
  Enum, simple or complex Value Object) and `Nullable<T>` of a struct → `null`. Struct read as a
  reference type (e.g. `string`), as `ReadOnlySpan<char>` or as a JSON object → `JsonException`
  ("Cannot convert null to type ..."), or the default value with `AllowDefaultStructs = true`
  (`AllowDefaultStructs = true` is error TTRESG057 for a simple struct with a reference-type key).
  Struct read as another value type (e.g. `int`, `decimal`) → `JsonException` of System.Text.Json,
  also with `AllowDefaultStructs = true`. A non-nullable member still gets `null` (Minimal API body
  `{"name":null}` → `Name` is `null`), unless `JsonSerializerOptions.RespectNullableAnnotations = true`.
- **Dictionary keys (System.Text.Json):** works only when the type is read as `string` or
  `ReadOnlySpan<char>`: a `string` key without an object factory for System.Text.Json, or
  `[ObjectFactory<string>]` / `[ObjectFactory<ReadOnlySpan<char>>]` for System.Text.Json (any key
  type, also complex Value Objects; the factory value is the JSON property name). The factory
  validates the name on read. Every other type (e.g. `int` or `decimal` key, keyless Smart Enum,
  complex Value Object without such a factory, `string` key with `[ObjectFactory<int>]` for
  System.Text.Json): `NotSupportedException` on read and on write.
- **System.Text.Json source generation (`JsonSerializerContext`) with keyed Smart Enums and simple
  Value Objects:** the context does not see the generated `[JsonConverter]`. Class without a written
  attribute: build error CS1729 ("does not contain a constructor that takes 0 arguments") in the
  generated context. Struct without it: builds, value is written as `{}`. Fix: write
  `[JsonConverter(typeof(ThinktectureJsonConverterFactory))]` on the type (namespace
  `Thinktecture.Text.Json.Serialization`). A non-`string` key type must be in the context too
  (e.g. `[JsonSerializable(typeof(decimal))]`), otherwise `TargetInvocationException` with inner
  `NotSupportedException` ("JsonTypeInfo metadata for type ... was not provided"). Complex Value
  Objects and keyless Smart Enums: the written attribute works only with an object factory for
  System.Text.Json (a non-`string` factory type, e.g. `int`, must be in the context too); without
  one, serialization and deserialization throw `InvalidOperationException` ("not compatible with the
  type"). Without the attribute the build fails (CS1729 for a complex Value Object class, CS0122 for
  a keyless Smart Enum).
- **Keyless Smart Enums and ad-hoc unions have no key/discriminator** → JSON needs
  `[ObjectFactory<T>]` (see `object-factories.md`). Regular unions serialize polymorphically via
  `[JsonDerivedType]` on the base (System.Text.Json) or `TypeNameHandling` (Newtonsoft.Json, no
  integration package needed).
- **Closed regular unions (C# 15 + .NET 11, System.Text.Json):** the generator declares the union
  `closed` (see `discriminated-unions.md`, "Regular unions").
  - Reflection-based: `JsonSerializerOptions.InferClosedTypePolymorphism = true` writes `$type` (the
    case type name) without `[JsonDerivedType]`. The option is off by default. `[JsonDerivedType]`
    stays the form for every target and for stable discriminator values.
  - With that option, a closed union type with a `[JsonConverter]` (own, or the one of an object
    factory for System.Text.Json) throws `NotSupportedException`. Fix: add
    `[JsonPolymorphic(InferClosedTypePolymorphism = false)]` to the union type, or keep the union
    `abstract` and suppress TTRESG111.
  - Source generation (`JsonSerializerContext`) sees only the user's declaration, not the generated
    part. Write the modifier yourself: `closed` when every target compiles as C# 15 with
    `IsClosedTypeAttribute` (then `[JsonSourceGenerationOptions(InferClosedTypePolymorphism = true)]`
    on the context also gives `$type`), otherwise `abstract` with TTRESG111 suppressed. Without a
    modifier: CS0144 in the generated context. `[JsonPolymorphic(InferClosedTypePolymorphism = true)]`
    without a written `closed`: SYSLIB1243. A context without the option plus the option at run time:
    `InvalidOperationException` ("derived type metadata was not generated by the source generator").

**C# union (C# 15):** since 11.0.0 every ad-hoc union in a C# 15 project with `UnionAttribute`
(.NET 11) is a C# union, unless `SkipCSharpUnion = true`. Without a Thinktecture converter,
System.Text.Json of .NET 11 serializes such a union on its own (member value without discriminator,
`Validate` is not called; with `JsonSerializerOptions.Web`, a union of `int` and `string` throws
`JsonException` for a JSON string). With an object factory for System.Text.Json and the converter
nothing changes. Use the object factory or `SkipCSharpUnion = true`. Swashbuckle with
`AddThinktectureOpenApiFilters` on ASP.NET Core 11 gives the same schema for such a union as on
.NET 9/10. See `discriminated-unions.md` ("C# 15 unions").

## MessagePack

```csharp
var resolver = CompositeResolver.Create(
    ThinktectureMessageFormatterResolver.Instance, StandardResolver.Instance);
var options = MessagePackSerializerOptions.Standard.WithResolver(resolver);
```

Referencing the package instead flags types with `[MessagePackFormatter]` automatically.

## ASP.NET Core model binding

- **Minimal APIs**: a type is bindable from route/query if it implements `IParsable<T>` (`TryParse`).
  Keyed Smart Enums and simple Value Objects get this automatically when the key is `string` or
  implements `IParsable<TKey>` — **no setup**. Limitation: minimal-API binding can't surface a
  custom `ValidationError`; a failed bind is a generic `400`. To return a *specific* error instead,
  wrap the parameter in a `MaybeBound<T, TKey, TValidationError>` (a small **app-side** helper, not
  generated): its `TryParse` always succeeds, capturing either the value or the error, and an endpoint
  filter — or, on .NET 10, `IValidatableObject` — turns the captured error into the response. Sample:
  `samples/AspNetCore.Samples/Validation/MaybeBound.cs` (used in `samples/AspNetCore.Samples/Program.cs`).
- **Minimal APIs with the Request Delegate Generator** (`EnableRequestDelegateGenerator=true`, also
  turned on by `PublishAot=true` or `PublishTrimmed=true`): it does not see the generated
  `IParsable<T>`, so it reads a route or query parameter of a Smart Enum or Value Object from the
  JSON body. Every request without a body → `400` (Development: `BadHttpRequestException` "Implicit
  body inferred for parameter ... but no body was provided"); with `PublishAot=true` and the type not
  in the app's `JsonSerializerContext`: `500` at every endpoint, `NotSupportedException`
  ("JsonTypeInfo metadata for type ... was not provided"). Same on ASP.NET Core 9, 10 and 11. Fix:
  write the interface on the declaration, e.g. `public partial class ProductName :
  IParsable<ProductName>`; then `TryParse` binds it (valid → `200`, invalid → `400`).
- **Minimal APIs, JSON request body**: body values do not use `TryParse`. The JSON converter runs the
  factory (needs the JSON integration, see "JSON"; `*.AspNetCore` is not required), and a validation
  error (or an unknown Smart Enum key) is thrown as `JsonException`: `Message` = text of the
  validation error, `Path` = JSON path (e.g. `$.name`). Status is `400`, except for the `500` case
  below; the body depends on the setup (measured on ASP.NET Core 9, 10 and 11):
  - `RouteHandlerOptions.ThrowOnBadRequest = false` (default outside `Development`): empty body on 9
    and 10, also with `AddProblemDetails()`. On 11 with `AddProblemDetails()`: validation problem
    details with `"errors": { "$.name": ["<message>"] }`; on 11 without it: empty body.
  - `ThrowOnBadRequest = true` (default in `Development`): `BadHttpRequestException` whose
    `InnerException` is the `JsonException`. Without a handler in `Development`: developer exception
    page. With `AddProblemDetails()` + `UseExceptionHandler()` and no `IExceptionHandler`: `500` on 9
    and 10, `400` without the message on 11.
  - Message on 9 and 10 (same response on 11): `ThrowOnBadRequest = true` + `AddProblemDetails()` +
    `AddExceptionHandler<T>()` + `UseExceptionHandler()` (without `AddProblemDetails()`: startup
    fails with `InvalidOperationException`), with an `IExceptionHandler` that handles **every**
    `BadHttpRequestException`: inner `JsonException` →
    `Results.ValidationProblem(new Dictionary<string, string[]> { [jsonException.Path ?? ""] = [jsonException.Message] })`,
    otherwise `Results.Problem(statusCode: badRequestException.StatusCode)`, each with
    `.ExecuteAsync(httpContext)`. A handler that does not write the status code for the other
    binding failures (route value, empty body) makes them `500` on 9 and 10.
  - In both setups the message of every `JsonException` reaches the client, also messages of
    System.Text.Json itself, which can contain full .NET type names; only the handler can replace
    the text.
  - `{"name":null}` for a class Value Object is no error: the endpoint runs with `null` (see "JSON").
- **MVC controllers**: register the model binder provider, inserted **before** the defaults so they
  don't try to bind these types first:

  ```csharp
  services.AddControllers(o =>
      o.ModelBinderProviders.Insert(0, new ThinktectureModelBinderProvider()));
  ```

  `ThinktectureModelBinderProvider(skipBindingFromBody: true)` (the default) leaves request-body
  values to the JSON serializer.
- **Non-string keys, keyless enums, complex Value Objects, unions**: add
  `[ObjectFactory<string>(UseForModelBinding = true)]` so route/query strings bind — the attribute
  alone is **not** enough; you still register `ThinktectureModelBinderProvider` for MVC. See
  `object-factories.md`.

## OpenAPI / Swashbuckle

One registration covers Smart Enums and Value Objects:

```csharp
services.AddEndpointsApiExplorer()
        .AddSwaggerGen(o => o.SwaggerDoc("v1", new OpenApiInfo { Title = "My API", Version = "v1" }))
        .AddThinktectureOpenApiFilters(o =>
        {
            o.SmartEnumSchemaFilter    = SmartEnumSchemaFilter.Default;                       // enum: [..]
            o.SmartEnumSchemaExtension = SmartEnumSchemaExtension.VarNamesFromStringRepresentation;
            o.RequiredMemberEvaluator  = RequiredMemberEvaluator.Default;                      // VO required-ness
        });
```

- `SmartEnumSchemaFilter`: `Default` (`enum: [...]`), `OneOf`, `AnyOf`, `AllOf`,
  `FromDependencyInjection`. `AllOf` appends one combined `enum` subschema to `allOf` (a per-item
  `const` conjunction would be unsatisfiable); pre-existing `allOf` entries such as a `$ref` are
  preserved.
- `SmartEnumSchemaExtension`: `None`, `VarNamesFromStringRepresentation`,
  `VarNamesFromDotnetIdentifiers`, `FromDependencyInjection` (controls `x-enum-varnames`).
- `RequiredMemberEvaluator` (Value Objects): `Default` (struct VO without `AllowDefaultStructs` or a
  non-nullable reference is required), `All`, `None`, `FromDependencyInjection`. `[Required]` still
  works for per-property overrides.

Output: simple VOs / keyed enums render as their underlying type; complex VOs render as objects with
their properties.

## EF Core

Pick the package matching your EF Core major version: `…EntityFrameworkCore9`, `…10` or `…11`. Then
register value converters at the broadest scope that fits. Registration levels (broadest → narrowest):

| Level | Extension method | Use when |
|---|---|---|
| `DbContextOptionsBuilder` *(recommended)* | `UseThinktectureValueConverters()` | Global, no `OnModelCreating` changes |
| `ModelBuilder` | `AddThinktectureValueConverters()` | All Smart Enums & Value Objects in the model |
| `EntityTypeBuilder` | `AddThinktectureValueConverters()` | One entity / owned / complex type |
| `PropertyBuilder` | `HasThinktectureValueConverter()` | One property |

```csharp
services.AddDbContext<AppDbContext>(b => b
    .UseSqlServer(connectionString)
    .UseThinktectureValueConverters());   // recommended: one call, whole context
```

- All levels except fully-manual converters accept an optional `Configuration` (max-length strategy
  etc.); the parameterless overloads use `Configuration.Default`, which auto-computes max length for
  string-keyed Smart Enums. No max-length strategy is applied to a type with an
  `[ObjectFactory<T>(UseWithEntityFramework = true)]`, because the persisted value comes from the
  factory and may differ from the key; use `HasMaxLength` explicitly for such types.
- **Owned entities, complex types, and primitive collections** have their own overloads when the
  VOs/enums don't sit directly on the entity: `AddThinktectureValueConverters` on an
  `OwnedNavigationBuilder` or `ComplexPropertyBuilder`, and `HasThinktectureValueConverter` on a
  `ComplexTypePropertyBuilder` or `PrimitiveCollectionBuilder` (e.g. a `List<MyValueObject>` column).
- **The package must match the EF Core major version.** `…EntityFrameworkCore11` needs .NET 11, because
  EF Core 11 needs it. Since 10.7.0 each package depends on one EF Core major only
  (`Microsoft.EntityFrameworkCore` and `.Relational`; previews and release candidates of the next major
  are excluded). Symptoms of a package with a newer EF Core major: restore error NU1107 (version
  conflict) for one of the two packages; warning NU1608 that names the Thinktecture package, when the
  project references the EF Core package directly; compiler error CS0012 for assembly
  `Microsoft.EntityFrameworkCore` after a restore without a message, with CPM transitive pinning
  (`CentralPackageTransitivePinningEnabled`) and a `PackageVersion` that pins an EF Core package to
  version 11 or later. Fix in all three cases: reference the matching package (same API). The NU1107
  text proposes a direct EF Core reference: never add it, never suppress NU1608, never add the assembly
  reference that CS0012 proposes. Below 10.7.0 NuGet reports nothing. Reason: an older package with
  EF Core 11 throws `TypeLoadException` (`IPropertyElementTypeChangedConvention`) from
  `UseThinktectureValueConverters()` when EF Core builds the model.
- **Custom / single-column persistence of complex VOs, keyless enums, ad-hoc unions** → use
  `[ObjectFactory<T>(UseWithEntityFramework = true)]` (requires `ToValue()`); see `object-factories.md`.
  `HasCorrespondingConstructor = true` lets EF **bypass validation on DB read** (DB is the source of
  truth).
- **Regular unions** can use standard EF inheritance (TPH/TPT); a factory is the single-column
  alternative.

## Choosing which frameworks generate code

Limit key-based converter generation with `SerializationFrameworks` on the type's attribute (e.g.
`[SmartEnum<string>(SerializationFrameworks = SerializationFrameworks.SystemTextJson)]`). Values:
`None`, `SystemTextJson`, `NewtonsoftJson`, `Json` (both JSONs), `MessagePack`, `All` (default);
combine with `|`. On `[ObjectFactory<T>]`, `UseForSerialization` plays the same role for the custom
path and **takes priority over key-based conversion** when both exist (per integration point — see
the metadata-priority note in `object-factories.md`).

## Serilog

Package: `Thinktecture.Runtime.Extensions.Serilog` (requires Serilog `>= 4.0.2`). Register once at startup:

```csharp
using Thinktecture;

Log.Logger = new LoggerConfiguration()
    .Destructure.UsingThinktectureRuntimeExtensions()
    .WriteTo.Console()
    .CreateLogger();
```

**Behavior by type:**

| Type | Logged as |
|---|---|
| Keyed Smart Enum | Underlying key (`OrderStatus.Paid` → `"Paid"`) |
| Simple Value Object | Underlying key (`Amount.Create(99.95m)` → `99.95`) |
| Ad-hoc Union | Current `Value` (recurses through nested Thinktecture types) |
| Keyless Smart Enum | Serilog default (not handled) |
| Complex Value Object | Serilog default (not handled) |
| Regular Union (`[RegularUnion]`) | Serilog default (not handled) |

Object factories are **always ignored** for logging — the key is used regardless of any `[ObjectFactory<T>]` attribute.

**`renderAsString` flag**: optionally coerce matched types to log as string via `ToString()` instead of as a scalar:

```csharp
.Destructure.UsingThinktectureRuntimeExtensions(
    renderAsString: TypesToRenderAsString.SmartEnums | TypesToRenderAsString.ValueObjects)
```

Available flags: `None` (default), `SmartEnums`, `ValueObjects`, `AdHocUnions`, `All`.

**Caveats:**
- `default(struct union)` throws `InvalidOperationException` when its `Value` is read — ensure struct unions are initialized before logging.
- Types with `SkipToString = true` log as their **type name** (not key) when opted into `renderAsString`.
- Use `{@Property}` (the destructuring operator) — without `@` Serilog calls `ToString()` directly.
- Recursion uses `destructureObjects: true`, so a non-Thinktecture inner value (e.g. a union wrapping a plain POCO) is reflected by Serilog. Bound large graphs with Serilog's native `Destructure.ToMaximumDepth`/`ToMaximumCollectionCount`/`ToMaximumStringLength` — there is no Thinktecture-specific setting.

## Exact details

For precise method/option names, query **context7** for `Thinktecture.Runtime.Extensions`. It serves
the docs of the current development state, which can be newer than the newest stable NuGet package;
version differences are in `SKILL.md` ("Upgrading versions") and in the migration guides. The docs
of older versions are not part of the context7 index. Or see the wiki: https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Smart-Enums-Framework-Integration,
https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Value-Objects-Framework-Integration, and
https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Discriminated-Unions-Framework-Integration.

For Serilog integration details, see https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Serilog.

For custom conversion formats see `references/object-factories.md`.
