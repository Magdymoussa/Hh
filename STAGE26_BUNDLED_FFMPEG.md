# Stage 26 – Bundled FFmpeg + FFprobe

## Changes
- Added a pinned Windows x64 FFmpeg 7.0 full-build preparation script.
- The script downloads the archive only on a Windows build machine, checks its SHA-256, extracts both `ffmpeg.exe` and `ffprobe.exe`, and writes license/build notices.
- Updated release packaging to prepare and include both executables in `AMIR_SAT\ffmpeg\` and validate that both can start.
- The application already resolves `ffmpeg\ffmpeg.exe`; scheduled intro/outro trimming already resolves `ffprobe.exe` beside it, so this folder layout serves both paths.

## Windows compatibility decision
Gyan's build changelog states that 7.0 is the last full build series supporting Windows 7 and 8. The currently published builds use a newer runtime toolchain and may require UCRT. Windows 8.1 still requires a real launch test on the target hardware; no compatibility guarantee is claimed until that test passes.

## License
The selected build is GPLv3. The preparation script includes the GPLv3 license text and build notice. Before distributing the app, review the exact build's included-library obligations and provide the corresponding source materials as required by GPLv3. This stage does not claim that a complete source bundle for every third-party library has already been assembled.

## Verification status
- Source paths and packaging script reviewed.
- Actual Windows binaries are not embedded in this source ZIP because this environment has no outbound network access.
- Run `tools\prepare-ffmpeg.ps1` on a Windows x64 machine with internet access, then build `Release|x64` and run `tools\package-release.ps1`.
- Test `ffmpeg.exe -version`, `ffprobe.exe -version`, one local MP4 probe, and a UDP MPEG-TS stream on Windows 8.1 and Windows 10.
