---

## 1️⃣ What is coliision in detail

-The Traditional Eternet Networks (Such AS 10BASE-T and 100BASE-TX), The Conveyor Medium Is shared medium, or in the case of hub
- The Colison Occurs when Two Devices Send An Electrical Signal at the Same Time on the Same Cable
- ** The Result of the Colison: ** Data Signals Overlap and Spoil, and the Future Device Cannot Read it

### Example:

-

---

## 2️⃣ CSMA / CD (Carrier Sense Multiple Access / Colison Detection)

- ** Carrier Sense: ** The Device Listens to the Middle Before Sending
** Multiple Access: ** Several Devices that can Share the Same Medium
- ** Collision Detection: ** If a Colison Occurs, The Device Discovers IT IMMEDIOTELY

### Steps to Work CSMA/CD:

1. The Device is Verified that CABLE is Empty → Sends Data
2. If a coliision is disc have, the a and c Signal Sends Jam to Inform everyone
3.
4.

This Method Was Effective for Hub Networks, but in Modern Switch Is often Not Required.

---

## 3️⃣ The Difference Between Hub and Switch Reging Clashes

| Hub | Switch |
| --- | --- | --- |
| All Devices Subscripe to Broadcasting | Yes | No (Port for Every Device) |
| Full Duplex | No (Half Duplex Only) | Yes |
| Possibility of Colison | High | Semi -Non -EXISTent |
| CSMA/CD

** Note: ** In Switch with full Duplex, Each Port of Transmission and Reception Can at the Same Time → There is no conscctions.

---

## 4️⃣ Possible Collision Cases in Switch

Although Switch Reduces Clashes, The Colison is put in some Cases:

### 1. Half Duplex Devices:

- Some Old Devices Do Not Support Full Duplex, and the Colison Occurs

### 2. Wrong Settings:

- If Port is set on Half Duplex While the Other Device Full Duplex → Colison and Late Colison Appoar

### 3. Large Networks with Wrong Vans or Incorect Delivery:

-

---

## 5⃣ How to Monitor Colisons at Cisco Switch

** Use Cli: **

``
Show Interfaces Fasttternet0 1/1
``

- ** We are looking for: **
    ** Collsions ** → Number of Colisons
    - ** Late Colllings ** → APPEARARS WHEN Sending A Long Frame or A Cable/Connection Problem



[[13- Error of SFP, Duplex]]