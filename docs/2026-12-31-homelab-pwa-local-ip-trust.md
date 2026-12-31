# Case study — installable Android PWA at one private IP, without split DNS (2026-12-31)

## Incident / root cause
Chrome Android could browse HomeLab Control Center at `http://192.168.8.152:8765`, but Android Chrome's Install and create shortcut sheet said `This app cannot be installed`. A plain HTTP LAN IP does not constitute a secure origin for a Service Worker/PWA; it only creates a Chrome shortcut. The web app already had a valid `/manifest.webmanifest`, `/sw.js`, 192x192 and 512x512 icons and display `standalone`.

## Implementation
- Local private CA signed a TLS server certificate with an **IP-type SAN** for `192.168.8.152`. No local DNS, split DNS, IPv6 router change or domain needed.
- nginx TLS bound `192.168.8.152:443`, only LAN and Tailscale client subnets allowed, proxies HTTP `192.168.8.152:8765` with WebSocket support. Other services remain HTTP/IP.
- Public CA imported into Android 16 user trust store via native Install a certificate > CA certificate UI, including mandatory biometric approval. The CA PRIVATE KEY stays root-owned on homelab; user-CA global trust implications documented separately.
- Chrome reported `Connection is secure` and offered Install; installation created Android WebAPK `org.chromium.webapk.aaf95b904775bf7e6_v2`. Chrome DevTools (ADB-forwarded locally only) measured standalone=true, secure=true, service-worker-controlled=true, DOM ready=complete.
- Restored PWA `Media Center` nginx routes and rebuilt Media API after updating pinned Host/Origin to HTTPS IP; existing X-Media-Csrf and control permissions untouched. Original guard with old `home.arpa` would have blocked write operations even after trusted TLS was enabled.
- The same HTTPS URL was verified on POCO Wi-Fi with Tailscale ON and OFF, then VPN restored. LTE+VPN could not be tested because the user's cellular data setting was OFF. The route 192.168.8.0/24 is advertised and appears in Android VPN routing.
- Automated weekly renewal with same CA: `/usr/local/sbin/homelab-pwa-cert-renew`; root CA expires 2029-12-30 and requires eventual explicit rotation.

## Regression and security checklist
- HTTPS PWA `/`, manifest, SW, icons, `/media/`, `/media/api/health`, `/agent/status`, `/v15/layout`: HTTP 200 with explicit CA trust.
- Invalid-body protected POST from correct origin reaches validation; foreign origin rejected with HTTP 403. Incorrect Media API password yields 401; no secret used in tests.
- Radarr/Sonarr redirects to login and sensitive ARR panels retain Basic Auth; homelab `homelab-dns` remains stopped, Android stays on DHCP 192.168.8.1 DNS.
- Do not interpret WebAPK creation or a port open as proof of mobile WAN access. Do not share private CA keys. Trusting a user CA is a device-wide trust decision. Some Android native apps do not accept user roots even though Chrome PWA does.

Source of operational truth and exact backups: `Hazutoo/tech-logbook/networking/2026-12-31-homelab-pwa-ip-https.md`.
