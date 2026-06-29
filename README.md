# sebsabi_frontend

Short description
A front-end application implemented primarily with Dart (likely a Flutter app) and containing native components (C++ / CMake) and platform-specific code (Swift for iOS). This repository provides the UI layer for the Sebsabi project and includes cross-platform client code and native integrations.

Key goals
- Cross-platform UI built with Dart (Flutter)
- Native modules or plugins using C/C++ (CMake) for platform-specific functionality
- iOS platform code present (Swift) for native platform integration

---

## Stack
- Language(s): Dart (primary), C++ (native modules), CMake (native build scripts), Swift (iOS integration), HTML (possible web hosting assets)
- Framework / runtime: Flutter (Dart) — assumed from the language composition and presence of native/CMake code
- Notable native toolchain: CMake for native modules, Xcode for iOS builds, Android NDK for native Android code

---

## Typical project layout (conventional Flutter layout; adjust if your repo differs)
```
.
├── android/                # Android platform integration (Gradle, native libs)
├── ios/                    # iOS platform integration (Swift/Obj-C, Xcode project)
├── lib/                    # Dart source code, UI and business logic
├── test/                   # Dart unit & widget tests
├── pubspec.yaml            # Dart/Flutter package manifest
├── CMakeLists.txt          # native build configuration for C++ modules (if present)
├── src/ or native/         # native C/C++ sources (if present)
└── web/                    # web build (optional)
```

Because this repository includes C++ and CMake, expect native plugin code that requires additional host toolchains.

---

## How to run (shortest path)
Prerequisites
- Flutter SDK (stable) and Dart (installed with Flutter)
- Android SDK + Platform Tools (for Android)
- Xcode (for iOS/macOS builds)
- CMake and a C++ toolchain (for native plugin builds)
- Android NDK (if Android native code is used)
- Set environment variables: `ANDROID_SDK_ROOT`, `ANDROID_NDK_HOME`, `JAVA_HOME`

Common commands (from repo root)
```bash
# get packages
flutter pub get

# run on connected Android device or emulator
flutter run -d android

# run on iOS (macOS host with Xcode)
flutter run -d ios

# build release APK
flutter build apk --release

# build Android App Bundle
flutter build appbundle --release

# build iOS archive (macOS host)
flutter build ipa --export-method ad-hoc
```

If the project is not Flutter but plain Dart, use:
```bash
# get packages
dart pub get

# run
dart run <entrypoint.dart>
```

Native (C++/CMake) notes
- If your repository contains a native plugin with a `CMakeLists.txt`, make sure CMake is installed.
- For Android native builds, ensure `ANDROID_NDK_HOME` is set and that Gradle is configured to call CMake/ndk-build as needed.
- For local native development, you can usually build the native artifact separately:
```bash
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build .
```
- Refer to the plugin or platform `README` inside `android/` or `ios/` for platform-specific native build steps.

---

## Testing & quality
- Dart/Flutter tests:
```bash
flutter test
```
- Static analysis:
```bash
flutter analyze
dart analyze
```
- Format:
```bash
dart format .
```

---

## Building for CI
- Android: use `flutter build apk` on a machine with Android SDK/NDK installed.
- iOS: CI must run on macOS with Xcode; use `flutter build ipa` or Xcode build steps.
- For native C++ modules, CI environment must include CMake and the appropriate compilers.

---

## Troubleshooting (common)
- Flutter Doctor: run `flutter doctor -v` and resolve reported issues.
- Missing SDK / NDK: ensure `ANDROID_SDK_ROOT`, `ANDROID_NDK_HOME` are set and that required components are installed.
- Native build errors: inspect `CMakeLists.txt` and ensure CMake version is compatible; check native include/library paths.
- iOS code signing issues: configure Xcode signing or use export options in CI.

---

## Contributing
- Follow the existing code style in `lib/`. Run `dart format` before pushing.
- Add tests for new features in `test/`.
- Open a pull request with a descriptive title and testing instructions.
- If you modify native modules, include platform-specific build instructions.

---

## Example commands summary
```bash
# setup
flutter pub get

# dev run
flutter run -d emulator-5554

# test
flutter test

# analyze & format
flutter analyze
dart format .
```

---

## Common follow-ups (examples you may want to add)
- Where are the native C++ sources and how do they map to the Dart API (file & entry points)?
- Is there a Flutter plugin directory or standalone package for the native integration?
- What minimum Flutter SDK and platform versions are required to build?

---

## License & contact
Add a `LICENSE` file and list maintainers/contacts. Provide instructions for how to reach maintainers (issues, Slack/email) and the expected response time.
