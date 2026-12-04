# Stage 21 – Playlist continuity, recurring ad overlay, and tray close behavior

## Implemented in source
- Multi-file local playlists continue to run through one FFmpeg process and one MPEG-TS muxer using the concat demuxer. Added `-auto_convert 1` for FFmpeg's supported H.264 MP4 bitstream conversion and generated/discard-corrupt timestamp flags. This improves common cases but cannot make incompatible codecs/resolutions/sample rates seamless in stream-copy mode.
- Added an optional per-channel **Normalize playlist for continuous TS** mode. When enabled, local playlist media is re-encoded to a common H.264 frame-rate/GOP and AAC 48 kHz stereo profile to improve compatibility across concat boundaries. It is OFF by default because it increases CPU/GPU use; use hardware encoding when supported.
- Advertisement image overlays now support a repeat interval (minutes) and display duration (seconds), plus optional absolute StartAt/EndAt window gating. The overlay is enabled by a time expression instead of being permanently visible. The ad is still a static image input; animated media and independent ad-video playout are not implemented here.
- Added UI fields for ad repeat interval and display duration.
- Closing the main window now hides it to the tray and leaves channels running. The tray menu has Open and Exit; Exit performs actual shutdown and stops FFmpeg processes.

## Important limitations
- Scheduled program changes still restart FFmpeg; this is not a hitless schedule switcher. A truly continuous switcher needs a persistent media source/queue and timestamp/codec normalization strategy, with real receiver testing.
- Outro trim is still not applied. Applying it correctly needs media duration probing and schedule-aware clip boundaries; blindly adding `-t` would terminate the channel process and trigger retry races.
- FFmpeg Windows binaries are not bundled. The package must include a Windows-compatible FFmpeg build and its matching license/notices after the exact build and redistribution terms are reviewed.
- No Windows compiler/runtime or HDMI capture hardware is available in this environment, so this source pass is not a compiled or hardware-verified release.
