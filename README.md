# `GNSS-EST-1` — Space-Weather-Conditioned GNSS Interference & Spoofing Monitor

> **Experimental Scientific Feed Only:** Aggregate anonymized regional ADS-B v2 corridor statistics paired with live NOAA SWPC space-weather telemetry (`Kp`, GOES X-ray, `Dst`). Contains **zero** individual aircraft identifiers (no ICAO hex, tail numbers, or callsigns). Never replaces official NOTAMs, FAA/EASA advisories, or ATC guidance.

- **Last Update (UTC):** `2026-12-27T11:07:10+00:00`
- **Space-Weather Context:** `QUIET` (`Kp=1.0`, `X-ray=C2.4`, `Dst=-15.0 nT`)
- **Active Regional Alerts:** `1` / `10` corridors

## Live Corridor Status

| Corridor | Role | Status | Airborne v2 | Degraded Integrity | Baro–Geom Alt Divergence | Stealth High-NIC Flag |
|---|---|---|---:|---:|:---:|:---:|
| **Baltic / Kaliningrad Corridor** | `MONITOR` | **`ELEVATED_WATCH`** | 79 | 5.1% | no | no |
| **Gulf of Finland / Baltic-East** | `MONITOR` | **`NOMINAL`** | 26 | 0.0% | no | no |
| **Western Black Sea / Romania** | `MONITOR` | **`ELEVATED_WATCH`** | 123 | 6.5% | no | no |
| **Eastern Med / Cyprus / Levant** | `MONITOR` | **`NOMINAL`** | 55 | 0.0% | no | no |
| **Persian Gulf / Strait of Hormuz** | `MONITOR` | **`REGIONAL_JAMMING_AND_SPOOFING`** | 58 | 19.0% | YES | YES |
| **Taiwan Strait / East China Sea** | `MONITOR` | **`NOMINAL`** | 58 | 0.0% | no | no |
| **Iceland / Sub-Auroral Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 8 | 0.0% | no | no |
| **Alaska / Auroral Oval Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 23 | 0.0% | no | no |
| **Central Europe Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 337 | 0.3% | no | no |
| **US Midwest Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 85 | 0.0% | no | no |

## What Makes `GNSS-EST-1` Different
- **15-Minute Cadence:** Continuous regional updates rather than 24-hour daily aggregates.
- **Space-Weather Attribution:** Pairs geopolitical/maritime corridors with high-latitude auroral controls (`Alaska`, `Iceland`) and live NOAA geomagnetic/X-ray telemetry to separate natural solar-ionospheric scintillation from localized RF interference.
- **Dual-Channel Spoofing Detection:** Tracks multi-aircraft barometric-vs-geometric altitude divergence to flag active GNSS spoofing even when spoofed receivers continue broadcasting high `NIC`.

---
*Published by [Axiomorph Research](https://github.com/axiomorph-research) (`@axiomorph-research.bsky.social` · `feedback@axiomorph-research.org`) under CC0-1.0.*
