# C# Namespace Design — Best Practices

Externally sourced .NET namespace naming and collision-avoidance guidance from Microsoft's Framework Design Guidelines. Per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md), this document contains only Microsoft's official guidance; project-specific namespace hierarchies belong in the adopting repository's own docs.

**Primary source:** [Names of Namespaces — .NET Framework Design Guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-namespaces) (checked 2026-12-01)

---

## 1. Official Template

From Microsoft's Framework Design Guidelines:

> *"`<Company>.(<Product>|<Technology>)[.<Feature>][.<Subnamespace>]`"*

| Segment | Meaning |
|---|---|
| `<Company>` | Prevents global collisions across organizations |
| `<Product|Technology>` | Stable, version-independent product or technology name |
| `[.<Feature>]` | Optional grouping for a feature area |
| `[.<Subnamespace>]` | Logical sub-grouping within a feature |

---

## 2. Microsoft's DOs, CONSIDER, and DON'Ts

### DO

- > *"DO prefix namespace names with a company name to prevent namespaces from different companies from having the same name."*
- > *"DO use a stable, version-independent product name at the second level of a namespace name."*
- > *"DO use PascalCasing, and separate namespace components with periods (e.g., `Microsoft.Office.PowerPoint`). If your brand employs nontraditional casing, you should follow the casing defined by your brand, even if it deviates from normal namespace casing."*

### CONSIDER

- > *"CONSIDER using plural namespace names where appropriate."*
  (For example, `System.Collections` instead of `System.Collection`. Brand names and acronyms are exceptions: `System.IO`, not `System.IOs`.)

### DO NOT

- > *"DO NOT use organizational hierarchies as the basis for names in namespace hierarchies, because group names within corporations tend to be short-lived. Organize the hierarchy of namespaces around groups of related technologies."*
- > *"DO NOT use the same name for a namespace and a type in that namespace."*
  (For example, do not provide a `Debug` class inside a `Debug` namespace — compilers may require full qualification.)
- > *"DO NOT introduce generic type names such as `Element`, `Node`, `Log`, and `Message`."*
  (Qualify them instead, e.g., `FormElement`, `XmlNode`, `EventLog`, `SoapMessage`.)

---

## 3. Four Collision-Avoidance Groups

Microsoft categorizes namespaces into four groups with different type-name collision rules (risk labels are an editorial summary of Microsoft's wording):

| Group | Definition | Collision guidance |
|---|---|---|
| **Application model** | Namespaces belonging to one application model (`System.Windows*`, `System.Web.UI*`) | High — *"DO NOT give the same name to types in namespaces within a single application model."* |
| **Core** | All `System` namespaces excluding application models and infrastructure (`System`, `System.IO`, `System.Xml`, `System.Net`) | Very high — *"DO NOT give types names that would conflict with any type in the Core namespaces."* |
| **Infrastructure** | Rarely imported namespaces used mainly for dev tools (e.g., `.Design` namespaces) | Low — *"Avoiding conflicts with types in these namespaces is not critical."* |
| **Technology group** | All namespaces sharing the first two segments (`<Company>.<Technology>*`, e.g., `Microsoft.Build.Utilities`, `Microsoft.Build.Tasks`) | Medium-high — *"It is important that types belonging to a single technology do not conflict with each other."* Also: *"DO NOT assign type names that would conflict with other types within a single technology."* |
