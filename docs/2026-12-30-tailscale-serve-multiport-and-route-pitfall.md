---
date: 2026-12-30
area: networking, tailscale
status: verified
tags: [tailscale, serve, subnet-routes, reverse-proxy, nftables, case-study]
---

# Case study: advertised /32 route breaking source-based ACL + Tailscale Serve multi-port pattern

Sanitized pattern from a homelab exposure audit and remediation (30.12.2026). No private addresses, hostnames or credentials.

## Pitfall: advertising a node's own LAN IP as a /32 route

**Setup.** Ubuntu server on Wi-Fi with a LAN IPv4. Tailscale node advertised its own LAN address as a single-host route (`tailscale set --advertise-routes=<LAN_IP>/32`). A reverse proxy (nginx) on the host guarded admin panels with a source ACL: `allow <LAN_SUBNET>/24; deny all`.

**Symptom.** Browsing `https://<server-name>.home.arpa/` from a LAN client returned **403 Forbidden** even though the client was physically on the same LAN and DNS resolved correctly.

**Root cause chain (each step verified):**
1. Tailscale installs advertised routes on peers as more-specific routes than the LAN prefix. The Windows peer got `<LAN_IP>/32` via the Tailscale interface, preferred over the `<LAN_SUBNET>/24` on-LAN route.
2. Traffic to the server therefore went **through the tailnet tunnel**, not the LAN — even for a same-LAN client.
3. The proxy saw the peer's **100.x (CGNAT-range Tailscale) source address**, which the `allow <LAN_SUBNET>/24` ACL did not match → `deny all` → 403. Access logs confirmed the source IP; error log showed `access forbidden by rule`.

**Lesson.** A /32 self-advertisement provides nothing a node cannot already get via its MagicDNS name or 100.x address, while silently rewriting the path and source IP of local traffic. It breaks source-based ACLs, skews "client from LAN" assumptions in app logs, and adds tunnel latency to local traffic. **Remove it unless tailnet devices must reach *other* LAN hosts through this node** (that requires advertising the whole subnet, not /32).

**Diagnostic recipe:**
- Proxy access log: compare `$remote_addr` against expected LAN subnet.
- Peer routing table: `Get-NetRoute -DestinationPrefix <LAN_IP>/32` (Windows) or `ip route get <LAN_IP>` (Linux) — check which interface wins.
- Reproduce with curl and a `-w` format printing the HTTP code; confirm 403 correlates with tunnel source.

**Fix and rollback.** `tailscale set --advertise-routes=` (clear). Re-adding later requires re-approval in the admin console. After the fix, local traffic returned to the LAN interface and the proxy returned 200.

## Pattern: multi-service private HTTPS with Tailscale Serve (multi-port)

**Requirement.** Tailnet-only HTTPS for several self-hosted panels, including apps that **cannot run under a URL subpath** (SPAs assuming root: torrent client UI, request-manager frontend). No public exposure (no Funnel).

**Options compared:**

| Option | App changes | Verdict |
|---|---|---|
| Serve path handlers (`/radarr` etc.) | *Arr apps need `urlBase`; root-assuming SPAs **cannot** work | rejected for mixed stack |
| Serve → existing reverse proxy (nginx vhosts) | vhost selection is by Host header; Serve sends its own Host — no per-service routing without rewriting the proxy | rejected |
| **Serve multi-port (`--https=8443 <port>` per service)** | **none** | **chosen** |

**Implementation notes (verified on Tailscale 1.106.x):**
- Syntax: `tailscale serve --bg --https=<PORT> <TARGET>`; target may be a bare port, `host:port`, or a full URL. **Non-localhost targets must include a scheme** (`http://<LAN_IP>:<PORT>`), otherwise: `non-localhost target must include a scheme`.
- Handlers listen only on the tailnet address; LAN exposure is unchanged. Funnel stays off → nothing public.
- Each handler is independently reversible: `tailscale serve --https=<PORT> off`; full reset: `tailscale serve reset` (careful: also removes the default `/` handler).
- Snapshot the config before changes: `tailscale serve status --json > backup.json`.
- Writes to Serve and route advertising require root on the daemon socket unless `tailscale set --operator=<user>` was run once; `tailscale serve status` (read) works unprivileged. A world-writable `tailscaled.sock` does **not** imply write permission — the daemon checks the peer UID.

**Verification matrix (each service, from a tailnet peer):** HTTP code consistent with the app's own auth (200 dashboard, 302/307 login redirect, 401 torrent-client auth). Plus negative checks: port closed for non-tailnet sources when the host firewall blocks it.

## Pattern: closing an idle wildcard listener without touching the app

A media integration spawned a WebRTC listener on `*:18555/tcp` with **no configured streams** (verified: generated config had no `streams:` section; app-managed file not edited). Instead of removing the integration (invasive, internal storage), a persistent host-firewall rule was inserted as the first rule of the input chain:

```
iifname != "lo" meta l4proto tcp tcp dport 18555 counter drop
```

Safety workflow that caught a real bug: backup file → python insertion anchored on an exact line → `nft -c -f` syntax validation → load only on success, auto-restore backup on failure. **First attempt failed** because the anchor assumed `priority - 10` while the file contained `priority -10`; the fail-safe left the file untouched and the reload a no-op. Lesson: verify anchor bytes with `grep -n <pattern> file | cat -A` (tabs vs spaces) before scripted edits. Loopback traffic stays open (`iifname != "lo"`), so the integration keeps working internally; external probes change from "refused" to "timeout" (drop), which is the intended signal.

## Pattern: reverse-proxy scheme redirects for apps that ignore X-Forwarded-Proto

**Observed (2026-12, Servarr Radarr/Sonarr):** login redirects came back as `302 Location: http://host:PORT/login` even when the client connected over HTTPS and even when the upstream proxy set `X-Forwarded-Proto: https` (verified both directly and through nginx). Behind a TLS-only proxy (e.g. Tailscale Serve, or an nginx that listens only on :443) the browser follows the http redirect into a dead end (TLS port answers plain HTTP with 400; no :80 listener at all).

**Fix pattern (small, contained):** a loopback-only nginx shim per affected app:

```
server {
    listen 127.0.0.1:8846;
    location / {
        proxy_pass http://127.0.0.1:7878;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_redirect http://<public-host>:8446/ https://<public-host>:8446/;
        # + websocket headers, buffering off
    }
}
```

Point the TLS-terminating proxy (Serve) at the shim instead of the app. `proxy_redirect` rewrites the app's http Location headers to https; the app itself needs no changes. Validate with `nginx -t` and reload (HUP), keep a config backup, and verify with `curl -w '%{http_code} %{redirect_url}'` that the redirect scheme is https and the login page returns 200. The same one-line `proxy_redirect` can fix LAN vhosts of the same app.

**Cheaper alternative** when only entry-point navigation matters: link tiles/bookmarks directly to `/login` (the app serves it fine over https); server-side redirects elsewhere may still emit http.

## Takeaways

1. Source-based proxy ACLs + advertised routes are a fragile combination — audit which interface actually carries local traffic.
2. Multi-port Serve is the zero-change way to expose a heterogeneous service stack privately; prefer it over subpath hacks when any component cannot handle prefixes.
3. Never edit app-managed configs to trim exposure; prefer host firewall rules with validate-before-load and automatic rollback.