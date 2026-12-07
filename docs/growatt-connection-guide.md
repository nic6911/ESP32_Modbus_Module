# Connecting a Growatt inverter to the ESP32 Modbus module

This guide covers the **Rev2 module** and the Growatt **SPH / SPA** RS485
family. The first validated target is **SPH3600TL BL-UP** (SPH 3000-6000TL
BL/BL-UP, 3.68 kW, single-phase, 2 MPPT).

> **Warning:** the inverter and battery contain hazardous DC and AC voltages.
> Work on the communication compartment only, with the installation isolated
> as required by the manufacturer. If you are not qualified, use the installer.

> **The module is a Modbus master.** Do not connect it to a bus that already
> has another active master. The Growatt ShineWiFi/ShineLink dongle normally
> uses the USB service port; the RS485-1/485-2 port is for the external
> controller.

> **Do not use the METER/CT port.** It is for the energy meter/CT, not for this
> controller.

## 30-second version

1. Set the inverter RS485 menu to **VPP**.
2. Use `485-1` if it is free; otherwise use `485-2` only if the battery BMS does
   not already use it.
3. Wire Growatt pin 1 (B), pin 2 (GND) and pin 5 (A) to the module.
4. Power the module from USB-C.
5. Flash `growatt_sph_auto.yaml` for Rev1 or Rev2.
6. Install the Growatt Inverter integration and let Home Assistant discover it.

## Ports and settings

On the SPH 3000-6000TL BL-UP, the communication ports are on the underside,
behind the waterproof cover:

| Port | Use |
|---|---|
| USB | ShineWiFi/ShineLink dongle and firmware update; not for this module |
| RS485-1 | Preferred external controller port |
| RS485-2 | Alternative external controller port, also used by some battery BMS connections |
| METER/CT | Energy meter/CT input — do not use |
| CAN | Battery CAN — do not use |

### Inverter settings

Use the inverter display:

1. Hold the Enter/OK button to enter the setup menu.
2. Open **RS485 Seting**.
3. Set **Port: VPP**.
4. Set the COM address to **1** unless another address is required.
5. Leave baud rate at **9600**, 8 data bits, no parity, 1 stop bit.

Do not choose **ShineMaster** for a single inverter: that enables parallel
operation. Do not choose **Meter2** unless that is intentionally used.

Some Growatt firmware labels the menu slightly differently. The target state is
the external-controller/VPP mode with the default address.

## RJ45 pinout

### Growatt SPH 3-6 kW / SPH TL3

The inverter's `485-1` / `485-2` RJ45 socket uses:

| Growatt pin | Function |
|---|---|
| 1 | RS485 B |
| 2 | GND |
| 3 | not used |
| 4 | not used |
| 5 | RS485 A |
| 6 | not used |
| 7 | not used |
| 8 | not used |

> Some older SPH3600 reports mention pins 4/5 instead of 1/5. The manufacturer
> table for the SPH 3000-6000TL BL-UP says **1 = B, 5 = A**. Verify against the
> label/manual for the exact unit. If there is no communication, swap A/B
> first, then check whether the unit uses the older 4/5 pinout.

### Module RJ45

| Module pin | Function | T568B wire |
|---|---|---|
| 1, 2 | GND | orange/white + orange |
| 3 | B (RS485−) | green/white |
| 4, 5 | not used | blue pair |
| 6 | A (RS485+) | green |
| 7, 8 | +12 V input, not used here | brown pair |

The module has an onboard 120 Ω termination resistor.

## Cable for SPH 3-6 kW / SPH TL3

Use a T568B Cat5/Cat6 patch cable. Keep the module plug; cut the inverter end
and crimp a new plug with only the three required wires.

| Growatt end | Wire | Module end |
|---|---|---|
| Pin 1 — B | green/white | Pin 3 — B |
| Pin 2 — GND | orange/white or orange | Pin 1/2 — GND |
| Pin 5 — A | green | Pin 6 — A |
| Pins 3, 4, 6, 7, 8 | cut short and insulate | not connected |

If using a T568A cable, use the T568A colours instead; always follow the pin
numbers, not the colours.

### Power

Power the module with **USB-C**. The Growatt RS485 port does not provide the
module's 12 V supply. Keep GND connected between the inverter and the module.

### Termination and cable length

- Keep the cable short; this is a service/controller connection.
- The module has 120 Ω termination. If the bus is long or has multiple nodes,
  follow Growatt's termination guidance.
- Use twisted pair for A/B and connect the shield/ground as the installation
  requires. Do not create ground loops.

## Other Growatt families

Wiring is **not identical for every Growatt model**. Use this table as a
starting point and confirm against the unit's manual.

| Family | Port | Pins | Notes |
|---|---|---|---|
| SPH 3000-6000TL BL/BL-UP | RS485-1/2 | 1 B, 2 GND, 5 A | VPP mode; preferred 485-1 |
| SPH 4000-10000TL3 BH-UP | RS485-1/2 | 1 B, 2 GND, 5 A | VPP mode; 3-phase profile |
| SPA 3-6 kW / SPA TL3 | RS485-1/2 | 1 B, 2 GND, 5 A | AC-coupled storage; same SPH-family map for several variants |
| MIN / MOD / MID TL-X/TL3 | SYS COM/RS485 | 3 A, 4 B (verify GND) | Different map; confirm the model manual |
| MIC | RS485 | verify | Different map |
| SPF off-grid | USB/RS232 | — | Not supported by this RS485 module |

If the model is not in the list, do not guess. Use the inverter manual and the
register dump action to identify it.

## Firmware

- **Rev2 (GPIO3):** `esphome_example_code/rev2/growatt_sph_auto.yaml`
- **Rev1 (GPIO10):** `esphome_example_code/rev1/growatt_sph_auto.yaml`

The YAML uses:

- `9600` baud, 8N1
- Modbus address `1`
- `receive_timeout: 1000ms`
- `inter_frame_delay: 1000000`
- `profile: auto`

## First test

1. Flash the module and open the ESPHome log.
2. Look for `Detected sph` and the DTC. An SPH3600 normally reports DTC `3502`.
3. Open the Growatt Inverter integration in Home Assistant.
4. Check that the topology loads and that PV, grid, battery and load values
   match the inverter display/ShinePhone.
5. Run **Dump registers** if a value is missing or implausible; attach the log
   to an issue.

## Troubleshooting

| Symptom | Check |
|---|---|
| No controller detected | VPP mode, address 1, 9600 8N1, port 485-1/485-2, A/B polarity |
| Some values zero | Register map/firmware difference; run the dump action |
| Battery values missing | Battery/BMS may not expose them; check the battery connection |
| Writes revert | Some firmware requires atomic block writes; Growatt AI mode can also override settings |
| API disconnects | Update the component to `0.1.0-beta.1` or newer; topology chunking is required |
| Bus errors | Termination, cable length, ground, another master on the bus |

## Sources

- Growatt SPH 3000-6000TL BL-UP installation manual
- Growatt Modbus RTU Protocol V1.20 / V1.39
- Growatt VPP Communication Protocol V2.01+
- SolarAssistant / GridZeno SPH port notes (for cross-checking the physical port)
