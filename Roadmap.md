# RackTray Roadmap

## Completed in `v1.6.0` — Offline Banners, ARM `abcde` Progress & SMB Share Shortcuts
- [x] **Offline Module Banner, Dimmed Last-Known State & Menu Bar Reset:** Displays an adaptive Dark/Light **Offline** banner (with relative *last seen* timestamp, error summary, and **Retry** button) over dimmed/desaturated last-known telemetry on **Proxmox VE**, **ARM Ripper**, **HandBrake Server**, and the **Desktop Glass Widget**, and clears the menu bar icon and percentage badge back to the next online active module or default icon whenever a module goes offline. *(Fixes the stale offline status bug from `v1.0.0–v1.5.0`.)*
- [x] **ARM `abcde` Audio CD Ripping Progress:** Parses `abcde` log lines (`Grabbing entire CD - tracks:`, `Selected: #1 (Artist / Album)`, `Grabbing track`, `Encoding track X of Y`, `Tagging track X of Y`, and `Finished.`) in both **Log File** mode and **ARM HTTP Endpoint** mode (auto-enriching via ARM's `/logreader` endpoint when ARM's JSON omits progress) to show live percentage, album/track title, and **Ripping → Encoding → Tagging** stage pills.
- [x] **Custom SMB Share Shortcuts, Per-Server Share Dropdowns & Native Keychain Mounting:** Added an **SMB Server** shortcut type alongside unchanged **HTTP(S)** browser links in **Settings → Shortcuts** with automatic space percent-encoding, predefined single-server share dropdowns (with inline **Edit**, reorder, and delete controls), native macOS `NetFS` (`NetFSMountURLAsync`) silent Login Keychain mounting, and automatic popover dismissal on external actions or outside clicks.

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

## Planned for `v1.7.0`
- [ ] **Multiple Folder Backup Profiles with Independent Automatic Controls:** Support configuring multiple independent one-way folder backup targets/profiles, each with its own source, destination, exclusions, manual trigger, and automatic schedule/catch-up controls.

### Fixes Slated for `v1.7.0`
- [ ] **Offline Banner Overflow on Compact Modules:** Keep the adaptive **Offline** overlay banner cleanly inset inside smaller/compact module cards so it never hangs slightly past the card edges.
- [ ] **Small-Screen / Low-DPI Popover Scaling & Clipping:** Fix popover layout/sizing on older or smaller-DPI MacBooks where the popover shrinks while inner content stays at its original width/height, pushing the **Settings** button, **Refresh** button, and bottom-right resize handle off-screen.
- [ ] **Refresh Button Stuck Highlighted:** Clear the regression causing the top-bar **Refresh** button to remain visually highlighted/focused.

## Ideas for Future Releases
- [ ] Optional Homebrew Cask formula (`brew install --cask racktray`)

---
← [Wiki Home](Home)
