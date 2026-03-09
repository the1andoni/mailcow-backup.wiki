# Troubleshooting

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

## `update.sh` fehlt in V2

- Ursache: ursprüngliche V2 hatte keine `update.sh`
- Lösung: Bootstrap aus `V2-LEGACY` holen und dann `--v3` nutzen

## systemd Service startet nicht

- Status prüfen: `systemctl status mailcow-backup.service`
- Nach Updates ggf. Reparatur durch `update.sh` ausführen
- Danach `sudo systemctl daemon-reload`

## Upload startet, obwohl kein Backup da ist

- Backup erst manuell testen: `sudo ./Backup/mailcow-backup.sh`
- Status-Flag-Workflow prüfen

## S3 Upload Fehler

- `awscli` installiert?
- Credentials und Bucket-Name korrekt?
- Endpoint bei S3-kompatiblen Anbietern gesetzt?

## NAS Upload Fehler

- Ziel gemountet? `mountpoint <zielpfad>`
- Berechtigungen auf Zielverzeichnis vorhanden?

---

## English

## `update.sh` missing on V2

- Cause: original V2 had no `update.sh`
- Fix: bootstrap from `V2-LEGACY`, then use `--v3`

## systemd service does not start

- Check status: `systemctl status mailcow-backup.service`
- Run update/repair flow via `update.sh`
- Then run `sudo systemctl daemon-reload`

## Upload starts without valid backup

- Test backup first: `sudo ./Backup/mailcow-backup.sh`
- Verify status-flag workflow

## S3 upload errors

- Is `awscli` installed?
- Are credentials and bucket correct?
- Is endpoint configured for S3-compatible providers?

## NAS upload errors

- Is target mounted? `mountpoint <target-path>`
- Do you have correct directory permissions?
