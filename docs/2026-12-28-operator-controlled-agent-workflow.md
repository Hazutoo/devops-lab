# Operator-controlled automation workflow — 2026-12-28

A local browser extension was updated in place to provide editable continuation, session handoff and documentation checkpoint prompts. The design uses browser-local storage and a storage change listener, preserving the existing extension permissions. The continuation prompt requests iterative tool execution while retaining mandatory operator approvals; it cannot override platform limits.

## Evidence
- VERIFIED: static consistency of all three default prompts and storage wiring; manifest and stylesheet unchanged.
- VERIFIED: operator confirmed the updated continuation button submitted the revised prompt.
- PENDING: independent JavaScript syntax check and persistence of custom prompts across browser restart.

## Operational pattern
Back up the extension directory, edit the prompt UI and storage wiring, validate unchanged permissions, reload the extension and refresh the target page. Restore backed-up files and reload to roll back.

## Local execution boundary
An opt-in interactive execution path and masked local credential dialog were implemented on disk in a separate operator-approved automation service. Python compilation passed, but restart, functional behavior, cancellation, timeout and credential isolation have not been verified. This is partial implementation, not a security certification. Test with synthetic secrets before relying on it. No infrastructure identifiers, credentials, raw logs or private paths are published.

## Follow-up validation — 2026-12-28

- VERIFIED: The existing operator-approved automation service exposed eight MCP tools before restart, but its active asynchronous command schema had not yet reloaded the new optional interactive flag.
- VERIFIED: No active jobs were found before restarting. Backups of the changed local source files were created.
- IMPLEMENTED: Corrected a cache-expiration timer deadlock and adjusted the audit record format to avoid storing full command text in future audit events. Historical audit data remains untouched. These improvements do not establish comprehensive credential isolation.
- VERIFIED: Offline tests used only synthetic data. Ordinary PowerShell execution returned code 0 with captured output; interactive console execution returned code 0 with empty stdout/stderr logs. A synthetic input prompt reached interactive state and subsequent cancellation produced a cancelled status with empty logs. Full keyboard interaction and timeout remain untested.
- PENDING/BLOCKED: After initiating an operator-approved service restart, the existing connector session reported MCP initialization failure. A new session must confirm service/task health, reload the schema, and run integration tests. This is not evidence that the underlying Windows service failed. Saved code backups support rollback; automated rollback was not implemented.
- VERIFIED: This PR was open, mergeable, two commits ahead and zero behind its base during inspection. No merge was performed.

## Mandatory post-change reload checklist

After every local agent code or tool-schema change, restart the service, refresh the MCP connector/tool definitions in ChatGPT settings, open a fresh chat with the connector selected, and verify ping and the live schema before declaring deployment complete. After every browser extension change, reload the unpacked extension in Chrome and refresh ChatGPT. Always provide the operator with the relevant management link and explicit reload instructions in the final report. Preserve all approval mechanisms.

## Restart regression verification

A restart previously left two tunnel process trees alive and MCP initialization failed. The restart helper now stops the scheduled task, terminates remaining matching tunnel process trees, refuses to start if any remain, and verifies exactly one tunnel after startup. A live restart on 2026-12-28 completed successfully: scheduled task Running, one tunnel, MCP ping recovered, temporary verification task removed. This verifies the restart helper, not every possible launch path. Refresh the connector after deployment and verify its live schema.

## Live interactive input verification

After connector refresh, the live powershell_start schema exposed interactive:boolean. Both a harmless interactive smoke test and an operator-entered non-secret TEST challenge completed with exit code 0 and zero captured stdout/stderr bytes. This confirms local keyboard input and absence of captured console output for these tests; it does not certify all secret handling paths.

## Consolidated checkpoint and current acceptance status

Supersedes earlier pending restart and keyboard-input statements above. Restart, connector refresh, live interactive schema and synthetic keyboard input are verified. Offline cancellation and short synthetic cache expiry passed; live cancellation, full timeout, production cache lifetime, credential isolation and extension persistence/syntax remain unverified. Correction: the earlier recursive-lock deadlock was not reproduced; the lock change is preventive hardening, not a demonstrated defect fix. Review sudo stdin handling before relying on credential isolation. No automated rollback or universal single-instance launch guarantee exists. No production homelab changes or secrets are included. Keep existing approval controls and review workflow.

## Follow-up acceptance — 2026-12-28

- Verified offline synthetic transport, explicit cache lock and denial without SSH execution.
- Hardened privileged wrapper by closing inherited stdin before executing the script pipeline; Python compilation and regression tests passed. Live benign root command returned UID 0 and EOF on script stdin, exit 0; cache explicitly locked afterward. This is defense in depth, not isolation against arbitrary approved root code.
- Controlled restart completed with one tunnel, running task, recovered MCP ping and temporary restart task cleanup. Live interactive schema available.
- Live interactive cancellation returned cancelled, exit 1, empty stdout/stderr and zero offsets.
- Extension manifest remains 1.5.0 with storage permission only. No Unicode replacement characters in JS files. Independent syntax and browser persistence tests remain pending.
- No automatic extraction or transfer of generated responses will be implemented. Preserve user control and platform limits.
- Remaining acceptance: timeout, parallel jobs, descendant cleanup, error paths, all launch paths, rollback rehearsal, full cache lifetime and browser persistence. No comprehensive security certification or production infrastructure configuration change claimed.

## Watchdog and dashboard checkpoint — 2026-12-28

- Isolated shortened worker timeout test passed including child cleanup; two live jobs returned separate expected outputs and exit codes 0 and 7. Simultaneous overlap was not measured.
- Agent became unavailable; scheduled task was Ready with interruption exit status and no tunnel. Manual task start restored one tunnel and MCP ping. Root cause remains unknown.
- Independent per-user watchdog installed, scheduled every minute, with maintenance pause, 120-second cooldown and three attempts per 15 minutes. It starts a stopped task only when no matching tunnel exists; it does not yet detect every hung tunnel. Heartbeat delivered via existing SSH, no new inbound port. Scheduled execution and heartbeat verified.
- Existing infrastructure dashboard displays agent status beneath backup, with connector settings link and manual refresh. Backend compilation, service restart and HTTP response verified; visual placement not independently browser-tested.
- Password-protected restart request implemented with local masked enrollment, salted PBKDF2 verifier, same-origin POST checks, rate limits and independent watchdog consumption. Unauthorized POST returned 403. Full authenticated restart and automatic failure recovery not independently verified. Operator subsequently requested simpler LAN-only restart; password removal has not been applied. Preserve mandatory MCP command approvals regardless of dashboard restart policy.
- Pending: verify job-status file compatibility and active-job guard, request expiry/ownership and restart race handling; test end-to-end recovery, stale heartbeat, history and alerts. No claim of comprehensive security or availability.

## UI integration regression checklist
Scope styles and DOM identifiers when integrating a standalone UI into an existing dashboard. Retain authentication and use explicit API paths. Verify actual browser rendering, asynchronous detail loading, tab switching and JavaScript exceptions; HTTP success alone is insufficient. Shadow DOM may be absent from simple text snapshots. Keep rollback copies and use read-only smoke tests. Approval dialogs should not accidentally activate decisions from unrelated typing; retain explicit operator approval and fail-closed timeout. Test keyboard behavior separately from syntax checks.
