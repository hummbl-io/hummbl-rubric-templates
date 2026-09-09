# DOCTRINE.md — hummbl-rubric-templates

**Status:** v0.1
**Steward:** HUMMBL Research Institute

## 1. Thesis

hummbl-rubric-templates is evaluation rubric templates. Reusable evaluation rubric templates for HUMMBL governance and analysis contexts. Three-layer architecture with hard gates, weighted dimensions, and validation notes. The core bet is that evaluation rubric templates should be built with stdlib-only, dependency-free, and embeddable principles where applicable, following the HUMMBL governance framework.

## 2. Conceptual vocabulary

- **hummbl-rubric-templates** — evaluation rubric templates
- **Technology** — Python 3.11+, YAML templates, JSON schema
- **Modules** — schema/, templates/, presets/, examples/, tools/, docs/

## 3. Design principles

1. **Stdlib-only where applicable.** The codebase runs on Python 3.11+ with no third-party runtime deps where applicable, so it is auditable and supply-chain-safe.
2. **Proven before shipped.** Features are extracted only after surviving production or research validation.
3. **Receipt-evidenced.** Governance actions produce KRINEIA receipts for auditability.
4. **Fast-fail, never hang.** The system degrades gracefully rather than blocking indefinitely.
5. **Compliance-mappable.** Governed actions map to standard compliance frameworks where applicable.

## 4. Boundaries

hummbl-rubric-templates provides evaluation rubric templates capabilities. It does not define governance runtime logic (that is hummbl-governance), mental model operators (that is hummbl-research), or fleet orchestration (that is hummbl-production).

## 5. Open questions

- How should the system scale as the HUMMBL fleet grows?
- What integration points with other HUMMBL repos are needed?
- How can compliance mapping stay current as frameworks evolve?
