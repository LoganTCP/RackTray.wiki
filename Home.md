# RackTray Wiki

Welcome to the **RackTray** documentation! RackTray is a native macOS Tahoe-style menu bar HUD and desktop glass widget for monitoring your Proxmox VE host, Automatic Ripping Machine (ARM) / HandBrake media pipeline, and safe one-way folder backups.

## Guides

| Guide | What You'll Configure |
| --- | --- |
| **[Getting Started](Getting-Started)** | Installing via `.dmg`, First-Time Setup Wizard, Dedicated Settings Window & Search, Quick Shortcuts Bar, Gatekeeper first-launch, right-click menu, Demo Mode, resizable popover, inline module toggles, and Start at Login |
| **[Themes & Desktop Widget](Themes-and-Desktop-Widget)** | 6 built-in themes, Custom color pickers & `config.json` per-module hex overrides, Light/Dark/System appearance, 9 menu bar icons, and the Desktop Glass Widget |
| **[Proxmox VE Setup](Proxmox-VE-Setup)** | Multi-node cluster switcher, API Tokens (`PVEAuditor`), opt-in LXC & Node power actions (`VM.PowerMgmt` / `Sys.PowerMgmt`), Web GUI shortcut, self-signed TLS, watched LXCs, and ZFS resilver status |
| **[Disc Ripper (ARM) Setup](Disc-Ripper-ARM-Setup)** | Polling ARM's JSON API or log file on a Raspberry Pi or homelab server, Test ARM button, and Web GUI shortcut |
| **[Separate HandBrake Server](Separate-HandBrake-Server)** | Connecting a separate HandBrake server (e.g., `jlesage/handbrake` Docker on Proxmox) via SSH/Docker, HTTP, or Log File, plus optional Web GUI shortcut |
| **[One-Way Folder Backup](One-Way-Folder-Backup)** | Safe one-way `rsync -avh --progress` backups (strictly without `--delete`) to SSH or SMB targets, automatic schedules with missed-backup catch-up, explicit one-time server cleanup (`•••`), total + per-file progress, and Finder / SMB mount shortcuts |
| **[Notifications & Security](Notifications-and-Security)** | Dedicated Notifications settings (including missed-backup catch-up alerts), built-in **Updates** (SHA-256 verified DMG auto-updater), permanent external `config.json`, macOS Keychain secret storage, scoped TLS trust, and Notification Center behavior |
| **[Roadmap](Roadmap)** | Completed milestones & planned releases |

## Quick Architecture Overview

RackTray runs quietly in your macOS menu bar (`LSUIElement = true`)—plus an optional Tahoe Desktop Glass Widget—and polls only the modules you keep enabled:

- **Proxmox VE** ← HTTPS REST API (`/api2/json/nodes/...`) with `PVEAPIToken`
- **ARM Ripper** ← HTTP JSON (`/json?mode=joblist`) or local/mounted log file
- **HandBrake Server *(optional standalone card)*** ← SSH `docker logs` / remote log tail, HTTP endpoint, or mounted log file
- **One-Way Folder Backup** ← Local `/usr/bin/rsync -avh --progress` to SSH or `/Volumes/...` SMB mount (never passes `--delete`)
