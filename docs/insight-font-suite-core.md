# INSIGHT Font Suite Core 2.1.0 — internal candidate

Tagline EN: Install fonts from a folder you choose.
العبارة العربية: تثبيت الخطوط من مجلد يحدده المستخدم.

Description: A payload-free, one-shot Windows font installation utility. The user chooses an existing local folder containing TTF or OTF files. It scans that folder without recursion and skips destination filenames that already exist. No font collection is bundled.

Status: HOLD. This is not a public download announcement. The current Inno script requires elevation, sets Uninstallable=no, and copies selected fonts directly to the fonts directory. Its lifecycle, persistence after reboot, failed registration handling, source-folder preservation and duplicate behavior require disposable Windows runtime QA before release acceptance. Do not describe it as a conventional installed desktop manager with an uninstaller.

Candidate file: Insight_Font_Suite_Custom_Folder_Edition.exe
Version: 2.1.0
Size: 2,420,386 bytes
SHA-256: DCBCBA227F1BBC1A14E8C48401FB116AEBBB6E324A47FC3080F93FB63862FF0F

Open Fonts is a separate held package. The 508-row metadata registry does not prove redistribution rights for all 508 files. No lines from the owner's commercial font collection are included.

