# Flamingo components and interfaces

Updated 2026-11-27.

Use the [schematic build plan](SCHEMATIC_BUILD_PLAN.md) for the circuit, pinouts and release checks. The [schematic BOM](flamingo.csv) lists the populated designators, footprints and catalog codes. See the [EasyEDA project library](libraries/EasyEDA/README.md) for CAD import instructions.

Flamingo handles camera capture, laser ranging and payload logging for the tarp-detection system. The AIO supplies navigation and flight control. PCB layout and hardware validation remain.

## Current decisions

- **Processor:** ESP32-S3-WROOM-1-N16R8, with 8 MB PSRAM and 16 MB flash.
- **Camera:** Arducam Mega 5MP autofocus, Amazon B0BW7MDVHK, off-board six-wire SPI connection.
- **Flight controller and ESCs:** [MicoAir743v2-AIO-45A](https://store.micoair.com/product/micoair743v2-aio-45a/), with an external M10G-5883 GPS/compass. Replaces the NxtPX4 V2 and separate ESC board.
- **Motors:** four [Happymodel EX1404 2750KV](https://www.happymodel.cn/index.php/2021/01/07/happymodel-ex1404-kv2750-kv3500-kv4800-brushless-motor/) brushless motors. Propellers remain to select; thrust and runtime need validation.
- **Laser** STA-M020X, supplied from Flamingo's 3.3 V rail and configured for 3.3 V UART. See the J1 pinout below.
- **Power** One removable 4S LiPo. J4 accepts the pack and J10 passes raw battery power to the AIO. Flamingo's power circuit derives SYS_5V and 3V3. Charge the pack externally.
- **Images:** capture JPEG and decode sequential blocks into a reusable buffer.
- **Size:** plan around 50 x 80 mm for Flamingo; maximum 50 x 100 mm. This is an allowance, not a completed placement.

## Power

Use a standard **4S LiPo (14.8 V nominal, 16.8 V fully charged)**. The selected AIO accepts 3-6S. Flamingo splits raw battery power on the board between J10 and the protected payload branch. Battery capacity, discharge rating, connectors and runtime must account for all four motors and electronics.

```mermaid
flowchart TD
    B[Removable 4S battery] --> P[J4 battery input]
    P --> J10[J10 raw battery output]
    J10 --> FC[MicoAir743v2-AIO-45A]
    FC --> M[Four EX1404 2750KV motors]
    FC --> GPS[External GPS and compass]
    FC -. UART and ground .-> E
    P --> FIN[Flamingo input protection]
    FIN --> V5[Onboard 4S-to-5 V buck regulator]
    V5 --> S[Power selector - USB preferred - SYS_5V]
    U[USB 5 V] --> S
    S --> V3[Flamingo 3.3 V regulator]
    V3 --> E[ESP32 and microSD]
    V3 --> C[Arducam Mega camera]
    V3 --> L[Laser]
```

All boards share ground. The AIO supply and return currents cross the J4-to-J10 board path. The AIO drives the motors and supplies its own accessories. Flamingo's separate regulator branch supplies the payload.

| Power item | Plan |
|---|---|
| Battery and charging | Removable standard 4S pack and a compatible external 4S balance charger. No charger on Flamingo. |
| Flight controller and motors | 4S branch to AIO VBAT/GND; its four ESC channels drive the motors. The AIO 5 V / 2 A output supplies suitable FC peripherals. No separate ESC board is needed. |
| Flamingo input | Raw 4S/GND enters at J4. The onboard split feeds J10 directly and feeds the payload buck through its input protection. Size the J4-to-J10 path for the AIO and motor load. |
| Main 3.3 V rail | U1 powers the ESP32, microSD, camera, laser and expansion headers. |
| Camera rails and logic | The Arducam breakout handles sensor supplies. J5 provides regulated 3.3 V and SPI. |
| Laser rail | J1 Vin is on 3V3. Verify laser startup and ranging at that voltage under peak load. |
| USB power | U2 selects USB_5V or BUCK_5V with reverse-current blocking to produce SYS_5V for U1. Check the intended USB source's current and inrush limits. The AIO receives raw battery power from J10. |
| Protection | F1, D2 and D1 protect the payload branch. Verify upstream protection and pack low-voltage handling with the actual pack and loads. |

The downstream regulator is U1 TPS62142RGTR, fixed 3.3 V, supplied from SYS_5V. The battery converter is U4 TPS54302DDCR. See the build plan for implemented support parts and release checks.

Sources include the [AIO manual](https://micoair.com/en/docs/flight-controller/micoair743-aio-series/micoair743v2-aio-45a-manual), [motor specifications](https://www.happymodel.cn/index.php/2021/01/07/happymodel-ex1404-kv2750-kv3500-kv4800-brushless-motor/) and [laser manual](../SAT-M020X%20LRF%20Module.pdf).

### Onboard battery splitter

Connect the battery's main discharge lead to J4. Connect J10 to the AIO's battery pads. J4 and J10 share raw battery positive and ground. The payload protection and buck tap off the same input.

```text
Battery -> J4 -> J10 -> AIO battery pads
             -> F1 and D2 -> Flamingo buck
```

Verify mating genders and polarity. Rate J4 for the combined load and J10 and its board path for the full AIO load. F1 protects the payload branch. Account for payload current separately when estimating total battery consumption from the AIO current sensor.

### 4S input protection

The active payload protection circuit uses F1, D2, D1 and C8. Confirm the assembly method for the through-hole protection parts when preparing the order.

| Function | Part / specification | JLCPCB / LCSC | Assembly plan |
|---|---|---|---|
| F1 resettable fuse | Bourns MF-R160, 30 V, 1.6 A hold / 3.2 A trip at 23 °C | [C208483](https://jlcpcb.com/partdetail/C208483) | Radial through-hole |
| D2 reverse-polarity diode | MDD SS34, 40 V, 3 A, SMA/DO-214AC | [C8678](https://jlcpcb.com/partdetail/C8678) | SMD |
| D1 surge suppressor | SMC P6KE20A, unidirectional, 17.1 V standoff, 27.7 V rated clamp, DO-15 | [C499762](https://jlcpcb.com/partdetail/C499762) | Axial through-hole |
| C8 input bulk capacitor | Honor RVT1V470M0605, 47 µF / 35 V | [C3344](https://www.lcsc.com/product-detail/C3344.html) | Polarized SMD |

```text
XT30 positive -> MF-R160 -> SS34 -> VBAT_PROT -> TPS54302 VIN
                                      |-> P6KE20A -> GND
                                      |-> 47 uF / 35 V -> GND
XT30 negative --------------------------> GND
```

The D2 and D1 cathodes and C8 positive terminal connect to VBAT_PROT. C8 supplements the ceramic input capacitors C3 and C6 at U4.

**Assembly:** the active schematic is the assembly source. J6-J9 are manual headers; debug electronics remain PCBA. Recheck supplier assembly availability before ordering.

**DigiKey purchasing links for the through-hole protection parts**

| Function | Exact part link | Purchasing note |
|---|---|---|
| Resettable fuse | [Bourns MF-R160](https://www.digikey.com/en/products/detail/bourns-inc/MF-R160/259972) | Exact BOM part; listed in stock when checked 2026-11-14. |
| TVS | [SMC P6KE20A](https://www.digikey.com/en/products/detail/smc-diode-solutions/P6KE20A/5993387) | Exact BOM manufacturer/part, but not normally stocked at DigiKey. [Littelfuse P6KE20A](https://www.digikey.com/en/products/detail/littelfuse-inc/P6KE20A/285930) was listed in stock in single quantities; alternate manufacturer, same listed 17.1 V standoff / 27.7 V clamp and DO-15 family. Confirm its dimensions and transient ratings before substitution. |

**Tradeoff and remaining work:** the SS34 drops some voltage and dissipates heat (for example, 0.5 A x 0.4 V = 0.2 W). Finalize battery-side load current, PTC temperature derating, diode cooling and TVS/layout behavior. The PTC has a 40 A maximum fault-current rating and is not automatically a substitute for a properly rated fuse near the LiPo in Flamingo's branch. The TVS's rated clamp is not a guarantee that every transient stays below the buck's limit. This circuit does not provide battery undervoltage cutoff or controlled inrush; those remain separate design decisions.

**Do not use the earlier quoted C-number substitutions:** C369156 is a 160 mA-hold PTC, C70072 is a 350 mA/16 V PTC, C8056 is a 3.3 V zener, C72482 is a 10 uF/100 V capacitor, and C134738 is a 470 uF/6.3 V capacitor. They do not match the originally quoted descriptions. SMAJ22A is not an interchangeable TVS choice: its rated clamp is about 35.5 V, above the TPS54302's 30 V absolute maximum input.

References: [Bourns MF-R datasheet](https://www.bourns.com/docs/product-datasheets/mfr.pdf), [SS34 listing and specifications](https://jlcpcb.com/partdetail/C8678), [SMC P6KE20A specifications](https://www.lcsc.com/product-detail/C499762.html), and [TPS54302 limits](https://www.ti.com/lit/ds/symlink/tps54302.pdf).

## Components

JLC links identify catalog entries. Recheck stock, price and assembly eligibility before ordering; earlier stock checks are not current guarantees.

| Function | Part / source | Status and notes |
|---|---|---|
| ESP32 module | ESP32-S3-WROOM-1-N16R8 - [C2913202](https://jlcpcb.com/partdetail/C2913202) | U5, 8 MB octal PSRAM and 16 MB flash. 3.3 V supply, onboard antenna and 40 MHz crystal. Uses the project EasyEDA footprint. |
| Flight controller + ESCs | [MicoAir743v2-AIO-45A](https://store.micoair.com/product/micoair743v2-aio-45a/) | Selected. H743, dual BMI088/BMI270 IMUs, SPL06 barometer, microSD; four 45 A AM32 ESCs (cooling dependent). Listed $74.99 before shipping/tax on 2026-11-14; stock/delivery not confirmed. ArduPilot/PX4; no onboard GPS/compass. |
| Motors | Four [Happymodel EX1404 2750KV](https://www.happymodel.cn/index.php/2021/01/07/happymodel-ex1404-kv2750-kv3500-kv4800-brushless-motor/) | Selected 4S brushless motors; three phase wires per motor connect to its AIO ESC channel. Props and total vehicle thrust remain unvalidated. |
| GPS/compass | [MicoAir M10G-5883](https://store.micoair.com/product/m9-m10-gps-module/) | Retained: 5 V module with UBX UART GPS and QMC5883L I2C compass. Connect to AIO UART3 / GPS1 (ArduPilot SERIAL3) plus I2C. See wiring below; Flamingo gets navigation over telemetry. |
| Camera | Arducam Mega 5MP autofocus B0BW7MDVHK | Dedicated SPI GPIO7-10, off-board |
| Camera connector / supplies | J5 1x6 2.54mm, 3V3/GND, R13 | Connect by module labels |
| Laser | STA-M020X per supplied manual | External module on J1, a 5-position JST GH carrier footprint. Verify module-side connector and harness. About 14 g, diameter 23 x 47 mm. |
| microSD socket | XUNPU TF-115-BCP9 - [C720505](https://jlcpcb.com/partdetail/Xunpu-TF_115BCP9/C720505) | Placed as J2, 3.3 V SPI. `EasyEDA:TF-SMD_TF-115-BCP9`; R1-R5 are five 10k pull-ups, 0805 / C17414. CD pin 9 intentionally unused; VSS and shell contacts grounded. Local C12/C17 decoupling and parent-sheet SPI connections are implemented. |
| USB-C | DEALON USB-TYPE-C-017 - [C2927037](https://jlcpcb.com/partdetail/DEALON-USB_TYPE_C017/C2927037) | Placed on USB programming / JTAG sheet; right-angle SMT, 16 contacts. Assigned footprint `EasyEDA:USB-TYPE-C-SMD_C9900008089` must be checked against this exact MPN. CC pull-downs, paired data contacts, grounded shell, Q2 data ESD and R23/R24 series resistors are implemented. Qualified 5 V USB source required; see power limits in the build plan. |
| USB ESD | TECH PUBLIC TPD2E2U06DCKR-TP, C5350871 | Implemented as Q2 on the connector side of 22-ohm R23/R24. |
| Battery splitter | J4 pack input and J10 raw 4S output, both XT30 | Verify mating genders, polarity and current ratings for the onboard power path. |
| Onboard 5 V buck | TPS54302DDCR - [C311983](https://jlcpcb.com/partdetail/C311983) | Placed in `schematics/schematics/buck4S_5V.kicad_sch` with the implemented 10uH/44uF support circuit and 75pF feedforward capacitor; bench validation remains. 4.5-28 V input, up to 3 A. Prior positive JLC stock check; recheck before ordering. |
| Main 3.3 V regulator | TPS62142RGTR, C129331 | U1, fixed 3.3 V from SYS_5V; 2.2uH L1, input/output decoupling, 3.3nF soft-start and PG pull-up implemented. |
| USB/buck power selector | TPS2116DRLR - [C3235557](https://jlcpcb.com/partdetail/C3235557) | Placed as U2: USB_5V to VIN1, Buck_5V to VIN2, MODE to VIN1; PR1 divider drawn with intended 33k/10k values. Both outputs join global `SYS_5V`. Local mux capacitors C9-C11 are implemented. USB input must be qualified 5 V; budget source current and inrush before hardware release. |
| Battery connectors | XT30PW-M30.G.Y, [C431092](https://jlcpcb.com/partdetail/C431092) | J4 and J10 are right-angle through-hole parts using `EasyEDA:CONN-TH_XT30PW-M`. Confirm harness polarity and mating genders. |

## GPS compatibility and wiring

**Keep MicoAir M10G-5883.** Its documented interfaces match the AIO: UART3/GPS1 and I2C1, powered from AIO 5 V. The ArduPilot MicoAir743v2 target explicitly probes external QMC5883L compasses. This verifies documented interface/driver compatibility; hardware operation and the received cable remain untested.

| GPS signal | Connect to AIO |
|---|---|
| 5V | 5 V GPS supply; never raw 4S or 12 V |
| GND | GND |
| Tx | RX3 |
| Rx | TX3 |
| SCL | SCL |
| SDA | SDA |

The GPS uses an SH1.0-6P connector. Compare both manufacturer's diagrams and verify every cable contact; six contacts alone do not guarantee matching wire order. Keep the GPS/compass away from motor wiring. Confirm GPS fix and compass detection/calibration after assembly. UART4 remains available for Flamingo.

Sources: [GPS manual](https://micoair.com/en/docs/gps-rtk/gps), [GPS connector diagram](https://micoair.com/api/media/file/docs/2026/10/m10g-5883-b5436efbc2.webp), [AIO connector diagram](https://micoair.com/api/media/file/docs/2026/10/micoair743v2-aio-ports-cdd4b57446.webp), and [ArduPilot hardware definition](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_HAL_ChibiOS/hwdef/MicoAir743v2/hwdef.dat).

## Laser interface

The [module manual](../SAT-M020X%20LRF%20Module.pdf), pp. 2–3 and 7–9, identifies the model as **STA-M020X**.

| Property | Datasheet value / design implication |
|---|---|
| Power | Manual specifies 3–5 V input and recommends 5 V. J1 uses 3V3. Verify startup and measurement current from the actual module, including rail droop. |
| Serial logic | TTL UART, factory I/O voltage 3.3 V, configurable. Verify the received module's setting before connecting directly to the ESP32. |
| Defaults | 19200 baud, slave address `0x10`, automatic result output after ranging. Confirm serial framing and actual settings on the received unit. |
| Range / rate | 5 m minimum; advertised 2000 m for buildings and 1500 m for trees; 1-3 Hz. Tarp range in daylight still needs testing. |
| Accuracy | Manual claims +/-1 m; 0.1 m data steps are resolution, not 0.1 m accuracy. |

J1 uses a 5-position JST GH BM05B-GHS-TBT footprint. Use a pin-for-pin harness. The schematic net names describe the ESP32's RX and TX.

| Module contact | Signal | Current board contact |
|---|---|---|
| 1 | GND | J1.1, GND |
| 2 | Vin | J1.2, 3V3 |
| 3 | TXD | J1.3, GPIO39 / ESP32 RX |
| 4 | RXD | J1.4, GPIO38 / ESP32 TX |
| 5 | ENO, reserved | J1.5, open |

Verify connector pitch, pin-1 orientation and harness continuity.

Protocol starting point: frames are `SlaveID + command + parameters + checksum`. The checksum is the negative sum of command/parameter bytes modulo 256; exclude SlaveID. Verified manual examples: communication test `10 C0 40`; continuous ranging in meters `10 83 40 3D`. Check result validity, unit and resolution bits before interpreting distance. Some manual examples/labels contain inconsistencies; test parsing against the actual module.

## Camera and image processing


Selected camera is the [Arducam Mega 5MP autofocus, B0BW7MDVHK](https://www.amazon.com/dp/B0BW7MDVHK).

### Wiring

J5 is a standard 1x6 2.54mm host header. Use a short detachable six-wire cable and connect to the camera's printed labels. Host pin numbers below do not establish the physical camera connector order; verify the supplied cable/module before power.

| J5 host pin | Net | Camera label | ESP32 GPIO |
|---|---|---|---|
| 1 | 3V3 | VCC | - |
| 2 | GND | GND | - |
| 3 | CAM_SCK | SCK | 8 |
| 4 | CAM_MISO | MISO | 9 |
| 5 | CAM_MOSI | MOSI | 10 |
| 6 | CAM_CS | CS | 7 |

Dedicated SPI keeps camera traffic separate from the SD bus. R13 (10 kΩ) pulls CS to 3V3 at startup. The breakout provides its own decoupling.

### Firmware and verification

Use the Arducam Mega SDK in SPI mode 0. Start slowly and validate operation up to 8 MHz. Observe the SDK's CS timing and burst-read dummy-byte rules. Test identity, JPEG capture and autofocus. Store compressed JPEG in PSRAM or stream and decode blocks into a reusable buffer. A full 5 MP RGB565 image exceeds 8 MiB.

Check total 3.3 V current during autofocus, SD writes and ESP32 activity. Secure the cable with strain relief. Verify capture and transfer latency on hardware. The four SPI signals use hierarchical connections, and J5 uses the global 3V3 and GND nets.

### Sources

- [Arducam Mega5MP](https://docs.arducam.com/Arduino-SPI-camera/MEGA-SPI/MEGA-5MP/)
- [3.3V wiring examples](https://docs.arducam.com/Arduino-SPI-camera/MEGA-SPI/MEGA-Quick-Start-Guide/)
- [Manufacturer SPI application note](https://cdn.arducam.com/downloads/datasheet/Arducam_MEGA_SPI_Camera_Application_Note.pdf)

## GPIO allocation

| Interface | GPIOs / notes |
|---|---|
| Camera SPI | GPIO7 CS, GPIO8 SCK, GPIO9 MISO, GPIO10 MOSI |
| USB Serial/JTAG | 19 D-, 20 D+ |
| FC telemetry | 1 TX -> AIO UART4 RX; 2 RX <- UART4 TX; common ground. PX4 TELEM2 / ArduPilot SERIAL4. |
| Laser UART | GPIO38 TX and GPIO39 RX. Use the J1 harness map above. |
| Shared SPI | 40 SCLK, 41 MOSI, 42 MISO |
| microSD CS | GPIO47, pulled high by R2 |
| Expansion SPI CS | GPIO48 on J9, pulled high by R19 |
| GPIO header J7 | GPIO6 and GPIO11–16 |
| I²C header J8 | GPIO4 SDA and GPIO5 SCL, pulled high by R21/R22 |
| Diagnostics | GPIO17 LED enable, GPIO18 status, GPIO21 heartbeat |
| UART0 recovery J6 | GPIO43 TX, GPIO44 RX, EN and GPIO0 BOOT |
| Other strapping pins | GPIO3, GPIO45 and GPIO46 open |
| PSRAM | GPIO35–37 reserved by the N16R8 module |

GPIO47/48 use 3.3 V logic on N16R8. Use native USB JTAG. Initialize SD in SPI mode before accessing J9 peripherals and verify that devices release MISO when deselected. [SD/SPI sharing guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/sdspi_share.html)

## Flight-controller link

### AIO UART4 socket wiring and power

Use AIO UART4 with non-inverted 3.3 V UART. J10 powers the AIO at its main battery input. The telemetry cable carries TX, RX and a dedicated ground return. The AIO's regulated 5 V position ends at the open Flamingo pad.

In ArduPilot, configure `SERIAL4` for MAVLink 2 (`SERIAL4_PROTOCOL = 2`), initially at 115200 baud, 8N1. PX4 maps UART4 to TELEM2.

Keep GPS on **AIO UART3 / GPS1 (ArduPilot SERIAL3)**, with compass on external I2C. Firmware targets: `MicoAir743v2` for ArduPilot; `micoair_h743-v2` for PX4. Select the exact v2 target rather than the older similarly named AIO target. Request position, attitude, GNSS quality, health and timestamps using `GLOBAL_POSITION_INT`, `ATTITUDE` or `ATTITUDE_QUATERNION`, `GPS_RAW_INT`, `HEARTBEAT`, `SYS_STATUS` and appropriate time-sync messages. Use `MAV_CMD_SET_MESSAGE_INTERVAL` and measure actual delivered rates. Reject stale or invalid navigation data.

GPS/barometric altitude is not automatically height above terrain; laser distance is along its beam. Locating the tarp also needs camera calibration, mounting alignment, attitude, geometry and synchronized measurements. Validate the vehicle-specific ArduPilot build and features; board support alone does not establish suitability for rocket ascent or deployment.

References: [AIO manual and port mapping](https://micoair.com/en/docs/flight-controller/micoair743-aio-series/micoair743v2-aio-45a-manual), [official ArduCopter firmware](https://firmware.ardupilot.org/Copter/stable/MicoAir743v2/), [GPS manual](https://micoair.com/en/docs/gps-rtk/gps), [ArduPilot serial configuration](https://ardupilot.org/copter/docs/common-serial-options.html), [message requests](https://ardupilot.org/dev/docs/mavlink-requesting-data.html).

### Four-contact UART4 connector and cable selection

| Item | Selection |
|---|---|
| Flamingo PCB socket | JST **SM04B-SRSS-TB(LF)(SN)**, four contacts, 1.0mm pitch, right-angle SMT; [JLC C160404](https://jlcpcb.com/partdetail/JST-SM04B_SRSS_TB_LF_SN/C160404), Extended, Economic/Standard SMT assembly |
| KiCad reference | `4pinJST1` |
| KiCad footprint | `EasyEDA:CONN-SMD_4P-P1.00_SM04B-SRSS-TB-LF-SN` |
| Cable | Included 150 mm SH1.0-4P lead. Inspect the Flamingo-end termination and verify continuity against the table below. |
| Plug housing if making a harness | JST SHR-04V-S family, with matching SH crimp contacts sized for the chosen wire; a finished cable avoids hand-crimping tiny contacts |

| Flamingo pad | Flamingo signal | AIO UART4 contact |
|---|---|---|
| 1 | GND | GND |
| 2 | Open | 5 V position |
| 3 | GPIO2 RX / FC_UART_RX | TX4 |
| 4 | GPIO1 TX / FC_UART_TX | RX4 |

Verify the pin-1 views at both ends of the actual lead. Label the connector UART and provide cable restraint for the JST-SH friction-fit housing.

Sources include the [JST SH family](https://www.jst-mfg.com/product/index.php?lang=en&series=231) and [AIO manual](https://micoair.com/en/docs/flight-controller/micoair743-aio-series/micoair743v2-aio-45a-manual).


Key design references: [S3 module datasheet](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf), [S3 hardware guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/index.html), [USB Serial/JTAG](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/usb-serial-jtag-console.html), [antenna layout](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html).

## Diagnostics and expansion

LED3 indicates 3V3 power. GPIO17 enables the LED1/LED2 current return through Q1. GPIO21 drives heartbeat and GPIO18 drives status. R15 is 470 Ω and R16/R17 are 1 kΩ. Debug resistors, LEDs, Q1 and the buttons remain in factory PCBA. J6–J9 are marked for hand soldering and excluded from placement exports.

J6 provides UART0 GPIO43/44, EN, BOOT, GND and 3V3 reference. J7 exposes seven general GPIOs, J8 I2C with 4.7k pull-ups, and J9 shared SD SPI with independent GPIO48 CS and 10k pull-up. See the [implemented circuit and pinouts](SCHEMATIC_BUILD_PLAN.md) for numbered contacts, firmware behavior and release checks.
