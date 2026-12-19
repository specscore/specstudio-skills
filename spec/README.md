# SpecStudio — Specifications

> [SpecsCore.**Studio**](https://specscore.studio): | [Explore](https://specscore.studio/app/p/github.com/specscore/specstudio-skills/spec?op=explore) | [Edit](https://specscore.studio/app/p/github.com/specscore/specstudio-skills/spec?op=edit) | [Ask question](https://specscore.studio/app/p/github.com/specscore/specstudio-skills/spec?op=ask) | [Request change](https://specscore.studio/app/p/github.com/specscore/specstudio-skills/spec?op=request-change) |

This directory contains the SpecsCore-formatted specifications that drive SpecStudio's own development. SpecStudio dogfoods its own format and skills: every feature here was authored with `specstudio:ideate` and `specstudio:specify`, every artifact lints clean against `specscore`.

## Contents

| Directory | Purpose |
|---|---|
| [`features/`](features/README.md) | Feature specifications — one per skill or sub-system, with requirements and Given/When/Then acceptance criteria |
| [`ideas/`](ideas/README.md) | Pre-spec one-pagers exploring problem-direction-MVP before promotion to a Feature |
| [`research/`](research/README.md) | Long-form analysis and comparative reasoning that informs design decisions |

## Conventions

All artifacts under `spec/` follow [SpecsCore](https://specscore.org/) conventions and lint clean against `specscore spec lint`. Where the layout prescribed by `specstudio:specify` conflicts with `specscore` lint rules, **SpecsCore wins**.

## Open Questions
None at this time.

---
*This document follows the https://specscore.org/feature-specification*
