# Build status — Stage 2

Implemented in source:
- Channel model and dynamic channel collection.
- Add and delete channel UI actions.
- Import supported local media files.
- Import folders, optionally including nested folders.
- Natural numeric filename sorting (1, 2, 10 rather than 1, 10, 2).
- XML settings persistence under the current Windows user's Application Data folder.
- Save on close and explicit Save Settings action.

Not implemented or verified:
- No FFmpeg process integration; no UDP stream is emitted yet.
- No HDMI or IPTV runtime source.
- No hardware encoder enumeration or live telemetry.
- No automated build/test run in this environment.
- Windows 8.1 compatibility remains a target requiring a real-device test.
