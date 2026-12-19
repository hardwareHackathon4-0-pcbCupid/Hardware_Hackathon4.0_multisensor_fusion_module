# Multisensor Fusion Module

KCT Hardware Hackathon 4.0 · Team 42 · one set of hardware, many problem statements.

Two identical lollipop boards (laser, IR sensor, LDR, solar disc, mic, Hall) stand either side of a main body (ESP32-S3, MPU-6050, OLED). Only the orientation and one firmware mode change between problem statements. The firmware streams every channel over WiFi to a dashboard where you pick the mode.

```
 Module 2 (J5)                      Main body                     Module 1 (J4)
  laser 2 ----- beam A ---------------------------------------> solar 1
                                    [reflector plate]
                                          ^   |
  laser 1 ----- beam B ------------------'   '------------------> IR 1 + LDR 1
```

Beam A is a through-beam. Beam B is a reflective path, so the module on J4 can both receive beam A and watch the reflector. The two lollipops are rotated 180 degrees to each other so they face each other.

## How a reading is made

1. Dark frame: lasers off, sample every channel for 20 ms (one 50 Hz mains cycle) and take the mean. This is the ambient light.
2. Lit frame: one laser on, wait 3 ms, sample again.
3. Delta = lit minus dark, so ambient light cancels.
4. Calibrate with the path clear. After that T = Delta / Delta_0 (transmission) and SNR = Delta / noise.

All of this is in `msfm_firmware.ino`. Sampling is about 800 Hz per channel, so laser-flutter signals above roughly 400 Hz are not captured. Use the Hall sensor for fast RPM.

| Mode | Output | Used for |
|---|---|---|
| 0 | T of beam A | self-test |
| 1 | counter on beam A (count below 70%, re-arm above 85%) | PS 9 |
| 2 | beam A minus beam B | PS 8 (proposal) |
| 3 | 1 minus T | PS 8 thickness (proposal) |
| 4 | MPU-6050 vibration RMS | PS 3, 4 |
| 5 | Hall RPM | PS 4, 5 |
| 6 | reflective pulse rate | PS 5 |
| 7 | guard, alarm when either beam drops | spare |
| 8 | laser flutter, peak-to-peak mV on solar 1 | PS 4, 5 |

## Problem statements

Numbering follows https://hack.pcbcupid.com/problem/.

### PS 2 · Intelligent Inventory and Material Traceability

```
 [label] ==> moves under beam B ==> IR/LDR read bar/space pattern
```

- The laser spot on a moving label gives a reflected-light pulse train (bar = dark, space = bright) at the IR and LDR, which firmware times and decodes as a custom 1D code.
- Dark-frame subtraction keeps the pattern readable under factory lighting, and the code ID is sent to the dashboard with a timestamp.
- Existing solution: a handheld laser scanner is a laser plus a photodetector that collects reflected light from the symbol, and its patent notes ambient light adds noise to that signal. [1]
- Limit: commercial scanners sweep the beam with a mirror. Ours is a fixed spot, so the code must move past it at a steady speed.

### PS 3 · Predictive Maintenance for Industrial Machinery

```
 machine --[reflector foil]
              ^  laser 1 / IR+LDR (module)     MPU-6050 on the same mount
```

- A reflector stuck on the machine returns the laser to the IR and LDR, and any vibration modulates the returned intensity, giving a no-contact vibration signal we track against a baseline.
- The MPU-6050 measures the shake of our own mount so it can be subtracted, and temperature drift is logged alongside.
- Existing solution: a low-cost speckle laser vibrometer uses retro-reflective foil to return the beam to a photodiode and detects vibration from the intensity modulation. [2] A student thesis also built a working low-cost laser vibrometer that measures an object's vibration frequency remotely. [3]
- Limit: the mount-compensation step is our design and is untested. The current-sensing channel the statement mentions is not on this hardware.

### PS 4 · Spindle Condition Diagnostics and PS 5 · Drill Bit Wear and Breakage

```
 laser 2 ===beam A===> [ spindle / bit ] ===> solar 1      Hall + magnet -> RPM
```

- Beam A skims the rotating spindle or bit, so each revolution makes a shadow dip on solar 1. The dip period gives RPM, the dip depth gives bit presence, and extra flutter gives vibration.
- The Hall sensor on the chuck gives a clean RPM to normalise against, which addresses the false alarms from speed changes that PS 4 describes. A missing or shortened bit shows as a change in dip depth in the cycle where it happened, so we can log which drill cycle failed (PS 5).
- Existing solution (PS 5): a laser aimed near the drill tip returns a fluctuating signal as the bit rotates, and it verifies the tip after each drilling stroke. [4] A simpler beam-break detector blocks the beam when a full bit is present. [5]
- Limits: the beam-break patent says such detectors wore out because flying debris hit them. [5] The laser patent notes a clogged bit can look like a broken one. [4] We found no spindle-health reference to cite for PS 4, so that part is our proposal.

### PS 9 · Automated Packaging System

```
 item --> |laser 2 ===> solar 1|   count = dips of beam A
          |  reflector (beam B) |   second gate for direction
```

- Each item crossing beam A drops T below 70%, which counts once and re-arms above 85%. Beam B on the reflector is a second gate, so firmware can compare the two gates to reject double counts and detect direction.
- Counts go to the dashboard with timestamps, giving quantity verification and traceability.
- Existing solution: a through-beam photoelectric sensor on a conveyor counts each carton when it breaks the beam and sends the count to the plant control system. [6] Patents also describe using pairs of beams to tell which way an object moves. [7]
- Limit: sorting, sealing and dispensing are not covered, only counting and verification.

## Other statements

| PS | Fit | Note |
|---|---|---|
| 1, 6, 7 | weak | A beam can confirm a part or tool is present. We have no actuators for these, and no source checked. |
| 8 | partial | Measure the sheet edge at two positions along its travel and take skew = atan(dy/dx), with thickness from calibrated T. Our proposal, no source checked. |
| 10 | none | A laser cannot test PCB continuity. |

## Wiring and setup notes

- Only solar 1 reaches the MCU: the net `/Vs2` has no track on the main board. So the module whose solar disc receives beam A must plug into J4 (side 1), and the other module into J5.
- Check the J2 laser header on each lollipop: pin 1 (on/off) has no track and the MCU line reaches pin 2.
- The firmware assumes the ESP32-S3 pin map from the board netlist. If you changed MCU, check the pins in `msfm_firmware.ino`.
- Check that the solar signal stays within ADC range under the direct laser.

## Not yet verified

- All geometry here is untested: beam aim, the reflector return into IR and LDR, and whether the IR sensor responds to the red laser.
- The cause of the 300 to 400 count swing seen earlier (flicker or WiFi) is not measured.
- Fusion weights and thresholds (70%, 85%) are starting values, not tuned.

## Sources

1. Electro-optical reader with improved performance in high intensity ambient light, US 7,128,264. https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7128264
2. Low Cost Laser Vibrometer (speckle vibrometer). https://pherobase.com/?p=123
3. Design of a Low Cost Laser Vibrometer System, Metropolia, 2015. https://www.theseus.fi/handle/10024/89919
4. Laser sensor for detecting the presence of an object in continuous motion (drill bit), US 5,293,048. https://patents.google.com/patent/US5293048
5. Broken bit detector, US 4,340,326. https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4340326
6. Contrinex, long range photoelectric sensor counts shrink-wrapped carton packs. https://www.contrinex.com/de/solution/long-range-photoelectric-sensor-counts-shrink-wrapped-carton-packs-high-volume-packing-operations-6/
7. Counting apparatus and method for a poultry processing plant, US 7,378,642 (describes prior art using beam pairs for direction). https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7378642

License: CERN-OHL-P-2.0
