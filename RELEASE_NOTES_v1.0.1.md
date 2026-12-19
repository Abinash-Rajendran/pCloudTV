Bug-fix release. Recommended for everyone, and required if your account uses two-factor authentication.

## Fixed

- **Sign-in on accounts with two-factor authentication.** A correct email and password was rejected with "Wrong email or password" instead of asking for the 6-digit code. The app now falls back to the plain-password login when the hashed login is refused, which brings up the code prompt.
- **Login screen on a TV remote.** The on-screen keyboard no longer opens the moment a field is focused, so Up/Down move between email, password, code and Sign in. Press OK on a field to type. "Next" on the keyboard moves to the next field.
- **Music player.** After skipping to another track the screen stayed on "Buffering..." and "Loading..." even though the song was playing. Duration and play state now update on every track.
- **Video player.** After choosing a subtitle, audio track or speed, focus returns to that button on the bottom bar instead of being lost.
- **Audio track names.** Files whose tracks all carry the same release name now show the language (Tamil, Telugu, Hindi, English) instead of identical rows.

## Changed

- Package id is now `com.ar.pcloud` (was `com.example.pcloud`). Android treats it as a different app, so install it alongside the old one and uninstall the old one once you are signed in.
- Verified on an Android 16 emulator. Not run on Android 14; none of the Android 14 behaviour changes affect this app.

## Install

Download `pCloudTV-v1.0.1.apk` below and sideload it with `adb install pCloudTV-v1.0.1.apk`, or copy it to the device and open it with a file manager. Requires Android 8.0 (API 26) or newer.

Signed with the same release key as v1.0.0.
