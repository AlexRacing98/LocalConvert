# Install LocalConvert

Download official builds from [AlexRacing98/LocalConvert Releases](https://github.com/AlexRacing98/LocalConvert/releases).

## Android

**Requires Android 8.0 or newer.** Google Play Services are not required.

1. Download [LocalConvert-1.9.9-Release.apk](https://github.com/AlexRacing98/LocalConvert/releases/download/android-v1.9.9/LocalConvert-1.9.9-Release.apk) on your Android device.
2. Open the downloaded APK and follow Android’s installation prompts.
3. Open **LocalConvert**, read the privacy policy and choose **Agree**, then select a tool from Home or Tools.

The app works locally. Camera access is used for QR scanning; files and images are selected through the device’s pickers. You do not need a LocalConvert account.

### Updating Android

Version 1.9.9 uses the same signing certificate as Android 1.9.8 and the AppGallery release builds. It can update those installations while keeping local settings.

Older GitHub APKs, including the previous GitHub 1.9.6 download, used a different certificate and cannot be updated directly with this build. If Android reports a signature conflict, save any needed files outside the app before uninstalling the old build and installing this one. Uninstalling clears local settings, history and recommendations.

The APK includes offline image decoders. HEIC/HEIF decoding requires an ARM device; Intel-only emulators may not support it. See [Android image support](TOOLS.md#android-image-support) for formats and limits. The old `LocalConvert-1.9.1.apk` in the repository root is an archived build; use the release download linked above for the current version.

## Windows

**Requires 64-bit Windows 10 version 1809 or newer, or Windows 11.**

1. Download [LocalConvert-Windows-1.9.4.1-portable.zip](https://github.com/AlexRacing98/LocalConvert/releases/download/windows-v1.9.4.1/LocalConvert-Windows-1.9.4.1-portable.zip).
2. Extract the **entire ZIP** to a normal folder.
3. Open the extracted **LocalConvert** folder.
4. Run **LocalConvert.exe**.
5. Read the offline privacy policy and choose **Agree** to use the app. **Reject** closes it. The policy is also available in **Settings → Privacy**, in English and Simplified Chinese.

Keep the `_internal` folder beside the executable. Do not move only the EXE or try to run it inside the ZIP. The included runtime means no separate Python or Microsoft Office installation is needed. This build has no Windows publisher signature.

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
| `LocalConvert-1.9.9-Release.apk` | `4f12eb486a8883368ec225b56a3f8c3e84f049d6f4498d317b065af8fc3aa669` |
| `LocalConvert-Windows-1.9.4.1-portable.zip` | `825393783a5bf87f3126a018a509c97901b3f8720bbee3615cde1f9036ccabe3` |

Need more help? See [Support](../SUPPORT.md).
