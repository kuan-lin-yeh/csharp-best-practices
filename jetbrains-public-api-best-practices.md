# JetBrains `[PublicAPI]` Annotation — Best Practices

Externally sourced guidance for using `[PublicAPI]` from `JetBrains.Annotations`. This document covers only JetBrains-documented semantics and C# / ReSharper / Rider behavior (per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)); project-specific assembly scopes belong in the adopting repository's own docs.

**Primary source:** [Code annotation attributes | ReSharper Documentation](https://www.jetbrains.com/help/resharper/Reference__Code_Annotation_Attributes.html) (checked 2026-12-01)

---

## 1. Purpose

`[PublicAPI]` marks a symbol as **externally consumed public API** so ReSharper and Rider do not report it as unused when no callers exist inside the current solution.

From JetBrains' Code annotation attributes reference:

> *"This attribute is intended to mark publicly available APIs that should not be removed and therefore should never be reported as unused."*

Internally, `PublicAPIAttribute` is defined with `[MeansImplicitUse(ImplicitUseTargetFlags.WithMembers)]`:

```csharp
[MeansImplicitUse(ImplicitUseTargetFlags.WithMembers)]
public sealed class PublicAPIAttribute : Attribute
{
    public PublicAPIAttribute() { }
    public PublicAPIAttribute(string comment) { Comment = comment; }
    public string? Comment { get; }
}
```

The `WithMembers` flag is what propagates the "in use" assumption from an annotated type to its declared members (§3.2).

---

## 2. Required Import

```csharp
using JetBrains.Annotations;
```

The attribute lives in the [`JetBrains.Annotations` NuGet package](https://www.nuget.org/packages/JetBrains.Annotations/) (and can also be embedded in source via ReSharper/Rider's built-in annotation code).

---

## 3. Usage Rules

### 3.1 Apply at the type level for public API types

Place `[PublicAPI]` on the type declaration itself when the type's public surface is the external contract:

```csharp
[PublicAPI]
public sealed class MyService
{
    public void Execute() { ... }
}
```

### 3.2 Members inside a `[PublicAPI]` type do not need the attribute

Because `PublicAPIAttribute` carries `ImplicitUseTargetFlags.WithMembers`, annotating the enclosing type covers all declared members (methods, properties, fields, events, delegates). Repeating `[PublicAPI]` on every member adds noise without effect:

```csharp
// ✅ correct — attribute on the type, not on every member
[PublicAPI]
public static class MyExtensions
{
    public static void HelperA() { ... }
    public static void HelperB() { ... }
}

// ❌ noisy — redundant per-member attributes
[PublicAPI]
public static class MyExtensions
{
    [PublicAPI] public static void HelperA() { ... }
    [PublicAPI] public static void HelperB() { ... }
}
```

### 3.3 Apply at the member level when only specific members are externally consumed

If a type is `public` for technical reasons but only some of its members form the external contract, annotate only those members so unused internal plumbing can still be flagged:

```csharp
public abstract class MyBase
{
    [PublicAPI]
    public void Invoke() { ... }

    protected virtual void Dispose(bool disposing) { ... }
}
```

### 3.4 Optional `Comment` parameter

`PublicAPIAttribute(string comment)` accepts a comment explaining *why* a symbol is externally consumed (for example, reflection or binary compatibility). It has no runtime effect.

### 3.5 `partial` types — annotate exactly one fragment

C# forbids duplicating the same non-`AllowMultiple` attribute across `partial` declarations (**CS0579**). Place `[PublicAPI]` on one canonical fragment; `WithMembers` still covers members across all fragments. When adding the attribute to a fragment, preserve the `partial` keyword (dropping it triggers **CS0260**).

---

## 4. What `[PublicAPI]` Does NOT Do

| Misconception | Reality |
|---|---|
| Makes an `internal` type visible externally | No — it is an IDE analysis hint and does not affect C# accessibility rules. |
| Replaces XML doc comments | No — it carries no documentation contract. |
| Generates or enforces runtime null guards | No — it does not add parameter validation (such as CA1062 guards). |
| Suppresses C# compiler warnings | No — it suppresses IDE "unused symbol" inspections only. |
| Must be repeated on every member of a public type | No — type-level `[PublicAPI]` covers declared members (note: it does not propagate to nested types). |

---

## 5. Related JetBrains Annotations

From [Code annotation attributes](https://www.jetbrains.com/help/resharper/Reference__Code_Annotation_Attributes.html):

| Annotation | Purpose |
|---|---|
| `[PublicAPI]` | Marks externally consumed APIs so they are not reported as unused. |
| `[UsedImplicitly]` | Marks symbols used implicitly (e.g. via reflection or serialization). |
| `[MeansImplicitUse]` | Meta-attribute applied to custom attributes to mark decorated targets as implicitly used. |
| `[NoEnumeration]` | Indicates that an `IEnumerable` parameter is not enumerated (suppresses multiple-enumeration warnings). |
| `[Pure]` / `[MustUseReturnValue]` | Flags methods whose return values should not be ignored. |
