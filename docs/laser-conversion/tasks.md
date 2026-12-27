# Tasks

## Now: laser mode

Focus on getting the laser build right. Router support is parked (see Later).

- [ ] Fix PWM pin clash: `SPINDLE_LASER_PWM_PIN PA1` is the HEATER_0 output, and the temperature ISR still drives it (EXTRUDERS 1 + dummy TEMP_SENSOR_0 998). Disable hotend (`EXTRUDERS 0`, `TEMP_SENSOR_0 0`) or set `HEATER_0_PIN -1`.
- [ ] Confirm laser wiring: garage notes say the cutter is on FAN0 (PA0), but firmware uses PA1. Pick one and match the firmware to the wiring.
- [ ] Review laser config in `Configuration_adv.h`: `CUTTER_POWER_UNIT`, `SPEED_POWER_MIN/MAX/STARTUP`, `LASER_SAFETY_TIMEOUT_MS 1000`, test pulse, PWM frequency.
- [ ] Consider `LASER_POWER_SYNC` / inline power (`M3 I`, `M4 I` dynamic mode) for engraving.
- [ ] Consider `AIR_ASSIST` if an air pump is fitted.
- [ ] Tidy conversion leftovers: PIDTEMP, bed leveling/BLTouch menus, cold-extrusion settings.
- [ ] Commit the current uncommitted laser edits once reviewed.

## Later: runtime laser/router tool mode (option)

Goal: a quick-change head that is either a router or a laser, switchable from the screen without reflashing, with the right menus per mode.

Native Marlin can't do this: `LASER_FEATURE` and `SPINDLE_FEATURE` are mutually exclusive at compile time (`SanityCheck.h`), and cutter menus are fixed at build time. Upstream PR #27614 (laser + spindle as tools) is not merged.

Proposed approach (est. half to one day):
- Keep `LASER_FEATURE` as the compiled cutter.
- Add a one-byte tool mode (Laser/Router) stored in EEPROM (`settings.cpp`, bump EEPROM version), toggled from the cutter menu and/or a small M-code.
- Router mode: menu titled Spindle/Router, hide Test Pulse / Fire Pulse, skip `LASER_SAFETY_TIMEOUT_MS`, use a longer power-up delay, ignore `M4 I` dynamic mode.
- Laser mode: unchanged, all safety features kept.
- Files: `spindle_laser.h/.cpp`, `menu_spindle_laser.cpp`, `settings.cpp`, `gcode/control/M3-M5.cpp`, maybe `Configuration_adv.h`.
- Risks: EEPROM reset on version bump; a wrongly saved mode (laser without timeout is a fire risk).

Lower-effort alternatives considered: router as plain `M3 S`/`M5` on the laser build with `CUSTOM_MENU_MAIN` items, optionally `GCODE_MACROS`. These don't give per-mode menus, and the 1 s safety timeout would still stop an idle router.
