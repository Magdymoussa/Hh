# Stage 18 – Resource optimization

## Implemented
- Added `SoftwareEncoderThreads` to each channel, default 2 and clamped to 1–8. Applied only to the software `libx264` encoder.
- Added `CaptureQueueSize` to each channel, default 64 and clamped to 16–512. Applied to DirectShow video and audio inputs. This reduces queued frame memory versus the previous fixed 512 setting, with a trade-off: too small a queue can drop frames under load.
- System telemetry refresh is now every 5 seconds instead of every 2 seconds.
- Original/stream-copy remains the default; do not enable transcoding, scaling, logos or image ads unless needed because those paths require decode/filter/encode work.

## Not yet implemented / not verified
- Per-process CPU/GPU/VRAM monitoring and a GPU usage meter.
- Automatic encoder selection based on measured device load or thermal state.
- Actual benchmark results on the user's PC or four simultaneous capture cards.
- Runtime compile and Windows compatibility test.

## Validation note
This stage is source-only. XML/ZIP checks do not prove that FFmpeg arguments work on every FFmpeg build or capture device.
