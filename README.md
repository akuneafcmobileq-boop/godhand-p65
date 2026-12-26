# God Hand Android - P65 build workspace

This repository contains the build workflow for testing the God Hand Android port on the Vivo Y19 (MediaTek Helio P65, Mali-G52 MC2, Android 9).

## Build source

The GitHub Actions workflow checks out the public upstream owaissseeee/godhand-android-port repository at tag v2.3.1, then builds its ARM64 Android release APK. The 192 MB P65 source archive stored separately in ChatGPT Library has not been imported into this repository; this workflow does not build that separate archive.

No APK is available until the workflow completes successfully.

## Target device

- Vivo Y19, Helio P65 (MT6768)
- Mali-G52 MC2
- Android 9
- ARM64 (arm64-v8a)

The upstream v2.3.1 source declares minSdk 26 (Android 8.0), so Android 9 is within its declared OS range. Actual compatibility and performance still require device testing. The source uses Vulkan; the device's Vulkan driver support must be verified separately.

## Build

Open Actions → Build God Hand Android APK. The workflow can also run automatically when its workflow file changes. A successful run uploads the APK as an Actions artifact for 14 days.

## Copyright

The project does not include a game disc image, ISO, BIOS, or other copyrighted game data. Use only your own legally obtained game data where required.
