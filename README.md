# Flamingo payload hardware

Flamingo uses a camera, laser rangefinder and flight telemetry to locate a colored 16 × 16 m tarp from about 1 km. The MicoAir flight computer handles navigation and motor control. The ESP32-S3 handles sensing and logging.

![Radio stop, battery distribution and payload data paths](electrical.png)

## Emergency shutoff

The ground transmitter sends a stop command to the onboard radio receiver. The receiver connects directly to the MicoAir743v2-AIO-45A flight computer. Its four integrated ESCs must stop driving all four Happymodel EX1404 motors independently of the ESP32 and MAVLink.

**The pack stays connected.** J4 and J10 share raw 4S and ground. The radio command does not isolate the battery or switch off Flamingo. USB can also power Flamingo independently.

The receiver model, supply, port, protocol and switch mapping remain open. With propellers removed, verify the stop command on all four outputs with Flamingo offline. Check link loss, reconnection and rearming separately. Record the results before treating the shutoff as verified.

## System connections

| Path | Connection |
|---|---|
| Propulsion | Removable 4S LiPo → J4 → J10 → AIO battery pads → four ESCs → four motors |
| Payload | J4 → protected branch → U4 buck → U2 source selector → U1 regulator → 3.3 V loads |
| USB | J3 supplies the alternate 5 V input to U2 and data to the ESP32. USB has priority. |
| Navigation | AIO 5 V and ground → M10G-5883. GPS uses UART3 and the compass uses I²C. |
| Telemetry | AIO UART4 ↔ Flamingo 4pinJST1 over MAVLink 2. TX, RX and ground only. |
| Sensing and storage | CN2 camera on dedicated SPI, CN1 laser on UART, J2 microSD on SPI shared with J9 |

## Project files

- [Flamingo board guide](Flamingo/README.md) links the KiCad design, pinouts and assembly files.
- [System requirements and design history](https://docs.google.com/document/d/1cdqUyKePz-l6eYEFGETaG8u6pAQEAK0oNrFR-rfuI20/edit?tab=t.4hjk5892aw) separates current requirements from superseded designs.
- [Payload assembly](PRO-PL27-PAYLOAD-ASSEM.SLDASM) and the other SolidWorks files in this directory describe the mechanical hardware. The electrical diagram covers the documented flight and sensing system. Deployment actuator wiring is unspecified.
