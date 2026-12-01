# TBFDesk 1.4.28 (Flutter only: Windows + Ubuntu) and server 1.1.21 — 2026-12-02

Client branch `nemo-tdd-flutter`, server branch `nemo-tdd`. **From this release on only the Flutter
UI ships.** The Sciter UI is retired (last Sciter release: 1.4.27).

## Before you upgrade — checklist
1. **Machines you never explicitly allowed or blocked.** Server 1.1.20 treated them as *blocked*
   (a database bug); 1.1.21 treats them as *open*: they lose that implicit restriction, leave the
   block list every machine receives and may control others. Decide **Allow** or **Block** for each
   before you upgrade (on 1.1.20: the Access column shows no decision). After the upgrade the Peers
   view shows a banner and an "Undecided" filter for them.
2. **Machines with a direct endpoint ("Reachable at") now require server-signed sessions**
   (Global client defaults → "Require server-signed sessions on machines with a direct endpoint",
   on by default). Every controller that connects to such a machine needs client 1.4.14 or newer
   (1.4.28 for typed addresses and the outage grace), **Key auth = device key** (not "server key
   only") and, where your server requires sign-in, a signed-in user. If that is not true yet,
   untick the switch before upgrading and turn it on later.
3. **Clocks:** NTP on every client. 1.1.21 fixes the clock bug behind most "server key only"
   entries (the device-key check now uses your "Allowed clock difference").
4. **Order:** install client 1.4.28 first, then server 1.1.21 (1.4.28 works with server 1.1.20).
5. **Sciter machines** get nothing from the update channel any more: install the Flutter package on
   them by hand (keeps ID, keys, settings). The dashboard's grey "Sciter" badge shows which ones.
6. After the server upgrade, **reload every open dashboard tab**.

## Files
| | |
|---|---|
| Windows (x64) installer | `tbfdesk-flutter-1.4.28-x64-install.exe` |
| Ubuntu 26.04, offline | `tbfdesk-flutter-1.4.28-ubuntu26.04-install.run` |
| Ubuntu 24.04, offline | `tbfdesk-flutter-1.4.28-ubuntu24.04-install.run` |
| Debian/Ubuntu package | `tbfdesk-flutter-1.4.28-amd64.deb` |
| Server | `tbfdesk-server-1.1.21-install.run` (`sudo ./… --update`), `tbfdesk-server-1.1.21-linux-x86_64.tar.gz` |

Every file has a `.sha256`, plus `SHA256SUMS`.

## Client 1.4.28
**Shown in the window**
- "Version 1.4.28" above the build line (main window, gates, sign-in).
- The applied policy next to "Registriert" ("Richtlinie: <name>", own device settings, global
  defaults, or the signed-in user's policy), live; desktop and Android.
- A refused policy names the real reason: clock off, no device key, key waiting for approval /
  denied, key not accepted (before, a clock warning could hide a missing key).

**Sessions**
- Display buttons (1, 2, …, all) sit directly in the toolbar; "Jeden Bildschirm in einem eigenen
  Fenster anzeigen" moved into the display-mode menu.
- Every TBFDesk behaviour built in Sciter is now in Flutter (desktop + Android): Settings hidden
  behind the device-key / sign-in gates, sign-in gate back after a revoked session, packed display
  subsets in "all"/span, lit display buttons, display windows named + "all in one window", closing
  the session window closes its display windows, fit in multi-display modes, full screen on the right
  monitor, fail-closed address book, "Already connected", OTP length at once, managed notes, Android
  host permission switches locked by policy, Android "Clear permanent password", and more
  (PARITY-GAPS P40).
- Ubuntu: the windows run under XWayland (span / one window per monitor / incoming-session window top
  right and on top); the "use X11" card is gone; two identical monitors on a remembered screen
  selection no longer show monitor 1 twice.

**Security**
- A typed IP / host:port must prove a key your server vouches for before anything is sent (a fake
  host could get the login before).
- A removed machine keeps no advantage: on its next check-in it receives a notice signed by your
  server, deletes all cached access data (direct addresses, knock keys, peer keys, session
  permissions, default password) and shows "This computer was removed …; import a new setup
  string". Cached access data also expires 7 days after the last successful check-in; restrictions
  ("outgoing disabled", blocked IDs) stay. Per-machine knock keys are no longer stored in clear.
- Outage grace: a PC that requires server-signed sessions keeps accepting a controller's last
  permission while it cannot reach your server itself (up to 7 days); every such login is reported
  to the server afterwards.
- The PC's permission check uses your "Allowed clock difference".

**Install / uninstall**
- Windows uninstall asks "Also delete TBFDesk's configuration?" (default No; `--purge-config` /
  `--keep-config` for unattended uninstalls). Uninstall no longer leaves dead tray icons.
- Ubuntu: the one-file installer and `sudo tbfdesk --import-setup <file>` use the new key without a
  manual restart; `tbfdesk` command added; `apt purge tbfdesk-flutter` deletes the configuration;
  the offline installer works with `sudo sh` and reinstalls the same version.
- Fixed: after a blocked machine is allowed, its open window could keep "outgoing disabled" until
  restarted.

## Server 1.1.21
- **Remove machine** (Peers and Settings → Device keys) removes a machine everywhere after a dialog
  that lists everything: registration, device keys, policy assignment, access lists, endpoint, knock
  key. The ID stays **blocked** ("Removed (kept blocked)" filter; "Lift block (forget)" re-admits),
  its server connections close, its relay sessions end within ~3 s, and its next check-in gets the
  signed "removed" notice. The dialog offers new knock keys for the machines whose addresses it knew
  (new router entries shown once — update the routers yourself).
- Access badge is the button: allowed → Block (confirm), blocked → Allow, open/unapproved → Approve /
  Block.
- Lists refresh immediately after every change; filter for Device Policy Assignment; device-key
  label as alias; hostnames in the ACL table; "Version 1.1.21 · Build …" in the header.
- Key auth says **why** a machine is "server key only" (no key / not registered / other ID / clock
  ±N s / approval pending).
- Fixes: device-key check used a fixed clock window ("server key only" with a 1–2 min clock
  difference); never-decided machines were treated as blocked; "company only" now also covers direct
  sessions; a database failure during a check-in hands out nothing.
- Defaults: LAN discovery off for managed clients; server-signed sessions on machines with a direct
  endpoint (switchable); both settable per named/device policy.
- Linux one-file installer and install.sh restart the service after the import.

## Verified in the lab (Windows 11 VM, Ubuntu 26.04 GNOME Wayland VM with two monitors, lab server)
- **Removal, end to end** (Ubuntu controller removed while a relay desktop session and a direct file
  transfer to the Windows target ran): server connection cut after 0.01 s, relay session ended after
  0.6 s, direct transfer ended after 10 s, signed notice + all cached access data deleted after 22 s;
  "removed" screen, also after a restart; new attempts refused (by ID, by typed address; the target
  lists the ID as blocked). "Lift block (forget)" stops the notice; a new one-file installer +
  approval brings the machine back in 26 s without a manual restart.
- **Windows:** install over 1.4.27/1.4.28 keeps ID and keys; uninstall question (No keeps, Yes
  deletes, no question without a desktop, `--purge-config`, RustDesk folders without TBFDesk settings
  untouched); allowing a blocked machine lets its open window connect without a restart; open-port
  rule refuses a client without server permission and lets it through when switched off; version and
  policy line; display buttons in the toolbar; dashboard toggle and filter.
- **Ubuntu:** offline installer with `sudo sh` (also reinstalls the same version); XWayland: span over
  both monitors with toolbar, one window per monitor, incoming-session window top right and on top;
  German keyboard incl. AltGr and numpad, clipboard both ways; identical monitors; one-file installer
  and `tbfdesk --import-setup` use the key without a manual restart; `apt remove` keeps / `apt purge`
  deletes the configuration.
- **Unit tests:** client 185 passed; server 193 + relay 4 passed. Flutter analyze: 0 errors.
- **Reviewed** in several independent adversarial rounds (security, correctness, rollout); every
  finding fixed or listed in OPEN-TODOS.

Not run in the lab: Android (no new APK in this release; the shared Rust and Dart changes are
analyzer- and unit-tested), the outage grace over a real multi-hour server outage (unit-tested), a
typed-address login to a second managed machine (handshake lab-tested, proof unit-tested).
