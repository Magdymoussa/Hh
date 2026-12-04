# ZYAD GROUP – AMIR SAT V1.0
## Stage 10 – HDMI Capture hardening

### Changes in this stage
- DirectShow enumeration drains stderr and stdout asynchronously and has a 12-second timeout.
- Capture devices retain their friendly name and DirectShow Alternative name.
- Device selectors display both values and save/use the stable Alternative name when FFmpeg provides one. This helps distinguish identical friendly names.
- HDMI video/audio inputs use thread queues.
- Audio sync offset is placed before the selected audio input using FFmpeg `-itsoffset`; this applies to either DirectShow audio or external audio URL.
- Enforces a maximum of four simultaneously running HDMI capture channels. Other channel types remain dynamically addable.
- HDMI device detection summary uses actual line breaks.

### Important limitations
- This is source-level implementation only. It has not been compiled or tested against the user's Windows PC, capture card, drivers, or FFmpeg build.
- DirectShow device names and supported modes vary by capture-card driver. The Alternative name is used when FFmpeg reports it; otherwise the friendly name is used.
- The four-channel limit is enforced by the app process manager, not by the capture hardware. Actual simultaneous capture capability depends on the card, USB bandwidth, drivers, and PC resources.
- `-itsoffset` changes input timestamps; the correct sign and amount must be verified against the actual capture device and audio source during a live sync test.
- The project still expects FFmpeg at `ffmpeg\\ffmpeg.exe` beside the application. FFmpeg is not bundled in this ZIP.
- This stage does not implement gapless source switching, automatic retries, resume timestamp persistence, overlays, bitrate telemetry, or the remaining roadmap items.

### Recommended hardware test
1. Connect one HDMI capture source and select its video/audio devices.
2. Start one HDMI channel at 720p25 first, then test 1080p25.
3. Check picture stability, audio presence, UDP receiver playback, and audio sync.
4. Repeat with two, three, and four capture devices only if the PC/capture hardware supports them.
5. Test positive and negative audio offsets in small increments (for example +/-100 ms).
