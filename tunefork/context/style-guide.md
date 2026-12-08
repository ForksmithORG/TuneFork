---
id: style-guide
---

# Editorial context

## Configuration

Read `editorial.language`, `editorial.style_guide` and `editorial.glossary` when present.

Use the configured language as the default output language. An explicit translation or localization request may supersede the default. If no language is configured, use the requested language or infer it from the request.

Style guide and glossary fields accept one location, a list of locations or null. Resolve relative locations against the declaring configuration. When missing, discover applicable editorial conventions from official documentation, contribution guidance, repository configuration and relevant templates.

## Discover editorial conventions

Establish only the conventions needed for the output:

- Voice, tone, vocabulary, localization and naming.
- Document formatting, markup, headings, links, media and accessibility.
- Code-example formatting, inline identifiers, command conventions and applicable coding standards.
- Existing documentation organization, publication format and relevant build or lint requirements.

Discover coding standards from relevant project sources; do not assume that documentation style rules also govern implementation code.

## Apply conventions

Use the selected persona to adapt terminology, depth and assumed knowledge. Use the selected skill and standards to determine document purpose, structure, accuracy and evidence requirements. Editorial conventions complement these resources and do not authorize unsupported claims or removal of necessary provenance.

Distinguish explicit conventions from patterns observed in existing content. If applicable guides conflict, determine their scope, version and authority; report unresolved material conflicts.

If no project-specific convention is established, use clear, accessible formatting suitable for the requested documentation type and destination. Do not invent a project policy or require changes to this context file.
