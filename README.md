# VYTAL PLLC

Proposed licensed clinical entity documentation and counsel-controlled professional-governance specifications.

**Umbrella:** [VYTAL Enterprise](https://github.com/ChaunDon5000/VYTALEnterprise)
**Stage:** Counsel review required
**Brand platform:** Change Your State.

## Immediate priority

Define clinical independence and service-line approval gates without representing entity formation, ownership or licensure as complete.

## Start here

| Need | File |
| --- | --- |
| Repository scope | [docs/SCOPE.md](docs/SCOPE.md) |
| Implementation roadmap | [docs/ROADMAP.md](docs/ROADMAP.md) |
| Cross-repository contract | [docs/INTEGRATION_CONTRACT.md](docs/INTEGRATION_CONTRACT.md) |
| Decisions and conflicts | [docs/DECISIONS.md](docs/DECISIONS.md) |
| Media status | [assets/README.md](assets/README.md) |
| Clinical-control boundary | [docs/CLINICAL_CONTROL_BOUNDARY.md](docs/CLINICAL_CONTROL_BOUNDARY.md) |

## Full-stack structure

```text
apps/       Deployable applications or surfaces
packages/   Reusable domain packages
schemas/    Public-safe contracts and validation schemas
docs/       Scope, decisions, roadmaps and implementation notes
assets/     Approved or explicitly provisional media only
scripts/    Repository verification and automation
tests/      Contract, integration and quality tests
```

## Related repositories

- [VYTALEnterprise](https://github.com/ChaunDon5000/VYTALEnterprise)
- [VYTALMSO](https://github.com/ChaunDon5000/VYTALMSO)
- [VYTALHouse](https://github.com/ChaunDon5000/VYTALHouse)
- [FCGHoldings](https://github.com/ChaunDon5000/FCGHoldings)

## Public-repository guardrails

- Official spelling is **VYTAL**.
- Never commit secrets, credentials, PHI, PII, PFS/POF, bank statements,
  restricted contracts, clinical records or confidential formulas.
- Separate facts, assumptions, proposals and recommendations.
- Use Concept, R&D, Pre-development, Draft, Review, Approved, Issued,
  Superseded or Archive as explicit stage labels.
- Do not publish medical, product, regulatory, legal, financing or opening
  claims without the designated approval and source.
