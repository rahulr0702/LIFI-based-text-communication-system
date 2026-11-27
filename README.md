# ESP32 Li-Fi Text Communication System

Sends text over a beam of visible light between two ESP32 boards. It's a hands-on demonstration of an optical wireless link: electrical→optical conversion, free-space propagation, optical→electrical conversion and digital decoding.

> **Status: working educational prototype.** Text transmission has been demonstrated. Maximum range, bit-error rate and repeatability have **not yet been measured**. This is not an IEEE 802.11bb / standards-compliant Li-Fi implementation.

## How it works
```
Browser ──► TX ESP32 (web dashboard) ──► laser module (on-off keying, GPIO23)
                                              │  free space
                                              ▼
LCD 16x2 (I2C) ◄── RX ESP32 (ADC, GPIO4) ◄── LM358 transimpedance amp ◄── photodiode
```
1. **Transmitter:** the ESP32 hosts a web page where you type a message. Each byte is sent serially by switching the laser on and off (OOK) at a deliberately low bit rate, so the signal is easy to observe and debug.
2. **Framing:** each frame has a preamble/synchronisation byte, the message bytes and an **XOR checksum**.
3. **Receiver:** a photodiode feeds an **LM358 transimpedance stage**, which converts photocurrent to voltage. The receiving ESP32 samples it, finds the sync byte, rebuilds the bytes and checks the checksum.
4. **Display:** the decoded text appears on a 16×2 I2C LCD (SDA GPIO21, SCL GPIO22).

## Hardware
| Part | Role |
|---|---|
| 2 × ESP32 dev boards | TX and RX processing |
| Laser / visible-light module | Optical transmitter |
| Photodiode | Optical receiver |
| LM358P op-amp | Transimpedance amplifier |
| 16×2 LCD with I2C backpack | Message display |

Photos: [transmitter circuit](lifi%20transmitter%20circuit.jpeg) · [setup](optoelectronics_lifi.jpeg)

## Documentation
The full design report covers the theory, circuit, framing and the planned test procedure: [`ESP32_LiFi_Text_Communication_Project_Report.docx`](ESP32_LiFi_Text_Communication_Project_Report.docx)

## Next steps
- [ ] Add the TX and RX firmware to `firmware/`
- [ ] Measure range against ambient light, and bit-error rate against bit rate
- [ ] Add a scope capture of the TIA output

## Author
Rahul Ramachandran: B.E. Electronics & Communication Engineering, Saveetha University
