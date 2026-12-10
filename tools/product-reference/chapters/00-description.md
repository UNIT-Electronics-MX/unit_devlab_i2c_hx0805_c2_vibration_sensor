## **Description**

The DevLab I2C HX0805-C2 Vibration Sensor (MPN **UE0144**) is a standalone module for observing mechanical vibration. The onboard HX0805-C2 sensor and conditioning network feed a signal available at J2 `SIG`. The PY32F003 controller connects to the same signal node through the solder link marked `I2C` and interfaces with a host over I2C using the DevLab Device Protocol (DDP).

### **Applications**

- Observing vibration events on a mounted assembly.
- Comparing the raw sensor waveform under different mounting conditions.
- Integrating a vibration sensor into a shared DevLab I2C network.

### **Hardware Features**

- A direct `SIG` contact and a selectable output filter marked `SNS`.
- One populated four-pin Qwiic connector and two optional positions on the same bus.
- Red power indicator, orange user LED, and dedicated service pads.
- A 27 × 10 mm PCB with a 3.1 mm mounting hole.
