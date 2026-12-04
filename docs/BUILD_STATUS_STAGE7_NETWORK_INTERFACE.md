# Stage 7 — Select outgoing network interface

Implemented in source:
- Lists active network adapters with IPv4 addresses.
- Shows adapter name/description and its IPv4 address.
- Per-channel outgoing interface selection.
- Adds FFmpeg UDP `localaddr=<IPv4>` option to bind outgoing UDP/Multicast traffic to the selected local address.
- Blank selection leaves interface choice to Windows/FFmpeg.
- Refresh button re-enumerates active adapters.

Example generated multicast destination:
`udp://239.10.10.10:5000?pkt_size=1316&ttl=16&localaddr=192.168.1.20`

Important:
- Select the IPv4 address assigned to the LAN adapter connected to the receiver network.
- This selects the local sending interface; it does not configure router multicast routing, switch IGMP snooping, firewall rules, or VLANs.
- FFmpeg's UDP protocol must support `localaddr` in the chosen build.
- Must be validated on the actual multi-NIC PC and LAN. Not compiled or runtime-tested on Windows in this environment.
