# EarnTube

**EarnTube** is a Flutter-based video and creator platform project. The source ZIP archives are currently removed from this repository. The GitHub Actions workflow requires `EarnTube.zip`, so Android **ARM64 (arm64-v8a) release APK** builds are unavailable until that archive is restored.

> **Build target:** Android ARM64 only
> **Source archive:** Not currently included
> **CI workflow:** [Flutter Android ARM64](./.github/workflows/flutter-android-arm64.yml)

---

## Repository contents

```text
EarnTube/
├── .github/
│   └── workflows/
│       └── flutter-android-arm64.yml
└── README.md
```

- **flutter-android-arm64.yml** — builds an ARM64-only APK from `EarnTube.zip` when the archive is available.
- **README.md** — project and build documentation.

The Flutter source is not currently present in the repository. The workflow locates `pubspec.yaml` after extracting the archive rather than assuming a fixed archive root folder.

---

## Build with GitHub Actions

The workflow is configured to run when the source archive or workflow file changes on the `main` branch, and can also be started manually from the repository's **Actions** tab. Builds cannot complete until `EarnTube.zip` is restored.

### Pipeline

1. Download the repository's `EarnTube.zip` source archive directly.
2. Validate the ZIP archive.
3. Extract the archive and locate the Flutter project by its `pubspec.yaml`.
4. Confirm that the Android project directory exists.
5. Install Java 17 and the stable Flutter SDK.
6. Resolve Flutter dependencies.
7. Run `flutter analyze`.
8. Run Flutter tests when test files are present.
9. Build a release APK targeting **Android ARM64 only**.
10. Upload the APK as a workflow artifact.

### Download the APK

1. Open the [Actions page](../../actions/workflows/flutter-android-arm64.yml).
2. Select the latest successful **EarnTube Android ARM64** run.
3. Scroll to **Artifacts**.
4. Download `EarnTube-Android-ARM64`.

The artifact is retained for 14 days. A failed workflow does not produce a downloadable APK.

---

## Build target

The workflow uses:

```bash
flutter build apk --release --target-platform android-arm64
```

This explicitly targets the Android ARM64 ABI (`arm64-v8a`). It does not build ARMv7 or x86 APKs.

---

## Run locally

Requirements:

- Flutter stable SDK
- Dart SDK compatible with the Flutter release
- Java 17
- Android SDK and Android build tools

After obtaining and extracting the Flutter source archive, enter the directory containing `pubspec.yaml` and run:

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release --target-platform android-arm64
```

If the project does not contain Dart test files, the test command may report that no tests were found; the CI workflow skips the test step in that case.

---

## CI behavior and troubleshooting

- **Source archive missing:** Restore `EarnTube.zip` to enable builds; neither source ZIP is currently included.
- **Invalid ZIP:** The workflow stops during archive validation.
- **Missing `pubspec.yaml`:** The archive does not contain a discoverable Flutter project.
- **Missing Android directory:** The extracted project is not configured as an Android Flutter project.
- **Dependency, analysis, or test failure:** The build stops rather than publishing an APK from an unsuccessful validation run.
- **Build failure:** Review the failing step and its logs in the Actions run.
- **No artifact:** Only a successful ARM64 build uploads the APK.

The workflow downloads the source archive from the public `main` branch using GitHub's raw-content endpoint. This avoids relying on a repository checkout action.

---

## Scope

This CI pipeline is intentionally limited to building the Android ARM64 APK from `EarnTube.zip` when available. It does not build iOS, web, desktop, ARMv7, or x86 variants, and it does not publish to an app store.

---

## License

No license has been specified in this repository. Unless a license is added, the source remains subject to applicable copyright law and should not be assumed to be available for unrestricted reuse.
