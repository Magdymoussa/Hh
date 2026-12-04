# Stage 23 – FFmpeg process lifecycle hardening

## Change
- Intentional-stop tracking now keys off the exact `Process` instance rather than the channel ID.
- The stop marker is retained until that process's asynchronous `Exited` callback consumes it.
- This prevents a delayed exit notification from an intentionally replaced FFmpeg process from being treated as a channel failure and triggering retry/skip logic.

## Why it matters
A schedule switch or manual restart intentionally stops one FFmpeg process and starts another for the same channel. `WaitForExit` can return before the asynchronous `Exited` event handler has run. Removing a channel-ID marker immediately in `finally` created a race in which the delayed callback could be misclassified as an unexpected crash.

## Validation
- Source-level review of stop/start and exit callback paths completed.
- Project/XAML XML and ZIP integrity checks are performed for this package.
- A .NET Framework/WPF compiler and Windows runtime are not available here, so this pass is not claimed as a compiled Windows build or an end-to-end UDP test.
