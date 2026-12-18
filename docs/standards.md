# Standards reference

[Component index](components.md) · [Selection rules](configuration.md#resource-selection) · [standards directory](../tunefork/standards/)

## Shipped standards

| ID | Review question | Effect |
| --- | --- | --- |
| [diataxis](../tunefork/standards/diataxis.md) | Does the form match the need? | Keep learning, doing, looking up facts and understanding distinct. Choose the audience separately. |
| [evidence](../tunefork/standards/evidence.md) | What supports each material claim? | Identify source, scope, revision and uncertainty. Separate supported, inferred, disputed and unverified claims. |
| [accuracy](../tunefork/standards/accuracy.md) | Can the reader rely on the result? | Check applicability, identifiers, conditions, omissions, examples and procedures. Report the checks performed. |

## Definition and applicability

A standard lives in `./tunefork/standards/<id>.md` and declares `id` in YAML front matter. It separates scope, requirements, verification and acceptance criteria. The conditions are in the scope so a rule loaded by a general workflow applies only to relevant claims.

## Evidence and checks

Standard uses:

- implementation for current behaviour,
- specifications for contracts,
- release records for availability, and
- decisions for rationale.

A source may support one of those claims while leaving another unresolved.

## Verification summary

The [accuracy standard](../tunefork/standards/accuracy.md#delivery) specifies the following order.

```markdown
## Verification summary:

- Documentation type: {documentation type}
- Assumed persona: {persona name(s) or Unspecified}
- Status: {verified | qualified | incomplete}
- TuneFork release: {version/tag/commit}
- Validation: {checks performed and their results}
- Source availability: {material source access limitations or No limitations encountered}
- Project revision: {Project/Package name - commit}
- Project version: {Project/Package name - version/tag}
- Unresolved: {unresolved questions or None}
- Consulted resources:
  - {resource title} — {full URL}
```

The summary can be separate from publishable copy when appropriate.

| Status | What it means |
| --- | --- |
| `verified` | Material claims have support and necessary checks passed. |
| `qualified` | The result is useful with identified limitations or incomplete checks. |
| `incomplete` | A critical prerequisite or source is missing and prevents a trustworthy result. |
| `unestablished` | Unknown revision or version information. |

## Add standard

For additional standards see [Create a standard](extending/create-standard.md) guide.
