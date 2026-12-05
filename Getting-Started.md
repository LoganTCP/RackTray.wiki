# Getting Started

This guide covers installing `RackTray.app`, walking through the First-Time Setup Wizard, and customizing your HUD.

## 1. Install `RackTray.app`

1. Download the latest Universal installer (**`RackTray-vX.Y.Z-macos-universal.dmg`**) from **[Releases](https://github.com/LoganTCP/RackTray/releases/latest)**.
2. Double-click the `.dmg` file and **drag `RackTray.app` into `Applications`**.
3. Launch **`RackTray.app`** from Applications or Spotlight.

### Handling macOS Gatekeeper on First Launch
Because RackTray is ad-hoc signed rather than Apple Developer notarized, macOS may display an *"Apple could not verify RackTray"* alert on the first launch:
- **Option A:** Right-click (or Control-click) **`RackTray.app`** → click **Open** → confirm **Open**.
- **Option B:** Open **System Settings → Privacy & Security**, scroll to the Security section, and click **Open Anyway** next to RackTray.

## 2. First-Time Setup Wizard

On a fresh install (when `hasCompletedOnboarding` is `false` in `config.json`), RackTray opens its guided **Setup Wizard**:
1. **Welcome:** Quick overview of the four modules.
2. **Look & Feel:** Choose your color theme and menu bar icon.
3. **Proxmox VE / ARM Ripper / HandBrake Server / Folder Backup:** Fill in only the modules you use—or click **Skip (Hide Module)** to hide any module automatically.
   - Required fields are marked with `*` unless you skip the step.
   - Hover/click the **`(i)`** button beside any field for example formats and setup tips.
   - Optional settings (Node Name, Endpoint Paths, API Keys, SSH Port/Key, Self-Signed TLS) stay neatly tucked under each module's **Advanced Options** checkbox.
4. **All Set:** Optionally toggle **Start RackTray at Login** and **Show Desktop Glass Widget**, then click **Open RackTray**.

You can re-run the wizard anytime from **Settings → General → Setup Wizard…** (with a confirmation popup supporting `⏎` Yes / `⎋` No; your current settings are pre-filled automatically).

## 3. Menu Bar Icon & Right-Click Menu

RackTray runs strictly in your menu bar without cluttering the Dock:
- **Left-click** the menu bar icon to open or close the HUD popover.
- **Right-click** (or Control-click) the menu bar icon for quick actions: **Open RackTray**, **Refresh Now**, **Settings…**, **Show/Hide Desktop Widget**, **Reset Popover Size**, and **Quit RackTray (`⌘Q`)**.

| Menu Bar Icon | Meaning |
| --- | --- |
| Your chosen icon *(default `server.rack`)* | Normal idle / healthy monitoring state (9 selectable icons in Look & Feel) |
| `opticaldisc.fill` + `%` | Active ARM disc rip/transcode in progress |
| `film.fill` + `%` | Active separate HandBrake encode in progress |
| `arrow.triangle.2.circlepath.circle.fill` + `%` | Active one-way folder backup transfer in progress |
| `exclamationmark.triangle.fill` | ZFS pool alert (`DEGRADED`, `FAULTED`, active resilver, or I/O errors) |

## 4. Visible Modules & Resizable Popover

- **Show / Hide Modules:** Open **Settings → Visible Modules** to toggle **Proxmox VE Node Status**, **ARM Disc Ripper**, **HandBrake Server**, and **One-Way Folder Backup (rsync)** independently. Hidden modules are removed from the HUD and paused from background polling.
- **Auto-Fit & Manual Resize:** By default, RackTray auto-fits its popover height so all enabled modules display without scrolling. Drag the subtle **bottom-right corner grip** to resize width (`380–620pt`) and height (`380–920pt`)—your preferred size saves automatically to `config.json`. Double-click the grip (or right-click the menu bar icon → **Reset Popover Size**) to return to auto-fit.

## 5. Preview Immediately with Demo Mode

1. Click the RackTray menu bar icon → click the **Gear** button (top-right).
2. Scroll to **General** and toggle **Demo Mode** **ON**.
3. Switch back to the Dashboard (`<` button) to preview sample CPU/RAM gauges, LXC container badges, a ZFS resilver banner, and live ARM / HandBrake progress.

## 6. Start Automatically at Login

Open **Settings → General** and check **Start RackTray at Login** *(uses native macOS `SMAppService.mainApp` when running `RackTray.app`)*.

---
← [Wiki Home](Home) · Next: [Themes & Desktop Widget](Themes-and-Desktop-Widget) →
