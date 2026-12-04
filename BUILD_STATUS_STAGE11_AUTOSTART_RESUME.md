# Stage 11 – Auto-start and playback position recovery

## Implemented
- Channels with `Enabled=true` and `AutoStart=true` are started when the main window loads. Both options are exposed as checkboxes in the channel settings panel. A failure in one channel does not prevent the remaining channels from starting.
- FFmpeg progress output is enabled and parsed from stdout. Local-playlist progress is saved to `LastPlaybackPositionMs` in the existing XML settings file at approximately five-second intervals.
- For local playlists, the saved timeline position is passed to FFmpeg as an input seek when the channel restarts.
- Existing settings are saved on close; channel playback position is persisted in the same settings file.

## Important limitations
- Resume is timeline-based for local playlists and depends on FFmpeg concat-demuxer seeking and the media files. It may seek to a nearby keyframe rather than an exact frame. It is not an exact per-file resume marker.
- Network streams and HDMI capture are live sources and intentionally do not resume at a prior timestamp.
- Automatic retry/skip after FFmpeg failure is not yet implemented.
- This is source code only. It has not been compiled or tested on Windows or against the user's capture hardware.
- FFmpeg progress parsing and input seek behavior require a live test with the exact FFmpeg build distributed with the app.
