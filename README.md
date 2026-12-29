# VAZ Spec-Driven Development

A portable agent skill for translating approved strategy into requirements, technical design, incremental tasks, traceable validation, and an implementation-agent handoff. Includes an independent challenger, technical validator, and final QA reviewer.

## Usage

Download a ZIP from [Releases](https://github.com/vazsrvbr/vaz-spec-driven-development/releases), extract it, and import the skill folder or copy `SKILL.md` into a custom skill using the host's supported method. Installation and invocation vary by host; ZIP import and native multi-agent delegation are not guaranteed. The skill is explicitly invoked and planning-only. It uses separate review passes as a fallback when delegation is unavailable.

Example request: “Use VAZ Spec-Driven Development to turn this approved feature into a complete Markdown specification package, including test criteria and a handoff to my coding agent. Do not implement anything.”

Instructions are written in US English; responses match the conversation language/register, and artifacts respect repository language conventions or user instructions. No private source access or external mutation is authorized by this skill itself.

## Files

- `SKILL.md` — source of truth for the skill.
- `templates/` — optional starting points for the specification, design, tasks, validation, handoff, agent instructions, and ADRs. Use only relevant templates, preserve existing repo conventions, and remove irrelevant placeholders.
- `CHANGELOG.md` — release history.
- `LICENSE` — MIT.

Releases are packaged from Git tags matching `v*`. Review the skill and package before import. Commit methodology changes here before synchronizing consuming apps.
