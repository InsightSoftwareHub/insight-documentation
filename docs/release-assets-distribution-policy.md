# INSIGHT Software — Release Asset Distribution Policy

Owner-approved policy. Applies to future releases; does not approve production deployment or an unreleased application.

- Windows binaries: https://github.com/InsightSoftwareHub/insight-windows-releases
- Android binaries: https://github.com/InsightSoftwareHub/insight-android-releases
- Documentation: https://github.com/InsightSoftwareHub/insight-documentation
- Do not create extra repositories, storage subscriptions or CDNs without necessity and authorization.

Website download buttons must resolve to real, version-pinned GitHub Release Asset URLs. Preserve existing working /download redirects, installer/portable/APK separation, legacy GitHub URLs and existing download-click analytics. Never proxy binary bytes through website functions or store large APK/EXE/ZIP files in the website deployment. Do not re-upload a healthy verified existing file solely to change its namespace. Use the approved central repositories for new releases; a checksum-only release does not provide an installer asset.

Before changing a link, match product, release version/date/notes, filename, byte size and SHA-256 to actual published asset metadata. Use HEAD or small Range requests when supported; do not repeatedly download large files. Do not invent unavailable installers, portable variants or releases. Preserve old working links.

Only signed, acceptance-approved Release APKs may be exposed for direct installation. AAB files are for Google Play submission, not end-user installation links. QR codes point to the official application page, not an APK or AAB. Display Google Play Coming Soon until a real approved store URL exists. Never publish Debug builds, signing keys, passwords or activation secrets.

Mushaf Al-Tebyan remains free and unpublished until its resource rights and acceptance tests are complete. After acceptance, publish its signed Release APK in insight-android-releases and link directly to that asset. Do not separately publish its database or internal datasets without necessity and verified redistribution rights.

Keep downloads separate from license purchase. Do not expose paid editions that lack the existing license protection. Preserve prices, License Engine behavior and current analytics. Do not add a payment gateway.

Font Suite and VMware remain DEFERRED_BY_OWNER and outside the active launch scope. This policy does not reopen either workstream.

GitHub Releases reduces website storage and binary bandwidth, but it does not establish commercial hosting eligibility, API compatibility, durable license storage, stable signing keys or analytics delivery. Website hosting, secure server-side licensing, persistent data and provider-specific analytics require separate verification. No DNS change, paid service, payment method, PR merge or production release is authorized by this policy.
