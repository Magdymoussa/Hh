# Stage 3 — FFmpeg process integration (source implementation)

Implemented:
- FFmpeg command construction for local playlist sources.
- UDP MPEG-TS output target.
- Stream-copy mode (`-c copy`) when selected as Original.
- Optional initial H.264/AAC software transcode mode.
- One-file loop and multi-file concat playlist loop.
- Per-channel FFmpeg process start/stop and stderr log forwarding.
- Start Selected / Stop Selected UI actions.

Known limitations:
- FFmpeg executable is not bundled. Place a compatible `ffmpeg.exe` in the `ffmpeg` subfolder beside the application executable.
- No codec preflight yet: stream copy may fail for unsupported MPEG-TS codecs or inconsistent playlist files.
- No automatic retry/skip, no live bitrate parsing, no hardware encoder detection, and no IPTV/HDMI input yet.
- Multi-file concat playback requires compatible streams; mismatched files may fail or have discontinuities.
- UI state updates and process lifecycle require further testing.
- This stage has not been compiled or run on Windows in this environment.
