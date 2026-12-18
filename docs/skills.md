# Skills reference

Skills define how TuneFork accomplishes a particular task. They capture the knowledge, decisions and processes required to turn a reader's request into a useful result.

They are result of converting documentation expertise into reusable workflows that different AI assistants can follow across different software projects.

Table of contents:

- [What problems do skills solve?](#what-problems-do-skills-solve)
- [What value do existing skills bring?](#what-value-do-existing-skills-bring)
  - [Skills as a mechanism for sharing expertise](#skills-as-a-mechanism-for-sharing-expertise)
- [Why are skills a separate component?](#why-are-skills-a-separate-component)
- [Definition](#definition)
- [Create a SKILL](#create-a-skill)

## What problems do skills solve?

Without skills, the AI assistant independently decides how to approach each request. The user may need to understand documentation methodologies, provide detailed prompts, specify research procedures and repeatedly correct the output.

Skills make that expertise available without requiring the user to possess it.

| Problem | How skills address it |
|---|---|
| Inconsistent approaches to the same task | Define a repeatable workflow. |
| Dependence on prompt-writing expertise | Associate the reader's intent with an appropriate workflow. |
| Missing research or preparation | Define required inputs, context and dependencies. |
| Inappropriate documentation type | Match the workflow to the reader's immediate need. |
| Incomplete results | Define expected outcomes and acceptance criteria. |
| Knowledge concentrated in experienced documentarians | Capture their processes in reusable, maintainable resources. |
| Repetition across projects | Allow the same workflow to operate with different project configurations. |

## What value do existing skills bring?

The fundamental value of skills is that they make expertise reusable, shareable, maintainable and versionable. This is particularly valuable in open-source projects, where experienced contributors' knowledge often disappears when they leave.

TuneFork comes with five predefined skills, suitable for any software project. Each skill describes the task's objective, required inputs and dependencies, steps to completion, expected output and acceptance criteria.

| Skill | Purpose | Expected result |
|---:|---|---|
| [`generate-tutorial`](../tunefork/skills/generate-tutorial/SKILL.md) | Designs a learning experience through guided practical work. | A starting state, achievable actions, observable checkpoints and a working result. |
| [`generate-how-to`](../tunefork/skills/generate-how-to/SKILL.md) | Helps the reader accomplish a specific task. | Prerequisites, decisions, ordered actions, success check and relevant recovery steps. |
| [`generate-reference`](../tunefork/skills/generate-reference/SKILL.md) | Organises factual information for consultation. | Consistent entries covering supported values, constraints, defaults and exceptions where known. |
| [`generate-explanation`](../tunefork/skills/generate-explanation/SKILL.md) | Builds understanding of concepts, relationships and decisions. | An account of how parts interact and which trade-offs or rationale are supported. |
| [`onboard-contributor`](../tunefork/skills/onboard-contributor/SKILL.md) | Helps potential contributors discover suitable opportunities and take their first actionable steps. | An evidence-backed participation route, next action and way to check progress. Can combine documentation skills. |

TuneFork selects skills according to the reader's immediate needs. A single request may involve multiple skills, and the same skill can be used across different projects and audiences.

### Skills as a mechanism for sharing expertise

An experienced documentarian knows how to investigate a feature, identify prerequisites, design a learning progression, anticipate mistakes and establish whether the reader has achieved the intended outcome.

A skill makes that expertise transferable.

It also allows extending TuneFork to workflows beyond documentation generation, such as:

- Identifying documentation gaps.
- Auditing existing documentation against source code.
- Assessing documentation impact of a pull request.
- Preparing release documentation.
- Discovering breaking changes and migration requirements.
- Onboarding new contributors.
- Comparing implementations across projects.

Each of these can reuse existing context, personas and standards.

## Why are skills a separate component?

Consider a request to generate a tutorial for a WordPress contributor.

- [Configuration](./configuration.md) identifies WordPress and its knowledge sources.
- Context establishes how to discover and interpret WordPress-specific knowledge.
- Persona establishes what the contributor knows and needs to learn.
- **Skill determines how to design and deliver the learning experience.**
- [Standards](./standards.md) establish the quality requirements the tutorial must satisfy.
- Template provides a reusable structure where applicable.

The same tutorial skill can subsequently be used for a TYPO3 integrator, a Drupal maintainer or a FAIR end-user without modifying the workflow itself.

## Definition

A skill lives in `./tunefork/skills/<name>/SKILL.md`. Front matter contains `name` and `description`, the task and circumstances that distinguish this workflow. SKILL directory matches the SKILL `name`.

## Create a SKILL

Projects can introduce custom skills to support their own processes, recurring tasks and specialised documentation needs. To create a new SKILL, see [Create a skill](extending/create-skill.md) guide.
