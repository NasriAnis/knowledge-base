The ADC pin out takes analog signals (from sensors like light, temperature etc sensors) and converts them to something the ESP32 can understand aka bits of information.

full official docs : https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/adc/index.html#
light learning docs : https://circuitlabs.net/adc-configuration-and-reading-with-esp32/

---

### ADC characteristics:

| Characteristic               | Description                                                                                                                          | Impact on Measurement                                                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| **Resolution**               | The number of discrete digital values an ADC can produce, typically expressed in bits (e.g., 12-bit means 2^12 = 4096 values).        | Higher resolution allows for detection of smaller voltage changes, leading to more accurate digital representation.              |
| **Sampling Rate**            | How many times per second the ADC converts an analog input to a digital value.                                                       | Determines how quickly the ADC can capture changes in the analog signal. Important for dynamic signals.                          |
| **Input Voltage Range**      | The range of analog voltages (e.g., 0V to 3.3V) that the ADC can accurately convert.                                                 | Voltages outside this range may be clipped, inaccurate, or potentially damage the ADC. Must match sensor output.                 |
| **Reference Voltage (Vref)** | The voltage used by the ADC as a comparison point for conversion. The maximum digital value corresponds to Vref.                     | The accuracy and stability of Vref directly impact the accuracy of the entire conversion process.                                |
| **Attenuation**              | An internal scaling mechanism that allows the ADC to measure input voltages higher than its internal reference by scaling them down. | Configuring correct attenuation ensures the input voltage falls within the ADC’s effective measurement range without saturation. |

---

### ADC architecture on ESP32

Most ESP32 have two Successive Approximation Register (`SAR`) `ADCs` which can vary in availability and channel count variant:

**ADC Units:**
- `ADC_UNIT_1` (`ADC1`)
- `ADC_UNIT_2` (`ADC2`)

**Channels:**
A channel is connected to a specific `GPIO` pin that can be configured as analog input. to define the channel of an ADC we just have to read the number after the ADC unit then in code `ADC1_CHANNEL_x` maps to the corresponding `GPIO` pin.

for example connecting to `ADC1_9` will be written in code as `ADC1_CHANNEL_9` this one for my board will map to `GPIO10` (the corresponding one)

**Resolution:**
The resolution is up to 12 bit (13 bit on ESP32-S2). This means they can output digital values from 0 up to 4095 (for 12-bit) or 8191 (for 13-bit).

| Attenuation Level | Approximate Input Voltage Range (V) | Description                                                                                    |
| ----------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------- |
| ADC_ATTEN_DB_0    | 0 – 1.1V                            | No attenuation. Suitable for low-voltage signals.                                              |
| ADC_ATTEN_DB_2_5  | 0 – 1.5V                            | 2.5 dB attenuation. Slightly extends the measurable range.                                     |
| ADC_ATTEN_DB_6    | 0 – 2.2V                            | 6 dB attenuation. Provides a wider range for common sensor outputs.                            |
| ADC_ATTEN_DB_12   | 0 – 3.3V (VDD_A)                    | 12 dB attenuation (named `ADC_ATTEN_DB_11` before ESP-IDF 5.2). Most common setting for measuring signals up to the ESP32’s supply voltage. |

---

**Warning on ADC2 and Wifi:** On ESP32, ESP32-S2, and ESP32-S3, ADC2 has a significant limitation: its channels **cannot** be reliably used when Wi-Fi is active. The Wi-Fi driver uses ADC2 for its internal operations. If you need to use ADC while Wi-Fi is enabled, you **must** use ADC1 channels. For ESP32-C3, ESP32-C6, and ESP32-H2, this limitation is less pronounced or ADC2 has fewer general-purpose channels. Always consult the latest ESP-IDF documentation for your specific variant.

---

## `adc_oneshot` driver

Notes on the ESP-IDF driver still to write. #todo
