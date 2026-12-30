# device_electronica7_rgb

Опциональное устройство часов «Электроника-7» RGB для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core) (ESP32): матрица WS2812 7×16 со шрифтами из ФС, эффектами, переходными анимациями, ticker и перелистыванием цифр.
/ Optional "Elektronika-7" RGB matrix clock device for EspModular-Core (ESP32): WS2812 7×16 matrix with filesystem fonts, effects, transitions, ticker and digit flip animations.

## Features

- Displays `HH:MM`, manual 4-character text or scrolling ticker on a 7×16 WS2812 matrix.
- Hardware: 114 WS2812 LEDs — 112 matrix LEDs (7×16) + 2 colon LEDs (indices 112 lower, 113 upper); DATA=GPIO16 (`dataPin`), `dataPin=-1` disables output.
- Output drivers: NeoPixelBus, I2S0 by default; `-D E7_USE_RMT=1` selects RMT.
- Fonts: 45 glyphs 4×7 (`0-9`, `A-Z`, punctuation) in PROGMEM and `/e7fonts/digital7.fnt` (`FORMAT=4`), regenerated from the built-in table if missing/outdated.
- Effects: `mono`, `rainbow`, `grad_static`, `grad_dynamic`, `colorcycle` with palette/cycle/frequency settings.
- 12 time transition effects (`timeFx`), digit flip on minute changes, and pre-sync "rain" animation until valid time.
- Bus modes `off`/`auto`/`macro`; public setters apply without saving, `e7.save`/`e7.save_mode` persist.
- Platforms: ESP32 only.
- Environments: `esp32_electronica7_rgb` and `esp32_electronica7_rgb_macros` (with `module_macros`).
- Included sensor modules (for macros): BMP280, CCS811, HDC1080, VEML7700.

### Required modules

| Component | Environments | Purpose |
|---|---|---|
| `module_udp` | both | UDP discovery/telemetry |
| `module_otaclient` | both | OTA updates |
| `module_ds3231` | both | RTC time source |
| `module_bmp280` | both | Temperature/pressure readings |
| `module_ccs811` | both | Air quality readings |
| `module_hdc1080` | both | Humidity/temperature readings |
| `module_macros` | `esp32_electronica7_rgb_macros` | Lua scenarios |
| `module_veml7700` | macros env | Ambient light readings |

## Resources (`core_state`)

Namespace `e7` (`res = 1`, `prio = 70`). Writing resources other than `e7.mode`/`e7.save_mode` is allowed only in `macro` mode.

| Resource | Type | Description |
|---|---|---|
| `e7.mode` | ENUM | Bus mode: `off`/`auto`/`macro` |
| `e7.display` | ENUM | Display mode: `clock`/`manual`/`ticker` |
| `e7.effect` | ENUM | Color effect |
| `e7.brightness` | I32 | Brightness 0..255 |
| `e7.colon_blink` | I32 | Colon blink period, s (`0` = always on) |
| `e7.speed` | I32 | Animation speed 1..50 |
| `e7.color` | STR | Digits color `#RRGGBB` |
| `e7.text` | STR | Manual text (4 chars) |
| `e7.show` | STR | Show text: ≤4 chars static, longer starts ticker |
| `e7.ticker` | STR | Ticker text (up to 64 chars) |
| `e7.ticker_speed` | I32 | Ticker speed, ms/px (10..200) |
| `e7.ticker_dir` | ENUM | Ticker direction: `left`/`right` |
| `e7.flip` | ENUM | Digit flip: `none`/`up`/`down` |
| `e7.flip_speed` | I32 | Digit flip speed 0..2 |

Functions: `e7.mode`, `e7.display`, `e7.effect`, `e7.brightness`, `e7.colon_blink`, `e7.speed`, `e7.color`, `e7.text`, `e7.show`, `e7.ticker`, `e7.ticker_speed`, `e7.ticker_dir`, `e7.flip`, `e7.flip_speed`, `e7.save`, `e7.save_mode`.

## Configuration

`/config_e7rgb.json`:

| Field | Description |
|---|---|
| `busMode` | Bus mode `0` off / `1` auto / `2` macro |
| `displayMode` | `0` clock / `1` manual / `2` ticker |
| `tickerText`, `tickerSpeed`, `tickerDirection` | Ticker text (≤64 chars), ms/px (10..200), `0` left / `1` right |
| `digitFlip`, `digitFlipSpeed` | Flip `0` none / `1` up / `2` down; speed `0` slow / `1` normal / `2` fast |
| `dataPin`, `brightness`, `colonBlink` | WS2812 pin (default 16), brightness (default 25), colon blink period 0..10 s |
| `effect`, `effectDir`, `animSpeed`, `colorsCount`, `cycleMode`, `palette[8]` | Color effect parameters |
| `digitsColor`, `digitsColor2` | Colors `#RRGGBB` (default `#00FF00` / `#0000FF`) |
| `origin`, `direction`, `layout` | Matrix orientation/layout |
| `timeFx`, `timeFxFreq`, `timeFxDur`, `timeFxBg` | Time transition effect configuration |
| `rainEnabled`, `rainDurMin`, `rainIntensity`, `rainSettleDur` | Pre-sync rain animation |
| `fontFile` | Font path (default `/e7fonts/digital7.fnt`) |
| `manualText` | Manual 4-character text |

Old field `mode` is ignored and removed on save. Colors are strings `#RRGGBB` (invalid/read errors fall back to `#FFFFFF`).

## Web & Terminal

Web page: `electronica7-rgb.html` (`web/_menu.html`).

HTTP endpoints:

- `GET /e7rgb/save` — save configuration;
- `GET /e7rgb/info` — CVT status/config;
- `GET /e7rgb/fonts` — font information;
- `GET /e7rgb/ver` — module version.

Terminal command `e7` (`e7 help`):

- `show`, `effect <0..4|name>`, `brightness <0..255>`, `speed <1..50>`;
- `text <text>`, `ticker <text>`, `ticker off`, `ticker speed <10..200>`, `ticker dir <left|right>`;
- `flip <none|up|down> [slow|normal|fast]`, `save`, `save_mode`, `help`.

Example Lua scenarios are in `web/macros/` (for example `e7_sensors_cycle_15s.lua`).

## Installation

1. Clone this device and its required modules into `src/` (or run `python python/fetch_modules.py --env esp32_electronica7_rgb_macros`).
2. Add `+<device_electronica7_rgb/>` and the modules listed in its `.ini` to the env `src_filter`.
3. Add `src/device_electronica7_rgb/device_electronica7_rgb.ini` and the `.ini` files of the required modules to `extra_configs` in `platformio.ini`.
4. Build the env; the device is registered via `[registry]`.

```bash
pio run -e esp32_electronica7_rgb
pio run -e esp32_electronica7_rgb_macros
```

See [`AGENTS.md`](AGENTS.md) for matrix mapping, effects, macro examples and acceptance details.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
