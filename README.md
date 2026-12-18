# SankalpX Android app

Wraps the SankalpX storefront (`app/src/main/assets/index.html`) in a native Android shell.
Works offline: the page, photos and videos are bundled. WhatsApp enquiry, Instagram, calls and mail open in their own apps. Back button navigates the page.

## Get the APK without Android Studio
1. Create a GitHub repo and push this folder.
2. Repo > Actions > "Build APK" > Run workflow.
3. Download `SankalpX-debug-apk` from the finished run, unzip, install `app-debug.apk` on your phone.

## Or with Android Studio
Open this folder (it creates the Gradle wrapper on sync), then Build > Build APK(s).
Output: `app/build/outputs/apk/debug/app-debug.apk`.

## Updating the site
Replace `app/src/main/assets/index.html` with the new page and rebuild. Bump `versionCode` in `app/build.gradle.kts` each release.

## Play Store
Build a signed bundle (Build > Generate Signed Bundle). Change `applicationId` (`in.sankalpx.app`) if you want a different package name.
