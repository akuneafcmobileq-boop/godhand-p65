# God Hand Android - P65 build workspace

This repository is the build workspace for testing the God Hand Android source on the Vivo Y19 (MediaTek Helio P65, Mali-G52 MC2, Android 9).

## Important status

The Android source archive is currently held separately and has **not yet been imported into this repository**. The GitHub Actions workflow will only build after the actual Gradle project files are added at the repository root (including `gradlew`, `settings.gradle.kts`, `app/`, and `gradle/`).

No APK is available until a workflow run completes successfully.

## Target device

- Vivo Y19, Helio P65 (MT6768)
- Mali-G52 MC2
- Android 9
- ARM64 (`arm64-v8a`)

The supplied source project declares minSdk 26 (Android 8.0), so Android 9 is within its declared OS range. Actual compatibility and performance still require device testing.

## Build

Once the source project is imported, open **Actions → Build Android APK → Run workflow**. The workflow builds the release APK and uploads it as an Actions artifact.

## Copyright

Do not commit a game disc image, ISO, BIOS, or other copyrighted game data. The user must provide their own legally obtained game data where required.
