# Stage 20 – Lower-overhead GPU telemetry

## Changes
- Reuses GPU Engine and GPU Process Memory performance-counter objects instead of creating and disposing a counter for every instance on every UI poll.
- Refreshes discovered GPU counter instances every 30 seconds; counter objects are disposed on refresh and when the telemetry service is disposed.
- Keeps the existing 5-second UI refresh cadence and CPU/RAM readings.
- Labels GPU utilization and dedicated VRAM as system-wide metrics, not AMIR SAT-only usage. Windows GPU counters are not exposed on every supported Windows version or driver.
- Aggregates exposed 3D and VideoEncode engines by adapter and reports the highest adapter utilization.

## Limitations / validation
- Source-level optimization only; no Windows build or runtime benchmark was available here.
- GPU counters may be absent on Windows 8.1 or with older drivers; the UI reports unavailable rather than inventing a value.
- Dedicated memory counters are system-wide and may include other applications.
- This change reduces monitoring overhead only; it does not claim to reduce FFmpeg encoding load.
