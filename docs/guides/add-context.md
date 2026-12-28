# Add context

TuneFork provides built-in context resources for discovering and interpreting project knowledge. You can add custom context to help TuneFork understand aspects of a project that are not sufficiently covered by the existing resources.

In this guide, you will add context for understanding existing user workflows and how software changes affect them.

This context can support multiple skills, including generating change briefs, migration guides, release notes, and how-to guides.

Steps:

1. [Create a context file](#1-create-a-context-file)
2. [Define the context](#2-define-the-context)
3. [Check availability](#3-check-availability)
4. [Testing](#4-testing)
5. [Verify the result](#5-verify-the-result)

## 1. Create a context file

In the directory containing your `tunefork-config.yml` file (usually project's root), create `.tunefork/context` directory. 

Copy the [`context.template.md`](../../tunefork/templates/context.template.md) file as `.tunefork/context/user-workflows.md`. Define ID in document's YAML front matter, and the rest of context definitions in the body. Choose a unique, descriptive identifier that reflects the subject of the context. For maintainability, it's recommended to keep the context ID and file name the same. 

```plaintext
.tunefork/
└── context/
    └── user-workflows.md
```

## 2. Define the context

The following example defines how TuneFork discovers and interprets knowledge about existing user workflows and the effects of software changes on them.

```markdown
---
id: user-workflows
---

# User workflows context

## Purpose and scope

Establish how existing users accomplish tasks, which software capabilities their workflows depend on, and how changes in the software affect those workflows.

Apply this context when understanding changes in functionality, configuration, interfaces, permissions, integrations, or supported procedures.

## Configuration

Discover relevant information from:

- `repositories`: Implemented behavior, public interfaces, configuration, and tests.
- `sources.documentation`: Documented user workflows, procedures, and supported functionality.
- `sources.releases`: Changes between software versions. 
- `sources.issue_trackers`: Reported problems, feature requests, and user experiences.
- `sources.specifications`: Expected behavior and public contracts.
- `sources.decisions`: Rationale and decisions affecting existing workflows.

When these locations are not explicitly configured, discover relevant accessible sources.

## Discovery

Establish, where relevant:

- Tasks users perform with the software.
- Capabilities and interfaces used in those tasks.
- Required permissions and configurations.
- Dependencies and external integrations.
- Expected outcomes.
- Supported variations and alternative workflows.
- Version-dependent behavior.

Discover evidence of existing workflows in user documentation, examples, tests, support discussions, issue reports, and implemented interfaces.

Identify relationships between workflow dependencies and changes in the software.

## Interpretation

Distinguish between:

- Documented workflows and observed user workflows.
- Supported functionality and reliance on internal implementation details.
- New capabilities and changes to existing capabilities.
- Optional improvements and unavoidable disruptions.
- Proposed changes and implemented changes.
- Changes affecting all users and changes affecting specific environments, configurations, or audiences.

Use evidence from the applicable software versions to establish whether a workflow remains available, requires modification, or is no longer supported.

Do not assume that a change in implementation necessarily changes a user workflow.

## Missing or conflicting information

When a workflow is not documented, consult other available evidence, including examples, tests, issues, and support discussions.

When sources disagree, establish their applicable versions, environments, and configurations.

Do not infer that a workflow is unaffected solely because its changes are absent from release notes.

Report workflows and implications that cannot be established from available evidence.
```

## 3. Check availability

If your [configuration file](../../tunefork-config.yml) does not restrict eligible context, you are ready for testing.

Your config has the following context definition:

```yaml
resources:
  context: {}
```

If configuration allows only specific context, make sure this new context is included as well.

For example, project includes only `project` and `architecture`.

```yaml
resources:
  context:
    include:
      - project
      - architecture
```

```diff
resources:
  context:
    include:
+     - user-workflows
      - project
      - architecture
```

If any context is excluded by your configuration, it should not affect your new context unless the excluded context is referencing newly added context, in which case it should be removed from excluded list. However, context should be independed of each other, easy to add or remove without any changes to files other than config.

## 4. Testing

Try it in a fresh conversation. E.g.:

> Prepare a change brief for the latest release of <PROJECT_NAME>. Identify changes that affect existing users and their workflows.

TuneFork can use the `user-workflows` context as a dependency of the `generate-change-brief` skill (note that this prompt is exactly the same as prompt for `generate-change-brief` skill). This means that SKILLs and context complement each other and will help TuneFork providing more complete results when it is possible to add both. 

The important distinction between the two is that `user-workflows` context provides instructions for acquiring and interpreting knowledge, while `generate-change-brief` SKILL provides instructions for using that knowledge to produce a specific deliverable.

The same context can support other requests:

- Explain how upgrading to the latest version affects existing integrations.
- Identify which documented procedures need updating after a release.
- Create a migration guide for existing users.
- Explain whether a deprecated feature affects existing user workflows.
- Identify documentation gaps in commonly used workflows.

You do not need to create a separate context resource for each of these tasks.

It is recommended to test the same request with different AI agents and models. Even though TuneFork aims at providing consistent results across different AI models, complexity of request can require more or less capable AI assistants.

## 5. Verify the result

Check whether TuneFork discovers relevant user workflows, understands their dependencies, and correctly interprets the available project evidence.

If relevant knowledge is consistently overlooked or misinterpreted, refine the context's discovery and interpretation instructions.

Keep changing project facts in their original sources rather than duplicating them in context files.
