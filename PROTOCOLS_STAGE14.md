# Stage 14 – Output protocol foundation

Implemented in the FFmpeg command builder and channel settings:
- UDP Multicast and UDP Unicast MPEG-TS output.
- SRT Caller and SRT Listener MPEG-TS output with configurable latency.
- RTMP/RTMPS output using FLV muxing.
- HLS output to a local directory with rolling TS segments and an M3U8 playlist.
- Optional DVB-oriented MPEG-TS parameters (service ID, PID starts, PCR period, mux rate).

Important limits:
- This is protocol command generation, not end-to-end interoperability certification.
- HLS currently writes to a local folder; HTTP hosting/web server delivery is not included.
- SRT mode and firewall/NAT behavior must be tested between sender and receiver.
- DVB options vary by receiver/headend; exact compliance requires testing with the target modulator/receiver.
- The application still needs validation of FFmpeg build capabilities (SRT, RTMP, HLS muxers).
- RTMP/SRT outputs generally require compatible encoded streams; stream-copy may fail if the input codec/container is not accepted.
- No claim is made that every protocol is verified on a live network yet.

DVB compatibility flags are now limited to UDP/SRT MPEG-TS outputs; they are not appended to RTMP or HLS commands.
