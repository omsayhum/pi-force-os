# Pi Force OS

Pi Force OS is an Android launcher project. This repository currently builds the
foundation source archive with GitHub Actions.

## Build

1. Keep `PiForceOS_0.1.0_Foundation_Source.zip` in the repository root.
2. The archive must contain an Android Gradle project with `settings.gradle`
   or `settings.gradle.kts` and an `app` module.
3. Push to `main`, or manually run **Build Pi Force OS APK** from the Actions tab.
4. When the workflow succeeds, download the `Pi-Force-OS-Debug-APK` artifact
   from that workflow run.

## Important

This workflow builds the source currently contained in the foundation ZIP. It
does not itself add launcher features or modify the Android application code.
The debug APK is for testing and is not a Play Store release build.
