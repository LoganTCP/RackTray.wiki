# Notifications & Security

## How Config & Secrets Are Stored

RackTray keeps non-sensitive settings in a permanent external JSON file outside the app bundle (so your configuration survives app updates, reinstalls, and switching between `swift run` and `RackTray.app`) while isolating sensitive credentials in **macOS Keychain**:

| Data | Storage Location |
| --- | --- |
| Proxmox API Token Secret | **macOS Keychain** (`kSecClassGenericPassword`, service `com.racktray.hud`) |
| Optional ARM API Key | **macOS Keychain** |
| Optional HandBrake API Key | **macOS Keychain** |
| Host URLs, Node Name, Token ID, LXC watch list, SSH paths, visible modules, theme/custom colors, desktop widget layout, popover size, poll interval | **`~/Library/Application Support/RackTray/config.json`** |

Secrets are never written to `config.json`, `UserDefaults`, logs, or project files. Click **Reveal Config** under **Settings → General** to open `config.json` in Finder for easy inspection or backup. RackTray uses a resilient per-field JSON decoder so a hand-edited typo (for example, an invalid `themePreset` name) falls back safely without ever resetting your server settings.

> **Automatic Migration:** Upgrading from earlier `v1.0.x` / `v1.1.x` builds (or legacy `Proxmon` builds) automatically migrates your existing `UserDefaults` preferences into `config.json` and reads legacy Keychain entries seamlessly.

## Self-Signed TLS Certificates

When **Allow self-signed TLS certificates** is enabled for Proxmox (or ARM / HandBrake HTTP endpoints), RackTray uses a dedicated `URLSessionDelegate` (`SelfSignedTLSDelegate`) scoped **strictly to the configured hostname**. TLS certificate validation is never disabled globally.

## Native macOS Notifications

All notification controls live together under **Settings → Notifications**:
- **Notify on ARM disc rip completion**
- **Notify on HandBrake encode completion**
- **Notify when folder backup completes**
- **Test Notification** button to verify delivery immediately

### Bundled `RackTray.app` vs. `swift run`
- **When running `RackTray.app` *(recommended)*:** Uses Apple's native **`UNUserNotificationCenter`** with full app identity (`com.racktray.hud`) and a foreground presentation delegate so banners and sounds still deliver while RackTray's popover is open.
- **When running directly via `swift run` (developer mode):** Automatically falls back to macOS native AppleScript notifications (`osascript` with `"Glass"` sound) because `UNUserNotificationCenter` requires an `.app` bundle proxy.

### Troubleshooting Missing Notifications
1. Open RackTray → **Settings** → click **Test Notification**.
2. Check **macOS Focus / Sleep / Do Not Disturb**—when a Focus mode is active, macOS delivers notifications silently straight to Notification Center without popping a banner.
3. Open **System Settings → Notifications → RackTray** and ensure **Allow Notifications** is toggled **ON** and alert style is set to **Banners** or **Alerts**.

---
← [One-Way Folder Backup](One-Way-Folder-Backup) · Next: [Roadmap](Roadmap) →
