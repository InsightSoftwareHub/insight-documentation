# Insight AutoPower v1.0.0 — User Guide

**Platform:** Windows 10 / Windows 11 (x64) · **Runtime:** .NET 10 Desktop Runtime · **License:** Freeware

## Overview
Insight AutoPower automates Windows power management actions (Shutdown, Restart, Sleep, Hibernate, Lock) on schedules, idle timers, or countdowns.

## Installation
1. Download `InsightAutoPower_Setup_v1.0.0.exe` (Installer) or `InsightAutoPower_Portable_v1.0.0.zip` (Portable) from the [official release](https://github.com/InsightSoftwareHub/insight-windows-releases/releases/tag/insight-autopower-v1.0.0).
2. Verify SHA-256:
   - `InsightAutoPower_Setup_v1.0.0.exe`: `7945587aff62cc81ed20d203f33e6059cb50ecf661be135d0cd51346bfe40391`
   - `InsightAutoPower_Portable_v1.0.0.zip`: `30bf626dd048a706df4caa793a49b5f87dae79cfa54ca1f36e67dee7d1d07c3a`
3. Run the installer and follow the setup wizard (or extract the portable ZIP to a folder of your choice).

## Usage & Safety Warnings
- Choose the desired power action (`Shutdown`, `Restart`, `Sleep`, `Lock`) and set a target time or countdown.
- **Important Warning:** Enabling *Force Close* terminates open applications without waiting for save prompts, which can cause loss of unsaved work. Always save documents before scheduling forced power actions.

## Updating & Uninstalling
- **Update:** Download the latest release from `InsightSoftwareHub/insight-windows-releases` and run the installer over your existing installation.
- **Uninstall:** Open *Windows Settings → Apps → Installed apps → Insight AutoPower → Uninstall* (or delete the portable folder if using the Portable edition).

## Support
- Product Page: [https://software.insight-ye.com/software/insight-autopower](https://software.insight-ye.com/software/insight-autopower)
- Email: [info@insight-ye.com](mailto:info@insight-ye.com)

## Troubleshooting
- If the program does not start, install Microsoft .NET 10 Desktop Runtime (x64). This release is framework-dependent.
- Check Windows power settings before relying on Sleep or Hibernate. Availability depends on the device configuration.
- Cancel a schedule before testing another action. Save open documents before any shutdown or restart.

## Privacy and licensing
The published repository identifies this release as freeware for personal and internal business productivity use. Review the product's bundled license for its full terms. This guide does not certify a complete network or telemetry audit.

## Release history
- 1.0.0: published Windows installer and portable package. These two downloads have separate checksums.
