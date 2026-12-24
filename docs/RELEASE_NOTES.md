# MeshHalla 0.5.0 Stable

Stable-version source (versionCode 47), migrated from the owner-tested 0.5.0-RC2 / PR #51. Android 10 (API 29) and above; intended for compatible MeshCore Companion Radio firmware using Nordic UART over Bluetooth LE.

## What's included

- Native live map with contact/advert markers, roles, favorites and named groups, filters, route overlays, reported-position distance, cached node locations and offline raster PMTiles packs.
- Direct and channel messaging, drafts, local history and read/unread state, delivery/relay evidence where available, and user-initiated sharing of the connected radio's stored location.
- Packet feed, locally retained traffic analytics, diagnostic exports and saved-node management.
- My Nodes watch list and foreground quiet-time indications, direct/flood advert commands, radio identity and configuration settings, and explicit confirmations before RF changes.
- Responsive portrait/landscape layout, original MeshHalla icon, About, upstream attribution, privacy notice and dependency notices.
- Optional local release signing, with the old application ID retained for signed upgrades.

## Validation status

The owner reports that PR #49 compiled in debug and release modes and that a signed release APK was installed and worked. Earlier feature checks were reported working across multiple phone and radio tests; the report does not establish complete device, firmware, accessibility, retention or long-session coverage. PR #50 was merged, but the owner reported Gradle 9.6.0 failing during application of AGP 8.9.2 because of a removed internal Gradle API. PR #51 selected Gradle 8.11.1 and retained the signing changes. After restoring Android Studio's local AGP 8.9.2 / Java 17 settings, the owner reported all builds and signing were working. This source migration preserves that tested baseline. The new checkout, version 0.5.0 signed APK, upgrade and resolved dependency notices still require owner verification; no APK is supplied by the migration.

## Limitations and deferred work

- Repeater and multi-hop paths still need validation with active repeater hardware. Actual RF frequency switching/read-back and extended observation windows were not fully confirmed. Selected-node distance is straight-line geographic distance, not a terrain or RF line-of-sight analysis.
- Radio acceptance and observed channel relays do not establish delivery to every recipient. Map nodes show reported or saved positions, not continuous live tracking.
- Offline packs support the existing raster PMTiles v3 format; online maps depend on their providers. CoreScope/CHATTER, geofencing, new background notifications, Windows port and additional major features remain deferred.
- Local databases do not add app-level encryption. Review diagnostic exports and the privacy notice before sharing data.
- Complete resolved dependency/asset notice verification and signed upgrade acceptance are distribution gates. The stable-version source does not constitute Play Store readiness or a verified signed APK.

See [release checklist](RELEASE_CHECKLIST.md), [local signing](RELEASE_SIGNING.md), [privacy notice](../PRIVACY.md), and [upstream notices](../UPSTREAM_NOTICES.md).

## Upgrade and repository continuity

The package/namespace, release ID org.meshtop.android, debug suffix .debug, database/preferences/storage identifiers, and diagnostic export format are unchanged. Use the same key for an in-place upgrade. The clean MeshHalla repository retains source provenance, credits and license from the merged and owner-tested candidate. See [source provenance](SOURCE_PROVENANCE.md). The original repository stays intact. Map Pack Creator 0.1.0 is unchanged.
