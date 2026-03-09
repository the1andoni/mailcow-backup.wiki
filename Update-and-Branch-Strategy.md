# Update and Branch Strategy

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

## Branch-Ubersicht

- `main`: Entwicklung, kann instabil sein
- `V3`: stabiler v3.x Track (empfohlen für Produktion)
- `V2-LEGACY`: Legacy-Support für v2.x

## Update-Befehle

```bash
sudo ./update.sh
sudo ./update.sh --v3
sudo ./update.sh --main
sudo ./update.sh --v2
```

## Upgrade-/Downgrade-Regeln

- Erlaubter Pfad: `V2-LEGACY -> V3 -> main`
- Downgrades sind blockiert (z. B. `V3 -> V2-LEGACY`)

## Empfehlung

- Produktion immer auf `V3`
- `main` nur für Entwicklung/Tests
- Releases als Tags setzen (z. B. `v3.1.0`)

---

## English

## Branch Overview

- `main`: development, may be unstable
- `V3`: stable v3.x track (recommended for production)
- `V2-LEGACY`: legacy support for v2.x

## Update Commands

```bash
sudo ./update.sh
sudo ./update.sh --v3
sudo ./update.sh --main
sudo ./update.sh --v2
```

## Upgrade/Downgrade Rules

- Allowed path: `V2-LEGACY -> V3 -> main`
- Downgrades are blocked (for example `V3 -> V2-LEGACY`)

## Recommendation

- Keep production on `V3`
- Use `main` only for development/testing
- Use tags for releases (for example `v3.1.0`)
