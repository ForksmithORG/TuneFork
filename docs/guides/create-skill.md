# Create a skill

Use a skill when a task requires a sequence of decisions. Create custom skills to support additional workflows, produce project-specific deliverables, or automate tasks that require a consistent approach.

Let's consider a skill for generating release change briefs that help existing users understand how a new software release affects their workflows. A change brief compares the previous and current behaviour, then identifies any action for the consumer. A template alone cannot decide whether the evidence supports that comparison.

Steps:

1. [Create the skill directory](#1-create-the-skill-directory)
2. [Define the skill](#2-define-the-skill)
3. [Check availability](#3-check-availability)
4. [Testing](#4-testing)
5. [Verify the result](#5-verify-the-result)

## 1. Create the skill directory

In the directory containing your `tunefork-config.yml` file (usually project's root), create `.tunefork/skills` directory. Inside of it, create directory for the skill. Choose a unique, descriptive name that reflects the task the skill performs. 

```plaintext
.tunefork/
└── skills/
    └── generate-change-brief/
```

## 2. Define the skill

Copy the [`skill.template.md`](../../tunefork/templates/skill.template.md) file as `.tunefork/skills/generate-change-brief/SKILL.md`. Define name and description in document's YAML front matter, and the rest of SKILL's definitions in the body. For maintainability, it's recommended to keep the skill name and skill directory the same. 

The following example defines a reusable workflow for generating release change briefs.

```markdown
---
name: generate-change-brief
description: Generate release change briefs that identify changes affecting existing users, their workflows, configurations, and integrations. Use when the reader needs to understand the practical implications of upgrading to a new software version.
---

# Generate change brief

## Objective

Help existing users understand how a software release affects their current workflows and determine whether they need to take action.

## Required dependencies

Read the active project configuration and respect resource eligibility.

- Context: All eligible context resources.
- Standards: All eligible standards, including evidence and accuracy.
- Personas: Select according to the reader's goal.
- Templates: None required.

Report missing or excluded dependencies and explain how they affect the completeness of the result.

## Inputs and context

Resolve the following from the request and available project context:

- Target project and release.
- Previous version or comparison baseline.
- Intended audience.
- Relevant components and workflows.
- Available evidence sources.

Ask for clarification when an unresolved input materially affects the accuracy or usefulness of the change brief.

## Workflow

1. Establish the target release and comparison baseline.
2. Discover relevant changes using available project sources, including source code, release notes, changelogs, issues, and pull requests.
3. Identify changes that affect existing users.
4. Establish the previous and new behavior for each relevant change.
5. Identify affected audiences, workflows, configurations, and integrations.
6. Determine whether users need to take action, distinguishing required actions from recommendations.
7. Prioritize changes according to their practical impact on the intended audience.
8. Verify all material claims against the applicable evidence and standards.

## Output

Organize the change brief into the following sections:

- Release overview.
- Changes affecting existing workflows.
- Breaking changes and compatibility concerns.
- Required actions.
- Recommended actions.

For each relevant change, describe:

- What changed.
- Who is affected.
- How the change affects existing workflows.
- What action, if any, is needed.
- Supporting evidence.

Omit sections that are not applicable. Do not present unverified assumptions as facts.

Follow the accuracy standard for the verification summary.

## Acceptance criteria

- Changes are verified against the target release and comparison baseline.
- Previous and new behavior are clearly distinguished.
- Practical implications are explained.
- Required actions and recommendations are not confused.
- Changes irrelevant to the intended audience are omitted.
- Missing evidence and unresolved implications are reported.
```

## 3. Check availability

If your [configuration file](../../tunefork-config.yml) does not restrict eligible SKILLs, you are ready for testing.

Your config has the following skills definition:

```yaml
resources:
  skills: {}
```

If configuration allows only specific skills, make sure this new skill is included as well.

For example, project includes only `generate-how-to` and `generate-reference`.

```yaml
resources:
  skills:
    include:
      - generate-how-to
      - generate-reference
```

```diff
resources:
  skills:
    include:
+     - generate-change-brief
      - generate-how-to
      - generate-reference
```

If any skill is excluded by your configuration, it should not affect your new skill unless the excluded skill is invoking newly added skill, in which case it should be removed from excluded list. However, SKILLs should be independed of each other, easy to add or remove without any changes to files other than config.

## 4. Testing

Try it in a fresh conversation. E.g.:

> Prepare a change brief for the latest release of <PROJECT_NAME>. Identify changes that affect existing users and their workflows.

You do not need to explicitly name the skill. TuneFork selects an eligible skill by matching its description to the request.

The same skill can be used across different projects, releases, and audiences without modifying its instructions.

For example:

- Identify changes in the latest release that affect third-party integrations.
- Prepare a change brief for system administrators upgrading from version 3.1 to 4.0.
- Explain how this release affects content editors and their existing publishing workflows.

It is recommended to test the same request with different AI agents and models. Even though TuneFork aims at providing consistent results across different AI models, complexity of request can require more or less capable AI assistants.

## 5. Verify the result

Check that the generated output meets the skill's acceptance criteria and provides the information needed by the intended audience.

Review the verification summary to establish which sources were consulted, which software versions were inspected, and whether any information could not be verified.

If the skill consistently produces unsuitable results, refine its description, workflow, output requirements, or acceptance criteria.

Keep project-specific facts in their original sources and project-specific configuration in `tunefork-config.yml`. This allows the skill to remain reusable across projects.
