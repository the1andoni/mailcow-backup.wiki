# Migration V2 to V3

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

## Wichtiger Hinweis

In der ursprünglichen V2-Branch gab es keine `update.sh`.
Für alte V2-Installationen ist deshalb ein einmaliger Bootstrap erforderlich.

## Option A: Bootstrap und Branch-Wechsel

```bash
cd /root/mailcow-backup
curl -fsSL https://raw.githubusercontent.com/the1andoni/mailcow-backup/V2-LEGACY/update.sh -o update.sh
chmod +x update.sh
sudo ./update.sh --v3
```

## Option B: Frischer Clone (sauberster Weg)

```bash
git clone -b V3 https://github.com/the1andoni/mailcow-backup.git mailcow-backup-v3
cd mailcow-backup-v3
```

Danach Konfiguration aus alter Installation übernehmen und `setup.sh` ausführen.

## Nach der Migration

- Backup testen: `sudo ./Backup/mailcow-backup.sh`
- Upload-Test durchführen
- systemd Timer und Services prüfen

---

## English

## Important Note

The original V2 branch did not include an `update.sh`.
For old V2 installations, a one-time bootstrap is required.

## Option A: Bootstrap and Branch Switch

```bash
cd /root/mailcow-backup
curl -fsSL https://raw.githubusercontent.com/the1andoni/mailcow-backup/V2-LEGACY/update.sh -o update.sh
chmod +x update.sh
sudo ./update.sh --v3
```

## Option B: Fresh Clone (cleanest path)

```bash
git clone -b V3 https://github.com/the1andoni/mailcow-backup.git mailcow-backup-v3
cd mailcow-backup-v3
```

Then migrate configuration from the old installation and run `setup.sh`.

## After Migration

- Test backup: `sudo ./Backup/mailcow-backup.sh`
- Test upload flow
- Verify systemd timers and services
