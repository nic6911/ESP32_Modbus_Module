# Connecting a Growatt inverter to the ESP32 Modbus module (Rev2)

This guide covers the **Rev2 module** and the Growatt **SPH / SPA** RS485 family.
The first validated target is **SPH3600TL BL-UP** (SPH 3000-6000TL BL/BL-UP,
3.68 kW, single-phase, 2 MPPT).

> **Warning:** the inverter and battery contain hazardous DC and AC voltages.
> Work on the communication compartment only, with the installation isolated
> as required by the manufacturer. If you are not qualified, use the installer.

> **The one thing to know:** the module's RJ45 socket is **not** a Growatt
> pinout and **not** a normal Ethernet pinout. A straight patch cable will
> **not** work. Make the cable in this guide.

> **The module is a Modbus master.** Do not connect it to a bus that already
> has another active master. The Growatt ShineWiFi/ShineLink dongle normally
> uses the USB service port; the RS485-1/485-2 port is for this controller.

> **Do not use the METER/CT port.** It is for the energy meter/CT, not for this
> controller.

## The 30-second version

1. Set the inverter RS485 menu to **VPP**.
2. Use `485-1` if it is free; use `485-2` only if the battery BMS does not
   already use it.
3. Wire Growatt pin 1 (B), pin 2 (GND), pin 5 (A) to the module. If there is no
   response, some SPH units use pin 4 for B instead of pin 1.
4. Power the module from USB-C.
5. Flash `growatt_sph_auto.yaml` for Rev1 or Rev2.
6. Install the Growatt Inverter integration and let Home Assistant discover it.

---

## Find your connection

![Growatt connection decision tree](growatt/img/growatt-decision-tree.svg)

| Your Growatt has... | Use |
|---|---|
| SPH 3-6 kW / SPH TL3 with RS485-1/RS485-2 | [Recipe A](#recipe-a-sph-3-6-kw--sph-tl3) |
| SPA 3-6 kW / SPA TL3 with RS485-1/RS485-2 | [Recipe A](#recipe-a-sph-3-6-kw--sph-tl3), then verify the profile |
| MIN / MOD / MID with SYS COM/RS485 | Different map and pins; confirm the model manual |
| SPF off-grid with USB/RS232 | Not supported by this RS485 module |
| Anything else | Stop. Do not guess. |

> Take a photo of the communication area before changing anything. If the
> labels do not match, use the inverter manual or ask the installer.

---

## What you need

- One **T568B** Cat5/Cat6 patch cable
- RJ45 crimping tool and one new RJ45 plug
- Side cutters and wire strippers
- A multimeter
- A small screwdriver
- A USB-C charger
- The ESP32 Modbus module (Rev2, or Rev1 with the matching YAML)

---

## The module's RJ45

![Module RJ45 pinout](growatt/img/module-rj45-pinout.svg)

| Pin | Function | T568B wire |
|---|---|---|
| 1 | GND | orange/white |
| 2 | GND | orange |
| 3 | B (RS485-) | green/white |
| 4 | not used | blue |
| 5 | not used | blue/white |
| 6 | A (RS485+) | green |
| 7 | +12 V input, not used here | brown/white |
| 8 | +12 V input, not used here | brown |

- Pins 1 and 2 are the same GND. One wire is enough; two is better.
- Pins 7 and 8 are the same +12 V input. **Do not use them for Growatt**;
  power the module with USB-C.
- Pins 4 and 5 are not Modbus. Leave them unconnected.
- The module has an onboard **120 ohm** termination resistor.

> **Pin numbers rule on the Growatt side.** Wire colours in this guide are the T568B colours at the **module plug** only. Do not expect the same colours on an existing Growatt cable, extension, or field wiring; wire the Growatt end by pin number.

---

## The Growatt RJ45

For **SPH 3-6 kW / SPH TL3**, use `485-1` or `485-2`. The manufacturer pin
table for the SPH 3000-6000TL BL-UP and SPH 4000-10000TL3 BH-UP lists:

| Growatt pin | Function |
|---|---|
| 1 | RS485 B |
| 2 | GND |
| 3 | not used |
| 4 | not used on the standard pinout; **some units use pin 4 for B** (see note) |
| 5 | RS485 A |
| 6 | GND (optional; pin 2 is enough) |
| 7 | not used |
| 8 | not used |

> **Check pins 1 vs 4 for B.** The official SPH manual says **pin 1 = B,
> pin 2 = GND, pin 5 = A** for 485-1/485-2. However, some SPH units/revisions
> expose RS485 B on **pin 4** instead of (or in addition to) pin 1, with
> **pin 5 = A** and **pin 2 = GND**. SolarAssistant's SPH notes also say to try
> pins 4 and 5 if pins 1 and 5 give no response, and users have reported B on
> pin 4 with A on pin 5.
>
> **If wiring 1/2/5 gives no response, try B on pin 4 with A on pin 5 and GND
> on pin 2 before assuming a fault.** Verify the GND pin in your unit's manual
> or port label. Do not guess pin 7 as GND unless your manual says so.
>
> **SPH TL3 `485-3`:** prefer `485-1`/`485-2` (pins 1/2/5 above). If you must use
> `485-3`, its pinout differs: SolarAssistant lists pin 3 = A and pin 4 = B.
> Verify GND and the pinout in the Growatt manual for your exact model.

---

## Recipe A: SPH 3-6 kW / SPH TL3

![Growatt RJ45 to module RJ45 crossover](growatt/img/growatt-rj45-crossover.svg)

### Make the cable

1. Cut **one** plug off a T568B patch cable. Keep the other plug for the module.
2. Crimp a new plug on the cut end with only these wires:

| Growatt plug pin | Wire (T568B) | Module pin |
|---|---|---|
| 1 - B | green/white | 3 - B |
| 2 - GND | orange/white or orange | 1 or 2 - GND |
| 5 - A | green | 6 - A |
| 4 - B (alternate on some SPH units) | green/white | 3 - B |
| 3, 6, 7, 8 | cut short and insulate | not connected |

> The wire colour is the one that lands on the **module** pin: the module end
> keeps the original plug. Pin 3 of the module plug is green/white, so that is
> the wire to put in Growatt pin 1 (or pin 4 on units where B is on pin 4).
> Pin 6 is green for A. **The Growatt side is wired by pin number; colours
> there may differ if you use another cable or adapter.**

3. Plug the new end into `485-1` (preferred) or `485-2`.
4. Plug the other end into the module.
5. Power the module with USB-C.

> This is **not** a standard Ethernet cable. A normal patch cable will not work.

**No communication?** Try moving the B wire from Growatt pin 1 to **pin 4**
(keep A on pin 5 and GND on pin 2). Some SPH units use pin 4 for RS485 B. Also
verify the pinout on your unit's port label or manual.

**T568A cable?** Use the T568A colours instead; follow the pin numbers, not the
colours.

### Inverter settings

Use the inverter display:

1. Hold Enter/OK to enter the setup menu.
2. Open **RS485 Seting**.
3. Set **Port: VPP**.
4. Set the COM address to **1** unless another address is required.
5. Leave baud rate at **9600**, 8 data bits, no parity, 1 stop bit.

Do not choose **ShineMaster** for a single inverter: that enables parallel
operation. Do not choose **Meter2** unless that is intentionally used.

### Power and termination

- Power the module with **USB-C**. The Growatt RS485 port does not provide the
  module's 12 V supply.
- Keep GND connected between the inverter and the module.
- Keep the cable short.
- The module has 120 ohm termination. If the bus is long or has multiple nodes,
  follow Growatt's termination guidance.
- Use twisted pair for A/B and avoid ground loops.

---

## Other Growatt families

Wiring is **not identical for every Growatt model**. Confirm against the unit's
manual before making a cable.

| Family | Port | Pins | Notes |
|---|---|---|---|
| SPH 3000-6000TL BL/BL-UP | RS485-1/2 | 1 B, 2 GND, 5 A | VPP mode; some units use 4 B; preferred 485-1 |
| SPH 4000-10000TL3 BH-UP | RS485-1/2 | 1 B, 2 GND, 5 A | VPP mode; some units use 4 B; 3-phase profile |
| SPH TL3 (485-3 port) | RS485-3 | 3 A, 4 B (verify GND) | Different pinout; prefer 485-1/485-2 |
| SPA 3-6 kW / SPA TL3 | RS485-1/2 | 1 B, 2 GND, 5 A | AC-coupled storage; verify profile |
| MIN / MOD / MID TL-X/TL3 | SYS COM/RS485 | 3 A, 4 B (verify GND) | Different register map |
| MIC | RS485 | verify | Different register map |
| SPF off-grid | USB/RS232 | - | Not supported by this module |

If the model is not listed, do not guess. Use the inverter manual and the
register dump action to identify it.

---

## Firmware

- **Rev2 (GPIO3):** `esphome_example_code/rev2/growatt_sph_auto.yaml`
- **Rev1 (GPIO10):** `esphome_example_code/rev1/growatt_sph_auto.yaml`

The YAML uses:

- `9600` baud, 8N1
- Modbus address `1`
- `receive_timeout: 1000ms`
- `inter_frame_delay: 1000000`
- `profile: auto`

---

## First test

1. Flash the module and open the ESPHome log.
2. Look for `Detected sph` and the DTC. An SPH3600 normally reports DTC `3502`.
3. Open the Growatt Inverter integration in Home Assistant.
4. Check that the topology loads and PV, grid, battery and load values match the
   inverter display/ShinePhone.
5. Run **Dump registers** if a value is missing or implausible; attach the log
   to an issue.

---

## Troubleshooting

| Symptom | Check |
|---|---|
| No controller detected | VPP mode, address 1, 9600 8N1, 485-1/485-2, A/B polarity, and **B on pin 1 or pin 4** (some SPH units use pin 4 for B) |
| Some values zero | Register map/firmware difference; run the dump action |
| Battery values missing | Battery/BMS may not expose them; check the battery connection |
| Writes revert | Some firmware requires atomic block writes; Growatt AI mode can also override settings |
| API disconnects | Update the component to `0.1.0-beta.1` or newer; topology chunking is required |
| Bus errors | Termination, cable length, ground, another master on the bus |

---

## Quick-reference card

![Growatt quick-reference card](growatt/img/growatt-cheat-sheet.svg)

## Sources

- Growatt SPH 3000-6000TL BL-UP installation/user manual — pin table for
  485-1/485-2: pin 1 RS485B, pin 2 GND, pin 5 RS485A
  <https://en.growatt.com/upload/file/SPH_3000-6000TL_BL-UP_User_Manual_EN_202512.pdf>
- Growatt SPH 4000-10000TL3 BH-UP user manual — 485-1/485-2 pin table
- Growatt Modbus RTU Protocol V1.20 / V1.39
- Growatt VPP Communication Protocol V2.01+
- SolarAssistant SPH RS485 notes — alternates pins 4/5 for some SPH units:
  <https://solar-assistant.io/help/inverters/growatt/SPH6000TL/rs485>
- SolarAssistant SPH TL3 BH-UP RS485 notes — 485-3 pins 3/4:
  <https://solar-assistant.io/help/inverters/growatt/SPH-TL3-BH-UP/rs485>
- Field reports: some SPH units have A = pin 5 and B = pin 4 (verify against
  the unit manual)
