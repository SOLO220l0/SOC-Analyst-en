---
🔹 What is IPV4?

IPV4 = Internet Protocol Version 4
Arabic: Internet protocol fourth version.
It is the most famous online address on the Internet, and its function is to give each device connected to the IP AdDress so that it can send and receive data.

---

🔹 IPV4 address
 • The title consists of 32 bits (meaning 4 byte).
 • It is often written in the decimal form separated by points:

192.168.1.1


 • Each part between the points is Octt (8 bits), and its value is between 0 and 255.

---

🔹 IPV4 address function

The title is divided into two parts:
 1. Network ID (network definition).
 2. Host ID (the definition of the inside the network).

example:
If you have the address 192.168.1.10 with a network mask 255.255.255.0
 • Part 1 (192.168.1) → is the network.
 • The last part (10) → is the device inside the network.

---

Classes

In IPV4, addresses are divided into several categories:
 Class A: from 1.0.0.0 to 126.255.255.255 (for large networks).
 Class B: from 128.0.0.0 to 191.255.255.255 (for medium networks).
 Class C: from 192.0.0.0 to 223.255.255.255 (for small networks).
 Class D: from 224.0.0.0 to 239.255.255.255 (for Multicast).
 Class E: from 240.0.0.0 to 255.255.255.255 (future / experimental).

---

🔹 The basic types of IPv4 addresses
 1. PUBLIC IP → General address to connect to the Internet.
 2. Private IP → A special address for use within local networks (such as homes and offices).
 • Class A Private: 10.0.0.0 - 10.255.255.255
 Class B Private: 172.16.0.0.0 - 172.31.255.255
 Class C Private: 192.168.0.0.0 - 192.168.255.255
 3.

---

Subnet Mask

The network mask determines which part of the IP is a network and any part is devices.
example:
 • IP: 192.168.1.10
 • SubNet Mask: 255.255.255.0
👉 First 3 Octts (192.168.1) → Network
👉 Another octt (. 10) → device

⸻

🔹 The number of possible addresses

Since IPV4 is 32 bits, the number of possible addresses = 2^32 = about 4.3 billion titles.
But due to the significant increase in the number of devices, the problem of "IPV4 headlines" has begun, and for this IPV6 appeared.

⸻

[[22- Subnetting]]