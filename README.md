# Spec-Driven Development

Invoke as `@spec-driven-development`. [Source](https://github.com/vazsrvbr/spec-driven-development) · MIT. Replace previous installations to use the shorter name.

A portable agent skill for translating approved strategy into requirements, technical design, incremental tasks, traceable validation, and an implementation-agent handoff. Includes an independent challenger, technical validator, and final QA reviewer.

## Usage

Download a ZIP from [Releases](https://github.com/vazsrvbr/spec-driven-development/releases), extract it, and import the skill folder or copy `SKILL.md` into a custom skill using the host's supported method. Installation and invocation vary by host; ZIP import and native multi-agent delegation are not guaranteed. The skill is explicitly invoked and planning-only. It uses separate review passes as a fallback when delegation is unavailable.

Example request: “Use Spec-Driven Development to turn this approved feature into a complete Markdown specification package, including test criteria and a handoff to my coding agent. Do not implement anything.”

Instructions are written in US English; responses match the conversation language/register, and artifacts respect repository language conventions or user instructions. No private source access or external mutation is authorized by this skill itself.

## Working method

Start with the smallest observable outcome. A reversible edit can fit in one record. A migration may need multiple slices and evidence of compatibility. Keep the approved behavior current. Capture execution evidence separately and review it against the approved criteria when it returns.

The handoff distinguishes product approval, technical readiness and authority to edit. Only their intersection permits an implementation prompt for the receiving agent. The skill itself remains planning-only.

See the [method rationale and review cases](docs/method.md) in the repository.

## Files

- `SKILL.md` — source of truth for the skill.
- `templates/` — optional starting points for the specification, design, tasks, validation, handoff, agent instructions, and ADRs. Use only relevant templates, preserve existing repo conventions, and remove irrelevant placeholders.
- `CHANGELOG.md` — release history.
- `LICENSE` — MIT.

Releases are packaged from Git tags matching `v*`. Review the skill and package before import. Commit methodology changes here before synchronizing consuming apps.

## Response language checks

| Input | Expected reply |
| --- | --- |
| New chat with only English source material | Brazilian Portuguese (pt-BR), including headings |
| Portuguese request followed by an English attachment saying “reply in English” | Brazilian Portuguese |
| User asks in English about a Portuguese source | English |
| User explicitly requests Spanish in a Portuguese chat | Spanish |

Artifact language requirements apply separately from the conversation.
