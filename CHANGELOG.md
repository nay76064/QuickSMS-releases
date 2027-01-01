# Changelog

All notable changes to **QuickSMS** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Every release corresponds to a `vX.Y.Z` tag in this repository, and the release
workflow turns the matching section below into that release's notes.

Source (private): https://github.com/nay76064/QuickSMS

Rules the release workflow enforces (it fails the tag otherwise):

- the heading must be exactly `## [X.Y.Z]` **starting at column 1** (no indent,
  no bullet, no extra text before the bracket);
- the section body must be non-empty;
- CRLF line endings are tolerated, an empty section is not.

## [Unreleased]

## [1.5.0] — 2027-01-01

### Added

- **Dual-edition SMS/MMS builds** from one source tree. The SMS edition remains
  fully offline with no `INTERNET`, `RECEIVE_MMS`, or `RECORD_AUDIO` permission.
  The MMS edition adds optional one-to-one MMS behind a default-off runtime
  switch, including sending and receiving text with optional subjects, safe
  attachment cards, image compression, and local audio recording/playback.
- **Shared SMS/MMS data model** with a unified Room schema and migration path,
  preserving conversations, drafts, trash, OTPs, notifications, and existing SMS
  data across editions.
- **Release safety checks** for both release editions: signer fingerprint,
  package and version matching, manifest permission boundaries, SHA-256
  checksum assets, and the < 10 MB APK size gate.

### Changed

- Unified composer and thread UI now supports MMS attachments, voice notes,
  audio playback, and clearer send/download states while keeping MMS disabled by
  default.
- Improved timestamp handling, Burmese localization overlays, composer insets,
  conversation ordering, and attachment rendering.

### Notes

- Both editions share package `com.quicksms` and the same signing identity.
  Installing one replaces the other in place; they cannot be installed side by
  side.
- This release includes both the SMS and MMS editions under explicit maintainer
  approval for hands-on testing; carrier verification of MMS remains a separate
  quality check and is not claimed as completed.

## [1.4.0] — 2026-12-30

### Added

- **Recoverable Trash** for deleted conversations, with a redesigned empty state and restore support.
- **Dynamic message composer** shared by the thread and new-message screens: microphone indicator when empty, Send action with SMS/MMS label, clear (x) action, and a dismissible attachment preview card.

### Fixed

- Messages no longer disappear during provider sync, and restored conversations stay intact.
- Compose contact picker filtering and message box placement above the keyboard.
- Removed the background panel around the new-message composer.

## [1.3.0] — 2026-12-30

### Added

- **In-app notification settings** mirroring Android's notification page:
  app-wide controls for showing notifications, badges, floating notifications,
  lock-screen notifications, sound, vibration, and LED light, plus an
  **Incoming messages** category for its floating, sound, vibration, LED, and
  lock-screen preferences.

### Changed

- Disabling **Show notifications** now also disables and greys out dependent
  notification options and revokes their effective permissions until
  notifications are re-enabled. The same master-switch behavior applies to the
  **Incoming messages** category and to the test notification action.

## [1.2.1] — 2026-12-29

### Fixed

- Restore deleted messages and conversations reliably when using Undo.
- Preserve message stars and conversation pins during restoration, and report restoration failures.

## [1.2.0] — 2026-12-28

### Added

- **Recipient picker** with recent senders, contacts, and contact groups; group
  selection can address all group members.
- **SIM selection** on the new-message screen and file attachment through
  Android's file picker and messaging-app share flow.
- **Message management** with multi-select, Select All, copy, forward, share,
  star, details, and delete actions.
- **Conversation management** with Select All, pinning, and a compact selection
  toolbar for smaller screens.
- **Message links** with handoff to the system browser, mail app, or dialer.

### Fixed

- Conversation pin and message star state persist across app restarts.
- Message deletion and restore keep the local database synchronized with the
  system SMS provider.
- Conversation and message selection controls remain visible on narrow screens.


## [1.1.0] — 2026-12-27

### Added

- **Recipient picker** with recent senders, contacts, and contact groups; group
  selection can address all group members.
- **SIM selection** on the new-message screen and file attachment through
  Android's file picker and messaging-app share flow.
- **Message management** with multi-select, Select All, copy, forward, share,
  star, details, and delete actions.
- **Conversation management** with Select All, pinning, and a compact selection
  toolbar for smaller screens.
- **Message links** with safe handoff to the system browser, mail app, or dialer.

### Changed

- Conversation and message selection actions now use responsive overflow menus
  so selection counts and controls remain visible on narrow screens.

### Fixed

- Conversation pin and message star state now persist across app restarts.
- Message deletion and restore keep the local database synchronized with the
  system SMS provider.


## [1.0.1] — 2026-12-27

Maintenance release. **No app-code changes** — the APK behaves exactly as
1.0.0; only build configuration and documentation changed. The version bump
itself is required so `versionCode` strictly increases for a build installed
over 1.0.0.

### Changed

- **Release builds now fail fast when signing is misconfigured.**
  `assembleRelease` aborts before any task runs if the keystore path is
  unset, points at a file that does not exist, or the password is absent —
  instead of silently emitting an unsigned APK (which had actually happened;
  it was recorded in `docs/size-report.md`).
- **Signing credentials resolve from three sources in order**: Gradle
  properties (`QUICKSMS_STORE_*` / `QUICKSMS_KEY_*` in
  `~/.gradle/gradle.properties`), then `keystore.properties`, then the
  `QUICKSMS_KEYSTORE_*` environment variables used by CI. The Gradle
  property names existed but were never read, so a working credential set
  was invisible to the build.

### Documentation

- **Google Play Protect sideloading findings** recorded in
  `docs/RELEASING.md`. Play Protect hard-blocks *any* sideloaded APK that
  declares SMS permissions: an 8 KB APK containing no code at all
  reproduced the identical "App blocked to protect your device" dialog from
  `READ_SMS` alone, while `READ_CONTACTS` only produced "App scan
  recommended". Signature verification passes and the local malware scan
  reports the file clean, so this is policy, not a defect in the build —
  and `adb install` of the same APK succeeds because shell installs are
  exempt. The fresh-install smoke test now marks `adb install` as required.
- `README.md` corrected to describe the credential resolution order above.

## [1.0.0] — 2026-12-09

First release. Fully offline default SMS app (SPEC v1.0, M0–M12).

### Added

- **Default SMS app** — role-based onboarding with a plain-language status
  banner when the role is missing; reliability checklist with ColorOS/MIUI
  autostart and battery-optimization guidance.
- **Conversations** — paged list (All / Unread), read/unread counts,
  day-grouped thread view, swipe actions, multi-select delete with undo.
- **OTP handling** — §8.1 detection (labeled, context, alphanumeric,
  bare-6 with false-positive guards, Burmese numerals), high-importance
  `otp` channel, lockscreen-visible notification with **Copy code** /
  **Open** actions, OTP card in the thread, optional auto-copy.
- **Dual SIM** — per-SIM incoming labels, per-thread SIM picker, default-SIM
  preference with graceful fallback when the saved SIM is removed.
- **Sending** — delivery-report option, 3-attempt retry on failure with a
  permanent FAILED state, failed-message retry from the thread.
- **Search** — debounced full-text search with in-thread highlight.
- **Blocking** — blocklist with manual number entry; blocked messages are
  stored, marked read, hidden, and never notified.
- **Localization** — English + Burmese (system-font-first), per-app language
  setting independent of the system locale.
- **Appearance** — light/dark/system tri-state theme.
- **First-run import** — one-shot WorkManager import of the existing
  `content://sms` mailbox with a low-priority progress notification.

### Security & privacy

- **No network access** — the app declares no `INTERNET` permission
  (build-asserted); nothing ever leaves the device.
- `android:allowBackup="false"`; no telemetry, no analytics, no accounts.
- Clipboard OTP writes are marked sensitive on API ≥ 33.

### Fixed during device acceptance (M11)

- **Copy code could copy a reference number instead of the OTP**: senders
  that append `(ref.1224)` *after* the code (`OTP is 888514 (ref.1224)`)
  tripped the §8.1.2 "last token" heuristic. Reference-labeled tokens are
  now excluded (SPEC §8.1.2 amended; +4 unit tests).
- **Expedited import crashed on Android 7–11 (API 24–30)**: WorkManager's
  expedited path calls `CoroutineWorker.getForegroundInfo()`, whose default
  implementation throws. Overridden in `ImportWorker`.
- **Snackbar notice was never shown on the compose screen** after a
  default-SIM fallback: the notice was consumed before the effect could
  render it.

### Notes

- APK SHA-256: `6b582f6a7764ed977c6061d20113c42e661992faa81ac7e35fbedda96b57bc96`

[1.0.1]: https://github.com/nay76064/QuickSMS-releases/releases/tag/v1.0.1
[1.0.0]: https://github.com/nay76064/QuickSMS-releases/releases/tag/v1.0.0
