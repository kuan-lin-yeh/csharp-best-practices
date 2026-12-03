# C# Best Practices

Cross-project objective best practices for C# access modifiers, namespace design, Nullable Reference Types (including Unity-specific NRT caveats), and JetBrains `[PublicAPI]` annotations.

## Contents

- [`csharp-accessibility-best-practices.md`](csharp-accessibility-best-practices.md) — Microsoft .NET Framework Design Guidelines for visibility and member design.
- [`csharp-namespace-design-best-practices.md`](csharp-namespace-design-best-practices.md) — Microsoft Framework Design Guidelines for namespace naming and collision avoidance.
- [`csharp-nullable-reference-types-best-practices.md`](csharp-nullable-reference-types-best-practices.md) — Official Microsoft and Unity guidance on Nullable Reference Types.
- [`jetbrains-public-api-best-practices.md`](jetbrains-public-api-best-practices.md) — JetBrains `[PublicAPI]` annotation semantics and caveats.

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
