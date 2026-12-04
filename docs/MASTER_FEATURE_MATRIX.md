# AMIR SAT V1.0 – Master Feature Matrix

This is the consolidated specification based on the user's requests across the project. The source package is not a certified or compiled release.

## Channel and playlist
- [x] Dynamic channel list (no hard-coded 33/50/70/100 cap)
- [x] Add/delete channels, enable/disable, auto-start flag
- [x] Local media files and recursive folders
- [x] Natural numeric playlist sorting
- [x] Playlist loop and saved current playlist index / resume timestamp fields
- [x] Next/Previous playlist controls added
- [x] IPTV/network URL input
- [ ] Fully tested gapless transition and 10-second next-item preloading
- [ ] Robust per-file isolation when a corrupt item is inside an FFmpeg concat playlist

## Broadcast and encoding
- [x] UDP MPEG-TS unicast/multicast output
- [x] Multicast TTL and packet-size configuration
- [x] Original/stream-copy mode and optional H.264/AAC transcode
- [x] NVIDIA NVENC / Intel QSV / AMD AMF / software encoder selection in source
- [ ] Real GPU-model enumeration and selection of a specific adapter when multiple GPUs exist
- [ ] Per-channel bitrate/resolution/audio controls fully wired to FFmpeg arguments
- [ ] Live measured per-channel and total UDP bitrate in the dashboard
- [ ] Compatibility preflight proving stream-copy is valid for each source

## HDMI capture
- [x] DirectShow device enumeration, video/audio selection, resolution/FPS, audio offset field
- [x] Maximum four simultaneous HDMI capture channels enforced in process manager
- [ ] Validate all four inputs on the user's capture hardware and USB/PCIe bandwidth
- [ ] Enumerate supported capture modes per device rather than generic presets
- [ ] Hardware-verified audio synchronization and external audio handling

## Recovery and operations
- [x] Auto-start enabled channels
- [x] Periodic save of playback progress and playlist index
- [x] Retry policy and local playlist rotation after retry limit in source
- [x] Runtime log file
- [x] Settings backup and restore (channel configuration only; media files are not copied)
- [x] Minimize-to-tray behavior
- [ ] Verify process-exit race handling and retry state machine under sustained failure
- [ ] Crash-safe atomic persistence and multi-process locking

## Graphics, advertising and metadata
- [x] Serializable per-channel logo/text/clock/poster and advertisement configuration models
- [x] Serializable schedule items
- [ ] Render overlays into the actual FFmpeg output with movable/resizable preview editor
- [ ] Ad playlist, exact start/end scheduling, and "do not preload next item" behavior
- [ ] Automatic poster/title metadata lookup and cache
- [ ] Movie poster and title extraction from filename

## System and UI
- [x] CPU and RAM telemetry source and dashboard CPU/RAM display
- [ ] GPU utilization telemetry (vendor-specific APIs; must not be fabricated)
- [ ] Live FFmpeg bitrate and output health display
- [ ] Complete navigation/settings pages for every feature
- [ ] Prayer-time calculation with selectable calculation method and next-prayer display
- [ ] Schedule shutdown/restart policy (not included because earlier request was exploratory)
- [ ] User-confirmed firewall rule guidance (app must never disable Windows Firewall automatically)

## Delivery and compatibility
- [x] WPF/.NET Framework 4.8 x64 source project
- [ ] Compile Release x64 and bundle a correctly licensed FFmpeg build
- [ ] Test Windows 8.1 / 10 / 11 on real machines
- [ ] Test low-resource PC, long-duration stability, multicast receiver compatibility
- [ ] Produce signed/packaged standalone EXE installer

## Engineering caveats
- Windows 8.1 may not support every modern FFmpeg build or GPU driver. Runtime compatibility must be tested.
- "Unlimited channels" means no artificial app limit; throughput is limited by CPU/GPU, storage, NIC, and source formats.
- FFmpeg stream copy is only valid when codecs, timestamps, and container constraints are compatible with MPEG-TS.
- No automatic firewall disabling is implemented.


## Extended feature request – status register (2026-12-04)

This register distinguishes implemented source paths from ideas/configuration-only items. "Partial" does not mean production-ready.

| Requested feature | Status in current source |
|---|---|
| UDP unicast / multicast | Partial – FFmpeg command generation exists; live network test pending |
| SRT caller / listener | Partial – command generation added in Stage 14; receiver test pending |
| RTMP / RTMPS | Partial – FLV output command added; server interoperability pending |
| HLS | Partial – local M3U8/TS segment output added; HTTP hosting and player test pending |
| DVB receiver compatibility | Partial – optional MPEG-TS service/PID/PCR/mux-rate flags; exact receiver/modulator test pending |
| NVIDIA / Intel / AMD encoding | Partial – encoder choices exist; hardware discovery and per-card selection need verification |
| Hybrid GPU + CPU and capacity calculator | Not implemented |
| Continuous single transport stream between playlist items | Partial – concat playlist is used; seamlessness/continuity counter testing pending |
| Prayer/audio inserts without stream restart | Not implemented |
| Automatic backup channel/source failover | Not implemented |
| Weekly scheduler, series/episodes, blocks/filler, intro/outro trim | Not implemented |
| Clip extraction to filler/ad breaks | Not implemented |
| Now/Next/Later graphics and animated GIF/WebP/APNG | Not implemented |
| Scheduled ticker and animated CG ads | Not implemented |
| Prayer times, adhan, on-screen notices, resume | Not implemented |
| Animated video logo with background removal | Not implemented |
| AI logo studio / enhancement | Not implemented |
| Automatic logo/watermark detection and concealment | Not implemented |
| Content segment exclusion / skip markers | Not implemented |
| Subtitle language detection, audio track selection, loudness normalization | Not implemented |
| IPTV playlist / Xtream Codes import and integrated player | Not implemented |
| Resumable IPTV downloads | Not implemented |
| Live/scheduled PVR and EPG recording | Not implemented |
| HDMI capture | Partial – DirectShow input source exists; device-specific low-latency tests pending |
| Multi-channel Mosaic preview | Not implemented |
| Browser-based central control and per-user permissions | Not implemented |
| Arabic/English UI and day/night themes | Not implemented |

Do not treat this source register as a promise that the whole product is complete. Features that depend on external AI services, prayer-time location/method, Telegram credentials, web hosting, hardware encoders, or actual receivers need their respective configuration and tests.


| Weekly schedule editor / program / episode / filler entries | Partial – Stage 16 editor and active-slot selection added; transition restarts FFmpeg |
| Intro trim in scheduled item | Partial – seek-in is passed to FFmpeg; outro trim not yet applied |
