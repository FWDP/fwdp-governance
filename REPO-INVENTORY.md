# FWDP Repository Inventory & Classification

This document defines all repositories under the FWDP GitHub organization,
their purpose, security tier, and responsible teams.

This document is authoritative and used to enforce:
- Access control
- Branch protection
- CI/CD requirements
- Security posture

---

## Repository Tiers

### Tier 0 — Sandbox / Learning
- Learning-focused repositories
- No production guarantees
- Relaxed rules
- Students may have write access

### Tier 1 — Community Projects
- Actively maintained community applications
- Pull requests required
- CI required
- Branch protection enabled

### Tier 2 — Official FWDP Assets
- Official websites, tools, or services
- Strict branch protection
- CODEOWNERS required
- Team-based permissions only

### Tier 3 — Critical Infrastructure (Future)
- Authentication, data, or infra
- Restricted access
- Security reviews required

---

## Repository Inventory

| Repository | Purpose | Tier | Maintainer Team |
|----------|--------|------|-----------------|
| .github | Org-wide templates & policies | Tier 2 | platform-maintainers |

---

## Rules

- Tier determines minimum security and quality requirements
- Only GitHub Teams may be granted repository permissions
- Students may only have write access to Tier 0 repositories
- Tier upgrades must be approved by Platform Maintainers

---

## Change Management

- Changes to this document require Pull Requests
- Repo tier changes require justification
- Final approval rests with Owners
