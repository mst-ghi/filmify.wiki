# Filmify Wiki

Bilingual (English / فارسی) movie discovery & download hub — a Flutter app for
Android, Linux and Windows.

This wiki documents the project's internals. For downloads and feature
overview, see the [README](https://github.com/mst-ghi/filmify#readme).

## Pages

- **[Architecture](Architecture)** — code layout, state management, the
  sembast decision, the upstream API contract.
- **[Releases](Releases)** — versioning contract, split-per-ABI APKs,
  packaging (deb/rpm/tar.gz, setup.exe/zip), signing caveat.
- **[Development](Development)** — build prerequisites per platform,
  including the media_kit/libmpv quirks on Linux.

## Quick facts

- Flutter (stable channel), Dart SDK ^3.12.2
- State: hand-rolled `ChangeNotifier` stores (`lib/core/state/`)
- Persistence: sembast (pure Dart, no native sqlite)
- Player: media_kit (mpv/libmpv under the hood)
- Platforms: Android, Linux, Windows
