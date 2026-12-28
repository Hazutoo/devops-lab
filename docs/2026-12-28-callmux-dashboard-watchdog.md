# CallMux, infrastructure dashboard and watchdog checkpoint — 2026-12-28

## Verified results
- MCP status: standard mode, connected downstream server, 8 base tools and 11 CallMux tools, 19 exposed tools, concurrency limit 20, cache disabled, schema compression balanced.
- Five concurrent harmless ping calls succeeded, zero failures, 11 ms total; individual durations 4–10 ms. Maximum concurrency was not tested.
- Dashboard: added historical CallMux test metrics, explicitly distinguished from live heartbeat. Final desktop layout places containers above two adjacent health/backup cards, with an always-expanded agent card on the right. Responsive breakpoints at 850 and 480 px.
- Python compilation passed before deployment; service restarted successfully. Production HTTPS returned 200 and contained the expected layout and agent-open markers. Browser rendering was not independently tested.
- Watchdog runs every minute and invokes SSH twice during normal operation. Interactive PowerShell startup was a plausible cause of transient console windows, not visually proven. Changed scheduled action to a WScript launcher using hidden window mode and waiting for the child exit code. Preserved original PowerShell arguments, schedule and authorization mechanisms. Manual scheduled execution returned 0; heartbeat age 6 seconds, agent running, one tunnel, zero restart attempts. Visual disappearance of console flashes and subsequent periodic execution remain unverified.

## Security and operations
Initial privileged dashboard update failed due to sudo authentication. Cached authorization was locked, then a fresh locally approved UID test returned 0; deployment succeeded. No restart-password removal or authorization bypass was performed. No agent restart was required for the watchdog launcher change.

## Runbook
1. Inspect current service and scheduled task state; preserve existing configuration.
2. Back up the dashboard source before atomic replacement; compile Python before deployment, restart only dashboard service, verify HTTPS and heartbeat.
3. Export scheduled task XML before changing its action. Preserve triggers, principal, original arguments and child exit code. Run task manually and check result and fresh heartbeat.
4. Roll back dashboard using the pre-change source backup and restart service; restore original scheduled task action from exported XML if needed. Rollback not executed.
5. For follow-up, observe multiple scheduled intervals and confirm absence of visible console flashes. Treat historical CallMux metrics as a snapshot, not live monitoring.
