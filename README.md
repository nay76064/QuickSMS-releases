# QuickSMS

A fast, **fully offline** default SMS app built for instant OTP delivery.
No internet permission, no accounts, no telemetry — messages never leave
the device.

**⬇ Download the signed APK from the [latest release](https://github.com/nay76064/QuickSMS-releases/releases/latest)**

## Features

- **Default SMS app** with plain-language onboarding and a reliability
  checklist including OEM-specific autostart/battery hints.
- **OTP-first notifications**: detection rules, high-importance `otp`
  channel, lockscreen **Copy code** / **Open** actions, OTP card in the
  thread, optional auto-copy.
- **Dual SIM**: per-SIM incoming labels, per-message SIM picker, default-SIM
  preference with fallback when the saved SIM disappears.
- **Conversations**: paged list, All/Unread filters, day-grouped threads,
  swipe actions, multi-select delete with undo, debounced search.
- **Sending**: delivery reports, 3-attempt automatic retry, explicit
  permanent-FAILED state, tap-to-retry.
- **Blocking**: blocklist — blocked messages are stored, marked read,
  hidden, and never notified.
- **English + Burmese**, light/dark/system theme, first-run import of the
  existing mailbox.
- **Zero network**: no `INTERNET` permission (build-asserted),
  `android:allowBackup="false"`.

## Install

1. Download `app-release-<version>.apk` from the
   [Releases page](https://github.com/nay76064/QuickSMS-releases/releases).
2. Open the file on your Android device and allow installation from that source
   when prompted (sideload).
3. Requires **Android 24** or newer.

Every build is signed with the same certificate, so updates install in place —
no uninstall, no data loss.

### Verify your download

- **Signing certificate** — every release APK must present this SHA-256 digest:

  `75504cd32c9e379ffd35788df58e7654ca9577c62f8450a8c0f7eecb181f24b1`

  ```bash
  apksigner verify --print-certs app-release-<version>.apk   # compare the SHA-256 digest
  ```

- **File checksum** — each release ships a `.sha256` asset next to the APK, and
  the release notes repeat the digest:

  ```bash
  sha256sum -c app-release-<version>.apk.sha256
  ```

## App info

| | |
|---|---|
| Android package | `com.quicksms` |
| Current version | see the [Releases page](https://github.com/nay76064/QuickSMS-releases/releases/latest) |
| Platform | Android 24 or newer; `versionCode` increments on every release |
| Source code | Not published — this repository distributes binaries only |
| License | Proprietary — see [LICENSE](LICENSE) |
| Privacy | [PRIVACY.md](PRIVACY.md) |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |

## Cutting a release (maintainers)

Releases are built from the private source repository
(`nay76064/QuickSMS`); this repository publishes them.

The short version, from the source-repo clone:

```bash
RELEASES_DIR=../QuickSMS-releases scripts/release.sh --tag vX.Y.Z
```

It validates the version fields and the CHANGELOG section, builds, checks the
signer fingerprint, pushes the source tag and waits for preflight, pushes the
releases tag, uploads the APK and its `.sha256` to the **draft** release, and
publishes only after both assets are attached. `--resume` continues an
interrupted run.

Manual order (identical, and every doc uses it):

1. **Source repo** — bump `versionCode`/`versionName`, build, verify the signer
   fingerprint, commit on `main`.
2. **This repo** — add a `## [X.Y.Z] - YYYY-MM-DD` section to
   [CHANGELOG.md](CHANGELOG.md) (heading at column 1, non-empty body, APK
   SHA-256 under `### Notes`), commit and push.
3. **Source repo** — tag and push, then wait for the preflight to pass:

   ```bash
   git tag -a vX.Y.Z -m "QuickSMS vX.Y.Z" && git push origin vX.Y.Z
   ```

4. **This repo** — tag and push. The [release workflow](.github/workflows/release.yml)
   creates or updates a **draft** Release from that CHANGELOG section. Re-running
   it never creates a second draft.
5. **Attach and publish** — upload the APK and `.sha256` to the draft (by
   release id; drafts are not reachable by tag), verify both assets, then
   publish. `scripts/release.sh` does this automatically.

If the workflow fails, nothing is published and `/releases/latest` does not
move. Fix the cause on `main`, delete any leftover draft, temporarily disable
the *Release tags are immutable* ruleset (Settings → Rules), delete and
re-create the tag, then re-enable the ruleset.

Keystores, signing passwords and other credentials never leave the
maintainer's machine and are never committed here (see [.gitignore](.gitignore));
APKs are attached to GitHub Releases, never committed to git.

## Security

Report a vulnerability privately — see [SECURITY.md](SECURITY.md).

## License

Proprietary software. Free to download and use personally; the source code is
not published, and redistribution or modification is not permitted. See
[LICENSE](LICENSE) for the full terms.
