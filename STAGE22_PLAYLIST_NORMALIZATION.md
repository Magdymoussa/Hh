# Stage 22 – Optional playlist normalization for continuous MPEG-TS

## What changed
- Added a per-channel option: `NormalizePlaylistForContinuousTs`.
- The option is OFF by default, preserving the low-CPU stream-copy path.
- When enabled for local playlists, the video filter normalizes all playlist items to one frame size, frame rate, pixel format, and GOP interval.
- If output resolution is left as `Original`, normalization uses 1280x720 so files with different dimensions do not alternate output dimensions at concat boundaries.
- Audio is normalized to AAC, 48 kHz, stereo, using the channel's configured audio bitrate.
- The UI exposes frame rate and GOP seconds. Values are clamped to safe ranges in command generation.
- Added Arabic/English labels for the new controls.

## Trade-off
This mode re-encodes media and therefore consumes CPU/GPU. Stream copy remains the recommended default when all playlist files have compatible streams. For older PCs, prefer a supported hardware encoder and test the actual channel count and output bitrate.

## Validation performed in this environment
- Parsed the edited WPF XAML and project XML successfully.
- Ran FFmpeg tests on Linux using two generated clips with different dimensions, frame rates, and audio sample rates. The normalized MPEG-TS output reported H.264 1280x720 at 25 fps and AAC 48 kHz stereo.
- Ran an FFmpeg image-overlay timing expression smoke test successfully.

## Not yet verified
- The WPF/C# project was not compiled because a .NET Framework/MSBuild toolchain is not available in this environment.
- No Windows UDP receiver, HDMI capture hardware, or Windows FFmpeg binary was available for end-to-end testing.
- Normalization improves stream compatibility but is not a guarantee of hitless receiver behavior, particularly for scheduled program changes that currently restart the FFmpeg process.
