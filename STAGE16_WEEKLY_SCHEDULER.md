# Stage 16 – Weekly scheduler foundation

Implemented in source:
- Per-channel weekly schedule editor.
- Weekly day mask (Sunday=1, Monday=2, Tuesday=4, Wednesday=8, Thursday=16, Friday=32, Saturday=64; all days=127).
- Start/end time-of-day with overnight schedule support.
- Program, series episode, and filler/ad entry types.
- Media file selection for each schedule row.
- Intro trim (seek-in) seconds passed to FFmpeg for the active scheduled item.
- Scheduler checks active entries once per second and changes the active media when the schedule slot changes.
- The normal channel playlist is used when no schedule item is active.

Important limitations:
- Schedule transition currently restarts FFmpeg; it is not yet seamless/hitless and may cause a short receiver reacquisition.
- Outro trim is stored but not yet applied; duration-aware clip extraction and filler block packing are not implemented.
- Overlapping entries resolve to the entry with the latest start time; operators should avoid overlaps.
- This stage does not yet implement automatic episode sequencing by series folder, actual ad insertion into one continuous transport process, or dynamic duration calculation from media metadata.
- Needs build and real-time clock transition tests.
