# Stage 4 — IPTV / Network URL input

Implemented in source:
- Select Local Playlist or IPTV / Network URL per channel.
- Network URL input passed to FFmpeg for supported protocols.
- RTSP input adds TCP transport preference.
- HTTP/HTTPS input adds reconnect options.
- Output remains UDP MPEG-TS.
- Original stream-copy and optional H.264/AAC software transcode modes remain available.

Examples of URL families to test with the selected FFmpeg build:
- HLS: `https://server/path/live.m3u8`
- RTSP: `rtsp://host:port/path`
- RTMP: `rtmp://host/app/stream`
- SRT: `srt://host:port?mode=caller`
- UDP input: `udp://@239.0.0.2:1234`

Limitations:
- The app does not parse M3U channel-list files yet; this stage accepts a direct stream URL.
- Protocol availability depends on the FFmpeg build's enabled libraries.
- Authentication, custom headers, cookies, adaptive bitrate selection, failover, and reconnect supervision are not yet implemented.
- HDMI capture remains planned and is not active.
- Stream-copy compatibility depends on source codecs and MPEG-TS muxer support.
- This stage has not been compiled or tested on Windows hardware.
