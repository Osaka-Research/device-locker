# Device Locker

Self-hosted kiosk lock for Android tablets and Meta Quest headsets — pin devices fullscreen with remote browser control, offline admin PIN fallback, and silent OTA APK updates with zero MDM subscription.

[![Release](https://img.shields.io/github/v/release/Osaka-Research/device-locker)](https://github.com/Osaka-Research/device-locker/releases)
![Platform](https://img.shields.io/badge/platform-Android%208.0%2B%20%7C%20Meta%20Quest-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/app-Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Server](https://img.shields.io/badge/server-Node.js%20%2B%20Express-339933?logo=node.js&logoColor=white)
[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/device-locker)](https://github.com/Osaka-Research/device-locker/stargazers)

```mermaid
flowchart LR
    Admin["Admin Browser / curl"] -->|"x-admin-key<br/>POST /lock, /unlock, /app/publish"| Server["Express Server (:3000)<br/>devices.json & releases/"]
    Device["Android Tablet / Meta Quest<br/>MainActivity + Device Owner"] -->|"GET /status/:deviceId (10s)"| Server
    Device -->|"GET /app/latest (5m)"| Server
    Server -->|"SHA-256 verified APK"| OTA["UpdateManager<br/>Silent PackageInstaller"]
    OTA --> Device
    PIN["Offline Admin PIN<br/>(SharedPreferences)"] --> Device
```

[Quick Start](#quick-start) · [Why Device Locker](#why-device-locker) · [Features](#features) · [Enrollment](#enrollment) · [Meta Quest Setup](#oculusmeta-quest-setup) · [Remote Updates](#remote-app-updates) · [How It Works](#how-it-works) · [API & Configuration](#api--configuration)

---

## Why Device Locker

Keeping demo tablets or VR headsets locked down normally means paying per-device cloud MDM fees or relying on managed Google Play. Worse, if Wi-Fi drops, cloud-only locks leave on-site staff unable to unlock hardware.

| Capability | Device Locker | Cloud MDM / Managed Play | Built-in Android Screen Pinning |
| :--- | :--- | :--- | :--- |
| **Hosting & Cost** | Self-hosted Node/Express + JSON file, free | Cloud SaaS, per-device subscription | On-device only, free |
| **Lock Strength** | OS Lock Task via Device Owner (`dpm`) | OS Lock Task via Device Owner | Soft lock (Back + Recents exits) |
| **Offline Unlock** | Local admin PIN stored on device | Often requires network check-in | Device lockscreen PIN |
| **App Updates** | Silent self-update via `PackageInstaller` + SHA-256 | Cloud MDM / Play Store | Manual APK reinstall |
| **Meta Quest Support** | Sideload + `adb` Device Owner | Dedicated enterprise MDM plans | Not designed for Quest kiosks |

---

## Features

- **Hardware-grade kiosk lock**: Uses Android Device Owner + `startLockTask()` (`com.harvest.devicelocker/.AdminReceiver`) to pin the fullscreen lock screen, swallow Back presses while locked, block Home/Recents/status bar, and auto-launch on boot via `BootReceiver`.
- **Browser-based fleet control**: Single-file Express server (`server/server.js`) serves an admin web UI at `/` and persists `{ locked, lastSeen }` state to `server/devices.json` with no external database.
- **Offline admin PIN fallback**: Enforces a local PIN (default `1234`) when the server is unreachable, with a hidden 7-tap menu on the title text (`DEVICE LOCKED` / `DEVICE UNLOCKED`) to edit the server URL and PIN on-device without rebuilding.
- **Silent OTA APK updates**: `UpdateManager` checks `/app/latest` every 5 minutes, verifies the server-computed SHA-256 base64 checksum, and commits a `PackageInstaller` session with no user confirmation prompt.
- **Zero-PC QR or ADB enrollment**: Supports Android's 6-tap welcome-screen QR provisioning for camera-equipped tablets and `adb shell dpm set-device-owner` for Meta Quest headsets.
- **Graceful soft-lock mode**: Still runs and polls the server on already-provisioned devices without Device Owner privileges (falls back to Android's standard screen-pinning prompt).

---

## Quick Start

### 1. Start the control server

`server/server.js` reads `PORT` and `ADMIN_KEY` from environment variables (Node 20.6+ can load `server/.env` directly via `--env-file`):

```bash
cd server
npm install
cp .env.example .env
# Edit .env and set a strong ADMIN_KEY
node --env-file=.env server.js
```

> Or pass environment variables inline: `ADMIN_KEY="your-secret-key" PORT=3000 npm start`.

Open `http://<server-lan-ip>:3000/` in a browser and paste your `ADMIN_KEY` to view enrolled devices and toggle Lock/Unlock.

### 2. Build the Android APK

Before building, optionally update the default server URL (`"http://192.168.1.100:3000"`) in [`MainActivity.kt`](app/src/main/java/com/harvest/devicelocker/MainActivity.kt) (or configure it on-device later via the 7-tap admin menu).

```bash
gradle assembleDebug
```

If building directly inside **Termux** on Android (outside proot):

```bash
JAVA_HOME=/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk \
  gradle assembleDebug -Pandroid.aapt2FromMavenOverride=/data/data/com.termux/files/usr/bin/aapt2
```

The APK is output to `app/build/outputs/apk/debug/app-debug.apk`.

### 3. Install, enroll, and verify

Connect a factory-reset or account-free Android device over `adb`:

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
adb shell dpm set-device-owner com.harvest.devicelocker/.AdminReceiver
```

Launch **Device Locker** on the device. Within 10 seconds it checks in to `/status/:deviceId` and appears in the web UI at `http://<server-lan-ip>:3000/`, or via API:

```bash
curl -H "x-admin-key: <your-ADMIN_KEY>" http://<server-lan-ip>:3000/devices
```

Expected response:

```json
{
  "a1b2c3d4": {
    "locked": true,
    "lastSeen": "2026-10-23T21:56:10.000Z"
  }
}
```

---

## Enrollment

Device Owner mode requires **no existing user/Google/Meta accounts** on the device. If `dpm set-device-owner` fails with `"not allowed"`, remove all accounts in **Settings > Accounts** or factory-reset the device first.

### Option A: QR-Code Enrollment (No ADB / PC Required)

Useful when the device has a camera and shares a LAN with the machine serving the APK:

1. Factory-reset (or freshly unbox) the target device without completing setup.
2. On the **Welcome** screen, tap the same spot **6 times** to launch Android's QR provisioning camera.
3. Connect the device to the same Wi-Fi network as the host serving `app-debug.apk`.
4. Compute the base64 SHA-256 checksum and serve the APK over HTTP:

   ```bash
   python3 -c "import hashlib,base64;print(base64.b64encode(hashlib.sha256(open('app/build/outputs/apk/debug/app-debug.apk','rb').read()).digest()).decode())"
   python3 -m http.server 8080 --directory app/build/outputs/apk/debug
   ```

5. Generate a QR code (e.g., with `qrencode`) containing this JSON and scan it with the target device:

   ```json
   {
     "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME": "com.harvest.devicelocker/com.harvest.devicelocker.AdminReceiver",
     "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION": "http://<your-lan-ip>:8080/app-debug.apk",
     "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_CHECKSUM": "<base64-SHA256-checksum>",
     "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
     "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true
   }
   ```

The device downloads the APK, verifies the SHA-256 checksum, sets Device Owner, and boots directly into the locked kiosk screen.

### Option B: Without Device Owner (Soft Lock)

If `dpm set-device-owner` cannot be run (for example, on a device with existing accounts that cannot be reset), the app still runs, polls the server, and enforces the PIN. However, `startLockTask()` displays Android's standard **"Screen pinning"** confirmation dialog and users can exit pinning by long-pressing **Back + Recents**. Treat that mode as a soft lock, not kiosk-grade enforcement.

---

## Oculus / Meta Quest Setup

Meta Quest (Quest 2, Quest 3, Quest Pro) runs customized Android with a few headset-specific requirements:

1. **Enable Developer Mode**: In the Meta Quest mobile app on your phone, open **Menu > Devices > [your headset] > Developer Mode** and toggle it on (requires a free Meta developer organization linked to the headset account), then reboot the headset.
2. **Use `adb`, not QR provisioning**: Quest's camera-based QR provisioning flow for Device Owner is unreliable or absent depending on firmware.
3. **Enroll via USB (`adb`)**: Connect the headset via USB-C, accept the **"Allow USB debugging?"** prompt inside the headset, and run:

   ```bash
   adb devices
   adb install app/build/outputs/apk/debug/app-debug.apk
   adb shell dpm set-device-owner com.harvest.devicelocker/.AdminReceiver
   ```

   If `set-device-owner` fails, a Meta account/profile is already present—factory-reset the headset and run `adb` enrollment before completing Meta account setup.
4. **Wireless ADB**: Once USB debugging has been accepted once, `adb pair` / `adb connect` over Wi-Fi works for subsequent deploys.
5. **Avoid MDM conflicts**: If you already use Meta's Device Manager / Horizon Managed Services for kiosk mode, do not run both simultaneously—they will compete to control the Home experience.

---

## Remote App Updates

Once devices are enrolled as Device Owner, you can push new builds over LAN without touching any hardware:

1. Increment `versionCode` in [`app/build.gradle.kts`](app/build.gradle.kts) (must be strictly greater than the installed `versionCode`) and rebuild:

   ```bash
   gradle assembleDebug
   ```

2. Publish the APK to the server (`server.js` computes and stores the SHA-256 digest from the uploaded bytes):

   ```bash
   curl -X POST "http://<server-lan-ip>:3000/app/publish?versionCode=2" \
        -H "x-admin-key: <your-ADMIN_KEY>" \
        -H "Content-Type: application/octet-stream" \
        --data-binary @app/build/outputs/apk/debug/app-debug.apk
   ```

Every enrolled Device Owner client checks `/app/latest` every 5 minutes (`UPDATE_CHECK_INTERVAL_MS`). When a higher `versionCode` is available, `UpdateManager` downloads the APK to cache, verifies the SHA-256 base64 digest, and installs it silently via `PackageInstaller`. The app restarts and re-pins itself automatically.

---

## How It Works

1. **Boot & Pin**: On launch (or `BOOT_COMPLETED` via `BootReceiver`), `MainActivity` generates a persistent 8-character `device_id`, registers `AdminReceiver` as a lock-task package, and enters `startLockTask()`.
2. **State Sync**: Every 10 seconds, the app polls `GET /status/:deviceId`. While unreachable, it displays `"Offline - use admin PIN"` and accepts the local PIN (`SharedPreferences`) to unlock.
3. **Admin Settings Menu**: Tapping the title text (`DEVICE LOCKED` / `DEVICE UNLOCKED`) **7 times** prompts for the current PIN and opens an on-device dialog to change the server URL and admin PIN.
4. **Self-Update Loop**: If running as Device Owner, a background coroutine checks `GET /app/latest` every 5 minutes and triggers silent `PackageInstaller` updates via `UpdateManager` and `UpdateReceiver`.

### Project Structure

```text
device-locker/
├── app/
│   ├── build.gradle.kts                              # Android config (minSdk 26, targetSdk 34, versionCode 1)
│   └── src/main/
│       ├── AndroidManifest.xml                       # Permissions, singleInstance MainActivity, receivers
│       └── java/com/harvest/devicelocker/
│           ├── MainActivity.kt                       # Lock screen UI, 10s polling, 7-tap admin settings
│           ├── AdminReceiver.kt                      # DeviceAdminReceiver for Device Owner enrollment
│           ├── BootReceiver.kt                       # Auto-starts MainActivity on BOOT_COMPLETED
│           ├── UpdateManager.kt                      # 5-min update check, SHA-256 verification, PackageInstaller
│           └── UpdateReceiver.kt                     # Handles PackageInstaller commit status callbacks
└── server/
    ├── .env.example                                  # PORT and ADMIN_KEY template
    ├── package.json                                  # Express dependency and start script
    └── server.js                                     # Admin web UI, JSON device store, OTA APK endpoints
```

---

## API & Configuration

### Server Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `3000` | HTTP port the Express server listens on |
| `ADMIN_KEY` | `change-me-to-something-long-and-random` | Shared secret required in `x-admin-key` header for admin endpoints |

### Server Endpoints

| Method & Path | Auth (`x-admin-key`) | Description |
| :--- | :--- | :--- |
| `GET /` | Browser prompt (`localStorage`) | Minimal dark-mode admin UI to list devices and Lock/Unlock |
| `GET /devices` | Required | Returns full `devices.json` map (`{ deviceId: { locked, lastSeen } }`) |
| `POST /lock/:deviceId` | Required | Sets `locked: true` for `deviceId` |
| `POST /unlock/:deviceId` | Required | Sets `locked: false` for `deviceId` |
| `POST /app/publish?versionCode=<N>` | Required | Uploads raw APK binary (up to 150 MB), computes SHA-256, updates `releases/version.json` |
| `GET /status/:deviceId` | Unauthenticated | Device poll endpoint; updates `lastSeen` and returns `{ locked }` |
| `GET /app/latest` | Unauthenticated | Returns `{ versionCode, sha256, url }` for the latest published APK |
| `GET /app/latest.apk` | Unauthenticated | Serves the latest published APK binary |

### Android App Defaults (`MainActivity.kt` & `app/build.gradle.kts`)

| Setting | Default | Description |
| :--- | :--- | :--- |
| `applicationId` | `com.harvest.devicelocker` | Package name used for `dpm set-device-owner` |
| `minSdk` / `targetSdk` | `26` / `34` | Targets Android 8.0+ through Android 14 |
| `KEY_SERVER_URL` | `http://192.168.1.100:3000` | Initial server base URL (editable via 7-tap admin menu) |
| `DEFAULT_PIN` | `1234` | Initial offline admin PIN (editable via 7-tap admin menu) |
| `POLL_INTERVAL_MS` | `10_000L` (10s) | Interval for polling `/status/:deviceId` |
| `UPDATE_CHECK_INTERVAL_MS` | `300_000L` (5m) | Interval for polling `/app/latest` when Device Owner |

> **Security Note**: `/status/:deviceId` and `/app/latest` are intentionally unauthenticated for lightweight LAN polling, and default `http://` URLs are unencrypted. For deployment across untrusted networks, place the server behind an HTTPS reverse proxy and add device authentication before storing sensitive metadata.

---

If Device Locker saved you time managing tablets or Quest headsets, consider starring the repository so others can find it.
