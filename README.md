# `GNSS-EST-1` — Space-Weather-Conditioned GNSS Interference & Spoofing Monitor

> **Experimental Scientific Feed Only:** Aggregate anonymized regional ADS-B v2 corridor statistics paired with live NOAA SWPC space-weather telemetry (`Kp`, GOES X-ray, `Dst`). Contains **zero** individual aircraft identifiers (no ICAO hex, tail numbers, or callsigns). Never replaces official NOTAMs, FAA/EASA advisories, or ATC guidance.

- **Last Update (UTC):** `2027-01-02T11:39:22+00:00`
- **Space-Weather Context:** `QUIET` (`Kp=1.67`, `X-ray=A/B`, `Dst=-17.0 nT`)
- **Active Regional Alerts:** `3` / `10` corridors

## Live Corridor Status

| Corridor | Role | Status | Airborne v2 | Degraded Integrity | Baro–Geom Alt Divergence | Stealth High-NIC Flag |
|---|---|---|---:|---:|:---:|:---:|
| **Baltic / Kaliningrad Corridor** | `MONITOR` | **`REGIONAL_GNSS_JAMMING`** | 66 | 12.1% | no | no |
| **Gulf of Finland / Baltic-East** | `MONITOR` | **`REGIONAL_GNSS_JAMMING`** | 28 | 10.7% | no | no |
| **Western Black Sea / Romania** | `MONITOR` | **`ELEVATED_WATCH`** | 120 | 5.0% | no | no |
| **Eastern Med / Cyprus / Levant** | `MONITOR` | **`REGIONAL_JAMMING_AND_SPOOFING`** | 14 | 21.4% | YES | YES |
| **Persian Gulf / Strait of Hormuz** | `MONITOR` | **`LOW_TRAFFIC`** | 5 | 80.0% | no | no |
| **Taiwan Strait / East China Sea** | `MONITOR` | **`NOMINAL`** | 67 | 0.0% | no | no |
| **Iceland / Sub-Auroral Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 9 | 0.0% | no | no |
| **Alaska / Auroral Oval Control** | `AURORAL_CONTROL` | **`NOMINAL`** | 15 | 0.0% | no | no |
| **Central Europe Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 337 | 1.5% | no | no |
| **US Midwest Baseline Control** | `QUIET_CONTROL` | **`NOMINAL`** | 133 | 0.0% | no | no |

## Machine-Readable Feeds & Weekly Digest
- **Live Corridor JSON:** [`feeds/latest_gnss_status.json`](feeds/latest_gnss_status.json)
- **Corridor Map GeoJSON (RFC 7946):** [`feeds/latest_gnss_corridors.geojson`](feeds/latest_gnss_corridors.geojson)
- **Alert RSS 2.0 Feed:** [`feeds/gnss_alerts_rss.xml`](feeds/gnss_alerts_rss.xml)
- **Rolling 7-Day Interference Digest:** [`feeds/weekly_ew_digest.md`](feeds/weekly_ew_digest.md)
- **Historical Alert Log CSV:** [`feeds/gnss_alerts_log.csv`](feeds/gnss_alerts_log.csv)

## What Makes `GNSS-EST-1` Different
- **15-Minute Cadence:** Continuous regional updates rather than 24-hour daily aggregates.
- **Space-Weather Attribution:** Pairs geopolitical/maritime corridors with high-latitude auroral controls (`Alaska`, `Iceland`) and live NOAA geomagnetic/X-ray telemetry to separate natural solar-ionospheric scintillation from localized RF interference.
- **Dual-Channel Spoofing Detection:** Tracks multi-aircraft barometric-vs-geometric altitude divergence to flag active GNSS spoofing even when spoofed receivers continue broadcasting high `NIC`.

---
*Published by [Axiomorph Research](https://github.com/axiomorph-research) (`@axiomorph-research.bsky.social` · `feedback@axiomorph-research.org`) under CC0-1.0.*
