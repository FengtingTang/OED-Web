# OED WebView APK Project

This is a simple Android WebView wrapper that opens:

https://www.oed.com/

## Changes in this version

- Added the generated custom app icon.
- Added a top navigation bar to prevent the webpage header from being blocked by the phone status bar.
- Added Back, Home, and Refresh buttons in the top bar.
- Kept HTTPS strict and did not bypass certificate errors.

## Build in Android Studio

1. Open this folder as a project.
2. Let Gradle sync finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Install the generated APK from `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- This app does not bypass OED subscriptions or login requirements.
- Do not publish it as an official OED app or use official branding unless you have permission.
- Package name: `com.tim.oedweb`.
