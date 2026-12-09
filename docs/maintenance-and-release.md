# INSIGHT Software — Maintenance and release procedure

## 1. Add a product
Create a stable Product ID/slug; preserve existing Android package IDs. Record source path, maintainer, platform, actual version/build, license, asset sources and publication status in the master registry. Reuse existing organization repositories; commercial source remains private.

## 2. Establish the baseline
Read MASTER_EXECUTION_STATE.json and the latest accepted handover. Record branch, HEAD, remote, dirty paths and the previously deployed production commit. Use an isolated worktree; never stage all files from a dirty original checkout. Preserve activation/API changes outside release scope. Do not repeat an unchanged successful test without a reason.

## 3. Build Windows packages
Use the project's existing build and installer scripts. Identify installer type, architecture and internal version; do not infer them from a filename. Build only changed or untested candidates. Keep output names unique and retain old files. Record framework prerequisites from the actual runtime configuration. Authenticode status is independent from a successful build.

## 4. Build and sign Android
Inventory existing release keystores and previously published certificate fingerprints before generating anything. Preserve the package ID and update-signing compatibility. Keystore generation requires explicit owner authorization. Passwords must be entered through a secure local prompt/approved secret mechanism, never chat, command-line literals, Git or reports. Existing hardcoded signing credentials, if present in local projects, must be migrated to a secure workflow before those source folders are shared or used by CI; no such source files belong in a public package.

Use the current Gradle wrapper and offline dependencies where available: assembleRelease for APK, bundleRelease for AAB. Do not relabel or simply re-sign a Debug build as a release. Check the final package with official SDK tools:

```powershell
apksigner verify --verbose --print-certs .\Release.apk
aapt dump badging .\Release.apk
```

Record package ID, versionName/versionCode, min/target SDK and the public certificate fingerprint. Test clean installation, compatible upgrade and primary functions on an appropriate device. Check current Google Play target/API, account testing, Data Safety, content-rating and asset requirements; a signed APK alone is not a Play submission.

## 5. Rights gate
For each font/image/database/audio/dependency, retain its exact source and applicable license, copyright, notices and redistribution conditions. Metadata detection is a candidate classification, not complete rights verification. Keep restricted/unknown assets on hold. Never replace Quran text or interpretation sources without documented provenance, integrity checks and owner approval.

## 6. Hash and register the exact artifact

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\Path\ApprovedArtifact.exe'
```

Record size in bytes and SHA-256 beside the internal version. Compare with the selected GitHub asset digest. Keep installer, portable and APK hashes separate. Same-version files may be different builds; the 2026-12-10 AutoPower evidence illustrates why the archived published binary must not be replaced by the differently hashed Output binary.

## 7. Candidate acceptance
Use a disposable Windows environment for installation, first launch, supported actions, update and uninstall. Verify source/user data preservation. Use actual Android devices/emulators for Android flows. Use isolated fixtures for license/API tests and never issue production licenses or perform purchases to test. Maintain PASS, VERIFIED, FAIL, PARTIAL, BLOCKED, NOT TESTED and other acceptance statuses at their real boundaries.

## 8. Publish GitHub Release
Prepare release notes with supported OS, prerequisites, license, known limitations, package types and checksum file. Create a draft candidate first when required. Publish only after acceptance and documented owner authorization. Existing working original-repository binaries can be referenced without duplicate uploads. Re-read the release to verify draft/prerelease state and asset metadata; a checksum attachment is not an installer.

## 9. Update website and documentation
Update both catalog data and download manifest from the same approved artifact. Mark a verified APK available only when its published asset exists; keep Debug/rights-held products unavailable. Do not change prices or activation behavior. Use actual product.icon paths. Structured data must reflect availability and must not invent ratings. Document overview, requirements, installation, use, troubleshooting, licensing/privacy boundaries, updates, removal, support and release history.

## 10. Verify preview
Verify the deployment's exact commit and the real URL. Use the authorized Vercel connection for protected previews; never disable deployment protection. Test EN/AR entry points, six Android details, key Windows pages, pricing, download/type separation, withheld releases, navigation, desktop/mobile layout, images, lang/dir, canonical/hreflang, sitemap, social metadata, JSON-LD and QR decoding. Review browser/server errors. Compare performance only with equivalent environments and conditions.

## 11. Production authorization and rollback
Confirm commercial hosting terms and owner approval before main merge or production promotion. Current 2026-12-10 software production baseline is 79954d0c3aadc20ba9f0e9d2b90f285944167382, deployment dpl_APDFY7pUB57SBB8ntsXWqabRWWp9. Revalidate this baseline before a later release. Record the approved new commit/deployment and rollback target. If rollback is needed, use the platform's approved rollback/redeploy flow or a normal revert PR; never force-push or rewrite main history. Check the live affected pages once after an authorized production change.

## 12. External distribution
Use the per-platform register to check product suitability, existing listings, current account/fees, required assets and permission to mirror. Validate actual manifests with official tools and exercise installer/uninstaller behavior before submission. Obtain explicit submission authorization if still required. Record submission ID/link/status and external review outcomes; prepared copy is not SUBMITTED or accepted.

## 13. Analytics and discoverability
Reuse approved event names. Separate click, request, completed download, install, activation and purchase. Verify GA4 configuration instead of creating fake IDs. Keep personal and license data out of analytics. Reuse existing IndexNow integration and notify only legitimately changed pages after approved deployment. Search Console/Bing access, sitemap acceptance and actual indexing are separate evidence.

## 14. Preserve archives
No file is moved solely because it looks old. Record original/proposed path, reason, size, applicable hash/version, dependency checks, owner approval and restore method. Move only after explicit approval and confirmed path independence. Never move keys/license data or build inputs without impact review. No archive move occurred in this execution.

## 15. Handover and package verification
Update state after each phase, preserving completed evidence and listing actual next commands/owner prerequisites. Generate acceptance counts from the CSV, not prose. Exclude passwords, tokens, keystores, activation keys, customer data, node_modules, build output, duplicate binaries and restricted assets. Run ZIP CRC validation, then record file count, size and SHA-256 outside the ZIP. Use PARTIAL while executable technical requirements remain; external approvals alone do not justify claiming all technical work complete.

