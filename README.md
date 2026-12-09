# INSIGHT Software — Official User Documentation

Welcome to the official documentation repository for **INSIGHT Software** (Windows utilities and Android applications).

## Published Product Guides

| Product | Platform | Version | Guide | Official Release |
|---|---|---|---|---|
| **Insight AutoPower** | Windows 10/11 (x64) | `v1.0.0` | [docs/insight-autopower.md](docs/insight-autopower.md) | [GitHub Release](https://github.com/InsightSoftwareHub/insight-windows-releases/releases/tag/insight-autopower-v1.0.0) |
| **INSIGHT SYNC Pro** | Windows 10/11 (x64) | `v2.1.7` | [docs/insight-sync.md](docs/insight-sync.md) | [GitHub Release](https://github.com/InsightSoftwareHub/insight-windows-releases/releases/tag/insight-sync-v2.1.7) |
| **Insight Player (Android)** | Android 8.0+ (API 26–35) | `v1.2.0` | [docs/insight-player-android.md](docs/insight-player-android.md) | [GitHub Release](https://github.com/InsightSoftwareHub/insight-android-releases/releases/tag/insight-player-v1.2.0) |

## SHA-256 Verification (Windows & Android)

On Windows PowerShell, verify any downloaded installer or APK before running:

```powershell
Get-FileHash -Algorithm SHA256 .\DownloadedFile.exe
```

Compare the output hash against the `SHA256SUMS.txt` attached to each official GitHub Release.

## Support & Official Links

- **Official Website:** [https://software.insight-ye.com/](https://software.insight-ye.com/)
- **Arabic Portal:** [https://software.insight-ye.com/ar](https://software.insight-ye.com/ar)
- **Support Email:** [info@insight-ye.com](mailto:info@insight-ye.com)

## Release maintenance and held candidates

- [Maintenance, acceptance gates and rollback](docs/maintenance-and-release.md)
- [Font Suite Core 2.1.0 candidate limitations](docs/insight-font-suite-core.md) — held for runtime acceptance and publication approval.

A published GitHub APK is separate from Google Play availability. The Android website catalog remains pending production approval. Historical runtime results are identified by their original artifact hash; a new local build is not automatically an approved update.
