# `GNSS-EST-1` — Space-Weather-Conditioned GNSS Interference & Spoofing Monitor

> **Experimental Scientific Feed Only:** Aggregate anonymized regional ADS-B v2 corridor statistics paired with live NOAA SWPC space-weather telemetry (`Kp`, GOES X-ray, `Dst`). Contains **zero** individual aircraft identifiers (no ICAO hex, tail numbers, or callsigns). Never replaces official NOTAMs, FAA/EASA advisories, or ATC guidance.

- **Last Update (UTC):** `2026-12-30T11:56:51+00:00`
- **Space-Weather Context:** `ELEVATED_SOLAR` (`Kp=3.67`, `X-ray=A/B`, `Dst=-38.0 nT`)
- **Active Regional Alerts:** `2` / `10` corridors

## Live Corridor Status

| Corridor | Role | Status | Airborne v2 | Degraded Integrity | Baro–Geom Alt Divergence | Stealth High-NIC Flag |
|---|---|---|---:|---:|:---:|:---:|
| **Baltic / Kaliningrad Corridor** | `MONITOR` | **`ELEVATED_WATCH`** | 57 | 5.3% | no | no |
| **Gulf of Finland / Baltic-East** | `MONITOR` | **`NOMINAL`** | 35 | 0.0% | no | no |
| **Western Black Sea / Romania** | `MONITOR` | **`REGIONAL_GNSS_JAMMING`** | 60 | 13.3% | no | no |
| **Eastern Med / Cyprus / Levant** | `MONITOR` | **`ELEVATED_WATCH`** | 79 | 5.1% | YES | no |
| **Persian Gulf / Strait of Hormuz** | `MONITOR` | **`REGIONAL_JAMMING_AND_SPOOFING`** | 27 | 37.0% | YES | YES |
| **Taiwan Strait / East China Sea** | `MONITOR` | **`NOMINAL`** | 61 | 0.0% | no | no |
| **Iceland / Sub-Auroral Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 19 | 0.0% | no | no |
| **Alaska / Auroral Oval Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 21 | 0.0% | no | no |
| **Central Europe Baseline Control** | `QUIET_CONTROL` | **`ELEVATED_WATCH`** | 332 | 3.9% | no | no |
| **US Midwest Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 145 | 0.0% | no | no |

## What Makes `GNSS-EST-1` Different
- **15-Minute Cadence:** Continuous regional updates rather than 24-hour daily aggregates.
- **Space-Weather Attribution:** Pairs geopolitical/maritime corridors with high-latitude auroral controls (`Alaska`, `Iceland`) and live NOAA geomagnetic/X-ray telemetry to separate natural solar-ionospheric scintillation from localized RF interference.
- **Dual-Channel Spoofing Detection:** Tracks multi-aircraft barometric-vs-geometric altitude divergence to flag active GNSS spoofing even when spoofed receivers continue broadcasting high `NIC`.

---
*Published by [Axiomorph Research](https://github.com/axiomorph-research) (`@axiomorph-research.bsky.social` · `feedback@axiomorph-research.org`) under CC0-1.0.*
