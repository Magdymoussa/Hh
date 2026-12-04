# Stage 19 – GPU / VRAM telemetry

- Added optional Windows GPU Engine performance-counter sampling for 3D and VideoEncode engines.
- Added optional GPU Process Memory dedicated-memory sampling.
- Added GPU utilization and dedicated VRAM readouts to the system monitor.
- GPU metrics are reported as unavailable when the Windows build/driver does not expose the counters; no fabricated values are shown.
- Sampling uses the existing 5-second telemetry timer. Counters are opened for a sample and disposed immediately.

## Compatibility and validation

GPU Engine / GPU Process Memory counters are generally available on supported Windows 10/11 systems with suitable WDDM drivers. Windows 8.1 and some older drivers may not expose them; CPU/RAM monitoring remains available. GPU totals are approximate: utilization is the maximum aggregate across detected physical adapters, and dedicated memory is summed across process instances. Validate against Task Manager and vendor tools on target hardware.

This source update has not been compiled or hardware-tested in this environment.
