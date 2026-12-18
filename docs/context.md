# Context

Context represents the knowledge about a software project that TuneFork needs to understand. It defines how project knowledge is discovered, interpreted and applied to a particular request.

Context includes the project's purpose, architecture, repositories, terminology, governance, development practices, versioning and editorial conventions. Its resources define how this knowledge is discovered and interpreted from the project's available sources.

TuneFork uses the active configuration as a starting point for discovering relevant information and establishing its applicability to the requested topic, software version and environment.

Table of contents:

-

## What is considered context?

Software projects consist of considerably more than their source code. Their architecture, development practices, terminology, history, governance and editorial conventions all influence how the software is understood, used, maintained and documented.

TuneFork currently recognises eight areas of context.

| Context | What it establishes |
|---|---|
| [Project](../tunefork/context/project.md) | What the project is, its purpose, scope and relationship with other projects. |
| [Repositories](../tunefork/context/repositories.md) | Where the implementation lives, how it is organised and which files are relevant. |
| [Architecture](../tunefork/context/architecture.md) | How components interact, their responsibilities, dependencies and boundaries. |
| [Sources](../tunefork/context/sources.md) | Where additional project knowledge can be found and what information each source provides. |
| [Versioning](../tunefork/context/versioning.md) | Which software state the information applies to, including releases, revisions and feature availability. |
| [Governance](../tunefork/context/governance.md) | How decisions are made, responsibilities are distributed and contributions are managed. |
| [Glossary](../tunefork/context/glossary.md) | What terminology means within the project and how concepts are distinguished. |
| [Style guide](../tunefork/context/style-guide.md) | How the project communicates, including language, writing conventions and editorial preferences. |

These areas can be extended to accommodate additional project knowledge, such as deployment environments, compatibility policies, accessibility requirements or release processes.

## How does TuneFork use context?

There is an important architectural distinction between context resources and project context.

- Context resources contain reusable instructions for discovering and interpreting project knowledge.
- Project context is the knowledge established by following those instructions against the configured project's sources.

This distinction allows TuneFork to use the same context resources across entirely different software projects.

For example, `versioning.md` describes how to establish which version of the software is relevant to a request. The actual version, release history and availability of a particular feature are discovered from the project's sources.

When processing a request, TuneFork:

1. Identifies the project and available knowledge sources through its [configuration](../tunefork-config.yml).
2. Determines which [context](../tunefork/context/) resources are available and required by the selected workflow.
3. Discovers relevant project knowledge from the available sources.
4. Establishes how that knowledge applies to the requested topic, software version and environment.
5. Uses the established context when generating and verifying the response.
6. Reports missing, inaccessible or conflicting information where it affects the result.

## Why is context necessary?

Consider the following request:

> How do I contribute a documentation fix to this project?

Even with access to the entire project source code, an AI assistant may lack sufficient information to answer this question correctly.

| Context | Information needed |
|---|---|
| Project | Which part of project requires a documentation fix? |
| Repositories | Where is the original documentation maintained? |
| Architecture | Is the documentation written manually or generated from another source? |
| Sources | Where are documentation issues and contribution instructions recorded? |
| Governance | Which team maintains this documentation and how are changes reviewed? |
| Versioning | Does the correction apply to a released version or ongoing development? |
| Glossary | What do project-specific terms such as Dev Notes and Field Guide mean? |
| Style guide | Which editorial conventions should the correction follow? |

Depending on the documentation in question, the contributor may need to edit a Markdown file, submit a source code patch, report an issue or propose a change to a handbook.

Context allows TuneFork to establish which of these actions is appropriate.

## What problems does context addresses?

| Problem | How context addresses it |
|---|---|
| Project knowledge scattered across multiple platforms | Provides a consistent approach to discovering and interpreting distributed knowledge. |
| Outdated documentation | Establishes the applicable software state and identifies other sources against which documentation can be checked. |
| Project-specific knowledge held by experienced contributors | Makes the methods for discovering that knowledge reusable and transferable. |
| Identical terminology with different meanings across projects | Establishes terminology within the relevant project and component. |
| Generic answers that ignore project conventions | Incorporates project-specific practices, policies and editorial requirements. |
| Information applicable only to certain versions | Establishes version and environment applicability. |
| Multiple projects with different development practices | Allows each project's knowledge and conventions to be interpreted independently. |
| Repeated explanations of project background | Enables the assistant to discover relevant background information for each request. |

Context resources preserve the knowledge of how to discover knowledge.

If you were to populate context files with everything known about a project, you would eventually have another collection of documentation that requires maintenance and suffers from documentation drift.

By capturing how to discover, interpret and establish that information instead, TuneFork can revisit the original sources whenever the information is needed.

## Why is context separate from evidence?

These two components have closely related responsibilities.

- **Context** establishes where to look for information, how to interpret it and when it applies.
- **Evidence** establishes what supports a particular claim, how authoritative that support is and how it can be independently verified.

For example, versioning context helps establish which release is relevant to the reader. The evidence standard determines whether the available sources support a claim that a particular feature exists in that release.

## Definition

A context resource lives in `./tunefork/context/<id>.md` and declares `id` in YAML front matter. The heading and body identify the concern. It describes applicable requests, which configured sources to consult, how to interpret them and what to report when evidence is missing. A context ID does not introduce a new configuration property.

## Loading and limits

The shipped documentation workflows read all eligible context by default. A context file can limit its own work to a matching topic. A selected context cannot authorise access to an excluded source. If no release record is available, TuneFork will report the gap before dating a change.

## Create context

Projects can introduce additional context resources to support specialised knowledge discovery and interpretation. See [Add context](extending/add-context.md) guide.