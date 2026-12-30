# Operator authorization UI regression — 2026-12-30

## Change history
A local operator-approved automation service received an on-disk UI patch intended to avoid stealing keyboard focus, allow Space only inside the focused approval dialog, preserve Escape denial and improve the masked credential dialog. Existing explicit approval and timeout remained. An existing process-local eight-hour credential cache was adjusted to avoid invalidating on ordinary command failures; authentication error classification and process lifetime remain limitations.

## Validation and incident
Backups, staged-to-installed file hash comparison, Python compilation and four static tests passed. No active jobs were found before deployment. A restart request returned a tool error; subsequent connectivity probe succeeded, but restart completion was not established. The operator reported no visible approval dialog during the live test; no successful live approval, text rendering, focus, password dialog or cache reuse was demonstrated. Status: functional acceptance blocked. Native window mapping after withdrawing the toolkit window is a hypothesis, not an established cause.

## Recovery and acceptance runbook
Stop repeated approval-gated requests if the dialog is invisible. Inspect service and job state locally. With operator authorization and no active jobs, restore verified backups, compile, restart using the existing controlled procedure, confirm single service instance and refresh connector definitions. Test visible approval text, explicit focus, keyboard shortcuts, denial and timeout before testing masked credential input and cache reuse using benign separately approved commands. Never bypass approvals or disclose credentials. Use synthetic short expiry tests before claiming cache behavior. Keep public records free of private paths, identifiers and raw logs.

Rollback and full live acceptance remain pending. No infrastructure configuration changes or security certification claimed.

## Later verified recovery — 30 December 2026

The earlier blocked acceptance was superseded by an operator-confirmed fix. The authorization window retains a stable title and GlazeWM uses a `set-floating` window rule rather than `ignore`. The visible Tk approval dialog was confirmed floating, frontmost, with immediate keyboard focus and Space approval without clicking; a benign command completed with exit code 0. Earlier native foreground API attempts did not reliably activate the window. Keep explicit local approval, foreground verification, Escape denial and fail-closed timeout; further denial/timeout/password-cache coverage is not certified by the focus test. Avoid reverting a working rule to `ignore`.
