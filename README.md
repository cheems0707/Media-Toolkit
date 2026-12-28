# Media Toolkit

Media Toolkit is an offline Android app for converting, compressing and resizing photos. Convert a batch of HEIC photos to JPEG, fit images to an upload limit, or compare an edited image with the original before exporting. The app processes images on your phone and saves new copies in **Downloads → Media Toolkit**.

[Download the signed APK](https://github.com/cheems0707/Media-Toolkit/releases/download/v1.1.1/Media-Toolkit-1.1.1.apk) · [Release notes](https://github.com/cheems0707/Media-Toolkit/releases/tag/v1.1.1) · [Android builds](https://github.com/cheems0707/Media-Toolkit/actions/workflows/android.yml)

## Install

1. Download **Media-Toolkit-1.1.1.apk** on a phone or tablet running Android 10 or later. The APK supports arm64 and x86-64 devices.
2. Open the downloaded APK. If Android prompts you, allow the app you opened it from to install apps, then finish installation.

The signed GitHub release can update an existing 1.1 installation. For a fresh test install, you can also use the debug APK from GitHub Actions. Android requires the signing certificate to match an existing installation, and CI runners generate temporary debug keys.

<p>
  <img src="verification/home.png" width="230" alt="Media Toolkit home with the photo picker and Batch convert button">
  <img src="verification/compare.png" width="230" alt="Target size editor showing the original and preview side by side">
  <img src="verification/night.png" width="230" alt="Media Toolkit home in dark mode">
</p>

## What you can do

| Task | In the app |
| --- | --- |
| Convert HEIC or HEIF to JPEG | Open **Batch convert**, long-press the first photo in Android's Files picker and select the others. Choose **JPEG** and export. Your device must be able to decode the selected HEIF files. |
| Fit photos to an upload limit | Open **Target size**, enter the limit and choose **At most**. The limit applies to each photo in a batch. Choose JPEG for photos or PNG if you need transparency. |
| Export at exactly 25 KB | Choose **Target size** and tap **25 KB**. The preset enables resizing and targets exactly 25,000 bytes. |
| Resize or compare | Use **Resize image** for a specific width or percentage. Drag the comparison slider to inspect the preview. Double-tap or pinch to zoom. |
| Recompress a JPEG reversibly | Choose **Recompress JPEG** to make a JPEG XL file with reconstruction data. **Restore JPEG** recreates the original JPEG bytes from that file. |
| Develop a camera RAW file | Open a supported RAW file in **Convert & compress** to adjust white balance and exposure. Compatible sources can export to 16-bit PNG or TIFF. |

Use **Add photos** to expand a batch before exporting. The preview shows the first photo, and each export is checked separately. The **Jobs** tab shows progress, finished files and retry options.

### Target-size exports

JPEG tries different dimensions and compression settings, then compares detail and color in the decoded candidates. PNG keeps the largest tested dimensions that fit. Very small limits can reduce resolution and fine detail. **Exact** can add padding to eligible JPEG and PNG outputs to reach the requested byte count. Metadata and file headers count toward the limit, so some limits are too small.

### Format support and privacy

- JPEG, PNG and JPEG XL support reading and writing. JPEG fills transparent areas with white. PNG keeps transparency.
- HEIF import and HEIC export depend on the device's available codecs. JP2 and 16-bit output options depend on the selected input. Check **Settings** for the format list.
- JPEG and PNG preserve supported camera, descriptive, capture-date and GPS EXIF tags by default. Use **Advanced** to omit source EXIF. Embedded thumbnails, maker notes, XMP and ICC profiles are outside this metadata feature. HEIC, JPEG XL pixel encoding, JP2 and native 16-bit outputs currently omit source EXIF.
- The app processes local files offline. A cloud storage provider may need to download a photo when you select it in Android's file picker.

## Build and test

Use Android Studio or the Gradle wrapper with JDK 21, Android SDK Platform 37.0, Build Tools 36.0.0, Platform Tools and NDK r28c (`28.2.13676358`). Set `ANDROID_HOME` to your SDK path. Gradle downloads dependencies on the first build.

```sh
./gradlew testDebugUnitTest lintDebug assembleDebug assembleRelease
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

GitHub Actions runs the same checks on pushes to `main` and on pull requests. The run summary provides test reports, screenshots, an installable debug APK and an unsigned release APK. The unsigned APK needs a signing key before Android can install it. Signing keys stay outside the repository.

The repository includes prebuilt Android workers for FFmpeg, FFprobe and LibRaw. To rebuild them from an x86-64 Linux machine, install Bash, GCC, GNU Make, pkg-config, curl, tar, xz-utils and the Android NDK. The build script verifies the source archives in [native/archives](native/archives) and downloads any missing archive.

```sh
export ANDROID_NDK_HOME="$ANDROID_HOME/ndk/28.2.13676358"
bash native/build.sh arm64-v8a
bash native/build.sh x86_64
./gradlew assembleDebug
```

See [requirements and release status](REQUIREMENTS.md) and [development verification](verification) for coverage. Physical-device checks are still needed for hardware HEIC encoding, RAW development, rotation, large text, different file providers and background exports.
