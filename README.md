# Debian Drive Android wrapper

A native Android WebView wrapper for `https://helsusur.github.io/DD/`. It includes a Debian launcher icon, Android camera permission bridge for QR scanning, system file picker, and DownloadManager support.

## Build an APK without Android Studio

This project includes `.github/workflows/build-apk.yml`. GitHub Actions compiles the APK on GitHub's servers.

1. Create a **new repository** on GitHub, for example `debian-drive-android`. A private repository is fine.
2. Upload the **contents of this project folder** to the repository root. The `.github/workflows/build-apk.yml` file must be included at exactly that path. If using GitHub's web uploader, make sure the hidden `.github` folder is included; otherwise create the workflow file manually using **Add file → Create new file** and name it `.github/workflows/build-apk.yml`, then paste the workflow from this project.
3. Commit the files to the `main` branch. The workflow starts automatically after the push.
4. Open the repository's **Actions** tab and select **Build Debian Drive APK**. Wait for the run to finish with a green check mark.
5. Open that successful run. Under **Artifacts**, download `debian-drive-debug-apk`.
6. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Transfer that APK to your Android phone and install it. Android may ask you to allow installation from that source.

To build again later, push a new commit to `main`, or use **Actions → Build Debian Drive APK → Run workflow**.

## Important

- This produces a **debug APK** for personal testing, not a Play Store release. It is not signed with a Play Store release key.
- The app loads the existing HTTPS Debian Drive site; files remain in the configured GitHub repositories.
- Camera access is requested when the site uses QR scanning. Allow the Android app's camera permission.
- The Android system document picker is used for file selection; no broad storage permission is required.
- The app uses the website's existing WebView local storage for its GitHub token. Protect the phone and use a dedicated least-privilege token. Never commit a token into this repository.
