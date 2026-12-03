# C# Best Practices

Cross-project objective best practices for C# access modifiers, Nullable Reference Types (including Unity-specific NRT caveats), and JetBrains `[PublicAPI]` annotations.

## Contents

- [`csharp-accessibility-best-practices.md`](csharp-accessibility-best-practices.md) — Microsoft .NET Framework Design Guidelines for visibility and member design.
- [`csharp-nullable-reference-types.md`](csharp-nullable-reference-types.md) — NRT contexts, attributes, generics, pitfalls, and Unity-specific considerations.
- [`jetbrains-public-api-annotation.md`](jetbrains-public-api-annotation.md) — JetBrains `[PublicAPI]` annotation semantics and usage checklist.

## Usage via `git subtree`

Add to a repository:

```bash
git subtree add --prefix=docs/best-practices/csharp https://github.com/kuan-lin-yeh/csharp-best-practices.git main --squash
```

Pull updates:

```bash
git subtree pull --prefix=docs/best-practices/csharp https://github.com/kuan-lin-yeh/csharp-best-practices.git main --squash
```

> Note: Merge PRs containing `git subtree add` / `pull` using **Create a merge commit** so Git preserves the `git-subtree-*` trailers for future pulls.
