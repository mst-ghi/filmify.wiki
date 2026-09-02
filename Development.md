# Development

## Toolchain

- **Flutter** stable channel (Dart SDK ^3.12.2)
- Android: Android SDK + JDK 17
- Linux: GTK 3 dev packages, ninja, `clang`/cmake
- Windows: Visual Studio 2022 desktop workload

```sh
git clone https://github.com/mst-ghi/filmify.git
cd filmify
flutter pub get
flutter run   # debug on a connected device / desktop
```

## Platform-specific build notes

### Android

```sh
flutter build apk --release --split-per-abi
```

Plugins (media_kit et al.) pin NDK `28.2.13676358`; the project currently
declares an older NDK, which only produces a backward-compatibility warning.
Gradle warns about plugins applying the Kotlin Gradle Plugin
(package_info_plus, share_plus, wakelock_plus) — harmless today, will need
plugin upgrades later.

### Linux (libmpv / media_kit quirks)

media_kit_video's Linux plugin resolves `PkgConfig::mpv` and
`PkgConfig::epoxy` at build time, so you need:

```sh
sudo apt-get install libgtk-3-dev liblzma-dev ninja-build \
  libmpv-dev libmpv2 libepoxy-dev
```

If pkg-config can't find mpv (e.g. a root-free local libmpv install), point
it at the `.pc` files:

```sh
export PKG_CONFIG_PATH="$HOME/.cache/filmify-mpv/lib/pkgconfig:$PKG_CONFIG_PATH"
flutter build linux --release
```

A root-free libmpv can live in `~/.cache/filmify-mpv`; the bundled `.so`
files are wired into the CMake build so the app bundle is self-contained.

### Windows

`flutter build windows --release` — needs the VS desktop workload; no extra
runtime deps (mpv ships with the media_kit libs).

## API key

A default key is built in. To test with a different upstream key, set it in
**Settings → API** at runtime. The key travels as a **URL path segment**
(see [Architecture](Architecture)).

## Project conventions

- Hand-rolled `ChangeNotifier` stores in `lib/core/state/` — new global
  state goes there, exposed via `AppScope` (no provider/riverpod/bloc).
- All user-facing strings go through `lib/l10n/` ARB files (English +
  Persian); regenerate with `flutter gen-l10n`.
- Home grid is a responsive ladder: 1 column (mobile) → up to 6 (desktop,
  >1200 dp); the 1-column tier uses a 2.8 aspect.
- Slivers on the details page paint in reverse order (no overlap into the
  pinned `SliverAppBar`).
- Tests: the `test/` folder is intentionally empty (deliberate decision).
