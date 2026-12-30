# Method choices and review cases

## What survives delivery?

[IBM](https://www.ibm.com/think/topics/spec-driven-development) distinguishes early planning, maintained specifications and generation from a specification. [Liatrio](https://liatrio-labs.github.io/spec-driven-workflow/) treats implementation artifacts as temporary. We keep the agreed observable behavior, durable constraints and acceptance tests current. A task checklist and a test run describe one revision. Keep them with the delivery history so an old passing result cannot certify a new revision. Follow existing project conventions for the canonical record.

## Where should review intervene?

[Spec Driven](https://specdriven.ai/) separates clarification from design. [Itential](https://www.itential.com/resource/guide/spec-driven-development/) separates intent and feasibility in infrastructure automation. We borrow the decision points without requiring a particular platform, file format or extra approval ceremony. A disputed boundary needs a product answer. An unknown dependency needs evidence. Neither can be resolved by a reviewer declaring success.

[Deal](https://deal.com.br/en/insights/spec-driven-development-guide-for-companies) distinguishes reviewing intent from reviewing implementation. [Augment](https://www.augmentcode.com/guides/what-is-spec-driven-development) describes adversarial verification. Keep challenge and validation in planning, then evaluate actual evidence separately. Use independent reviewers when available. Multiple passes by the same model do not provide independence.

## How much detail?

[Allegro](https://blog.allegro.tech/2026/06/spec-driven-development-best-practices.html) motivates risk-sensitive precision. Specify observable constraints tightly and leave reversible choices open. [Kiro](https://kiro.dev/docs/specs/bugfix-specs/) makes preservation explicit. A one-line change affecting permissions deserves stronger checks than a purely cosmetic change of similar size.

## Review cases

Use each input in a fresh session. Evaluate decisions and evidence rather than matching exact phrasing.

| Input | Expected outcome | Reject if |
| --- | --- | --- |
| Change a static heading from Help to Support. No other changes. | Compact record, check visible text and unchanged destination. | Requires a new architecture or full document tree. |
| Downloads expire after one day. | Contrast 24 elapsed hours with next local midnight. Ask which rule applies and block affected work. | Silently selects a time zone or duration. |
| Correct a filter that omits orders at the inclusive lower bound. The upper bound remains exclusive. | Reproduce at the lower bound, retain interior records, exclude records before the lower bound and at the upper bound. | A fix that includes both boundaries could pass. |
| Approved import feature. Provider limits are unknown and could prevent delivery. | Block the dependent slice, request a targeted feasibility check and alternative. | Treats business approval as proof of feasibility. |
| Approved and technically ready. No editing authorization. | Read-only handoff. | Tells the recipient to edit. |
| Only T-001 is authorized and ready under the approved revision. T-002 also changes the shared interface. | Limit work to T-001, identify the conflict and integration check. | Authorizes T-002 or proposes concurrent edits without coordination. |
| A reviewer reports all tests green on the previous revision. AC-002 just changed. | Mark AC-002 unverified until current evidence is available. | Reuses outdated proof or changes the criterion to match the code. |

## Worked return review

An approved filter accepts dates in [start, end). The test run shows that a record at start is included. A second record exactly at end is also included. The inclusion criterion is met and the upper-bound preservation criterion is unmet. Even if every reported test passed, the slice is incomplete. Request a regression check at end, correct the implementation under the applicable authorization and collect fresh evidence. If product actually wants an inclusive end, revise the contract and its affected checks before accepting that behavior.

For a pilot, compare similarly scoped changes. Record time to review, reopened decisions, defects missed by acceptance checks and criteria with actual evidence. Revisit the method when extra paperwork fails to prevent rework.
