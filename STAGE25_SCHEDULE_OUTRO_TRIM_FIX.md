# Stage 25 – Scheduled media intro/outro trim

## Changes
- Scheduled media now reads its duration with the matching `ffprobe.exe` executable when either intro or outro trim is configured.
- Intro trim is applied as an input seek (`-ss`).
- Outro trim is applied as an input end position (`-to`), before `-i`, so the scheduled source is looped within the requested trimmed segment.
- Invalid trim combinations (intro + outro greater than or equal to media duration) are rejected with a clear error.
- Channels without intro/outro trims do not require ffprobe for this path.

## Runtime requirement
- `ffprobe.exe` must be placed beside `ffmpeg.exe` in the application's FFmpeg folder when scheduled intro/outro trimming is used.
- The app's Windows build and real playback behavior still require validation on Windows with the actual bundled FFmpeg binaries.

## Validation status
- Source-level checks and archive integrity checks only.
- No C# / WPF compilation or Windows playback test was available in this environment.
