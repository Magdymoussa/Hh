# Stage 15 – Automatic backup source failover

Implemented:
- Per-channel enable switch for a backup network source.
- Per-channel backup source URL field.
- After the primary network source exhausts its configured retry attempts, the channel switches to the backup URL and starts FFmpeg again.
- The active-source state is saved with the channel configuration.

Current limits:
- This is source failover within the same channel, not failover to a separate backup channel object.
- It is retry-then-switch behavior, not zero-time/instantaneous hitless failover.
- It does not automatically fail back to the primary URL; operator should switch back after fixing the primary source.
- Only NetworkUrl channels use this setting.
- Must be tested with the target FFmpeg build and actual source endpoints.

Explicitly excluded at the user's request:
- Telegram notifications.
- As-Run/report exports (PDF/Excel/XML).
- Signed in-place automatic updater.
