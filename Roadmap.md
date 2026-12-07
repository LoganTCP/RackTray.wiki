# RackTray Roadmap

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

## Planned Next (`v1.5.0`)
- [ ] **Folder Backup — Explicit One-Time Server Cleanup:** Accessible from a small `•••` dropdown menu next to **Back Up** on the main tray Folder Backup card. Runs a one-time `rsync --delete --delete-excluded` cleanup pass to remove both files on the remote backup server that no longer exist on your Mac and any stale copies of excluded folders already on the server (while normal manual and scheduled backups remain strictly one-way without `--delete`), guarded by an **"Are you sure?"** confirmation prompt and streaming live transfer status/logs just like a normal backup.
- [ ] **Folder Backup — Missed Scheduled Backup Catch-Up & Notification:**
  - Option under **Settings → Folder Backup → Automatic Schedule** to **Run missed backup on wake / next launch**, automatically catching up a scheduled backup missed while your Mac was powered off or asleep as soon as it's back online.
  - Separate, toggleable macOS notification (independent from the backup-completed notification) letting you know when RackTray picks up a missed scheduled transfer.
- [ ] **Automatic App Updates (Dedicated Updates Settings Section):**
  - New **Updates** section in Settings with toggles to **Check for updates on start** *(enabled by default)* and **Automatically download and install** *(disabled by default)*, plus a manual **Check for Updates** button.
  - Native macOS notification when a new release is available—clicking the notification opens the **Updates** section showing the **current version**, **new version**, and an **Install** button.
  - **Help → Check for Updates…** in the macOS menu bar jumping straight to the Updates section.

## Ideas for Future Releases
- [ ] Optional Homebrew Cask formula (`brew install --cask racktray`)

---
← [Wiki Home](Home)
