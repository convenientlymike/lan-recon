# Sample inventory (synthetic)

> A **fabricated** example inventory showing what `lan-recon.sh` produces, so you can
> see the output quality before running it. The network was invented for this
> example: every IP is in the RFC 5737 documentation range (`198.51.100.0/24`), every
> device name is a placeholder, and vendors are either common NIC makers or generic
> labels — this is not a real network.

# LAN Inventory — 198.51.100.0/24

- **Assessed:** 2026-02-10 (example)
- **Probe source:** on-site jump host
- **Live hosts:** 14
- **Method:** read-only (ping · ARP · TCP connect-probe · banner · mDNS · OUI)

## Inventory (evidence-graded)

| IP | Device | Vendor (OUI) | Open ports / services | Name | Band |
|---|---|---|---|---|---|
| 198.51.100.1 | Router / Wi-Fi gateway | (gateway vendor) | 53 (DNS resolver), 443 (admin UI) | — | 🟢 VERIFIED |
| 198.51.100.10 | NAS / file server | (NAS vendor) | 139, **445 (SMB)**, 443 (admin UI) | `EXAMPLE-NAS` | 🟢 VERIFIED |
| 198.51.100.21 | Windows workstation | Intel | 135, 139, **445 (SMB)** | `EXAMPLE-PC01` | 🟢 VERIFIED |
| 198.51.100.22 | Windows workstation | Intel | 135, 139, 445 | `EXAMPLE-PC02` | 🟢 VERIFIED |
| 198.51.100.23 | Windows workstation | Intel | 135, 139, 445, **3389 (RDP)** | `EXAMPLE-PC03` | 🟢 VERIFIED |
| 198.51.100.24 | Windows PC (firewalled) | Intel | none (filtered, TTL 128) | — | 🟡 INFERRED |
| 198.51.100.30 | macOS host | Apple | none open; mDNS `_companion-link` | `example-mac` | 🟢 VERIFIED |
| 198.51.100.40 | Network printer / MFP | (printer vendor) | 80, 443, 631, **9100** | `PRN-01` | 🟢 VERIFIED |
| 198.51.100.51 | VoIP desk phone | (phone vendor) | 80 (web UI), 5060 (SIP) | — | 🟢 VERIFIED |
| 198.51.100.52 | VoIP desk phone | (phone vendor) | 80 (web UI), 5060 (SIP) | — | 🟢 VERIFIED |
| 198.51.100.60 | Smart TV / Cast receiver | (TV vendor) | 8009 (Cast) | — | 🟡 INFERRED |
| 198.51.100.61 | IP camera | (camera vendor) | 80, 554 (RTSP) | — | 🟡 INFERRED |
| 198.51.100.62 | Smart thermostat | (thermostat vendor) | none (cloud-tethered) | — | 🟡 INFERRED |
| 198.51.100.90 | **Unidentifiable device** | (private OUI) | none (TTL 64, all closed) | — | ⚪ UNKNOWN |

**Overall confidence:** 9 / 14 VERIFIED (a banner, an mDNS advertisement, or a
NetBIOS name pinned them). The 4 INFERRED hosts rest on indirect signal only — MAC
vendor, TTL, or a port pattern with no confirming banner. `198.51.100.90` is genuinely
UNKNOWN — live, but a private OUI and a fully-closed surface leave no way to identify
it from the wire.

## How to read this

- 🟢 **VERIFIED** — a byproduct proved it (a service banner, an mDNS advertisement,
  a NetBIOS name).
- 🟡 **INFERRED** — reasoned from indirect signal (MAC vendor, TTL, port pattern).
  Vendor is solid; exact device class is a reasoned inference.
- ⚪ **UNKNOWN** — live but not identifiable from the wire. Honestly flagged, not
  guessed — this is exactly the device an assessor would recommend **physically
  identifying**.

This raw inventory is the *working record*. In a client engagement it's promoted to
a report (see [`../templates/assessment-report.md`](../templates/assessment-report.md))
with each device's exposure assessed and ranked by business risk.
[`sample-report.md`](sample-report.md) carries this same synthetic network through to
that report.
