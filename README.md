# `GNSS-EST-1` — Space-Weather-Conditioned GNSS Interference & Spoofing Monitor

> **Experimental Scientific Feed Only:** Aggregate anonymized regional ADS-B v2 corridor statistics paired with live NOAA SWPC space-weather telemetry (`Kp`, GOES X-ray, `Dst`). Contains **zero** individual aircraft identifiers (no ICAO hex, tail numbers, or callsigns). Never replaces official NOTAMs, FAA/EASA advisories, or ATC guidance.

- **Last Update (UTC):** `2026-12-24T04:24:04+00:00`
- **Space-Weather Context:** `STORM_IONOSPHERIC` (`Kp=4.67`, `X-ray=A/B`, `Dst=-53.0 nT`)
- **Active Regional Alerts:** `3` / `10` corridors

## Live Corridor Status

| Corridor | Role | Status | Airborne v2 | Degraded Integrity | Baro–Geom Alt Divergence | Stealth High-NIC Flag |
|---|---|---|---:|---:|:---:|:---:|
| **Baltic / Kaliningrad Corridor** | `MONITOR` | **`REGIONAL_GNSS_JAMMING`** | 11 | 27.3% | no | no |
| **Gulf of Finland / Baltic-East** | `MONITOR` | **`LOW_TRAFFIC`** | 3 | 33.3% | no | no |
| **Western Black Sea / Romania** | `MONITOR` | **`REGIONAL_JAMMING_AND_SPOOFING`** | 73 | 13.7% | YES | no |
| **Eastern Med / Cyprus / Levant** | `MONITOR` | **`ELEVATED_WATCH`** | 32 | 6.2% | no | no |
| **Persian Gulf / Strait of Hormuz** | `MONITOR` | **`REGIONAL_GNSS_JAMMING`** | 65 | 9.2% | no | no |
| **Taiwan Strait / East China Sea** | `MONITOR` | **`NOMINAL`** | 63 | 0.0% | no | no |
| **Iceland / Sub-Auroral Control** | `AURORAL_CONTROL` | **`LOW_TRAFFIC`** | 1 | 0.0% | no | no |
| **Alaska / Auroral Oval Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 12 | 0.0% | no | no |
| **Central Europe Baseline Control** | `QUIET_CONTROL` | **`ELEVATED_WATCH`** | 64 | 3.1% | no | no |
| **US Midwest Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 199 | 0.0% | no | no |

## What Makes `GNSS-EST-1` Different
- **15-Minute Cadence:** Continuous regional updates rather than 24-hour daily aggregates.
- **Space-Weather Attribution:** Pairs geopolitical/maritime corridors with high-latitude auroral controls (`Alaska`, `Iceland`) and live NOAA geomagnetic/X-ray telemetry to separate natural solar-ionospheric scintillation from localized RF interference.
- **Dual-Channel Spoofing Detection:** Tracks multi-aircraft barometric-vs-geometric altitude divergence to flag active GNSS spoofing even when spoofed receivers continue broadcasting high `NIC`.

---
*Published by [Axiomorph Research](https://github.com/axiomorph-research) (`@axiomorph-research.bsky.social` · `feedback@axiomorph-research.org`) under CC0-1.0.*
