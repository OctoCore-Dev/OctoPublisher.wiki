# Google Play Module (`playstore`)

The Google Play module automates the distribution of Android App Bundles (`.aab`) and APKs (`.apk`) using the official **Google Play Developer API (v3)**.

---

### Prerequisites & Credentials

1. **Google Play Console Account**: An active developer account with application created.
2. **Google Cloud Project**: Linked to Google Play Console with Google Play Android Developer API enabled.
3. **Service Account Key**: A service account key JSON file with release management permissions.

Required fields:

| Field | Flag | Environment Variable | Description |
| :--- | :--- | :--- | :--- |
| **Package Name** | `--package-name` | `PLAY_PACKAGE_NAME` | Android Application ID (e.g., `one.obxodka.app`) |
| **Service Account JSON** | `--service-account` | `PLAY_SERVICE_ACCOUNT_JSON` | Path to service account `.json` key file |
| **Track** | `--track` | `PLAY_TRACK` | Target distribution track (default: `internal`) |

---

### Commands Overview

```text
Commands:
  publish       Upload AAB/APK bundle and assign to track
  tracks        List available release tracks and current versions
```

---

### 1. `publish` Command

```bash
octopublish playstore publish \
  --bundle "./android-dist/app-release-Signed.aab" \
  --package-name "one.obxodka.app" \
  --service-account "./keys/play-service-account.json" \
  --track "internal" \
  --notes "./packaging/whatsnew/whatsnew-ru-RU"
```

#### Available Tracks:
- `internal`: Internal app sharing / internal testing.
- `alpha`: Closed testing track.
- `beta`: Open testing track.
- `production`: Public Google Play Store release.

#### Localized Release Notes:
Supports the same `--notes-dir` option as Microsoft Store:
```bash
octopublish playstore publish \
  --bundle "./app.aab" \
  --package-name "one.obxodka.app" \
  --service-account "$PLAY_KEY_PATH" \
  --track "beta" \
  --notes-dir "./packaging/whatsnew"
```
OctoPublisher maps locale directories (`whatsnew-ru-RU` -> `ru-RU`, `whatsnew-en-US` -> `en-US`) to the corresponding track release notes.
