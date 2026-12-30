# Bamex HotEnd-Maintenance-Station

> Language / 语言：**English** | [简体中文](README.md)

## What Is It?

Bamex HotEnd-Maintenance-Station is a standalone hotend workbench that operates independently of a 3D printer. An aluminum clamping plate holds the hotend (heatsink, heater block and nozzle) on a tilted upright chassis, while a dedicated control circuit drives heating and reads temperature. A dual-row red seven-segment display on the front shows the **current measured temperature** and the **target set temperature** at the same time, and four physical buttons below handle adjustment and start/stop.

The idea is straightforward: give a removed hotend a safe, stable position with repeatable temperature control, so messy jobs like nozzle swaps, clog clearing and filament cleanup no longer have to be done in the cramped space inside the printer.

<img src="images/Bamex_HotEnd_Maintenance_Station_0.png" alt="Bamex HotEnd-Maintenance-Station overview" width="500">

---

## Design Choices

The prototype's structural decisions all revolve around one question: how to make a removed hotend as easy as possible to work on.

1. **Tilted front panel + downward-facing nozzle**: The panel leans back slightly for a natural reading angle, while the nozzle points straight down so both hands stay free for a needle, pliers or a pulled filament plug.
2. **Circular metal dish directly below the nozzle**: Residual filament and debris drop straight into the dish, and tools can also approach from underneath — no separate container needed on the desk.
3. **Dedicated black adapter board**: The hotend's heater, thermistor and fan wiring first converge onto two white connectors on the board, then run to the main controller as one bundle. The onboard green LED lights up as soon as power is applied, making wiring and supply status obvious at a glance and avoiding repeated tugging on delicate hotend wires during troubleshooting.
4. **Dual-row display + four clearly labeled buttons**: Measured and target values sit one above the other so temperature changes are immediately visible; the four buttons — `FAN`, `RUN`, `+`, `-` — each have a single job and can be pressed even with filament on your fingers or gloves on.

---

## Specifications

| Item | Prototype Status |
| ---- | ---------------- |
| Chassis | Desktop upright unit, tilted front panel, FDM 3D-printed enclosure |
| Display | Dual-row 3-digit red seven-segment (upper: measured temperature / lower: set temperature) |
| Controls | 4 round tactile buttons, left to right: FAN, RUN, +, - |
| Hotend mount | Aluminum clamping plate + heatsink + 24V cooling fan |
| Fan | 24V, 4010 dual-ball-bearing / 3010 dual-ball-bearing |
| Adapter interface | Black PCB, 2 white connectors + green power indicator LED |
| Compatible hotends | A1 / P1 / X1 / P2 / X2 / H2 series |
| Power input | DC 24V ⎓ 3A, 5.5 × 2.5 mm barrel jack |
| Temperature control | Closed-loop control (algorithm, parameters and temperature range **to be confirmed**) |
| Enclosure material | 3D printed (**PETG**) |

Supported hotends cover the **A1, P1, X1, P2, X2 and H2** series, all connected through the adapter board at the upper right; connector pinouts and mounting adapters for each series are **to be added**.

---

## When to Use It

- **Before swapping a nozzle or filament**: Heat the hotend on its own and pull out residue and carbon buildup, without waiting for the whole printer to cool down and be disassembled.
- **When filament flow seems restricted**: Heat outside the printer and probe with a needle or heat-resistant hex key to tell whether the issue is the nozzle, the heatbreak or the hotend itself.
- **Hardware checks after a failed print**: Verify the heater cartridge and temperature-sensing circuit before reinstalling the hotend, avoiding repeated trial-and-error disassembly of the printer.
- **Routine maintenance**: Finish a clearing session with a cold pull to remove residue from the nozzle bore and restore smooth extrusion.

---

## Chassis Tour

From the front, the unit divides into seven functional areas:

| # | Area | Function |
| - | ---- | -------- |
| ① | Upper-left hotend clamp | Aluminum plate holds the hotend; heatsink, 24V dual-ball-bearing fan and heater block / nozzle below |
| ② | Left black shroud | Covers and guides the side of the hotend (exact function **to be confirmed**) |
| ③ | Upper-right adapter board | Two white sockets take the hotend wiring; green LED indicates power / operating status |
| ④ | Central vertical channel | Cable routing and working clearance, kept away from hot and button areas |
| ⑤ | Lower-left circular opening | Directly beneath the nozzle, for residue, filament plugs and tools to pass through |
| ⑥ | Lower-right display & buttons | Dual-row temperature display with FAN / RUN / + / - buttons |
| ⑦ | Right-side power inlet | DC 5.5 × 2.5 mm jack for a 24V / 3A supply |

---

## Getting Started

### Before Powering On

1. Make sure the hotend is clamped firmly under the aluminum plate, with the nozzle pointing down and clear of the chassis.
2. Connect the heater cartridge, thermistor and fan according to the adapter board's markings / pinout, **with power disconnected**.
3. Use a **24V / 3A** supply (DC 5.5 × 2.5 mm barrel plug), verify polarity and the hotend's rated voltage, then insert the plug.

### First Heating Run

1. Power on: the green indicator lights up and the display enters temperature readout mode.
2. Press `+` / `-` to set the target temperature (lower row).
3. Press `RUN` to start heating and watch the upper row rise smoothly.
4. Once the target is reached and stable, perform clearing or unclogging. Press `RUN` again to stop heating, and let the nozzle cool to a safe temperature before disconnecting power and storing the unit.

### Button Functions

The four buttons below the panel, from left to right:

| Button | Function |
| ------ | -------- |
| `FAN` | Toggle the hotend cooling fan (24V 4010 / 3010 dual-ball-bearing) |
| `RUN` | Start / stop heating |
| `+` | Increase the target temperature |
| `-` | Decrease the target temperature |

> Adjustment step size, long-press behavior, and whether `FAN` switches between automatic and manual modes are **to be confirmed against the firmware**.

### Two Common Maintenance Techniques

**Hot clearing**: Heat to the working temperature of the filament in use and soak briefly. Once residue inside the nozzle has softened, pull it out slowly along the extrusion direction with pliers, then check that extrusion is continuous.

**Cold pull finish**: After clearing, feed in fresh filament and heat until it fills the bore, then cool to the cold-pull range (depends on filament; 90–150°C as a reference, **to be confirmed**) and pull upward at a steady rate so the solidified plug carries out residual contamination. Use the `FAN` key during this stage to start or stop the 24V cooling fan as needed.

---

## Temperature Control & Readout Logic

- **What the two rows mean**: The upper row shows live sampling from the thermistor; the lower row is the user's target. When the two are close and barely fluctuating, temperature control has stabilized.
- **Closed-loop regulation**: The controller adjusts heating power based on the difference between measured and target values to suppress overshoot and oscillation. Switching to a different wattage heater cartridge or hotend usually requires retuning (specific control algorithm **to be confirmed**).
- **Sensor fault handling**: If the thermistor opens or comes loose, the firmware should display a fault indication and cut heating output to prevent dry heating; the exact message and detection logic are **to be confirmed**.
- **Fan strategy**: The `FAN` key controls the 24V 4010 / 3010 dual-ball-bearing cooling fan to assist cooling during cold pulls and maintenance; automatic / manual logic and trigger thresholds are **to be confirmed**.

---

## Safety Guidelines

1. **Disconnect power before plugging or unplugging**: Always connect or disconnect hotend connectors, heater cartridges and thermistors with power off; hot-plugging can damage the adapter board and controller.
2. **Burn prevention**: The nozzle and heater block can stay above 200°C for long periods. Do not touch them, and keep wiring and plastic parts away from hot zones.
3. **Voltage matching**: The unit uses a 24V / 3A DC supply and 24V fans. When attaching different hotend series, still check the ratings of the heater cartridge and harness, and never mix parts with other voltage ratings.
4. **Enclosure heat resistance**: The 3D-printed housing sits close to the hotend. Use heat-resistant material and leave adequate clearance to prevent deformation during prolonged high-temperature operation.
5. **Avoid shorting with metal tools**: When using a needle or hex key, keep clear of heater electrodes and exposed solder pads.
6. **Never leave it unattended**: Stay nearby while heating. Cut power immediately if temperature spikes abnormally, you smell burning, or the display behaves erratically.

---

## Build Your Own

### Printed Parts

| File | Description |
| ---- | ----------- |
| Main enclosure STL / STEP (to be uploaded) | Tilted panel, display window, button cutouts, circular drop hole |
| Hotend clamp & bracket (to be uploaded) | Holds the aluminum plate and cooling fan |
| Side shroud / adapter board mount (to be uploaded) | Side cover for the hotend and adapter board holder |

Include material, layer height, infill and support settings with the models; for parts near the hotend, prefer heat-resistant materials such as PETG or ABS.

### Electronics

| File | Description |
| ---- | ----------- |
| Schematic (to be uploaded) | Controller, temperature sensing, heater and fan drivers, adapter board |
| PCB Gerber (to be uploaded) | Fabrication files for the main board / adapter board |
| BOM (to be uploaded) | Component list and alternatives |
| Wiring table (to be uploaded) | Pin assignments, wire colors and connector pinouts |

### Assembly

Printed-part installation guide: [中文装配教程](Stls/README.md) | [English Assembly Guide](Stls/README_EN.md)

### Firmware & Calibration

- Development environment, board support package and libraries: **to be confirmed**.
- Flashing method (USB / USB-TTL) and firmware repository: **to be confirmed**.
- Calibration advice: verify the room-temperature reading first, compare measured values at several temperature points, adjust the divider parameters or lookup table if needed, and finally tune the control parameters for a fast rise without overshoot and a steady plateau.

---

## FAQ

**Q: The green indicator does not light up after power-on?**
Check the DC plug and polarity first, then measure the supply voltage at the adapter board. If input voltage is present, inspect the fuse / regulator and solder joints.

**Q: A segment is missing or one digit on the display stays dark?**
Usually a cold solder joint on the display header or a loose data line. Reseat the module and reflow the affected pins with power off.

**Q: The panel reports a sensor fault and refuses to heat?**
Typically an open thermistor or loose connector. Measure the thermistor resistance and inspect the adapter board socket pins with power off before trying again.

**Q: The measured temperature fluctuates noticeably?**
Check that the thermistor is tight against the heater block and that wiring is kept away from direct fan airflow; add averaging to the samples or retune the control parameters if needed.

**Q: The fan does not spin or runs irregularly?**
Check the `FAN` button state first, then verify the 24V supply, the 4010 / 3010 fan connector pinout and the driver component; a sticking dual-ball-bearing can also cause noise or stall.

**Q: One button does not respond?**
Check that button's solder joints, pull-up resistor and pin mapping in the firmware (FAN / RUN / + / - from left to right).

---

## Before Publishing

- [ ] MCU model, temperature-sensing scheme, display driver chip and complete pinout
- [ ] `FAN` automatic / manual logic, temperature step size and long-press behavior
- [ ] Adapter pinouts and mounting adapters for A1 / P1 / X1 / P2 / X2 / H2 series
- [ ] Control algorithm, temperature range and calibration procedure
- [ ] Firmware repository, dependencies and flashing instructions
- [ ] 3D-printed STL / STEP files, materials and print settings
- [ ] Schematic, PCB Gerber, BOM and Pick & Place files
- [ ] Assembly photos, multi-angle finished shots and demo video
