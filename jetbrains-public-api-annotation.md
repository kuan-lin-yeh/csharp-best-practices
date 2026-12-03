# JetBrains `[PublicAPI]` Annotation — Best Practices

**Primary source:** [JetBrains Annotations — ReSharper/Rider Reference](https://www.jetbrains.com/help/resharper/Reference__Code_Annotation_Attributes.html)

Guidance on when and how to apply `[PublicAPI]` from `JetBrains.Annotations` to externally consumed library surfaces.

---

## 1. Purpose

`[PublicAPI]` is a JetBrains annotation that marks a symbol as **externally consumed public API**. It instructs ReSharper and Rider to **never report the annotated symbol as unused**, even when no callers exist inside the current solution.

Without the attribute, the IDE may flag public members as dead code if they have no internal references — even though external assemblies (downstream Unity projects, other Redux Unity modules, test harnesses) rely on them. `[PublicAPI]` prevents those false positives and makes the API contract explicit.

Internally, the attribute is defined as a specialisation of `[UsedImplicitly]`:

```csharp
[MeansImplicitUse(ImplicitUseTargetFlags.WithMembers)]
public sealed class PublicAPIAttribute : Attribute
{
    public PublicAPIAttribute() { }
    public PublicAPIAttribute(string comment) { Comment = comment; }
    public string? Comment { get; }
}
```

The `WithMembers` flag is what enables the propagation behaviour described in §3.2 — when the attribute is on a type, ReSharper/Rider treat all members of that type as used.

---

## 2. Required Import

```csharp
using JetBrains.Annotations;
```

The annotation lives in `JetBrains.Annotations.dll`, which ships with the Rider IDE and is also available as the [`JetBrains.Annotations` NuGet package](https://www.nuget.org/packages/JetBrains.Annotations/).

---

## 3. When to Apply `[PublicAPI]`

### 3.1 Apply at the **type** level for public API types

Place `[PublicAPI]` on the type declaration itself. This is the primary target.

```csharp
[PublicAPI]
public sealed class Store<TState>
{
    public TState GetState() { ... }
    public void Dispatch(Action action) { ... }
}
```

### 3.2 Nested members inside a `[PublicAPI]` type **do not** need the attribute

When the enclosing type is annotated, Rider/ReSharper extends the "externally consumed" assumption to all members within it. This is not custom inheritance logic — it is built in via the `ImplicitUseTargetFlags.WithMembers` flag on the attribute itself (see §1). Redundant per-member attributes add visual noise without effect.

```csharp
// correct — attribute on the type, not on every member
[PublicAPI]
public static class StoreExtensions
{
    public static IDisposable Subscribe<TState>(this Store<TState> store, Listener listener) { ... }
    public static TState GetState<TState>(this Store<TState> store) { ... }
}

// noisy — redundant per-member attributes
[PublicAPI]
public static class StoreExtensions
{
    [PublicAPI] public static IDisposable Subscribe<TState>(...) { ... }   // unnecessary
    [PublicAPI] public static TState GetState<TState>(...) { ... }         // unnecessary
}
```

### 3.3 Apply at the **member** level when only specific members are externally consumed

If a type is `public` for technical reasons but only some of its members form the external contract, annotate those members individually and leave the rest unannotated.

```csharp
public abstract class AsyncThunk<TSelf, TArg, TReturned, TState>
    where TSelf : AsyncThunk<TSelf, TArg, TReturned, TState>
    where TState : State
{
    [PublicAPI]
    public AsyncThunkTask<TReturned> Invoke(TArg arg)   // part of the public contract
    {
        // ...
    }

    // internal plumbing — not annotated, may be flagged unused freely
    protected virtual void Dispose(bool disposing) { ... }
}
```

This use-case is less common in this project; the preferred pattern is to make only truly public types `public` and annotate the whole type.

### 3.4 Optional `Comment` parameter

The attribute exposes a single-string constructor for documenting *why* a symbol is part of the API contract. Use it sparingly — only when the reason is non-obvious to a future maintainer (e.g. consumed via reflection, used by a generator, kept for binary compatibility).

```csharp
[PublicAPI("Generic CRUD adapter consumed by slice reducers; instances are typically held in static fields and never referenced from inside the assembly")]
public sealed class EntityAdapter<TId, TEntity>
    where TId : notnull
{ ... }
```

The comment has no runtime effect; it is metadata for human readers and shows up in Rider's tooltips.

### 3.5 Nested-type rule — `[PublicAPI]` covers members, not nested types

`[PublicAPI]` suppresses usage inspections on the annotated symbol and on its **declared members** (fields, methods, properties, delegates). It does **not** propagate to **nested types** — a `[PublicAPI]`-annotated outer class does NOT silence `*.Global` inspections on a nested `class` / `struct` / `enum` / `record` within it.

**Covered by the parent annotation (no extra attribute needed):**

```csharp
// Real example: src/CoreSDK.Redux.Toolkit/StateReferenceComparer.cs
[PublicAPI]
public static class StateReferenceComparer
{
    // Member (method) — covered by the class annotation
    public static IEqualityComparer<TState> For<TState>() where TState : State
        => ReferenceEqualityComparer<TState>.Instance;
}
```

**NOT covered — each nested type needs its own `[PublicAPI]`:**

```csharp
[PublicAPI]
public abstract class AsyncThunk<TSelf, TArg, TReturned, TState>
    where TSelf : AsyncThunk<TSelf, TArg, TReturned, TState>
    where TState : State
{
    [PublicAPI]                                                            // required; outer does not transit
    public sealed record PendingAction(Guid RequestId) : Action;           // nested record → own annotation

    [PublicAPI]                                                            // required; outer does not transit
    public sealed record FulfilledAction(Guid RequestId, TReturned Result) // nested record → own annotation
        : Action;

    [PublicAPI]                                                            // required; outer does not transit
    public sealed record RejectedAction(Guid RequestId, Exception? Exception)
        : Action;
}
```

The inspection family covers both access and assignment uses (`NotAccessedField.Global`, `UnusedMember.Global`, `UnassignedField.Global`), but neither variant transits into nested types. Adding `[PublicAPI]` directly on each nested type clears the flags.

**Rule of thumb:** apply the AGENTS.md "All public types: `[PublicAPI]`" requirement **recursively** — every public type in `src/CoreSDK.Redux.*/`, including nested types, needs its own `[PublicAPI]`.

### 3.6 `partial class` — place the attribute on exactly one fragment

C# does not allow the same attribute to appear on more than one fragment of a `partial` declaration. Placing `[PublicAPI]` on two or more `partial class` fragments for the same type raises **CS0579 ("Duplicate attribute")** at compile time.

Choose one canonical fragment as the owner of the attribute and leave all other fragments unannotated. A good convention is the fragment that contains the type's primary members or the one whose filename best represents the whole type.

```csharp
// Store.cs — canonical fragment; carries [PublicAPI]
[PublicAPI]
public sealed partial class Store<TState> { ... }

// Store.Dispatch.cs — other fragments; no [PublicAPI]
public sealed partial class Store<TState> { ... }

// Store.Subscribe.cs — same: no [PublicAPI]
public sealed partial class Store<TState> { ... }
```

The `WithMembers` propagation still applies: all members across **all** fragments are covered by the single annotation on the canonical fragment.

**Sibling pitfall — do not strip `partial`.** When inserting `[PublicAPI]` on a fragment, leave the `partial` keyword intact. Editing only the canonical fragment with a script or IDE action that rewrites the whole declaration line can drop `partial`, producing **CS0260 ("Missing partial modifier on declaration of type")** because the sibling fragments still declare the type as `partial`. Verify the diff hunk surrounding the inserted attribute keeps the `partial public ...` modifier order untouched.

---

## 4. What `[PublicAPI]` Does NOT Do

| Misconception | Reality |
|---|---|
| Makes an `internal` type visible externally | No. It is purely an IDE hint; it has no effect on C# accessibility rules. |
| Replaces XML doc comments | No. Both are required on `public` API types. |
| Replaces CA1062 null guards on reference-type parameters | No. The annotation does not generate or enforce runtime checks; explicit null guards (e.g. `_ = param ?? throw new ArgumentNullException(nameof(param));`) are still needed. |
| Prevents the compiler from issuing warnings | No. It suppresses **IDE** "unused symbol" analysis only, not compiler warnings. |
| Must be on every member of a public type | No. One annotation on the type declaration suffices for all its members (but not for nested types — see §3.5). |

---

## 5. Quick Reference

| Situation | Rule |
|---|---|
| New `public` API type | Add `[PublicAPI]` to the type |
| Member inside a `[PublicAPI]`-annotated type | No `[PublicAPI]` needed |
| Nested delegate inside a `[PublicAPI]` class | No `[PublicAPI]` needed (delegate is a member) |
| Nested `class` / `struct` / `enum` / `record` in a `[PublicAPI]` type | Add `[PublicAPI]` to the nested type — does not transit |
| One fragment of a `partial class` | Annotate exactly one fragment; never duplicate across fragments |
| `internal` type anywhere | Never add `[PublicAPI]` (the annotation has no effect) |
| Only specific members of a type form the API | Annotate those members individually |
| Test fixture in `*.Tests` assembly | Do not add `[PublicAPI]` |
| Compiler-internal source generator (`IIncrementalGenerator`) | Do not add `[PublicAPI]` |

---

## 6. Relationship to Other JetBrains Annotations

`[PublicAPI]` is part of the `JetBrains.Annotations` family. Other common annotations from the same package:

| Annotation | Purpose |
|---|---|
| `[PublicAPI]` | Marks externally consumed API — suppresses "unused" warnings |
| `[NoEnumeration]` | Tells ReSharper not to warn about multiple enumeration of an `IEnumerable` |

When importing `JetBrains.Annotations`, prefer `using JetBrains.Annotations;` at the top of the file rather than a global using, so the dependency is explicit and grep-able.

→ **Accessibility rules that govern when `public` is appropriate:** [`csharp-accessibility-best-practices.md`](csharp-accessibility-best-practices.md)
→ **Nullable annotations and CA1062 null guards:** [`csharp-nullable-reference-types.md`](csharp-nullable-reference-types.md)
