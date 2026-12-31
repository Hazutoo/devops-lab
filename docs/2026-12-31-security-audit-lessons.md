# Security audit lessons — ACL inheritance, secret-bearing logs, approval-window spoofing

Sanitized lessons from a 2026-12-31 infrastructure audit (no host details, no identifiers).

## 1. App-installer ACEs on user profile subtrees

Desktop apps (AI agents, sandboxed runtimes) may grant a service/sandbox group read access to broad
subtrees like the user's `AppData`. Consequences: every application's data (tokens, session stores,
browser profiles) becomes readable by that sandbox's processes.

- Audit the **whole inheritance chain**, not just the flagged directory: an ACE on a child may be
  inherited from a parent grant (`icacls <parent>` shows explicit vs `(I)` inherited).
- Narrowing is safe when done as **deny ACEs on specific subtrees you own** (deny beats inherited allow)
  and is reversible with `icacls <path> /remove:d "<group>"`.
- Do not blanket-deny the parent if the app's own functionality depends on it — check first.

## 2. DPAPI-encrypted secrets still need ACL protection

A DPAPI blob (`ConvertTo-SecureString`) is only as strong as its file permissions plus the threat model:
code running as SYSTEM (or any service account that can read the blob) can decrypt it. Encrypting a
secret is not the same as restricting who can read the ciphertext. Apply deny ACEs to the blob's file
and to directories that could contain copies (backup/staging trees).

## 3. Audit logs that store full commands store secrets

An approval/audit log that records the full command line will eventually capture `API_KEY=***
values typed or pasted into commands. Mitigations:

- Store only a hash of the command (sha256) plus an approved/denied decision — never the payload.
- Scan legacy logs for credential-like patterns; rotate any real credential found; treat redaction of
  historical entries as an audit-trail decision, not a silent cleanup.
- Restrict log read access like any other secret-bearing file.

## 4. Approval windows are a display surface

Confirmation dialogs that render operator-supplied text can be spoofed with BiDi/unicode-isolate
characters (U+202A–202E, U+2066–2069), reordering what the approver sees versus what executes.
Filter control characters and directional overrides in both the payload and the reason string before
rendering; fail closed (return invalid) rather than sanitizing silently.

## 5. Permission hygiene on secret-bearing configs

Compose files and service configs that reference passwords/tokens should be 600 (owner-only), and
backups of those configs too (`*.bak`, `*.pre-*`, rotated copies) — backups are the most commonly
forgotten exposure. Group-readable (e.g. `docker` group) configs leak to every group member; check
`stat -c '%a %U:%G'` on the file *and* its backup siblings.