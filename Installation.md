# Installation

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

## Voraussetzungen

- Linux (Debian/Ubuntu empfohlen)
- `gpg`, `tar`, `systemd`
- Je nach Upload-Methode: `curl`, `awscli`, `mountpoint`

## Installation per Git

```bash
git clone -b V3 https://github.com/the1andoni/mailcow-backup.git
cd mailcow-backup
sudo ./setup.sh
```

## Optional: Abhangigkeiten vorab installieren

```bash
sudo ./Dependencies/install_dependencies.sh
```

## Nach der Installation

- Backup testen: `sudo ./Backup/mailcow-backup.sh`
- Timer pruefen: `systemctl status mailcow-backup.timer`
- Upload-Skripte nur nach erfolgreichem Backup nutzen

---

## English

## Requirements

- Linux (Debian/Ubuntu recommended)
- `gpg`, `tar`, `systemd`
- Depending on upload method: `curl`, `awscli`, `mountpoint`

## Install via Git

```bash
git clone -b V3 https://github.com/the1andoni/mailcow-backup.git
cd mailcow-backup
sudo ./setup.sh
```

## Optional: Install dependencies in advance

```bash
sudo ./Dependencies/install_dependencies.sh
```

## After installation

- Test backup: `sudo ./Backup/mailcow-backup.sh`
- Check timer: `systemctl status mailcow-backup.timer`
- Use upload scripts only after successful backup
