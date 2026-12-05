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
- [ ] **Scheduled / Automatic Folder Backups:** Configurable recurring backup schedule (e.g. hourly, daily, or weekly) for the one-way `rsync` Folder Backup module, running quietly in the background with optional completion notifications.

## Ideas for Future Releases
- [ ] Multi-node Proxmox cluster selector
- [ ] Optional Homebrew Cask formula (`brew install --cask racktray`)
- [ ] Quick LXC start/stop/reboot actions (opt-in for tokens with `VM.PowerMgmt`)

---
← [Wiki Home](Home)
