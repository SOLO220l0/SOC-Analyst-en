---

## 1️⃣ What is collision in detail

-In the traditional ethernet networks (such as 10BASE-T and 100BASE-TX), the conveyor medium is shared medium, or in the case of Hub
- The collision occurs when two devices send an electrical signal at the same time on the same cable
- ** The result of the collision: ** Data signals overlap and spoil, and the future device cannot read it

### Example:

- A device sends a data frame to B at the same moment when the C frame is sent to B → Signs that overlap all the data.

---

## 2️⃣ CSMA / CD (Carrier Sense Multiple Access / Collision Detection)

- ** Carrier Sense: ** The device listens to the middle before sending
** Multiple Access: ** Several devices that can share the same medium
- ** Collision Detection: ** If a collision occurs, the device discovers it immediately

### Steps to work CSMA/CD:

1. The device is verified that the cable is empty → sends data
2. If a collision is discovered, the A and C Signal sends JAM to inform everyone
3. Each device stops the transmission and postpones the re -transmission for a random period (Backoff)
4. After the random period ends, the device tries to re -send

This method was effective for HUB networks, but in modern Switch is often not required.

---

## 3️⃣ The difference between Hub and Switch regarding clashes

| Hub | Switch |
| --- | --- | --- |
| All devices subscribe to broadcasting | Yes | No (port for every device) |
| Full Duplex | No (Half Duplex only) | Yes |
| Possibility of collision | High | Semi -non -existent |
| CSMA/CD

** Note: ** In Switch with Full Duplex, each port of transmission and reception can at the same time → There are no collisions.

---

## 4️⃣ Possible collision cases in Switch

Although Switch reduces clashes, the collision is possible in some cases:

### 1. Half Duplex devices:

- Some old devices do not support Full Duplex, and the collision occurs

### 2. Wrong settings:

- If Port is set on Half Duplex while the other device Full Duplex → Colison and Late Colison appear

### 3. Large networks with wrong Vans or incorrect delivery:

- Candiders can occur due to Loops or Broadcast Storm, but they are different from the traditional colorision

---

## 5️⃣ How to monitor collisions at Cisco Switch

- ** Use Cli: **

``
Show Interfaces FastThernet0/1/1
``

- ** We are looking for: **
    ** Collsions ** → Number of collisions
    - ** Late Colllings ** → appears when sending a long frame or a cable/connection problem



[[13- Error of SFP, Duplex]]