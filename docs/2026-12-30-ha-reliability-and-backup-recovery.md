# Smart-home reliability audit and backup recovery

## Incident and evidence
Cloud-controlled switches failed both direct commands and automation actions. Resolver configuration was adjusted at host and application-container level; subsequent TLS probes passed, the operator reported restored functionality, and no new matching cloud errors appeared in the sampled logs. Causality is not proven. The daemon configuration was validated but not reloaded.

A read-only audit found 24 automations, 759 registered entities (446 disabled), an 88 MiB database and three battery-powered controls reporting below 10%. One sensor produced over 12,000 daily state writes. A routing warning and potential duplicate trigger paths merit investigation; no automation changes were made.

## Backup regression and remediation
A deliberately retired DNS container remained in the mandatory running-service list, causing fail-closed backup preflight to reject every attempt. Removed only that service from the cold-stop/restart list while retaining its configuration data in the encrypted archive. Preserved original script and validated shell syntax and remaining running-service checks.

**VERIFIED:** A real cold backup passed archive checksum verification, automatically restarted all 11 scoped containers, cleared the recovery marker and saved a new encrypted snapshot. Application HTTP probe returned 200. Approximately 670 MiB processed, 282 MiB stored. The cache-environment warning was nonfatal.

## Operational lessons
Keep service lifecycle inventory separate from backup data scope. Retain fail-closed checks for active services, validate recovery before upload and verify actual application readiness after restart. Check backup freshness independently of timer health.

**PENDING:** isolated restore of the new snapshot, full expanded-stack recovery, functional automation monitoring, battery replacement, routing investigation and Recorder tuning. No infrastructure identifiers or credentials are published.
