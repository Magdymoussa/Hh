# Stage 5 — FFmpeg encoder discovery and per-channel selection

Implemented in source:
- Scans the selected FFmpeg executable with `-encoders` and `-hwaccels`.
- Detects whether the FFmpeg build exposes `h264_nvenc`, `h264_qsv`, `h264_amf`, and `libx264`.
- Adds per-channel encoder selection: Auto, NVIDIA NVENC, Intel Quick Sync, AMD AMF, Software H.264.
- Auto chooses the first encoder present in this order: NVENC, QSV, AMF, software.
- Start Selected validates that the selected encoder exists in the FFmpeg build.
- Original mode remains stream-copy and does not force video encoding.

Important limits:
- FFmpeg listing an encoder does not prove that the installed GPU driver/device can initialize it. A real encode test is still required.
- Hardware encoder availability depends on FFmpeg build flags, GPU generation, driver, and OS.
- `-hwaccels` lists compiled acceleration interfaces, not a definitive inventory of installed GPUs.
- This stage does not yet enumerate adapter names/models or select a specific GPU when multiple adapters exist.
- No Windows compile/runtime test has been performed in this environment.
