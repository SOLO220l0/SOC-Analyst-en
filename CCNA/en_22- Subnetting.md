---
🔹 What is subnetting?
 • The word subnetting = network division.
 • Meaning: Instead of you have one large network, you divide it into smaller networks.
 • the goal:
 1. Better exploitation of addresses.
 2. Reducing the brokecast inside the network.
 3. Improving safety and organization.

---

🔹 How do we work subnetting?

The main key is SubNet Mask.

example:
 • IP: 192.168.1.10
 • SubNet Mask: 255.255.255.0

🔸 This mask means that the first 24 -bit network, and the last 8 -bit devices.
 • Network: 192.168.1.0
 • First device: 192.168.1.1
 • Last device: 192.168.1.254
 Broadcast: 192.168.1.255

---

🔹 The mask representation with CIDR

Instead of writing the full mask (255.255.255.0) We write:
/24 ← its first 24 -bit means for the network.

---

🔹 Specific steps (simplified)
 1. Select the number of devices you need in each network.
 2. Use the equation:

Number of possible devices = 2^(the remaining number of bits) - 2

(Minus 2 because one for the network, and one for the Broadcast).

 3. Choose the appropriate subnet Mask.

---

🔹 Performance example

We want a network that accommodates 30 devices.
 • Equation: 2^N - 2 ≥ 30
 • If we take 5 bits → 2^5 - 2 = 30 ✅ suitable.

permission:
 • Network = /27 (because 32 - 5 = 27).
 • The mask = 255.255.255.224
 • All subnet gives you 30 actual devices.

---

🔹 VLSM (Variable Length Subnet Mask)
 • It is advanced subnetting.
 • Instead of all networks of equal size, you can give a small network 14 devices, a second network of 50 devices, a third of 200 devices ... etc.
 • It means dividing the titles flexible as needed.

---
[[23- 📊 Subnet Masks in IPV4]]