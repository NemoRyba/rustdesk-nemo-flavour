# TBFDesk 1.4.26 (Linux + Windows, Sciter + Flutter) — 2026-11-30

Client commit `1a2d863ee` (branch `nemo-tdd-flutter`). Server: **1.1.19 is still current** (no
server changes since 1.4.25); its files are attached again unchanged, same checksums as in the
1.4.25 release. Works with server 1.1.18 too, except the machine policies introduced in 1.4.25.

## Files
| | Sciter | Flutter |
|---|---|---|
| Windows (x64) installer | `tbfdesk-1.4.26-x64-install.exe` | `tbfdesk-flutter-1.4.26-x64-install.exe` |
| Ubuntu 26.04, offline | `tbfdesk-1.4.26-ubuntu26.04-install.run` | `tbfdesk-flutter-1.4.26-ubuntu26.04-install.run` |
| Ubuntu 24.04, offline | `tbfdesk-1.4.26-ubuntu24.04-install.run` | `tbfdesk-flutter-1.4.26-ubuntu24.04-install.run` |
| Debian/Ubuntu package | `tbfdesk-1.4.26-amd64.deb` | `tbfdesk-flutter-1.4.26-amd64.deb` |
| Server (unchanged 1.1.19) | `tbfdesk-server-1.1.19-install.run` (`sudo ./… --update`), `tbfdesk-server-1.1.19-linux-x86_64.tar.gz` | |

Every file has a `.sha256`, plus `SHA256SUMS`. Installs over older versions and keeps
configuration, ID and device key; Sciter and Flutter can be installed over each other.

## Changed — the two UIs behave the same
- **Mouse pointer over the remote (Flutter, Windows + Linux):** until the remote sends its pointer
  shape, the normal arrow is shown, as in Sciter — no more blue dot in a blue circle.
- **Theme:** both UIs use one per-user setting with **Light / Dark / Follow system** (Sciter:
  Settings → General; the ⋮ "Dark Theme" entry switches light/dark). A dark theme chosen in an
  older Sciter build is kept.
- **Numeric one-time password** (digits only) can now be switched in Sciter too (Settings →
  Password). In both UIs the change takes effect at once with a new one-time password.
- **One-time password while the service is stopped:** Sciter shows "-" like Flutter (the password
  changes anyway when the service starts again).
- **Recent key combinations** ("Send key combination") are remembered per remote computer in
  both UIs.
- **Information boxes from the remote computer** (e.g. "virtual display" errors): Close in Sciter
  only closes the box; the session goes on (as in Flutter; before, Sciter ended the session).
- **Flutter settings:** the service Start/Stop button is greyed when the administrator fixed it
  (as in Sciter).

## Security
- **Telegram 2FA bot switched off** (it sent each login's 2FA code, the device ID and the
  connecting IP address to api.telegram.org): no login sends anything there, also with a bot an
  older Flutter build stored; the setting is hidden.

## Known open issues (field reports 2026-11-24)
- **Why one remote (Sciter 1.4.21, locked) sends no pointer shape** is still being traced; 1.4.26
  only shows the normal arrow in that case instead of the dot. Please send that remote's server log
  lines with `mouse_cursor`.
- **PrtScr inside a Windows → Windows session**: the key goes to the remote (by design; the local
  PC takes no screenshot), but the remote's screenshot does not come back through the clipboard in
  the field. Not reproduced in the lab yet; please test "PrtScr in the session, then Ctrl+V in Paint
  on the remote".

## Next (1.4.27)
Full Sciter ⇔ Flutter equivalence: the settings and session-menu features only Flutter has today
(defaults for new sessions, access mode, auto-disconnect, trusted-device management, settings PIN,
remote printer, view-only / zoom cursor / voice call / resolution menus, address-book extras, …).
See `PARITY-GAPS.md` and `PARITY-INVENTORY-2026-11-30.md`.

## Verified in the lab (Windows 11 VM, Ubuntu 26.04 GNOME Wayland VM with two monitors)
- **Windows upgrade chain:** 1.4.25 Flutter → 1.4.26 Flutter → 1.4.26 Sciter → 1.4.21 Sciter (the
  version on pc10) → 1.4.26 Sciter → 1.4.26 Flutter: ID, key pair, device key and relay server kept,
  service running after every step.
- **Windows Sciter automated GUI test** 8/8 (installs over the existing version, registers, ⋮ menu,
  Settings, no script errors, policy in sync).
- **Sciter settings, clicked as a user:** Light / Dark / Follow system (dark applies at once); numeric
  one-time password (the password turned into digits at once); service off → "-" in the password
  field, back on → a new password. Flutter installed afterwards shows the same dark theme and numeric
  password (one shared setting each).
- **Ubuntu 26.04:** offline installer 1.4.25 Sciter → 1.4.26 Sciter ("configuration kept", ID and keys
  unchanged); "Follow system" follows GNOME's dark style; Flutter 1.4.26 over Sciter (configuration
  kept, same theme) and back.
- Sciter ⇔ Flutter source check (`tests/parity`): nothing unaccounted.

Not run in the lab (source-checked and analyzer-clean only): the arrow instead of the blue dot (needs a
remote that sends no pointer at all), per-computer key combinations in Flutter, the Close behaviour of
the remote's information boxes, sessions (Sciter's session code is unchanged apart from that Close
rule). The Ubuntu 24.04 installers carry the same `.deb` as the 26.04 ones and were built, not
installed. Android: no new APK.
