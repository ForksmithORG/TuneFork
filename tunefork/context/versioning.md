---
id: versioning
---

# Version and source-state context

## Configuration

Discover release and revision information from `repositories` and `sources.releases`, supplemented by applicable specifications, documentation and decisions when relevant. The configuration's root `version` identifies the configuration format, not a project software version.

## Resolve the target

Use the request to establish whether it concerns an explicit release, current checkout, development branch, latest supported release or another identifiable source state.

- For a named release, resolve authoritative release records, artifacts, tags and corresponding source revisions.
- For a current checkout, identify its revision and relevant working-tree differences without changing the checkout.
- For a moving branch, identify the inspected commit where possible.
- For the latest stable or supported release, verify release and support information; do not infer it from the default branch.
- For multiple repositories, identify the relevant independently resolved revisions and establish the actual compatibility or release relationship.

If no target is specified, establish a reasonable target from the task and accessible project context, disclose the assumption and clarify only when it materially changes correctness.

## Interpret availability

Distinguish proposed, development, merged, released, supported, deprecated and removed functionality. Verify relevant dependencies, minimum versions and compatibility conditions in manifests, implementation and applicable project policies.

Record the inspected source state and source locators. For material without an identifiable revision, record its retrieval date and limitations. If a relevant source changes during the task, recheck affected claims or state the limitation.

No individual context-file version is required. Apply applicable evidence and accuracy standards to trace claims to their actual sources. Do not infer current accuracy from a document's publication date alone.
