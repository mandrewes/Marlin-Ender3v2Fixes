# Ender-3 V2 (Creality V4 board) → laser pinout

DRAFT, based on the committed config (`a9921b2065` configed-for-ender3v2-bltouch-newhotend) and `pins_CREALITY_V4.h`. Check the details marked "VERIFY" before powering anything.

## Board diagram

![Creality 4.2.2 laser conversion pinout](creality-v422-laser-pinout.png)

Schematic-style connector layout highlighting **Z-STOP (PA7)** as the laser PWM header. Generated from Marlin `pins_CREALITY_V4.h` + CrealityLovers / TH3D layout references. Endstop SIG/GND/5V left↔right order is marked **verify** on the diagram.


## Current wiring (3D print head, from config)

| Board header | MCU pin | Marlin use | Head wire (photo 2) |
|---|---|---|---|
| HEATER1 (HE0, 24V switched -) | PA1 | HEATER_0 | Thick red pair: heater cartridge |
| TH1 | PC5 | TEMP_0 | White pair: hotend thermistor |
| FAN (FAN0, 24V switched -) | PA0 | Part-cooling fan | 4010 blower (red/black, with yellow/blue alongside: VERIFY) |
| 24V always-on | none | Hotend fan | Probably part of the yellow/blue/red/black bundle: VERIFY |
| BLTouch 5-pin | PB0 servo / PB1 probe | BLTouch (USE_PROBE_FOR_Z_HOMING) | Separate cable |
| HOT BED | PA2 | Bed heater | Bed |
| TB1 | PC4 | Bed thermistor | Bed |
| X/Y/Z endstops | PA5 / PA6 / PA7 | Limit switches | Z endstop not used (homes with the probe) |

The 6-pin flat ribbon in photo 1 isn't in the Marlin config. It's most likely the laser/CNC module's own cable. VERIFY what's printed on the module, especially PWR / GND / PWM(TTL).

## Laser wiring options

Most diode laser modules need **12V or 24V power** plus a **PWM/TTL control signal (0–5V)**. The board's HEATER1 and FAN outputs are **low-side MOSFET switches at 24V**, not logic-level signals, so they shouldn't drive a TTL input directly.

### Option A (recommended): TTL from the BLTouch servo pin
| Laser wire | Connect to | Notes |
|---|---|---|
| +24V (or 12V via buck) | 24V supply / spare 24V terminal | Match the module's rated voltage |
| GND | Supply GND | |
| PWM / TTL | BLTouch connector signal pin (PB0) | 3.3V logic; most 5V TTL modules accept it. VERIFY. |
| GND (signal) | BLTouch connector GND | |

Firmware: `SPINDLE_LASER_PWM_PIN PB0`, disable `BLTOUCH` / probe (not needed for a laser), `EXTRUDERS 0`, `TEMP_SENSOR_0 0`. Note: PB0 PWM on the STM32F1 needs a hardware timer channel: VERIFY that it builds and gives clean PWM.

### Option B: switched power on the FAN output (PA0)
The laser's power + goes to 24V+, and its - goes to the FAN terminal, so the MOSFET switches the whole laser. This only works for modules without a separate TTL input, or with TTL tied high. PWM is limited by `FAN_SOFT_PWM_REQUIRED` (soft PWM, low frequency), so greyscale is poor. Firmware: `SPINDLE_LASER_PWM_PIN PA0`, and the part fan has to be removed or moved.

### Not recommended: HEATER1 (PA1)
This is what the current uncommitted config uses. It's a 24V switched output (not TTL), and the heater code still drives PA1 unless the hotend is disabled.

## Other changes
- Touch sensor replacing a limit switch: VERIFY which axis and which header (X PA5 / Y PA6 / Z PA7), and whether it's NO or NC (the `*_ENDSTOP_HIT_STATE` settings).
- Air assist (optional): spare 24V MOSFET (FAN0 if it's free) with `AIR_ASSIST_PIN`.

## Verified against git history (6 Nov 2026)
- The printer config is commit `a9921b2065` (configed-for-ender3v2-bltouch-newhotend). It used stock `pins_CREALITY_V4.h` with no pin overrides: HEATER_0 PA1, FAN0 PA0, TEMP_0 PC5 (thermistor type 11), BLTouch on PB0/PB1 (dedicated probe pin, `Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN` removed), Z homing by probe, and `FAN_SOFT_PWM` on.
- Later commits only changed the thermistor to the dummy 998 and turned off cold extrusion, endstop interrupts and FT_MOTION. No pins changed.
- The only laser assumption is uncommitted: `SPINDLE_LASER_PWM_PIN PA1` (heater output). It isn't based on any wiring change, so treat it as a guess.
- The pin table above therefore matches the printer wiring.

## Update 6 Nov 2026: keep the BLTouch, laser PWM on the Z-stop header (PA7)
- Boards: Ender-3 V2 shipped with Creality 4.2.2 (TMC2208 or A4988 drivers) and later 4.2.7 (TMC2225). Some runs used a GD32F303 MCU instead of the STM32F103RET6. 4.2.7 needs `BOARD_CREALITY_V427` (its X/Y/Z/E STEP and DIR pins are swapped); the current config uses `BOARD_CREALITY_V4` (4.2.2). VERIFY the silkscreen and MCU marking.
- Recommended laser PWM pin: **PA7, the Z endstop header** (SIG/GND/5V). Z homes with the BLTouch, so that header is free. It has hardware PWM (TIM8_CH1N) with no timer clash. Laser power still comes from the PSU, and the signal is 3.3V (use a level shifter if the module needs 5V).
- Config: `#define Z_STOP_PIN -1` in Configuration.h; `SPINDLE_LASER_PWM_PIN PA7` + `SPINDLE_LASER_USE_PWM` in Configuration_adv.h. A test build in a /tmp copy succeeded.
- Rejected: PA4 (runout, no timer), PA1/PA0 (24V MOSFETs and TIM2 is the temperature timer), PB4 (extruder driver), PC6 (DWIN ribbon).
- Caveat: TIM8_CH1N is a complementary output. If there's no PWM on a scope or LED, fall back to TIM3_CH2 for PA7.

- Confirmed by Michael (6 Nov 2026): the printer firmware (`BOARD_CREALITY_V4`) was the correct board target and ran the printer fine, so keep `BOARD_CREALITY_V4` and the stock V4 pin map.

- Physical reference: `v422-physical-annotated.png` (a real 4.2.2 board photo, annotated). `creality-v422-laser-pinout.png` is only a block diagram, and its connector positions are NOT physically accurate. On the real board the bottom-edge row reads left to right: J1, X, Y, Z (laser PWM), TB, TH, with the BLTouch (G V IN G OUT) above TB/TH. The Z-stop pin order is not silkscreened, so check it with a meter.

> **Correction (2026-11-07):** `v422-blueprint.png` wrongly shows 3-pin X/Y/Z endstop sockets; its pin order is unreliable. Use `v422-blueprint-2pin-corrected.png` / `.svg` (2-pin endstops, Z- contacts both VERIFY, PA7 laser PWM PROPOSED only).
