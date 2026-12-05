# RackTray Roadmap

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

## Planned Next (`v1.4.0` — Functional Update)
- [ ] **Dedicated Native Settings Window (with Sidebar Jump Navigation, Search & About Section):** Replace the in-popover Settings view with a proper macOS Settings window featuring standard traffic-light controls, a native top-left macOS application menu bar (`Close Window ⌘W`, plus **Help → About RackTray**), a sidebar whose section links smoothly snap/scroll directly to each module inside the unified settings pane, built-in **Settings Search**, and an **About** section.
- [ ] **Multi-Node Proxmox VE Support:** Switch between or monitor multiple Proxmox cluster nodes seamlessly.
- [ ] **Opt-In Proxmox LXC & Node Power Actions:** Quick **Start / Stop / Restart** controls for LXC containers and **Shutdown / Restart** actions for Proxmox nodes (opt-in with confirmation prompts for tokens granted `VM.PowerMgmt` / `Sys.PowerMgmt`).
- [ ] **Module Web GUI & Finder Shortcuts:**
  - One-click **Open Web GUI** buttons on the **Proxmox VE**, **ARM Ripper**, and **HandBrake Server** cards (with optional Web GUI URL/port configuration for SSH/Docker HandBrake setups, e.g. `jlesage/handbrake` port `5800`).
  - One-click **Open in Finder** shortcuts on the **Folder Backup** card for both the local source folder and the SMB destination share—plus an optional (unchecked by default) **Mount & Open SMB Share** link setting for SSH backup targets (required in Setup Wizard when checked).
- [ ] **Additional Shortcuts Bar:** Optional top-of-HUD quick-launch bar supporting up to **10** customizable browser links as sleek glass icon tiles (pre-seeded on first launch with the RackTray GitHub repository), with icon choices from **built-in symbols**, **custom images**, or **auto-fetched website favicons**. Controlled by its own **Enable Additional Shortcuts** visibility toggle and shows an inline **Configure** prompt when enabled with no shortcuts added.
- [ ] **Scheduled / Automatic Folder Backups:** Configurable recurring backup schedule (e.g. hourly, daily, or weekly) for the one-way `rsync` Folder Backup module, running quietly in the background with optional completion notifications.

## Ideas for Future Releases
- [ ] **Automatic App Updates (Dedicated Updates Settings Section):**
  - New **Updates** section in Settings with toggles to **Check for updates on start** *(enabled by default)* and **Automatically download and install** *(disabled by default)*, plus a manual **Check for Updates** button.
  - Native macOS notification when a new release is available—clicking the notification opens the **Updates** section showing the **current version**, **new version**, and an **Install** button.
  - **Help → Check for Updates…** in the macOS menu bar jumping straight to the Updates section.
- [ ] Optional Homebrew Cask formula (`brew install --cask racktray`)

---
← [Wiki Home](Home)
