# Gaming TV & Monitor HDR Peak Brightness Reference (74 Models + PS5 / Switch 2 / GTA 6 / RTX HDR)

Open JSON/CSV reference dataset of **74 OLED, QD-OLED, Mini-LED TVs, gaming monitors, and handhelds** (10% HDR window peak luminance in nits + HGiG menu paths), paired with Sony's non-linear **PS5 / PS5 Pro 0–31 Adjust HDR PQ scale** and transparent calibration starting-point formulas.

> **Interactive Browser Calculators (100% Free, Local JS, Zero Sign-Up):** Built to power **[HDR Calibrator (hdrcalibrator.com)](https://hdrcalibrator.com/)**.

## Included Open Data Files

| File | Contents | Interactive Web Companion |
|---|---|---|
| [`data/displays-74.json`](data/displays-74.json) | 74 TVs, monitors & handhelds (`peak_nits_10pct_window`, `panel_type`, `hgig_menu_path`, nearest HGiG `ps5_clicks`) | [TV Peak Brightness in Nits — 74 OLED & Mini-LED Models](https://hdrcalibrator.com/tv-peak-brightness-database) |
| [`data/displays-74.csv`](data/displays-74.csv) | Flat CSV export of all 74 displays for spreadsheets & community comparison tables | [TV Peak Brightness in Nits — 74 OLED & Mini-LED Models](https://hdrcalibrator.com/tv-peak-brightness-database) |
| [`data/ps5-pq-clicks.json`](data/ps5-pq-clicks.json) | Complete Sony PS5 / PS5 Pro `0–31` non-linear ST.2084 PQ clicks-to-nits lookup table | [PS5 HDR Settings Calculator](https://hdrcalibrator.com/ps5-hdr-calibration-calculator) |
| [`data/formulas.json`](data/formulas.json) | Documented starting-point math for GTA 6, PS5, Nintendo Switch 2 (`21.0.0+`), and NVIDIA RTX HDR | [GTA 6 HDR Calculator](https://hdrcalibrator.com/) |

## Companion Web Calculators (`hdrcalibrator.com`)

- **[GTA 6 HDR Calculator](https://hdrcalibrator.com/)** — Interactive Max Brightness, Paper White & Black Levels calculator with Dark Room Ref, Dim (Shadow Safe), and Bright Room presets + real-time split-screen preview.
- **[GTA 6 HDR Settings Guide (Patch 1.0.3.0)](https://hdrcalibrator.com/gta-6-hdr-settings)** — Why default `600 / 50 / 50` looks washed out or crushed, linked Paper White ↔ Max Brightness compensation, per-tier OLED/Mini-LED tables, and PS5 HDMI handshake reset.
- **[GTA 6 HDR Einstellungen Rechner (Deutsch)](https://hdrcalibrator.com/de)** — Kostenloser deutscher GTA 6 HDR Rechner für OLED-, Mini-LED- und Gaming-TVs (Max Brightness, Paper White & Black Levels).
- **[PS5 / PS5 Pro HDR Settings Calculator](https://hdrcalibrator.com/ps5-hdr-calibration-calculator)** — Exact `0–31` non-linear Adjust HDR clicks-to-nits converter (separating panel-size variants such as LG C4 42"/48" vs. 55"+ and Samsung S90D QD-OLED vs. WOLED).
- **[Nintendo Switch 2 HDR Settings Calculator](https://hdrcalibrator.com/switch-2-hdr-calculator)** — Updated for System Update `21.0.0+` (Y-button 10-nit readout on Screen 1 and `+5 / +6 / +7` Paper White clicks on Screen 2).
- **[NVIDIA RTX HDR Settings Calculator](https://hdrcalibrator.com/rtx-hdr-calculator)** — ITU BT.2408 Paper White targets, exact `Middle Grey = PaperWhite × 0.5^Gamma`, Contrast (`0 / +25 / +50`), and neutral `-25` Saturation.
- **[TV Peak Brightness in Nits Chart (74 OLED & Mini-LED Models)](https://hdrcalibrator.com/tv-peak-brightness-database)** — Searchable & filterable 74-model peak brightness in nits table with HGiG menu paths and PS5 clicks.

## Sample Displays (from `data/displays-74.json`)

| Display Model | Panel | 10% HDR Peak | PS5 HGiG Clicks | TV Tone Mapping Path |
|---|---|---:|---:|---|
| LG G5 OLED (2025) | OLED | **2250 nits** | **21 clicks** (2321 nits) | `Game Optimizer > Dynamic Tone Mapping: HGiG` |
| LG G4 OLED (2024) | OLED | **1410 nits** | **18 clicks** (1509 nits) | `Game Optimizer > Dynamic Tone Mapping: HGiG` |
| LG C5 OLED (2025) | OLED | **1180 nits** | **16 clicks** (1133 nits) | `Game Optimizer > Dynamic Tone Mapping: HGiG` |
| LG C4 OLED (55-83") | OLED | **1050 nits** | **15 clicks** (982 nits) | `Game Optimizer > Dynamic Tone Mapping: HGiG` |
| LG C4 OLED (42"/48") | OLED | **820 nits** | **14 clicks** (850 nits) | `Game Optimizer > Dynamic Tone Mapping: HGiG` |
| LG B4 OLED (2024) | OLED | **640 nits** | **12 clicks** (638 nits) | `Game Optimizer > Dynamic Tone Mapping: HGiG` |
| Samsung S95F QD-OLED (2025) | OLED | **2150 nits** | **20 clicks** (2010 nits) | `Game Mode > Game HDR: Basic (HGiG)` |
| Samsung S90D QD-OLED (55-77") | OLED | **1150 nits** | **16 clicks** (1133 nits) | `Game Mode > Game HDR: Basic (HGiG)` |
| Samsung S90D WOLED (42"/48"/83") | OLED | **820 nits** | **14 clicks** (850 nits) | `Game Mode > Game HDR: Basic (HGiG)` |
| Sony A95L QD-OLED (2023/2024) | OLED | **1150 nits** | **16 clicks** (1133 nits) | `HDR Tone Mapping: Gradation Preferred` |
| TCL QM8K Mini-LED (2025) | MINILED | **3200 nits** | **23 clicks** (3096 nits) | `Game Master > Dynamic Tone Mapping: Off / HGiG` |
| Hisense U8N Mini-LED (2024) | MINILED | **2650 nits** | **22 clicks** (2680 nits) | `Game Mode > Active Contrast: Off (HGiG)` |
| ASUS ROG Swift OLED PG32UCDM (Peak 1000) | OLED | **1000 nits** | **15 clicks** (982 nits) | `OSD > Console HDR / Peak 1000` |

*(See [`data/displays-74.csv`](data/displays-74.csv) or [`data/displays-74.json`](data/displays-74.json) for all 74 models across 15 brands.)*

## Honest Technical Scope & Disambiguation

- **Starting Points, Not a Hardware Colorimeter:** Web tools and static tables cannot read HDMI EDID or measure light output like a physical colorimeter (CalMAN / DisplayCAL). Treat all figures as grounded Game Mode starting points compiled from published 10% HDR window benchmarks (RTINGS / HDTVTest) and manufacturer HDR specifications where lab tests are unavailable. Unit variance, panel size, firmware updates, and ambient room lighting affect real output.
- **Handheld PS5 Applicability:** Built-in handheld screens (`steamdeck-oled` and `switch2-handheld`) have `null` / blank `ps5_clicks_hgig` and `ps5_pq_nits_at_click` values because Sony's PS5 Adjust HDR curve applies only to external HDMI displays.
- **Independent Utility:** Not affiliated with Rockstar Games, Take-Two Interactive, Sony Interactive Entertainment, Nintendo, Microsoft, NVIDIA, or any TV manufacturer.
- **Disambiguation:** `hdrcalibrator.com` is a gaming/console HDR calibration suite — distinct from `hdrcalculator.com` (photography AEB bracketing), `hdrgamer.com` (static reference blog), and Microsoft's installable Windows HDR Calibration ICC profiler.

## Contributions & Measurement Corrections

Spot a size-variant nit difference, firmware change (e.g., future GTA 6 or Switch 2 updates), or missing 300–500 nit mainstream TV / gaming monitor? Open an Issue or Pull Request with a measurement source (RTINGS, HDTVTest, or hardware probe log), or contact `contact@hdrcalibrator.com`.

## License

Released under the **MIT License** ([`LICENSE`](LICENSE)). Attribution to **[HDR Calibrator (hdrcalibrator.com)](https://hdrcalibrator.com/)** is appreciated.
