# `GNSS-EST-1` — Space-Weather-Conditioned GNSS Interference & Spoofing Monitor

> **Experimental Scientific Feed Only:** Aggregate anonymized regional ADS-B v2 corridor statistics paired with live NOAA SWPC space-weather telemetry (`Kp`, GOES X-ray, `Dst`). Contains **zero** individual aircraft identifiers (no ICAO hex, tail numbers, or callsigns). Never replaces official NOTAMs, FAA/EASA advisories, or ATC guidance.

- **Last Update (UTC):** `2027-01-02T07:13:30+00:00`
- **Space-Weather Context:** `QUIET` (`Kp=2.0`, `X-ray=C1.7`, `Dst=-26.0 nT`)
- **Active Regional Alerts:** `1` / `10` corridors

## Live Corridor Status

| Corridor | Role | Status | Airborne v2 | Degraded Integrity | Baro–Geom Alt Divergence | Stealth High-NIC Flag |
|---|---|---|---:|---:|:---:|:---:|
| **Baltic / Kaliningrad Corridor** | `MONITOR` | **`NOMINAL`** | 51 | 2.0% | no | no |
| **Gulf of Finland / Baltic-East** | `MONITOR` | **`NOMINAL`** | 14 | 7.1% | no | no |
| **Western Black Sea / Romania** | `MONITOR` | **`NOMINAL`** | 75 | 1.3% | no | no |
| **Eastern Med / Cyprus / Levant** | `MONITOR` | **`REGIONAL_JAMMING_AND_SPOOFING`** | 14 | 35.7% | YES | YES |
| **Persian Gulf / Strait of Hormuz** | `MONITOR` | **`LOW_TRAFFIC`** | 4 | 50.0% | no | no |
| **Taiwan Strait / East China Sea** | `MONITOR` | **`NOMINAL`** | 64 | 0.0% | no | no |
| **Iceland / Sub-Auroral Control** | `AURORAL_CONTROL` | **`LOW_TRAFFIC`** | 5 | 0.0% | no | no |
| **Alaska / Auroral Oval Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 10 | 0.0% | no | no |
| **Central Europe Baseline Control** | `QUIET_CONTROL` | **`ELEVATED_WATCH`** | 280 | 0.7% | YES | no |
| **US Midwest Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 14 | 0.0% | no | no |

## What Makes `GNSS-EST-1` Different
- **15-Minute Cadence:** Continuous regional updates rather than 24-hour daily aggregates.
- **Space-Weather Attribution:** Pairs geopolitical/maritime corridors with high-latitude auroral controls (`Alaska`, `Iceland`) and live NOAA geomagnetic/X-ray telemetry to separate natural solar-ionospheric scintillation from localized RF interference.
- **Dual-Channel Spoofing Detection:** Tracks multi-aircraft barometric-vs-geometric altitude divergence to flag active GNSS spoofing even when spoofed receivers continue broadcasting high `NIC`.

---
*Published by [Axiomorph Research](https://github.com/axiomorph-research) (`@axiomorph-research.bsky.social` · `feedback@axiomorph-research.org`) under CC0-1.0.*
