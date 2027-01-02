# `GNSS-EST-1` — Space-Weather-Conditioned GNSS Interference & Spoofing Monitor

> **Experimental Scientific Feed Only:** Aggregate anonymized regional ADS-B v2 corridor statistics paired with live NOAA SWPC space-weather telemetry (`Kp`, GOES X-ray, `Dst`). Contains **zero** individual aircraft identifiers (no ICAO hex, tail numbers, or callsigns). Never replaces official NOTAMs, FAA/EASA advisories, or ATC guidance.

- **Last Update (UTC):** `2027-01-02T04:24:59+00:00`
- **Space-Weather Context:** `ELEVATED_SOLAR` (`Kp=1.0`, `X-ray=C1.6`, `Dst=-30.0 nT`)
- **Active Regional Alerts:** `4` / `10` corridors

## Live Corridor Status

| Corridor | Role | Status | Airborne v2 | Degraded Integrity | Baro–Geom Alt Divergence | Stealth High-NIC Flag |
|---|---|---|---:|---:|:---:|:---:|
| **Baltic / Kaliningrad Corridor** | `MONITOR` | **`REGIONAL_GNSS_JAMMING`** | 18 | 22.2% | no | no |
| **Gulf of Finland / Baltic-East** | `MONITOR` | **`ELEVATED_WATCH`** | 10 | 20.0% | no | no |
| **Western Black Sea / Romania** | `MONITOR` | **`REGIONAL_GNSS_SPOOFING`** | 59 | 11.9% | YES | no |
| **Eastern Med / Cyprus / Levant** | `MONITOR` | **`REGIONAL_GNSS_JAMMING`** | 10 | 30.0% | no | no |
| **Persian Gulf / Strait of Hormuz** | `MONITOR` | **`LOW_TRAFFIC`** | 5 | 100.0% | no | no |
| **Taiwan Strait / East China Sea** | `MONITOR` | **`NOMINAL`** | 56 | 0.0% | no | no |
| **Iceland / Sub-Auroral Control** | `AURORAL_CONTROL` | **`LOW_TRAFFIC`** | 3 | 0.0% | no | no |
| **Alaska / Auroral Oval Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 11 | 0.0% | no | no |
| **Central Europe Baseline Control** | `QUIET_CONTROL` | **`REGIONAL_GNSS_JAMMING`** | 36 | 22.2% | no | no |
| **US Midwest Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 119 | 0.0% | no | no |

## What Makes `GNSS-EST-1` Different
- **15-Minute Cadence:** Continuous regional updates rather than 24-hour daily aggregates.
- **Space-Weather Attribution:** Pairs geopolitical/maritime corridors with high-latitude auroral controls (`Alaska`, `Iceland`) and live NOAA geomagnetic/X-ray telemetry to separate natural solar-ionospheric scintillation from localized RF interference.
- **Dual-Channel Spoofing Detection:** Tracks multi-aircraft barometric-vs-geometric altitude divergence to flag active GNSS spoofing even when spoofed receivers continue broadcasting high `NIC`.

---
*Published by [Axiomorph Research](https://github.com/axiomorph-research) (`@axiomorph-research.bsky.social` · `feedback@axiomorph-research.org`) under CC0-1.0.*
