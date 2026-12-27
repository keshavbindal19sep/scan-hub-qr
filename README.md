# Scan Hub — QR Scanner & Maker

Source project for the Scan Hub web app and Android build.

## Features
- Camera QR scanner
- QR scanning from a selected gallery image
- QR generator
- Share and WhatsApp share
- English, Hindi and Punjabi language options
- White and blue interface
- User-provided app logo

## Build locally
1. Install Node.js 22 and Android Studio (with Android SDK).
2. Run `npm install`.
3. Run `npm run build`.
4. Run `npx cap add android` once.
5. Run `npx cap sync android`.
6. Open Android Studio with `npx cap open android`.

## GitHub Actions APK/AAB build
After the complete source files are committed, open **Actions → Build Scan Hub Android → Run workflow**.
The workflow creates:
- Debug APK (installable for testing)
- Unsigned release AAB (must be signed before Play Store publishing)

The workflow uploads both as an Actions artifact named `scan-hub-android-builds`.

## Important
The AAB is unsigned. A production Play Store release needs a signing key. Test camera and gallery scanning on a real Android device before distribution.
