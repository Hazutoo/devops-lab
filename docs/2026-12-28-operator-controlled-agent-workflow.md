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
