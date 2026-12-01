# MidasFaderControl 1.5-beta.1

This beta improves PRO2 control and prepares diagnostics for testing other PRO Series consoles.

- Added console identification from /info and diagnostic report export.
- Fixed SOF channel-detail fader targeting, channel-name updates and tab restoration.
- Added MY channel search, per-bus bank memory and numbered SOF pages.
- Hardened UDP source filtering, malformed OSC handling, numeric validation and cancelled connections.
- Diagnostics remain accessible when the connection is lost.

The active control layout remains PRO2. PRO1, PRO6 and PRO X require further adaptation and hardware verification. Identification alone does not establish full control support. Scene recall, TAP writes and bus-mode switching remain unconfirmed.

Validation completed with 61 unit tests, APK signature verification and emulator/simulator checks. Earlier live-console checks used PRO2 G3.4.6 Build 9. The 1.5-beta.1 changes still require new hardware testing.

The APK has debugging disabled and is signed with the local test key. A permanent production signing key has not yet been configured.

See TESTING.txt and COMPATIBILITY.md for the test procedure and model limitations.
