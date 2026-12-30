# Case Study: Stale Static DNS After Retiring a DNS Server — Mobile Audit Findings

## Overview
A network-wide access audit found that a phone's Wi-Fi profile still pointed at a retired
DNS server. The audit methodology, the fix, and the diagnostic/test pitfalls (dead static
DNS, wrong Tailscale interface name on Android, safe wireless toggling over a wired
transport) are documented here as reusable lessons.

## Environment
- Operating system: Android 16 (HyperOS), Ubuntu 24.04 homelab, Windows 11 desktop
- Technologies: Tailscale (Serve, MagicDNS), nginx reverse proxy, ADB, systemd timers
- Infrastructure: single-LAN home lab, tailnet-only remote access (no Funnel, no port forwarding)

## Problem
Goal: one canonical HTTPS address per service, reachable at home (LAN) and away (VPN),
with no manual address changes. The audit had to verify the REAL state of every device,
DNS path, and service — not rely on remembered configuration.

## Implementation
Audit stages (all read-only, evidence-based):
1. Read runbooks and changelogs first; then verify with live commands (never trust memory).
2. Homelab: interfaces, resolv.conf, Tailscale status/serve/dns, docker, listeners,
   nginx config structure, firewall rules, backup/monitor timers, local HTTP probes.
3. Desktop: Tailscale status/serve, DNS client config, hosts file, listeners, end-to-end
   HTTPS probes to every canonical address over the tailnet.
4. Mobile via ADB: installed packages, VPN interface, DNS configuration, per-name
   resolution tests (public names AND tailnet names), ping paths (tailnet IP vs LAN IP).
5. Official docs cross-check (MagicDNS, Serve, connection types, HTTPS certs, companion
   app connection security) before deciding the architecture.

Key diagnostic commands:
- `adb shell ip addr` — on Android the Tailscale VPN interface is `tun0` (NOT `tailscale0`
  as on Linux); checking for `tailscale0` falsely suggests "VPN not installed".
- `adb shell settings get global private_dns_mode` and Wi-Fi link properties
  (`dumpsys wifi | grep DnsAddresses`) — reveals per-network static DNS.
- `ping <public-name>` vs `ping <tailnet-name>` from the phone: if tailnet names resolve
  but public names fail, the Tailscale app's MagicDNS intercept works while the underlying
  system resolver is broken.
- From a second machine: `nslookup <name> <dns-server>` to confirm whether a supposedly
  configured DNS server actually answers (port 53 UDP — remember `ss -tlnp` shows TCP only).

Deployment follow-up (fix + live tests): the stale static DNS was corrected to DHCP through
the device UI (ADB cannot change per-network DNS on Android 16). The VPN-battery setting for
the Tailscale app was set to "no restrictions". The reverse-proxied service's external URL
was set through the companion app's authenticated settings screen. The cellular-path test
that the audit marked BLOCKED was then completed remotely (Lessons 6–8).

## Validation
Verified results:
- Phone Wi-Fi profile had static DNS pointing at a retired DNS host: nothing listened on
  UDP/53 there (confirmed via `ss -ulnp` + timeout from a second machine). Public names
  failed to resolve; tailnet names resolved only via the Tailscale app's MagicDNS intercept.
- Tailscale VPN was actually connected on the phone (tun0 + app state "Connected"),
  despite the earlier wrong-interface check suggesting otherwise.
- All canonical service addresses returned correct HTTPS responses from desktop (LAN and
  tailnet); mobile companion app dashboards rendered live data.
- After the DHCP fix, public names resolved on the phone's Wi-Fi and the tailnet names kept
  resolving (MagicDNS), confirming the resolver layers were separated correctly.
- The "with/without VPN" × "Wi-Fi/cellular" test matrix was completed over a wired (USB)
  transport: with VPN the tailnet name resolved on both Wi-Fi and cellular; without VPN the
  tailnet name failed ("unknown host") while LAN and public internet kept working.
Follow-up still BLOCKED (admin console / second device — reported honestly, not inferred):
tailnet ACL/key-expiry review and the second phone's DNS configuration.

## Lessons Learned
1. Retiring a DNS server leaves stale client config behind. Audit every client's DNS
   (static per-network settings survive server retirement) — `cmd wifi` on Android cannot
   change DNS, so fixes require the device UI.
2. On Android, check `tun0` for Tailscale, not `tailscale0`; also check `dumpsys activity
   services <pkg>` for the VPN service when the interface name is uncertain.
3. DNS tests must distinguish resolver layers: public names (system resolver), tailnet
   names (MagicDNS intercept), and split-horizon names (hosts file). Each failure mode
   looks identical ("unknown host") but has a different fix.
4. A client can close a WebSocket with code 1005 (no status) when the screen turns off —
   "chat disconnected" in a mobile app is not automatically a server or network fault.
   Server logs showing `client_disconnect` + a working retry path prove the transport is fine.
5. Separate PASS / FAIL / BLOCKED / NOT TESTED honestly. Tests requiring physical device
   access or admin console login are BLOCKED — never mark them PASS by inference.
6. A test BLOCKED on "physical access" is often achievable remotely once a wired transport
   exists: USB ADB survives disabling Wi-Fi, so `svc wifi disable` → test the cellular path
   → `svc wifi enable` runs without losing device control. Establish and verify the
   alternative transport (wired ADB) BEFORE toggling the wireless one under test, and keep
   the whole disable→test→enable cycle inside one scripted window so the device always ends
   in a known-good state.
7. `svc vpn` is not a valid subcommand on HyperOS/Android 16 (it prints `svc` help and
   changes nothing). To exercise a "without VPN" path, `am force-stop <vpn-package>`, test,
   then relaunch the app — the VPN client auto-reconnected on relaunch. Always verify
   restoration (re-resolve the name) after a destructive toggle, and prefer the app's own
   controls when a clean reconnect matters.
8. Once a wired transport exists, a "with/without VPN" × "Wi-Fi/cellular" matrix is cheap:
   each cell is one toggle plus a few pings. Without VPN, tailnet names fail ("unknown
   host") while LAN and public internet keep working — that is the intended architecture of
   a tailnet-only design, not a bug; document it as an accepted trade-off, not a defect.