# Countdown Timer

SportWatch countdown timer. The index page is a swiper with 5, 10, 20, 30 and 60 minute choices, each with an arc progress; tapping one opens the timer page with play, pause and reset, an arc that shrinks from 100% to 0%, a short vibration at 30 seconds left and a long one at the end. Swipe right to go back. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 6.0.0(20) target, 4.0.0(10) compatible (`build-profile.json5`) |
| System modules | `@system.vibrator`, `@ohos.router` |
| Permissions | None |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | `timeList` with the durations; passes the choice as `initialDurationInMinutes` |
| `entry/src/main/js/MainAbility/pages/timer/timer.js` | Countdown logic: `setTime`, `start`, `pause`, `reset` |
| `entry/src/main/js/MainAbility/images/` | Play, pause and replay icons |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the timer works

- `initialDurationInMinutes` is a router param written into the page's `data` before `onInit`; `setTime()` turns it into seconds.
- One module-level `setInterval` handle (`tick`) drives the countdown; `remaining` keeps the position across pause and resume.
- The countdown counts interval ticks, not wall clock time, so it drifts or stops if the system suspends the app.
- Vibration calls are wrapped in `try`; `vib30Done` keeps the 30 second alert to one per run.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch). Vibration needs a physical watch.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Imports are `@system.vibrator` and `@ohos.router`.
- Every page must be listed in `module.js[].pages` of `config.json`; the route is that exact string, including case.
- Clear the `tick` interval before leaving the timer page.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
