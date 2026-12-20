# How to Make REST API Calls with Network Kit in ArkTS

Smart wearable (HarmonyOS watch) codelab for REST calls with Network Kit `http`. A scrollable page has five buttons, GET, POST, PUT, DELETE and Force Error, that call `https://jsonplaceholder.typicode.com/posts` (`/posts/1`, `/posts`, `/posts/0` for the 404). Each call shows a loading indicator, then the action, the HTTP status code and the parsed post or a typed error message. The code covers status validation, timeouts, retries with delay, per-verb headers, a network availability check and DTO-to-model mapping in an MVVM layout. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`Index`) hosting the `AppPage` component |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Network Kit (`http.createHttp`, `connection.getDefaultNetSync`, `getNetCapabilitiesSync`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit, Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO` |
| Bundle name | `com.hmosdemos.wearable.how_to_make_rest_api_calls_with_network_kit_in_arkts` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/common/constants/NetworkConstants.ets` | Base URL, `/posts` path, 8 s connect/read timeouts, `MAX_RETRY` 2, `RETRY_DELAY_MS` 1500 |
| `entry/src/main/ets/data/ApiRepository.ets` | All HTTP work: one `HttpRequest` per call (destroyed in `finally`), headers, status check, retry, JSON parse, error mapping |
| `entry/src/main/ets/model/` | `PostDto`/`PostInputDto` (wire), `PostModel` (UI), `ApiResult<T>` (status + data), `ApiRequestError` with `ApiErrorType` |
| `entry/src/main/ets/viewmodel/ApiViewModel.ets` | One `run*()` per button; emits `DemoUiState` to a listener callback |
| `entry/src/main/ets/viewmodel/DemoUiState.ets` | `CallStatus` (IDLE, LOADING, SUCCESS, ERROR) and the UI state shape |
| `entry/src/main/ets/pages/Index.ets` | Entry page; requests the two permissions in `aboutToAppear`, renders `AppPage` |
| `entry/src/main/ets/pages/AppPage.ets` | Buttons and result area; `@State ui` is replaced by the view model listener |
| `entry/src/main/ets/utils/NetworkUtil.ets` | `isNetworkAvailable()`: default net exists and has `NET_CAPABILITY_VALIDATED` |
| `entry/src/main/ets/utils/PermissionsUtil.ets` | `requestPermissionsFromUser` wrapper |

## Request and retry rules

- `send()` checks `NetworkUtil.isNetworkAvailable()` before every attempt and throws `NO_NETWORK` without retrying.
- Retried: `TIMEOUT` (Network Kit error `2300028`) and HTTP 408, 500, 502, 503, 504, up to `MAX_RETRY` times with `RETRY_DELAY_MS` between attempts. Never retried: 404, other 4xx, parse errors, unknown errors. `triggerNotFound()` passes 0 retries.
- Bodies are sent only for POST and PUT, with `Content-Type: application/json; charset=UTF-8`; every request sends `Accept: application/json`. An `Authorization` header placeholder is commented out in `buildHeader()`.
- JSONPlaceholder does not persist writes: POST returns id 101 and PUT/DELETE echo or return `{}` every time.

## Before it runs

- The watch needs a validated internet connection, and results depend on jsonplaceholder.typicode.com being up.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep Network Kit calls in `ApiRepository`; the view model maps errors to text, the view only renders `DemoUiState`.
- Create a new `HttpRequest` per request and always `off` its listeners and `destroy()` it.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or real API tokens.
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
