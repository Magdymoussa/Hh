# ZYAD GROUP – AMIR SAT V1.0

Cumulative source package through Stage 25. This archive combines the project files and change history from the earlier stages; it is a source package, not a ready-to-run Windows executable.

## Current build status
- Desktop target: WPF / .NET Framework 4.8, x64.
- The source includes channel management, FFmpeg command generation, playlist handling, UDP/SRT/RTMP/HLS profiles, scheduler, overlays, backup/failover, telemetry, bilingual UI resources, and process lifecycle handling as documented below.
- The project has **not** been compiled or run on Windows in this delivery environment. Treat all runtime and hardware-dependent behavior as requiring validation.
- `tools/ffmpeg/` intentionally contains instructions only; Windows `ffmpeg.exe`, `ffprobe.exe`, and their license notices are not bundled.

## Build
On a Windows machine with Visual Studio and the .NET Framework 4.8 Developer Pack installed, open `ZYAD_GROUP_AMIR_SAT_V1.sln` and build `Release | x64`. Then place a legally distributable Windows x64 FFmpeg build and its license notices in `tools/ffmpeg/` (including `ffprobe.exe` if scheduled intro/outro trimming is used). Run `tools/package-release.ps1` to create a portable folder package. The script intentionally stops if the EXE or required FFmpeg/license files are missing.

## Design
Approved visual direction: black / purple / silver, neon purple highlights, English UI, ZYAD GROUP + AMIR SAT branding.


## Stage 4
IPTV/network URL input is now wired into the FFmpeg command path. See `docs/BUILD_STATUS_STAGE4.md`.


## Latest source update
Stage 10 hardens HDMI DirectShow discovery, audio input offset placement, and enforces up to four concurrent HDMI capture channels. See `docs/BUILD_STATUS_STAGE10_HDMI_CAPTURE_HARDENING.md`. Not yet compiled or hardware-tested.


## Stage 11 update
Added automatic startup for enabled channels marked AutoStart and periodic persistence of local-playlist FFmpeg timeline progress for restart recovery. Both channel enable and auto-start are selectable in the UI. See `docs/BUILD_STATUS_STAGE11_AUTOSTART_RESUME.md`. Exact seeking and hardware behavior remain unverified until Windows testing.


## Stage 12
Added unexpected FFmpeg exit handling, configurable retry count (model default 3), local playlist rotation after retries, persisted playlist index, and runtime log file. See `docs/BUILD_STATUS_STAGE12_RETRY_SKIP_LOGGING.md`. Source not yet built or hardware-tested.


## Consolidated master feature pass
Added serializable overlay/ad/schedule settings, CPU/RAM telemetry display, playlist Previous/Next controls, settings backup/restore, and minimize-to-tray behavior. See `docs/MASTER_FEATURE_MATRIX.md` for the full request-by-request status; items marked pending are not represented as completed features.


## Stage 13 – FFmpeg output integration
Logo and advertisement image overlays, output resolution, and video/audio bitrate settings are now wired into the FFmpeg command builder and channel UI. See `docs/INTEGRATION_STAGE13.md` for exact limits. Not yet compiled or hardware-tested.


## Stage 14 – Output protocols
Added FFmpeg output profiles for UDP unicast/multicast, SRT caller/listener, RTMP/RTMPS, and local HLS output, plus optional DVB-oriented MPEG-TS mux settings. See `docs/PROTOCOLS_STAGE14.md`; live interoperability remains untested.


## Stage 15 – Backup source failover
Network URL channels can be configured with a backup source URL. After the primary exhausts its retry attempts, the channel switches to the backup source. See `docs/STAGE15_BACKUP_SOURCE_FAILOVER.md`. Telegram, reporting/export, and signed updater work are excluded per user request.
## Stage 16 – Weekly scheduler
Added a per-channel weekly schedule editor for programs, episodes, and filler/ads with day masks, start/end times, media selection, and intro seek. Active schedule changes are applied by restarting the channel FFmpeg process. Seamless switching is not guaranteed; see `docs/STAGE16_WEEKLY_SCHEDULER.md`.


## Stage 17 – Arabic / English interface
See `docs/STAGE17_BILINGUAL_UI.md` for the language selector, persisted preference, RTL/LTR behavior, and validation notes.


## Stage 18 – Resource optimization pass

- Added per-channel software H.264 thread limit (default 2, configurable 1–8).
- Reduced HDMI DirectShow input queues from 512 to a configurable default of 64 (range 16–512) to reduce queued-frame memory. Very low values may cause dropped frames on slow systems.
- Reduced system CPU/RAM telemetry polling from every 2 seconds to every 5 seconds.
- Original/stream-copy remains the default path; encoding and overlays still require processing.
- These are resource controls, not a measured performance guarantee. Validate CPU, RAM, GPU/VRAM and dropped frames on the target PC and actual capture cards.

## Stage 20 – GPU telemetry overhead
The GPU telemetry service caches Windows GPU performance-counter objects and refreshes discovered instances every 30 seconds instead of recreating counters on each UI poll. GPU utilization and dedicated VRAM are labelled as system-wide metrics. See `docs/STAGE20_TELEMETRY_OVERHEAD_REDUCTION.md` for limitations. This source update has not been compiled or benchmarked on Windows.


## Stage 21 – Playlist continuity and recurring advertisements
Multi-file playlists use one FFmpeg process/muxer with concat demuxer auto-conversion enabled for supported H.264 MP4 inputs. Image ads have configurable repeat interval and on-screen duration. Closing the main window hides to tray; the tray Exit command stops the application. See `docs/STAGE21_CONTINUITY_ADS_TRAY.md` for limitations.

## Stage 21 release packaging gate
`tools/package-release.ps1` creates a portable distribution only after a Release|x64 build exists and a Windows FFmpeg distribution plus its license notices are present under `tools/ffmpeg/`. It intentionally fails closed if the executable or notices are missing. This environment does not contain a Windows FFmpeg binary or Windows .NET Framework build tools, so no EXE package is claimed.


## Playlist compatibility mode

For multi-file UDP/MPEG-TS playlists, stream-copy remains the low-resource default. If files have different codecs, frame rates, dimensions, or audio layouts and the receiver loses lock at file boundaries, enable **Normalize playlist for continuous TS** for that channel. This re-encodes to a common H.264/AAC profile and costs more CPU/GPU. It does not guarantee hitless switching for scheduled program changes; that still requires a persistent queue/switcher and receiver-side validation.

See `docs/STAGE22_PLAYLIST_NORMALIZATION.md` for the optional continuous MPEG-TS playlist normalization mode and its CPU/GPU trade-off.


## Stage 23 – Process lifecycle hardening

Intentional FFmpeg stops are now tracked by process instance, avoiding delayed Exited callbacks being mistaken for unexpected channel failures during restarts. See `docs/STAGE23_PROCESS_LIFECYCLE_HARDENING.md`.

## Stage 25 – Scheduled intro/outro trim
Scheduled media intro/outro trimming is supported by the command builder. When either trim is set, include `ffprobe.exe` beside `ffmpeg.exe` so the media duration can be checked. See `docs/STAGE25_SCHEDULE_OUTRO_TRIM_FIX.md`.


## FFmpeg bundle (Windows 10 x64)

The portable release is configured to include FFmpeg 9.1 Essentials and FFprobe under `ffmpeg\`. On a Windows 10 x64 build machine, run `tools\prepare-ffmpeg.ps1`, build the WPF project as `Release|x64`, then run `tools\package-release.ps1`. The preparation script verifies the pinned SHA-256 before extraction. The source ZIP does not itself contain the third-party executable binaries. See `docs\STAGE27_WINDOWS10_FFMPEG_BUNDLE.md` and the included GPL notices generated by the script.
