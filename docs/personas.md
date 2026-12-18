# Personas

Personas define the intended audience for the information TuneFork provides. They describe the reader's relationship with the software, their goals, existing knowledge, information needs and the context in which they will use that information.

Personas allow projects to capture their understanding of the people they serve and consistently apply that understanding whenever documentation is generated.

TuneFork uses personas to determine which information is relevant to the reader, how much detail to provide, which concepts require explanation and how the information should be presented.

Table of contents:

- [What problems do personas solve?](#what-problems-do-personas-solve)
- [How personas affect documentation](#how-personas-affect-documentation)
- [A relationship with software](#a-relationship-with-software)
- [Personas and skills are independent](#personas-and-skills-are-independent)
- [Definition](#definition)
- [Selection and inheritance](#selection-and-inheritance)
  - [What "persona inheritance" means?](#what-persona-inheritance-means)
- [Create persona](#create-persona)

## What problems do personas solve?

The same information can be technically accurate and still be completely unhelpful to a particular reader.

Without personas, an AI assistant must make assumptions about the reader's background, technical proficiency, responsibilities and intentions based on the prompt alone.

| Problem | How personas address it |
|---|---|
| Incorrect assumptions about existing knowledge | Define what the reader is expected to know and what needs explaining. |
| Information irrelevant to the reader | Establish the reader's goals and scope of interest. |
| Missing prerequisites | Identify knowledge and competencies required to accomplish the task. |
| Inappropriate terminology | Establish language and technical vocabulary suitable for the audience. |
| Excessive or insufficient detail | Define the expected depth of information. |
| Documentation serving multiple audiences poorly | Allow the same subject to be presented differently for each audience. |
| Repeated explanations of personal circumstances in prompts | Capture common audience requirements in reusable definitions. |

## How personas affect documentation

A person may interact with the same project in several different capacities. TuneFork selects the appropriate persona according to the reader's current goals and responsibilities. Readers can also explicitly request a particular persona.

Consider a request to explain different content types in CMS.

| Persona | Relevant information |
|---|---|
| [End-user](../tunefork/personas/end-user.md) | How to recognise, create and manage different types of content. |
| [Developer](../tunefork/personas/developer.md) | Registration, arguments, hooks and implementation examples. |
| [Integrator](../tunefork/personas/integrator.md) | REST API exposure, data exchange and compatibility with external systems. |
| [Contributor](../tunefork/personas/contributor.md) | Source code implementation, development conventions and testing requirements. |
| [Maintainer](../tunefork/personas/maintainer.md) | Backward compatibility, deprecations and maintenance implications. |
| [Documentarian](../tunefork/personas/documentarian.md) | Existing documentation coverage, terminology and relationships with other concepts. |
| [Translator](../tunefork/personas/translator.md) | Translatable labels, terminology, context and localisation considerations. |
| [Coordinator](../tunefork/personas/coordinator.md) | Responsibilities, affected teams and dependencies between tasks. |

The underlying software and its behaviour remain the same. What changes is the selection, depth, organisation and presentation of information.

## A relationship with software

A persona describes the capacity in which someone interacts with a project.

The same person can be:

- A Developer when building an extension.
- A Contributor when submitting a patch to source code.
- A Documentarian when writing a developer documentation.
- A Coordinator when organising release documentation.
- An End-user when publishing a blog post.

Their professional experience hasn't changed. Their immediate goals and information needs have. This is why persona selection depends on what the reader is trying to accomplish.


## Personas and skills are independent

A persona determines who the information is for, while a skill determines how to address the information need.

A developer might need a tutorial, an explanation, a reference or a how-to guide. Equally, a tutorial can be written for any of the eight existing personas.

Keeping these components independent allows TuneFork to support different combinations without maintaining separate workflows for every audience.

## Definition

A persona lives in `./tunefork/personas/<id>.md` and starts with YAML front matter.

| Field | Value |
| --- | --- |
| `id` | Stable selector used in configuration and parent lists |
| `name` | Human-readable audience name |
| `description` | Reader activity and relationship to the project, used for matching |
| `extends` | Optional list of parent IDs. Omit it or use an empty list for an independent definition. |

The [scaffold](../tunefork/templates/persona.template.md) separates Profile, Goals, Knowledge, Content guidelines and Scope. Knowledge distinguishes assumed knowledge, required knowledge and knowledge to avoid assuming. Content guidelines cover language, structure and context. Scope identifies inclusions and exclusions.

## Selection and inheritance

An explicit eligible persona takes priority. Otherwise TuneFork will match one or more audiences by task. A document type alone cannot identify a reader. When shared guidance suffices, the summary may say `Unspecified`. If no eligible persona fits, TuneFork will report that limitation and adapt to the stated need.

Parents are resolved recursively. Corresponding sections are combined by addition. Omitted sections retain inherited material and a common ancestor contributes once. The order of parents carries no override priority. Missing or excluded parents, cycles and incompatible requirements are reported. A child cannot remove an inherited restriction.

### What "persona inheritance" means?

For example, a project's code contributor combines characteristics of both a Developer and a Contributor, with additional project-specific knowledge requirements.

Additive inheritance allows projects to reuse these existing definitions and describe only what is specific to their audience. Improvements to the parent definitions also benefit their descendants.

## Create persona

Projects can define custom personas to reflect their own audiences and responsibilities, which usually span several existing personas. A custom persona can be created independently or extend one or more existing personas, inheriting their requirements and introducing additional ones.

More often than not, projects will need some kind of combination of existing personas. Before deciding to create a new one, get familiar with [default ones](../tunefork/personas/) and do consider [extending a persona](extending/extend-persona.md).

If the required persona has too little commons with default personas, follow the [Create a persona](extending/create-persona.md) guide.
