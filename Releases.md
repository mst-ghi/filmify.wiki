# Releases

## Versioning contract

`pubspec.yaml`'s `version:` (e.g. `1.1.0+2`) is the **source of truth**. The
`Release` workflow (`.github/workflows/release.yml`) fails if a pushed
`v*` tag doesn't match the pubspec version (without the `+build` suffix).

```sh
# 1. bump version in pubspec.yaml
# 2. commit, then tag (must match the pubspec version)
git tag v1.2.0
git push origin main --tags
```

## What CI builds

Triggered by a `v*` tag; runs three jobs and publishes one GitHub release:

| Job | Artifacts |
| --- | --- |
| Android | `Filmify-<v>-android-arm64-v8a.apk`, `…-armeabi-v7a.apk`, `…-x86_64.apk` (`flutter build apk --release --split-per-abi`) |
| Linux | `Filmify-<v>-linux-amd64.deb`, `…-linux-x86_64.rpm` (fpm), `…-linux-x64.tar.gz` (portable, libmpv bundled) |
| Windows | `Filmify-<v>-windows-x64-setup.exe` (Inno Setup), `…-windows-x64.zip` (portable) |

### Android ABI split

APKs are split per ABI; most phones from the last ~10 years use
**arm64-v8a**. **armeabi-v7a** is for older 32-bit devices, **x86_64** for
emulators.

### Linux packaging notes

- `libmpv-dev` / `libepoxy-dev` are needed at build time (pkg-config deps of
  media_kit_video's plugin); `libmpv2` ships the runtime soname that gets
  **copied into the portable tar.gz** bundle.
- deb/rpm instead declare `libmpv2` / `mpv-libs` as distro dependencies
  (along with `libgtk-3-0`, `libstdc++6`, `libepoxy0`).

### Windows packaging notes

Inno Setup script: `packaging/windows/filmify.iss` (installer registers a
launcher; portable zip is a straight copy of the Release bundle).

## Signing caveat (Android)

Release APKs are currently signed with the **debug keystore**, and CI
generates a fresh one per runner — so **every release has a different
signing key** and users must uninstall before upgrading. Fixing this means a
proper release keystore (GitHub secret + `signingConfig` in
`android/app/build.gradle.kts`).

## Local builds

```sh
flutter build apk --release --split-per-abi
flutter build linux --release
flutter build windows --release
```
