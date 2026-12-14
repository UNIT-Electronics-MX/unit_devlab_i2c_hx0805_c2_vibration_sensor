## **5 Board Operation**

### **5.1 Vibration Activity**

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x25` and Device ID `0x0105`. Firmware 2.0 samples PA2 every 5 ms. Selector `0x81` returns two bytes. Bits 0 through 2 of the first byte represent activity, contact state and overflow. The second byte gives the transition count for the last completed window.

| Condition or data | Interpretation |
| --- | --- |
| Stationary board | The contact may rest open or closed. A stable level establishes the baseline. |
| Mechanical disturbance | Contact changes create pulses at J2. Qualified transitions contribute to the count. |
| Additional filtering | Closing SNS increases capacitance and smooths short pulses. |

### **5.2 Application Behavior**

Selectors `0x60` and `0x80` return the raw 12-bit diagnostic sample in little-endian order. The count describes electrical transitions. Comparisons between fixtures require the same mounting orientation, observation window and filter setting.
