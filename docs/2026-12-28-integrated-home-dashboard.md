# Integrated home operations dashboard — 28 December 2026

Follow-up to the container platform expansion checkpoint. A lightweight Python/systemd backend behind an existing LAN TLS reverse proxy replaced the static landing page without adding another container. The final observed inventory was 13 running containers and 31 passing monitoring checks; these checks do not yet explicitly cover every service.

## Architecture and UX
Two fixed views separate daily household controls from infrastructure operations. The daily view groups smart-home devices and environmental readings by room, integrates media shortcuts, monthly energy and download status. Infrastructure shows paired server/workstation resource cards, uptime, historical CPU/memory/storage/GPU charts, container links and expandable health/backup details. Existing smart-home API integration uses a server-side credential. No public exposure or additional dashboard login is intended; authorization and request-forgery protections still require review.

## Engineering lessons
A security-driven Home Assistant upgrade from 2026.2.1 to 2026.12.3 used a cold configuration archive, rollback image and scoped container recreation. HTTP readiness and running inventory were observed; automation regression remains pending.
Early history endpoint deployments returned HTTP 503 and SQLite OperationalError; automatic rollback restored the prior version. A subsequent revision passed layout, history, workstation and smart-home endpoint checks and state-directory write verification. Later brittle template assertions also triggered rollback. Multiple independent DOM rewrites caused visible flicker and inconsistent layout. Frontend analysis identified periodic room subtree replacement competing with layout patches. The stabilization approach preserves persistent nodes and updates changed device state rather than rebuilding the entire view. Later screenshots show coherent layout; sustained browser/mobile tests remain pending. Historical charts intentionally show only available samples.

## Media and access
Native downloader authentication retained after redundant proxy authentication removal. Zero-minute seeding stop policy verified. Household request permissions tested without granting administrator access. Local CA trust and standalone web app access reported working on mobile; automatic DNS and certificate renewal remain follow-up work. Monthly energy API values matched rendered values, but aggregation and month rollover still require validation.

## Reliability boundaries
Earlier encrypted snapshot retrieval and checksum validation remain valid for the earlier ten-container scope. Subsequent twelve-container configuration extension passed monitoring checks, but the newest service and dynamic dashboard state require explicit backup/recovery coverage. No new complete cold backup, full application DR, or actual workstation power operation is claimed. Next steps: reproducible deployments, credential rotation, full-scope recovery rehearsal, authorization review, common-mount hardlinks, automated browser tests and verified alert delivery.

Private network details, credentials, device identifiers and household information are intentionally omitted.

## Verified read-only follow-up audit — 28 December 2026

Operator audit confirmed 13 running containers, two reporting healthy, active Python/systemd dashboard, successful Python syntax check and six HTTP 200 dashboard endpoints. Host had 7.6 GiB RAM (5.0 GiB available) and 307 GiB available root storage. The dashboard source was fingerprinted with SHA-256 privately; source reproducibility is not yet demonstrated.

Monitoring dry-run reported 31 passing checks, zero issues and no state writes or alerts. Some successful checks printed misleading failure-oriented detail strings; diagnostic wording and check semantics require review. Timer listing showed scheduled monitoring, heartbeat, backup and maintenance; no failed systemd units listed. Fourteen encrypted repository snapshots were listed, newest from the earlier backup scope, approximately 5.3 hours old. Textual audit confirmed explicit coverage gaps for the newest media service, dynamic dashboard and local CA material. A fresh complete cold backup and isolated restore remain pending. HTTP readiness does not establish UI stability, control authorization or application-level recovery. No production changes were made.
