# mailcow Backup Script Wiki

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

Willkommen im Wiki von **mailcow Backup Script**.

Dieses Wiki ist die zentrale Anlaufstelle fur Praxisanleitungen, Migration, Troubleshooting und Release-Prozesse.

### Schnellstart

- Installation: siehe `README.md`
- Release Notes: siehe `RELEASE_NOTES_V3.md`
- Release Posts: siehe `Docs/releases/`
- Release Tag Policy: siehe `Docs/RELEASE_TAG_POLICY.de.md` und `Docs/RELEASE_TAG_POLICY.en.md`

### Branches und Stabilitat

- `main`: Entwicklung, kann instabil sein
- `V3`: stabiler v3.x Release-Track (empfohlen fur Produktion)
- `V2-LEGACY`: Legacy-Support fur v2.x

### V2 -> V3 Migration (Kurz)

Wichtiger Hinweis: In der ursprunglichen V2-Branch gab es keine `update.sh`.

Bootstrap fur alte V2-Installationen:

```bash
cd /root/mailcow-backup
curl -fsSL https://raw.githubusercontent.com/the1andoni/mailcow-backup/V2-LEGACY/update.sh -o update.sh
chmod +x update.sh
sudo ./update.sh --v3
```

### Geplante Wiki-Seiten

- Installation
- Update and Branch Strategy
- Migration V2 to V3
- Upload Methods
- Troubleshooting
- Release and Tag Policy

---

## English

Welcome to the **mailcow Backup Script** wiki.

This wiki is the central place for practical guides, migration, troubleshooting, and release processes.

### Quick Start

- Installation: see `README.md`
- Release Notes: see `RELEASE_NOTES_V3.md`
- Release Posts: see `Docs/releases/`
- Release Tag Policy: see `Docs/RELEASE_TAG_POLICY.de.md` and `Docs/RELEASE_TAG_POLICY.en.md`

### Branches and Stability

- `main`: development, may be unstable
- `V3`: stable v3.x release track (recommended for production)
- `V2-LEGACY`: legacy support for v2.x

### V2 -> V3 Migration (Short)

Important note: the original V2 branch did not include an `update.sh`.

Bootstrap for old V2 installations:

```bash
cd /root/mailcow-backup
curl -fsSL https://raw.githubusercontent.com/the1andoni/mailcow-backup/V2-LEGACY/update.sh -o update.sh
chmod +x update.sh
sudo ./update.sh --v3
```

### Planned Wiki Pages

- Installation
- Update and Branch Strategy
- Migration V2 to V3
- Upload Methods
- Troubleshooting
- Release and Tag Policy
