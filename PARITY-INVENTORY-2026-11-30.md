# Sciter ⇄ Flutter inventory for full equivalence (2026-11-30, read-only source survey)

Operator decision 2026-11-30: Sciter and Flutter must be **equivalent for the user**, and
Windows and Linux as far as the platform allows. Release 1.4.26 shipped only the behaviour
fixes (PARITY-GAPS P22, P25, P26, P28, P30, P32, P33 + the Telegram bot switched off); the
ports below are the plan for **1.4.27**. Line numbers are as of client `1a2d863ee`
(branch `nemo-tdd-flutter`); re-check before editing.

Paths: `dsp` = `flutter/lib/desktop/pages/desktop_setting_page.dart`, `sw` =
`flutter/lib/common/widgets/setting_widgets.dart` (not `desktop/widgets/`), `dlg` =
`flutter/lib/common/widgets/dialog.dart`, `cfg` = `libs/hbb_common/src/config.rs`, `ui_i` =
`src/ui_interface.rs`, `ffi` = `src/flutter_ffi.rs`, `conn` = `src/server/connection.rs`.
hbb_common lists: DS = KEYS_DISPLAY_SETTINGS, LS = KEYS_LOCAL_SETTINGS, S = KEYS_SETTINGS,
B = KEYS_BUILDIN_SETTINGS. Only keys in these lists can be pushed or locked by the
management policy (`option_scope`, `nemo_management_client.rs` ~1521).

## The structural fact behind most gaps

The Sciter build is `default = ["use_dasp","nemo-management-client"]` **without `flutter`**,
and the same binary is the Sciter host's service. Every `#[cfg(feature="flutter")]` path is
therefore missing on **Sciter-built hosts** too, not only in the Sciter UI:
- `access-mode` is not enforced (`conn` ~2569-2585) → PARITY-GAPS P34.
- Remote printer service + job IPC (`src/server.rs` ~78/140-156, `ipc.rs` ~462) and the
  controller-side job action (`io_loop.rs` ~1986-2015) → P35.
- user-default options, trusted-device list/remove/clear, unlock PIN get/set,
  `check_super_user_permission` (`ui_i` ~1318, 1456-1466, 1833-1875).
- Switch sides (`ui_session_interface.rs` ~1513-1550 real body flutter-only; peer side
  `conn` ~4016-4033).
A Sciter checkbox for one of these does nothing until the Rust gate is lifted.

Sciter has two binding lists: the main window (`src/ui.rs` dispatch ~1136-1280: has
`get/set_option`, `get/set_local_option`, `get/set_peer_option`, `is_option_fixed`,
`get_builtin_option`, 2FA functions) and the session window (`src/ui/remote.rs` ~1225-1320:
`toggle_option`/`get_toggle_option`, `get_option`/`set_option` = per-peer, `send_mouse`,
`switch_display`, `get_remember`, `login`, voice call request/close, printer names). Each
Sciter session window is its own process; LocalConfig is a per-process cache, so local
options written from a session process can be overwritten by the main window's copy.

## Settings (P16, P18-P21, P24)

### P16 defaults for new sessions (user-default store `_default.toml`, all DS)
Applied through PeerConfig serde defaults → only for peers whose `.toml` lacks the field.
`get/set_user_default_option` are flutter-gated (`ui_i` ~1456-1466): new Sciter binding needed.
Works in a Sciter session once set: view_style, image_quality, custom_image_quality,
custom-fps, codec-preference, view_only, show_remote_cursor, follow_remote_cursor,
follow_remote_window, show_quality_monitor, disable_audio, enable-file-copy-paste,
disable_clipboard, lock_after_session_end, privacy_mode, i444, reverse_mouse_wheel,
swap-left-right-mouse, terminal-persistent.
**Dead in Sciter (Dart-only consumers):** scroll_style (+ edge thickness), trackpad-speed,
show_monitors_toolbar, collapse_toolbar, zoom-cursor, displays_as_individual_windows,
use_all_my_displays_for_the_remote_session — need a Sciter behaviour first, or map to the
TBFDesk display modes (`nemo-display-mode`), or mark n/a.

### P18 incoming access (main config)
| key | enforcement | note |
|---|---|---|
| access-mode | `conn` ~2569 **flutter-gated** → P34 | precedence: management/hbbs grant > access-mode > enable-*; "full" overrides a policy-pinned enable-*=N unless access-mode is pinned too |
| allow-numeric-one-time-password | `password_security.rs` ~23-30 | done in 1.4.26 (P28) |
| allow-only-conn-window-open | `conn` ~1438-1444 | works for the Sciter main window |
| allow-auto-disconnect / auto-disconnect-timeout | `conn` ~5665-5677, read at login | server side, both UIs; validate minutes (0/junk → 10) |
| allow-hide-cm | `password_security.rs` ~88-92, only on custom clients (`ipc.rs` ~873) → dead in TBFDesk | **security: do not add a setter in either UI** (invisible sessions with `nemo-disable-local-password`) |
| allow-remote-cm-modification | Flutter CM only | porting weakens Sciter's click-time guard — keep Sciter's behaviour, decide with the operator |

### P19 2FA extras
- enable-trusted-devices (S, default ON): `conn` ~2846-2871 (90-day bypass). List/remove/
  clear: `ffi` ~2934-2942 → `ui_i` ~1852-1875 (flutter-gated) → `ipc.rs` ~1695-1712 (service
  side not gated). Sciter: none → P36 (security).
- Telegram bot: **switched off in 1.4.26** (`auth_2fa::TELEGRAM_BOT_ENABLED`,
  `kNemoTelegramBotEnabled`); "bot" is a script secret.
- Unlock PIN / settings lock: PIN in Config2 (encrypted at rest), returned in plaintext over
  IPC, compared in Dart. Sciter has no settings lock → P37; port with a Rust
  `verify_unlock_pin(pin) -> bool`.

### P20 general / network
| key | store | enforcement | Sciter port |
|---|---|---|---|
| enable-udp-punch / enable-ipv6-punch | local, explicit Y/N | `client.rs` ~511/519 via `common.rs` ~1336; '' = off unless rustdesk.com | rows must write Y/N (bool2option) |
| keep-awake-during-outgoing-sessions | local, default ON | **Dart only** (WakelockPlus) | needs a Rust wakelock per outgoing session |
| allow-ask-for-note | local | **Dart only** (end-of-session prompt `dlg` ~1595-1720) | port the prompt |
| enable-check-update | local, default ON | `common.rs` ~1005, Sciter already calls it at start | row only; low risk (signed manifest from the management server); never confuse with allow-auto-update (POLICY_DENIED) |
| allow-linux-headless | main | `platform/linux.rs` ~216 | row only (Linux) |
| enable-directx-capture | main, default ON | `codec.rs` ~881 | row only (Windows) |
| show-selinux-help-tip | local | Dart only (home card) | card in index.tis (Linux) |
Sciter's "local" row kind reads `== "Y"` — wrong for default-ON keys; use option2bool rules.

### P21 remote printer (Windows) → see P35 for the Rust gates
Keys: enable-remote-printer (S), printer-incomming-job-action, printer-selected-name,
allow-printer-auto-print (local), allow-printer-dialog-save (Dart only). Sciter today:
`printer.tis` prompt with a printer `<select>` on every job; no default-printer, save,
dismiss or auto-print. Porting auto-print relaxes Sciter's prompt-every-job default.

### P24 build-time / admin options (all B except disable-discovery-panel = LS)
hide-security-settings, hide-network-settings, hide-remote-printer-settings, hide-help-cards,
hide-username-on-card, remove-preset-password-warning, main-window-always-on-top,
disable-discovery-panel: Dart-only readers; a policy CAN push B keys, so a policy-set hide-*
already diverges. allow-deep-link-*: Android/iOS only (n/a on desktop).

## Session / menus (P17, P23, P27)

### P17 session menu
| item | Sciter today | port |
|---|---|---|
| View mode (view-only) | read only (`header.tis` ~96) | .tis menu + local input gating + disabled items (Flutter gates input in Dart) |
| Show my cursor | none | .tis; turning it on turns view-only on; Windows/macOS/Linux peers |
| Zoom cursor | Sciter always scales (= ON) | .tis: factor 1 when off |
| swap-left-right-mouse | none | .tis menu only (Rust already applies it) |
| Reverse mouse wheel | none | new remote.rs binding `get/save_reverse_mouse_wheel` (Rust applies it) |
| terminal-persistent | no in-app terminal (native console) | Rust: set the flattened `PeerConfig.terminal_persistent` |
| privacy-mode implementation | entry removed; `togglePrivacyMode` passes "" | .tis submenu (TBFDesk: only while active) |
| FPS in custom quality | bitrate only (`header.tis` ~661-684) | new binding `set_custom_fps` (+ public-server/direct rule) |
| OS login remembers user | empty fields, no remember | .tis checkbox → peer options os-username/os-password (do NOT port Flutter's showSetOSAccount bug: saves the username as password) |

### P23 address book extras (all local options, main window)
sync-ab-with-recent-sessions (Flutter: every 3 s, adds missing peers + merges, book alias
wins; Sciter `updateAbPeer` is always on, newest session only, never adds, and lets the
recent alias win — opposite rule), sync-ab-tags (sort + "Untagged" pseudo-tag),
filter-ab-by-intersection (Sciter: union only; its selection is saved as `selected-tags`),
hideAbTagsPanel. All pure .tis except syncing the peer hash (needs a binding).

### P27 Flutter-only menu entries
Pure .tis: Android-peer Back/Home/Apps (`send_mouse`), file-transfer Search/Clear/Select
all, AB "Add to address book" (+ check that the TBF server accepts POST /api/ab), "Exist in",
voice call UI states (callbacks `onVoiceCall*` are missing in .tis today → each call logs an
error). New bindings: Request elevation (`elevate_direct`/`elevate_with_logon`), Send
clipboard keystrokes (`input_string`), Copy fingerprint (implement `set_fingerprint`),
Resolution (`change_resolution` + marshalling), Virtual display (`toggle_virtual_display` +
`rustdesk_virtual_displays` + live platform additions), voice-call input device, View camera
(`ui.rs` rejects `--view-camera`), Android Volume/Power (KEY_MAP entries). Rust un-gating:
Switch sides. Large port: Relative mouse mode (~1000 lines of Dart logic). n/a on desktop:
Reset canvas. No-op in TBF mode: Edit note. Already equivalent: Select monitor,
"individual windows" / "use all my displays" = TBFDesk display modes windows/span.

## Security notes for the port
1. Do not add `allow-hide-cm` anywhere.
2. Trusted devices are a live gap on Sciter hosts (P36) — highest value of the 1.4.27 list.
3. access-mode: lifting the gate makes any stored value apply at once — audit first (P34).
4. Unlock PIN: verify in Rust, never return it to script (P37).
5. enable-check-update is safe to expose (signed manifest), allow-auto-update stays denied.
