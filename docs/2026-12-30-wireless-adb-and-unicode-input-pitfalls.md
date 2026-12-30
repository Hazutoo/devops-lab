# Case Study: Wireless ADB without a pairing dialog and the Unicode text-injection wall

## Overview
Extending a local agent MCP server with Android device control: headless wireless ADB on a consumer OEM ROM (Android 16 / HyperOS 3) and reliable text injection including non-Latin-1 characters.

## Environment
- Operating system: Windows 11 (host), Android 16 (phone, consumer OEM skin)
- Technologies: ADB platform-tools 37, Python FastMCP server behind a callmux HTTP gateway, UIAutomator dumps, local vision model
- Infrastructure: phone and host on the same LAN; no port forwarding, no public exposure

## Problem
1. Move from USB ADB to Wireless Debugging without a physical interaction loop for the pairing code, and survive random port changes after reboots/toggles.
2. Inject text (including Polish diacritics) into arbitrary focused fields through `adb shell input`, without installing helper apps unless strictly necessary.

## Implementation
- Enabled Wireless Debugging via `settings put global adb_wifi_enabled 1` over the existing USB connection (the toggle's backing setting), Wi-Fi auto-connected to the saved network.
- Key observation: `adb connect <phone-ip>:<port>` succeeded immediately with **no pairing dialog**, because the host's RSA key had already been authorized through USB (`dumpsys adb` user_keys). The wireless service authenticates against the same trusted-key store.
- The wireless port is random per toggle/reboot. Discovery without the phone UI: parse `/proc/net/tcp6` for LISTEN (state `0A`) sockets over the live connection; the ADB wireless listener is the all-zeros-address LISTEN socket. A reconnect helper tries the configured port first, then discovered candidates, and persists the winning port.
- Wrapped every ADB call in a self-healing runner: on "device not found/offline/more than one device" it reconnects wireless, re-resolves the serial (configured serial if present, else the single device), and retries once.
- Text injection: quoted the payload for the device shell so ASCII spaces survive; verified field content with a UIAutomator dump after each injection.

## Validation
Verified on-device: dual transport (USB + Wi-Fi) visible in `adb devices -l`; wireless self-heal reconnect in <1 s after `adb disconnect`; screenshots analyzed correctly by the local vision model; UI dumps parsed with password-field redaction; ASCII text with spaces injected and verified byte-for-byte; fail-closed approval (empty reason rejected before any dialog); regression of pre-existing MCP tools passed.
Assumption flagged, not verified: port rediscovery from LISTEN sockets was exercised only while one transport remained alive.

## Lessons Learned
- **Wireless ADB pairing is not always required.** If the host key is already trusted from USB, `adb connect` to the wireless-debugging port authenticates directly. This removes the usual "read the 6-digit code on the phone" loop — but it also means anyone on the LAN who obtains the port can attempt connections against the trusted-key store; keep it LAN-only, never port-forwarded.
- **`adb shell input text` is ASCII-only on consumer ROMs.** On this device non-ASCII characters throw `NullPointerException` in `InputShellCommand.sendText` (no keycode mapping in KeyCharacterMap). `cmd clipboard set-text` has no shell implementation on this build, and the device does not advertise adb-over-mDNS. The remaining no-root options are IME-based injectors (require installing an app + switching keyboard — a security-relevant change that deserves explicit operator consent) or HID-based injection (same keycode limitation). Plan for an operator decision instead of assuming Unicode works.
- **Random ports need persistence + discovery.** Persist the last known port in config and rediscover from `/proc/net/<proto>` LISTEN sockets; document that discovery requires one live connection, with physical access as the fallback.
- **Re-dump UI after every navigation.** Acting on coordinates from a stale hierarchy once opened the wrong app entirely (a home-screen tap masquerading as an in-app row).
- **Gateway truncation changes how you consume big results.** The HTTP MCP gateway truncated 30 KB UI dumps into a paginated ref; keeping a local raw copy of the dump made analysis trivial and avoided ref paging.
- **Self-healing retries must be bounded and idempotent.** One reconnect-and-retry cycle, gated on device-gone error patterns, prevents both silent staleness and retry storms.