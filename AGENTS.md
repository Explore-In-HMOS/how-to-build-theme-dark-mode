# How to Build Theme Dark Mode

HarmonyOS smart watch codelab for runtime theming: a static watch face (clock, date and heart rate text from string resources) inside a `WithTheme` scope that switches between a light theme and an AMOLED dark theme with a pure-black background. A semi-transparent control panel holds a theme toggle button with `stateStyles` (normal, pressed, disabled) and an `ArcButton` at the bottom edge that blurs the heart rate text with `obscured()` (Privacy Mode). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/Index`) |
| SDK | HarmonyOS 6.0.1(21) target, 6.0.0(20) compatible (`build-profile.json5`) |
| Kits | ArkUI (`ThemeControl`, `WithTheme`, `CustomTheme`, `CustomColors`, `ArcButton`, `ColorMetrics`, `LengthMetrics`) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Sets `ThemeControl.setDefaultTheme(lightTheme)`, holds `isDark` and `isPrivacyMode`, `RelativeContainer` layout |
| `entry/src/main/ets/theme/AppThemes.ets` | `LightColors`, `DarkColors`, `LightTheme` (with `darkColors` for system dark mode), `DarkTheme` |
| `entry/src/main/ets/components/WatchFace.ets` | Reads theme tokens in `onWillApplyTheme`; heart rate text with `obscured` |
| `entry/src/main/ets/components/ControlPanel.ets` | Theme button (`@Styles` per state, 300 ms disable after tap), privacy `ArcButton`, panel `opacity(0.85)` |
| `entry/src/main/resources/base/element/color.json`, `dark/element/color.json` | Light and dark color resources |
| `entry/src/main/resources/rawfile/font.css` | `@font-face` for `WatchFont` pointing at `rawfile/WatchFont.ttf` |

## How it works

- Themed components pick up colors in `onWillApplyTheme(theme)`; only the `Colors` tokens `brand`, `fontPrimary`, `fontSecondary`, `backgroundPrimary` are customized.
- `obscured()` needs an explicit width and height on the target `Text` to render.
- `WatchFont.ttf` is not in the repo and nothing registers the font from ArkTS (`font.registerFont`), so `fontFamily('WatchFont')` falls back to the system font. Add the file and a registration call to use a custom face.
- `EntryAbility` sets the color mode to `COLOR_MODE_NOT_SET`, so the system setting still drives the `dark/` resources.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (API 21 SDK); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
