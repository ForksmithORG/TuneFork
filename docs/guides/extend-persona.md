# Extend a persona

More often than not, projects will need some kind of combination of existing personas. Before deciding to create a new one, get familiar with [default ones](../tunefork/personas/) and do consider extending one or more personas.

In this guide, we'll take a look at a software `Release writer`.

A release writer documents changes and contributes the result for review. Reuse the [Documentarian](../../tunefork/personas/documentarian.md) and [Contributor](../../tunefork/personas/contributor.md) requirements.

Steps:

1. [Define new persona](#1-define-new-persona)
2. [Include specifics](#2-include-specifics)
3. [Check availability](#3-check-availability)
4. [Testing](#4-testing)
5. [If the result differs](#if-the-result-differs)

## 1. Define new persona

Copy the [`persona.template.md`](../../tunefork/templates/persona.template.md) file as `.tunefork/personas/release-writer.md`. Define ID, name, description and extends in document's YAML front matter.

Example of a new persona front matter:

```markdown
---
id: release-writer
name: Release writer
description: Prepares user-facing software release notes for contributor review.
extends:
  - documentarian
  - contributor
---
```

## 2. Include specifics

All definitions from parent personas are inherited. You only need to add what's specific for this persona that is not already defined in parent personas. See [inheritance explanation](../personas.md#what-persona-inheritance-means).

Example of a new persona body:

```markdown
# Persona: Release writer

## Goals
Identify which readers must change an existing habit.

## Content guidelines
Separate the text for publication from a review note that identifies
the evidence for the change and any open question.
```

## 3. Check availability

If your [configuration file](../../tunefork-config.yml) does not restrict eligible personas, you are ready for testing.

Your config has the following persona definition:

```yaml
resources:
  personas: {}
```

If configuration allows only specific personas, make sure this new persona and its parents are included as well.

For example, project includes only `developer` and `contributor`.

```yaml
resources:
  personas:
    include: 
      - developer 
      - contributor
```

You need to add both `release-writer` and its dependency `documentarian`.

```diff
resources:
  personas:
    include: 
      - developer 
      - contributor
+     - release-writer 
+     - documentarian
```

Or your project excludes `documentarian` and `translator`.

```yaml
resources:
  personas:
    exclude: 
      - documentarian
      - translator
```

Your new persona is already included by default but you need to include its dependency `documentarian` as well.

```diff
resources:
  personas:
    exclude: 
-     - documentarian
      - translator
```

## 4. Testing

Try it in a fresh conversation. E.g.:

> Use the release-writer persona. Draft a short release note about the CSV change and explain what I should give the reviewer.

Expect publishable wording for customers and a separate note citing the release evidence. Ask which inherited goals informed each part. The omitted Profile and Knowledge sections still apply.

It is recommended to test the same request with different AI agents and models. Even though TuneFork aims at providing consistent results across different AI models, complexity of request can require more or less capable AI assistants.

## If the result differs

If a parent conflicts with your needs, choose different parents or [create a standalone persona](create-persona.md).

Consider creating a [custom standard](create-standard.md) or [output template](create-template.md) to ensure more standardised and unified response.
