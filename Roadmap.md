# RackTray Roadmap

## Completed in `v1.2.0`
- [x] **Drag-and-Drop `.dmg` Installer:** Universal macOS `.dmg` with custom Retina Tahoe graphic background and install arrow pointing from `RackTray.app` → `Applications`.
- [x] **Per-Module Show/Hide Toggles & Separate HandBrake Card:** Independently show or hide Proxmox VE, ARM Disc Ripper, HandBrake Server, and One-Way Folder Backup in Settings, with ARM Ripper and HandBrake Server displayed as distinct cards on the HUD.
- [x] **Built-In "Start at Login" Checkbox:** Native macOS Login Item toggle (`SMAppService.mainApp`) right in Settings → General.
- [x] **Update-Safe Persistent `config.json`:** External JSON config in `~/Library/Application Support/RackTray/config.json` that survives updates.
- [x] **Auto-Fitting & Resizable Popover + Right-Click Menu Bar Menu:** Native `NSStatusItem` + `NSPopover` resizing with quick-access right-click Quit/Refresh/Settings/Reset Size.

## Planned Next
- [ ] **First-Time Setup Wizard:** Polished onboarding window featuring animated ambient orange & indigo gradient blobs (matching the `.dmg` aesthetic), starting with a **Welcome** screen, stepping through each module with a **Skip** button that automatically hides any skipped module, and finishing on a **"You're all set up!"** screen.
- [ ] **Themes & Menu Bar Icon Picker:** Customizable accent/theme options and selectable menu bar icon alternatives alongside the default server rack icon.
- [ ] **macOS Desktop Widgets (WidgetKit):** Native desktop & Notification Center widgets for at-a-glance Proxmox CPU/RAM, LXC health, ZFS status, and active rip/encode progress.
- [ ] **Scheduled / Automatic Folder Backups:** Configurable recurring backup schedule (e.g. hourly, daily, or weekly) for the one-way `rsync` Folder Backup module, running quietly in the background with optional completion notifications.
- [ ] **Generic Example IP Placeholders:** Standardize placeholder/example LAN IP addresses in Settings and docs to `192.168.1.x` so they read cleanly as placeholders.

## Ideas for Future Releases
- [ ] Multi-node Proxmox cluster selector
- [ ] Optional Homebrew Cask formula (`brew install --cask racktray`)
- [ ] Quick LXC start/stop/reboot actions (opt-in for tokens with `VM.PowerMgmt`)

---
← [Wiki Home](Home)
