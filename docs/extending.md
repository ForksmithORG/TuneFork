# Extending TuneFork

TuneFork is designed to be extended without modifying its core resources. Its built-in resources address common software documentation needs, while custom resources allow projects to introduce their own audiences, workflows, knowledge discovery methods, quality requirements, and output structures.

You can extend individual components independently or combine them to support more complex tasks.

Table of contents:

- [What should you extend?](#what-should-you-extend)
- [Where to add custom resources](#where-to-add-custom-resources)
- [Resource availability](#resource-availability)
- [Test your extensions](#test-your-extensions)
- [Maintain reusable resources](#maintain-reusable-resources)

## What should you extend?

Before creating a custom resource, identify which aspect of TuneFork needs to be extended.

| Requirement | Component | Action |
| --- | --- | --- |
| Combine the requirements of existing audiences. | [Persona](personas.md) | [Extend persona](./guides/extend-persona.md) |
| Support a new audience with specific goals and knowledge requirements. | [Persona](personas.md) | [Create persona](./guides/create-persona.md) |
| Introduce a new task or reusable workflow. | [SKILLs](skills.md) | [Create a skill](./guides/create-skill.md) |
| Improve discovery and interpretation of project knowledge. | [Context](context.md) | [Add context](./guides/add-context.md) |
| Establish additional quality and verification requirements. | [Standards](standards.md) | [Create standard](./guides/create-standard.md) |
| Produce content with a consistent structure and presentation.| [Templates](templates.md) | [Create an output template](./guides/create-output-template.md) |

You do not need to extend every component. Existing resources can be combined with custom resources according to your project's needs.

## Where to add custom resources

Keep custom resources in the `.tunefork/` directory, alongside your active `tunefork-config.yml` file (usually in your project's root).

The following example shows the directory structure after following [the extension guides](./guides/):

```plaintext
project/
├── tunefork-config.yml
└── .tunefork/
    ├── context/
    │   └── user-workflows.md
    ├── personas/
    │   ├── release-writer.md
    │   └── support-engineer.md
    ├── skills/
    │   └── generate-change-brief/
    │       └── SKILL.md
    ├── standards/
    │   └── user-impact.md
    └── templates/
        └── change-brief.md
```

There is no need to create directories for resource types you do not intend to extend.

Keeping custom resources separate from distributed resources allows you to maintain them alongside your project and update TuneFork without modifying its core files.

## Resource availability

Custom and built-in resources are subject to the same configuration rules.

By default, all available resources are eligible for use:

```yaml
resources:
  context: {}
  personas: {}
  skills: {}
  standards: {}
  templates: {}
```

If your configuration restricts eligible resources through `include` or `exclude`, ensure that your custom resources and their required dependencies are available.

Resource eligibility does not mean that every resource is used for every request. TuneFork selects resources according to the reader's needs and the selected workflow's dependencies.

See [Configuration reference](configuration.md) for details.

## Test your extensions

Test custom resources individually before combining them.

1. Submit a request that addresses the purpose of the new resource.
2. Check whether TuneFork selects and applies it appropriately.
3. Review the generated content and verification summary.
4. Refine the resource if the result does not meet its intended purpose.
5. Test it with different requests, AI agents, and models.

When investigating inconsistent results, identify which responsibility is not adequately fulfilled before modifying a resource.

| Problem                                              | Resource to review |
| ---------------------------------------------------- | ------------------ |
| Relevant project knowledge is being overlooked.      | Context            |
| Information is unsuitable for the intended audience. | Persona            |
| Required tasks or decisions are being skipped.       | Skill              |
| Quality requirements are not being satisfied.        | Standard           |
| The output structure is inconsistent.                | Template           |

## Maintain reusable resources

When extending TuneFork:

- Keep each resource focused on its own responsibility.
- Reuse existing resources before creating new ones.
- Keep changing project facts in their original sources.
- Avoid duplicating workflows, quality requirements, and output structures across resources.
- Design resources to be reusable across projects wherever possible.
- Keep resource dependencies explicit.
- Manage resource eligibility through the configuration file.

Extending TuneFork is not only a way to customise documentation generation. It is also a way to capture, maintain, and share expertise in how project knowledge is discovered, interpreted, communicated, and verified.
