## **4 Connectors and Pinouts**

### **4.1 Released Pinout**

![UE0144 V2.0.0 English pinout showing the primary and optional connectors, J2 contacts, and solder links.](../assets/board-pinout.png){width=5.4in}

### **4.2 I2C and Signal Connections** {.page-break}

J1 is the primary Qwiic connector. J3 and J4 are optional 4-pin, 1 mm positions on the same bus and power rail. Match the cable to the orientation shown in the drawing.

| J1/J3/J4 pin | Signal | Function |
|---|---|---|
| 1 | GND | Common ground |
| 2 | VCC | Supply and pull-up rail |
| 3 | SDA | I2C data |
| 4 | SCL | I2C clock |

| J2 pin (schematic numbering) | Signal | Function |
|---|---|---|
| 1 | SIG | Conditioned sensor signal |
| 2 | GND | Signal reference |
| 3 | VCC | Common supply rail |

### **4.3 Solder Links and Service Pads**

| Marking | Function |
|---|---|
| `I2C` | Connects the sensor signal to PA2 when closed |
| `SNS` | Adds C3 to the output filter when closed |
| `RST`, `SDA`, `SCL`, `TX`, `RX` | Reset, bus, and serial test access. Consult the topology and schematic for locations. |

Remove power before changing the solder links or fitting optional connectors. The original English and Spanish pinout PDFs are listed in Section 8.
