# DevLab I2C HX0805-C2 Vibration Sensor

The DevLab I2C HX0805-C2 Vibration Sensor (UE0144) exposes a conditioned vibration signal at J2 and provides a DevLab Device Protocol (DDP) interface over I2C.

<div align="center">
  <img src="hardware/resources/unit_top_v_1_0_0_ue0144_x0805_vibration_sensor.png" width="450px" alt="DevLab I2C HX0805-C2 Vibration Sensor top view">
  <p><em>DevLab I2C HX0805-C2 Vibration Sensor</em></p>
</div>

<div align="center">

### Quick Setup

[<img src="https://img.shields.io/badge/Hardware%20Guide-blue?style=for-the-badge" alt="Hardware Guide">](hardware/README.md)
[<img src="https://img.shields.io/badge/Datasheet-green?style=for-the-badge" alt="Datasheet">](docs/hardware/unit_product_reference_v_1_1_0_ue0144_devlab_i2c_hx0805_c2_vibration_sensor.pdf)
[<img src="https://img.shields.io/badge/Getting%20Started-purple?style=for-the-badge" alt="Getting Started">](tools/product-reference/chapters/05-board-operation.md)

</div>

## Overview

| Feature | Description |
|---|---|
| Product | DevLab I2C HX0805-C2 Vibration Sensor |
| MPN | UE0144 |
| Interfaces | I2C with DDP and direct conditioned signal at J2 |
| Output filter | Additional capacitance enabled by the `SNS` link |
| Factory I2C Address | `0x25` (7-bit) |
| DDP Device ID | `0x0105` |

## Applications

- Vibration detection and event monitoring.
- Mechanical movement experiments.
- I2C sensor integration prototypes.

## Resources

- [Schematic diagram](hardware/unit_sch_v_1_0_0_ue0144_x0805_vibration_sensor.pdf)
- [Hardware files and board views](hardware/README.md)
- [Product reference source](tools/product-reference/README.md)
- [Generic I2C scanner examples](software/README.md)
- [Controller firmware repository](https://github.com/UNIT-Electronics-Labs/unit_firmware_i2c_hx0805_py32)

The latest schematic is revision 1.0.0; confirm it matches the physical board. Check the product-specific pinout or schematic for wiring and electrical limits.

Use [DevLabDDP](https://github.com/UNIT-Electronics-MX/unit_devlab_ddp_library) to verify device identity from Arduino. The [board operation chapter](tools/product-reference/chapters/05-board-operation.md) includes the identification sketch and the direct-signal bench procedure.

## 📝 License

All hardware and documentation in this project are licensed under the **MIT License**.
See the [repository license](LICENSE) for details.
