# VOLTEX V2

Java Android gaming utility with a black/electric-blue interface.

## Included
- RAM, battery level and battery temperature readings
- Launchable app library
- Per-app saved profiles (presets are labels/preferences; they do not secretly change Android settings)
- User-started floating HUD with RAM, battery, temperature and session timer
- Shizuku connection and permission status
- Local CPU microbenchmark (not FPS/GPU benchmark)
- GitHub Actions debug APK workflow

## Build
Open/import this Gradle project in Android Studio, or push it to a GitHub repository and run:
Actions -> Build VOLTEX APK -> Run workflow.

## Important limits
- FPS and GPU load are reported as unavailable because standard Android APIs do not provide reliable per-game readings to ordinary apps on every device.
- Shizuku is integrated for connection/authorization only in this version. No shell commands or system settings are changed.
- Overlay access is optional and must be explicitly granted by the user.
- The HUD foreground service starts only after the user taps the start button while VOLTEX is visible.
- CPU benchmark is a simple repeatable local workload, not a game benchmark and not a guarantee of gaming performance.
