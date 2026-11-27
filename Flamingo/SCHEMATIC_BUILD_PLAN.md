# Flamingo schematic build plan

Updated 2026-11-27. This plan records the active netlist and remaining release checks.

## Active hierarchy

Open [flamingo.kicad_sch](flamingo.kicad_sch) for the release hierarchy. It includes the ESP32-S3 core, power, USB programming/JTAG, Arducam Mega SPI camera, microSD, laser UART, flight-controller telemetry UART, diagnostics and GPIO expansion. Power contains input-protection and 4S-to-5 V buck child sheets. Use the [schematic BOM](flamingo.csv) for reference designators, values, footprints and supplier codes.

## Power and decoupling

- 4S battery: 14.8 V nominal, 16.8 V charged. F1 MF-R160, D2 SS34 reverse-polarity diode, D1 P6KE20A TVS and C8 47uF/35 V input bulk.
- J4 is the pack input. J10 is the onboard splitter output and feeds raw 4S and ground to the AIO. On both XT30 connectors, pad 1 is ground and pad 2 is raw 4S. F1 protects the payload branch. Size the J4-to-J10 supply and return copper for the AIO load, and verify the connectors and upstream protection against that load.
- U4 TPS54302, L2 SMDRH105R-100MT 10uH; input C3 10uF plus C6 100nF; output C4/C5 22uF each; BOOT C7 100nF. R18 100k and R11+R12 13.3k set approximately 5.08 V nominal. C18 75pF C0G is across R18, following TI's 5 V/10uH/44uF reference.
- U2 TPS2116 selects USB or buck into SYS_5V. C9/C10 are 4.7uF input capacitors, C11 100uF output. R9/R8 33k/10k set USB priority near 4.3 V.
- U1 TPS62142RGTR supplies 3V3, with L1 SMNR5040-2R2MT 2.2uH. C1 10uF and C16 100nF input; C14 22uF output; C2 3.3nF soft-start; R10 100k PG pull-up. Fixed-output FB, DEF and FSW are grounded; VOS senses 3V3; all ground/EP pads are grounded.
- U5 ESP32-S3-WROOM-1-N16R8 has local C13 100nF and C15 22uF. EN uses R20 10k and C36 1uF.
- SD has C12 100 nF and C17 22 µF locally. J1 laser Vin and J5 camera VCC are on the 3V3 rail. Include the laser, camera, microSD, ESP32 and attached accessories when checking rail headroom and load transients.

Check USB attach inrush and startup current against the intended source, including PC ports used for programming. Check effective capacitance under DC bias for C3, C4/C5 and C11. Check regulator thermal performance and peak rail loads. Measure the protected battery transient at U4 with the actual harness. D1's rated 27.7 V clamp is close to U4's 28 V operating input limit.

## Native USB and recovery

J3 is the single USB-C power/programming/serial/JTAG port. Each CC has its own 5.1k pull-down; paired D+/D- contacts join correctly and shell pads are grounded. Q2 TPD2E2U06DCKR-TP provides data-line ESD protection on the connector side of R23/R24, 22 ohms each. Route these resistors near the MCU; USB D+ reaches U5 pad14/GPIO20 and D- pad13/GPIO19. Keep the differential pair short with continuous ground. No separate USB/UART bridge is required.

Hold BOOT, press/release RESET, then release BOOT for manual download recovery. J6 is a 3.3 V UART0 recovery header; its 3V3 contact is a voltage reference, not permission to power the rail from a programmer.

| J6 pin | Connection |
|---|---|
| 1 | GND |
| 2 | 3V3 reference |
| 3 | DEBUG_TX, GPIO43, MCU output; connect adapter RX |
| 4 | DEBUG_RX, GPIO44, MCU input; connect adapter TX |
| 5 | ESP_EN |
| 6 | ESP_BOOT / GPIO0 |

## Diagnostic LEDs and assembly

LED3 is an always-on 3V3 power indicator through R17=1k. LED2 green heartbeat uses GPIO21 through R16=1k. LED1 red status uses GPIO18 through the user-selected R15=470 ohms. Both status cathodes share Q1 AO3400A drain; source is GND, gate GPIO17 with R14=100k pull-down. Firmware LOW on GPIO17 disables the two status LEDs; initialize GPIO18/21 LOW before enabling. Power indication remains on independently.

R14–R17, R19, R21 and R22 are included in factory PCBA along with the debug LEDs, Q1 and the RESET/BOOT buttons. R15–R17 use 0402 footprints. J6–J9 use 2.54 mm through-hole headers and appear in the schematic BOM with the Assembly field set to `Hand solder`. KiCad excludes those four headers from placement files. Straight and right-angle headers must match the pad pitch, numbering and drill sizes. Reserve clearance for the chosen orientation.

## Peripherals and expansion

| Connector | Numbered contacts on Flamingo |
|---|---|
| J1 laser, 5-contact JST GH footprint | 1 GND, 2 3V3, 3 laser TXD to GPIO39 / ESP32 RX, 4 laser RXD from GPIO38 / ESP32 TX, 5 open |
| J2 microSD | 1 DAT2, 2 CS/GPIO47, 3 MOSI/GPIO41, 4 3V3, 5 SCK/GPIO40, 6 GND, 7 MISO/GPIO42, 8 DAT1, 9 open, 10–13 grounded shell |
| J5 camera, 1×6 header | 1 3V3, 2 GND, 3 SCK/GPIO8, 4 MISO/GPIO9, 5 MOSI/GPIO10, 6 CS/GPIO7 |
| 4pinJST1 AIO telemetry, 4-contact JST SH | 1 GND, 2 open, 3 ESP32 RX/GPIO2, 4 ESP32 TX/GPIO1. Verify the cable maps these to AIO GND, 5 V, TX4 and RX4 respectively. |

Use a pin-for-pin laser harness. The [laser manual](../SAT-M020X%20LRF%20Module.pdf) labels module pin 3 TXD and pin 4 RXD. KiCad names `LASER_RX` and `LASER_TX` from the ESP32's perspective. Test laser startup and ranging at 3.3 V, near the low end of the module's documented 3–5 V input range.

R13 pulls camera CS high. Verify J5 against the Arducam's labeled contacts before connecting the cable. R1–R5 pull up the microSD CMD and DAT0–DAT3 lines.

| Header | Numbered contacts |
|---|---|
| J7, 2x5 GPIO | 1 GND; 2 3V3; 3 GPIO6; 4 GPIO11; 5 GPIO12; 6 GPIO13; 7 GPIO14; 8 GPIO15; 9 GPIO16; 10 GND |
| J8, 1x4 I2C | 1 GND; 2 3V3; 3 SDA/GPIO4; 4 SCL/GPIO5 |
| J9, 1x6 SPI | 1 GND; 2 3V3; 3 SCK/GPIO40; 4 MOSI/GPIO41; 5 MISO/GPIO42; 6 CS/GPIO48 |

R21/R22 (4.7 kΩ) pull SDA/SCL to 3V3. Account for pull-ups on attached modules. R19 (10 kΩ) holds expansion SPI CS high. Initialize the microSD in SPI mode before accessing J9 peripherals, serialize bus access and use a peripheral that releases MISO when deselected. The headers carry 3.3 V logic and are intended for short internal wiring. Reserve PSRAM GPIO35–37 and boot straps. [Espressif SD/SPI sharing guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/sdspi_share.html)

## Schematic review

KiCad 10.0.4 exported 70 components and 70 nets, including intentional no-connects. The BOM matches the active components and footprint assignments. Every connected pin number is present in its assigned footprint. J1 also has mechanical mounting pads.

ERC reported zero open errors or warnings and three existing exclusions. U2 pins 2 and 7 are VOUT pins tied together. U4 VIN receives power through the passive fuse and series diode. The laser-sheet power-input exclusion is for the GND symbol on the shared ground net.

## Remaining release work

- Verify mating orientation and continuity on both UART harnesses.
- Update the PCB from the verified schematic. The current PCB still has the older J1 assignments (pin 2 SYS_5V, pin 3 ESP32 TX, pin 4 ESP32 RX). It also lacks C18, J6–J9 and R20–R24 and still contains R30. Check the affected routing, footprints and placement exclusions after syncing. Regenerate the fabrication and assembly files in `production/`.
- Place module/SD decoupling at their power pins, regulator input loops tightly, feedback away from SW, and ESD adjacent to USB with a short ground return. Preserve the ESP32 antenna keepout.
- Verify connector mating views, polarity, cable strain relief, header orientation clearance, board outline and enclosure fit.
- Bench-test power rails, source switchover, peak-load transients, startup/reset/download, USB enumeration/JTAG, SD/camera/telemetry and LED firmware behavior.
- Check branch fault protection, cable currents and battery undervoltage policy at system level. ERC is not thermal, signal-integrity or hardware qualification.

References: [TPS54302](https://www.ti.com/lit/ds/symlink/tps54302.pdf), [TPS62142](https://www.ti.com/lit/ds/symlink/tps62142.pdf), [TPS2116](https://www.ti.com/lit/ds/symlink/tps2116.pdf). See [components](COMPONENTS.md) for off-board system decisions.
