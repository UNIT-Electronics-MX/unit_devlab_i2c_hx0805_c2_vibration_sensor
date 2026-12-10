## **5 Board Operation**

### **5.1 I2C Setup**

1. With power off, connect the host and J1 through a compatible four-pin Qwiic cable.
2. Verify the VCC and logic levels using Section 2. Match `GND`, `VCC`, `SDA`, and `SCL` using the connection diagram in Section 4.
3. Check that the link marked `I2C` is closed for vibration sensing by the controller.
4. Apply power and run the local Arduino or MicroPython I2C scanner. A factory-configured module normally responds at `0x25`.

### **5.2 Arduino DDP Identification** {.page-break}

Install [DevLabDDP](https://github.com/UNIT-Electronics-MX/unit_devlab_ddp_library) and select the board and serial port. This sketch assumes the host is wired to the selected board's default `Wire` pins. For alternate pins, configure the board's I2C interface before running the identity check.

```{.cpp .compact-code}
#include <Arduino.h>
#include <Wire.h>
#include <DevLabDDP.h>

constexpr uint8_t sensorAddress = 0x25;
DevLabDDP::Master sensor(Wire, DevLabDDP::DEVICE_HX0805);

void setup() {
  Serial.begin(115200);
  delay(500);
  Wire.begin();
  Wire.setClock(100000UL);

  DevLabDDP::DeviceInfo info;
  if (!sensor.matchesExpectedDevice(sensorAddress, &info)) {
    Serial.println("UE0144 DDP identification failed");
    return;
  }
  DevLabDDP::printDeviceInfo(
      Serial, sensorAddress, info, DevLabDDP::DEVICE_HX0805);
}

void loop() {}
```

Open the serial monitor at 115200 baud and reset the host if needed. A successful result includes `addr=0x25`, `id=0x0105`, and `match=yes`. The sketch checks the interface and identity. With the reviewed 2.0 firmware, use DDP selector `0x81` for activity and `0x80` for the diagnostic ADC value. Verify the installed firmware version before decoding either response.

### **5.3 Direct Signal Bring-Up** {.page-break}

1. Mount the board on the assembly under test. Keep the board orientation, fixture, and mounting pressure fixed when comparing results.
2. Connect a high-impedance oscilloscope probe to J2 `SIG` and its reference to J2 GND. Set the input range for the expected supply rail before applying power.
3. Record the resting signal, then apply a repeatable tap to the fixture and inspect the waveform.
4. Record the `SNS` link setting. If changing it for comparison, remove power first and repeat the same stimulus after the change.

### **5.4 Troubleshooting**

| Symptom | Check |
|---|---|
| No I2C response | Check power, ground, cable orientation, host pins, and the scanner results. |
| Address responds but identification fails | Check for an address conflict and confirm the installed firmware reports device ID `0x0105`. |
| Signal visible at J2 but missing at the controller | Check continuity through the `I2C` signal link to PA2 with power removed. |
| Waveform varies between tests | Check mounting, the stimulus location, probe grounding, and the `SNS` position. |
