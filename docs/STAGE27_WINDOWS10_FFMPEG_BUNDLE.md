# Stage 27 — Windows 10 x64 FFmpeg bundle

- Target changed to the user's confirmed Windows 10 x64 environment.
- Pinned Gyan FFmpeg 9.1 Essentials static build.
- Archive SHA-256 pinned to `b9bbbb3acece000cbeec994f856649354e52c773807841e78908374b24d658fd`.
- `prepare-ffmpeg.ps1` downloads, verifies, extracts `ffmpeg.exe` and `ffprobe.exe`, and retains license/build notices.
- `package-release.ps1` checks both executables and places them under the portable app's `ffmpeg\` directory.
- App runtime path already resolves `ffmpeg\ffmpeg.exe`; scheduled trim resolves `ffprobe.exe` beside it.

## Verification status

The official distributor page identifies the builds as 64-bit static GPLv3 and states that current builds require Windows 10 or later. The Essentials package includes commonly used libraries, and the distributor lists hardware-support libraries in all variants.

The binary download could not be fetched in this environment because outbound DNS/network access is unavailable. Therefore this source archive does **not** contain the executable binaries, and no Windows build or runtime test is claimed. Run the included PowerShell scripts on Windows 10 x64 with internet access to create the bundled portable release.
