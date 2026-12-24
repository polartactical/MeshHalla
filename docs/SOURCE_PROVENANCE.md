# MeshHalla source provenance

MeshHalla 0.5.0 (versionCode 47) starts a new repository history from the owner-validated revision of the Android companion project.

- Previous Android development repository: https://github.com/polartactical/MESHTop-Android
- Accepted release candidate: PR #51, version 0.5.0-RC2 (versionCode 46)
- Exact merged source commit: `d4a9ea316bc6a3a8dd3bd1b0ac2d8f2a7b831ce5`
- Original upstream project: https://github.com/HamRadioDude/MESHTop (HamRadioDude / DudeTested)
- Imported upstream source snapshot: owner-provided MESHTop-main.zip; upstream commit unknown. See [upstream notices](../UPSTREAM_NOTICES.md), [MIT license](../LICENSE), and [original credits](../CREDITS-UPSTREAM.md).

The migration transfers the source, Gradle configuration, wrapper (including its existing binary JAR), resources, tests, mapping utility 0.1.0 and documentation. It excludes the previously tracked build/ and app/build/ output trees and local.properties. No APKs, signing keys, private credentials or machine-specific settings are part of the new repository. The original repository and Git history are not rewritten.

Deliberate changes: release version and code, About project repository URL, Gradle root project display name, migration/release documentation and ignore rules for local IDE daemon-JVM overrides. The Gradle and native test shell launchers are marked executable for Unix-like systems. All other selected source files are preserved by blob identity, including original attribution and the binary wrapper. The application ID, namespace, data schemas and protocol code stay the same for compatible signed upgrades.

The owner confirmed the corrected PR #51 debug and signed release workflow worked with JDK 17, Gradle 8.11.1 and AGP 8.9.2. The new repository is source-only pending owner-local clean checkout, APK signing/upgrade and full runtime dependency/license notice checks. See the [release checklist](RELEASE_CHECKLIST.md). No GitHub build is triggered by this migration.
