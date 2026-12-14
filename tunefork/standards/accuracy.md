---
id: accuracy
---

# Accuracy standard

## Purpose

Produce information that is correct for the selected software state and honest about what has not been established. Apply [evidence](evidence.md) to every material claim and [Diátaxis](diataxis.md) to the form of output.

## Preconditions

Resolve the project, target version or revision, topic, persona and immediate need. If a choice materially changes correctness and cannot be established from the request or project policy, request clarification. Otherwise state a reasonable, verified assumption.

If the project context is incomplete, discover what is accessible and report gaps; do not manufacture missing project context.

## Validation workflow

1. Establish the scope and freeze the source state where possible.
2. Gather relevant evidence, including project policies and specifications as appropriate.
3. Draft from evidence rather than generating facts from memory and attaching citations afterwards.
4. Verify material claims against their sources; check identifiers, values, defaults, conditions and version applicability.
5. Check for omitted prerequisites, meaningful exceptions, and differences between intended and implemented behavior. For version-specific behavior, apply the [coverage check](#coverage-for-version-specific-behavior).
6. Validate code examples and procedures according to the requirements in Code and procedure validation.
7. Check persona relevance, terminology, accessibility, project conventions and documentation-type requirements.
8. Report limitations and unresolved gaps separately from the publishable material.

## Coverage for version-specific behavior

Apply this check whenever an answer or document describes software behavior for a specific version or revision, regardless of the documentation type or client. Use the request to bound the behavior under review. Before delivery, verify that the output covers each applicable item:

1. **Source revision.** Identify the repository, requested version or tag, and resolved commit or equivalent immutable revision. Cite the relevant source lines at that revision where line links are available.
2. **Entry point and default behavior.** Trace what triggers the behavior and what happens with the default configuration.
3. **Conditions and outcomes.** Trace the branches that materially affect the requested outcome, including configuration overrides, bypasses, errors, and fallbacks. State when a relevant fallback is absent if the evidence establishes that.
4. **Other mechanisms affecting the outcome.** Check for separate paths, hooks, or components that can change or supplement the same outcome. Cover the ones that apply within the requested scope.
5. **Evidence limits.** State what remains unresolved and distinguish behavior established by static inspection from behavior observed through execution.

If a required point cannot be established, identify the gap in the verification summary and apply the appropriate [validation status](#validation-status). Adapt the structure and depth to the documentation type and persona.

## Code and procedure validation

For every code example, command and procedure:

- Verify syntax, identifiers, signatures, arguments, configuration, dependencies and compatibility against the target version.
- Verify that all necessary prerequisites and setup steps are included.
- Verify that the documented steps are in the correct order.
- Verify that the stated results are supported by evidence.
- Check for unintended side effects and destructive operations.
- Verify that generated code follows the applicable coding standards and development practices established according to the evidence standard.
- Verify consistency with comparable implementations in the selected project, including structure, naming, dependencies, error handling and documentation.
- Apply available project-maintained code quality checks when feasible and authorized.
- Identify and justify any necessary deviation from established project conventions.

Prefer static inspection for checks that do not require execution.

When execution is necessary, feasible and authorized:

- Use an isolated test environment and synthetic data.
- Use the target software version and relevant configuration.
- Compare observed results with documented results.
- Do not modify existing software, infrastructure, project data or external state without explicit authorization.

When execution is not possible, perform static validation and report any remaining uncertainty.

Distinguish between static validation and execution validation. Never claim execution that did not occur.

For code or procedures that integrate with another system, verify the proposed behavior against both the selected project and the external system, using the applicable versions, public contracts, and development conventions.

## Requirements

- Preserve exact identifiers, signatures, configuration keys, commands, units and semantics when relevant.
- Distinguish examples from supported interfaces and recommendations from requirements.
- Do not generalize behavior across versions, deployments or platforms without evidence.
- Do not infer design intent, permissions, supported status or compatibility from code alone.
- Avoid promising outcomes that depend on conditions outside verified scope.
- Use clear, accessible language; adapt precision and detail to the persona without distorting facts.
- Never include credentials or sensitive data in examples.

## Freshness

Documentation is current relative to its declared source state, not merely its generation date.

- Resolve the requested target at generation time; record the revision or version actually inspected.
- Prefer current primary sources for that target over stale secondary accounts.
- If the source changes before delivery and the change can affect the output, recheck affected claims or state the newer state was not inspected.
- If freshness cannot be verified, state the inspected version or date and limitation.
- Do not describe unreleased functionality as generally available.

## Validation status

Use one of these outcomes:

| Status | Meaning |
| --- | --- |
| verified | All material claims are supported by appropriate evidence, and all necessary validation checks have passed. |
| qualified | Useful output containing clearly identified uncertainty, unresolved conflicts or necessary validation checks that could not be performed. |
| incomplete | Critical evidence or prerequisites are missing, preventing a trustworthy output. |

These are run-level assessments, not mathematical guarantees.

Execution is not required when static validation provides sufficient evidence. When execution is necessary to establish correctness but cannot be performed, report the limitation and assign the appropriate validation status.

Always distinguish static validation from execution validation.

## Delivery

Return the requested document in the project's format, plus verification summary (separate from the document if needed).

Use this fixed Markdown block at the end of every generated response. Keep all nine fields in this order and use visible URLs so the sources survive copying from a terminal.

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

- **Assumed persona** records the persona actually used, including an explicitly requested persona. Use `Unspecified` when the response proceeds without one.
- **TuneFork release** identifies the TuneFork revision that governed the response. **Project revision** and **Project version** identify the software inspected. For multiple projects or packages, use one nested bullet per entry. Use `Unestablished` for a value you couldn’t determine.
- **Validation** records what was checked and the result. Distinguish schema validation, static source review, and runtime testing.
- **Source availability** names any material source that could not be retrieved, its URL, and the access method that failed. **Unresolved** records what remains unknown after reviewing the available evidence.
- **Consulted resources** lists the sources actually used to generate the response. Use commit-pinned URLs with line anchors where available. Use `None` when no linked resources were used.

Do not publish, commit or create a pull request without user authorization. Never label unreviewed generated material as officially approved.

## Acceptance criteria

- Statements are correct within the established scope.
- Sources, revisions, assumptions and uncertainty are traceable.
- Claims of execution and validation reflect work actually performed.
- No material unsupported claim is presented as established fact.
- Output meets the reader's immediate need without sacrificing accuracy.
