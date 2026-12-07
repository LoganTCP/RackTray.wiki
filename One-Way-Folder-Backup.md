# One-Way Folder Backup (`rsync`)

RackTray includes a one-click **Folder Backup** module that backs up any local folder on your Mac to a remote **SSH** server or **Mounted SMB** share using `rsync -avh --progress`.

> **Strict One-Way Safety Guarantee:** RackTray **never** passes `--delete`, `--del`, or `--remove-source-files`. Existing files on your remote destination are always preserved—even if you later delete local copies on your Mac to free up space.

## Setting Up Folder Backup

Open RackTray → **Settings** → **Folder Backup (rsync)**:

### 1. Local Source Folder
- Click **Choose…** to pick any local folder (e.g., `~/Documents/Projects`, `~/Music`, or `~/Movies/Exports`), or type a path manually.
- RackTray preserves trailing-slash semantics (`<source>/`) so the *contents* of your source folder sync cleanly into the destination folder.

### 2. Choose Target Type

#### Option A: SSH Target
Ideal for syncing directly to a Proxmox host, TrueNAS, Unraid, or Linux NAS over SSH:
- **SSH Host:** **User** (`root` pre-filled) `@` **IP / Hostname** (`192.168.1.x` or `nas.local`)
- **Remote Folder Path:** Pre-filled as `/mnt/backups/` (update to your destination directory — paths containing spaces like `/mnt/backups/MacBook Air/` are automatically quoted safely for macOS `openrsync`)
- **Mount & Open Companion SMB Share in Finder *(optional, unchecked by default)*:** Check this option and provide an `smb://...` URL (spaces are percent-encoded automatically) to add a one-click SMB Finder shortcut directly on the Folder Backup HUD card.
- **Advanced Options *(optional)*:**
  - **SSH Port:** `22` *(or custom port)*
  - **SSH Key *(optional)*:** Path to your private key (e.g., `~/.ssh/id_ed25519`). Make sure passwordless SSH key login works from your Mac (`ssh-copy-id`) since transfers run non-interactively (`-o BatchMode=yes`).

#### Option B: Mounted SMB Target
Ideal for macOS Finder-mounted SMB/AFP/NFS volumes:
- Mount your share in Finder (`⌘K` → `smb://192.168.1.x/Backups`).
- **Mounted SMB Destination Folder:** Click **Choose…** and pick the folder under `/Volumes/...` (e.g., `/Volumes/Backups/Folder/`).
- Before starting, RackTray verifies that the `/Volumes/<Share>` mount exists so it will never accidentally write into an empty local `/Volumes` directory if the share isn't mounted.

### 3. Automatic Backup Schedule *(Optional)*
Under **Settings → Folder Backup**, enable **Automatic Schedule** to run your one-way `rsync` backup quietly in the background on an **Hourly**, **Daily** (at a chosen time), or **Weekly** (on a chosen weekday & time) schedule. The HUD card displays a live schedule pill with the next run summary.

### 4. Quick Finder & SMB Shortcuts
- Click the top-right **Folder** icon (or the source path row) on the **Folder Backup** card to open your local source folder in Finder.
- Click the top-right **Drive / SMB** icon (or the SMB destination path row) to open your mounted SMB target in Finder—or, in SSH mode with the companion SMB checkbox enabled, mount and open your configured `smb://...` share.

### 5. Verify the Command Preview
Check **Advanced Options** in the Folder Backup settings card to inspect **COMMAND PREVIEW (STRICT ONE-WAY)**—it shows the exact `rsync -avh --progress ...` command RackTray will execute.

Click **Save Settings**.

## Running & Monitoring Backups

1. On the HUD Dashboard, click **Back Up** to begin transferring.
2. While running, RackTray streams live `openrsync` progress right inside the popover:
   - Current file name being copied
   - Per-file progress bar & bytes transferred
   - Instantaneous transfer speed (e.g., `48.20MB/s`) and ETA
   - Running count of files transferred
   - Click **Log** to toggle a collapsible live output drawer of recent `rsync` lines
3. Click **Stop** anytime to safely cancel (`SIGTERM`) an in-progress transfer.
4. When finished, RackTray shows the transfer summary + timestamp and (if enabled) fires a native macOS completion notification.

---
← [Separate HandBrake Server](Separate-HandBrake-Server) · Next: [Notifications & Security](Notifications-and-Security) →
