# TBFDesk 1.4.27 (Linux + Windows, Sciter + Flutter) and server 1.1.20 — 2026-11-30

Client commit `c6be4a6b4` (branch `nemo-tdd-flutter`). Server 1.1.20 (branch `nemo-tdd`).
Quick fix release on top of 1.4.26. Clients and server can be updated independently.

## Files
| | Sciter | Flutter |
|---|---|---|
| Windows (x64) installer | `tbfdesk-1.4.27-x64-install.exe` | `tbfdesk-flutter-1.4.27-x64-install.exe` |
| Ubuntu 26.04, offline | `tbfdesk-1.4.27-ubuntu26.04-install.run` | `tbfdesk-flutter-1.4.27-ubuntu26.04-install.run` |
| Ubuntu 24.04, offline | `tbfdesk-1.4.27-ubuntu24.04-install.run` | `tbfdesk-flutter-1.4.27-ubuntu24.04-install.run` |
| Debian/Ubuntu package | `tbfdesk-1.4.27-amd64.deb` | `tbfdesk-flutter-1.4.27-amd64.deb` |
| Server | `tbfdesk-server-1.1.20-install.run` (`sudo ./… --update`), `tbfdesk-server-1.1.20-linux-x86_64.tar.gz` | |

Every file has a `.sha256`, plus `SHA256SUMS`. Installs over older versions and keeps configuration,
ID and device key.

## Client 1.4.27 — fixed
- **"ID does not exist" for an ID that was pasted** (Flutter, Windows + Linux + Android): an ID copied
  from a table or a chat can carry an invisible tab or no-break space in front of it. Flutter removed
  only normal spaces, so it asked the server for "<tab>89229104", which does not exist -- while the
  "direct connection possible" hint (which ignored the tab) looked fine. Flutter now removes every
  kind of whitespace, as Sciter always did. A "Recent sessions" tile created from such a paste works
  again too. Sciter: unchanged (it never had this problem); version number only.

## Server 1.1.20 — new
- **"Refused connections" panel** (Log view): every connection the rendezvous server (hbbs) refuses,
  one row per source address and reason, with the count, first and last time and what it means.
  Before, these were only lines in `/var/log/rustdesk-server/hbbs.log`. Reasons:
  - **no-device-key**: a TBFDesk that was never given a setup string -- it cannot connect or be
    reached until it is provisioned;
  - **legacy-client**: an old TBFDesk/RustDesk version or another program;
  - **no-request**: something connected and sent nothing (often a port scan);
  - **device-key-wrong-id**: a cloned machine, or the same machine after a reinstall with a new ID;
  - device-key-refused / device-key-unreadable / websocket / plaintext-udp (UDP sources can be forged).
  - **Clear** empties the table (e.g. after provisioning the machines it lists). Kept in memory since
    the server start, at most 1024 rows; IPv6 sources grouped by /64.
  - Also in Log → Events as "Refused connection" (red): the first refusal of a row, then at most one
    per hour with the count -- the panel is the place to look, because heartbeat events fill the
    Events list quickly.
- **"Lock the machines after a remote session ends"** is now in the **Global client defaults**
  (checkbox) and in the **named policies** (row "Lock after session end"), besides the device
  policy. The machine locks its own desktop when a remote session to it ends (unless another one is
  still open), enforced by the machine itself; clients 1.4.14 or newer. It is a machine setting now:
  a technician signed in on a machine no longer replaces that machine's lock setting with their own
  policy. Per technician ("sessions of this user lock the remote computer"): planned for the next
  client release (it has to travel with the user's control ticket).

## Verified in the lab
- **ID fix:** Flutter unit test `flutter/test/id_formatter_test.dart` (tab, no-break space, newline,
  relay suffix untouched): 4/4. Field: the operator confirmed the cause by removing the tab by hand.
- **Windows 11:** Flutter 1.4.26 → 1.4.27 → Sciter 1.4.27 → Flutter 1.4.27: ID, key pair, device key and
  relay kept, service running; Flutter 1.4.27 starts (build c6be4a6b4).
- **Linux:** built in the Ubuntu container (build id c6be4a6b4, clean); the four offline installers
  carry the 1.4.27 packages. Not installed in the Ubuntu VM this time (Flutter-only Dart change).
- **Server 1.1.20:** 163 + 3 unit tests (5 new: counting, rate limit, bounded table, IPv6 /64, detail
  cap); live in the lab: a silent port probe and an old-style request show up as two rows
  (no-request, legacy-client) in the new panel and in Events; the API refuses requests without the
  admin token (401). Reviewed through three lenses (abuse/DoS, correctness, information exposure);
  their points are fixed. Built like 1.1.19 (needs glibc 2.34 or newer).
