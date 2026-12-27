# OpenFamily, the Android app (Capacitor)

The Android app is a **thin client**, not a hosted service. It bundles the OpenFamily
web UI and, on first launch, asks for **your own self-hosted server's address**: exactly
like the Nextcloud / Home Assistant / Jellyfin apps. OpenFamily (NexaFlow) hosts nothing.

- App shell: [`client/capacitor.config.ts`](../client/capacitor.config.ts)
- Runtime server URL: [`client/src/lib/serverConfig.ts`](../client/src/lib/serverConfig.ts)
- First-run screen: [`client/src/pages/ServerSetup.tsx`](../client/src/pages/ServerSetup.tsx)
  (change/disconnect later from **Settings → Server**)

## How it connects

- The web build resolves its API/WebSocket origin from the page (same-origin). The native
  app has no origin, so `serverConfig` stores a user-entered base URL on the device
  (`@capacitor/preferences`) and `apiBase()` / `wsBase()` use it.
- Auth is a **Bearer token** (no cookies). The server already allows the app's shell
  origins (`http://localhost`, `https://localhost`, `capacitor://localhost`) in CORS, so
  **no `CORS_ORIGINS` change is needed** for the app to connect.
- `androidScheme: 'http'` + cleartext is enabled so a plain‑HTTP LAN server
  (`http://192.168.x.y:3001`) works out of the box. HTTPS / Tailscale addresses work too.

## Build the APK

### Via GitHub Actions (recommended)
Push a `v*` tag or run the **Android APK** workflow manually
([`.github/workflows/android.yml`](../.github/workflows/android.yml)). It outputs a
debug‑signed `OpenFamily.apk` (sideload‑installable) and attaches it to the Release, so the
latest build is always available at:

```
https://github.com/NexaFlowFrance/OpenFamily/releases/latest/download/OpenFamily.apk
```

For repeatable sideloaded updates signed with your own key, run the
**Android APK (signed)** workflow manually from `main`
([`.github/workflows/android-signed-apk.yml`](../.github/workflows/android-signed-apk.yml)).
It uploads the signed APK as a workflow artifact; it does not publish a Release. See
[Signing for sideloaded updates](#signing-for-sideloaded-updates-or-play-store) below.

### Locally
Prerequisites: Node 22+ (26 recommended), JDK 21, Android SDK (Android Studio).

```bash
npm run install:all
npm run build:shared
cd client
npm run android:add     # first time only: (re)generates client/android/ (already committed)
npm run cap:sync        # build:native + cap sync
npm run android:open    # open in Android Studio → Run / Build APK
# or a one-liner onto a connected device/emulator:
npm run android:run
```

The debug APK lands at `client/android/app/build/outputs/apk/debug/app-debug.apk`.

## Distribute to users

Point people at the GitHub Release download URL above. For **automatic updates** without an
app store, they can add the repo to [Obtainium](https://github.com/ImranR98/Obtainium),
which tracks GitHub Releases and updates the APK on its own.

## Signing for sideloaded updates or Play Store

For reliable updates, every APK must use the same signing key and have a higher
`versionCode` in `client/android/app/build.gradle`. Keep the key backed up securely:
if it is lost, Android generally cannot install updates over the existing app.

The signing config is already wired in
[`client/android/app/build.gradle`](../client/android/app/build.gradle): it reads
credentials from `client/android/keystore.properties` (gitignored) or, in CI, from
environment variables.

### 1. Create your upload keystore (once)

```bash
keytool -genkeypair -v -keystore upload-keystore.jks -alias openfamily \
  -keyalg RSA -keysize 2048 -validity 10000
```

Keep this `.jks` file and its passwords private and backed up in a secure location.
Never commit or share the key. Place a working copy at
`client/android/upload-keystore.jks` for local builds.

### 2. Configure local signing

Copy `client/android/keystore.properties.example` to
`client/android/keystore.properties` and fill in your passwords/alias:

```properties
storeFile=/absolute/path/to/upload-keystore.jks
storePassword=...
keyAlias=...
keyPassword=...        # optional: a PKCS12 keystore uses the store password
```

Both files' secrets are gitignored (`keystore.properties`, `*.jks`, `*.keystore`).
You can also pass the same values as the `ANDROID_KEYSTORE_FILE`,
`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` and `ANDROID_KEY_PASSWORD`
environment variables instead.

### 3. Configure signed APK builds in GitHub Actions

In the repository's **Settings → Secrets and variables → Actions**, add:

- `ANDROID_KEYSTORE_BASE64`: the keystore encoded as one base64 string. On Linux, create it with `base64 -w 0 upload-keystore.jks`; on macOS, use `base64 < upload-keystore.jks | tr -d '\n'`.
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

The `Android APK (signed)` workflow runs only when manually dispatched from `main`.
Download its `OpenFamily-signed-APK` artifact from the completed workflow run. The
workflow removes the temporary keystore file after the build. The APK is not attached
to a public Release; because this repository is public, workflow artifacts may still be
accessible to people with repository read access.

This workflow produces an APK for sideloading. The existing **Android APK** workflow
continues to produce the debug-signed APK on version tags.
Those two APKs use different signing identities: if you install the debug-signed
version first, uninstall it before installing the privately signed build. Uninstalling
may clear local app settings and sign-in state.

### 4. Build the signed APK locally

```bash
npm run cap:sync          # from client/: rebuild web assets + sync native
cd android
./gradlew assembleRelease   # Windows: .\gradlew.bat assembleRelease
```

Output: `client/android/app/build/outputs/apk/release/app-release.apk`.

### 5. Build a signed Play Store bundle (optional)

```bash
npm run cap:sync          # from client/: rebuild web assets + sync native
cd android
./gradlew bundleRelease   # Windows: .\gradlew.bat bundleRelease
```

Output: `client/android/app/build/outputs/bundle/release/app-release.aab`, the file
you upload to the Play Console. Google Play requires an App Bundle (`.aab`), not an APK.

Or let the helper script do all of it in one go:

```bash
bash scripts/build-android-release.sh
```

It builds the web assets, syncs the Android project, runs `./gradlew bundleRelease`
and **verifies the result is actually signed** before handing it to you. That check
matters: without a keystore the Gradle build still succeeds and silently emits an
*unsigned* bundle, which the store then rejects at upload. Note also that
`assembleRelease` produces an `.apk`, while stores want the `.aab` bundle that
`bundleRelease` produces.

### In CI

The **Android AAB (Play Store)** workflow
([`.github/workflows/android-release.yml`](../.github/workflows/android-release.yml))
builds the same signed `.aab` from four repository secrets
(`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`,
`ANDROID_KEY_PASSWORD`). Run it manually from the Actions tab.

## Deep links (optional)

The app can open `https://<your-server>/join?invite=...` and `/reset-password?token=...`
directly instead of bouncing through the browser. Two steps, both on your own domain:

1. Add an `<intent-filter android:autoVerify="true">` for your host in
   `client/android/app/src/main/AndroidManifest.xml` (see the Android
   [App Links documentation](https://developer.android.com/training/app-links/verify-android-applinks)).
2. Set `ANDROID_CERT_SHA256` (and `ANDROID_PACKAGE_NAME`) on the server so it publishes
   `/.well-known/assetlinks.json` with your signing certificate's fingerprint.

No intent-filter ships by default: it would have to name a domain, and yours is not known
at build time. Without it the links still work, they simply open in the browser.

## Notes

- **Notifications**: an Android WebView has no Web Push, so the app does it natively, with
  no Firebase and no third party. Appointment reminders are scheduled on the phone
  (`@capacitor/local-notifications`, `src/lib/localNotifications.ts`). Everything else is
  fetched by a WorkManager job about every 15 minutes (`DeviceNotificationsPlugin.java`,
  `NotificationCheckWorker.java`): at sign-in the app gets a token of its own from
  `POST /api/notifications/devices` and the job reads `GET /api/notifications/device-feed`
  with it. Signing out, or signing out everywhere, revokes the token.
- **Service worker** is disabled in the native build (`vite build --mode native`); the app
  shell is already local, only API calls go to your server.
- `client/android/` is committed so CI and local builds use the exact same project.
