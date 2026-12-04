# Stage 6 — UDP Multicast output

Implemented in source:
- Per-channel output mode: Multicast or Unicast.
- Multicast address validation: IPv4 224.0.0.0/4 only.
- UDP port validation (1–65535).
- Configurable multicast TTL (clamped to 1–255).
- FFmpeg output URL includes `pkt_size=1316` and multicast `ttl=<value>`.
- Output settings are stored with the channel configuration.

Example:
- Address: `239.10.10.10:5000`
- Mode: `Multicast`
- TTL: `16`
- Generated target: `udp://239.10.10.10:5000?pkt_size=1316&ttl=16`

Network notes:
- Receivers must join the same multicast group and use the matching UDP port.
- Multicast routing/switch IGMP configuration and host firewall rules may be required.
- TTL controls how many router hops the multicast packets may cross; it does not increase bandwidth or create internet reachability.
- This implementation does not yet expose interface binding (`localaddr`), source-specific multicast, or IGMP diagnostics.
- Must be tested on the user's LAN and the actual FFmpeg build; no Windows build/run test has been performed here.
