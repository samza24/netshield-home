# BUILD PROMPT — "NetShield Home" (what to build, in behavior terms)

You are building a complete **home-network security & parental-control web app**.
This document defines ONLY what the product must do and what the user must see
on the website. Choose the internal architecture freely — any language and
framework are acceptable as long as the result is a self-contained web app that
runs locally on a home PC with no cloud services, no external accounts and no
external database. Build everything described; do not approximate.

---

## The product in one sentence

A local web console that shows every device on the home Wi-Fi/LAN, lets an
admin **cut / throttle / block internet** per device, shows **which domains each
device visits**, scans devices for **open ports and known vulnerabilities**,
watches the Wi-Fi for **threats (evil twin, open networks)**, and produces
**alerts and reports** — all running on one PC, fully offline-capable.

## How the user runs it (must work like this)

- Installed on a PC on the home network. Windows is primary (requires the
  Npcap packet driver + running "as Administrator" — state this clearly in the
  README and in the app itself); Linux/macOS works when run as root.
- **First launch**: the app creates an admin account, prints the random
  password ONCE in the terminal, and forces a password change at first login.
  A setup script also exists so the user can choose the password up front.
- **If not run with admin rights the app still opens and works** in "degraded
  mode": it shows a clear banner ("Packet capture unavailable — showing
  degraded discovery"), still finds devices (via the operating system's own
  network table and ping sweep), and disables ONLY the features that truly need
  packet capture (port scanning, cut/throttle/block, full DNS history, WiFi
  scanning). It must never crash or refuse to start.
- The **sidebar always shows the app's version number** so the user can confirm
  which build is running (after an update, if the version hasn't changed, an
  old process is still running — the app should also refuse to start twice on
  the same port and tell the user how to stop the old instance).
- **There is NO demo or simulation mode and no simulated data anywhere.**
  Everything shown in the app comes from the real network. (If an earlier
  build of the app left simulated devices in the database, the app removes
  those known fake MACs from the registry on startup.)

## Global layout (every page)

Left sidebar with: **Dashboard, Devices, WiFi, Traffic/History, Alerts,
Reports, Activity Log (admin only), Settings**, plus the logged-in user, their
role, the app version, and Sign out. Any top banner (privileges / degraded) sits above the page content.

---

## DASHBOARD — what the user sees

- Stat cards: **total devices**, **devices online now**, **active alerts**,
  **internet status** (up/down + latency + DNS check, from this PC to the
  internet).
- **Gateway card**: the router's IP, MAC, vendor, and which interface it is on
  (e.g. Wi-Fi) — the router is protected and never controlled; state that.
- **Top domains today** list.
- **Recent port scans** table (device, time, status).
- **Recent activity** feed.
- **Network traffic last 7 days** chart.
- Live updates: when a device joins/leaves or an alert fires, a small toast
  notification appears on any open page without a manual refresh.

## DEVICES — what the user sees

- A **Scan now** button plus an automatic background scan. The page then lists
  every device on the network: **device name**, MAC address, vendor, OS guess,
  online/offline, group, control state. Devices with **randomised/private MACs**
  are flagged with a distinct badge (never shown with a made-up vendor).
- **Device names are automatic**: the app resolves each device's name in the
  background (Windows-style NetBIOS names, then Apple/Android mDNS names, then
  reverse-DNS via the router — in that order) and stores it, so the list shows
  "Family-PC", "Mom-iPhone", "LivingRoom-TV", etc. — not bare IPs. Names appear
  on the device list, device detail page, traffic/history pages and reports,
  and open pages update live when a name resolves. A manually-set nickname
  always wins over the resolved name. Resolution must be gentle (small
  timeouts, a few devices at a time, retry failed lookups later, never flood
  the LAN).
- After a scan, a **detection report line** shows: which network was chosen,
  how many hosts were found by ARP broadcast vs the OS neighbour table vs ping
  sweep, and how many were skipped (the gateway, this PC itself, unreadable
  MACs). The user should always be able to see that the scanner is finding
  things.
- **Topology diagram** (drawn inline, no external library): router at the
  centre, devices radiating out, connecting lines coloured red (cut), orange
  (throttled), grey (normal), dashed when offline.
- **Groups** (Kids, Guests, IoT, Trusted by default, fully editable): each
  group carries default blocked categories, an optional speed limit, and an
  optional bedtime window; every member inherits them.
- **NetCut-style one-click control** (admin): every row has a **Cut** button
  (and **Restore** when already cut); cut rows are tinted red. The toolbar has
  **Cut all** and **Restore all** (with a confirmation) to cut or restore the
  whole network in one click. Cuts persist — a device that reconnects or
  changes IP is cut again automatically — and every cut/restore is written to
  the activity log.

### Device detail page

- **Identity**: hostname, current IP, MAC, vendor, OS guess, first/last seen;
  editable nickname and group assignment.
- **Control panel** (admin):
  - Buttons **Cut** (stop all internet), **Throttle** (enter kbps), **Restore**.
  - When a control session is active, live counters: packets seen / forwarded /
    dropped, DNS queries logged / blocked, connections blocked at IP level,
    encrypted-DNS connections blocked, plus the interface and an
    **effectiveness** status (warming / effective / ineffective) with a hint if
    the session is seeing no traffic at all.
  - **Category blocking**: checkboxes for WhatsApp, YouTube, Facebook/Instagram,
    X/Twitter, TikTok, Spotify, Netflix, Gaming platforms, Reddit, Adult
    content — plus an Apply button.
    - **Behavior that must hold**: checking a category blocks ONLY that
      category's sites; everything else keeps working. Blocking YouTube must
      actually stop YouTube **even if the device already has YouTube cached in
      its DNS, or uses the browser's built-in secure/encrypted DNS** — the app
      must cut connections to the blocked sites' IP addresses themselves, and
      block known encrypted-DNS servers while any block is active so the device
      can't bypass.
- **Port scan section** (admin): a "Scan common ports" button; results appear
  as a table/panels with risk levels (None/Low/Medium/High/Critical), known
  CVE references and **plain-language fixes** ("Disable Telnet", "Replace FTP
  with SFTP"). Re-scanning replaces old findings and alerts, never duplicates
  them.
- **Bandwidth charts**: daily (last 7 days) and weekly (last 8 weeks), drawn
  inline.
- **Top 30 domains** for this device.
- **Query history table** for this device (domain, first seen, last seen,
  count) + Export CSV button.
- A note stating: *history is captured automatically while the device is
  online — there is no need to cut or disconnect the device to see its
  history.*

## WIFI — what the user sees

- **WiFi gateway card**: the router's IP, MAC, vendor, interface name — with
  the note that this is the device all traffic passes through to reach the
  internet, and that the app protects (never controls) it.
- **Scan button** (admin) → table of every access point, **one row per BSSID**
  (the same network name broadcast by two access points appears as two rows),
  with channel, band, signal strength, encryption. Open/WEP networks are
  highlighted as insecure.
- **Wireless IDS findings**: "possible evil twin" (same network name from more
  than one access point) and "insecure network" warnings. Each distinct finding
  fires once (de-duplicated) and creates an alert.
- **RF channel recommendations**: the least-congested channel for 2.4 GHz
  (only channels 1/6/11 considered, adjacent-channel congestion penalised) and
  for 5 GHz.
- On platforms without WiFi scanning, a clear "unsupported on this platform"
  message — never a crash.

## TRAFFIC / HISTORY — what the user sees

- **DNS capture status box**: is capture running, which mode (passive vs FULL
  relay), queries seen, domains recorded, history rows, any errors, how many
  devices are currently being relayed, and a warning for any session not
  actually seeing traffic. Updates live.
- **Active sessions table**: every device with an active session — state (cut /
  throttled / blocking), speed limit, which categories are blocked (as badges),
  packet counters, DNS logged/blocked, and a Restore button.
- **Schedule rules ("bedtime mode")**: create a rule targeting a device or a
  group with start/end time and optional days of week; two modes:
  *block specific categories* or *block everything except an allowlist*.
  Rules are applied automatically within about a minute; enable/disable/delete.
- **Top domains leaderboard** with tabs Today / 7 days / 30 days and a
  per-device filter. **Real domain names are always shown in plain text**
  (e.g. `youtube.com`) — category badges are tags next to the domain, never a
  replacement.
- **Full history table**: search by domain, filter by device, paginated,
  export to CSV.
- A prominent note: *this shows which domains devices queried — not search
  terms, usernames, or page content (that data is encrypted and out of scope).*

## ALERTS — what the user sees

- List of alerts with severity chips (info/low/medium/high/critical), type,
  device, message, time; filter by severity and type; **acknowledge** and
  **clear all** (admin); a live count badge in the sidebar.
- Alerts fire for: new device joined, open high/critical-risk port found,
  evil-twin / open-network detected, per-device daily data-usage threshold
  breached.

## REPORTS — what the user sees

- **Weekly report**: preview tables (top devices by bandwidth, top domains,
  alerts in period) with **Download CSV** (must always work, no extra
  installs) and **Download PDF** (works when an optional component is
  installed; otherwise a friendly message explains how to enable it).
- **Per-device domain history CSV** export.

## ACTIVITY LOG (admin only) — what the user sees

- Every admin action with username + timestamp: logins/logouts, category
  blocks and unblocks (naming the category and device), cut/throttle/restore,
  user creation/role change/password reset/deletion, blocklist refresh,
  port scans, WiFi findings. Filter by user, date range, and text.

## SETTINGS — what the user sees

- **Privileges & access**: shows whether the app is running as
  Administrator/root, whether Npcap is installed, and whether full features
  are enabled; a **"Restart as Administrator"** button (Windows) that relaunches
  the app elevated via the UAC prompt; on Linux the app tells the user to run
  it with sudo.
- **Detection diagnostics**: chosen network, gateway (IP + MAC + vendor),
  last scan's per-method counts, devices in the database, DNS capture state.
- **DNS history capture**: a toggle **"Full capture — ARP-spoof ALL devices and
  record every DNS query"** with a plain-language explanation: when ON, the app
  transparently relays every device's traffic and records each device's domain
  queries into history; it shows how many devices are currently relayed and
  warns that the PC must stay running (traffic is restored automatically when
  the app stops).
- **Category domain lists**: view/edit the domain list of each curated
  category (one domain per line), reset to defaults.
- **Adult-content blocklist**: last-fetched time, domain count, source, and a
  **Refresh now** button; explains it is fetched live from the StevenBlack
  hosts project and cached locally (works offline).
- **Notifications** (off by default): generic webhook URL, Discord webhook,
  Telegram bot token + chat id; toggles for which events notify (new device,
  wireless threat, data threshold); a "Send test" button.
- **Behaviour**: device scan interval (seconds), history retention (days),
  per-device daily data-alert threshold (MB).
- **User management** (admin): create users (temporary password shown once,
  must change at first login), change roles, reset passwords, delete users;
  with protections (cannot delete or demote yourself, cannot delete the last
  admin).

---

## Behavior rules that MUST hold (plain language)

1. **Roles**: only admins can manage users, view the activity log, run port
   scans, cut/throttle/block, create schedule rules, trigger WiFi scans, change
   settings, acknowledge alerts. Standard users can only VIEW the dashboard,
   devices, reports and history. Any attempt by a standard user shows a clear
   "restricted to administrators" message.
2. **Hard safety**: the app must NEVER scan, cut, throttle, or block the
   router (gateway), the PC it runs on, or anything outside the home network.
   Such attempts are refused with an error and logged. Enforce this at every
   point in code — it is a hard rule, not a guideline.
3. **Cut** = all internet for that device stops. **Throttle** = speed is
   limited to the chosen kbps. **Category block** = only the checked
   categories are blocked; all other sites keep working.
4. **Blocks must survive**: cached DNS on the device, the browser's encrypted
   DNS, and already-open tabs (open connections are actively killed).
5. **Everything updates live** without page refresh: devices appearing/
   disappearing, new alerts, control-state changes, scan completions.
6. **Graceful degradation**: no admin rights → banner + reduced features, app
   still fully usable for what remains.
7. **Offline-safe**: all fetched lists are cached locally with timestamps; the
   app works with no internet.
8. **Passwords**: never stored or shown in plaintext; forced change on first
   login; sessions survive app restarts.

## Honest limitations to state in the UI and README (never oversell)

- It sees **which domains** devices visit (from DNS), **not** what they typed
  into a search box or the specific pages they viewed (that content is
  encrypted).
- The vulnerability database is **advice only** — the app never exploits
  anything.
- **IPv6 traffic is not controlled**; for 100% blocking, IPv6 should be
  disabled on the router/device. State this.
- If a device uses an encrypted-DNS provider not on the app's known list, or
  its own VPN, blocking can be bypassed — the live counters on the device page
  show whether a device's traffic is actually being seen, so this is never
  silent.

## What "done" looks like (user-visible acceptance checks)

1. Fresh install → first-run password printed once → forced change → login →
   sidebar with version number.
2. Within seconds of opening Devices, the user's own network devices appear
   (on a real network: dozens of hosts).
3. Clicking **Scan now** refreshes the list and shows the detection report.
3b. Device **names** appear on the list within a minute or two of discovery
   (often after the first background pass); a nickname set by the user
   overrides them everywhere.
3c. One click on a row's **Cut** button cuts that device; **Cut all** cuts
   every device; **Restore all** brings them all back; cut rows are tinted
   red and the activity log records each action.
4. **Cut** a device → that device has no internet. **Restore** → internet back.
5. **Throttle** a device → its speed drops.
6. **Block YouTube** on a phone → YouTube stops loading even though the phone
   was just using it; other sites still load; unblock → YouTube works again.
7. The device's **query history** grows as it browses — no disconnecting
   needed; full-capture mode records every device's domains.
8. Port scan on a device → risk levels + CVEs + plain-language fixes shown;
   High/Critical results create alerts; re-scan replaces, not duplicates.
9. WiFi scan shows an evil-twin finding when two access points share a name.
10. Weekly CSV downloads; activity log records admin actions; a standard user
    is locked out of admin actions with a clear message.
11. Upgrading the files and restarting changes the version in the sidebar (so
    the user can always confirm the new build is live).
12. Works with one dependency-install step on Windows (with the Npcap +
    Administrator note) and on Linux; no cloud, no accounts, no external
    database.
