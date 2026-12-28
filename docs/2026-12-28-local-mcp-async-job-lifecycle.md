# Designing a locally approved asynchronous MCP job runner

**Date:** 28 December 2026  
**Status:** Implemented with isolated tests; production tool discovery after restart pending.

## Background

A desktop-based MCP execution service initially timed out on long commands. A job-based design split starting work from retrieving its result. Every execution retains explicit local human approval rather than trusting a remote tool request.

## Architecture

1. A local approval window displays the exact requested script and defaults to deny.
2. An approved script is saved under a random job ID and a detached worker runs it.
3. Per-job status is atomically updated and standard output/error are persisted separately.
4. A status tool polls the job and streams output using independent byte offsets.
5. A bounded list endpoint reports IDs, statuses and exit codes, not command contents.
6. Cancellation requires a second local approval. The API writes a cancellation request; the worker, which owns its child process, performs the termination rather than killing a client-supplied PID.

## Validation

- Verified 60-second and 300-second completed jobs, with exit code 0 and expected stdout/stderr.
- Verified overlapping execution of two jobs and propagation of a nonzero exit code.
- Isolated tests passed for independent stream offsets, offset bounds, input validation, job listing, deny-by-default cancellation, cancellation request writing, and worker cancellation.
- Python syntax compilation and staging-to-production file hashes passed.
- A dedicated local service restart was requested. Registration of new MCP tools after restart, cold-boot persistence and sustained cancellation behavior remain **pending**.

## Operational notes

The original shared offset produced incorrect stderr offsets when stdout was longer. Compatibility is maintained with a legacy `offset` while allowing dedicated `stdout_offset` and `stderr_offset`.

A rollback requires restoring locally backed-up application files and restarting only the service, not the host. A security review should additionally cover file retention, disk quotas, job expiration, and cancellation around process-exit races.

**Security:** This public note deliberately excludes private infrastructure identifiers, local paths, IP addresses, credentials and audit payloads.
