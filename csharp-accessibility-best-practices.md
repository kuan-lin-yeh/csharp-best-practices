# C# Accessibility Best Practices

Accessibility guidance distilled from Microsoft's official .NET Framework Design Guidelines and C# language reference. Per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md), this doc keeps only the externally-sourced guidance; project-specific accessibility conventions belong in the adopting repository's own docs.

**Primary sources:**
- [Access Modifiers — C# Programming Guide](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers)
- [Accessibility Levels — C# Reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/accessibility-levels)
- [.NET Framework Design Guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/)
- [Member Design Guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/member)
- [Nested Types](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/nested-types)
- [Field Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/field)
- [Virtual Members](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/virtual-members)

---

## 1. Core Principle — Minimum Necessary Visibility

**Apply the most restrictive access modifier that still allows your code to function correctly** —
the minimum-visibility principle of Microsoft's .NET Framework Design Guidelines (this is the
project's articulation of that principle, not a verbatim quote).

Every type and member should be as hidden as possible. Broadening visibility is a one-way door: once something is `public`, downstream consumers can depend on it and removing it is a breaking change. Making something more visible later is safe; restricting it later is not.

**Language defaults already follow this principle:**

| Declaration site | Default accessibility |
|------------------|-----------------------|
| Top-level type (in namespace) | `internal` |
| Class / struct member | `private` |
| Interface member | `public` |
| Enum member | `public` |

Only override these defaults when a larger visibility is explicitly required.

---

## 2. Access Modifier Reference

| Modifier | Accessible from |
|----------|-----------------|
| `public` | Any assembly |
| `internal` | Current assembly only |
| `protected` | Same class and derived classes (any assembly) |
| `protected internal` | Same assembly **or** derived classes in other assemblies |
| `private protected` | Same assembly **and** same/derived class |
| `private` | Containing type only |
| `file` | Same source file (top-level types only; cannot combine with others) |

**Constraint:** A member's declared type must be at least as accessible as the member itself. A `public` method cannot return an `internal` type.

---

## 3. Microsoft's Official Guidelines

### 3.1 Types

**DO** make top-level types `internal` unless they are explicitly part of the public API contract.

**DO NOT** expose types as `public` that exist solely to support other types in the same assembly. The public surface is a backward-compatibility contract — every `public` type you expose is one more thing you cannot freely refactor.

**AVOID** publicly exposed nested types. The only exception is when variables of the nested type are declared only in rare scenarios such as subclassing or advanced customization. (Source: [Nested Types](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/nested-types))

**DO NOT** use nested types if the type is likely to be referenced outside the containing type.

**DO NOT** use nested types if they need to be instantiated by client code (a public constructor implies the type has an independent identity and belongs at the top level).

### 3.2 Members

**DO NOT** provide instance fields that are `public` or `protected`. Expose data through properties instead, so you retain control points for validation and change notification. (Source: [Field Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/field))

**DO** use `public static readonly` fields only for predefined, immutable object instances (e.g., sentinel values, well-known defaults).

**DO NOT** assign instances of mutable types to `readonly` fields — `readonly` prevents the reference from being replaced, but not the object from being mutated.

**DO NOT** make members `virtual` unless you have a good reason and are aware of all the design, testing, and maintenance costs of virtual dispatch. (Source: [Virtual Members](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/virtual-members))

**DO** prefer `protected` over `public` for virtual members. Provide a `public` non-virtual wrapper that delegates to the `protected virtual` implementation:

```csharp
// ✅ correct
public void Execute() => ExecuteCore();          // public, non-virtual wrapper
protected virtual void ExecuteCore() { ... }     // extension point, visible only to subclasses

// ❌ avoid — exposes the extension point as part of the public contract
public virtual void Execute() { ... }
```

### 3.3 Constants and Static Classes

**DO** use `const` for values that will never change. The compiler inlines const values at call sites; changing a const is a binary breaking change for external callers.

**DO** use `public static readonly` when the predefined instance exists at runtime (e.g., `TimeSpan.Zero`).

**DO** use static classes sparingly — only as supporting classes for the object-oriented core. Do not treat a static class as a miscellaneous utility bucket. (Source: [Static Class Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/static-class))

---

## 4. Decision Checklist

Before choosing an accessibility level, answer these questions in order:

1. **Will external assemblies (user code, other modules) directly reference this type or member?**
   - No → use `private` or `internal`; stop here.
   - Yes → continue.

2. **Is it part of an intentional, documented public API contract?**
   - No → reconsider whether it truly needs to be external-facing.
   - Yes → continue.

3. **Does it satisfy the library's public-API contract (XML docs, null guards, `[PublicAPI]` if used)?**
   - No → satisfy the contract before making it `public`.
   - Yes → use `public`.

4. **Is it a virtual member?**
   - Yes → prefer `protected virtual` over `public virtual` unless the virtual behaviour itself is the public contract.

---

## 5. Quick Reference Table

| Situation | Use | Rationale |
|-----------|-----|-----------|
| Top-level type, not part of public API | `internal` | Assembly-private; freely refactorable |
| Type forming the public API contract | `public` | Backward-compatibility boundary |
| Implementation helper inside a class | `private` | Invisible even within the assembly |
| Cross-class helper within an assembly | `internal` | Visible assembly-wide but not outside |
| Data field on a class or struct | `private` | Expose via property for control |
| Extension point for subclasses | `protected` (or `protected virtual`) | Scoped to inheritance hierarchy |
| Nested type for external use | Avoid | Use a top-level type in a namespace instead |
