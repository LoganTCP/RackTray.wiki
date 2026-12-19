# RackTray Roadmap

## Completed in `v1.5.0` — Cleanup, Catch-Up & Auto-Updates
- [x] **Folder Backup — Explicit One-Time Server Cleanup:** Added a `•••` dropdown menu next to **Back Up** on the main tray Folder Backup card with **Clean Up Server Copy…**, guarded by a native confirmation prompt. Runs a one-time `rsync --delete --delete-excluded` pass to remove files deleted from your Mac and stale server copies of excluded folders while keeping `--exclude` rules active and keeping normal/scheduled backups strictly one-way.
- [x] **Folder Backup — Missed Scheduled Backup Catch-Up & Notification:** Added **Run missed backup on wake / next launch** under **Settings → Folder Backup → Automatic Schedule** plus a separate **Notify when catching up on a missed scheduled backup** toggle under **Settings → Notifications**.
- [x] **Folder Backup — Total Progress & Menu Bar Badge:** Added a stacked **Total Progress** bar (`checked/total` + overall `%`) above the **Current File** progress bar and updated the menu bar percentage badge to reflect overall transfer progress.
- [x] **Automatic App Updates (Dedicated Updates Settings Section):** Added **Settings → Updates** with **Check for updates on start** *(on by default)*, **Automatically download and install updates** *(off by default)*, manual **Check for Updates**, SHA-256 verified DMG installation + relaunch, clickable update notifications, and **Help → Check for Updates…**.

## Completed in `v1.4.1` — Minor: Exclusions in File Sync
- [x] **Excluded Files & Folders (`--exclude`) in Folder Backup:** Customizable `rsync` exclude rules in **Settings → Folder Backup** with **Browse…** picker (anchored relative to Source Folder), one-click **`+ macOS Home Defaults`** preset, and automatic `--no-specials --no-devices` flags.
- [x] **Trouble-File Detection & One-Click `Exclude & Retry`:** Parses macOS `openrsync` and GNU `rsync` `stderr` to surface unreadable/vanished paths right on the Folder Backup card with one-click **`Exclude & Retry`** / **`Exclude Skipped`**, collapsible error logs, and amber partial-completion reporting for exit codes `23`/`24`.
- [x] **Active Transfer Connection Settings Lock:** Locks Source Folder, Target Type, SSH Host/Path/Port/Key, and Mounted SMB Destination settings while a backup is running so an active transfer can't be accidentally broken.

## Completed in `v1.4.0` — Functional Update
- [x] **Dedicated Native Settings Window (with Sidebar Jump Navigation, Search & About Section):** Replaced the in-popover Settings view with a proper macOS Settings window featuring standard traffic-light controls, a native top-left macOS application menu bar (`Close Window ⌘W`, plus **Help → About RackTray**), automatic Dock icon cleanup on close, sidebar jump navigation, built-in **Settings Search**, inline module visibility switches, and an **About** section.
- [x] **Multi-Node Proxmox VE Support:** Automatically discovers Proxmox cluster nodes with an interactive node switcher in the HUD.
- [x] **Opt-In Proxmox LXC & Node Power Actions:** Quick **Start / Stop / Restart** controls for LXC containers (`VM.PowerMgmt`) and **Shutdown / Restart** actions for Proxmox nodes with native confirmation dialogs (`Sys.PowerMgmt`).
- [x] **Module Web GUI & Finder Shortcuts:** One-click **Open Web GUI** buttons on **Proxmox VE**, **ARM Ripper**, and **HandBrake Server** (including automatic `http://<ssh-host>:5800` support and optional custom URL override), **Test ARM** connection testing, and clickable **Open in Finder** / companion **Mount & Open SMB Share** shortcuts on **Folder Backup**.
- [x] **Additional Shortcuts Bar:** Optional top-of-HUD quick-launch bar supporting up to **10** customizable browser links as sleek glass icon tiles (pre-seeded on first launch with the RackTray GitHub repository), with auto-fetched website favicons, built-in SF Symbol icons, or custom images.
- [x] **Scheduled / Automatic Folder Backups:** Configurable **Hourly**, **Daily**, or **Weekly** one-way `rsync` backups running quietly in the background with full support for paths containing spaces and optional completion notifications.
- [x] **HandBrake Docker (`jlesage/handbrake`) Progress & Queue Clear Fixes (#1):** Fixed `autovideoconverter` log parsing (`Encoding <video>: task ...`), increased SSH log tail to 500 lines, and added 60-second completed-job auto-clear.

## Completed in `v1.3.0` — Major Release: Widgets & Themes
- [x] **Built-In Desktop Glass Widget:** Translucent Small, Medium, and Large Tahoe Liquid Glass widget pinned to your desktop wallpaper (or floating above windows) with multi-monitor dragging, position lock, and right-click menu.
- [x] **Themes, Appearance & Menu Bar Icon Picker:** 6 built-in themes (*Tahoe Sunset*, *Oceanic*, *Emerald*, *Amber*, *Graphite*, *System Accent*) + **Custom** color pickers (with optional per-element `customTheme` hex overrides in `config.json`), native Light/Dark/System appearance, and **9 selectable menu bar icons**.
- [x] **First-Time Setup Wizard:** Guided onboarding window with animated ambient gradient blobs, required-field validation, **Skip (Hide Module)**, `(i)` format hints, and confirmation dialog with `⏎` / `⎋` keybinds.
- [x] **Split URL/SSH Inputs, Advanced Options & Generic Placeholders:** Protocol/Host/Port/Path and User `@` Host fields with plain-text defaults, per-module **Advanced Options** checkboxes, dedicated **Notifications** card in Settings, and standardized `192.168.1.x` placeholders.

## Completed in `v1.2.0`
- [x] **Drag-and-Drop `.dmg` Installer:** Universal macOS `.dmg` with custom Retina Tahoe graphic background and install arrow pointing from `RackTray.app` → `Applications`.
- [x] **Per-Module Show/Hide Toggles & Separate HandBrake Card:** Independently show or hide Proxmox VE, ARM Disc Ripper, HandBrake Server, and One-Way Folder Backup in Settings, with ARM Ripper and HandBrake Server displayed as distinct cards on the HUD.
- [x] **Built-In "Start at Login" Checkbox:** Native macOS Login Item toggle (`SMAppService.mainApp`) right in Settings → General.
- [x] **Update-Safe Persistent `config.json`:** External JSON config in `~/Library/Application Support/RackTray/config.json` that survives updates.
- [x] **Auto-Fitting & Resizable Popover + Right-Click Menu Bar Menu:** Native `NSStatusItem` + `NSPopover` resizing with quick-access right-click Quit/Refresh/Settings/Reset Size.

## Known Bugs
- **Stale Module Status When Offline (All Releases through `v1.5.0`):** When a monitored host or service goes offline (Proxmox VE, ARM, or HandBrake Server), RackTray continues displaying the last successful snapshot (e.g., previous CPU/memory/container/storage stats, last transcode progress, or "waiting for next disc") as if it were still online, and the menu bar icon/percentage badge can remain stuck on a previously active job.

## Ideas for Future Releases
- [ ] **Offline Module Banner, Dimmed Last-Known State & Menu Bar Reset:**
  - Show an **Offline** status banner over any unreachable module while keeping the card layout intact and dimming/greying out the last-known telemetry (adapted cleanly for both Dark and Light mode).
  - Clear the menu bar tray icon and percentage badge back to default whenever a previously active process's module goes offline.
- [ ] **ARM `abcde` Audio CD Ripping Progress:** Parse `abcde` log lines (`Grabbing entire CD - tracks: 01 02 ...` for total track count, `Selected: #1 (Artist / Album)` for disc title, `Grabbing track (\d+): (.+?)\.\.\.` for ripping progress, and `Encoding track (\d+) of (\d+):` / `Tagging track (\d+) of (\d+):` for encoding/tagging progress) so RackTray shows live percentage, current track title, and stage even when ARM's own UI doesn't display `abcde` progress.
- [ ] **Custom SMB Share Shortcuts & Per-Server Share Dropdowns in Additional Shortcuts:** Allow adding `smb://` share URLs (with spaces percent-encoded automatically) to the top **Additional Shortcuts** bar alongside browser links—mounting and opening the network share directly in Finder—plus an optional dropdown menu per server shortcut listing predefined shares on that server so multiple shares on one host fit cleanly in a single tile.
- [ ] Optional Homebrew Cask formula (`brew install --cask racktray`)

---
← [Wiki Home](Home)
