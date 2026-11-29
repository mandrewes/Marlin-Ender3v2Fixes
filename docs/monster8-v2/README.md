# Ender 3 V2 → MKS Monster8 V2 (Phase 1)

Firmware for `BOARD_MKS_MONSTER8_V2` / PlatformIO env `mks_monster8`.
Phase 1: motors + probe + heaters configured; **laser hardware disconnected**;
oscilloscope on the laser PWM MOSFET output only.

Cloud agents do **not** flash hardware and do **not** move axes or fire a laser.

## Build / flash identity

| Item | Value |
| --- | --- |
| Branch | `cursor/monster8-v2-9bdf` |
| Env | `mks_monster8` |
| Output name | `mks_monster8.bin` (PlatformIO rename) |
| Bootloader flash name on SD | copy as `mks_monster8.bin` to the onboard TF card; after a good flash the board renames it to `MKS_MONSTER8.CUR` |
| Version string | `2.1.2.8-MA-M8V2-2026-11-29` |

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
| Z | 1000 | Dual Z motors paralleled on Driver2 (Z1+Z2) |
| E0 | 650 | Stock extruder |

MKS guidance ≈ motor rated current ÷ 1.41 × 0.8–0.9. Confirm motor labels and adjust with `M906` / EEPROM after first bring-up. UART jumper: one cap, 2nd from left, per driver; DIAG block empty.

## Fans

| Fan | Wiring | Firmware |
| --- | --- | --- |
| Part cooling | FAN0 J11 (PA2), jumper VIN | `FAN0_PIN` |
| Hotend heatsink | Always-on J4, jumper VIN | No MCU pin (hardware always-on) |
| FAN1 / FAN2 | Reserved for laser ENA/PWM | Released to `-1` in `pins_MKS_MONSTER8_V2.h` |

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
2. PSU 24 V polarity on J9 (3 = +, 4 = −); heaters/thermistors on HE0/TH0 and H-BED/TB.
3. Hotend fan on always-on VIN; part fan on FAN0 VIN; laser leads taped off.
4. Probe on 3D_TOUCH + Z− by **position**, not wire colour.
5. After power: five rail LEDs, always-on fans spin, USB enumerates or LCD boots, `M115` / temperatures look sane, `M119` endstops respond to hand presses, `M122` shows TMC UART.

## Flash (owner only)

1. Build: `pio run -e mks_monster8`
2. Copy `.pio/build/mks_monster8/mks_monster8.bin` to the root of a FAT32 TF card as `mks_monster8.bin`.
3. Insert into the Monster8 onboard TF slot, power on, wait for rename to `MKS_MONSTER8.CUR`.
4. Remove the card when done. Do not use the repo `Makefile` `flash-ender` target.

## Carry-over from V4.2.2 laser work

Kept: `LASER_FEATURE`, 1 kHz HW PWM, off-at-boot/M5/kill, Laser Control LCD menu, safety timeout, startup power 0.
Not carried: Creality PA7/PA1 pin map, heater-disable SCOPE benches, DWIN UI, `EXTRUDERS 0` / dummy thermistors (this Phase 1 keeps the stock hotend and bed).
