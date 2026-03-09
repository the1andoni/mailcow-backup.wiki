# Release and Tag Policy

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

## Ziel

- Eindeutige, unveranderliche Release-Tags
- Klare Trennung zwischen Entwicklung und stabilen Releases

## Tag-Konvention

- Stable: `vMAJOR.MINOR.PATCH` (z. B. `v3.1.0`)
- Pre-release: `v3.2.0-rc.1`, `v3.2.0-beta.1`

## Branch-Zuordnung

- `v3.*` auf `V3`
- `v2.*` auf `V2-LEGACY`
- `main` bekommt keine stabilen Release-Tags

## Empfohlene GitHub Tag Rules

- Pattern: `v*`
- Restrict creations
- Restrict updates
- Restrict deletions
- Nur Maintainer/Admins als erlaubte Akteure

Weitere Details siehe:
- `Docs/RELEASE_TAG_POLICY.de.md`
- `Docs/RELEASE_TAG_POLICY.en.md`

---

## English

## Purpose

- Unique, immutable release tags
- Clear separation between development and stable releases

## Tag Convention

- Stable: `vMAJOR.MINOR.PATCH` (for example `v3.1.0`)
- Pre-release: `v3.2.0-rc.1`, `v3.2.0-beta.1`

## Branch Mapping

- `v3.*` on `V3`
- `v2.*` on `V2-LEGACY`
- `main` should not receive stable release tags

## Recommended GitHub Tag Rules

- Pattern: `v*`
- Restrict creations
- Restrict updates
- Restrict deletions
- Allow only maintainers/admins

See full policy:
- `Docs/RELEASE_TAG_POLICY.de.md`
- `Docs/RELEASE_TAG_POLICY.en.md`
