# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.4] - 2026-12-02

### Fixed

- The README tells how to build a binary for macOS 13.0. The Swift bridge uses Swift concurrency for `WeatherService` APIs, which have no completion-handler form. With the default targets, macOS 11.0 on Apple silicon and macOS 10.12 on `x86_64`, the binary loads `libswift_Concurrency` through `@rpath` and stops at launch ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).
- The build script no longer adds the `usr/lib/swift/macosx` directory of the Xcode toolchain as an rpath. That directory does not contain the Swift runtime libraries ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).

## [0.4.3] - 2026-11-21

### Changed

- WeatherKit uses a distinct C string release symbol. Applications can now link WeatherKit and WebKit together.

## [0.4.2] - 2026-10-26

### Fixed

- Update the test assertions for Clippy 1.99 on hosted runners.

## [0.4.1] - 2026-10-26

### Fixed

- Build the Swift bridge with the default SwiftPM build engine and use its reported product directory.

## [0.4.0] - 2026-09-24

### Changed

- **Breaking:** the minimum supported Rust version is now 1.82 (was 1.76).
- `doom-fish-utils` requirement is now `>=0.4.1, <0.5`.

### Fixed

- Value fields now document the SI unit the bridge converts to: degrees
  Celsius, hectopascals, metres, metres per second, degrees, or a fraction
  from 0 to 1. Precipitation amounts are in metres and precipitation
  intensity is in metres per second, not millimetres or millimetres per hour.
  The README has a Units table. `DayForecast::maximum_visibility` and
  `minimum_visibility` are documented as WeatherKit's unitless value passed
  through unchanged.
- `WeatherAttribution`, `WeatherService::attribution` and the README now state
  Apple's requirement to show the Apple Weather mark and a link to the legal
  attribution page wherever WeatherKit data appears.
- The README names the `com.apple.developer.weatherkit` entitlement and the
  App ID capability it depends on.
- `COVERAGE.md` no longer lists the implemented macOS 15 statistics,
  summaries, weather changes, historical comparisons, trend types and
  `WeatherError` as deferred. The coverage audits say which SDK they were
  generated from and what their percentage measures.
- The statistics smoke test checks the values it receives.
- `build.rs` no longer adds the toolchain's Swift 5.5 back-deployment
  directory (`usr/lib/swift-5.5/macosx`) to the rpath of the crate's tests and
  examples. The rpath pointed into Xcode, so it never made back-deployment
  work on other machines; `libswift_Concurrency` resolves through
  `/usr/lib/swift`.
- `AsyncWeatherService` validates coordinates before it calls WeatherKit, as
  `WeatherService` already did. A non-finite or out-of-range latitude or
  longitude now returns an error without a service request.

## [0.3.6] - 2026-05-20

- Migrated local `take_string` body to call `doom_fish_utils::ffi_string::take_owned_cstring_c`. Centralises the duplicated FFI take-string pattern fleet-wide. No public API change.

## [0.3.5] - 2026-05-20

- Clippy hygiene sweep: cleared all `-D warnings` lints across the crate. No public API change.

## [0.3.4] - 2026-05-20

- Widen `doom-fish-utils` dependency bound to `<0.4` so the 0.3.x SPSC-ring release resolves cleanly. No source changes.

## [0.3.3] - 2026-05-19

- Bump MSRV from 1.70 to 1.76 to match fleet baseline.

## 0.3.2 - 2026-05-18

### Documentation

- Added concise Rustdoc coverage across the public WeatherKit wrapper surface outside `src/ffi/`, bringing public-item coverage to 100%.
- Added module-level docs for the non-FFI WeatherKit modules and refreshed the crate release metadata for the doc pass.

## 0.3.1 - 2026-05-16

### Fixes

- **Async safety**: all 10 `extern "C"` Swift-completion callbacks
  (`weather_cb`, `current_weather_cb`, `hourly_forecast_cb`,
  `daily_forecast_cb`, `minute_forecast_cb`, `weather_alerts_cb`,
  `availability_cb`, `attribution_cb`, `weather_changes_cb`,
  `historical_comparisons_cb`) were missing panic guards. Any Rust panic
  inside these callbacks would unwind across the FFI boundary — undefined
  behaviour. Each callback body is now wrapped in
  `doom_fish_utils::panic_safe::catch_user_panic`.
- **Unsafe hygiene**: added `// SAFETY:` comments to every `unsafe { … }`
  block in `src/async_api.rs`, `src/private.rs`, and `src/service.rs`
  (`OwnedHandle::drop`, `ServiceHandle::drop`, `ServiceHandle::acquire`,
  and all four `fetch_*_handle` helpers).
- **Cargo hygiene**: `doom-fish-utils` version constraint widened from
  `"0.1"` to `">=0.1, <0.3"` to leave room for the next minor release
  without requiring a version bump here.

## 0.3.0 - 2026-05-16

### Async API (Tier 1)

Added `async_api` module (enabled by the `async` Cargo feature) with
executor-agnostic `Future` newtypes wrapping every `async throws` surface
on `WeatherService`.  Backed by `@_cdecl` Swift thunks in
`swift-bridge/Sources/WeatherKitBridge/Async.swift`.

New Future types:

| Future type | Swift API |
|-------------|-----------|
| `WeatherFuture` | `WeatherService.weather(for:)` |
| `CurrentWeatherFuture` | `WeatherService.weather(for: including: .current)` |
| `HourlyForecastFuture` | `WeatherService.weather(for: including: .hourly)` |
| `DailyForecastFuture` | `WeatherService.weather(for: including: .daily)` |
| `MinuteForecastFuture` | `WeatherService.weather(for: including: .minute)` |
| `WeatherAlertsFuture` | `WeatherService.weather(for: including: .alerts)` |
| `AvailabilityFuture` | `WeatherService.weather(for: including: .availability)` |
| `AttributionFuture` | `WeatherService.attribution` |
| `WeatherChangesFuture` | `WeatherService.weather(for: including: .changes)` (macOS 15+) |
| `HistoricalComparisonsFuture` | `WeatherService.weather(for: including: .historicalComparisons)` (macOS 15+) |

New public item: `AsyncWeatherService` — entry point with methods matching
all of the above.

Added `examples/17_async_weather.rs` (run with `--features async`).
Added `tests/async_api_tests.rs` with 12 tests (happy-path + error-path,
auth-graceful).

### Other

- Added `doom-fish-utils` dependency (completion utilities).
- Added `pollster = "0.3"` dev-dependency.



- Added WeatherService multi-query helpers (`weather_including2` … `weather_including6` plus `weather_including_many`) and public `WeatherQuery` / `WeatherQueryResult` types.
- Wrapped the macOS 15 statistics, summary, weather-changes, and historical-comparison families, including `Trend`, `TrendBaseline`, `Percentiles`, and the new WeatherService statistics helpers.
- Added descriptor catalogs for `Precipitation`, `WeatherError`, `WindCompassDirection`, and `UVExposureCategory`, plus typed helper accessors on `Wind` and `UVIndex`.
- Added integration tests and examples for the new statistics, change-tracking, multi-query, and enum-catalog APIs.
- Updated `COVERAGE_AUDIT.md` to 100% non-exempt coverage.

## 0.2.0 - 2026-05-16

- Reworked the Swift bridge into one file per WeatherKit logical area with retained opaque handles and `_release` functions on the Rust side.
- Added individual `WeatherService` queries for current weather, daily/hourly/minute forecasts, weather alerts, availability, attribution, sun events, moon events, and pressure helpers.
- Added WeatherAttribution, SunEvents, MoonEvents, WeatherCondition, WeatherSeverity, PressureTrend, and MoonPhase descriptor catalogs.
- Added one example and one integration test per requested logical area, plus `COVERAGE.md` to track implemented vs deferred SDK surface.

## 0.1.0 - 2026-05-16

- Initial release.
- Added WeatherKit service access for current, hourly, daily, and minute forecasts.
- Added a smoke example that handles entitlement caveats gracefully.
