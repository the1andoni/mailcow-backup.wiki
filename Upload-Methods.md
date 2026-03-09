# Upload Methods

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

## WebDAV

- Geeignet für Nextcloud, ownCloud, HiDrive u. a.
- Benötigt: `curl`, `gpg`

## FTP/SFTP

- FTP optional mit TLS/Fingerprint-Pinning
- SFTP über SSH
- Benötigt: `curl`, `gpg`

## NAS

- Für gemountete SMB/CIFS- oder NFS-Ziele
- Benötigt: `mountpoint`, `gpg`
- Vorher sicherstellen, dass das Ziel wirklich gemountet ist

## S3

- AWS S3 und S3-kompatible Anbieter
- Benötigt: `awscli`, `gpg`
- Empfohlen: Lifecycle-Regeln für Retention im Bucket

## Manuelle Aufrufe

```bash
sudo ./Upload/WebDAV-Upload.sh
sudo ./Upload/FTP-Upload.sh
sudo ./Upload/NAS-Upload.sh
sudo ./Upload/S3-Upload.sh
```

---

## English

## WebDAV

- Suitable for Nextcloud, ownCloud, HiDrive, and others
- Requires: `curl`, `gpg`

## FTP/SFTP

- FTP optionally with TLS/fingerprint pinning
- SFTP over SSH
- Requires: `curl`, `gpg`

## NAS

- For mounted SMB/CIFS or NFS targets
- Requires: `mountpoint`, `gpg`
- Ensure the target is actually mounted before upload

## S3

- AWS S3 and S3-compatible providers
- Requires: `awscli`, `gpg`
- Recommended: bucket lifecycle rules for retention

## Manual commands

```bash
sudo ./Upload/WebDAV-Upload.sh
sudo ./Upload/FTP-Upload.sh
sudo ./Upload/NAS-Upload.sh
sudo ./Upload/S3-Upload.sh
```
