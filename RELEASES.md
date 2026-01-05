# FWDP Release & Versioning Policy

This document defines how software is released across FWDP repositories.

The goal is to keep releases predictable, boring, and reversible.

---

## 📦 Versioning Standard

FWDP uses **Semantic Versioning**:

MAJOR.MINOR.PATCH

### Examples
- 1.0.0 – Initial stable release
- 1.1.0 – New backward-compatible feature
- 1.1.1 – Bug fix

---

## 🔐 Release Authority by Repository Tier

| Tier | Who Can Release |
|----|-----------------|
| Tier 0 | Optional / Learning |
| Tier 1 | Repo Maintainers |
| Tier 2 | Repo Maintainers + Platform Maintainers |
| Tier 3 | Owners only |

Students and contributors do not create releases.

---

## 🔁 Standard Release Flow

Pull Requests → `main` → Tag → GitHub Release

Each release must include:
- Version tag
- Short release notes
- Link to merged Pull Requests

---

## 📝 Release Notes Guidelines

Release notes should include:
- Summary of changes
- Breaking changes (if any)
- Migration notes (if needed)

Avoid:
- Emojis
- Jokes
- Internal discussions

---

## 🔄 Rollback Policy

If a release introduces issues:
1. Revert or patch immediately
2. Release a PATCH version
3. No blame culture

Speed and clarity matter more than perfection.

---

## ⚙ Automation

Release automation is optional.
Manual releases are acceptable and encouraged early.
