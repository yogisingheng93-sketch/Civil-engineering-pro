# Civil Engineering Pro — Android APK starter

**Branding:** App & Website Prepared by Yogendra Singh

## What is included
- Mobile-first Civil Engineering Pro web app wrapped with Capacitor.
- BBS calculator with explicit one-bar length vs total length.
- 12000 mm = 12 m; for 10 bars, total length = 120 m.
- Concrete volume, brickwork, plaster area, simple BOQ and local site notes.
- GitHub Actions workflow to build a test/debug APK in the cloud.

## Important
This ZIP is a source project, not a prebuilt APK. The workflow builds a **debug APK for testing**.
It is not a Play Store release build and is not signed with your private release key.
Engineering outputs are preliminary and must be checked against approved drawings/specifications by a qualified engineer.

## Build from a phone using GitHub
1. Sign in to GitHub in your mobile browser and create a new empty repository.
2. Upload the contents of this ZIP to the repository root (keep `.github/workflows/build-apk.yml`).
3. Open the repository's **Actions** tab.
4. Select **Build Android APK** and tap **Run workflow** (or push to main).
5. When the workflow completes, open the run and download the artifact named `Civil-Engineering-Pro-debug-APK`.
6. Extract the ZIP artifact and install `app-debug.apk` on your Android phone. Android may ask permission to install apps from that browser/files app.

## Later Play Store release
A Play Store release needs a signed Android App Bundle (AAB), a private upload key/keystore and secure signing setup. Never share keystore files, passwords, OTPs or identity documents in chat. New personal Play Console accounts may also have testing requirements before production access.
