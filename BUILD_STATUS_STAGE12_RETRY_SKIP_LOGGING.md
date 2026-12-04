# ZYAD GROUP – AMIR SAT V1.0
## Stage 12 – Retry, Skip and Runtime Logs

### Implemented in source
- FFmpeg process exit is surfaced to the UI layer.
- Unexpected channel exits trigger up to the channel's configured `RetryLimit` (bounded 0–10); default model value is 3.
- Retries are spaced by 2 seconds.
- After the retry limit, a local playlist with more than one enabled existing item advances to the next item and restarts from the beginning of that rotated playlist.
- The playlist index is persisted with channel settings.
- HDMI and network sources are retried but are not rotated through local playlist items.
- Runtime events and failures are appended to `%AppData%\\ZYAD GROUP\\AMIR SAT\\logs\\runtime.log`.
- Intentional Stop actions are excluded from the unexpected-exit retry path.

### Important limitations / review notes
- Source implementation only; not compiled or runtime-tested on Windows.
- The playlist uses FFmpeg concat looping. Skipping rotates the concat list; it does not prove that every decoder/container failure will be isolated to one file. A malformed item may still prevent the concat input from opening.
- Retry is currently event-driven in the WPF window. Closing the application stops channels and does not retry.
- Network/HDMI inputs retry the same source. No automatic URL failover is implemented.
- Per-channel retry count resets after successful process start; repeated failures after each short start will continue retrying and then cycle through local playlist entries.
- `RetryLimit` is read from the channel setting, but a dedicated UI editor for it is not added in this stage.
- No build or physical capture/UDP playback validation was possible in this environment.
