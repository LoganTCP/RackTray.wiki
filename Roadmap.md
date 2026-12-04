# RackTray Roadmap

## Completed in `v1.2.0`
- [x] **Drag-and-Drop `.dmg` Installer:** Universal macOS `.dmg` with custom Retina Tahoe graphic background and install arrow pointing from `RackTray.app` → `Applications`.
- [x] **Per-Module Show/Hide Toggles & Separate HandBrake Card:** Independently show or hide Proxmox VE, ARM Disc Ripper, HandBrake Server, and One-Way Folder Backup in Settings, with ARM Ripper and HandBrake Server displayed as distinct cards on the HUD.
- [x] **Built-In "Start at Login" Checkbox:** Native macOS Login Item toggle (`SMAppService.mainApp`) right in Settings → General.
- [x] **Update-Safe Persistent `config.json`:** External JSON config in `~/Library/Application Support/RackTray/config.json` that survives updates.
- [x] **Auto-Fitting & Resizable Popover + Right-Click Menu Bar Menu:** Native `NSStatusItem` + `NSPopover` resizing with quick-access right-click Quit/Refresh/Settings/Reset Size.

## Ideas for Future Releases
- [ ] Multi-node Proxmox cluster selector
- [ ] Optional Homebrew Cask formula (`brew install --cask racktray`)
- [ ] Quick LXC start/stop/reboot actions (opt-in for tokens with `VM.PowerMgmt`)

---
← [Wiki Home](Home)
