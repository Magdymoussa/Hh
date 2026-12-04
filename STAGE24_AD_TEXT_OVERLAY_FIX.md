# Stage 24 – Advertisement text overlay

## Changes
- Added an optional advertisement text field to the channel graphics panel.
- FFmpeg command generation now renders the configured advertisement text using `drawtext`.
- Text uses the same repeat interval and optional start/end window as the advertisement image.
- Text-only advertisements are supported; an image is no longer required.
- Text is escaped before insertion into the FFmpeg filter graph.
- The feature enables video encoding because FFmpeg video filters cannot be applied in stream-copy mode. This can increase CPU/GPU use; keep the text empty when original stream-copy operation is more important.

## Validation
- MainWindow and Scheduler XAML parse successfully.
- Source sanity checks passed for the added text filter and escaping helper.
- A Windows WPF build and live FFmpeg test have not been run in this environment.

## Remaining known issue
- `ScheduleItem.OutroTrimSeconds` is stored and shown in the scheduler, but is not yet applied to media playback. Do not treat outro trimming as implemented in this stage.
