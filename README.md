# Amazon Echo Dot (3rd Gen): a 2026 network-traffic snapshot

*A traffic-analysis writeup — **not** a vulnerability disclosure. No security flaw was found, nothing was broken, and no code was run on the device. It is a clean, reproducible snapshot of how a 2026-firmware Echo Dot behaves on the network — useful mainly because almost every public Echo teardown predates the move to encrypted updates.*

> **Scope & honesty.** Everything here was captured from a single consumer device the author owns, on their own network. Device-identifying values (serial/DSN and full MAC) are redacted. This is "here is what it does," not "here is how to break it."

> **AI disclosure.** This document was drafted with the assistance of an AI model (Anthropic's Claude). The investigation, the packet captures, and all measurements were performed and verified by the author; the AI was used to organize the findings and write the prose. Review it as AI-assisted writing.

---

## The device under test

An Amazon Echo Dot (3rd generation), model `C78MP8`, running a firmware build current as of December 2026. The silicon and OS are well documented from prior teardowns:

- **SoC:** MediaTek MT8516B — a 64-bit quad-core ARM Cortex-A35 designed for voice-assistant devices.
- **Storage:** 8 GB Samsung eMMC, holding two copies of the system (A/B).
- **OS:** Fire OS, a customized Android 7.1.2 (Nougat). System partition is `ext4`, unencrypted but integrity-protected by dm-verity.
- **Debug:** USB and UART exposed as test points on the PCB; bootloader is locked.

## Method

A switched Wi-Fi network hides one client's traffic from another, so the device was funneled through a machine acting as its gateway:

1. A Windows PC took internet over **Ethernet** from the home router (a Telmex ZTE ZXHN F670L, GPON).
2. Windows **Mobile Hotspot** re-shared that connection over Wi-Fi, creating a virtual adapter at `192.168.137.1`.
3. The Echo was re-joined to that hotspot, so *all* of its traffic transited the PC.
4. Wireshark captured on the virtual adapter with a MAC-scoped filter: `ether host dc:54:d7:xx:xx:xx` (Amazon Technologies OUI).

This yields a full, device-isolated capture without touching the hardware, and it survives the device's DHCP lease changing, because the filter keys on the MAC rather than the IP.

## Finding 1 — The DHCP handshake leaks a hardware fingerprint

Before any encryption is set up, the first broadcast — the DHCP Discover — carries a vendor/class string in cleartext:

```
# DHCP Discover, client -> broadcast (cleartext)
Src MAC: dc:54:d7:xx:xx:xx  (AmazonTechno, redacted)
Vendor:  dhcpc d-6.8.2 : Linux-4.4.22+ : armv7l : MT8...
```

From one unencrypted packet you learn the kernel (`Linux 4.4.22`), the CPU architecture (`armv7l`), and the MediaTek SoC family — no teardown required. A minor leak, but a real one, emitted on every network join.

## Finding 2 — The 2026 endpoint map (and it is all TLS)

Over a normal session plus a forced update check, the device contacted the hosts below. With one category of exception, every flow is TLS 1.2 — the destination (via SNI) is visible, the content is not.

| Host (SNI / DNS) | Purpose | Transport |
|---|---|---|
| `softwareupdates.amazon.com` | OTA firmware / update check | TLS 1.2 |
| `avs-alexa-14-na.amazon.com` | Alexa Voice Service (voice backend) | TLS 1.2 |
| `api.amazon.com` | Account / device API, auth | TLS 1.2 |
| `todo-ta-g7g.amazon.com` | Device "todo" / message queue | TLS 1.2 |
| `us-east-1.prod.sip-edge.amc.amazon.dev` | SIP edge — calling / drop-in | TLS 1.2 |
| `checkip.amazonaws.com` | Public-IP lookup | TLS 1.2 |
| `acsechocaptiveportal.com` | Captive-portal / connectivity check | **HTTP** |
| `cloudfront.web.…diagnostic.networking.aws.dev` | Connectivity diagnostic beacons | **HTTP** |

A single long-lived TLS connection (to an AWS-hosted push endpoint) carried the bulk of the bytes — the always-on channel that lets the cloud reach the device.

## Finding 3 — OTA updates are HTTPS now; the classic intercept is dead

Well-known 2017–2018 writeups describe pulling the Echo's firmware `.bin` straight off the wire, because updates were then served over **plain HTTP**. On current firmware that no longer holds.

Issuing "check for software updates" produced a DNS lookup and a TLS handshake to `softwareupdates.amazon.com` — and nothing in cleartext. No HTTP, no `.bin`, no manifest in the clear. An unauthenticated request to the same host returns a generic error:

```
# curl -i https://softwareupdates.amazon.com/
HTTP/1.1 403 Forbidden
Server: Server
x-amz-rid: [redacted]
Strict-Transport-Security: max-age=47474747; includeSubDomains; preload
<title>Website Temporarily Unavailable</title>
```

The server is real and answers, but it only serves firmware to a request bearing the device's signed parameters (serial, current version, token) — which live inside the TLS session you cannot read. TLS, plus certificate pinning, plus per-device signing, closes the network route to the firmware image entirely.

## Finding 4 — The only cleartext is telemetry

Everything readable on the wire was connectivity plumbing, not content:

```
# the complete set of cleartext HTTP requests observed
GET  /generate_204                   Host: acsechocaptiveportal.com
GET  /<uuid>?measurement=http200     Host: …diagnostic.networking.aws.dev
POST /<uuid>?measurement=http204     Host: …diagnostic.networking.aws.dev
```

These are "is there internet?" probes and connectivity-quality beacons. They leak no personal data, but they are the only windows left open; everything with substance is sealed inside TLS.

## Why you can't just swap the OS

If the system is unencrypted `ext4`, can you dump it, modify it, and run your own OS? Reading is one thing; *running* unsigned code is another, and the device is built to refuse it.

**The wall is in silicon.** The bootloader is locked and `fastboot flashing unlock` is unavailable. MediaTek Secure Boot means the SoC only executes code signed by Amazon's key; an unsigned or modified image fails verification and will not boot. dm-verity catches tampering with the system partition. You can read the flash (via eMMC); you cannot make it boot something else.

This is why no public project has put Linux or a custom OS on the Echo Dot 3. Researchers have dumped the flash, but all of them hit the locked bootloader when trying to execute their own code. It is a deliberate design outcome, not an unsolved puzzle.

## Takeaways

- A 2026-firmware Echo Dot is **network-opaque**: you can enumerate who it talks to, but not what it says.
- The **OTA path is now HTTPS** with pinning and per-device signing — the old HTTP firmware-intercept technique is obsolete.
- The one cleartext surface is **connectivity telemetry**, which carries no user content.
- The device is a **closed appliance** by design; "change the OS" is not reachable through software or the network.
- If the goal is a private, open voice assistant, the realistic path is **purpose-built open hardware** (e.g. a Home Assistant voice satellite), not repurposing the Echo — which still makes a fine Bluetooth speaker.

---

*Reproducible with Wireshark on any OS. Captured from a single owned device; serial and MAC redacted. Hardware facts (SoC, OS, flash, locked bootloader) corroborated by prior public teardowns and academic work on the Echo Dot 3rd Gen.*

**Not affiliated with, or endorsed by, Amazon.** "Amazon", "Echo", "Alexa" and "Fire OS" are trademarks of Amazon.com, Inc. This document is independent analysis of a device the author owns.
