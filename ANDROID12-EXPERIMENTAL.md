# Ikemen GO — Experimental Android 12 profile

This is an experimental source modification based on the supplied `Ikemen-GO-nightly.zip`.
It is intended to test Android 12 (API 31), not to claim official upstream support.

## Changes in this source package

- Native Android cross-compilation defaults to Android API 31 (`ANDROID_NDK_API_LEVEL`).
- FFmpeg, SDL2, and libxmp are configured for the same native API floor.
- The Android wrapper is configured at build time with `minSdkVersion 31` and
  `targetSdkVersion 31`.
- The wrapper's old manifest-level `<uses-sdk>` line is removed so Gradle's
  `minSdkVersion` / `targetSdkVersion` settings are authoritative.
- Android compile SDK and Build Tools remain API 34 / 34.0.0. This is the SDK
  used to compile/package the wrapper; it does not raise the native NDK API floor.
- The build remains `arm64-v8a` only.

## Build

Requirements: Docker with Docker Compose. The supplied Dockerfile installs Go 1.27.1,
Android command-line tools, and Android NDK r27d inside the build container.

From the repository root:

```bash
./build/build_android.sh
```

Expected APK output after a successful build:

```text
bin/ikemen-go.apk
```

The API profile can be overridden through these environment variables:

```text
ANDROID_NDK_API_LEVEL=31
ANDROID_MIN_SDK_VERSION=31
ANDROID_TARGET_SDK_VERSION=31
```

## Important limitations

- This package has not been compiled into an APK in the current environment: Docker,
  Android SDK/NDK, and Go 1.27 are unavailable here.
- A successful build does not prove runtime stability. It must be tested on an actual
  Android 12 device, then crashes must be diagnosed from Logcat.
- The engine's upstream README still lists Android 13 (API 33) as its supported
  Android minimum and requires a GPU supporting OpenGL ES 3.2 or Vulkan. This
  experimental API-31 change does not remove the graphics requirement or implement
  a lower-end renderer fallback.
- `compileSdk` 34 and native NDK API 31 are deliberately separate settings.
