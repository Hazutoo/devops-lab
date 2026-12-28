# Media watchlist integration — checkpoint (2026-12-28)

A dedicated systemd oneshot and recurring timer integrate a public watchlist with an existing media catalog. The initial operator-run job reported 81 unique items, 61 newly monitored entries with search requested, 2 existing entries and 18 pending metadata review. The service completed successfully. Monitoring/search dispatch is not equivalent to download completion or media-library import.

A follow-up was prepared for the outstanding metadata cases: 17 candidate exact catalog-ID mappings, with one remaining unresolved. The design keeps the existing deduplication and scheduler, checks installed-code identity, backs up state before modifying the job, and adds a read-only status report. Actual deployment and the postflight queue, storage and library checks remain pending. The status report separates monitored/queued items from files visible in the media library; uncertain or stalled transfers are review-only. Queued jobs with no connected peers are not automatically treated as failed. No source configuration, containers or active transfers are changed.

The Python code compiled and fixture-based exact-ID accept/reject tests passed. Remote execution and periodic repeat verification remain pending. Only authorized material may be obtained from configured sources. No environment-specific values, account names, credentials or private paths are published here.

## Follow-up preflight — operator evidence (2026-12-28)

The staged checksum checks and all 17 live exact catalog-ID mappings passed. The request service returned HTTP 500 for every movie-detail check; the dry-run halted before applying changes. Direct library API connectivity and the next scheduled timer activation were confirmed. Read-only download-client telemetry was unavailable. The current queue has 56 entries and approximately 243.4 GiB remaining against 300.4 GiB free on the media filesystem; capacity requires caution. The follow-up remains unapplied pending error diagnosis. No automatic transfer deletion or source changes.

## Follow-up dry-run retry — passed

Connectivity recovered without an observed configuration change. Operator evidence confirms a successful repeat dry-run: 17 proposed additions, one unresolved entry and no API errors or writes. Queue remainder was 242.7 GiB against 299.5 GiB free, so applying additional search requests requires capacity planning. Deployment and automated repeat verification are still pending.

## Overnight handover

A later status-only request timed out at the media catalog's movie-list endpoint after the staged checksums passed. No refreshed report or follow-up deployment is confirmed. Earlier connectivity checks and dry-run results remain valid historical evidence, not current service-health guarantees. Next steps are bounded read-only health checks, authenticated read-only download-client telemetry, report verification, and a conservative disk-admission policy accounting for new items and import overhead. Queue deletion, automatic reacquisition, source-policy changes and restarts have not been performed. Existing scheduled job remains unchanged by the follow-up.
