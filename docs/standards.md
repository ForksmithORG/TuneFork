# Standards

Standards define the quality requirements that TuneFork-generated documentation must meet, regardless of who requests it, which AI assistant generates it, or which project it describes.

Table of contents:

- [What problems do standards solve?](#what-problems-do-standards-solve)
- [How standards relate to other TuneFork components](#how-standards-relate-to-other-tunefork-components)
- [Why separating standards from skills?](#why-separating-standards-from-skills)
- [Definition and applicability](#definition-and-applicability)
- [Evidence and checks](#evidence-and-checks)
- [Verification summary](#verification-summary)
- [Create standard](#create-standard)

## What problems do standards solve?

Without standards, the quality of generated documentation depends heavily on the AI assistant, the model and the individual prompt. Even a well-defined workflow can produce inaccurate, incomplete or inappropriate documentation.

Standards establish shared requirements that apply across workflows and a consistent basis for generating, evaluating and verifying documentation.

| Standard | Purpose | Problem it addresses |
|---|---|---|
| [Diátaxis](../tunefork/standards/diataxis.md) | Defines the purpose and characteristics of each documentation type. | Documentation that mixes learning, problem-solving, reference and explanation. |
| [Evidence](../tunefork/standards/evidence.md) | Defines how information is discovered, evaluated and attributed to sources. | Unsupported claims, conflicting sources and outdated information. |
| [Accuracy](../tunefork/standards/accuracy.md)  | Defines how generated content is checked and verification results are reported. | Incorrect instructions, untested examples, missing prerequisites and undisclosed uncertainty. |

## How standards relate to other TuneFork components

Each component answers a different question.

| Component | Question |
|---:|---|
| [Configuration](./configuration.md) | Which project are we documenting? |
| [Context](./context.md) | Where do we find and how do we interpret project knowledge? |
| [Persona](./personas.md) | Who are we documenting it for? |
| [Skill](./skills.md) | How do we accomplish the requested task? |
| [Template](./templates.md) | How should the output be structured? |
| **Standard** | **What requirements must the result meet to be considered acceptable?** |

## Why separating standards from skills?

The same quality requirement can apply to multiple workflows.

For example, a tutorial, how-to guide, reference and explanation all need accurate information supported by evidence. Defining these requirements separately allows TuneFork to maintain them in one place and apply them consistently across skills.

It also allows projects to introduce their own quality requirements without rewriting existing workflows.

Examples of custom standards could include:

- Accessibility requirements for documentation.
- Internationalisation and translation readiness.
- Backward compatibility coverage.
- API documentation completeness.
- Inclusive language.
- Security and privacy requirements.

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
| ---: | --- |
| `verified` | Material claims have support and necessary checks passed. |
| `qualified` | The result is useful with identified limitations or incomplete checks. |
| `incomplete` | A critical prerequisite or source is missing and prevents a trustworthy result. |
| `unestablished` | Unknown revision or version information. |

## Create standard

For adding custom standards see [Create a standard](./guides/create-standard.md) guide.
