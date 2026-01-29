# SimpleScanner
A minimal Android app that lets you scan multi-page documents into PDFs using Google ML Kit's Document Scanner. The resulting PDF can be shared via the Android share sheet. PDF filenames are automatically generated with a timestamp (YYYY-MM-DD-HH-MM).

## Requirements

- macOS or Linux (Apple Silicon supported)
- Android SDK (platform-tools, build-tools, platforms)
- JDK 17 or newer
- Kotlin 1.9+ and Gradle 8.7+ (wrapper included)

## Build and install
```bash
./gradlew clean assembleDebug
```

This will generate a debug APK at:

```
app/build/outputs/apk/debug/app-debug.apk
```

Install on device (with USB debugging enabled)

```
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
