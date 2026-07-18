# UniFi-Dash: Full Build Walkthrough

A guide to building a hardened, always-on UniFi network
dashboard on a Raspberry Pi 4. Everything you need is inline: the switch setup,
the OS hardening, every config file's exact contents, and the verification step
for each. Follow it by copy-pasting from top to bottom, or hand it to an agent to
run on the Pi.

---

## Read this.

Several of the files this project touches already exist on the Pi, put there by
Debian packages or the OS and they contain settings outside what we care
about.

So every file below is tagged with one of three actions:

| Tag | Meaning |
|-----|---------|
| **CREATE** | The file does not exist on a stock system. Write it whole. |
| **EDIT** | The file exists and is owned by a package/OS. Change only the specific line(s) we own; leave the rest untouched. |
| **MERGE** | The file exists and already has content of the same kind (e.g. scrape jobs). Append your block; don't replace the file or duplicate what's already there. |

Never blindly `cp` a config over an existing package-owned file.

### Change to tickle your fancy:

| Placeholder | Meaning |
|-------------|---------|
| `pi4` | the Pi's hostname |
| `optics` | the Pi's Linux user |
| `really_bad_psk` | every password in this guide. Use unique passwords in your real build, or people like me will attack them.This guide reuses one PSK across the UniFi viewer account and the Grafana admin creds: do not do that IRL. |
| `192.168.1.1` | UniFi controller/gateway (VLAN 1 / mgmt) |
| `192.168.2.220` | the Pi's reserved IP (VLAN 2, data) |
| VLAN 2 | the data VLAN the Pi lives on |
| VLAN 999 | an empty "parking" VLAN used as the trunk's untagged native |


### The architecture you're building

```
UniFi Controller (https://192.168.1.1, VLAN 1 / mgmt)
        |  read-only Viewer account, HTTPS 443
        v
   unpoller  --- exposes a Prometheus exporter on 127.0.0.1:9130 --->  Prometheus (127.0.0.1:9090)
                                                                             |
                                                                             v
                                                                Grafana (127.0.0.1:3000)
                                                                             |
                                                                             v
                                       cage (Wayland kiosk) + hardened chromium  --app=localhost:3000
```

- unpoller **pulls** from the controller API on an interval and exposes an
  exporter. Prometheus **scrapes** unpoller + itself. Grafana queries
  Prometheus. Chromium displays Grafana fullscreen.
- All three services listen on loopback only.
- A gateway firewall rule limits the Pi to controller + DNS/NTP/updates and
  blocks all lateral movement.

### Hardware

- Raspberry Pi 4, 2 GB RAM (tight but works), ~30 GB SD card.
- A monitor. **This build assumes a landscape 1920×1080 monitor.**
- A UniFi network with the controller reachable at `https://192.168.1.1`.
- A managed switch path that can carry the Pi's VLAN (Chapter 1).

---

# Chapter 1: Current Network

Goal: put the Pi on a data VLAN where it can reach the controller through a
read-only account, with its switch port hardened.

No matter where the Pi plugs in, two things are always required: a read-only
controller account, and getting the Pi's own switch port onto the data VLAN and
hardened. Both are below, shown for a UniFi switch (USW) and a Cisco Catalyst.
Interface names, MACs, and hostnames are placeholders; substitute your own.

If the Pi hangs off a second, downstream switch, the data VLAN also has to cross
a switch-to-switch link to reach it, which means building an inter-switch trunk.
That step lives in its own file so it stays out of everyone else's way — you'll
hit a pointer to it at the exact spot you'd need it.

## Always required (any topology)

### 1.1 Create the read-only UniFi account

unpoller authenticates to the controller. Give it a read-only account so a
compromise of the Pi yields a view, never control.

- Create a **local** account (not a cloud/SSO account).
- Assign a **read-only / viewer** role. On some builds you must tick "Admin" to
  expose the local-account path, then choose a predefined read-only role.
- **Verify:** log in as it in a private browser window and confirm
  it can see data but cannot change anything.
- Password: strong and unique. Shown here as `really_bad_psk`.

> A read-only account **can** poll. If unpoller later returns 401, that is a
> credential/URL problem. **not** a privilege tier: do not escalate
> the account.

### 1.2 Put the Pi's port on the data VLAN and harden it

Wherever the Pi plugs in, its access port must live on the data VLAN (VLAN 2) and
be locked down so only an end device can ever appear there. The data VLAN has to
exist on that switch first; create it if it does not.

#### On a UniFi switch (USW)

In the UniFi Network app:

- **Data VLAN:** under Settings → Networks, confirm the data VLAN (VLAN 2) exists
  as a network; create it if not.
- **The Pi's port:** open the switch, select the Pi's port, and set **Native
  VLAN/Network = VLAN 2** with **Tagged VLANs = Block All**. That makes it a pure
  access port on the data VLAN.
- **Harden it** with what UniFi exposes per port: turn on **Port Isolation** (so
  the Pi cannot reach other isolated ports) and **Storm Control**, and set **DHCP
  Guarding** on the data network to your real DHCP server if your version offers
  it.
- UniFi's per-port controls are lighter than IOS; there is no exact
  single-MAC-lockout equivalent like on cisco. On an all-UniFi network the real containment
  lives in the gateway firewall.

Confirm the port shows Native VLAN 2, Tagged Block All.

#### On a Cisco (Catalyst)

IOS / IOS-XE. `Gi0/Y` is the Pi's port...substitute yours.

```
conf term
vlan 2
 name DATA
exit

int Gi0/Y
 sw mode acc
 sw acc vlan 2
 sw port-security maximum 1
 sw port-security violation restrict
 sw port-security
 spanning-tree portfast
 spanning-tree bpduguard enable
 ip arp inspection limit rate 15
exit
```

Inspect the data VLAN. NOTE: DHCP snooping must be enabled globally (the bare
"ip dhcp snooping" line below) or the per-VLAN line is inert; and the port
facing your DHCP server / gateway must be trusted or DHCP breaks: that is the
uplink trunk (covered in Trunk_Port_Walkthrough.md) on a downstream switch, or
the gateway-facing port on the core switch.

```
ip dhcp snooping
ip dhcp snooping vlan 2
ip arp inspection vlan 2

end
wr mem
```

Verify the access port:

```
show port-security interface Gi0/Y       ! enabled, max 1, restrict
show ip dhcp snooping                              ! VLAN 2 present
show ip arp inspection                             ! VLAN 2 present
```

> **If your Pi is being plugged into a downstream switch, stop here and follow
> [Trunk_Port_Walkthrough.md](Trunk_Port_Walkthrough.md), then come back.** It
> builds the inter-switch trunk that carries the data VLAN across to the Pi's
> switch. If the Pi plugs straight into your core/distribution switch or the
> gateway, there's no trunk to build — skip this and continue to the verify step
> below.

## 1.3 Verify before moving on

Once the Pi is up, confirm it pulls a VLAN 2 address and reaches the
controller:

```bash
ip -brief addr show eth0        # expect a 192.168.2.x address
ping -c 3 192.168.2.1           # the VLAN 2 gateway
curl -kI https://192.168.1.1    # controller reachable (expect HTTP headers back)
```

`curl -kI`: `-k` skips the self-signed cert, `-I` fetches headers only. Any
`HTTP/...` line back means the controller answered.

---

# Chapter 2: Raspberry Pi OS setup

Goal: a minimal, hardened base OS. Use Raspberry Pi OS **Lite** (no desktop).

## 2.1 Flash Raspberry Pi OS Lite (64-bit)

Use Raspberry Pi Imager. **Configure the OS in Imager before flashing** (gear /
Edit Settings) so the Pi never boots in a default state:

- Hostname: `pi4`
- Username: `optics` + a strong password
- Locale / timezone / keyboard
- Leave Wi-Fi blank (this box is wired)
- Services tab: leave **SSH disabled** (manage locally). Enable it later,
  key-only, if you want remote maintenance.

## 2.2 First boot and network check

Plug Ethernet into the Pi's VLAN 2 access port, boot, log in, and confirm:

```bash
ip -brief addr show eth0        # expect 192.168.2.x, state UP
ping -c 3 192.168.2.1
ping -c 3 8.8.8.8
curl -kI https://192.168.1.1    # controller reachable
```

An `fe80::` address on eth0 is just IPv6 link-local: harmless.

## 2.3 Disable the Wi-Fi radio (firmware level)

The Pi is wired; a live radio is unnecessary attack surface.

> **File: `/boot/firmware/config.txt`**: **EDIT** (append one line)

```bash
echo 'dtoverlay=disable-wifi' | sudo tee -a /boot/firmware/config.txt
sudo rfkill block wifi          # kill it immediately too (optional)
```

Verify after the next reboot (do this once you reboot, not now):

```bash
ip link show wlan0              # expect: "does not exist"
```

## 2.4 Screen rotation: read before you try

If you want a **portrait** panel: don't. The Pi 4's VC4 GPU only hardware-rotates
180° (H/V flip); 90/270° is software and console-only. The `cage` kiosk
compositor (Chapter 5) does **not** implement runtime output rotation at all, so
`wlr-randr`/`kanshi` can't rotate it, and `video=...,rotate=270` rotates only the
text console, not the Wayland kiosk. **Rotate the physical monitor instead.**
This build runs landscape and sets no rotation. (A Pi 5, or the Desktop image +
labwc, would change this, but labwc costs RAM this 2 GB Pi can't spare.)

## 2.5 Update and enable unattended security updates

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades   # answer Yes
```

The default applies security updates only and will not auto-reboot: take it.

## 2.6 Enable zram

A compressed in-RAM swap buffer keeps memory pressure off the SD card:

```bash
sudo apt install zram-tools -y
```

Defaults are fine to start.

---

# Chapter 3: Collection stack

Goal: build the data pipeline bottom-up and prove it works headless before adding
any display. **Every service binds to `127.0.0.1` only.**

## 3.1 Prometheus

Install Prometheus. Pass `--no-install-recommends` so apt doesn't also drag in
`prometheus-node-exporter` (a host-metrics collector this build doesn't use):

```bash
sudo apt install --no-install-recommends prometheus -y
```

Prometheus binds to **all interfaces** by default. Rebind it to loopback (and cap
the TSDB retention so the SD card doesn't fill) by editing its Debian "defaults"
file: it ships with an empty `ARGS=""` line plus documentation comments. We
change only that one line.

> **File: `/etc/default/prometheus`**: **EDIT** (set the `ARGS` line; keep the rest)

```bash
sudo sed -i 's|^ARGS=.*|ARGS="--web.listen-address=127.0.0.1:9090 --storage.tsdb.retention.time=30d"|' /etc/default/prometheus
```

The `ARGS` line should now read:

```
ARGS="--web.listen-address=127.0.0.1:9090 --storage.tsdb.retention.time=30d"
```

Restart and confirm it's on loopback. The **local address** column (not the peer
column, which is always a wildcard) must read `127.0.0.1`:

```bash
sudo systemctl restart prometheus
sudo ss -tlnp | grep 9090      # local addr must be 127.0.0.1:9090
```

Now the scrape config. **This is a MERGE, not a copy.** The Debian package ships
`/etc/prometheus/prometheus.yml` with a `global:` block and two scrape jobs:
`prometheus` (self) and `node` (which scrapes the node-exporter we're not using).
Drop the `node` job and append the `unpoller` job:

> **File: `/etc/prometheus/prometheus.yml`**: **MERGE** (drop the unused `node` job; append the `unpoller` job)

```bash
# Drop the shipped `node` job (its `job_name: node` line through the :9100 target line)
sudo sed -i '/job_name: node/,/9100/d' /etc/prometheus/prometheus.yml

# Append the unpoller job (only once: a duplicate job_name is a fatal parse error)
grep -q "job_name: 'unpoller'" /etc/prometheus/prometheus.yml || sudo tee -a /etc/prometheus/prometheus.yml >/dev/null <<'EOF'

  # UniFi metrics from unpoller's Prometheus exporter
  - job_name: 'unpoller'
    scrape_interval: 30s
    static_configs:
      - targets: ['127.0.0.1:9130']
EOF
```

Your `scrape_configs:` should now contain **two** jobs: `prometheus` and the new
`unpoller`. Validate and reload:

```bash
sudo promtool check config /etc/prometheus/prometheus.yml   # must pass
sudo systemctl reload prometheus
```

Check targets (unpoller will be **down** until the next step: expected):

```bash
curl -s http://127.0.0.1:9090/api/v1/targets | grep -o '"health":"[^"]*"'
```

## 3.2 unpoller (UniFi Poller)

unpoller isn't in Debian's repo; use the maintainer's apt repo. **Its apt suite
is `ubuntu focal`, NOT a Debian codename**: `debian trixie`/`debian bookworm`
both 404. unpoller is a static Go binary, so the "focal" package runs fine on
Raspberry Pi OS. (Prefer the apt repo over the raw GitHub `.deb`: the repo keeps
it patched via unattended-upgrades; the standalone `.deb` is signed but not
apt-tracked, so it never auto-updates.)

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://packagecloud.io/golift/pkgs/gpgkey | sudo gpg --dearmor -o /etc/apt/keyrings/golift.gpg
echo "deb [signed-by=/etc/apt/keyrings/golift.gpg] https://packagecloud.io/golift/pkgs/ubuntu focal main" | sudo tee /etc/apt/sources.list.d/golift.list
sudo apt update
sudo apt install unpoller -y
```

The package ships a full `/etc/unpoller/up.conf` with every output plugin's
section already present. **EDIT the specific keys below in their existing
sections**: do not add second copies of the sections, and do not overwrite the
file (that would drop plugin defaults a future unpoller may rely on).

> **File: `/etc/unpoller/up.conf`**: **EDIT** (set these keys in their existing sections)

```ini
[prometheus]
  disable      = false
  http_listen  = "127.0.0.1:9130"      # loopback only

[influxdb]
  disable = true                        # we don't use InfluxDB; leaving it on
                                        # spams connection-refused every ~30s

[unifi.defaults]
  url        = "https://192.168.1.1"    # NO :8443 on UniFi OS: that's the old
                                        # CloudKey port and will 401
  user       = "unpoller_viewer"        # your read-only Viewer account
  pass       = "really_bad_psk"
  verify_ssl = false                    # controller uses a self-signed cert
  save_sites = true                     # feeds the unpoller_site_* metrics
```

> **Watch out:** `url` also exists under `[influxdb]`. Make sure you set the
> controller URL under **`[unifi.defaults]`**, not the InfluxDB one.

Lock the file down: it holds the controller password in plaintext (the package
ships it group-readable at 640; tighten to 600, root-owned):

```bash
sudo chmod 600 /etc/unpoller/up.conf
```

Start it and watch it poll cleanly:

```bash
sudo systemctl restart unpoller
sudo journalctl -u unpoller -f          # want: exporter enabled on 127.0.0.1:9130, no auth errors
```

**On a 401**, triage in this order (do NOT escalate the account): (1) wrong
Viewer password, (2) a stray `:8443` on the URL, (3) the Viewer role genuinely
lacks site read. Confirm both Prometheus targets are up now:

```bash
curl -s http://127.0.0.1:9090/api/v1/targets | grep -o '"health":"[^"]*"'   # expect two "up"
```

## 3.3 Grafana

Install from Grafana's apt repo (its suite is just `stable main`, no codename):

```bash
curl -fsSL https://apt.grafana.com/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install grafana -y
```

Grafana defaults to `0.0.0.0:3000` with `admin/admin`: an unauthenticated web
admin panel exposed to the whole LAN. **Bind it to loopback BEFORE first start.**
`grafana.ini` is thousands of lines; we change exactly one, uncommenting
`http_addr` in `[server]`. (In `.ini` files the comment char is `;`, not `#`.)

> **File: `/etc/grafana/grafana.ini`**: **EDIT** (uncomment/set one line in `[server]`; leave everything else)

```bash
sudo sed -i 's|^;http_addr =.*|http_addr = 127.0.0.1|' /etc/grafana/grafana.ini
grep -n '^http_addr' /etc/grafana/grafana.ini          # expect: http_addr = 127.0.0.1
```

(`http_port = 3000` is already the default: no change needed.)

Now start it and confirm the bind:

```bash
sudo systemctl enable --now grafana-server
sudo ss -tlnp | grep 3000                # local address MUST be 127.0.0.1:3000
```

Change the default admin password. The CLI is `grafana cli` (a space: the
hyphenated `grafana-cli` is deprecated and may error about homepath):

```bash
sudo grafana cli admin reset-admin-password 'really_bad_psk'
# if it complains about homepath: sudo grafana cli --homepath /usr/share/grafana admin reset-admin-password 'really_bad_psk'
```

Auto-provision the Prometheus datasource. This provisioning file **does not exist
on a stock install**: create it whole:

> **File: `/etc/grafana/provisioning/datasources/prometheus.yml`**: **CREATE**

```bash
sudo tee /etc/grafana/provisioning/datasources/prometheus.yml >/dev/null <<'EOF'
# Auto-provision the Prometheus datasource at Grafana startup.
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://127.0.0.1:9090
    isDefault: true
EOF
sudo systemctl restart grafana-server
```

Confirm Grafana can actually **query** Prometheus (the link people forget to
verify). Note the datasource UID from the first call, use it in the second:

```bash
curl -s -u admin http://127.0.0.1:3000/api/datasources | grep -o '"\(name\|uid\|type\)":"[^"]*"'
curl -s -u admin 'http://127.0.0.1:3000/api/datasources/proxy/uid/<UID>/api/v1/query?query=unpoller_site_stations' | head -c 300
```

`-u admin` (no colon) makes curl prompt for the password, keeping it out of your
shell history. A `"status":"success"` with a value back means the whole pipeline
works, end to end.

---

# Chapter 4: Import the dashboards

Goal: get the UniFi-Poller dashboards showing live data.

## The one thing that will waste your evening

**Do NOT file-provision these dashboards.** The community UniFi-Poller dashboards
declare a datasource *input* (`${DS_PROMETHEUS}` inside an `__inputs` block).
Grafana's file-provisioning path does **not** process that input block, so if you
drop the JSON into `/etc/grafana/provisioning/dashboards/`, the datasource never
binds: to the panels *or* to the template variables. The symptom is maddening:
the datasource is registered and works, the metrics exist in Prometheus, yet
every panel shows "No data" and the Controller/Site dropdowns are empty. This is
why there is no dashboard JSON in this guide to copy: importing is the fix.

**Import through the Grafana UI instead**, which fulfills the datasource input:

> **Dashboards → New → Import → enter the dashboard ID → Load → select your
> Prometheus datasource → Import**

Dashboard IDs (Prometheus versions):

| ID    | Dashboard                     | Covers                    |
|-------|-------------------------------|---------------------------|
| 11311 | UniFi-Poller: Network Sites   | site-wide aggregate stats |
| 11314 | UniFi-Poller: UAP Insights    | access points             |
| 11315 | UniFi-Poller: Client Insights | per-client detail         |
| 11313 | UniFi-Poller: USG Insights    | gateway                   |
| 24943 | UniFi-Poller: USW Insights    | switch                    |

Import each, selecting your Prometheus datasource every time.

## After import

Each dashboard has **Controller** and **Site** template dropdowns at the top. Set
them to your actual values: Controller lists your controller URL; Site is often
shown as `Default (default)`. Once selected, the panels populate.

## If a panel is still blank

List exactly what your exporter emits (source of truth), then sanity-check one
metric straight from Prometheus:

```bash
curl -s http://127.0.0.1:9130/metrics | grep -o '^unpoller_[a-z_]*' | sort -u
curl -s 'http://127.0.0.1:9090/api/v1/query?query=unpoller_site_stations' | head -c 300
```

(No space after `?`; keep the whole URL in single quotes.) This unpoller schema
uses `unpoller_client_*`, `unpoller_controller_*`, `unpoller_device_*`,
`unpoller_site_*`, `unpoller_wan_*`, etc. Names like `unpoller_unifi_uap_*` do
**not** exist in this version: don't query them. Labels of note: `site_name`
(e.g. `Default (default)`) and `source` (the controller URL).

---

# Chapter 5: The kiosk (cage + hardened Chromium)

Goal: display Grafana fullscreen with the browser locked so it can **only** ever
show the dashboard: no navigation, no downloads, no Google sign-in.

## 5.1 Install the compositor and browser

`cage` is a minimal single-app Wayland compositor (far lighter than a desktop).
On Raspberry Pi OS the browser package is `chromium`:

```bash
sudo apt install -y cage chromium
```

## 5.2 The real lockdown: a Chromium managed policy

Startup flags **hide** UI but do not **restrict** what the browser can do: a
managed policy does. This is what closes the "someone keymashes to a Google login
on my wall panel" gap. The managed-policy directory is empty on a stock system,
so this is a fresh file. It must be **root-owned and not user-writable**, or the
kiosk user could edit away their own restrictions.

> **File: `/etc/chromium/policies/managed/kiosk.json`**: **CREATE** (root:root, 644)

```bash
sudo mkdir -p /etc/chromium/policies/managed
sudo tee /etc/chromium/policies/managed/kiosk.json >/dev/null <<'EOF'
{
  "URLBlocklist": ["*"],
  "URLAllowlist": ["http://localhost:3000"],
  "BrowserSignin": 0,
  "SyncDisabled": true,
  "IncognitoModeAvailability": 1,
  "DownloadRestrictions": 3,
  "DeveloperToolsAvailability": 2,
  "ExtensionInstallBlocklist": ["*"],
  "PasswordManagerEnabled": false,
  "AutofillAddressEnabled": false,
  "AutofillCreditCardEnabled": false,
  "PrintingEnabled": false,
  "DefaultGeolocationSetting": 2,
  "MetricsReportingEnabled": false,
  "SearchSuggestEnabled": false
}
EOF
sudo chown root:root /etc/chromium/policies/managed/kiosk.json
sudo chmod 644 /etc/chromium/policies/managed/kiosk.json
python3 -m json.tool /etc/chromium/policies/managed/kiosk.json > /dev/null && echo "policy JSON valid"
```

What it enforces: `URLBlocklist:["*"]` + `URLAllowlist:["http://localhost:3000"]`
means the browser **physically cannot navigate** anywhere but the dashboard;
`BrowserSignin:0` (no Google login); `DownloadRestrictions:3` (no downloads);
`DeveloperToolsAvailability:2` (no dev tools); `ExtensionInstallBlocklist:["*"]`
(no extensions). If your dashboard isn't on `localhost:3000`, edit the allowlisted
URL. **A malformed policy is silently ignored**: always re-validate the JSON
after any edit (the `python3 -m json.tool` line above).

## 5.3 The launch script

The launch flags handle *session hygiene* (no first-run wizard, no keyring
prompt, isolated profile); the policy above handles the actual lockdown. This
script is a new file.

> **File: `/usr/local/bin/unifi-dash`**: **CREATE** (then `chmod +x`)

```bash
sudo tee /usr/local/bin/unifi-dash >/dev/null <<'EOF'
#!/bin/bash
# Launches the hardened Chromium kiosk under the cage Wayland compositor,
# pointed at the local Grafana dashboard.
#
# cage -s allows VT switching (Ctrl+Alt+F2) so you can drop to a console for
# maintenance. Remove -s to fully trap the session (then your only way out is a
# reboot or SSH). The real navigation lockdown lives in the Chromium managed
# policy at /etc/chromium/policies/managed/kiosk.json.
exec cage -s -- chromium \
  --kiosk \
  --ozone-platform=wayland \
  --incognito \
  --noerrdialogs \
  --disable-infobars \
  --no-first-run \
  --disable-sync \
  --disable-features=TranslateUI \
  --password-store=basic \
  --check-for-update-interval=31536000 \
  --user-data-dir="$HOME/.kiosk-profile" \
  --app=http://localhost:3000
EOF
sudo chmod +x /usr/local/bin/unifi-dash
```

Launch it:

```bash
unifi-dash
```

It should come up fullscreen on the dashboard. Because of `cage -s`,
**Ctrl+Alt+F2** drops you to a console for maintenance (trade-off: someone at the
keyboard can reach a login prompt, still password-gated; this build accepts that
for controlled physical access).

**Verify the lockdown while it's running:** try to navigate to any external site.
You must be blocked, with no sign-in path. A silently-unenforced policy is
worse than none.

If relaunching ever prints *"opening in existing browser session"* with no
window, an orphaned Chromium is reusing the profile:

```bash
pkill chromium; pkill cage        # then relaunch
```

---

# Chapter 6: Lockdown and backup

Goal: firewall the box, contain it at the gateway, remove secrets from history,
take a known-good image.

## 6.1 Host firewall (ufw): default-deny inbound

Everything listens on loopback, so nothing should accept LAN connections. ufw
enforces that as defense in depth:

```bash
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose        # expect deny (incoming), allow (outgoing)
```

(If you later add SSH: `sudo ufw allow 22`.)

## 6.2 The gateway firewall rule (the real containment)

Host ufw cannot contain a root-level compromise: root just flushes local rules.
The real boundary is on the gateway. First give the Pi a **DHCP reservation** in
UniFi so its IP never changes and voids the rule (this build: `192.168.2.220`).

Then create two policies (**UniFi → Settings → Security → Firewall**). **Order
matters: allow above block, both above any catch-all allow.**

**Allow rule** (Pi → gateway services):
- Source: the Pi's IP only (`192.168.2.220`)
- Destination: the Gateway
- Ports: 443 (controller), 53 (DNS), 123 (NTP)
- Protocol: All (TCP for 443, UDP for 53/123)

**Block rule** (Pi → everything else internal):
- Source: the Pi's IP only (`192.168.2.220`)
- Destination: your internal networks (all data VLANs)
- Protocol: All, Port: Any

Internet egress (80/443 out, for apt) stays permitted by your existing
default-allow-to-internet; we're only blocking internal lateral movement.
**Scope the source to the Pi's single IP, never the whole VLAN**: your other
hosts live on that VLAN and blocking it would cut them off.

Verify from the Pi:

```bash
curl -kI https://192.168.1.1               # controller reachable (HTTP headers back)
ping -c 3 8.8.8.8                           # internet works (updates)
ping -c 3 -W 2 192.168.2.<another-host>     # MUST time out (lateral blocked)
```

Then confirm Grafana still shows live data: proof unpoller still reaches the
controller through the allow rule.

## 6.3 Wipe shell history

If you ran any `curl -u admin:'password'` commands, your history holds the
password in plaintext. Wipe it before imaging as your **last action** before
shutdown:

```bash
history -c
cat /dev/null > ~/.bash_history
wc -l ~/.bash_history        # expect 0
```

## 6.4 Image the SD card (from another machine, not live)

**Never image the card while the Pi is running off it**: a live,
actively-writing filesystem produces a corrupt snapshot. Also don't park the TSDB
on a cheap USB thumb drive (poor random-write IOPS, weak wear leveling; FAT32
also caps files at 4 GB). SD + retention cap + zram is fine; a USB SSD is the
durable upgrade.

Shut down cleanly:

```bash
sudo shutdown -h now
```

Move the card to another Linux machine and image it there. **Identify the card
carefully with `lsblk` (match its size), the wrong device is irreversible data
loss:**

```bash
lsblk -o NAME,SIZE,TYPE,MODEL,MOUNTPOINT /dev/sdX
sudo umount /dev/sdX*                 # if anything auto-mounted
sudo dd if=/dev/sdX bs=4M status=progress | gzip -c > ~/pi4-dashboard-$(date +%Y%m%d).img.gz
```

That `.img.gz` is your restore point. If the card dies under 24/7 writes, reflash
and you're back in minutes.

## Done

You now have a hardened, contained, always-on UniFi dashboard. Adapt the IPs,
VLANs, and threat model to your own environment.

---

# Appendix A: Diagnostic commands

```bash
# What is listening, and is it loopback? (LOCAL addr column is what matters)
sudo ss -tlnp | grep -E '3000|9090|9130'

# Prometheus target health (expect two "up")
curl -s http://127.0.0.1:9090/api/v1/targets | grep -o '"health":"[^"]*"'

# Raw metric names unpoller emits (source of truth)
curl -s http://127.0.0.1:9130/metrics | grep -o '^unpoller_[a-z_]*' | sort -u

# Single metric straight from Prometheus (no space after ?, quote the URL)
curl -s 'http://127.0.0.1:9090/api/v1/query?query=unpoller_site_stations' | head -c 300

# Grafana datasource inventory (note the uid)
curl -s -u admin http://127.0.0.1:3000/api/datasources | grep -o '"\(name\|uid\|type\)":"[^"]*"'

# Query THROUGH Grafana's proxy (proves Grafana<->Prometheus works)
curl -s -u admin 'http://127.0.0.1:3000/api/datasources/proxy/uid/<UID>/api/v1/query?query=unpoller_site_stations' | head -c 300

# Validate configs before restarting
sudo promtool check config /etc/prometheus/prometheus.yml
python3 -m json.tool /etc/chromium/policies/managed/kiosk.json

# unpoller live logs
sudo journalctl -u unpoller -f

# Firewall containment test (from the Pi)
curl -kI https://192.168.1.1                    # controller reachable
ping -c 3 8.8.8.8                                # internet (updates)
ping -c 3 -W 2 192.168.2.<other-host>            # MUST time out (lateral blocked)
```

Use `curl -u admin` **without** the password (curl prompts) to keep the Grafana
password out of `~/.bash_history`.

# Appendix B: Service / path reference

| Component     | Service name               | Bind           | Config | Action taken |
|---------------|----------------------------|----------------|--------|--------------|
| Prometheus    | `prometheus`               | 127.0.0.1:9090 | `/etc/default/prometheus` (args), `/etc/prometheus/prometheus.yml` (scrape) | EDIT args / MERGE unpoller job |
| unpoller      | `unpoller`                 | 127.0.0.1:9130 | `/etc/unpoller/up.conf` (chmod 600) | EDIT keys |
| Grafana       | `grafana-server`           | 127.0.0.1:3000 | `/etc/grafana/grafana.ini`, `/etc/grafana/provisioning/...` | EDIT http_addr / CREATE datasource |
| Kiosk         | `unifi-dash` (manual) | n/a (display)  | `/usr/local/bin/unifi-dash`, `/etc/chromium/policies/managed/kiosk.json` | CREATE both |
