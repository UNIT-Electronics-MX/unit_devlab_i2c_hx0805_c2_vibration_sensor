## **3 Functional Overview**

The UE0144 uses a mechanical rolling-ball switch to detect vibration. Motion causes the contacts inside the HX-0805-C2 to open and close, producing a series of pulses. The resting contact can be open or closed depending on the orientation of the sensor. A vibration event is observed as a change in the signal over time.

### **3.1 Functional Block Diagram**

```text
Motion -> U2 switch -> R6/R7/C1 -> SIGNAL -> J2 SIG -> Host input
                                   |
                                   +-> I2C link -> IC1 PA2
                                                      |
                                   Host <-> J1/J3/J4 <-> IC1 I2C
```

| Block | Board reference | Function |
|---|---|---|
| Mechanical sensing | U2, HX-0805-C2 | Converts vibration into changes in contact state |
| Signal conditioning | R6, R7, C1, and optional C3 | Biases the `SIGNAL` node and shapes the pulses |
| Direct output | J2 `SIG` | Exposes the conditioned waveform to an oscilloscope or a compatible host input |
| Controller input | Link marked `I2C` and IC1 PA2 | Routes the conditioned signal to the PY32F003 when the link is closed |
| Host communication | IC1 and J1/J3/J4 | Connects the controller to the host through the shared I2C bus |

### **3.2 Switch State and Signal Conditioning**

R6 pulls `SIGNAL` toward `VCC` when the contact is open. When the contact closes, U2 connects the node toward ground through R7 and the signal drops. The closed level depends on the resistor network and the connected input. C1 is always in the circuit. Closing the `SNS` solder link adds C3 in parallel with C1, which can smooth short transitions.

| Sensor condition | At J2 `SIG` |
|---|---|
| Board at rest | The signal settles at the level set by the resting contact state |
| Board moving | Contact transitions create pulses shaped by the bias and filter network |
| `SNS` open | The filter uses C1 (100 nF) |
| `SNS` closed | The filter uses C1 plus C3 (1 µF) |

For repeatable comparisons, keep the fixture, board orientation, stimulus, probe, and `SNS` setting the same. The manufacturer describes the element as a motion-triggered switch. An observed pulse count depends on the test conditions and requires calibration before it can be related to a physical vibration quantity. See the HX-0805-C2 component specification, revision A9, pp. 1–2.

### **3.3 Direct and I2C Readout**

| Readout | Setup | Available observation |
|---|---|---|
| Direct | Probe J2 `SIG` against GND | Conditioned voltage waveform, with either position of the link marked `I2C` |
| I2C | Connect J1 to the host and close the link marked `I2C` | The controller receives the waveform at PA2 and presents its installed DDP interface to the host |

Opening the `I2C` link opens the route from the sensor to PA2. The link is separate from the SDA and SCL connections, so the MCU may still respond to an address scan with the sensor input isolated.

### **3.4 DDP Identification and Firmware Behavior**

| Parameter | UE0144 |
|---|---|
| Factory I2C address | `0x25` (7-bit) |
| DDP device ID | `0x0105` |
| Arduino DDP device constant | `DevLabDDP::DEVICE_HX0805` |

A bus scan checks for an acknowledgment. The Arduino example in Section 5 reads the identity. In the reviewed 2.0 base firmware, PA2 is configured as ADC_IN2. The controller samples every 5 ms, qualifies open and closed levels with hysteresis, and reports activity from the transition count in a time window.

| Selector | Length | Meaning |
|---|---:|---|
| `0x60` or `0x80` | 2 bytes | Raw 12-bit ADC diagnostic value, little-endian |
| `0x81` | 2 bytes | Byte 0 contains activity, contact state and overflow in bits 0–2. Byte 1 is the transition count from the last completed window. |
| `0x82` | 8 bytes | Read the thresholds and activity timing in one response with `readConfig()`. |

A read of `0x81` does not clear the measurement. Use that status for application activity and the raw ADC response for setup and diagnosis.

The following sequence follows the DevLab_HX0805C2 Arduino library v1.0.0.

| API | Selector | Transaction |
| --- | --- | --- |
| `setConfig()` | `0x83` | Write the selector, wait 2 ms, write the complete eight-byte payload in a second transaction, wait 2 ms, and read one status byte. The library expects `0x00`. |
| `clearActivity()` | `0x84` | Write the selector and read one status byte. A result of `0x00` confirms that the activity flag, transition count, and overflow flag were cleared. |
| `saveConfig()` | `0x22` | Save the current configuration to Flash and check for a `0x00` result. |

The read and write payload is `[close_L, close_H, open_L, open_H, debounce_ms, window_10ms, min_transitions, hold_10ms]`. Keep both thresholds within 0–4095, with the open threshold at least 100 counts above the close threshold. The library validates a window of 50–2000 ms and a hold of 10–2550 ms, both in 10 ms increments, a debounce of at most 50 ms, and a minimum transition count of 1–255.

After a successful write, use `readConfig()` to verify the applied thresholds and timing. If verification fails, check the firmware version and confirm that `0x82` returns eight bytes before retrying.

### **3.5 Indicators**

The red `PWR1` LED is tied to the supply. The orange `USR_LED` is connected to IC1 PB5. Its behavior depends on the installed firmware.

### **3.6 Vibration Signal Integration**

Vibration moves the rolling contact inside U2. The schematic routes its electrical response through a resistor and capacitor network to J2 and to the controller input. Keep mechanical stimulus, raw waveform, and software interpretation separate when validating the system.

| Layer | Signal | Question |
| --- | --- | --- |
| Mechanical | Movement of the mounted sensor | Is the board coupled to the intended test surface? |
| Contact | Transitions inside U2 | Does the stimulus change the resting contact state? |
| Conditioned node | Voltage at SIGNAL, available at J2 SIG | How much of each transition is visible after filtering? |
| Controller | PA2 and the installed firmware | How does this release qualify and report the input? |

The component specification describes a rolling-ball switch. Its response is a sequence of contact changes, and the released module material does not define an acceleration scale.

#### **3.6.1 Open and Closed Contact Circuit**

R6 pulls SIGNAL toward VCC. When U2 closes, R7 provides a path toward GND. The drawing shows both resistors at 4.7 kΩ, so a closed contact introduces a divider rather than a hard short of SIGNAL to ground.

| Assumption | Open contact | Closed contact |
| --- | --- | --- |
| Ideal switch and high-impedance probe | SIGNAL tends toward VCC | Equal resistor values give approximately half VCC at equilibrium. |
| Real contact and finite settling | The measured level depends on leakage and elapsed time | Contact resistance and filtering can shift the observed level. |
| Additional external load | Can lower the observed rest voltage | May change the apparent closed level and response time. |

These are DC circuit expectations, not module I/O specifications. Compare both levels under the actual supply and load before using an external GPIO threshold or ADC.

#### **3.6.2 SNS Filter Selection**

C1 (100 nF) is always connected between SIGNAL and VCC. Closing SNS adds C3 (1 µF) between the same nodes. Allow the signal to settle after power-up before comparing pulse shapes.

| Configuration | Nominal parallel capacitance | Expected comparison for the same stimulus |
| --- | --- | --- |
| SNS open | 100 nF | Shorter transitions can appear sharper on SIG. |
| SNS closed | 1.1 µF | Short transitions may be attenuated and edges may take longer to settle. |
| Uncertain bridge state | Confirm continuity with power removed | Do not infer the setting from one waveform alone. |

Record pulse amplitude and duration on the same scope settings for both captures. The contact transitions are mechanical, so use a repeatable stimulus and compare multiple trials.

#### **3.6.3 The I2C Link and the PA2 Route**

The link marked I2C connects the conditioned node to PA2. It is separate from the connector bus lines and does not select an address. Check the path from SIGNAL to PA2 when a valid I2C device reports no response to movement.

| Link | J2 SIG | PA2 path | I2C connectors |
| --- | --- | --- | --- |
| Open | Available | Isolated from the sensor node | SDA and SCL remain connected to the controller. |
| Closed | Available | Conditioned waveform reaches PA2 | SDA and SCL remain connected to the controller. |
| Unknown | Can be measured with a probe | Check continuity with power removed | Verify bus connectivity separately. |

An address acknowledgment can occur in either link position. For a controller-side measurement test, confirm the link is closed and record the installed firmware release.

### **3.7 Mechanical Setup and Waveform Capture**

#### **3.7.1 Mounting and Orientation**

The contact can rest in either state. Board orientation, fastening method, and fixture material all affect how movement reaches the element. Treat mechanical setup as part of the test configuration.

| Factor | Keep fixed in a comparison | Record |
| --- | --- | --- |
| Orientation | Position of the board relative to the fixture | Photo or consistent axis labels. |
| Attachment | Hole, spacer, mounting torque and support geometry | How the PCB is coupled to the test surface. |
| Stimulus | Tap location, direction, and method | Number of trials and timing. |
| Harness | Cable routing and strain relief | Whether cable motion was part of the stimulus. |

To compare orientations, change one orientation at a time while keeping the other factors stable. A different resting SIG voltage alone does not identify a failed sensor.

#### **3.7.2 Observing the Raw Waveform**

Attach a high-impedance probe to J2 SIG and reference it to J2 GND. Check the supply at the same connector and select an input range suitable for the board rail.

| Capture | Method | Result to record |
| --- | --- | --- |
| Idle | Observe the node before applying motion | Rest level, supply voltage, and SNS state. |
| Single stimulus | Trigger on a transition while applying the same tap | Pulse width, visible levels, and settling time. |
| Repeated stimulus | Repeat several taps with the same setup | Variation between captures. |
| Whole event | Use a longer timebase after the edge capture | Number and spacing of visible transitions. |

Keep the trigger threshold and timebase in the capture. A different threshold can change a measured pulse count even when the physical setup is unchanged.

### **3.8 Event Detection and Signal Interpretation**

#### **3.8.1 Defining Event Detection on a Host**

For direct acquisition through a compatible input, choose how the application turns waveform changes into events. These are design options for the host, separate from the installed UE0144 firmware.

| Method | What it observes | Trade-off |
| --- | --- | --- |
| Threshold crossing | A voltage transition crosses a selected level | Simple and fast, but threshold choice affects sensitivity. |
| Edge count in a window | Number of qualified transitions during an interval | Useful for repeated activity, but depends on window size. |
| Minimum duration | Signal remains beyond a threshold for a specified time | Rejects brief excursions and can miss short events. |
| Hysteresis | Separate rising and falling thresholds | Reduces repeated detections near the decision point. |

Derive settings from measured waveforms on the mounted assembly. Record the threshold, sample rate, trigger window and filter setting along with the event result.

#### **3.8.2 Interpreting Counts and Timing**

The component datasheet defines its trigger-rate test under specified motion conditions. A count from your system also depends on how the electrical waveform is filtered, captured, and classified.

| Reported quantity | Depends on | Interpretation |
| --- | --- | --- |
| Observed edges | Trigger threshold, capture bandwidth and filter setting | Number of detected crossings in the chosen capture. |
| Events per interval | Host grouping and observation window | Application-specific activity measure. |
| Pulse width | Threshold and signal conditioning | Duration at the chosen decision level. |
| Acceleration or displacement | A separate physical reference and calibration | The contact-switch waveform alone provides no calibrated scale. |

When comparing two results, keep the interval and event definition unchanged. If a change in SNS alters the count, report that as a circuit configuration difference before attributing it to motion.

### **3.9 DDP Identity and Firmware Integration**

#### **3.9.1 Device Identification on a Shared Bus**

The factory UE0144 address is 0x25. The common DDP identity is 0x0105. Other devices may acknowledge other addresses, so use the documented identity check after confirming basic wiring.

| Observation | Implication | Next check |
| --- | --- | --- |
| No address responds | There may be a bus or power problem | Inspect SDA, SCL, VSYS and host pin selection. |
| A different address responds | The address may have been changed or another target is present | Isolate the board and verify device identity. |
| 0x25 responds and DDP identity matches | The host has found the expected interface | Verify the correct firmware command before reading a vibration value. |
| Identity matches but no vibration is reported | The bus path works but sensing still needs validation | Check SIG, link continuity, and the firmware’s measurement contract. |

The Arduino example in Section 5 verifies the identity. Record its reported firmware and hardware revisions when diagnosing differences between two boards.

#### **3.9.2 Firmware Measurement Contract**

A vibration-reading integration needs the actual command and response format of the installed firmware. The common DDP library identity does not by itself identify the semantics of any signal data.

| Item to verify | Why it matters |
| --- | --- |
| PA2 input configuration | Determines whether the firmware observes logic transitions or another representation. |
| Measurement selector and payload | Determines which command to send and how many bytes to read. |
| Update or reset behavior | Determines whether a read returns a snapshot, count, latch, or other state. |
| Timing and units | Determine polling strategy and what comparisons are meaningful. |
| Error indicators | Allow the host to separate a valid result from a transport failure. |

Verify the contract against the board’s firmware revision before implementing a host decoder. For hardware tests without that information, use the raw SIG waveform and DDP identity as independent observations.

#### **3.9.3 Comparing Direct and Controller Observations**

If both paths are used, capture the waveform and the host timestamps from the same stimulus. The two paths may have different time resolution and event qualification.

| Observation | Likely next check |
| --- | --- |
| SIG pulses and DDP identity present | Check the firmware selector, payload, and report interval. |
| SIG pulses but no I2C acknowledgment | Check the I2C bus independently from the signal circuit. |
| SIG flat and no controller response to movement | Verify supply, mode links, probe location, mounting, and stimulus. |
| Controller state changes with a flat displayed trace | Review scope triggering, sample rate, and time alignment. |

Use a held or repeated, repeatable stimulus when comparing paths. A single narrow transition may be visible on the scope but absent from a slower host poll.

### **3.10 Bench Verification**

#### **3.10.1 Controlled Bench Acceptance**

Run the test first with the module free of a moving harness and then with the final fixture. The sequence checks connectivity, raw response, and the reported data as separate items.

| Step | Action | Evidence |
| --- | --- | --- |
| 1 | Check supply, common ground and both solder links. | Idle voltage and recorded link settings. |
| 2 | Record a resting waveform and several repeatable taps. | Trace with time and voltage scales. |
| 3 | Scan and verify DDP identity. | Address and firmware identification output. |
| 4 | If a measurement command is documented, capture its result against the same stimulus. | Time-aligned raw and host observations. |
| 5 | Repeat with the final fixture and cable routing. | Observed differences from the open-bench configuration. |

Do not infer a component defect from a single missed event. Compare repeatability within the same mechanical and electrical configuration first.

#### **3.10.2 Support Capture and Handoff**

Capture enough detail to replay the setup and determine whether a failure is mechanical, electrical, or protocol-related.

| Record | What to include |
| --- | --- |
| Hardware | UE0144 revision, I2C link, SNS link and supply voltage. |
| Mechanical setup | Fixture, mounting orientation, and stimulus method. |
| Direct waveform | SIG trace, timebase, trigger level, and probe reference. |
| Host setup | I2C clock, host pins, address, and detected DDP identity. |
| Firmware behavior | Release, documented selector, returned bytes, and read timestamps. |
| Comparison | Working and failing captures under the same conditions. |

Section 8 lists the component specification and board files. Include the revision associated with every assertion about sensitivity, timing, or supported commands.

### **3.11 Event Detection Across Mounting Conditions**

A mechanical impact can produce several contact transitions, and the mounting surface can extend the resulting vibration. Compare isolated taps with paired taps before choosing the host's event holdoff. Keep the filter setting and mounting orientation fixed during each comparison.

| Test | What to Record | Host Check |
| --- | --- | --- |
| One isolated tap | First transition and time of the last transition in the burst | The host should produce one event when the application calls for one event per impact. |
| Two deliberately spaced taps | Time between burst starts and whether the bursts overlap | Verify that the holdoff allows the closest pair the application must distinguish. |
| Low-level background vibration | Pulse activity during a quiet observation period | Check whether the installation produces false events. |
| Same stimulus with a different mount | Burst duration and whether the direct signal is detected over I2C | Repeat the acceptance check for the final mounting surface. |

If a direct pulse appears on the scope but is absent from the DDP log, compare its duration and timing with the controller acquisition and host polling. Where every short pulse must be counted, verify a direct capture path against the shortest pulse of interest.
