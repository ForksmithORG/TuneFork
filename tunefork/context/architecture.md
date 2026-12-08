---
id: architecture
---

# Architecture context

## Configuration

Discover architecture from `repositories`, `sources.specifications`, `sources.documentation` and `sources.decisions`. These locations identify where to look, not a predefined architecture.

## Discover relevant structure

Inspect repository organization, manifests, component entry points, public contracts, tests and architecture or design documents. Trace the part of the system relevant to the request.

Establish, when relevant:

- Components and their responsibilities, dependencies, boundaries and interactions.
- Runtime and build-time relationships, lifecycle stages and data flow.
- Public interfaces and extension points versus internal implementation details.
- Relevant environments, configuration, defaults, external integrations and compatibility constraints.
- How components, packages and repositories relate to the selected project.

Use diagrams or other representations only when useful to the requested output. Do not assume a particular language, framework, architecture or deployment model.

## Interpret architecture

Distinguish documented design intent, implemented behavior, observed behavior and proposed changes. Trace interfaces and actual interactions before describing relationships. Consult accepted decisions for rationale rather than inferring motivation from code alone.

If a component or dependency cannot be inspected, state the resulting limitation. Do not manufacture a complete architecture from repository names or directory structure.
