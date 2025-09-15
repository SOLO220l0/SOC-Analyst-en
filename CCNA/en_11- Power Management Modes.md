## 📌 CIESCO Energy Manage

In Cisco with POE (Power Over Eternet), there are three main power management positions on the ports, namely:

---

## 1. Auto (automatic)

- Switch always gives energy to the devices you need only
- If a POE supports a device, the switch gives it energy automatically
- If there is no connected device or the device does not need POE, the energy is not consumed
- ** Example: ** IP Phone or Access Point, the switch gives energy automatically, and if the device is separated, the energy is cut off

---

## 2. Static (fixed)

- Switch gives a fixed amount of energy to each outlet, whether it is connected or not
- It is useful for devices that need a specific and stable amount of energy always
- ** Damping: ** It consumes energy even if there is no connected device

---

## 3. Never (never)

- Switch does not give any energy on the port, even if the device supports Poe
- It is used when you don't want to allow any energy use on the port
- ** Example: ** A dedicated port for data, such as a computer or device that does not need poe

---

## 📋 Quick comparison:



| The situation gives energy automatically? | Energy consumption if there is no device?
| --- | --- | --- | --- |
Auto | Yes, as needed | No | IP Phones, Aps |
| Static | Yes, fixed | yes | devices that need continuous energy |
| Never | No | No | Ports that do not need poe |


[[12- Collings]]