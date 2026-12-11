# Android example: exchange liveness check

Adds passive liveness to account checks on a trading app. I put this together in Kotlin for Android.

Liveness runs on the selfie before the user reaches the document step.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Quick start

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

Feel free to copy any of this into your own project.
