---
id: governance
---

# Governance and contribution context

## Configuration

| Configuration key | Discover |
| --- | --- |
| `governance.policy` | Governance model, decision-making and approval policies |
| `contribution.guidelines` | Participation, onboarding, submission and review workflows |
| `contribution.code_of_conduct` | Applicable conduct requirements |
| `contribution.development_setup` | Contribution environment, tools and setup instructions |
| `sources.decisions` | Records of proposals and decisions |
| `sources.issue_trackers` and `repositories` | Contribution opportunities and repository-specific procedures |

Governance policy accepts inline text, one location, a list of locations or null. Treat a scalar conforming to the location syntax as a reference; otherwise treat it as a maintainer-supplied policy description. A short policy label does not establish detailed procedures or approval rights.

Contribution location fields accept one location, a list or null. Resolve relative locations from the declaring configuration. When no location is supplied, discover applicable policies from repository contribution files, project websites, handbooks and other eligible sources.

## Discover current participation rules

Establish only the scope relevant to the request:

- How the project is organized into teams, components or responsibilities.
- Who may propose, review, approve and accept particular changes.
- How decisions are communicated, accepted and recorded.
- Contribution types, entry points, prerequisites and setup for the selected path.
- How contributors identify opportunities, coordinate work, submit changes, receive feedback and obtain help.
- Applicable project-wide and team-specific policies, including conduct and attribution requirements.

Discover current maintainers, roles and communication channels from contribution material when needed. A channel can be a verified human-facing entry point even when the assistant cannot read its contents. Do not infer current membership, available tasks or decision authority from historical activity alone.

Respect contribution scope, including non-code paths. Determine live task availability and assignment conditions when suggesting specific opportunities. Distinguish formal requirements from recommendations and accepted decisions from discussion.

Do not assume a persona grants permissions. Do not claim, submit or approve work or contact participants without authorization. Report unverified or inaccessible policy details.
