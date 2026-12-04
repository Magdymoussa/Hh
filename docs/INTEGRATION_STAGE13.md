# Stage 13 – Connect channel settings to FFmpeg output

## Connected in this source update
- Per-channel logo image input with enable checkbox, position presets, width, height, opacity.
- Per-channel advertisement image overlay with enable checkbox, X/Y, width/height, opacity.
- Overlay image inputs are added to FFmpeg and composed with `filter_complex`.
- Adding image overlays forces video encoding because stream-copy cannot modify pixels.
- Output resolution selection (Original or listed sizes) is applied as an FFmpeg scale filter.
- Video bitrate setting is passed to FFmpeg when video encoding is active.
- Audio bitrate setting is passed to AAC encoding for HDMI and transcoded sources.
- UI file pickers select logo and advertisement image files.

## Not yet connected / constraints
- Logo position `Custom` uses configured X/Y fields; the presets use FFmpeg expressions.
- Text overlays (channel name, filename, clock, custom text) are not yet rendered.
- Advertisement start/end scheduling is not implemented; enabled image ad is visible continuously while channel is running.
- `DisablePreload` is stored but no preload engine exists yet.
- If `VideoMode=Original` and no overlay/scale is active, the command uses stream copy and bitrate controls cannot change the source bitrate.
- If an overlay is enabled, FFmpeg must encode the video; the selected encoder and bitrate apply. This can increase CPU/GPU load.
- The overlay path is local and must remain available to the PC.
- Source has not been compiled or tested against a real FFmpeg binary or receiver.
