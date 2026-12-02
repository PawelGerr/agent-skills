# Discriminated Unions

A value that is **exactly one of several shapes**, with compiler-enforced exhaustive handling. Kills
the `(T?, bool, string?)` tuple / `Result` with nullable fields / exceptions-for-control-flow
patterns.

Two flavors — choose first:

- **Ad-hoc** `[AdHocUnion<T1,T2>]` / `[AdHocUnion(typeof(T1),typeof(T2))]` — combine *unrelated existing*
  types (`string`, `int`, `List<ValidationError>`) into one "one of" type. Up to 5 members. Quick;
  no shared base.
- **Regular** `[RegularUnion]` — a *closed inheritance hierarchy* you own: a base that the generator
  declares `closed` (C# 15) or `abstract`, with sealed cases, each carrying its own data/behavior. The cases are nested in the base; a closed union also accepts cases anywhere in the same assembly. Use when the cases are conceptually related.

## Ad-hoc unions

```csharp
[AdHocUnion<string, int>]
public partial class TextOrNumber;          // class, struct, or ref struct
```

Version rule: check the referenced package version first. `[AdHocUnion<T1, T2>]` exists since 10.7.0.
Below 10.7.0 write `[Union<T1, T2>]` in every ad-hoc sample of this page, because
`[AdHocUnion<T1, T2>]` fails there with CS0308 ("The non-generic type 'AdHocUnionAttribute' cannot be
used with type arguments").

Generated surface:

```csharp
TextOrNumber u = "text";        // implicit conversion from a member type
bool isText = u.IsString;       // Is{Member}
string s = u.AsString;          // As{Member} — throws InvalidOperationException on mismatch
object raw = u.Value;           // untyped
string txt = (string)u;         // explicit cast
// equality, ==/!=, ToString, GetHashCode all delegate to the contained value
```

- **No conversion operator** is generated for `object`, interface, or type-parameter members — use the
  constructor or a factory method for those. For `object`/interfaces C# forbids the declaration; for
  type parameters the declaration is legal but instantiation-dependent (ambiguity/inapplicability), so
  the generator skips it — a user can hand-write the operator (see `references/generic-types.md`).
- **Member types must not be less accessible than the union** (TTRESG077) — a `public` union with an
  `internal` member type cannot compile, because the operators, `AsX`, `Switch`/`Map`, the constructor
  and `CreateX` all expose that type and operators must be `public`.
- Member names default to the member's type name; rename with `T1Name`/`T2Name`/… (drives `IsX`/`AsX`/
  `CreateX`/`NormalizeX`). A **passed (concrete) type** is named after the type itself — `string` gives
  `IsString`/`AsString`/`CreateString`. A **type-reference** member (`TypeParamRef1`–`TypeParamRef5`) is
  named after the **referenced type parameter**, *not* the ref index — so a union over `<T1, T2>` yields
  `IsT1`/`AsT1`/`CreateT1` and `IsT2`/`AsT2`/`CreateT2`, while one over `<T>` yields `IsT`/`AsT`/`CreateT`
  (and `<TValue>` → `IsTValue`/…).
- `allows ref struct` is **not** supported on ad-hoc member type parameters (TTRESG073) — ref
  structs can't be boxed, which conflicts with `Value`/equality/Switch.
- **Struct unions and `default`:** a `default(TUnion)` struct is uninitialized — reading
  `Value`/`AsX`/`Switch`/`Map` on it throws `InvalidOperationException` (the discriminator is checked
  on every access; it never silently returns `null` or a default). Always create via conversion or
  factory, never `default`.

### Factory methods & their triggers

By default the generator emits `Create{Member}` factory methods for **all** members as soon as **any**
member triggers them. Triggers: a member is a **type parameter**, an **interface**, `System.Object`,
or **duplicates** another member's type. Conversion operators are still generated for eligible
members alongside the factories. Control with `FactoryMethodGeneration`:

- `Default` — auto-detect (above).
- `Always` — generate for all members even without a trigger.
- `None` — suppress all, even for type params/duplicates (you must then supply your own creation).

Factory-method accessibility follows `ConstructorAccessModifier`. Stateless members get
*parameterless* factories.

### Generic ad-hoc unions

Use placeholders `TypeParamRef1`–`TypeParamRef5` (namespace `Thinktecture`) to reference the union's
own type parameters; they also work nested inside constructed types (e.g. `List<TypeParamRef1>`). The
placeholder mechanism, the `notnull` rule, type-param-members-get-factories-not-conversions, and the
`SingleBackingFieldType` generic form are detailed in **`references/generic-types.md`** (shared with
Smart Enums and Value Objects).

```csharp
using Thinktecture;

[AdHocUnion<TypeParamRef1, string>]
public partial struct Result<T>;

Result<int> ok  = Result<int>.CreateT(42);   // type-param member → factory/ctor (no conversion op)
Result<int> err = "boom";                     // concrete member → implicit conversion still works
```

### Normalizing members

For each non-stateless member the generator emits `static partial void Normalize{Member}(ref TMember value)`.
Implement it to trim/lowercase/replace-null *before* the value is stored — so every observer
(equality, `ToString`, `Switch`/`Map`, `Value`, all serialization round-trips) sees the normalized
value. Optional; erased by the compiler if you don't implement it.

### Memory (advanced)

By default the generator merges **2+ reference-type members** into one `object? _obj` field (value
types stay typed). Override with `UseSingleBackingField` (force all members in, boxing value types),
`SingleBackingFieldType` (type `_obj`/`Value` as a base), or **stateless members**
(`TXIsStateless = true`, discriminator-only — prefer structs). When no member keeps its own typed
field, `Value` returns `_obj` directly instead of selecting by discriminator; this changes the
generated code only, not the behaviour. See *Setting interactions* below for the forcing rules and
`TTRESG075`.

### Value property accessibility

The generated `Value` property is `public` by default. Set `ValueMemberAccessModifier` (type
`AccessModifier`: `Private`/`Protected`/`Internal`/`Public`/`PrivateProtected`/`ProtectedInternal`) to
hide the raw value, exposing members only through `IsX`/`AsX`/`Switch`/`Map`:

```csharp
[AdHocUnion<string, int>(ValueMemberAccessModifier = AccessModifier.Private, SkipCSharpUnion = true)]
public partial class TextOrNumber;
```

`SkipCSharpUnion = true` is needed in a C# 15 project (TTRESG086, see "C# 15 unions").

The generated code still reads `Value` internally (runtime metadata used by serializers, and the
`SwitchPartially`/`MapPartially` default callback), so serialization keeps working when `Value` is not
public. Ad-hoc unions only; regular unions have no `Value` property.

### Value property name

`ValueMemberName` (type `string`, default `"Value"`) renames the generated raw-value property. Rename it
to free the `Value` identifier, for example to hand-write your own `Value` property of a different type in
the partial part:

```csharp
[AdHocUnion<string, int>(ValueMemberName = "RawValue", SkipCSharpUnion = true)]
public partial class TextOrNumber
{
    public string Value => RawValue?.ToString() ?? string.Empty;  // your own Value, different type
}
```

`SkipCSharpUnion = true` is needed in a C# 15 project (TTRESG086, see "C# 15 unions").

All generated internal references follow the rename (runtime metadata used by serializers, and the
`SwitchPartially`/`MapPartially` default callback read `RawValue`), so serialization keeps working. An
invalid or colliding name surfaces as a normal C# compiler error, same behavior as `KeyMemberName`.
Ad-hoc unions only.

### Default value maps to the first member (`MaybeOf<T>`)

By default a struct union treats `default(TUnion)`/`new()` as **invalid** (`TTRESG047`; `Value`/`Switch`/
`Map`/`ToString` throw). `DefaultValueHandling = UnionDefaultValueHandling.MapToFirstMember` makes
`default` represent the **first member (T1)** — the classic `MaybeOf<T>`/`Option<T>` "Null" state:

```csharp
public readonly record struct Null;  // stateless "no value" marker

[AdHocUnion<Null, int>(
    T1IsStateless = true,
    DefaultValueHandling = UnionDefaultValueHandling.MapToFirstMember)]
public partial struct MaybeInt;

MaybeInt none = default;              // IsNull == true; Value == new Null() (does not throw)
MaybeInt some = 42;                   // IsInt32 == true
Console.WriteLine(none == new Null()); // True — default equals a constructed T1, hash codes match
```

Works for generics via `TypeParamRef1` (`[AdHocUnion<Null, TypeParamRef1>(...)] public partial struct MaybeOf<T>;`).

- **Constraints:** struct union only (a class default is `null` → `TTRESG081`); T1 must be stateless
  (`T1IsStateless = true` → else `TTRESG082`). Only T1 can be the default state — reorder type
  parameters if another member should represent "no value".
- **No named accessor is generated** (no static `MaybeInt.Null`). Hand-write one in the partial part:
  `public static MaybeInt None => default;`.
- With `MapToFirstMember` the generator drops `IDisallowDefaultValue`, so `TTRESG047` no longer fires
  on `default`. To keep **banning the `default` keyword** while the default value stays valid at
  runtime, implement `IDisallowDefaultValue` **manually** — it drives only the analyzer's
  `default`/`new()` check, not the runtime value.

### Serialization

Ad-hoc unions carry **no discriminator**, so they aren't polymorphic-serializable out of the box.
Add `[ObjectFactory<T>]` (usually `<string>`) to define a single-value representation for JSON / model
binding / EF — see **`references/object-factories.md`**. For how the chosen representation is then
wired into each framework, see `references/framework-integration.md`.

## Regular unions

```csharp
[RegularUnion]
public partial record OrderState     // base is partial; write no modifier, the generator adds `closed` (C# 15 + .NET 11) or `abstract`
{
    public sealed record Pending(DateTime CreatedAt) : OrderState;
    public sealed record Shipped(DateTime ShippedAt, string Tracking) : OrderState;
}
```

- Derived cases of a union that is **not closed** must be **nested** in the base. A **closed** union
  (C# 15) also accepts cases outside the base anywhere in the same assembly (see "Cases outside the
  union type" below). The rules for intermediates differ by kind:
  - **Records**: every derived record must be `sealed` (TTRESG055), unless it is a closed
    intermediate. A record that is not closed **cannot nest** deeper than one level. Use classes, or
    closed records (C# 15), if you need a multi-level hierarchy.
  - **Classes**: a `sealed` leaf needs nothing special; a **non-sealed intermediate** that is not
    closed (e.g. an `abstract` `Failure` in `ApiResponse > Failure > NotFound|Unauthorized`) must have
    **only private constructors** (TTRESG054), so its subtypes must be nested in it. Multi-level
    nesting is then supported. An intermediate with `[RegularUnion]` is a nested union and needs no
    modifier (the generator adds `closed` or `abstract`, as for the root).
  - A **closed intermediate** has neither rule: a derived type declared `closed` (C# 15), or a
    derived type with `[RegularUnion]` that the generator declares `closed` (only when it has at
    least one case; with no case it gets no part, is not closed, and keeps TTRESG054/TTRESG055). Its constructors can
    have any accessibility, it can be a record, and in a closed union its subtypes can also be
    declared outside of it (the compiler keeps them in the same assembly).
  - Derived types must not be generic (TTRESG053) and must not be *less* accessible than the base
    (TTRESG056).
- When the base is itself nested in another type, every **enclosing** type must also be `partial` (compiler error CS0260; TTRESG006 covers only the union type itself).
- **Data-free cases are just empty `sealed record`s** (e.g. `Success`, `NotFound`). The
  `TXIsStateless` flag is an *ad-hoc-union* setting and has no role here.
- The generator emits an implicit conversion for each unique constructor-parameter type, plus
  `Switch`/`Map`.
- Conversion-operator generation is controlled by `ConversionFromValue` (`None`/`Implicit`/`Explicit`).
  Regular unions have **no** `ConstructorAccessModifier` — that is an *ad-hoc-union* setting.
- For nested unions, `Switch`/`Map` parameter names include the intermediate type names by default
  (`failureNotFound`). `[RegularUnion(NestedUnionParameterNames = NestedUnionParameterNameGeneration.Simple)]`
  opts into short names that omit the intermediate names (`notFound`). With `Default`, the name is
  built from the containing types of the case plus its name; for a case nested in the union, the
  containing types of the union and the union itself are left out. The namespace is never part of
  the name:

  | Case | `Default` | `Simple` |
  |---|---|---|
  | `Result.Failure.NotFound`, nested in the union | `failureNotFound` | `notFound` |
  | `Errors.NotFound`, nested in an unrelated type | `errorsNotFound` | `notFound` |
  | `NotFound`, not nested in any type | `notFound` | `notFound` |
  | `B.NotFound` for the union `A.Result` | `bNotFound` | `notFound` |

  Two cases with the same name in one generated `Switch`/`Map` are error TTRESG089 of the source
  generator (both modes; e.g. an outside `FailureNotFound` and a nested `Failure.NotFound` in
  `Default`), and the union then gets no generated code. Names that never meet in one signature do
  not count.
  A nested union (intermediate with `[RegularUnion]`) has **no parameter of its own** in the outer
  `Switch`/`Map` (its handler could never run; only its cases get parameters). When the nested union
  has no modifier, `SwitchPartially`/`MapPartially` keep an optional parameter for it (`failure`) as
  the fallback for its cases without a handler; a nested union declared `abstract`/`closed` has no
  such parameter. Always call with named arguments (positional arguments are TTRESG046).
- Per-case behavior: either abstract methods on the base (when behavior is inherent, e.g.
  `CanCancel()`) or an external `Switch` (preferred for transitions / cross-cutting concerns).
- **Serialization is polymorphic**: for System.Text.Json apply `[JsonDerivedType]` on the base ($type
  discriminator); Newtonsoft.Json uses `TypeNameHandling` ($type, **no integration package needed**);
  for EF Core use standard TPH/TPT. (An `[ObjectFactory<T>]` is an alternative single-value route.)
  For a closed union (.NET 11), reflection-based System.Text.Json with
  `JsonSerializerOptions.InferClosedTypePolymorphism = true` writes `$type` (the case type name)
  without `[JsonDerivedType]`; `[JsonDerivedType]` stays the form for every target and for stable
  discriminator values. With that option, a closed union type with a `[JsonConverter]` (own, or the
  one of an object factory for System.Text.Json) throws `NotSupportedException`; fix with
  `[JsonPolymorphic(InferClosedTypePolymorphism = false)]` on the union type, or keep it `abstract`
  and suppress TTRESG111. **System.Text.Json source generation** (`JsonSerializerContext`) sees only
  the user's declaration, not the generated part: write the modifier yourself, `closed` when every
  target compiles as C# 15 with `IsClosedTypeAttribute`, otherwise `abstract` with TTRESG111
  suppressed; without a modifier the context fails with CS0144.
  Registration mechanics are in `references/framework-integration.md`.
- For nested hierarchies, generate extra `Switch`/`Map` overloads via `[UnionSwitchMapOverload]`. Its
  `StopAt` parameter chooses the granularity: the overload treats the named type(s) as leaves (handling
  them and their siblings) instead of descending to the deepest cases — so you can match at
  `Success | Failure` and delegate `Failure`'s sub-cases to a second, deeper overload.
  With `DefaultWithPartialOverloads`, a partial call that sets only parameters shared by the leaf and
  the `StopAt` overload (e.g. `@default` + `failure`) is ambiguous (CS0121): set every parameter of
  the `StopAt` overload. A `Map`/`MapPartially` overload whose parameter count equals an earlier one
  is not generated (e.g. `StopAt` at a nested union with exactly one case).
- **`closed` base (automatic with C# 15)**: The source generator declares a regular union type
  `closed` when the project compiles as C# 15 or later and
  `System.Runtime.CompilerServices.IsClosedTypeAttribute` is available (.NET 11, or a declaration in
  the project). Otherwise it declares the type `abstract`. No setting; decided at generation time.
  (The phrase "closed inheritance hierarchy" in this skill means the concept, not the keyword.)
  - Write no modifier on a type with `[RegularUnion]` (root or nested). `abstract` on it gives
    warning TTRESG111 (code fix "Replace 'abstract' with 'closed'"; with `abstract` on several partial
    declarations, fix every one: a single fix leaves `closed` and `abstract` together, which is
    CS9384; fix-all changes all declarations in one step).
  - Write `closed` yourself only when the project compiles as C# 15 for every target and another
    source generator must see it (System.Text.Json source generation). One partial declaration with
    `closed` is enough. Never write `closed` and `abstract` together (CS9384).
  - Keep `abstract` with TTRESG111 suppressed (`#pragma warning disable TTRESG111`, `NoWarn`,
    `.editorconfig`) only for these reasons: a case with a differently constructed generic base
    (`IntCase : Gen<int>` in `Gen<T>`, CS9383); a record union that another assembly extends (CS9382);
    a public union of a library whose C# 15 consumers must not change; a union type with a
    `[JsonConverter]` used with `InferClosedTypePolymorphism`; a multi-target project in which one
    target cannot compile `closed` and the type needs a written modifier.
  - A closed union may have constructors with any accessibility and a primary constructor (no
    TTRESG009 / TTRESG043), e.g. a positional record union `partial record Shape(string Name)`.
    A closed intermediate is exempt from TTRESG054 and TTRESG055 (see the nesting rules above). A
    case must not be generic (TTRESG053), and a non-abstract case must not be less accessible than the union (TTRESG056).
  - **Cases outside the union type** (closed union only): a case can be declared in another file, in
    another namespace, or nested in an unrelated type; a union can also have outside cases only. The
    generator finds them and includes them in `Switch`/`Map`, the conversion operators and the
    metadata.
    ```csharp
    [RegularUnion]
    public partial record Shape(string Name);
    public sealed record Circle(string Name, double Radius) : Shape(Name);
    public sealed record Rectangle(string Name, double Width, double Height) : Shape(Name);

    [RegularUnion]
    public partial class Result
    {
        public sealed class Success : Result;
        public closed class Failure : Result { public sealed class Timeout : Failure; }
    }
    public sealed class NotFound : Result.Failure;                     // another file
    public static class Errors { public sealed class Unauthorized : Result; }
    // Generated: Switch(notFound, failureTimeout, success, errorsUnauthorized)
    ```
    Case order: nested cases first, then outside cases sorted ordinally by fully qualified name
    (independent of file order). The `Switch`/`Map` parameters follow from this list; a case on a
    deeper level comes before the direct cases. Arguments are named anyway (TTRESG046).
    Without a user-declared constructor, the generator emits a `private protected` parameterless
    constructor when the union has an outside case (`private` when all cases are nested).
    Limits: no generic outside case (TTRESG053; a class nested in a generic type counts); no outside
    case of a generic union (TTRESG087); no `file`-local case or case in a `file`-local type
    (TTRESG088); TTRESG056 uses the effective accessibility incl. the containing types of case and
    union (`internal` case of a `public` union, `public` case in an `internal` type); an outside
    class that is neither sealed nor closed needs private constructors only (TTRESG054), an outside
    record must be sealed or closed (TTRESG055). A generic or file-local case and TTRESG089 leave
    the union without generated code. A class that another source generator emits is not seen by
    the generator: error TTRESG090 when the union has generated code (declare it in user code).
    Multi-target projects: use outside
    cases, non-private constructors and primary constructors only when every target compiles
    `closed`; otherwise the union is not closed there, and that target fails with CS0122 (generated private constructor), TTRESG009,
    TTRESG043 or TTRESG090.
  - The compiler checks a `switch` **expression** over a closed union without a `_` arm: a missing
    case is warning CS8509. A `switch` **statement** is not checked. After all cases, a catch-all by
    type is an error: `AnimalRecord other =>`, `{ } other =>`, `not null =>` give CS8510, and
    `case AnimalRecord:` gives CS8120. Remove such an arm (`_ =>`, `var other =>`, `default:` still
    compile).
    Decidable patterns warn: `x is Dog or Cat or null` (CS8794), `x is not Dog and not Cat and not null`
    (CS8518), `default:` after all cases and `case null` (CS0162).
  - Nested (`ApiResponse > Failure > NotFound|Unauthorized`): a nested `[RegularUnion] Failure` is
    closed too, so the switch expression may list its cases or `Failure` itself. An intermediate
    without `[RegularUnion]` is closed only when declared `closed`; otherwise the switch expression
    needs an arm for it, and arms for its cases alone give CS8509.
  - Multi-target projects (e.g. `net10.0;net11.0`): closed only in the builds that fulfil both
    conditions. Shared code uses `Switch`/`Map` or a switch expression with `_ => throw …`. One form
    for all targets: `LangVersion` 14 (never closed), or `LangVersion` 15 plus a declaration of
    `IsClosedTypeAttribute` for the older targets (closed everywhere). Do not apply the TTRESG111 fix
    when one target cannot compile `closed` (CS9327 / CS0656 there).
  - Libraries: each target-framework assembly has its own form (default: `net10.0` abstract,
    `net11.0` closed). C# 15 consumers of the closed assembly get the errors/warnings above and CS9382
    for subtypes; consumers on C# 14 or older keep working without exhaustiveness. The author decides per union
    (`abstract` + suppression keeps the version 10 form).

## C# 15 unions (`union`, `[System.Runtime.CompilerServices.Union]`)

C# 15 / .NET 11 add the `union` declaration (`public union Pet(Cat, Dog);`) and `closed` hierarchies.
The unions of this library stay available on every supported target framework.

**Which one**

| Need | Use |
|---|---|
| Reference-type cases, .NET 11 only, pattern matching and System.Text.Json are enough | C# `union` declaration, no Thinktecture attribute |
| Value types without boxing, `==`/`IEquatable<T>`/`ToString`, `default` protection (TTRESG047), same type twice, stateless members, `ref struct`, target framework below .NET 11, Newtonsoft.Json / MessagePack / EF Core / route and query binding | ad-hoc union |
| An ad-hoc union for the reasons above **and** C# patterns on it | ad-hoc union in a C# 15 project (a C# union automatically since 11.0.0, unless its configuration needs `SkipCSharpUnion = true`, e.g. a repeated member type or some stateless members; rules below) |
| A hierarchy you own | regular union (closed automatically with C# 15, see "Regular unions") |

A C# `union` declaration: not limited in case count, always a struct with one `object?` field (boxes
value types), no `==` (CS0019), `ToString` returns the type name, `default` is valid and holds `null`,
no conversion back to a case, no Newtonsoft.Json / MessagePack support, request body binding only,
EF Core 11 rejects it without a value converter.

**Ad-hoc union as a C# union (automatic since 11.0.0, opt-in in 10.7)**

```csharp
[AdHocUnion<string, int>]
public partial struct TextOrNumber;   // C# 15 + UnionAttribute available → generated part has the attribute

var description = textOrNumber switch { string text => $"Text: {text}", int number => $"Number: {number}" };
```

- Since 11.0.0 the generator adds `[System.Runtime.CompilerServices.Union]` to every ad-hoc union when
  the project compiles as C# 15 or later and the type `System.Runtime.CompilerServices.UnionAttribute`
  is available (`net11.0` by default; an older target framework needs `LangVersion` 15 and its own
  declaration of the type). `net9.0`/`net10.0` with the default language version: nothing changes.
  In 10.7 the attribute is an opt-in that the user writes.
- In 11.x do not write the attribute, unless a member of the union pattern is your own (own public
  `bool HasValue`, own `bool TryGetValue(out T)`, nested `IUnionMembers`). The generator then adds no
  second attribute; a written attribute keeps the 10.7 rules: TTRESG085 for the requirement rules, and
  warning TTRESG112 for the semantic differences of the table below (suppress it on purpose when the
  user wants this behavior).
  Write it with its namespace: `[Union]` binds to the Thinktecture attribute `[Union]` or
  is ambiguous (CS0104).
- Opt-out: `[AdHocUnion<string, int>(SkipCSharpUnion = true)]`. The type is then no C# union (as in
  10.x): patterns test the instance, no `HasValue`/`TryGetValue`. `SkipCSharpUnion` is the only
  opt-out: `NoWarn`, `.editorconfig`, `#pragma` have no effect on TTRESG086. Never suppress TTRESG086
  with `[SuppressMessage]`: the compiler then writes no new assembly. Written attribute + `SkipCSharpUnion
  = true` is TTRESG085. Setting or removing `SkipCSharpUnion` on a public union is a breaking change.
- Set `SkipCSharpUnion = true` together with every obstacle setting (table below) in a C# 15 project,
  for public unions of a library whose consumers compile as C# 14 or older (`is null`, `is not null`,
  `is string` are CS9327 there; CS8652 with the .NET 10 SDK), and to keep the 10.x meaning of `is null`.
- Multi-target projects: only builds with C# 15 + attribute type get C# unions. Shared code uses
  `Switch`/`Map`, `ReferenceEquals(union, null)` or `union is { }`.
- `Switch`/`Map` stay the default, also for a C# union: a missing handler is an error with every
  C# version, and they never box. A `switch` expression is the alternative for patterns and `when`
  clauses. Its limits: a missing case is only warning CS8509 (recommend
  `<WarningsAsErrors>$(WarningsAsErrors);CS8509</WarningsAsErrors>`), a `switch` statement is not
  checked, never add `_ =>`, a nullable member (reference type or `int?`) needs a `null` arm (CS8655).
- For a C# union the generator adds `HasValue` and `TryGetValue(out T)`, both with
  `[EditorBrowsable(EditorBrowsableState.Never)]`. The compiler calls them for patterns instead of
  `Value`, so a value type is not boxed. A value type is still boxed (`int`: 24 bytes per match) when:
  a member type of the union is or contains a type parameter (`Result<T>` gets no `TryGetValue` at
  all); the member types convert to each other by a cast (interface + implementation, `object`,
  base + derived class, `int` + `int?`); the pattern type is not a member type
  (`union is IComparable`); or the pattern needs the object (`union is object o`).
  `Switch`/`Map`/`IsX`/`AsX` never box. A member of type `int?` gets `TryGetValue(out int)`. Arrays
  with different element types count as distinct (`int[]`, `uint[]`): a pattern for such an array
  type matches only the member of that type.
- `HasValue`/`TryGetValue` exist for the compiler and describe the value, not the member: when the
  current member holds `null`, `IsX` is `true`, `HasValue` is `false` and `TryGetValue` returns
  `false`. In user code use `IsX`/`AsX`/`Switch`/`Map`. A direct call needs a typed `out` variable
  (`out int n`); `out var` is ambiguous (CS0121).
- Own members with these names: a public instance property `HasValue` of type `bool`, or a public
  instance non-generic method `TryGetValue` that returns `bool` and has one `out` parameter (declared
  or inherited, also from metadata) is TTRESG086 without a written attribute; with a written attribute
  the compiler uses it, and the generator reports warning TTRESG112.
  Every other member named `HasValue`/`TryGetValue` is allowed: it only stops
  the generation of `HasValue` (or of all `TryGetValue` methods), and the pattern reads `Value`.
- Prefer a struct. On a class C# union, `union is null` / `is not null` / `case null` / `is object`
  test the content: `is null` is `true` when the current member holds `null`. To test the reference
  write `union is { }`, `union == null` or `ReferenceEquals(union, null)`. Generated `==`/`Equals`
  test the reference. For `StructU? n`: `n is null` is also `true` when `n` has a value whose content
  is `null`; `n == null` and `n.HasValue` test only whether `n` has a value.
- Patterns of the union's own type are CS8121 for a C# union: `union is TUnion x`,
  `union is not TUnion`, `case TUnion x:`, `n is StructU u` with `StructU? n`. Write `union is { } x`
  / `n is { } u`.
- `union is object` is `false` for `null` content; `union is { }` and `is var` test the union itself;
  a boxed union (`object o = union`) matches only its own type.
- Never match on `default` of a struct union. `is null` is `true` for it, so a `null` arm also
  receives it. Every other content pattern does not match or throws `InvalidOperationException`;
  which of the two is not defined. Only `Value`, `AsX`, `Switch` and `Map` protect against
  `default` at run time.
- A pattern matches by runtime type, `Switch`/`Map` by member. For member types that convert to each
  other (interface + implementation, `object`, base + derived class) use `Switch`/`Map`.
- The compiler adds an implicit conversion from every member type with a public constructor, also
  with `ConversionFromValue = None`/`Explicit` and for interface, `object` and type-parameter
  members (`Result<int> r = 5;` for `[AdHocUnion<TypeParamRef1, string>] Result<T>` compiles only as
  a C# union). A generated implicit operator wins over it. Overload resolution changes: with
  `M(object)` and `M(FormattableOrText)` for `[AdHocUnion<IFormattable, string>]`, `M(5)` and
  `M(iFormattable)` bind the union overload (without C# union: `M(object)`); with an `object` member
  a call can be ambiguous (CS0121). A value that converts to two member types is CS0457 at the use
  site: use the constructor or factory method.
  With a written attribute, `ConversionFromValue = None`/`Explicit` does not restrict the conversion
  and is warning TTRESG112.

**Null cases** (measured with `[AdHocUnion<string, int>(T1IsNullableReferenceType = true)]`)

| Case | `Switch`/`Map` | `switch` expression with `null` arm | without `null` arm |
|---|---|---|---|
| Class union, null reference | `NullReferenceException` | `null` arm | `SwitchExpressionException` |
| Struct union, default value | `InvalidOperationException` | `null` arm | `SwitchExpressionException` |
| Member holds `null` (class and struct) | handler of the member, argument `null` | `null` arm | `SwitchExpressionException` |
| `nullRef?.Switch(...) ?? "fallback"` | `fallback` | — | — |

The handler of a nullable member knows the member; the `null` arm does not. `MapToFirstMember`: the
default value is T1, `Switch` calls the T1 handler; for a struct T1 a pattern matches the T1 type; a
stateless reference-type T1 is an obstacle (needs `SkipCSharpUnion = true`), and its handler receives
`null`.

**Configurations that do not fit a C# union**

Without a written attribute: the generator emits no attribute and reports **TTRESG086** (error, not
configurable, at the type identifier, one diagnostic listing all obstacles). Code fix "Set
'SkipCSharpUnion = true'" with fix-all; the same action as a refactoring (light bulb) on the attribute.
With a written attribute: the analyzer reports **TTRESG085** at the attribute for the requirement rules
only, and the generator reports warning **TTRESG112** at the type identifier for the semantic differences.

| Kind | Configuration | Without written attribute | With written attribute |
|---|---|---|---|
| requirement rule | `ConstructorAccessModifier` not `Public` (CS9385) | TTRESG086 | TTRESG085 |
| requirement rule | `ValueMemberName` not `Value` (CS9386) | TTRESG086 | TTRESG085, unless an own `Value` exists (must be a public instance property of type `object`/`object?`, else CS9386) |
| requirement rule | `ValueMemberAccessModifier` not `Public` (CS9386) | TTRESG086 | TTRESG085 |
| requirement rule | `SingleBackingFieldType` set (CS9386) | TTRESG086 | TTRESG085 |
| requirement rule | duplicated member type (no case type; `switch` throws `SwitchExpressionException` for it) | TTRESG086 | TTRESG085 |
| requirement rule | stateless reference-type member, also a type parameter with `class` constraint (always `null`) | TTRESG086 | TTRESG085 (a stateless member with `TypeParamRef` is not checked) |
| semantic difference | `ConversionFromValue = None`/`Explicit` (the compiler adds the conversion anyway) | TTRESG086 | TTRESG112 |
| semantic difference | own public constructor with one parameter passed by value, with `in` or as `params` (`ref`/`out` is no obstacle): the parameter type becomes a case type | TTRESG086 | TTRESG112 |
| semantic difference | own/inherited public instance `bool HasValue` property | TTRESG086 | TTRESG112 |
| semantic difference | own/inherited public instance non-generic `bool TryGetValue(out T)` | TTRESG086 | TTRESG112 |
| semantic difference | the type implements its public nested interface `IUnionMembers` | TTRESG086 | TTRESG112 (stateless rule still applies) |
| semantic difference | stateless `Nullable<T>` member (always `null`) | TTRESG086 | TTRESG112 |
| semantic difference | stateless type-parameter member without `struct`/`class` constraint | TTRESG086 | TTRESG112 |

With a union member provider, TTRESG112 lists only the provider and the stateless members, because the
compiler takes all other members from the provider. TTRESG086 then omits the rows for
`ConversionFromValue`, the constructor, `HasValue` and `TryGetValue`.

The written attribute on a regular union, Smart Enum or Value Object is TTRESG085 as well.

**TTRESG112** (warning from the source generator at the type identifier, configurable): a written
attribute together with a semantic difference of the table. One diagnostic lists all differences of
the type. When the user wants the behavior of the C# union (e.g. an own `HasValue`), suppress
TTRESG112 on purpose:
`#pragma warning disable TTRESG112`, `<NoWarn>`, `.editorconfig`. The warning is at the type identifier
of the declaration that carries the ad-hoc union attribute, so the `#pragma warning disable`/`restore`
pair must surround that declaration, not another partial declaration of the type. Otherwise change
the configuration, or replace the written attribute with `SkipCSharpUnion = true`.

**Serialization of a C# union**

- With an object factory for System.Text.Json and the Thinktecture converter in use, nothing changes.
- Without that converter, System.Text.Json of .NET 11 serializes a C# union on its own and silently:
  member value without discriminator (`5`), `Validate` is not called, JSON `null` gives an invalid
  `default` struct, object-shaped members (and `int` + `string` under `JsonSerializerOptions.Web`) are
  ambiguous and throw `JsonException`. Always check that the converter is registered. With
  `SkipCSharpUnion = true` serialization without converter throws `InvalidOperationException` (10.x).
- Swashbuckle with `AddThinktectureOpenApiFilters` on ASP.NET Core 11: same schema as on .NET 9/10.
- EF Core 11 rejects a union type without a value converter, C# union or not. With a value converter
  on the property it accepts the type: `[ObjectFactory<T>(UseWithEntityFramework = true)]` plus the
  converters of `Thinktecture.Runtime.Extensions.EntityFrameworkCore11` (every registration level);
  see `framework-integration.md`.

**Thinktecture types and `union` declarations**

- Never put a Thinktecture attribute on a `union` declaration (TTRESG083).
- Thinktecture types can be nested in a `partial union` since 10.7.0. A container without `partial`
  is CS0260. A nested type can be a case type of its container.
- A Thinktecture type can be a case type of a `union`, and a `union` can be a member type of an
  ad-hoc union (`[AdHocUnion<Pet, int>]`).

## Pattern matching: prefer `Switch`/`Map` over native `switch`

Native `switch` needs a `_ => …` arm that silently swallows newly added cases (exceptions: a
regular union in a C# 15 project and an ad-hoc union in a C# 15 project, see below); generated `Switch`
(side effects) and `Map` (value per case) are **exhaustive**, so adding a case is a compile error
at every call site. Full guidance — exhaustiveness,
`SwitchPartially`/`MapPartially`, the `[UnionSwitchMapOverload]` overloads for nested hierarchies,
static-lambda performance, explicit `TResult`, and the IDE light-bulb completion — is shared with
Smart Enums in **`references/switch-map.md`**.

An ad-hoc union that is no C# union (no C# 15 with the attribute type, TTRESG086, or `SkipCSharpUnion = true`) cannot be matched by its member types at all: a
pattern tests the union instance, so `union is int` never matches (warning CS0184) and a `switch`
arm for a member type is error CS8121. Use `Switch`/`Map` or `IsX`/`AsX` there.

Decision rule: `Switch`/`Map` stay the default for every union, also for a regular union in a
C# 15 project (closed), because a missing handler is a compile error in every project and with every
C# version. For a regular union in a C# 15 project, a `switch` **expression** without `_` is a valid alternative when
patterns or `when` clauses are needed. Its check is only warning CS8509, so recommend
`<WarningsAsErrors>$(WarningsAsErrors);CS8509</WarningsAsErrors>` in the project file. A `switch`
**statement** is not checked, and a nullable input needs a `null` arm (CS8655). The same rule holds
for an ad-hoc union in a C# 15 project (a C# union): `Switch`/`Map` stay the default,
and a `switch` expression is the alternative. Its limits are in "C# 15 unions".

## Setting interactions

Several settings silently force others:

- `TXIsStateless = true` → auto-sets `TXIsNullableReferenceType = true` for reference types.
- `TXIsStateless = true` on a type parameter without a `struct`/`class` constraint → the member is
  annotated `T?` (since 10.7.0): `As{Member}` returns `T?`, the constructor parameter and the
  `Switch`/`SwitchPartially` delegate parameters are `T?`, `Value` is nullable. For a value type
  argument `T?` is `T`. With a `struct`/`unmanaged` constraint nothing is annotated and `Value` stays
  non-nullable. Reading the member for a reference type argument needs a null check (CS8602; CS8622 for
  a method group or an explicitly typed lambda).
- `ConstructorAccessModifier` (**ad-hoc unions only**) → also sets accessibility of the generated
  factory methods, but **not** of the conversion operators (C# requires user-defined operators to be
  `public`). To restrict creation to custom factory methods, also set `ConversionFromValue =
  ConversionOperatorsGeneration.None`. (Regular unions do not read `ConstructorAccessModifier` at all;
  they control conversion operators via `ConversionFromValue`.)
- `SingleBackingFieldType = typeof(TBase)` → implies `UseSingleBackingField = true` (conflict with
  explicit `false` is `TTRESG075`).
- `FactoryMethodGeneration` → `None` suppresses all factories (even type-param/duplicate members);
  `Always` generates for all; `Default` generates for all when any trigger is present.
- `DefaultValueHandling = MapToFirstMember` (**ad-hoc struct unions only**) → `default(TUnion)` becomes
  the first member (T1). Requires a struct (`TTRESG081`) and a stateless T1 (`TTRESG082`); drops the
  generated `IDisallowDefaultValue` and the uninitialized-throw branches, so `TTRESG047` no longer fires
  on `default`.
- `SkipCSharpUnion` (default `false`) → in a C# 15 project with `UnionAttribute` the generator adds
  the attribute and `HasValue`/`TryGetValue`; then a non-public `ConstructorAccessModifier`,
  `ValueMemberName` other than `Value`, a non-public `ValueMemberAccessModifier`,
  `SingleBackingFieldType`, `ConversionFromValue = None`/`Explicit`, a duplicated member type and a
  stateless reference-type / `Nullable<T>` / type-parameter member without a `struct` or `class` constraint are TTRESG086
  (full list in "C# 15 unions"). `true` → no attribute, no `HasValue`/`TryGetValue`.
- A written `[System.Runtime.CompilerServices.Union]` → the generator adds no second one; TTRESG085
  for the requirement rules and for `SkipCSharpUnion = true`, warning TTRESG112 for the semantic
  differences (both kinds are listed in "C# 15 unions"). `ConversionFromValue = None`/`Explicit`
  does not remove the implicit conversion that the compiler adds.

## Common pitfalls

- Forgetting `partial` (base type for regular unions).
- Expecting conversion operators for `object`/interface/type-parameter members — use ctor/factory.
- Serializing an ad-hoc union without an `[ObjectFactory<T>]`.
- The union attributes depend on the package version. Check the referenced version of
  `Thinktecture.Runtime.Extensions`. From 10.7.0 write `[RegularUnion]` and `[AdHocUnion<T1, T2>]`
  in new code: they are the recommended attributes. The non-generic `[Union]` and the generic
  `[Union<T1, T2>]` stay supported and generate the same code, so an existing usage needs no
  change. The analyzer reports only the suggestion `TTRESG1002` (Info) for them, which does not
  fail a build, also with `TreatWarningsAsErrors`. To switch, apply the code fix of `TTRESG1002`,
  whose "fix all" replaces both kinds; on the command line
  `dotnet format analyzers --diagnostics TTRESG1002 --severity info`. The generated code does not
  change. The fix does not change `typeof(UnionAttribute<,>)`. Code that reads the attributes by
  reflection must look for `RegularUnionAttribute` and `AdHocUnionAttribute<,>` after the
  switch. Without the code fix, replace `[Union<` with `[AdHocUnion<` by search and replace,
  which is safe. Do not search and replace `[Union]` or `[Union(` without a check of each match,
  because MessagePack-CSharp has a `[Union(...)]` attribute and .NET 11 has `[Union]`. Below
  10.7.0 write `[Union]` and `[Union<T1, T2>]`, because the recommended attributes do not exist
  there (`[AdHocUnion<T1, T2>]` gives CS0308). Never put both attributes of a kind on one type
  (`TTRESG066` for regular unions, `TTRESG063` for ad-hoc unions).
- CS0104 on `[Union]` (regular union) when the project targets .NET 11 and the file imports both
  `Thinktecture` and `System.Runtime.CompilerServices`: .NET 11 adds
  `System.Runtime.CompilerServices.UnionAttribute` for native C# 15 unions. Fix: replace `[Union]`
  with `[RegularUnion]` by hand, because no code fix is offered in this state. To keep `[Union]`,
  write `using UnionAttribute = Thinktecture.UnionAttribute;` (per file or as `global using`) or
  `[Thinktecture.Union]`. With a version below 10.7.0 only these two ways exist.
- Using native `switch` with `_ =>` and losing exhaustiveness. For a regular union in a C# 15 project, omit
  `_` in a switch expression instead of adding it.
- `allows ref struct` on an ad-hoc type parameter (TTRESG073).
- Reading `Value`/`Switch`/`Map` on a `default` struct union — it throws `InvalidOperationException`,
  unless `DefaultValueHandling = MapToFirstMember` maps `default` to the (stateless) first member.
- Writing `[System.Runtime.CompilerServices.Union]` on an ad-hoc union in 11.x: the generator adds it.
  Write it only when a member of the union pattern is your own. See "C# 15 unions".
- An obstacle setting (`ConstructorAccessModifier`, `ValueMemberName`, `ValueMemberAccessModifier`,
  `SingleBackingFieldType`, `ConversionFromValue = None`/`Explicit`, duplicated member type, stateless
  reference-type / `Nullable<T>` / type-parameter member without a `struct` or `class` constraint) without `SkipCSharpUnion = true`
  in a C# 15 project: error TTRESG086. Set `SkipCSharpUnion = true` together with it.
- `union is null` on a class C# union with a nullable member, or `n is null` on a `StructU?`: tests
  the content. Use `ReferenceEquals(union, null)`, `union == null`, `union is { }`, `n.HasValue`.

## Worked examples in this repo

Real, compiled examples (correct by construction — CI builds them):

- Samples: `samples/Basic.Samples/Unions/` — regular (`Result.cs`, `ApiResponse.cs`, `Animal.cs`),
  ad-hoc (`TextOrNumber.cs`, `PartiallyKnownDate.cs`), serializable (`TextOrNumberSerializable.cs`);
  driver `Unions/DiscriminatedUnionsDemos.cs`.
- Exhaustive variants: `test/Thinktecture.Runtime.Extensions.Tests.Shared/TestAdHocUnions/` and
  `.../TestRegularUnions/`.
- Docs: `docs/Discriminated-Unions.md`, `docs/Discriminated-Unions-Customization.md`.

## Exact details

For precise property names/defaults (`T1Name`, `TXIsStateless`, `FactoryMethodGeneration`,
`SingleBackingFieldType`, `UnionSwitchMapOverload`, nested parameter-name modes) query **context7**
for `Thinktecture.Runtime.Extensions`, or see https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Discriminated-Unions and
https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Discriminated-Unions-Customization. For serialization helpers see
`references/object-factories.md`.

For Smart Enums see `references/smart-enums.md`; for Value Objects see `references/value-objects.md`;
for pattern matching see `references/switch-map.md`; for serializer/EF/ASP.NET wiring see
`references/framework-integration.md`; for generic (`Foo<T>`) unions see `references/generic-types.md`;
for diagnostics see `references/diagnostics.md`.
