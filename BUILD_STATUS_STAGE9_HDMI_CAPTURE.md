# Stage 9 — HDMI / DirectShow capture input (initial implementation)

Changes:
- Removed the optional multicast test feature as requested.
- HDMI Capture is now an enabled channel source type.
- Added FFmpeg DirectShow device discovery for video and audio inputs.
- Added per-channel video-device and audio-device selection.
- Added capture resolution presets (1080p, 720p, SD) and 25/30/50/60 FPS.
- Added audio sync offset (ms) and optional external audio URL fields.
- Added FFmpeg input/encode path for capture sources; capture is encoded to H.264 and audio to AAC when an audio source is selected.
- The app continues to use the default Windows LAN route for UDP output.

Important limitations:
- This is an initial DirectShow implementation, not proof of capture-card compatibility.
- FFmpeg DirectShow device names can be duplicated; this first pass displays the device names returned by FFmpeg. The `Alternative name` identifiers are not yet surfaced in the UI.
- The 4-capture-channel limit is not yet enforced. It will be applied after capture device testing and resource guardrails are added.
- Audio offset currently needs a timing review; the `-itsoffset` placement must be validated against real capture hardware before relying on lip-sync.
- Hardware encoder availability in the FFmpeg build does not guarantee the capture device can run that encoder.
- Build and runtime testing on Windows with the actual HDMI capture card is still required.
