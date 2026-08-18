# 🛡️ NetShield Home

**A self-hosted network security & parental-control console for your home Wi-Fi.**

Discover every device on your network, cut / throttle / block them with one
click, see what domains each device visits, scan for open ports and known
vulnerabilities, watch for Wi-Fi attacks — all running locally on your own PC,
no cloud, no accounts, no external database.

> ⚠️ **This app must run on a PC inside your home network.** GitHub hosts the
> *source code*; the app itself runs on your Windows/Linux/macOS machine. To
> open the dashboard from your phone: use the same Wi-Fi (`http://<PC-IP>:5000`)
> or a mesh VPN like Tailscale from anywhere. (GitHub Pages cannot run this —
> it's a live server app, not a static site.)

---

## ✨ Features

### Devices & control
- **Automatic device discovery** — ARP broadcast + OS neighbour table + ping sweep; works on any router's subnet, detects the gateway, picks the right interface (Wi-Fi/Ethernet/VPN-proof)
- **Automatic device names** — NetBIOS → mDNS → reverse-DNS, resolved in the background, shown everywhere
- **NetCut-style one-click control** — per-device **Cut / Restore**, **Cut all / Restore all**, red tint for cut devices; cuts persist across reconnects
- **Per-device controls** — throttle (kbps), category block, **safe mode** (allowlist-only internet), **daily data cap** (auto-throttle), **internet window** (allowed hours), **Wake-on-LAN**, bypass mode
- **Interactive topology** — drag devices, zoom, double-click to open, live control-state edges

### Blocking that actually works
- **DNS blocking** (black-hole responses) + **IP blocking** (learned + eagerly resolved, cached-DNS proof) + **SNI blocking** (sees the hostname in HTTPS handshakes — defeats encrypted DNS) + **QUIC/HTTP3 blocking** (closes the browser bypass) + **DoH/DoT blocking** (forces plain DNS)
- **Network-wide blocking** — block a category once and it applies to every device, including devices that join later
- **DNS bypass** — reach domains your router/ISP firewall blocks, answered via a public resolver
- Curated categories (YouTube, TikTok, Netflix, Gaming, Adult…) + **runtime-fetched StevenBlack adult list** (daily refresh, offline cache)

### Visibility & history
- **Per-device DNS history** — live capture with no disconnects (per-device or full-network ARP relay), hourly rollups, top-domains leaderboard, searchable/paginated history, CSV/PDF reports
- **Per-day data usage** — up/down/total per device, 7-day & weekly charts, live speed
- **Live DNS feed**, **traffic matrix** (who talks to whom), **top servers contacted**, **screen-time by category**, **today's DNS heatmap**

### Security (XDR)
- **Port scanning** with 5-level risk scoring + **static vulnerability advisories** (EternalBlue, BlueKeep, Heartbleed…) + plain-language fixes
- **WiFi scanning** (one row per BSSID), **evil-twin / open-network detection**, **WiFi security audit** (score /100 per network), **RF channel optimizer**
- **Intrusion guards** — ARP-spoofing, deauth, port-scan, ICMP-flood, DNS-tunnel detection (alerts + activity log)
- **Account security audit** — flags dictionary-weak passwords on your own console accounts
- **Network toolbelt** (Tools page) — dig, whois/RDAP, traceroute, ifconfig, route, live packet capture + **.pcap export (open in Wireshark)**

### Admin & convenience
- Multi-user with roles (admin / standard), PBKDF2-SHA256 passwords, forced first-login password change
- Activity log of every admin action, filterable
- Alerts + **notifications** (webhook, Discord, Telegram — optional)
- **Interactive topology**, light/dark theme, DB & JSON backups, speed test
- **Automatic network-change reset** — connect to a different Wi-Fi/router and old devices/history are wiped, the new network is scanned fresh
- Real-time updates via Socket.IO (device join/leave, alerts, control changes)

---

## 🖥️ Requirements

- **Python 3.11+**
- **Windows:** [Npcap](https://npcap.com) + run **as Administrator**
- **Linux/macOS:** run as **root** (Linux WiFi scanning also needs `nmcli`)

Without privileges the app **still runs in degraded mode**: discovery via the
OS ARP table + ping sweep, with a clear banner; packet features (port scans,
cut/throttle/block, DNS history, WiFi scan) are disabled until you run it
elevated.

---

## 🚀 Quick start

```bash
# 1. clone
git clone https://github.com/<your-username>/netshield-home.git
cd netshield-home

# 2. virtualenv + dependencies
python -m venv venv
# Windows: venv\Scripts\activate      Linux/macOS: source venv/bin/activate
pip install -r requirements.txt

# 3. (optional) PDF reports
pip install reportlab

# 4. initialise the database + admin account
python create_db.py              # prompts for username/password
# or: python create_db.py --auto

# 5. run (Administrator / root)
python run.py                    # http://localhost:5000
```

**First run without `create_db.py`:** an `admin` account is auto-created with
a random password printed **once** to the console, and a password change is
forced at first login.

### Demo-free, real data only

There is **no demo/simulation mode** — everything shown comes from your
network. If an older build left simulated devices in the database, they are
purged automatically on startup.

---

## 📱 Using it from your phone / other devices

- **At home:** open `http://<PC-IP>:5000` (find the IP with `ipconfig` /
  `ip a`). Allow port 5000 through Windows Firewall once:
  ```
  netsh advfirewall firewall add rule name="NetShield" dir=in action=allow protocol=TCP localport=5000
  ```
- **From anywhere:** install **Tailscale** (free) on the PC and your devices,
  then open `http://<PC-Tailscale-IP>:5000`. Recommended over opening ports.

---

## 🔒 Safety model (hard-enforced)

Every control-plane action (port scan, ARP spoof, cut, throttle, block) must
pass a **single shared safety gate** before touching the wire:

- target must be **inside the detected local subnet**,
- must **not be the gateway** (the router is never touched),
- must **not be this host itself**,

plus network/broadcast/multicast exclusions. Violations are rejected and
logged — enforced in code at every entry point, including the scheduler.

## 📖 Honest scope boundaries

- **DNS-level visibility only** — this console shows which domains devices
  query, **not** search terms or page content (encrypted HTTPS, out of scope).
  Nothing is inferred.
- **Advisory-only vulnerability data** — NetShield never exploits anything.
- **IPv6 traffic is not intercepted** — disable IPv6 on the router/device for
  100% blocking coverage.
- **No attack/cracking tooling** — no WPA handshake capture, no password
  brute-forcing. It defends; it doesn't attack.

---

## 📁 Project structure

```
netshield-home/
├── run.py                  # entrypoint (port guard, --elevate, startup banner)
├── create_db.py            # database init + first admin
├── config.py               # subnet/gateway detection, intervals, secret key
├── requirements.txt
├── README.md
└── netshield/
    ├── __init__.py         # app factory, background threads, network-change reset
    ├── extensions.py       # db / login / socketio
    ├── safety.py           # ★ the shared safety gate
    ├── security.py         # PBKDF2 hashing, roles
    ├── audit.py            # activity log
    ├── models/models.py    # SQLAlchemy schema
    ├── services/           # framework-agnostic logic
    │   ├── network_scanner.py    # multi-method discovery + gateway resolution
    │   ├── traffic_control.py    # unified cut/throttle/block/monitor sessions
    │   ├── tls_sni.py            # SNI extraction (HTTPS hostname blocking)
    │   ├── dns_categories.py     # categories + StevenBlack runtime fetch
    │   ├── history.py            # DNS logging, rollups, leaderboards
    │   ├── bandwidth.py          # per-device usage sampling
    │   ├── port_scanner.py       # TCP-connect scan + risk scoring
    │   ├── vulnerability_db.py   # static advisory table (read-only)
    │   ├── wireless_ids.py       # WiFi scan + evil-twin/open detection + audit
    │   ├── rf_optimizer.py       # channel congestion scoring
    │   ├── hostname_resolver.py  # NetBIOS/mDNS/rDNS + DNS bypass resolver
    │   ├── mac_intel.py          # OUI lookup + normalize_mac
    │   ├── guard.py              # ARP-spoof/deauth/scan/ICMP/DNS-tunnel guards
    │   ├── net_tools.py          # dig/whois/traceroute/pcap/heatmap helpers
    │   ├── account_audit.py      # weak-password audit
    │   ├── scheduler.py          # bedtime rules + kill-switch timer
    │   ├── alerts_dispatch.py    # alerts + webhook/Discord/Telegram
    │   ├── privileges.py         # admin check + Windows self-elevation
    │   └── reports.py            # CSV (stdlib) + PDF (reportlab)
    ├── blueprints/          # auth, dashboard, devices, wifi, traffic, alerts,
    │                        # reports, activity_logs, users, settings, tools
    ├── templates/           # Jinja2 (interactive SVG topology, charts)
    └── static/              # style.css, app.js (Socket.IO client)
```

---

## ⚙️ Environment variables

| Variable | Purpose |
|---|---|
| `NETSHIELD_HOST` / `NETSHIELD_PORT` | bind address / port (default `0.0.0.0:5000`) |
| `NETSHIELD_SUBNET` | override detected subnet, e.g. `192.168.1.0/24` |
| `NETSHIELD_GATEWAY` | override gateway IP detection |
| `NETSHIELD_DEBUG=1` | Flask debug mode |

---

## ❓ Troubleshooting

| Symptom | Fix |
|---|---|
| "Packet capture unavailable" banner | Install Npcap (Windows) / run as root (Linux/macOS), restart. App keeps working degraded meanwhile. |
| Devices empty after update | Close the old process first (`netstat -ano \| findstr :5000` → `taskkill /F /PID …`); the sidebar version tells you which build is live. |
| No DNS history | Turn on **Settings → DNS history capture → Full capture** (or per-device capture); the Traffic page status box shows live counters. |
| Blocked site still loads | Update to the latest build — SNI + QUIC + IP + DoH blocking close every browser bypass. IPv6 must be disabled for 100% coverage. |
| Port already in use at startup | An old instance is running; `run.py` tells you how to stop it. |
| Empty history on a new router | Expected: connecting to a different Wi-Fi resets network data automatically (that's a feature). |

---

## 🤝 Contributing

1. Fork the repo, create a feature branch.
2. Keep the safety gate intact — any new control-plane entry point **must**
   validate targets through `netshield/safety.py`.
3. Add/adjust tests in the style of the existing acceptance checks.
4. Open a pull request.

## 📄 License

[MIT](LICENSE) — free to use and modify. **Use responsibly:** this tool is for
protecting networks you own. The authors are not liable for misuse.
