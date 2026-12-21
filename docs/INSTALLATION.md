# Install LocalConvert

Download official builds from [AlexRacing98/LocalConvert Releases](https://github.com/AlexRacing98/LocalConvert/releases).

## Android

**Requires Android 8.0 or newer.** Google Play Services are not required.

- **HUAWEI AppGallery:** [Open LocalConvert in AppGallery](https://appgallery.huawei.com/app/C119810213) and tap **Install**.
- **GitHub APK:** [Download the APK](https://github.com/AlexRacing98/LocalConvert/releases/download/android-v2.1.1.3/LocalConvert-2.1.1.3-Release.apk), then open it and follow Android’s installation prompts. If you already have an older GitHub build, read [Updating Android](#updating-android) first.

After installing, open **LocalConvert**, review the privacy policy, and choose **Agree** to continue. Then pick a tool from **Home** or **Tools**.

The app works locally. Camera access is used for QR scanning; files and images are selected through the device’s pickers. You do not need a LocalConvert account.

The optional **Support on Ko-fi** button in Settings opens Ko-fi in your browser. LocalConvert still works offline and does not request internet permission.

### Updating Android

Android 2.1.1.3 uses the same signing certificate as the GitHub releases of Android 2.1.0.3 and 2.0.0.3. Install the update over either version to keep your settings and history.

Older GitHub APKs, including the previous GitHub 1.9.6 download, used a different certificate and cannot be updated directly with this build. If Android reports a signature conflict, save any needed files outside the app before uninstalling the old build and installing this one. Uninstalling clears local settings, history and recommendations.

The APK includes offline image decoders. HEIC/HEIF decoding requires an ARM device; Intel-only emulators may not support it. See [Android image support](TOOLS.md#android-image-support) for formats and limits. The old `LocalConvert-1.9.1.apk` in the repository root is an archived build; use the release download linked above for the current version.

## Windows

**Requires 64-bit Windows 10 version 1809 or newer, or Windows 11.**

1. Download [LocalConvert-Windows-2.0.6.2-portable.zip](https://github.com/AlexRacing98/LocalConvert/releases/download/windows-v2.0.6.2/LocalConvert-Windows-2.0.6.2-portable.zip).
2. Extract the **entire ZIP** to a normal folder.
3. Open the extracted **LocalConvert** folder.
4. Run **LocalConvert.exe**.
5. Read the offline privacy policy and choose **Agree** to use the app. **Reject** closes it. The policy is also available in **Settings → Privacy**, in English and Simplified Chinese.

Keep the `_internal` folder beside the executable. Do not move only the EXE or try to run it inside the ZIP. The included runtime means no separate Python or Microsoft Office installation is needed. This build has no Windows publisher signature.

The optional **Support on Ko-fi** button in Settings opens Ko-fi in your browser. You can use all 45 tools offline without making a payment.

### Updating Windows

Close the running app, extract the newer download into its own folder, and run its **LocalConvert.exe**. Preferences and results are stored separately under `%LOCALAPPDATA%\LocalConvert`.

### Saving results

Choose **Save a copy** after a conversion to export the result to a location you select. Recent results appear in History. Removing a history entry does not delete its file.

### Common Windows questions

| Problem | What to check |
| :-- | :-- |
| Missing DLL or runtime files | Extract the full ZIP again. Keep `_internal` with the EXE. |
| A tool’s action button is lower down | Scroll within the main content area; longer forms include previews and output options. |
| No camera image | Check that a webcam is connected and available to desktop apps. Start with camera number 0, then try another number. |
| The bug-report button does not open email | Configure a default email app, or email the address in [Support](../SUPPORT.md). |
| Currency rates are old | Import a newer daily ECB-format XML file or enter a manual rate. Rates are not fetched automatically. |

## Verify a download

These SHA-256 checksums identify the current published files. Compare the downloaded file’s checksum with the value below if you want to verify it.

| File | SHA-256 |
| :-- | :-- |
| `LocalConvert-2.1.1.3-Release.apk` | `dea373170b75a6d861bc69aac8cb141dd138a9779269045b78b446c4d58eb3ac` |
| `LocalConvert-Windows-2.0.6.2-portable.zip` | `7d211b797f03c3fb6257880e2fc1a03e4092a520f3a0612b8ec7a5b84a014ed1` |

Need more help? See [Support](../SUPPORT.md).
