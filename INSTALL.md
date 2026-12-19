# Using CalcFlow on Android

**CalcFlow 3.0.0 debug build.** Debugging is enabled and the APK uses an Android Debug certificate. Avoid entering sensitive information. Back up your work before switching to a build with a different signing key.

## Install for the first time

1. Check **Settings → About phone → Software information** for Android 8.0 or newer. Menu names vary. This download is for Android only.
2. Open the [official release](https://github.com/pritam37060/CalcFlow/releases/tag/v3.0.0-debug). Download [CalcFlow-3.0.0-Android-debug.apk](https://github.com/pritam37060/CalcFlow/releases/download/v3.0.0-debug/CalcFlow-3.0.0-Android-debug.apk) and [SHA256SUMS.txt](https://github.com/pritam37060/CalcFlow/releases/download/v3.0.0-debug/SHA256SUMS.txt). GitHub's automatic source archives contain this website and documentation, not the Android installer.
3. Compare the file's SHA-256 using a trusted checksum tool. On Linux, put both files in the same folder and run `sha256sum -c SHA256SUMS.txt` there. Proceed only if the result is OK. A checksum detects file changes, but does not prove the app is safe.
4. Open the APK from Downloads. If prompted, open **Settings → Install unknown apps** and allow only the browser or file manager opening this file, if you trust it. Keep Play Protect enabled. Respect device restrictions.
5. Tap **Install**, then **Open**. Return to **Settings → Apps → Special app access → Install unknown apps** and revoke the temporary permission.

## Update and protect saved work

Check [latest releases](https://github.com/pritam37060/CalcFlow/releases) or select **Watch → Custom → Releases** on GitHub. Export a backup through CalcFlow's backup controls and keep it in a private location outside the app. Check that it opens in restore preview before relying on it.

Download and verify the newer APK, open it and tap **Update**. Android expects a compatible signature and version. A development copy may have a different signer. If Android rejects the update, do not uninstall until you have saved your work. Ask for help if unsure. After a clean install, review the backup preview before restoring. Migration between builds has not been tested.

## Uninstall

1. Save any data you want to keep first. Uninstalling removes app-private data.
2. Hold the CalcFlow icon, choose **App info → Uninstall** and confirm.
3. Separately remove any downloaded APKs, exported PDFs or backups you no longer need from their save locations.

## Troubleshooting

- **File damaged or checksum differs** — Delete the file and download again from the release. If the mismatch repeats, stop and report it.
- **App not installed** — Check Android version, storage, existing package and signing conflicts. Avoid downgrading. A managed device may prohibit APK installs.
- **Installation blocked** — Check the permission for the app opening the APK. If a safety warning remains, stop and ask for support.
- **Rates unavailable** — Check connectivity or enter a manual rate. Verify the date and value before using a saved rate.
- **Unexpected result or crash** — [Open an issue](https://github.com/pritam37060/CalcFlow/issues/new/choose) with sample numbers and your Android and CalcFlow versions. Leave out real financial information.
