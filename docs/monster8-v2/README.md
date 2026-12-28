# Ender 3 V2 → MKS Monster8 V2 (Phase 1)

Firmware for `BOARD_MKS_MONSTER8_V2` / PlatformIO env `mks_monster8`.
Laser/CNC-only machine: **no hotend, bed heater, thermistors, or extruder**
(`EXTRUDERS 0`, all `TEMP_SENSOR_* 0`, heater pins `-1`). Probe + XYZ motion
configured; laser PWM available for scope/owner bring-up.

Cloud agents do **not** flash hardware and do **not** move axes or fire a laser.

## Burnie auto levelling, 2026-12-28

Flashed 2026-12-28 (build 17:42:29). Homing and `G29` work. Replaces the Z notes of 2026-12-27 below.

First `G29`: no map saved. Heights depend on the X travel direction: X125 Y110 read -0.09 and -0.08 arriving from the left, +0.13
from the right (one more reading from the right agreed). `G29` zigzags, so every other row was about 0.2 mm off. Likely play in the
X carriage or gantry, or the spring bending; not found yet. That build starts X at 60 (use `G29 L30`); fixed in the source since.

- The spring contact is now Marlin's probe (`NOZZLE_AS_PROBE`, Z- input): `G29` measures 5 x 5 points over X/Y 30 to 190, two
  touches each. Outside that the slope is continued. `M500` saves the mesh; every `G28` turns it on.
- Z offset: `M851 Z-0.9` (default), from the 0.90 saved on the machine as `M206 Z` on 2026-12-28. Leave `M206 Z` at 0 with this
  firmware, or the offset is counted twice in the mesh.
- X max is 180 (was 214, 220): the head jammed at X185 with the new camera arm. Auto levelling probes X 30 to 175.
- Settings version V93: the first boot replaces all saved settings.

## Burnie changes, 2026-12-27 (these replace the Phase 1 details below)

Not yet tested on the machine.

- Branch is now `bugfix-2.1.x`. The firmware Burnie ran before this is commit `d102842820`.
- X: T8 lead screw (8 mm lead), 400 steps/mm, direction inverted, max 60 mm/s, homes at 20 mm/s.
- Z: the 3D Touch burned out. Z homes on the Z- input with the tool touching the base plate at the bed centre,
  then lifts to Z5. No probe, so no G29 or auto levelling.
- `Z_HOME_SENSOR` in `Configuration.h` picks `Z_HOME_PLATE_CONTACT` (closes to ground on touch) or
  `Z_HOME_MICROSWITCH` (normally closed).
- Settings version is V92: the first boot replaces all saved settings with these defaults. Save `M503` output first.

Wiring sheet to print: [burnie-z-contact-wiring.pdf](burnie-z-contact-wiring.pdf). Z- (J34): V empty, G to the base plate,
S to the spring.

Before the first `G28`, with `M119`: `z_min` is open, and TRIGGERED when the spring touches the plate; `x_min` is
TRIGGERED when its switch is pressed by hand. Jog X+ a little and check it moves away from the X switch.

## Build / flash identity

| Item | Value |
| --- | --- |
| Branch | `cursor/monster8-v2-9bdf` |
| Env | `mks_monster8` |
| Output name | `mks_monster8.bin` (PlatformIO rename) |
| Bootloader flash name on SD | copy as `mks_monster8.bin` to the onboard TF card; after a good flash the board renames it to `MKS_MONSTER8.CUR` |
| Version string | `2.1.2.8-MA-M8V2-LASER-2026-11-29` |

## Laser PWM pin / timer

| Role | Pin | Header | Timer / channel | Why |
| --- | --- | --- | --- | --- |
| Laser PWM | **PA0** | FAN2 (J13) | **TIM2_CH1** (first `PinMap_PWM` match in `MARLIN_F4x7Vx`) | Free of the probe; free of STEP/TEMP/TONE/SERVO/SERIAL timers |
| Laser ENA | **PA1** | FAN1 (J12) | GPIO on/off | Spare switched MOSFET; OFF at boot / kill / M5 |
| Probe servo | PA8 | 3D_TOUCH | SERVO0 (libServo on **TIM7**) | Kept for Creality 3D Touch |

Timers already claimed by this board/HAL:

| Timer | Use |
| --- | --- |
| TIM10 | `STEP_TIMER` (`pins_MKS_MONSTER8_common.h`) |
| TIM14 | `TEMP_TIMER` (STM32F4 default) |
| TIM6 | `TIMER_TONE` (`MARLIN_F4x7Vx/variant.h`) |
| TIM7 | `TIMER_SERVO` |
| TIM4 | `TIMER_SERIAL` (`ini/stm32f4.ini` `mks_monster8`) |

**Not used:** PA8 / TIM1_CH1 (best raw timer pin, but it is the probe servo pin).

Both FAN1/FAN2 are **24 V low-side MOSFET** outputs (not TTL). Phase 1 is scope-only with the laser unplugged. TTL laser wiring is a later step.

Safety defaults: `SPEED_POWER_STARTUP 0`, `LASER_SAFETY_TIMEOUT_MS 1000`, stock Marlin Laser Control menu (`menu_spindle_laser.cpp`) with Toggle / Test Pulse. No SCOPE bench forks from the V4.2.2 branch (those disabled heaters).

## Screen setting

Default:

```cpp
#define MKS_MINI_12864_V3   // alias of FYSETC_MINI_12864_2_1
```

One-line switches (comment `MKS_MINI_12864_V3` first):

| Screen | Change |
| --- | --- |
| FYSETC Mini 12864 2.1 (same hardware, alt name) | `#define FYSETC_MINI_12864_2_1` |
| MKS TS35 V2.0 | `#define MKS_TS35_V2_0` and `#define TFT_COLOR_UI` (and usually `#define TOUCH_SCREEN`) |
| Stock Ender DWIN | Not plug-and-play on Monster8 EXP; needs a UART/encoder adapter — see wiring guide §6 |

## Driver currents (TMC2209 UART)

| Axis | RMS mA | Notes |
| --- | --- | --- |
| X | 580 | Stock Ender stepper, conservative |
| Y | 580 | Same |
| Z | 1000 | Dual Z paralleled on Driver2 (split cable into J74) |
| E0 | 650 | Stock extruder |

MKS guidance ≈ motor rated current ÷ 1.41 × 0.8–0.9. Confirm motor labels and adjust with `M906` / EEPROM after first bring-up. UART jumper: one cap, 2nd from left, per driver; DIAG block empty.

## Heaters / extruder

None. `EXTRUDERS 0`, all temperature sensors `0`, `HEATER_0_PIN`/`HEATER_BED_PIN` = `-1`,
thermal runaway for hotend/bed disabled, `PREHEAT_BEFORE_PROBING` off, power-loss recovery off.
`E0_DRIVER_TYPE` commented out (no extruder driver).

## Fans

| Fan | Wiring | Firmware |
| --- | --- | --- |
| FAN0 | Optional part/assist fan on J11 (PA2) | `FAN0_PIN` |
| FAN1 / FAN2 | Laser ENA / PWM | Released to `-1` in `pins_MKS_MONSTER8_V2.h` |

## Probe / leveling

- `BLTOUCH` + `Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN` + `USE_PROBE_FOR_Z_HOMING`
- Control → 3D_TOUCH (PA8); trigger → Z− (PB13)
- `AUTO_BED_LEVELING_BILINEAR`, 5×5, `Z_SAFE_HOMING`, thermal runaway on

## Pin file vs wiring guide

Marlin `pins_MKS_MONSTER8_common.h` / `_V2.h` match the wiring guide connector map for motors, endstops, probe, thermistors, heaters, and FAN0–2. Flagged notes:

1. Wiring guide §7 lists PE11 (EXP1-3) as a TTL PWM candidate — **unavailable** with Mini12864 V3 (that pin is LCD CS/EN).
2. Stock DWIN is **not** supported without an adapter; this build defaults to Mini12864 V3.
3. Fan PWM headers are 24 V MOSFET sinks, not logic TTL (guide §7 / §5).

## Verify before first power-on

Do **not** home, jog, or enable the laser from this document. Checks only:

1. Silkscreen reads Monster8 V2.0; UART caps correct; DIAG empty; I2C EEPROM jumper on.
2. PSU 24 V polarity on J9 (3 = +, 4 = −). No thermistors/heaters fitted.
3. Dual Z split cable into J74 (Driver2); X/Y endstops on J30/J32; probe on 3D_TOUCH + Z− (J34); mechanical Z unplugged.
4. Laser leads taped off until owner wiring/test.
5. After power: rail LEDs, USB or Mini12864 boots, `M115` shows `EXTRUDER_COUNT:0`, no MINTEMP, `M119` by hand, `M122` TMC UART on X/Y/Z.

## Flash (owner only)

1. Build: `pio run -e mks_monster8`
2. Copy `.pio/build/mks_monster8/mks_monster8.bin` to the root of a FAT32 TF card as `mks_monster8.bin`.
3. Insert into the Monster8 onboard TF slot, power on, wait for rename to `MKS_MONSTER8.CUR`.
4. Remove the card when done. Do not use the repo `Makefile` `flash-ender` target.

## Carry-over from V4.2.2 laser work

Kept: `LASER_FEATURE`, 1 kHz HW PWM, off-at-boot/M5/kill, Laser Control LCD menu, safety timeout, startup power 0.
Not carried: Creality PA7/PA1 pin map, heater-disable SCOPE benches, DWIN UI, `EXTRUDERS 0` / dummy thermistors (this Phase 1 keeps the stock hotend and bed).
