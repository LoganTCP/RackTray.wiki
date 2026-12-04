# RackTray Wiki

Welcome to the **RackTray** documentation! RackTray is a native macOS menu bar HUD for monitoring your Proxmox VE host, Automatic Ripping Machine (ARM) / HandBrake media pipeline, and safe one-way folder backups.

## Guides

| Guide | What You'll Configure |
| --- | --- |
| **[Getting Started](Getting-Started)** | Installing via `.dmg`, Gatekeeper first-launch, right-click menu, Demo Mode, resizable popover, module toggles, and Start at Login |
| **[Proxmox VE Setup](Proxmox-VE-Setup)** | Host URL, node auto-discovery, API Tokens (`PVEAuditor`), self-signed TLS, watched LXCs, and ZFS resilver status |
| **[Disc Ripper (ARM) Setup](Disc-Ripper-ARM-Setup)** | Polling ARM's JSON API or log file on a Raspberry Pi or homelab server |
| **[Separate HandBrake Server](Separate-HandBrake-Server)** | Connecting a separate HandBrake server (e.g., `jlesage/handbrake` Docker on Proxmox) via SSH/Docker, HTTP, or Log File |
| **[One-Way Folder Backup](One-Way-Folder-Backup)** | Setting up safe one-way `rsync -avh --progress` backups (strictly without `--delete`) to SSH or SMB targets |
| **[Notifications & Security](Notifications-and-Security)** | Permanent external `config.json`, macOS Keychain secret storage, scoped TLS trust, and Notification Center behavior |
| **[Roadmap](Roadmap)** | Completed milestones & future ideas |

## Quick Architecture Overview

RackTray runs quietly in your macOS menu bar (`LSUIElement = true`) and polls only the modules you keep enabled:

- **Proxmox VE** ← HTTPS REST API (`/api2/json/nodes/...`) with `PVEAPIToken`
- **ARM Ripper** ← HTTP JSON (`/json?mode=joblist`) or local/mounted log file
- **HandBrake Server *(optional standalone card)*** ← SSH `docker logs` / remote log tail, HTTP endpoint, or mounted log file
- **One-Way Folder Backup** ← Local `/usr/bin/rsync -avh --progress` to SSH or `/Volumes/...` SMB mount (never passes `--delete`)
