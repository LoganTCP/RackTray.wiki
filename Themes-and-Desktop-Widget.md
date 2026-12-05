# Themes & Desktop Widget

Introduced in **`v1.3.0`**, RackTray lets you personalize its color palette, Light/Dark appearance, menu bar icon, and pin a native translucent **Desktop Glass Widget** right onto your macOS wallpaper.

---

## 1. Appearance & Built-In Themes

Open **Settings → Look & Feel**:

- **Appearance:** Switch between **System** *(follows macOS Light/Dark Mode automatically)*, **Light**, and **Dark**.
- **6 Built-In Presets:**
  - **Tahoe Sunset** *(default — vibrant orange & indigo)*
  - **Oceanic** *(cyan & deep blue)*
  - **Emerald** *(mint & teal)*
  - **Amber** *(warm gold & orange)*
  - **Graphite** *(clean slate monochrome)*
  - **System Accent** *(automatically matches your macOS System Settings accent color)*

### Custom Theme & Per-Element `config.json` Overrides

Select **Custom** in **Settings → Look & Feel** to pick your **Primary** and **Secondary** colors using native macOS color pickers.

For power users who want fine-grained control over individual modules without cluttering Settings, open `~/Library/Application Support/RackTray/config.json` (**Settings → General → Reveal Config**) and customize any optional hex fields inside `customTheme`:

```json
"themePreset": "custom",
"customTheme": {
  "primaryHex": "#FA7A24",
  "secondaryHex": "#4F45D9",
  "proxmoxAccentHex": "#FA7A24",
  "cpuRingHex": "#22D3EE",
  "ramRingHex": "#3B82F6",
  "armAccentHex": "#06B6D4",
  "handBrakeAccentHex": "#6366F1",
  "backupAccentHex": "#14B8A6",
  "cardTintHex": "#1E293B"
}
```

Any omitted (or `null`) optional field falls back gracefully to `primaryHex` / `secondaryHex`. RackTray's resilient decoder also tolerates invalid enum typos in `config.json` without ever wiping your server settings.

---

## 2. Menu Bar Icons

Choose from **9 SF Symbol menu bar icons** in **Settings → Look & Feel** (or during Step 2 of the Setup Wizard):

| Icon Name | SF Symbol |
| --- | --- |
| Server Rack *(default)* | `server.rack` |
| Blade | `xserve` |
| CPU | `cpu` |
| NAS | `externaldrive.connected.to.line.below` |
| Cluster | `network` |
| Stacks | `square.stack.3d.up` |
| Gauge | `gauge.with.dots.needle.67percent` |
| Terminal | `apple.terminal` |
| Disc | `opticaldisc` |

Active jobs (ripping, transcoding, backing up) and ZFS alerts still temporarily override the menu bar icon with live status indicators and percentages, then return to your chosen icon once idle.

---

## 3. Built-In Desktop Glass Widget

RackTray includes a lightweight, native Tahoe Liquid Glass desktop widget (`macOS 26+ .glassEffect` with `.ultraThinMaterial` fallback on macOS 15)—requiring zero App Sandbox compromises or paid Apple Developer extensions.

### Enabling & Configuring
- Toggle **Show Desktop Widget** from **Settings → General**, the menu bar right-click menu, or the Setup Wizard's final screen.
- **3 Sizes:**
  - **Small (`178×178`):** Node header, CPU & RAM rings, and ZFS/CT summary (or active media pill).
  - **Medium (`360×178`):** CPU & RAM rings + memory usage alongside watched LXC pills, primary ZFS pool bar, and active rip/encode progress.
  - **Large (`360×356`):** Full-size CPU & RAM gauges, up to 6 watched LXCs, top 2 ZFS pools, plus live ARM Ripper & HandBrake progress rows.
- **Positioning & Controls:**
  - **Drag** anywhere across single or multi-monitor desktops—your exact coordinates persist in `config.json`.
  - **Pin to Desktop vs. Float Above Windows:** By default, the widget sits right on your desktop wallpaper behind standard app windows; toggle **Float above other windows** to keep it visible on top.
  - **Lock Position:** Hover over the widget's top-right corner (or right-click anywhere on the widget) to **Lock/Unlock** position, switch size, refresh, or hide the widget.

---
← [Getting Started](Getting-Started) · Next: [Proxmox VE Setup](Proxmox-VE-Setup) →
