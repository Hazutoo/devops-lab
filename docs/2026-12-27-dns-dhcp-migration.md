# DNS and DHCP migration with container capability troubleshooting

Date: 2026-12-27. Status: VERIFIED for tested IPv4 wired and wireless clients; persistence and disaster recovery pending.

## Objective
Centralize local DNS and DHCP on an existing Ubuntu Docker host without enabling ad blocking. Keep the existing consumer router as gateway and wireless AP. Use a private local DNS namespace and preserve existing client reservations.

## Implementation
- Assign a persistent static host address with NetworkManager; verify a fresh SSH connection before changing DHCP ownership.
- Configure Pi-hole v6 with host networking, persistent volumes, local-subnet DNS listening, public upstream resolvers, disabled blocking, 24-hour IPv4 leases and a non-overlapping dynamic pool. Import 25 reservations.
- Permit initial DHCP broadcasts (UDP source 68 to destination 67, unspecified IPv4 source to limited broadcast) before the existing untrusted-source nftables drop. Preserve Docker rules.
- Disable router DHCP after preparation; hidden router DNS configuration did not persist.

## Failure analysis
Initial DHCP range readback did not match the script's reported end address; explicit mask and range correction was necessary. After activation, DHCP renewal failed and DNS timed out even on loopback. A listening UDP socket was insufficient evidence. Container health was unhealthy. FTL reported:
```text
process is missing required capability NET_ADMIN
```
The administrative client recovered using its reserved static IPv4 address, existing gateway and independent public resolver. Releasing the same interface used for SSH was a sequencing error.

## Scoped fix
Back up Compose, add the required capability to the existing Pi-hole service, and recreate only that service without pulling a new image. Illustrative Compose fragment:
```yaml
cap_add:
  - NET_ADMIN
```
Do not use privileged mode. NET_ADMIN with host networking increases the security impact of container compromise. Inspect capabilities, health, DNS responses and actual leases rather than relying on port presence.

## Observed validation
| Check | Result |
| --- | --- |
| Container capability readback | NET_ADMIN present |
| Container health | healthy |
| Local and public DNS | answered from wired client |
| Wireless client | fresh DHCP lease and DNS queries/replies |
| Wired client | automatic DHCP and DNS restored; reserved address retained |
| Other containers | remained running; full application regression not performed |

The wireless client's randomized MAC changed after reconnecting, so it received a dynamic address rather than its old reservation. Reconcile stable per-network MACs before relying on reservations.

## Operational lessons
Use a separate test client and retain a working administrative path. Verify actual DHCP ownership, DNS server, gateway, lease and local/public resolution. A local guarded Windows configuration switch can restore static settings if validation fails. Keep backups before mutations; do not run two DHCP servers simultaneously. If reverting, disable the new DHCP server before enabling the old one and renew affected clients.

## Boundaries and next steps
Centralizing DNS/DHCP creates a single point of failure. Full outage recovery, reboot persistence, IPv6 DNS advertisement audit, remaining client migration and fresh backup/restore validation are pending. Local HTTPS reverse proxy and split DNS over a private overlay network are proposed, not deployed. Browser HTTP warning was observed; do not disable browser security globally. No real infrastructure addresses, names, MACs, credentials or private paths are published.
