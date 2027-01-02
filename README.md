# SENTIENT releases

Downloads of the SENTIENT IIoT platform for the **SENTIENT Platform Manager**
(SENTIENT Setup). No source code lives here.

<!-- downloads:start -->
## Downloads

| Product | Latest | What it is |
|---|---|---|
| SENTIENT | [SENTIENT 4.4.3.40](https://github.com/QuakeString/sentient-release/releases/tag/4.4.3.40) | The platform for Windows and Linux; installed and updated by the Platform Manager. Docker: `quakestring/sentient`. |
| SENTIENT Platform Manager | [SENTIENT Platform Manager 0.9.40](https://github.com/QuakeString/sentient-release/releases/tag/spm-v0.9.40) | Installs, updates, backs up and manages SENTIENT (Windows installer, also in the [Microsoft Store](https://apps.microsoft.com/detail/9PP6JLZV7S2R); Linux .deb, .rpm, Arch, AppImage and Flatpak packages, and a plain binary). The Flatpak is for managing SENTIENT on other computers (remote management); installing or managing SENTIENT on this same computer needs the .deb, .rpm, AppImage or Arch package. |
| SENTIENT Gateway | [Sentient Gateway 4.24.0](https://github.com/QuakeString/sentient-release/releases/tag/gateway-4.24.0) | Connects field devices and PLCs to SENTIENT (Windows installer, Linux packages). |
| SENTIENT mobile app | [SENTIENT mobile app 2.1.0-42](https://github.com/QuakeString/sentient-release/releases/tag/SENTIENT-mobile-app-2.1.0-42) | Android app for SENTIENT dashboards and alarms. |

Every release page lists its files with their SHA-256.

## Which gateway for which SENTIENT

An older gateway connects too, but what the table names does not work with it.

| SENTIENT | Gateway | Needed for |
|---|---|---|
| 4.4.3.39 or later | 4.24.0 or later | ONVIF camera connector |
| 4.4.3.34 or later | 4.23.0 or later | OPC UA server and Modbus server on the gateway |
| 4.4.3.31 or later | 4.22.0 or later | MTConnect connector for CNC machine tools |
| 4.4.3.30 or later | 4.21.0 or later | DNP3: session key limit and SHA-1 switch |
| 4.4.3.29 or later | 4.20.0 or later | S7CommPlus: PLC alarms, PLC identity and comments, PLCs without TLS |
| 4.4.3.28 or later | 4.19.1 or later | Vibration waveforms from IO-Link sensors for Asset Health |
| 4.4.3.27 or later | 4.19.0 or later | IO-Link master connector |
| 4.4.3.26 or later | 4.18.7 or later | OPC UA: Scan network |
| 4.4.3.25 or later | 4.18.6 or later | OPC UA: packed values and scheduled method calls |
| 4.4.1.4 or later | 4.18.2 or later | Deleting a connector removes it from the gateway |
| 4.4.1.3 or later | 4.18.0 or later | Fanuc CNC (FOCAS) connector |
| 4.4.1.2 or later | 4.17.0 or later | Serial port list and Modbus device detection |
| 4.3.0.58 or later | 4.16.0 or later | S7CommPlus |
| 4.3.0.55 or later | 4.13.3 or later | The gateway it was released with |
| 4.3.0.54 or later | 4.13.1 or later | The gateway it was released with |
<!-- downloads:end -->

Each release is tagged with the SENTIENT version (for example `4.3.0.48`) and
carries:

| File | What |
|---|---|
| `manifest.json` | The version, and every file below with its size and SHA-256 |
| `sentient-payload.tar` | SENTIENT for Windows x64 (server, schema tool, UI, system data) |
| `postgresql-18.6-1-windows-x64-binaries.zip` | PostgreSQL for Windows, as SENTIENT Setup installs it |
| `timescaledb-postgresql-18-windows-amd64.zip` | TimescaleDB for that PostgreSQL |
| `vc_redist.x64.exe` | Microsoft Visual C++ runtime |
| `sentient-payload-linux-x86_64.tar` | SENTIENT for Linux x86_64 (native systemd installs) |

SENTIENT Setup and the Platform Manager read
`https://github.com/QuakeString/sentient-release/releases/latest/download/manifest.json`,
download what the computer needs and check every file against its SHA-256
before using it. Docker installs use the `quakestring/sentient` image instead.

Running SENTIENT needs a licence, managed inside SENTIENT.

Copyright © 2026 INVENIA SYSTEMS and the SENTIENT Authors. All rights reserved.
