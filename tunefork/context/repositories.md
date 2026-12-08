---
id: repositories
---

# Repository context

## Configuration

Read `repositories` as a mapping of project-local repository IDs to declarations. Each declaration identifies a remote repository through `url`, an existing checkout through `path`, or both.

Resolve local paths relative to the declaring configuration. For remotely loaded configurations, resolve relative references from their URL; do not interpret a remote relative path as permission to read the local filesystem. If both url and path are provided, verify that they identify the same repository before using the local checkout.

If repositories are omitted or empty, inspect the relevant current project workspace and its Git metadata when available. Do not assume that the workspace belongs to the selected project.

## File selection

Respect each repository's `include` or `exclude` patterns. Neither filter means all repository files are eligible; include restricts eligibility to matches, and exclude removes matches. An empty include selects none, an empty exclude removes none, and both filters together are invalid.

Match case-sensitive full paths relative to the repository root using forward slashes. Within a segment, `*` matches zero or more characters and `?` matches one. A whole `**` segment matches zero or more complete path segments. Do not match outside the repository root or bypass a filter through alternate URLs, links or local paths.

These filters govern files, not separate tracker or release records. Eligibility does not require reading every file.

## Discover relevant repository knowledge

Inspect metadata, README files, manifests, source trees, tests, documentation, contribution files, licenses and other eligible material relevant to the task. Discover issues, pull requests, tags and release records from repository metadata where available.

Establish each repository's purpose, ownership boundaries and relationship to the selected project. Distinguish upstream repositories, mirrors, forks, generated distributions and independent dependencies. Determine licensing at the applicable repository, package or file level only when relevant.

Use the applicable revision for each repository; matching branch names do not establish matching software states. Read available checkouts without changing their state. Use authorized repository access and report inaccessible sources; do not retrieve credentials or modify repositories without authorization.
