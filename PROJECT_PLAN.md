# Project plan

## Confirmed product scope
- Dynamic channel count (resource-limited, not fixed).
- Inputs: local files/folders, IPTV/network URLs, and up to four HDMI capture inputs.
- UDP MPEG-TS output, including multicast.
- Stream copy when source codecs are compatible; optional software or hardware transcoding.
- Detect available NVIDIA, Intel and AMD hardware encoders; allow per-channel selection.
- Per-channel playlist, natural numeric folder ordering, loop, next/previous, resume saved file and timestamp after restart.
- Auto-start, retry policy, logs, channel and total bitrate, CPU/RAM/GPU telemetry.
- Logo, text, poster, clock and ad overlays; scheduling; backup/restore.
- English interface. Free use; no activation.

## Implementation stages
1. Dashboard shell and navigation.
2. Channel model, local file/folder playlist, natural sorting, settings persistence.
3. FFmpeg process supervisor and UDP MPEG-TS output.
4. Network/IPTV sources and failover/retry.
5. Hardware encoder discovery and optional transcoding.
6. HDMI capture (up to four devices), audio source selection and sync offset.
7. Graphics, ads, schedule, backup/restore, telemetry and logs.
8. Packaging, legal notices, and compatibility tests on Windows 8.1 / 10 / 11.

## Important engineering rules
- Never silently transcode if stream-copy is possible and compatible.
- Preflight-check codecs and explain when transcoding is required.
- Never disable Windows Firewall automatically; document the required UDP rules instead.
- "Unlimited channels" means no artificial UI limit; practical capacity depends on hardware and network.
- Do not claim Windows 8.1 support until tested on real Windows 8.1 hardware.
