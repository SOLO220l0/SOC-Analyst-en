⸻

📌 Definition • Ethernet Frame is the "envelope" or "container" that the ethernet network uses to transfer data. • It is the final form of information that walks inside the network via the second layer (Data Link Layer). • Within it meets the address of the sender and the future (Mac Address) + data + some information to verify.

⸻

📦 Ethernet Frame components

It consists of main parts:

1. Premble (7 bytes) • A series of 0 and 1 (010101 ...) helps the future device it synchronizes timing before actual data arrives.
2. Start Frame Delimiter (1 byte) • Determines the beginning of the frame (Frame).
3. Destination Mac Address (6 Bytes) • The device address that will receive data.
4.
5.
6. Data (46-1500 bytes) • Payload = information or IP Packet that a prophet we send.
7.

⸻

🔎 Performance example

If your device sends a small file, turns to IP Packet, then this Packet degenerates inside Ethernet Frame in this way:

[DST Mac] [SRC Mac] [Type] [Data (IP Packet)] [FCS]

⸻

📌 Conclusion • ETIRNET Frame = circumstance • Mac Address = address written on the envelope • ip packet = message within the circumstance

⸻
! [[Pasted Image 20250908015702.png]]



[[19- Internet Protocol Version 4 (IPV4)]]