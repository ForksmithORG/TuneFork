---
id: project
---

# Project context

## Configuration

Use the configuration selected for this invocation, validated against the TuneFork configuration schema for its declared format version. The distributed default configuration describes TuneFork itself; do not mistake it for the consuming project's configuration.

Read `project.name`, `project.description` and `project.website` when present. These identify the project, state its purpose and provide a discovery entry point. Confirm material details in relevant project sources. If the description or website is omitted, discover it from the selected repository, its README, manifests or official project website. Do not assume that the TuneFork installation is the project being documented.

## Scope

Establish the project, relevant component, immediate task, intended audience and applicable software state. Discover the project's purpose, capabilities, boundaries and terminology only to the extent needed for the request. Distinguish the project from related products, dependencies, forks and services.

## Multiple projects

Read `projects` as references to additional project configuration files. Resolve each relative reference against its declaring configuration, validate each independently and detect cyclic references. Keep project identities, repositories, revisions, terminology, policies and evidence separate. An aggregator without `project` has no project identity of its own.

Choose the relevant project or projects from the request. In comparisons, attribute facts to the correct project and source state; do not assume equivalent labels, concepts or releases have equivalent meanings.

## Resource boundaries

Honor `resources.context`, `resources.personas`, `resources.skills`, `resources.standards` and `resources.templates` as independent selection rules. Omitted collections and empty mappings permit all available resources. An include list permits only its exact IDs; an exclude list removes its exact IDs. Both filters together are invalid. An empty include permits none; an empty exclude excludes none.

The invoking workflow must establish resource eligibility before loading context. A selected context file does not authorize loading an excluded dependency. Where nested project configurations restrict resources, apply the intersection of eligible sets along the selected configuration path.

## Missing context

Discover relevant accessible sources instead of requiring edits to this file. Ask for clarification when identity or scope cannot be resolved and affects correctness. Record missing information rather than inventing project facts.
