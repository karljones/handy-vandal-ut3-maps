# Handy Vandal — UT3 Map Releases

Public map and mod distribution packages for **Unreal Tournament 3** (PC / Steam / Retail, patched with Titan Pack).

All release `.zip` archives are hosted under [GitHub Releases](https://github.com/karljones/handy-vandal-ut3-maps/releases) to keep downloads fast and avoid Git history bloat.

## Available Maps

| Map | Version | Size | Direct Download | SHA-256 (short) |
|---|---:|---:|---|---|
| **Kandor** (`VNDL-Kandor`) | 1.0.0 | 23.3 MiB | [VNDL-Kandor-1.0.0.zip](https://github.com/karljones/handy-vandal-ut3-maps/releases/download/VNDL-Kandor-v1.0.0/VNDL-Kandor-1.0.0.zip) | `5993b2052857` |

Full checksums are in [SHA256SUMS.txt](SHA256SUMS.txt) and machine-readable metadata is in [releases.json](releases.json).

---

## Installation (Windows — Documents Only)

> **Nothing goes under `Program Files` / `Steam\steamapps\common\Unreal Tournament 3`.** Everything installs into your `Documents` folder.

1. Download the map `.zip` from the table above (or from [Releases](https://github.com/karljones/handy-vandal-ut3-maps/releases)).
2. Open your UT3 Documents folder in Explorer:
   ```text
   Documents\My Games\Unreal Tournament 3
   ```
3. Copy the `UTGame` folder from the `.zip` into that folder and choose **Merge / Replace** if Windows asks.
   - Scripts land in `...\UTGame\Published\CookedPC\Script\`
   - Localization lands in `...\UTGame\Published\CookedPC\Localization\INT\`
   - Map assets land in `...\UTGame\Published\CookedPC\CustomMaps\...`
   - Shared content packages land in `...\UTGame\Published\CookedPC\`
   - Instant Action & map configs land in `...\UTGame\Config\`
4. Start Unreal Tournament 3 normally (**no command-line flags needed**).
5. Go to **Instant Action → Handy Vandal** and select the map.

### Dedicated Server / Multiplayer
Every client and the server need the same release `.zip` extracted into `...\UTGame\`.

## Verification

In PowerShell, verify a downloaded zip against [SHA256SUMS.txt](SHA256SUMS.txt):

```powershell
Get-FileHash .\VNDL-Kandor-1.0.0.zip -Algorithm SHA256
```
