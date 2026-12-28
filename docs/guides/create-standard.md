# Create a custom standard

TuneFork provides built-in standards that establish quality, accuracy, evidence, and documentation requirements. You can create custom standards to introduce additional requirements that apply across different skills and documentation types.

In this guide, you will create a standard that ensures software changes are documented with their practical impact on existing users and their workflows.

This standard can apply to change briefs, release notes, migration guides, upgrade instructions, and other documentation describing software changes.

Steps:

1. [Create a standard file](#1-create-a-standard-file)
2. [Define the standard](#2-define-the-standard)
3. [Check availability](#3-check-availability)
4. [Testing](#4-testing)
5. [Verify the result](#5-verify-the-result)

## 1. Create a standard file

In the directory containing your `tunefork-config.yml` file (usually project's root), create `.tunefork/standards` directory. 

Copy the [`standard.template.md`](../../tunefork/templates/standard.template.md) file as `.tunefork/standards/user-workflows.md`. Define ID in document's YAML front matter, and the rest of standard definitions in the body. Choose a unique, descriptive identifier that reflects the subject of the standard. For maintainability, it's recommended to keep the standard ID and file name the same. 

```plaintext
.tunefork/
└── standards/
    └── user-impact.md
```

## 2. Define the standard

The following example defines requirements for documenting the impact of software changes on existing users.

```markdown
---
id: user-impact
---

# User impact standard

## Purpose

Ensure that documentation describing software changes communicates their practical implications for existing users, rather than merely describing changes in implementation.

Enable users to determine whether their existing workflows are affected and whether action is required.

## Scope

Apply this standard when documenting changes between software versions that may affect existing users, workflows, configurations, or integrations.

Purely internal implementation changes with no established user-facing implications do not require a user impact description.

## Dependencies

- Evidence standard.
- Accuracy standard.
- Evidence of previous and new software behavior.
- Relevant knowledge of existing user workflows.

Use the `user-workflows` context when available and eligible.

## Requirements

1. Establish the software versions being compared.
2. Describe changes in terms of user-facing behavior, not only implementation details.
3. Identify the affected audiences, workflows, configurations, and environments.
4. Distinguish between previous and new behavior.
5. Identify relevant compatibility implications, including changes to supported interfaces, permissions, defaults, and dependencies.
6. Clearly distinguish between:
   - Required actions.
   - Recommended actions.
   - Optional opportunities to improve workflows.
   - Changes that require no action.
7. Do not claim that existing workflows remain unaffected without sufficient evidence.
8. Identify conditions and exceptions that limit the applicability of a change.
9. Adapt the description of user impact to the intended audience without omitting information necessary for that audience to make decisions.

## Verification

For each documented change, verify that:

- Previous and new behavior are supported by evidence.
- The relationship between the software change and the affected workflow is established.
- The affected audience and applicable conditions are identified.
- Any required action is justified by evidence.
- Relevant compatibility concerns are addressed.

Use static inspection when it provides sufficient evidence. When necessary, validate affected workflows according to the accuracy standard.

### Meets the requirement

"Starting with version 2.4, managing shared resources requires an additional permission. Existing users without this permission can no longer modify shared resources. Administrators must update the permissions of affected users to restore their access."

This description identifies the change, affected users, workflow implications, and required action.

### Fails the requirement

"Version 2.4 introduces a new permission check for shared resources."

This description identifies an implementation change but does not explain its implications for existing users or whether action is required.

These examples are illustrative, not claims about an actual software release.

## Missing evidence and conflicts

Do not infer user impact solely from changes in source code.

When the impact on existing workflows cannot be established, identify the unresolved implications rather than presenting assumptions as facts.

Do not state that no action is required when available evidence is insufficient to establish that conclusion.

Record unresolved implications and validation limitations in the verification summary according to the accuracy standard.

## Acceptance criteria

- The applicable software versions are identified.
- Material changes are described in terms of their user impact.
- Affected audiences and workflows are identifiable.
- Required actions are distinguished from recommendations and optional actions.
- Material conditions and exceptions are documented.
- Unverified implications are explicitly identified.
```

## 3. Check availability

If your [configuration file](../../tunefork-config.yml) does not restrict eligible standard, you are ready for testing.

Your config has the following standard definition:

```yaml
resources:
  standards: {}
```

If configuration allows only specific standard, make sure this new standard is included as well.

For example, project includes only `evidence` and `accuracy`.

```yaml
resources:
  standards:
    include:
      - evidence
      - accuracy
```

```diff
resources:
  standards:
    include:
+     - user-impact
      - evidence
      - accuracy
```

If any standard is excluded by your configuration, it should not affect your new standard unless the excluded standard is referencing newly added standard, in which case it should be removed from excluded list. However, standard should be independed of each other, easy to add or remove without any changes to files other than config.

## 4. Testing

Try it in a fresh conversation. E.g.:

> Prepare a change brief for the latest release of <PROJECT_NAME>. Identify changes that affect existing users and their workflows.

If the `generate-change-brief` skill requires all eligible standards, TuneFork applies the `user-impact` standard alongside the existing standards.

Here, again, we have the exact same prompt we had in new SKILL and new context. The important distinction between the three is that `user-workflows` context provides instructions for acquiring and interpreting knowledge, `generate-change-brief` SKILL provides instructions for using that knowledge to produce a specific deliverable, while `user-impact` standard establishes the quality requirements that the deliverable must satisfy and how to verify them.

The same standard can establish quality requirements for other requests:

- Generate release notes for the upcoming release.
- Create an upgrade guide for existing installations.
- Explain the implications of deprecated functionality.
- Document changes to configuration defaults.
- Generate migration instructions for third-party integrations.

You do not need to duplicate these requirements in every skill.

It is recommended to test the same request with different AI agents and models. Even though TuneFork aims at providing consistent results across different AI models, complexity of request can require more or less capable AI assistants.

## 5. Verify the result

Check whether the generated documentation satisfies the standard's acceptance criteria.

If a quality requirement is consistently misunderstood or cannot be reliably verified, refine its wording, conditions, verification instructions, or acceptance criteria.

Keep standards independent of individual releases, projects, and documentation types wherever possible.
