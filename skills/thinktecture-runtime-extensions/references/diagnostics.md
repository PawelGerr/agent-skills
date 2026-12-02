# Analyzer Diagnostics (curated)

The library ships its `TTRESG####` rules across three analyzers
(`ThinktectureRuntimeExtensionsAnalyzer` for usage, `…RegularUnionCoverageAnalyzer` for TTRESG090,
`…InternalUsageAnalyzer` for internal-API misuse); some rules come from the source generators.
**Treat an analyzer error as the authoritative instruction** — many have code fixes. The full,
authoritative table is `docs/Analyzer-Diagnostics.md` (and the wiki). This file is a curated subset of
the codes worth knowing **proactively** because they prevent generating non-compiling or silently-wrong
code; check the full table for anything not here.

## General / shared (all families)

| Code | Meaning |
|---|---|
| TTRESG006 | Type must be `partial`. The #1 "nothing generated" cause. The rule covers the attributed type; an enclosing type without `partial` is compiler error CS0260. |
| TTRESG001 / TTRESG003 | Field must be `readonly` / property must be get-only (and TTRESG034/035 for base-class members, TTRESG042 for `init`). |
| TTRESG004 | The type must be a `class` or a `struct`. |
| TTRESG009 | All constructors must be `private`. Not reported for a closed regular union (C# 15), which allows every constructor accessibility. |
| TTRESG017 | The key member must not be nullable. |
| TTRESG043 | Primary constructors are not allowed — use a regular `private` constructor. Not reported for a closed regular union (C# 15), e.g. `partial record Shape(string Name)`. |
| TTRESG046 | `Switch`/`Map` arguments must be **named** (see `references/switch-map.md`). |
| TTRESG047 | A value-object/enum variable must be created via a factory, not `default`. |
| TTRESG110 | `IDisallowDefaultValue` has no effect on reference types (default is `null`) — remove it or use a `struct`. Warning. |
| TTRESG063 | Only one category attribute (`SmartEnum`/`ValueObject`/`RegularUnion`/`AdHocUnion`) per type. Also reported for `[AdHocUnion<T1, T2>]` together with `[Union<T1, T2>]`. |
| TTRESG083 | Never put a Thinktecture attribute (`SmartEnum`, `ValueObject`, `ComplexValueObject`, `RegularUnion`, `AdHocUnion`, `Union`, `ObjectFactory`) on a C# 15 `union` declaration: the attribute has no effect and nothing is generated. Choose the native `union` without the attribute, or a `partial class`/`partial struct` with the attribute (`union Pet(Cat, Dog)` becomes `[AdHocUnion<Cat, Dog>] public partial struct Pet;`). A Smart Enum and a regular union need a `partial class`. |
| TTRESG084 | Never write `abstract` or `closed` (C# 15) on a value object class, an ad-hoc union class, or a Smart Enum without derived inner types: the generator declares these types `sealed`, so the code cannot compile. Remove the modifier, or add derived inner types to the Smart Enum. A Smart Enum with derived inner types and the base type of a regular union can be `abstract` or `closed`. A class that has only `[ObjectFactory<T>]` is not affected. |
| TTRESG064 / TTRESG065 / TTRESG066 | More than one `SmartEnum` / `ValueObject` / union attribute on a type (the per-family duplicates of TTRESG063). TTRESG066 also covers `[RegularUnion]` together with the non-generic `[Union]`. `[AdHocUnion<T1, T2>]` together with `[Union<T1, T2>]` on one type is TTRESG063. |

## Smart Enum

| Code | Meaning |
|---|---|
| TTRESG002 | Smart Enum item field must be `public`. |
| TTRESG014 / TTRESG015 | Inner derived enum: first level must be `private`, deeper levels `public`. |
| TTRESG036 | The key type argument must not be nullable. |
| TTRESG037 | A Smart Enum with no derived types must be `sealed` (or add derived inner types). |
| TTRESG100 / TTRESG101 | No items (warning) / static **property** isn't an item — use a `static readonly` **field**. |

## Value Object

| Code | Meaning |
|---|---|
| TTRESG044 / TTRESG045 | Custom key member not found / key member type mismatch (with `SkipKeyMember`). |
| TTRESG048 / TTRESG049 | String VO needs an equality comparer / complex VO with string members needs a comparison (see `references/equality-and-comparers.md`). |
| TTRESG057 / TTRESG058 | `AllowDefaultStructs` must be `false` when the key is a reference type / a member disallows defaults. |
| TTRESG080 | `AllowDefaultStructs` must be `false` when the type implements `IDisallowDefaultValue` manually (it disallows the default value). |
| TTRESG041 | Comparer's generic argument doesn't match the member type. |
| TTRESG102 / TTRESG103 | Comparer without equality comparer / equality comparer without comparer. |
| TTRESG104 | A member should be `required` to ensure initialization. |
| TTRESG105 | `ComparisonOperators` and `EqualityComparisonOperators` settings mismatch. |
| TTRESG109 | `EmptyStringInFactoryMethodsYieldsNull` has no effect on a struct (the implied `NullInFactoryMethodsYieldsNull` is ignored too) — remove it or use a class. |

## Discriminated Union

| Code | Meaning |
|---|---|
| TTRESG053 | A derived union type must not be generic (nested cases and outside cases of a closed union; an outside case nested in a generic type counts as generic). |
| TTRESG054 | A regular union must be `sealed` or have only private constructors (non-sealed intermediates need a private ctor). A closed intermediate (declared `closed`, or with `[RegularUnion]` and generated `closed`, which needs at least one case) is exempt; an attributed derived type without any case is reported. Also checked for outside cases. |
| TTRESG055 | A **record**-based union must be `sealed` — a record that is not closed can't nest; use classes or closed records (C# 15) for nested hierarchies. A closed intermediate record is exempt; an attributed derived record without any case is reported. Also checked for outside cases. |
| TTRESG056 | A non-abstract derived union must not be less accessible than the base. For an outside case of a closed union, the effective accessibility counts (containing types of case and union): an `internal` case of a `public` union or a `public` case in an `internal` type is reported. |
| TTRESG067 | An ad-hoc union must declare at least two member types. |
| TTRESG071 / TTRESG072 | `TypeParamRef` index out of range / used on a non-generic union. |
| TTRESG073 | Ad-hoc unions don't support `allows ref struct` type parameters. |
| TTRESG074 | A `TypeParamRef` used as a key needs `where T : notnull`. |
| TTRESG075 | `SingleBackingFieldType` conflicts with `UseSingleBackingField = false`. |
| TTRESG076 | An extra `ValidateFactoryArguments` parameter must be by-value with no default (no `ref`/`out`/default). |
| TTRESG077 | An ad-hoc union member type must not be less accessible than the union (the generated operators would not compile). |
| TTRESG079 | Every ad-hoc union member type needs a built-in implicit conversion to `SingleBackingFieldType` (user-defined conversions are rejected). Use a common base class or interface, or remove `SingleBackingFieldType`. Stateless reference-type members are exempt when the union has at least one non-stateless member. |
| TTRESG081 / TTRESG082 | `DefaultValueHandling = MapToFirstMember` requires a struct union / a stateless first member (`T1IsStateless = true`). |
| TTRESG085 | Applies to a **written** `[System.Runtime.CompilerServices.Union]` (C# 15). Never combine it with: a type that is not an ad-hoc union, a non-public `ConstructorAccessModifier`, `ValueMemberName` other than `Value`, a non-public `ValueMemberAccessModifier`, `SingleBackingFieldType`, a duplicated member type, a stateless reference-type member, or `SkipCSharpUnion = true`. Fix the configuration, remove the attribute, or remove `SkipCSharpUnion`. Details: `discriminated-unions.md` ("C# 15 unions"). |
| TTRESG086 | Error from the **source generator**, not configurable, at the type identifier: in a C# 15 project with `UnionAttribute`, an ad-hoc union without a written attribute does not fit a C# union, so the generator adds no attribute. One diagnostic lists all obstacles: non-public `ConstructorAccessModifier`, `ValueMemberName` other than `Value`, non-public `ValueMemberAccessModifier`, `SingleBackingFieldType`, duplicated member type, `ConversionFromValue = None`/`Explicit`, own public constructor with one parameter (by value, `in` or `params`; `ref`/`out` is no obstacle), own public `bool HasValue` / `bool TryGetValue(out T)`, nested `IUnionMembers`, stateless reference-type / `Nullable<T>` / type-parameter member without a `struct` or `class` constraint. Fix: change the configuration or set `SkipCSharpUnion = true` (code fix "Set 'SkipCSharpUnion = true'" with fix-all; the light bulb on the attribute offers the same action); for the obstacles that only TTRESG086 knows, a written attribute also works (then warning TTRESG112, suppressed on purpose). `NoWarn`, `.editorconfig`, `#pragma` have no effect. In `dotnet build` it hides the analyzer diagnostics of the same build. Never suppress TTRESG086 with `[SuppressMessage]`: the compiler then writes no new assembly. Details: `discriminated-unions.md` ("C# 15 unions"). |
| TTRESG087 | A closed **generic** regular union can have nested cases only; a class outside the union type that derives from it is an error. Nest the class. |
| TTRESG088 | A case of a closed regular union must not be `file`-local or nested in a `file`-local type (the generated code cannot name it); the union gets no generated code. Remove `file`. |
| TTRESG089 | Error from the **source generator** at the union name: two cases get the same parameter name in one generated `Switch`/`Map` (both naming modes; the message names both cases). The union gets no generated code. Rename a case or change `NestedUnionParameterNames`. Names that never meet in one signature do not count. |
| TTRESG090 | Error from the separate `ThinktectureRuntimeExtensionsRegularUnionCoverageAnalyzer` (safety net) for a class that is neither abstract nor closed and derives from a regular union of the same project: (1) the union has generated code whose case list lacks the class (e.g. the class is emitted by another source generator, which this generator cannot see), or (2) the union is not closed, has no generated code, and the class is not nested in it. Reported at the class, or at the union when the class exists only in generated code. Nest the class, use a closed union for an outside case, or declare the class in user code. |
| TTRESG106 / TTRESG107 | Inner type should derive from the union / generic ad-hoc union references no type parameter via `TypeParamRef`. |
| TTRESG111 | Warning: the modifier `abstract` prevents a closed regular union. With C# 15 and `IsClosedTypeAttribute` the generator declares a regular union `closed`, but not when the user wrote `abstract`. Code fix "Replace 'abstract' with 'closed'" (fix every partial declaration; fix-all does it in one step). To keep the version 10 form, keep `abstract` and suppress the warning. Do not apply the fix in a multi-target project with a target that cannot compile `closed`. Details: `discriminated-unions.md` ("Regular unions"). |
| TTRESG112 | Warning from the **source generator** at the type identifier, for a **written** `[System.Runtime.CompilerServices.Union]` on an ad-hoc union whose configuration compiles, but that the C# compiler treats differently from the generated members: `ConversionFromValue = None`/`Explicit`, own public constructor with one parameter (by value, `in` or `params`), own or inherited public `bool HasValue` / `bool TryGetValue(out T)`, nested `IUnionMembers`, stateless `Nullable<T>` member, stateless type-parameter member without a `struct` or `class` constraint. One diagnostic lists all differences; with `IUnionMembers` it lists only the provider and the stateless members. Configurable (`#pragma`, `NoWarn`, `.editorconfig`). Fix: change the configuration or replace the attribute with `SkipCSharpUnion = true`; when the user wants the behavior of the C# union, suppress TTRESG112 on purpose. Details: `discriminated-unions.md` ("C# 15 unions"). |
| TTRESG1002 | Info. `[RegularUnion]` and `[AdHocUnion<T1, T2>]` (since 10.7.0) are recommended instead of the non-generic `[Union]` and the generic `[Union<T1, T2>]`. The suggestion carries the code fix for both. `[Union]` and `[Union<T1, T2>]` stay supported and are not obsolete. |

## Object Factory

| Code | Meaning |
|---|---|
| TTRESG050 / TTRESG051 | `[UseDelegateFromConstructor]` method must be `partial` / must not be generic. |
| TTRESG059 / TTRESG060 | `HasCorrespondingConstructor = true` needs a matching single-arg ctor / not allowed on Smart Enums. |
| TTRESG061 / TTRESG062 | Missing/mis-signed static `Validate` / missing `ToValue()` when writing is enabled. |
| TTRESG068 / TTRESG069 / TTRESG070 | Multiple factories conflict on EF / model binding / overlapping serialization frameworks. |
| TTRESG078 | An object factory with a ref-struct value type must not enable `UseWithEntityFramework` or `UseForModelBinding` (a ref struct cannot be an EF/model-binding generic argument). A `ReadOnlySpan<char>` factory may still set `UseForSerialization = SystemTextJson`. |
| TTRESG108 | A ref-struct factory is ignored by MessagePack and Newtonsoft.Json, and by System.Text.Json unless the value type is `ReadOnlySpan<char>` — serialization falls back to the key-based conversion. |

## Internal-API & info

- **TTRESG1000** — using a `Thinktecture.Internal` type from outside (different category:
  `ThinktectureRuntimeExtensionsInternalUsageAnalyzer`).
- **TTRESG1001** — consider a `static` lambda for `Switch`/`Map` (info; see `references/switch-map.md`).
- **TTRESG097–099** — internal generator failures; report if persistent (097/099 are errors, **098 is a warning**).

## Suppressing diagnostics

Rarely correct for errors (they signal broken generation). When you must, scope it tightly:

```csharp
#pragma warning disable TTRESG048
[ValueObject<string>] public partial class MyVo;
#pragma warning restore TTRESG048

[SuppressMessage("ThinktectureRuntimeExtensionsAnalyzer", "TTRESG048")]   // TTRESG1000 uses the *InternalUsageAnalyzer* category
```

`.editorconfig`: `dotnet_diagnostic.TTRESG048.severity = none`.

## Exact details

Full table with severities and per-rule guidance: `docs/Analyzer-Diagnostics.md` and
https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Analyzer-Diagnostics.
