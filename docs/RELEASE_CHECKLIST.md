# MeshHalla first-release checklist

MeshHalla 0.5.0 (versionCode 47) is the stable-version source in the new repository, based on owner-tested PR #51 (0.5.0-RC2, versionCode 46). Optional local signing is unchanged; no application functionality or MeshCore protocol changes. Test the new clean checkout before distribution.

## Owner's local acceptance

- [ ] Open a clean source checkout in Android Studio, sync using the checked-in Gradle 8.11.1 wrapper, JDK 17, SDK 35, NDK 27.0.12077973 and CMake 3.22.1. Run `gradlew.bat --version` to verify the runtime before building. Gradle 9.6+ is incompatible with AGP 8.9.2. Confirm Android Studio also uses JDK 17, not Java 25. Decline automatic AGP/Gradle upgrades.
- [ ] Run `gradlew.bat :app:testDebugUnitTest :app:assembleDebug` locally (Windows).
- [ ] Install over the prior matching debug variant and signing key; check About, version, upstream credits and the new offline notices. Verify Back and rotation.
- [ ] Verify the existing map markers, offline pack, contacts, saved history/favorites, channel and direct messages, radio settings, adverts, landscape layout, composer and reconnect. Repeater/multi-hop operation and actual RF frequency change/read-back still require appropriate hardware and a suitable test opportunity.
- [ ] Review unredacted diagnostics locally before sharing any export. Confirm the privacy description matches observed behavior.

## Distribution readiness

- [ ] Resolve release dependencies locally with `gradlew.bat :app:dependencies --configuration releaseRuntimeClasspath`. Review licenses and notices of all resolved dependencies, native libraries and assets, including required notices for excluded META-INF resources. Include them in the distributed app and source as applicable. The packaged direct-family inventory is only a starting point.
- [ ] Verify an unsigned release build with no optional signing properties, then configure all four local properties as described in [local release signing](RELEASE_SIGNING.md) and run `gradlew.bat :app:assembleRelease`. Use the existing release key from PR #49. Confirm an incomplete local configuration fails clearly; restore the valid configuration before testing the signed APK. Do not commit keys, passwords or machine-specific settings.
- [ ] Check that the signed APK installs as an update of signed PR #49 without uninstalling or clearing local data. Check About reports 0.5.0 / 47. Confirm the debug and release variants are separate.
- [ ] Verify the generated APK with Android SDK Build Tools' `apksigner verify --print-certs <signed-apk>`. Verify the application ID, version, packaged notices, and upgrade behavior on a device. The debug suffix remains separate from release.
- [ ] Confirm the release artifact, [release notes](RELEASE_NOTES.md), license/credits, privacy notice and supported features before distribution. No Play Store readiness claim is made by this checklist.

Official Android signing guide: https://developer.android.com/studio/publish/app-signing

## Clean repository migration

- [x] Preserve the old repository/history, upstream license and attribution.
- [x] Select the merged owner-tested source revision and omit tracked generated files and machine-local settings. See [source provenance](SOURCE_PROVENANCE.md).
- [x] Keep application ID, namespace, storage names and debug-export schema stable; point About to the new project.
- [ ] Test a clean new checkout locally and verify the signed upgrade. Complete distribution readiness checks before publishing APK/release assets.
