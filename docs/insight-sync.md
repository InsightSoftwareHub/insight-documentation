# INSIGHT SYNC Pro v2.1.7 — User Guide

**Platform:** Windows 10 / Windows 11 (x64) · **License:** Commercial / Trial

## Overview
INSIGHT SYNC Pro provides local-first folder synchronization, backup mirroring, and directory comparison for Windows workstations and external drives.

## Installation
1. Download `INSIGHT_SYNC_Setup_v2.1.7.exe` from the [official release](https://github.com/InsightSoftwareHub/insight-windows-releases/releases/tag/insight-sync-v2.1.7).
2. Verify SHA-256:
   - `INSIGHT_SYNC_Setup_v2.1.7.exe`: `81c8203814dc9d6d1116fb32db7f8068bb3d88b68768bc142fb0f76d1f66c914`
3. Run the installer and complete the setup wizard.

## Usage
1. Select a **Source Folder** and **Destination Folder**.
2. Choose synchronization mode (*Mirror*, *Two-Way Sync*, or *Incremental Backup*) and run a preview scan before applying changes.
3. Review file differences and execute synchronization.

## Licensing, Updating & Uninstalling
- **Licensing:** Trial mode is built in; activation information is available at [software.insight-ye.com/pricing](https://software.insight-ye.com/pricing).
- **Uninstall:** Open *Windows Settings → Apps → Installed apps → INSIGHT SYNC Pro → Uninstall*.

## Support
- Product Page: [https://software.insight-ye.com/software/insight-sync](https://software.insight-ye.com/software/insight-sync)
- Email: [info@insight-ye.com](mailto:info@insight-ye.com)

## Requirements and troubleshooting
Use the published Windows x64 installer. Confirm that the source and destination are accessible and that you have permission to write to the destination. Test a synchronization job using disposable folders before selecting important data. Mirror operations may remove destination content according to the chosen mode; inspect the preview first.

## Updates
Close the application, preserve your task configuration and backups, then install an approved newer release. Keep the previous installer until the update has been checked. Do not change activation data or purchase another license merely to test an update.

## Privacy
This guide documents local folder synchronization. Follow the application's actual activation flow for license checks. No claim is made here that all licensing operations are offline or that a full network audit has been completed.

## Release history
- 2.1.7: official published installer; SHA-256 above matches GitHub release metadata.
