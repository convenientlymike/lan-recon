# Sample assessment report (synthetic)

> A **fabricated** example of the client-facing report an assessment produces, so you
> can see the end deliverable. The business, its network and every finding were
> invented for this example: addresses are RFC 5737 documentation IPs
> (`198.51.100.0/24` inside, `203.0.113.0/24` outside), names are placeholders, and
> the findings are drawn from the repo's own
> [vulnerability-class catalogue](../research/soho-smb-vulnerability-classes.md). It
> describes the same synthetic network as [`sample-inventory.md`](sample-inventory.md)
> and is not a real client or network. Real reports are confidential and delivered
> only to named recipients.

---

# Network Security Assessment — Example Business LLC

**Prepared by:** <practice> · **Window:** 2026-02-10 → 2026-02-11 ·
**Classification:** Confidential — Example Business LLC only

## 1. Executive summary

We assessed your office network (a 14-device small-office network) over two days
using read-only discovery, plus a read-only check of what your internet connection
exposes. **Overall your network is in fair shape, with one critical exposure to close
today.** Nothing else answers from the internet, and your shared files live on one
file server instead of being scattered across PCs.

The things that matter most, in order:

1. **One office PC's remote desktop is reachable from the internet.** This is the
   most common way ransomware gets into small businesses, and automated scanners
   sweep the whole internet for it around the clock. Closing it is one router
   setting.
2. **Your camera, TV and thermostat share the network with your business
   computers.** A hacked camera could reach the file server that holds your files.
   This is also a free setting change.
3. **There's one always-on device nobody could identify.** It should be physically
   tracked down and accounted for.
4. **The printer's admin page has no password** — a quick fix.

**Do first:** delete the remote-desktop port-forward on your router today. If someone
needs to reach their PC from home, we'll set up a VPN for it instead.

## 2. Scope & method

- **In scope:** the office LAN (`198.51.100.0/24`) and your internet address
  (`203.0.113.24`). **Out of scope:** your internet provider's equipment, and any
  login attempt.
- **Activity level:** read-only discovery inside; a read-only connection check of
  your internet address from outside. No logins, no changes, no disruption.
- **Method:** read-only host discovery + service fingerprinting, plus an external
  exposure check from an outside vantage, evidence-graded
  (VERIFIED / INFERRED / UNKNOWN).
- **Honest limits:** read-only probing appears in logs but changes nothing; the
  external check saw your address from one outside vantage at one point in time;
  which PC receives the forwarded remote-desktop port is inferred until your router's
  forwarding page confirms it; a few device *types* are inferred from vendor +
  behavior, not positively confirmed.

## 3. Asset inventory

14 devices discovered. Highlights (full inventory in
[`sample-inventory.md`](sample-inventory.md)):

| IP | Device | Vendor | Key services | Confidence |
|---|---|---|---|---|
| 198.51.100.1 | Router / Wi-Fi gateway | (gateway vendor) | DNS + admin page | VERIFIED |
| 198.51.100.10 | File server (NAS) | (NAS vendor) | SMB (445) + admin page | VERIFIED |
| 198.51.100.23 | Windows PC (`EXAMPLE-PC03`) | Intel | SMB (445), **Remote Desktop (3389)** | VERIFIED |
| 198.51.100.40 | Network printer | (printer vendor) | web admin + print | VERIFIED |
| 198.51.100.61 | IP camera | (camera vendor) | video stream (RTSP) | INFERRED |
| 198.51.100.90 | **Unidentified device** | (private OUI) | none (all closed) | UNKNOWN |

## 4. Findings

### [Critical] F-1 · An office PC's remote desktop is open to the internet
- **Affected:** your internet address `203.0.113.24`, port 3389 → most likely
  `198.51.100.23` (`EXAMPLE-PC03`).
- **Evidence:** remote desktop answered on your internet address from an outside
  vantage — **VERIFIED**. That it lands on `EXAMPLE-PC03` is **INFERRED**: it's the
  only PC listening on 3389, and your router's port-forwarding page will confirm it.
- **Business impact:** internet-facing remote desktop is the single most common way
  ransomware gets into small businesses. Automated scanners find it and try
  passwords around the clock; one weak or reused password is enough to get in.
- **Remediation:** delete the port-forward on the router (and turn off UPnP if it
  created the rule); if someone needs remote access, give them a VPN instead; turn
  on multi-factor sign-in for remote logins. **Effort: low (a setting) — do it today.**

### [Medium] F-2 · Smart devices share the network with business computers
- **Affected:** the whole network (a camera, a smart TV and a thermostat alongside
  the PCs and the file server).
- **Evidence:** one flat network, no guest or IoT network in use — **VERIFIED**. The
  exact device types are **INFERRED** from vendor + port pattern, which doesn't
  change the fix.
- **Business impact:** cameras and smart-home gear are the least-updated devices on
  most networks. On a flat network, one compromised camera can reach your file
  server directly.
- **Remediation:** turn on your router's guest/IoT network and move the camera, TV
  and thermostat onto it. **Effort: low (a setting).**

### [Medium] F-3 · An always-on device nobody could identify
- **Affected:** `198.51.100.90`.
- **Evidence:** live at every sweep, but its maker's ID is private and every probed
  port was closed — **UNKNOWN**.
- **Business impact:** a device nobody can account for is a gap by definition. It
  may well be harmless, but right now nobody can say what it is.
- **Remediation:** match its hardware (MAC) address to a device on-site — your
  router's client list shows it; remove or isolate it if nobody claims it.
  **Effort: low.**

### [Low] F-4 · Printer admin page opens without a password
- **Affected:** `198.51.100.40` (`PRN-01`).
- **Evidence:** the printer's web admin page loaded without asking for a password
  (viewed only; nothing changed) — **VERIFIED**.
- **Business impact:** anyone on the network can change the printer's settings, and
  printers are common footholds (old firmware, stored scan-to-email logins).
- **Remediation:** set an admin password, update the firmware, and turn off print
  protocols you don't use. **Effort: low.**

## 5. Positive observations

- ✅ **Nothing else answers from the internet** — no exposed file sharing, databases
  or admin pages. Once F-1 is closed, your outside view is clean.
- ✅ **Shared files live on one file server**, not scattered across PCs — so backups
  and access control have one place to get right.

## 6. Remediation roadmap

| # | Action | Finding | Effort | Priority |
|---|---|---|---|---|
| 1 | Delete the remote-desktop port-forward; VPN for remote work | F-1 | Low | **First** |
| 2 | Enable guest/IoT network; move the smart devices onto it | F-2 | Low | **First** |
| 3 | Set an admin password + update firmware on the printer | F-4 | Low | Quick win |
| 4 | Physically identify the unknown device | F-3 | Low | Soon |

## 7. Re-test

After you've made the changes, I'll re-check each item and confirm it's closed.

| Finding | Fix applied | Re-test | Status |
|---|---|---|---|
| F-1 | Port-forward deleted, UPnP off | 3389 no longer answers from outside | **Verified-Closed** |
| F-2 | Guest network enabled, devices moved | pending | Open |

---

*Delivered only to the named recipients. Raw evidence retained per our agreement and
available on request. Generated with the [lan-recon](https://github.com/convenientlymike/lan-recon)
methodology + toolkit.*
