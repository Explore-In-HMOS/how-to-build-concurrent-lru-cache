# How To Build Concurrent LRU Cache

HarmonyOS smart watch codelab that reads the accelerometer, gyroscope and heart rate sensors in three worker threads and merges the latest values into an `ArkTSUtils.SendableLruCache` guarded by an `ArkTSUtils.locks.AsyncLock`. A five-page `Swiper` shows sensor status with start/stop per sensor, the two axis readouts, heart rate and the cached snapshot. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI state management V2 (`@ComponentV2`, `@ObservedV2`, `@Trace`, `@Local`), Stage model |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor`), ArkTS (`worker.ThreadWorker`, `ArkTSUtils.SendableLruCache`, `ArkTSUtils.locks.AsyncLock`, `@Sendable`), Ability Kit (`abilityAccessCtrl`), Performance Analysis Kit |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE`, `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION`; all requested at runtime in `EntryAbility` |
| Workers | Declared in `entry/build-profile.json5` (`buildOption.sourceOption.workers`): `AccelerometerWorker`, `GyroscopeWorker`, `HeartRateWorker` |
| Bundle name | `com.hmosdemos.wearable.how_to_build_concurrent_lru_cache` |
| Tested on | Huawei Watch 5 |
| Tests | Template Hypium tests only (`entry/src/test/`, `entry/src/ohosTest/`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Swiper` with `StatusPage`, two `AxisPage`s, `HeartRatePage`, `CachedValuePage`, plus `PageDots` |
| `entry/src/main/ets/viewmodels/SensorViewModel.ets` | Starts/stops one `ThreadWorker` per sensor, keeps the `@Trace` values, writes to the cache every `CACHE_INTERVAL_MS = 1000` per active sensor |
| `entry/src/main/ets/models/SensorModel.ets` | `@Sendable SensorData`, `SendableLruCache` (single key `userId`), `AsyncLock` around every update |
| `entry/src/main/ets/workers/*.ets` | `sensor.on` / `sensor.off` on `startX` / `stopX` messages, posting readings back with `workerPort.postMessage` |
| `entry/src/main/ets/views/sensors/` | `StatusPage` (toggles), `AxisPage`, `HeartRatePage`, `CachedValuePage` |
| `entry/src/main/ets/views/components/` | `StatusBadge`, `PageDots` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Runtime permission request on window stage creation |

## How the concurrency works

- Worker script paths are passed as `entry/ets/workers/<Name>.ets`; a new worker must be added to both that path and the `workers` list in `entry/build-profile.json5`.
- Workers subscribe with `interval: 100000000` ns (100 ms). Stopping posts `stopX`, then `terminate()`s the worker.
- `updateSensorData` ignores fields that are `undefined` or exactly `0`, so a real zero reading never overwrites the cache.
- `HeartRateWorker` currently calls `sensor.off(SensorId.GYROSCOPE)` on stop instead of `HEART_RATE`; the subscription ends only because the worker is terminated.

## Before it runs

- Heart rate needs a physical watch worn on the wrist and the user granting `READ_HEALTH_DATA`; the emulator gives no real sensor data.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Unsubscribe every sensor you subscribe (`sensor.off` with the same `SensorId`) and terminate workers when stopping.
- Objects stored in the `SendableLruCache` must be `@Sendable`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
