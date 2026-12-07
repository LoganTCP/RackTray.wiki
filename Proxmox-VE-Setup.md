# Proxmox VE Setup

RackTray connects to your Proxmox VE server using a read-only **API Token** over HTTPS.

## Step 1: Gather Your Host IP & Node Name

1. Open your Proxmox VE web UI in a browser (typically `https://192.168.1.x:8006`).
2. **Host Address:** Note your Proxmox IP address or hostname (LAN or Tailscale) and port (`8006` by default).
3. **Node Name *(optional)*:** Note the server name directly under **Datacenter** in the left sidebar (commonly `pve`). You can leave this blank in RackTray to auto-detect your primary online node.

## Step 2: Create an API Token in Proxmox VE

1. In the Proxmox sidebar, click **Datacenter**.
2. Expand **Permissions** → click **API Tokens**.
3. Click **Add** and fill in:
   - **User:** Select your user (e.g., `root@pam` or a dedicated monitoring user).
   - **Token ID:** A short label such as `racktray`.
   - **Privilege Separation:**
     - **Least-Privilege *(recommended)*:** Leave **Privilege Separation** **checked**, then grant the token read-only access in Step 3 below.
     - **Quick LAN Setup:** Uncheck **Privilege Separation** so the token inherits your user's permissions directly.
4. Click **Add** and **immediately copy both values** from the popup *(Proxmox only shows the Secret once)*:
   - **Token ID:** `root@pam!racktray`
   - **Secret:** UUID string like `a1b2c3d4-e5f6-7890-abcd-ef1234567890`

## Step 3: Assign Read-Only Permissions *(if Privilege Separation is checked)*

1. Go to **Datacenter → Permissions**.
2. Click **Add → API Token Permission**.
3. Configure:
   - **Path:** `/`
   - **API Token:** Select `root@pam!racktray`
   - **Role:** `PVEAuditor` *(read-only access to CPU/RAM, LXC containers, and ZFS pool status)*
   - **Propagate:** Checked
4. Click **Add**.

## Step 4: Enter Credentials in RackTray Settings (or Setup Wizard)

1. Open RackTray → **Settings** → **Proxmox VE**.
2. Fill in:
   - **Proxmox Host:** Protocol (`HTTPS`), **IP / Hostname** (`192.168.1.x`), and **Port** (`8006` pre-filled).
   - **API Token ID:** `root@pam!racktray`
   - **API Token Secret:** Paste your secret UUID *(stored securely in macOS Keychain)*
   - **Watched LXC Names:** Comma-separated names to pin on the HUD (defaults to `Jellyfin, Nginx, Portainer`). Matching is case-insensitive substring—e.g. `Nginx` matches `nginx-proxy-manager`.
   - **Advanced Options *(optional)*:**
     - **Node Name:** `pve` *(or leave blank to auto-detect)*
     - **Allow self-signed TLS certificates:** Leave **ON** if you use Proxmox's default self-signed certificate; turn **OFF** if you use a trusted Let's Encrypt / CA certificate. *(When enabled, TLS trust override is strictly scoped to your configured Proxmox host.)*
3. Click **Test Connection** — you should see a green confirmation with your node name, latency in `ms`, LXC count, and ZFS pool count.
4. Click **Save Settings**.

## Using the Proxmox HUD Card

- **Multi-Node Cluster Switcher:** On multi-node Proxmox clusters, click the node name dropdown in the card header to switch between any online node discovered via `/api2/json/nodes`.
- **Open Web GUI Shortcut:** Click the top-right external-link button on the Proxmox card to jump straight to your Proxmox VE web interface in your default browser.
- **CPU & RAM Rings:** Color shifts automatically from cyan/blue → orange (≥ 75%) → red (≥ 90%).
- **LXC Containers & Opt-In Power Actions:** Shows your watched containers as compact status pills. Click **`X/Y running`** in the corner to expand and inspect every LXC container on the node along with live RAM usage.
  - Enable **Allow LXC Start / Stop / Restart controls** under **Settings → Proxmox VE → Advanced Options** to turn each container pill into a quick power menu *(requires `VM.PowerMgmt` on your API token)*.
- **Opt-In Node Power Actions:** Enable **Allow Node Restart / Shutdown controls** under **Settings → Proxmox VE → Advanced Options** to add a power menu in the node header with a native macOS confirmation dialog before sending any command *(requires `Sys.PowerMgmt` on your API token)*.
- **ZFS Pools:** Displays each pool's health (`ONLINE`, `DEGRADED`, `FAULTED`), capacity bar, and automatically surfaces a highlighted banner with percentage progress whenever a **resilver** or **scrub** is active or if any leaf vdev reports read/write/checksum errors.

## Troubleshooting

- **HTTP 401 / 403 Unauthorized:** Double-check that your **Token ID** includes `user@realm!tokenid` (e.g., `root@pam!racktray`), that you copied the full secret UUID, and that `PVEAuditor` is assigned on `/` with **Propagate** checked if Privilege Separation is enabled.
- **ZFS Pools Missing:** Ensure the node uses ZFS and that the API token has `Sys.Audit` (included in `PVEAuditor`). Non-ZFS nodes gracefully omit the ZFS section.

---
← [Themes & Desktop Widget](Themes-and-Desktop-Widget) · Next: [Disc Ripper (ARM) Setup](Disc-Ripper-ARM-Setup) →
