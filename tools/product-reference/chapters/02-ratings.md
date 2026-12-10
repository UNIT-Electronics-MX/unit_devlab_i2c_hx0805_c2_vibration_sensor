## **2 Ratings**

The electrical characteristics below come from the module schematic, the PY32F003L24D6TR component datasheet, and the reviewed firmware profile. See Chapter 8 for the source references.

### **2.1 Board Supply and Signal Levels**

| Board parameter | Schematic implementation |
|---|---|
| Supply rail | `VCC` powers IC1, the indicators, and the conditioning circuit. J2 and the I2C connectors share the rail. |
| SDA and SCL | R2 and R3, 10 kΩ each to `VCC` |
| Sensor bias | R6 (4.7 kΩ) to `VCC` and R7 (4.7 kΩ) between `SIGNAL` and the switch U2 |
| Signal conditioning | C1 (100 nF) between `VCC` and `SIGNAL`. The `SNS` link adds C3 (1 µF) in parallel. |

In the ideal steady-state circuit, `SIG` approaches `VCC` with the sensor contact open and approximately half of `VCC` when it closes. Probe the actual waveform with a high-impedance input. Loading, switch contact resistance, the selected filter, and mechanical mounting affect the observed signal.

### **2.2 PY32F003 Controller Characteristics**

| Parameter | PY32F003L24D6TR |
|---|---|
| Core and memory | Arm Cortex-M0+, 16 KB Flash and 2 KB SRAM |
| Controller operating supply | 1.7 to 5.5 V for the x6 device |
| Controller ambient operating temperature | −40 to +85 °C for the x6 device |
| I2C peripheral | Standard-mode 100 kHz and Fast-mode 400 kHz, 7-bit addressing |
| Application path | With the `I2C` link closed, PA2/ADC_IN2 acquires the conditioned vibration waveform as a 12-bit ADC input. |

The supply and temperature limits above apply to the controller. The schematic, sensor or load limits, and board qualification determine the conditions for the assembled module.

### **2.3 Digital Interface and Firmware Characteristics**

| Parameter | Base firmware profile |
|---|---|
| Factory I2C address | `0x25` (7-bit) |
| Device protocol and ID | DDP 1.0, `0x0105` |
| Firmware / reported hardware version | 2.0 / 1.0 |
| I2C clock | 400 kHz in the reviewed build. The source also permits a 100 kHz build. |
| ADC sample interval | 5 ms nominal (200 samples/s) |
| Raw ADC read | `0x60` or `0x80`, two bytes little-endian, valid codes 0–4095 |
| Activity read | `0x81`, two bytes containing flags and the previous window's transition count |
| Factory activity configuration | 2500/3500 ADC-code thresholds, 2 ms debounce setting, 250 ms window, three transitions, 1000 ms hold |

The sampling interval limits observation of brief pulses. The 2 ms debounce setting is a firmware parameter below the 5 ms sampling interval. The threshold codes and time window are starting values for integration with the final fixture.

### **2.4 Arduino Host Interface and Module Limits**

The common DevLab Arduino stack uses `DevLabDDP` for device identity, capabilities, and command encoding, and `DevLab_Interface` for the host transport over Arduino `Wire`. Use the module library when one is provided. Standalone sketches can also issue the same DDP commands through `Wire`. A host clock setting or an address acknowledgment does not qualify the board or identify the firmware. See Chapter 8 for the host libraries and the firmware revision used for the profile.

The HX-0805-C2 A9 specification describes the rolling-contact element. The complete module supply range, current draw, vibration threshold, calibrated mechanical frequency response, and ambient range require separate qualification. The firmware reports electrical transitions, which do not establish mechanical vibration frequency.
