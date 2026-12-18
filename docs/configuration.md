# Configuration reference

[Format 1 schema](../tunefork/tunefork-config.schema.json) · [Entry point](../tunefork/TUNEFORK.md#configuration) · [Resource selection](#resource-selection)

The active `tunefork-config.yml` defines which project the assistant is documenting. All keys below are optional except the format version and the identity or reference requirements. Unknown keys are rejected by the format. The schema describes allowed values and supports editor assistance. The extension workflow requires no schema validator for now.

## Minimum configuration

```yaml
version: 1
project:
  name: My project
```

Current `version` is the integer `1`. A project release is established from the requested scope and available evidence. `project` requires a non-blank `name` when present. If you omit `project`, supply at least one entry in `projects`.

## Value types

| Type | Accepted values |
| --- | --- |
| Text | String containing at least one non-whitespace character |
| ID | Lowercase ASCII letters and digits in groups separated by a single hyphen or underscore. Pattern `^[a-z0-9]+(?:[-_][a-z0-9]+)*$` |
| URL | Absolute HTTP or HTTPS URI with a host. Use lowercase scheme and no spaces. |
| Local path | Single-line string beginning with `./`, `../` or `/`. Use `./docs` instead of `docs`. |
| Location | URL or local path |
| Locations | List of unique locations. An empty list is allowed except for an aggregator's project references. |
| Optional locations | One location, a locations list or `null` |

Resolve relative locations against the file declaring them. For a remote configuration, resolve relative references from its URL. A remote reference grants no local file permission. A declared source can still be unavailable. Missing entries leave room for discovery from permitted evidence.

## Project and repositories

| Field | Type | Meaning |
| --- | --- | --- |
| `project.name` | Text | Required display name within the project mapping |
| `project.description` | Text | Purpose. If absent, inspect project sources. |
| `project.website` | URL | Starting point for official project information |
| `repositories` | Mapping keyed by ID | One entry per repository. Keys are local to the project. |
| `repositories.<id>.url` | URL | Remote repository. Supply URL, path or both. |
| `repositories.<id>.path` | Local path | Existing checkout. When both fields exist, verify the checkout belongs to the remote. |
| `repositories.<id>.include` | Unique list of text globs | Permit matching files only |
| `repositories.<id>.exclude` | Unique list of text globs | Remove matching files from consideration |

Use at most one filter per repository. Without filters all files are eligible. Empty `include` selects none. Empty `exclude` removes none. Match case-sensitive full paths relative to the repository root. Use forward slashes. Within a segment `*` matches zero or more characters and `?` matches one. A whole `**` segment matches zero or more path segments. Quote globs in YAML. With no repositories, inspect the workspace and check its identity before relying on it.

Example:

```yaml
project:
  name: My project
  description: Exports reports in several formats.
  website: https://example.org/my-project
repositories:
  app:
    path: ./
    exclude: ["vendor/**", "node_modules/**"]
```

## Sources

Every field in `sources` takes a locations list, even for one item. These lists are discovery starting points. Use [evidence rules](./standards.md) to decide what each source establishes.

| Field | Look here for |
| --- | --- |
| `sources.documentation` | Handbooks, reference pages, learning materials |
| `sources.specifications` | Formal requirements and contracts |
| `sources.decisions` | Proposals, discussions, adopted decisions and rationale |
| `sources.releases` | Changelogs, release archives and availability |
| `sources.issue_trackers` | Issue records and discussions beyond repository discovery |

```yaml
sources:
  documentation: [./docs]
  specifications: [./specs]
  decisions: [./decisions]
  releases: [./releases.md]
  issue_trackers: [https://example.org/my-project/issues]
```

## Governance, contribution and editorial settings

| Field | Type | Meaning |
| --- | --- | --- |
| `governance.policy` | Text, locations list or `null` | Policy description or references. A single URL also fits text. Use a list to indicate sources unambiguously. |
| `contribution.guidelines` | Optional locations | How to contribute |
| `contribution.code_of_conduct` | Optional locations | Participation rules |
| `contribution.development_setup` | Optional locations | Environment and setup instructions |
| `editorial.language` | String | Default output language. Explicit localisation requests can take precedence. |
| `editorial.glossary` | Optional locations | Preferred terminology |
| `editorial.style_guide` | Optional locations | Writing conventions |

Language accepts 2–8 ASCII letters followed by zero or more hyphen-separated groups of 1–8 ASCII letters or digits, for example `en` or `pt-PT`. The pattern alone cannot establish that a locale exists. Omitted or null references do not establish that a policy is absent.


```yaml
governance:
  policy: [./GOVERNANCE.md]
contribution:
  guidelines: ./CONTRIBUTING.md
  code_of_conduct: ./CODE_OF_CONDUCT.md
  development_setup: null
editorial:
  language: en
  glossary: ./glossary.md
  style_guide: [./style.md]
```

## Resource selection

`resources` maps [context](context.md), [personas](personas.md), [skills](./skills.md), [standards](./standards.md) and [templates](templates.md) to independent filters. Use exact IDs, including skill names. Paths and globs belong elsewhere. The filters cover shipped and project resources together.

| Collection value | Effect |
| --- | --- |
| Omitted or `{}` | Allow all |
| `{include: [developer, integrator]}` | Allow only those two personas when used under `personas` |
| `{exclude: [translator]}` | Allow all other personas |
| `{include: []}` | Allow none |
| `{exclude: []}` | Allow all |

Each collection accepts either `include` or `exclude`. A list cannot contain the same ID twice. To leave a collection unrestricted, omit it or set it to `{}`. The value `null` is invalid.

An example to allow all available resources:

```yaml
resources:
  context: {}
  personas: {}
  skills: {}
  standards: {}
  templates: {}
```

A filter determines which resources TuneFork can use. The request and the selected workflow determine which ones it actually uses. For example, allowing both `developer` and `integrator` leaves TuneFork free to choose the persona that best fits the reader’s goal.

Filters also apply to dependencies. If your [Release Writer persona](extending/extend-persona.md) extends `documentarian` and `contributor`, an `include` list containing only `release-writer` leaves both parents unavailable. TuneFork reports the missing dependencies. The following configuration fragment makes all three personas available.

```yaml
resources:
  personas:
    include: [release-writer, documentarian, contributor]
```

The same rule applies to standards and templates required by a skill. The schema describes the format of resource IDs, but it cannot tell you whether the corresponding files exist.

## Project references

`projects` takes a locations list of configuration files. A configuration can describe its own project and reference others. A configuration containing only version, references and optional settings coordinates projects without acquiring its own identity.

```yaml
version: 1
projects:
  - ./php.tunefork-config.yml
  - ./xdebug.tunefork-config.yml
resources:
  personas:
    exclude: [translator]
```

Referenced configurations can themselves reference other projects. TuneFork reports circular references and tracks each project’s evidence and revision separately. A resource must be allowed by every configuration along the reference path. In the example above, if PHP allows only `translator` and `developer`, the parent configuration’s exclusion of `translator` leaves only `developer` available for PHP. [Extension discovery](components.md) stays anchored at the active entry configuration.

## Single-project example

The paths and URLs illustrate the format. Replace them with your own sources.

```yaml
version: 1
project:
  name: Acorn
  description: Exports reports in several formats.
  website: https://example.org/acorn
repositories:
  app:
    path: ./
    exclude: ["vendor/**", "node_modules/**"]
sources:
  documentation: [./docs]
  specifications: [./specs]
  decisions: [./decisions]
  releases: [./releases.md]
  issue_trackers: [https://example.org/acorn/issues]
governance:
  policy: [./GOVERNANCE.md]
contribution:
  guidelines: ./CONTRIBUTING.md
  code_of_conduct: ./CODE_OF_CONDUCT.md
  development_setup: null
editorial:
  language: en
  glossary: ./glossary.md
  style_guide: [./style.md]
resources:
  personas:
    exclude: [translator]
projects: []
```
