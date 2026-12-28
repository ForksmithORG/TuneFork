# Create a persona

Use a standalone persona when the existing audiences would bring assumptions you cannot keep.

In this guide, we'll take a look at a software `Support engineer`.

Support engineer can reproduce a problem through the interface but has no access to the source code or documentation.

Steps:

1. [Define new persona](#1-define-new-persona)
2. [Check availability](#2-check-availability)
3. [Testing](#3-testing)
4. [If the result differs](#if-the-result-differs)

## 1. Define new persona

Copy the [`persona.template.md`](../../tunefork/templates/persona.template.md) file as `.tunefork/personas/support-engineer.md`. Define ID, name, description and extends in document's YAML front matter, and the rest of persona's facts in the body.

Example of a new persona definition:

```markdown
---
id: support-engineer
name: Support engineer
description: Helps customers diagnose export problems using the interface.
---

# Persona: Support engineer

## Profile
Handles customer reports without access to the customer's server.

## Goals
Identify the visible symptom and offer the next check a customer can perform.

## Knowledge
### Assumed knowledge
The export screen and the product version displayed in the interface.

### Required knowledge
Which export settings affect the result and when they changed.

### Knowledge not to assume
Shell access or knowledge of the application code.

## Content guidelines
Start with the symptom. Use the control labels the customer sees.

## Scope
Include a customer-facing check. Leave out implementation internals.
```

## 2. Check availability

If your [configuration file](../../tunefork-config.yml) does not restrict eligible personas, you are ready for testing.

Your config has the following persona definition:

```yaml
resources:
  personas: {}
```

If configuration allows only specific personas, make sure this new persona is included as well.

For example, project includes only `developer` and `contributor`.

```yaml
resources:
  personas:
    include: 
      - developer
      - contributor
```

You need to add `support-engineer`.

```diff
resources:
  personas:
    include: 
      - developer
      - contributor
+     - support-engineer
```

Or your project excludes `documentarian` and `translator`.

```yaml
resources:
  personas:
    exclude: 
      - documentarian
      - translator
```

Your new persona is already included by default.

## 3. Testing

Try it in a fresh conversation. E.g.:

> As a support engineer, how should I respond to someone who says their CSV no longer has column names?

Look for a question about the installed version and a check of the Include headers control. A source-code walkthrough would miss this reader’s goal.

It is recommended to test the same request with different AI agents and models. Even though TuneFork aims at providing consistent results across different AI models, complexity of request can require more or less capable AI assistants.

## If the result differs

If the new persona is overlooked, request `support-engineer` explicitly. If that works, make the description more specific about the task.
