# Architecture

## Code layout

```
lib/
  core/
    db/        app_database.dart — sembast instance + open/close
    models/    plain Dart models (Movie, source, settings…)
    network/   movie_api_client.dart (http) + filmify_image_cache.dart
    state/     app_scope.dart, app_stores.dart, app_settings.dart,
               movie_library_store.dart, search_history_store.dart
    theme/     light/dark themes (purple primary + green accent)
    utils/     formatting helpers (incl. Persian numerals)
  features/    one folder per tab + details:
               shell, home, search, favorites, movies, details, settings
  l10n/        ARB translation sources + generated classes
               (English + Persian, RTL-aware)
  widgets/     shared widgets: gradient background, movie card, skeletons,
               full-window player modal, custom window controls…
```

## State management

State is intentionally **hand-rolled `ChangeNotifier` stores** — no
provider/riverpod/bloc. The stores live in `lib/core/state/` and are exposed
to the tree via `AppScope` (an `InheritedNotifier`-style scope).

**Why:** the app's state surface (settings, favorites, viewed markers, search
history, home pagination) is small and synchronous; a framework would add a
dependency and ceremony without buying anything. It also keeps the same code
running on Android, Linux and Windows.

## Persistence: sembast

`sembast` (pure Dart, NoSQL, file-based) is used instead of sqflite.
`app_database.dart` owns the single open database; stores read/write through
it. Everything works offline — favorites and viewed marks are local data,
decoupled from the upstream API.

## Upstream API contract

`MovieApiClient` (`lib/core/network/movie_api_client.dart`) talks to the
upstream movie API (`https://server-hi-speed-iran.info` by default):

- The **API key is sent as a URL path segment**, mirroring the upstream
  contract — not a header or query parameter.
- A built-in default key ships with the app; the user can override it in
  **Settings → API**.
- Endpoints used: newest / top-rated / by-year listings (paged, infinite
  scroll), search, movie details with download sources.
- Images go through `filmify_image_cache.dart` (cached_network_image +
  flutter_cache_manager) so posters/backdrops work offline once seen.

## Desktop shell

On Linux/Windows the app runs **frameless** with custom in-app window
controls (minimize/maximize/close) and a draggable title bar:

- The Linux runner is a custom GTK runner (`linux/runner/`): frameless +
  rounded window; window dragging is done via a signal-emission hook because
  a handler attached to `FlView` never fires — the Flutter engine's internal
  event box consumes the press.
- On GNOME Wayland, minimize is a protocol no-op; window moves must start
  synchronously inside the press handler.

## Video player

Tapping a download source opens a **full-window player modal** (media_kit /
libmpv). On Linux this needs the libmpv runtime — see
[Development](Development).
