# Coffee Tracker

Smart wearable (HarmonyOS watch) caffeine tracker. The home page shows today's total against the 400 mg daily limit (warning from 300 mg) and a 7-day line chart drawn on a `Canvas` with the limit as a dashed line. An add page lists 20 preset drinks in four categories (coffee, tea, energy drink, other) with favorites sorted first, a custom page logs any drink and amount, and a statistics page shows weekly figures and today's entries with delete. Data stays in local preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` in `Index` with `routerMap` (`route_map.json`: `AddCaffeine`, `CustomCaffeine`) plus a local `navDestination` builder for `StatisticsPage` |
| SDK | `compatibleSdkVersion` 5.1.0(18), `targetSdkVersion` 6.0.0(20) (`build-profile.json5`); `modelVersion` 6.0.0 |
| Kits | `@ohos.data.preferences`, `@ohos.events.emitter`, Ability Kit, ArkUI (`Canvas`) |
| Permissions | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Today's total, limit status, 7-day canvas chart, buttons to statistics and add |
| `pages/AddCaffeine.ets` | `AddCaffeineBuilder`: category filter, preset list, favorite toggle, link to the custom page |
| `pages/CustomCaffeine.ets` | `CustomCaffeineBuilder`: free name and mg amount |
| `pages/StatisticsPage.ets` | `StatisticsPageBuilder`: weekly stats and today's entries with delete |
| `viewmodels/CaffeineViewModel.ets` | Page-facing API, limit status and percentage |
| `repositories/CaffeineRepository.ets` | Preferences store `caffeine_tracker_v2` (`caffeine_entries`, `favorite_drinks`); daily, 7-day and weekly aggregates |
| `models/CaffeineModels.ets` | `PRESET_DRINKS`, categories, `DAILY_LIMIT` (400), `WARNING_LIMIT` (300) |

## Data flow

- Every write emits `emitter` event id `1`; `Index` and `StatisticsPage` reload on it. They subscribe in `aboutToAppear` and never call `emitter.off`, so each visit to `StatisticsPage` adds another listener.
- Entries are stored as one JSON array under `caffeine_entries`; all aggregates are computed by filtering it by date.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (target API 20).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- New routed pages need a builder function and an entry in `resources/base/profile/route_map.json`.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
