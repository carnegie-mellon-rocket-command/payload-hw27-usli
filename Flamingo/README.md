# Flamingo PCB

[System diagram and radio shutoff](../README.md) · [Component selection](COMPONENTS.md) · [Pinouts and tests](SCHEMATIC_BUILD_PLAN.md)

Open [flamingo.kicad_pro](flamingo.kicad_pro) in KiCad 10. Start at the [root schematic](flamingo.kicad_sch) to see which sheets are active. The [routed PCB](flamingo.kicad_pcb) defines placement and connector orientation.

## Connector guide

| Reference | Function |
|---|---|
| J4 / J10 | 4S pack input / raw AIO output. F1 protects only the payload branch. |
| 4pinJST1 | Flight telemetry. Pin 1 ground, 2 open, 3 RX, 4 TX. The radio connects to the AIO separately. |
| CN1 / CN2 | STA-M020X UART / Arducam Mega SPI. Both supply 3.3 V. |
| J2 / J3 | microSD / USB-C power and programming |
| J6–J9 | UART recovery, GPIO, I²C and SPI respectively |

## Assembly files

Use the [production BOM](production/bom.csv), [placements](production/positions.csv) and [fabrication archive](production/flamingo.zip) as a set. The older flamingo.csv lists a different D1 and omits C37–C40. Regenerate exports after design changes. Check the harness pin order and assembly options against the actual parts.

KiCad DRC and schematic parity passed on the routed board. Electrical load tests, fit checks and flight controller behavior still need hardware verification.
