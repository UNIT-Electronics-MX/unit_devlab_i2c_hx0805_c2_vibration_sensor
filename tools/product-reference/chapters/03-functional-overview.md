## **3 Functional Overview**

### **3.1 Functional Block Diagram**

```text
HX0805-C2 ── R6/R7/C1 ── SIGNAL ──┬── J2 SIG ── Host input
                SNS adds C3       └── I2C link ── IC1 PA2
                                                  │
                                      Host ↔ J1/J3/J4 (DDP)
```

| Block | Board reference | Function |
|---|---|---|
| Sensing element | U2 (HX0805-C2) | Responds to movement of the mounted board |
| Conditioning network | R6, R7, C1, optional C3 | Biases and filters the `SIGNAL` node |
| Direct access | J2 `SIG` | Exposes the conditioned node for external observation |
| Controller signal link | Solder link marked `I2C` | Connects `SIGNAL` to PA2 when closed |
| Controller and shared bus | IC1 and J1/J3/J4 | Provides the host-facing I2C interface |

### **3.2 Signal Access and Filter Selection**

| Mode | Connection | What to observe |
|---|---|---|
| Direct signal | J2 `SIG` and common ground | Sensor waveform at the conditioned node |
| I2C | J1, with the `I2C` signal link closed for sensing | Controller interface at the configured address |

Opening the `I2C` link isolates PA2 from the signal node while preserving direct access at J2. Closing `SNS` adds C3 to the filter, which changes the shape of short transitions. Compare waveforms using the same mounting and mechanical stimulus when evaluating the two filter settings.

### **3.3 DDP Identification**

| Parameter | UE0144 |
|---|---|
| Factory I2C address | `0x25` (7-bit) |
| DDP device ID | `0x0105` |
| Arduino DDP device constant | `DevLabDDP::DEVICE_HX0805` |

A bus scan checks for an acknowledgment. The identification example in Section 5 checks that the responding device reports the UE0144 identity. The measurement command, payload, and PA2 firmware mode depend on the firmware and are not specified by the schematic.

### **3.4 Indicators**

The red `PWR1` LED is tied to the supply. The orange `USR_LED` is connected to IC1 PB5. Its behavior depends on the installed firmware.
