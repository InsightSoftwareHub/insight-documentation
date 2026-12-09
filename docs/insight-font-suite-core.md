# INSIGHT Font Suite Core 2.1.0 — internal candidate

Tagline EN: Install fonts from a folder you choose.
العبارة العربية: تثبيت الخطوط من مجلد يحدده المستخدم.

Description: A payload-free, one-shot Windows font installation utility. The user chooses an existing local folder containing TTF or OTF files. It scans that folder without recursion and skips destination filenames that already exist. No font collection is bundled.

Status: HOLD. This is not a public download announcement. The current Inno script requires elevation, sets Uninstallable=no, and copies selected fonts directly to the fonts directory. Its lifecycle, persistence after reboot, failed registration handling, source-folder preservation and duplicate behavior require disposable Windows runtime QA before release acceptance. Do not describe it as a conventional installed desktop manager with an uninstaller.

Candidate file: Insight_Font_Suite_Custom_Folder_Edition.exe
Version: 2.1.0
Size: 2,420,386 bytes
SHA-256: DCBCBA227F1BBC1A14E8C48401FB116AEBBB6E324A47FC3080F93FB63862FF0F

Open Fonts is separate from the Core executable. A free, verified subset candidate is now published as [INSIGHT Open Fonts0.1.0](https://github.com/InsightSoftwareHub/insight-windows-releases/releases/tag/insight-open-fonts-v0.1.0):8 unmodified fonts from Amiri(4), IBM Plex Sans(3) and Source Code Pro(1), with official OFL1.1 license texts, original copyright notices, a file manifest and SHA256. It is a prerelease asset pack, not Core runtime acceptance. All other historical font candidates are excluded from this release; the original local collection is preserved. The historical508-row metadata registry does not establish redistribution rights for its entire contents.

Pack SHA256:5067D65FED3BD076FDB305DEB64A6A95515209241855BB962C1AAAB588679A98. Size:1,397,671 bytes.

