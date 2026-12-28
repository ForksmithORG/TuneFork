# Getting started with TuneFork

In this guide, you will use TuneFork with minimum configuration to explore a project, learn new concepts, generate documentation, and discover how to contribute.

Table of contents:

- [Prerequisites](#prerequisites)
- [1. Get TuneFork](#1-get-tunefork)
- [2. Start your AI agent](#2-start-your-ai-agent)
- [3. Explore what TuneFork can do](#3-explore-what-tunefork-can-do)
    - [Understand a project](#understand-a-project)
    - [Understand how something works](#understand-how-something-works)
    - [Learn by doing](#learn-by-doing)
    - [Accomplish a specific task](#accomplish-a-specific-task)
    - [Look up technical information](#look-up-technical-information)
    - [Explore the same topic from different perspectives](#explore-the-same-topic-from-different-perspectives)
    - [Get started as a contributor](#getting-started-with-tunefork)
    - [Understand changes in a project](#understand-changes-in-a-project)
    - [Generate documentation](#generate-documentation)
- [4. Examine the verification summary](#4-examine-the-verification-summary)
- [Next steps](#next-steps)

## Prerequisites

- An AI agent with access to local files, such as Codex, Claude Code, or an equivalent.
- URLs to the project you already know quite well (when you already know the project, you can easily verify accuracy of TuneFork's responses).

## 1. Get TuneFork

Download the TuneFork repository and navigate to its directory.

The repository already contains a `tunefork-config.yml` file configured for TuneFork itself. Modify this config file by removing everything relating to TuneFork, and ading data related to your test project.  

The more data provided, the better results. Still, you can start testing with only `project` properties populated.

```YAML
# yaml-language-server: $schema=./tunefork/tunefork-config.schema.json
version: 1

project:
  name: <PROJECT_NAME>
  description: <PROJECT_DESCRIPTION>
  website: <PROJECT_WEBSITE>

repositories:
  code: []

sources:
  documentation: []
  specifications: []
  decisions: []
  releases: []
  issue_trackers: []

governance:
  policy: null

contribution:
  guidelines: null
  code_of_conduct: null
  development_setup: null

editorial:
  language: en
  glossary: null
  style_guide: null

resources:
  context: {}
  personas: {}
  skills: {}
  standards: {}
  templates: {}

projects: []
```

## 2. Start your AI agent

Open your AI agent in the TuneFork directory.

The supplied `AGENTS.md` provides instructions for activating TuneFork. If your agent uses a different mechanism for project-level instructions, direct it to read `AGENTS.md` or copy the content of `AGENTS.md` file into your agents entry file.

## 3. Explore what TuneFork can do

Try the following prompts. You don't need to select a persona, specify a skill, or know which documentation type you need.

### Understand a project

> What is <PROJECT_NAME>, and what problems does it solve?

Learn about the project's purpose, capabilities, and architecture.

### Understand how something works

> How does <PROJECT_NAME> do <SOMETHING_YOU_KNOW_WELL>?

Explore the project's functionality beyond what is described in existing documentation.

### Learn by doing

> Teach me how to create <SOMETHING_CUSTOM> by taking me through a practical example.

Get a learning-oriented tutorial with guided exercises.

### Accomplish a specific task

> How do I configure <SOMETHING_VERY_SPECIFIC> in <PROJECT_NAME>?

Get instructions for achieving a specific goal.

### Look up technical information

> List all supported configuration properties, their accepted values, and default behaviour.

Generate structured reference documentation.

### Explore the same topic from different perspectives

Try these two prompts separately:

> Explain <PROJECT_FEATURE> to a software developer.

> Explain <PROJECT_FEATURE> to a technical writer with no programming experience.

Observe how the information, terminology, and examples change according to the reader's existing knowledge and needs.

### Get started as a contributor

> I want to contribute to <PROJECT_NAME>. Help me understand the project structure, contribution process, and where I could start.

Explore familiar open-source project and its contribution opportunities.

### Understand changes in a project

> What changed in the last two releases, and how do these changes affect existing <PROJECT_NAME> users?

Explore changes and their implications rather than simply reading release notes.

### Generate documentation

> Write a how-to guide for <SPECIFIC_USER_WORKFLOW_IN_PROJECT_NAME>, suitable for publishing in the project's documentation.

Request a standalone documentation deliverable instead of a conversational answer.

## 4. Examine the verification summary

At the end of each generated response, TuneFork instructs the agent to provide a verification summary.

Use it to establish:

- Which sources were consulted.
- Which project version or revision was investigated.
- Which persona informed the response.
- What validation was performed.
- What information could not be verified.

## Next steps

You can continue using TuneFork with its built-in resources or adapt it to your project's specific requirements.

- [Configure TuneFork](configuration.md)
- [Extend TuneFork](extending.md)
