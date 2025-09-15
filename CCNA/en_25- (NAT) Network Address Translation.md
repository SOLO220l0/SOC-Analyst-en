⸻
---
---

What is nat?

Nat = Network Address
In Arabic: translation of the network addresses.
Its function: Convert special addresses (PUBLIC IP) so that the devices within the network can communicate with the Internet.

---

Why do we need nat?

Because RFC 1918 (private) addresses are not valid for the Internet.
I mean, if your device is titled 192.168.1.10, it is unable to connect to the Internet directly.
He must come out through a router in which NAT, and the router has a valid online.

---

🔹 How does nat work (practical example)
 1. your device (Private IP: 192.168.1.10) requests access to Google.
 2. The router receives the request, and the address of the sender changes to the Public IP (for example: 84.23.56.100).
 3.
 4. When the response comes from Google, it is due to the router, and the router uses the NAT table to know that this response is for the 192.168.1.10 device.

---

Nat types
 1. Static nat
 • Each Private IP is met by Public IP fixed.
 • Rare in home networks, the most used in servers.
 2. Dynamic nat
 • Private IPS group turns into the PUBLIC IPS group.
 • The router chooses any public IP available.
 3. PAT (Port AdDress Translation) (often when we say nat we mean this).
 • Many Private devices subscribe to the same PUBLIC IP.
 • The router differentiates between them using Port Numbers.
 • This is what we use in homes and companies.

---

🔹 Additional benefit for nat
 • It reduces the consumption of IPV4 (because they are limited).
 • A safety layer adds: the internal devices are directly visible on the Internet.

---


! [[Pasted Image 20250913014831.png]]

[[Important note for N.id & B.ID]]

[[26- (Terms and patterns of wireless networks)]]]]