SUBNET Mask is simply a tool used in IP addresses to select:
 1. Any part of the title represents the network (Network).
 2. Any part representing the devices (hosts) within that network (HOSTS).

⸻

✅ How does the network mask work?
 • The IP address consists of 32 bits (IPV4).
 The network mask also consists of 32 bits.
 • The bits that are all 1 in the mask indicate that the corresponding part in the IP address is a network.
 • Bets that are 0 indicate that the corresponding part is inside the network.

⸻

Example:
 • IP: 192.168.1.10
 • SubNet Mask: 255.255.255.0

By conversion to the petals:
 • IP: 1100000000101000.0000001.0000101010
 • Mask: 11111111.11111111.111111.0000000000

👉 The result:
 • The first 24 -bit (255.255.255) = Network (192.168.1).
 • The last 8 -bit (0) = devices inside the network (from 1 to 254).

⸻

📋 Some common masks:
 • 255.0.0.0 → /8 (very large networks).
 • 255.255.0.0 → /16 (medium networks).
 • 255.255.255.0 → /24 (most used in LAN local networks).

⸻

[[21- IPV4]]