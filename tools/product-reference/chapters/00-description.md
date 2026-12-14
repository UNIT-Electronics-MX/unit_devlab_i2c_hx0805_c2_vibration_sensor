## **Description**

The DevLab I2C HX0805-C2 Vibration Sensor (MPN **UE0144**) detects motion through changes in the contact state of a rolling-ball switch. The conditioning network shapes the resulting pulses. The resting level depends on board orientation.

### **Applications**

- Detection of movement in mounted equipment
- Comparison of vibration events across fixtures
- Monitoring of intermittent mechanical activity

### **DevLab Format Compatibility**

J1 and two optional connector positions share one bus. J2 exposes the conditioned waveform at SIG. The I2C link connects this signal to PA2 while the SNS link selects additional filtering.

### **Hardware Features**

- HX0805-C2 switch and PY32F003 controller
- 100 nF fixed filter with a switchable 1 µF capacitor
- Red power and orange user indicators
- 27 × 10 mm PCB with a 3.1 mm mounting hole

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x25` and Device ID `0x0105`.
