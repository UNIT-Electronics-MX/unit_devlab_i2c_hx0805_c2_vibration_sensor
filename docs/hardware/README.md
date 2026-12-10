# DevLab I2C HX0805-C2 Vibration Sensor Hardware

The **UE0144** exposes the conditioned vibration signal at J2 and provides a DevLab Device Protocol (DDP) interface over I2C.

## Hardware Architecture

| Block | Designator | Function |
|---|---|---|
| Vibration sensor | U2, HX0805-C2 | Senses mechanical vibration on the mounted PCB |
| Signal conditioning | R6 and R7 (4.7 kΩ), C1 (100 nF), C3 (1 µF) | Biases and filters the signal. Closing the `SNS` link adds C3. |
| Raw signal | J2 `SIG` | Exposes the conditioned node to a host input or high-impedance probe |
| Controller | IC1, PY32F003L24D6TR | Connects to the signal at PA2 through the solder link marked `I2C` |
| I2C interface | J1, optional J3 and J4 | Shared I2C bus with 10 kΩ pull-ups to VCC |

The factory 7-bit I2C address is `0x25` and the DDP device ID is `0x0105`. Use a common ground and verify that the module supply, host inputs, and I2C pull-up levels are compatible. The released drawings do not specify a module-level supply range or maximum I/O voltage.

[UE0144 Rev 1.0 schematic](unit_sch_v_1_0_0_ue0144_x0805_vibration_sensor.pdf)

## Pinout

| Pin | J1/J3/J4 | J2 |
|---|---|---|
| 1 | GND | SIG |
| 2 | VCC | GND |
| 3 | SDA | VCC |
| 4 | SCL | — |

J1 is the primary Qwiic connector. J3 and J4 are optional four-pin, 1 mm positions on the same bus. Use the drawing to identify orientation and locate the `I2C` and `SNS` solder links. Opening the `I2C` link isolates the signal from PA2 while leaving it available at J2.

[English pinout (PDF)](unit_pinout_v_2_0_0_ue0144_x0805_vibration_sensor_en.pdf) · [Spanish pinout (PDF)](unit_pinout_v_2_0_0_ue0144_x0805_vibration_sensor_es.pdf)

## Board Views and Topology

| Top | Bottom |
|---|---|
| ![UE0144 top view](resources/unit_top_v_1_0_0_ue0144_x0805_vibration_sensor.png) | ![UE0144 bottom view](resources/unit_btm_v_1_0_0_ue0144_x0805_vibration_sensor.png) |

[Topology with reference designators](resources/unit_topology_v_2_0_0_ue0144_x0805_vibration_sensor.png)

## Dimensions and CAD

| Feature | Nominal dimension |
|---|---|
| PCB outline | 27 × 10 mm |
| Mounting hole diameter | 3.1 mm |
| Hole center | 10.8 mm from J1 end and 5 mm from the long side |
| J2 pitch | 2.54 mm |

[Dimension drawing (PDF)](unit_dimensions_v_2_0_0_ue0144_x0805_vibration_sensor.pdf) · [STEP](mechanics/unit_3d_v_2_0_0_ue0144_x0805_vibration_sensor.step) · [IGES](mechanics/unit_3d_v_2_0_0_ue0144_x0805_vibration_sensor.iges) · [Fusion 360](mechanics/unit_3d_v_2_0_0_ue0144_x0805_vibration_sensor.f3d)

## References

- [Product Reference source](../tools/product-reference/README.md)
- [Board operation and Arduino identification example](../tools/product-reference/chapters/05-board-operation.md)
- [Arduino and MicroPython I2C diagnostics](../software/README.md)
