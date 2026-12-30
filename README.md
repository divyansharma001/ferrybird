# Ferrybird

Your Android phone's calls, texts and notifications on your Mac.

## Get it

1. On your Mac, download **[Ferrybird-Mac.zip](https://github.com/divyansharma001/ferrybird/releases/latest/download/Ferrybird-Mac.zip)**, open it, and move Ferrybird to Applications.
2. Open Ferrybird. The first time, macOS says it can't check the app for malware, because it isn't notarized by Apple yet.
   Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
   Or paste this into Terminal before you open it:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Ferrybird.app
   ```
   It removes the "downloaded from the internet" mark, from Ferrybird only, so macOS skips its check of the app.
3. Follow the setup on the Mac. It shows a QR code that gets the Android app onto your phone.

You can also download the Android app directly: **[Ferrybird.apk](https://github.com/divyansharma001/ferrybird/releases/latest/download/Ferrybird.apk)**.
When you open it, Android may ask you to allow your browser to install apps. That is normal for apps from outside the Play Store.

## You need

- A Mac with Apple silicon (M1 or newer) on macOS 14 or newer.
- An Android phone on Android 10 or newer.
- Both on the same Wi-Fi.

All versions are on the [Releases page](https://github.com/divyansharma001/ferrybird/releases).
