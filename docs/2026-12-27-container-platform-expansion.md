# Container platform expansion and reliability checkpoint — 27 December 2026

## Context
Expanded an existing five-container Ubuntu platform with five media management services, a static dashboard, a TLS reverse proxy and a request frontend. The observed final inventory was 13 running containers. Private operational details and credentials are intentionally omitted.

## DNS and deployment
**VERIFIED:** Public resolvers configured directly in Docker timed out. A scoped DNS override using the local resolver restored container name resolution. A subsequent global daemon configuration applied the same resolver, with explicit independent upstream DNS for the resolver container to avoid a circular dependency. The first deployment was rolled back after a shell timeout/function invocation error; the corrected deployment preserved existing service configurations and passed DNS and service checks. Media metadata retrieval recovered. Large registry blob transfers stalled across multiple clients and networks; alternate registry pulls succeeded for five images and a later retry completed the final frontend image. Root cause of transfer failures remains unknown.

## Application and access architecture
**IMPLEMENTED:** Compose-managed applications on a dedicated bridge, loopback-bound management panels, LAN-scoped TLS reverse proxy, static service dashboard and authenticated request frontend. Native authentication retained where verified; proxy authentication used for selected panels. Local DNS and HTTPS endpoint tests passed from the workstation. Request approval and creation of a downstream media-manager record verified using an open-license test title. Full download/import/playback and cleanup remain pending. Shared download mount write checks passed, but cross-mount hardlink probes failed with EXDEV. A dedicated common data mount is proposed, not deployed.

## Backup and monitoring
**VERIFIED:** Extended existing encrypted cold backup and monitoring from five to ten containers. A real snapshot processed 249.299 MiB; isolated encrypted retrieval, SHA-256 verification and 15 required archive paths passed. Media payloads excluded intentionally. The old recovery allowlist failed to restart newly added services; manual restart restored service, and a patched allowlist passed isolated running-state and unknown-marker rejection tests. Actual stopped-container restart with the patch remains pending.
Later configuration expansion to 12 containers passed syntax checks and 31/31 monitoring checks. The 13th service was deployed afterwards and is not explicitly covered by the monitor or cold-stop list. No new full-scope snapshot or expanded clean-VM recovery is claimed. Existing periodic scheduling retained; actual previous maintenance prune/check observed in status output.

## Mobile DNS incident
**PARTIAL:** A mobile client received DHCP and sent some queries to the local resolver, but browser local-domain resolution failed while direct IPv4 access worked. Manual DNS selection resolved the issue according to the operator. IPv6 router advertisements were present, but competing RDNSS and privacy-relay involvement were not established. Central remediation deferred; no IPv6 changes applied. Certificate trust installation observed, final mobile TLS chain verification pending.

## Follow-up
- Rotate affected application credentials and validate dependent integrations.
- Extend backup/recovery/monitoring to all 13 services; verify cold restart and isolated restore, including deployment definitions and encrypted CA material.
- Verify authorized-content end-to-end import, playback, cleanup and common-mount hardlinks.
- Validate automatic mobile DNS, LAN access controls, certificate chain and real alert delivery.
- Make standalone deployments reproducible and dashboard metrics dynamic.

This dated checkpoint distinguishes observed tests from proposed work; it does not claim complete disaster recovery or production failover.

## 30 December follow-up
The later [reliability audit and backup recovery](2026-12-30-ha-reliability-and-backup-recovery.md) verified a new encrypted snapshot and actual automatic restart of all 11 scoped active services after removing a retired DNS container from the lifecycle list while retaining its data. Full expanded-stack coverage and isolated restore remain pending.
