# Samsung TV ad blocking (Q6DAA 75")

This setup blocks ads **at the DNS level**: the TV asks a filtering DNS server
for ad domains, and the server refuses to answer. The TV stores that DNS setting,
so blocking keeps working with no phone, computer, or Claude connected.

Everything below can be done **from your phone + TV remote** in about 10 minutes.

---

## Layer 1: Turn off Samsung's ad and tracking settings (on the TV, 2 min)

On the remote: **Settings (gear) → All Settings → General & Privacy → Terms & Privacy**
(on some firmware: **Settings → Support → Terms & Policies**)

| Setting | Set to |
|---|---|
| Viewing Information Services (ACR) | **Off** |
| Interest-Based Advertisement | **Off** |
| Voice Recognition Services | Off (optional) |
| Privacy Notice / Marketing | Disagree / Off |

Then: **Settings → General → Start Page / Smart Hub Options**
- **Autorun Smart Hub → Off**
- **Autorun Last App → On** (TV opens your last input, not the ad-filled home screen)
- **Samsung TV Plus autostart → Off** (if listed)

## Layer 2: Point the TV at an ad-blocking DNS (permanent)

### Option A: Quickest (no account): AdGuard DNS
On the TV: **Settings → General → Network → Network Status → IP Settings**
- **DNS Setting → Enter manually**
- **DNS Server: `94.140.14.14`** (secondary, if asked: `94.140.15.15`)
- **OK**, then turn the TV off and on again

This blocks common ad and tracker domains for this TV only. It costs nothing,
and nothing runs on your side.

### Option B (recommended): NextDNS with this repo's Samsung list
This lets you add the Samsung-specific domains from `samsung-tv-blocklist.txt`
and see a log of what the TV tries to reach.

1. On your phone, go to **nextdns.io** and create a free account (300k queries/month is plenty for one TV).
2. **Privacy tab → Blocklists → Add**: *AdGuard DNS filter* and *OISD*.
3. **Privacy tab → Native Tracking Protection → Add → Samsung**.
4. **Denylist tab**: add each domain from `samsung-tv-hosts.txt`.
5. **Setup tab**: copy the two **Linked IP / IPv4** DNS addresses it shows.
   Tap **"Link IP"** while on your home Wi-Fi.
6. On the TV: enter those two addresses under **DNS Setting → Enter manually** (path from Option A).
7. Check NextDNS's **Logs** tab after a few minutes. You should see the TV's blocked requests.

### Option C: The whole house (router)
Put the same DNS addresses in your router's **DHCP / DNS settings** (router app → Advanced → DNS).
Every device on the Wi-Fi gets ad blocking, and you don't have to change anything on the TV.

### Option D: Self-hosted (Pi-hole / AdGuard Home on a Raspberry Pi)
Import `samsung-tv-hosts.txt` (Pi-hole) or `samsung-tv-blocklist.txt` (AdGuard Home)
as a custom list, then set the TV's DNS to the Pi's IP address.

---

## What this does and does NOT block

| Blocked | Not blocked |
|---|---|
| Smart Hub / home-screen banner ads | **YouTube ads.** They come from the same servers as the videos, so DNS can't separate them. Use YouTube Premium or SmartTube on a streaming stick. |
| ACR viewing-data tracking | Ads inside Netflix/Hulu/Prime ad-supported plans |
| Samsung telemetry/logging | Ads burned into live TV / Samsung TV Plus streams |
| Many in-app banner ads | |

## If something breaks
- **An app won't load:** in NextDNS Logs, find the blocked domain and add it to the **Allowlist**.
- **Quick undo:** TV **DNS Setting → Obtain automatically**.
- `samsungotn.net` (firmware updates) and `samsungcloudsolution.com` (app store) are
  intentionally **not** blocked, so updates and apps keep working.
