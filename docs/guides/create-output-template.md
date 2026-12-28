# Create an output template

TuneFork uses templates to provide a consistent structure and presentation for generated content. You can create custom output templates to accommodate your project's documentation conventions, publishing requirements, or preferred content organization.

In this guide, you will create an output template for release change briefs that communicate how software changes affect existing users and their workflows.

Steps:

1. [Create a template file](#1-create-a-template-file)
2. [Define the template](#2-define-the-template)
3. [Check availability](#3-check-availability)
4. [Associate the template with a skill](#4-associate-the-template-with-a-skill)
5. [Testing](#5-testing)
6. [Verify the result](#6-verify-the-result)

## 1. Create a template file

In the directory containing your `tunefork-config.yml` file (usually project's root), create `.tunefork/templates` directory and a new template file. 

Choose a unique, descriptive identifier that reflects the subject of the template. For maintainability, it's recommended to keep the template ID and file name the same. 

```plaintext
.tunefork/
└── templates/
    └── change-brief.md
```

## 2. Define the template

Define the content structure, section order, placeholders, and presentation conventions.

Use placeholders for information that TuneFork populates when generating the deliverable. Use Markdown comments to provide instructions about how individual sections should be populated.

The following example defines an output template for a release change brief.

```markdown
---
id: change-brief
description: Output structure for release change briefs describing the impact of software changes on existing users and their workflows.
---

# {Project name} {Release version}: Change brief

## Overview

<!-- Summarize the release and its significance for the intended audience. Identify the version used as the comparison baseline. -->

## Changes affecting existing workflows

<!-- Repeat the following subsection for each relevant change. -->

### {Change title}

{Brief description of the change}

- Previous behavior: {Behavior before the change}
- New behavior: {Behavior after the change}
- Affected users: {Relevant audiences}
- Affected workflows: {Relevant tasks and procedures}
- User impact: {Practical implications}
- Conditions and exceptions: {Where applicable}
- Action required: {Required action or verified absence of one}
- References: {Relevant evidence links}

## Breaking changes and compatibility

<!-- Describe changes that introduce compatibility concerns for existing installations, configurations, integrations, or workflows. -->

## Required actions

| Action | Affected users | Conditions |
| --- | --- | --- |
| {Action} | {Audience} | {Applicability} |

## Recommended actions

<!-- List actions that are beneficial but not mandatory. -->

## Unresolved implications

<!-- Identify user-facing implications that could not be established from available evidence. -->

## Related resources

<!-- Link to relevant release notes, migration guides, documentation, and other supporting resources. -->
```

The template defines the structure of the deliverable without prescribing how TuneFork discovers changes, interprets evidence, or verifies claims.

## 3. Check availability

If your [configuration file](../../tunefork-config.yml) does not restrict eligible template, you are ready for next step.

Your config has the following template definition:

```yaml
resources:
  templates: {}
```

If configuration allows only specific template, make sure this new template is included as well.

For example, project includes only `api-reference` and `dev-note`.

```yaml
resources:
  templates:
    include:
      - api-reference
      - dev-note
```

```diff
resources:
  templates:
    include:
+     - change-brief
      - api-reference
      - dev-note
```

If any template is excluded by your configuration, it should not affect your new template unless the excluded template is referencing newly added template, in which case it should be removed from excluded list. However, templates should be independed of each other, easy to add or remove without any changes to files other than config.

Note: if any SKILL is using this new template, make sure it's not excluded in the config file.

## 4. Associate the template with a skill

To ensure that the `generate-change-brief` skill produces output using this template, update its `Required dependencies` section:

```markdown
- Templates: `change-brief`.
```

Update its `Output` section accordingly:

```markdown
## Output

Use the `change-brief` template for the structure and presentation of the deliverable.

Populate applicable sections with verified information. 
Remove instructional comments and unused placeholders.
Omit sections that are not applicable.

Follow the accuracy standard for the verification summary.
```

A template can also be optional if the skill needs to accommodate different output formats.

The same template can be used by multiple skills without duplicating its structure in their instructions.

## 5. Testing

Try it in a fresh conversation. E.g.:

> Prepare a change brief for the latest release of <PROJECT_NAME>. Identify changes that affect existing users and their workflows.

TuneFork selects the `generate-change-brief` skill, resolves its dependencies, and uses the `change-brief` template to organize the generated content. The template defines how the deliverable is structured and presented. The quality requirements that the deliverable must satisfy and how to verify them is defined in `user-impact` standard.

It is recommended to test the same request with different AI agents and models. Even though TuneFork aims at providing consistent results across different AI models, complexity of request can require more or less capable AI assistants.

## 6. Verify the result

Check whether the generated deliverable follows the template's structure and presentation conventions.

Ensure that:

- Applicable sections are populated.
- Headings and content organization are consistent.
- Instructional comments and unused placeholders are removed.
- The structure accommodates different types of software changes.
- Verification requirements are satisfied independently of the template.

If the structure does not adequately serve the intended audience, refine the template without modifying the skill's workflow or the applicable standards.
