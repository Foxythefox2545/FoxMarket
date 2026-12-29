# FoxMarket

FoxMarket is a cross-platform app discovery marketplace with a nostalgic green storefront.

## Project status

- Web catalogue: starter implementation
- Android: native WebView shell that loads the shared web catalogue
- Windows and macOS: planned desktop packaging
- iOS: catalogue and official App Store links; app installation remains subject to Apple's supported distribution rules
- FoxBeam Portable: browser-based peer-to-peer file-sharing preview at `web/foxbeam-portable.html`, also bundled in Android assets. It uses manual WebRTC offer/answer codes as a fallback when the full FoxBeam app is unsupported.

## Run the web app

Open `web/index.html` in a browser or serve the `web/` directory with any static web server.

## Build Android APK

The repository includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.
Every push to the default branch builds a debug APK and uploads it as the `FoxMarket-android-debug` workflow artifact.

To install the APK, download the artifact from the successful Actions run, extract it, and install the APK using Android's normal package installer. This is a debug build for testing, not a Play Store release.

## FoxBeam Portable

Open FoxBeam Portable from the FoxMarket catalogue. On one device choose **I'm sending** and create an offer; on the other choose **I'm receiving**, paste the offer, create an answer, and send that answer back. The sender pastes the answer to connect. Both devices must keep the page open during transfer. This is a browser preview, not the full proximity-based FoxBeam experience; it does not require installing an app, but it does require a modern browser with WebRTC.

## Trust and safety

FoxMarket is a catalogue and download front end. Only add software you have permission to distribute. Show publisher, version, source URL, and integrity information for downloadable files. Android and desktop installations use their platform's normal security and confirmation flows. iOS listings link to official distribution channels; FoxMarket does not bypass Apple's signing or installation controls.
