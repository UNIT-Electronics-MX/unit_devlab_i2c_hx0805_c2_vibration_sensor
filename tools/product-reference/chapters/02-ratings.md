## **2 Ratings**

### **2.1 Power and Signal Conditioning**

| Circuit | Rev 1.0 schematic implementation |
|---|---|
| Supply | Common `VCC` and `GND` on the controller, J2, and I2C connectors |
| I2C pull-ups | 10 kΩ to `VCC` on SDA and SCL (R2 and R3) |
| Sensor network | R6 pulls `SIGNAL` toward `VCC`. R7 connects the node to U2. Both resistors are 4.7 kΩ. |
| Conditioning capacitors | C1 is 100 nF. Closing the link marked `SNS` adds C3 (1 µF) across the same two nets. |

### **2.2 Interface and Module Limits**

Use a common ground and verify that the host inputs tolerate the board supply and pull-up levels. Include the pull-ups on every connected board when checking the shared bus. If more than one connector provides power, verify that the sources can share the same rail.

The released files do not specify a module-level supply range, current consumption, maximum I/O voltage, vibration threshold, or frequency response. The capacitor and resistor values describe the circuit implementation. The response at `SIG` also depends on the physical mounting and the `SNS` link.
