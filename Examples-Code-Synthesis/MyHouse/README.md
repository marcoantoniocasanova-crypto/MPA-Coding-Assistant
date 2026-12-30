# lighting - automatic lighting control

MPA project that automatically controls the lamps of a house with 4 rooms
(`bathroom`, `kitchen`, `bedroom`, `living_room`) based on sound sensors.

## Behavior (each room independently)

The function diagram `Lighting: Room Control` (`proj/main.fc`) runs a control loop for one room;
`[[MAIN]]` iterates over the `room_lighting` instances and creates one parallel branch (Fork) per room.
On every cycle (read period):

1. **Turn on:** noise above the room's threshold and lamp off -> writes `true` to `turn_on` and starts
   the countdown.
2. **Turn off:** 20 s in a row without noise above the threshold and lamp on -> writes `true` to
   `turn_off`.
3. **No repeated commands:** `on` is read (method `lamp:is_on`) before any command; a lamp that is on is
   never turned on again and one that is off is never turned off again.
4. **Restart the timer:** noise above the threshold with the lamp already on only restarts the countdown
   (logged once per noise episode, no command).
5. **Lamp turned on externally:** lamp on with no countdown running (e.g. turned on manually) -> starts the
   countdown instead of turning it off immediately.
6. **Parameters in the plant:** turn-off time and read period are attributes of `room_lighting`
   in `proj/house.pc`, not constants in the logic.

Every command and countdown event is written to the log (`--logflags m`) with a timestamp.

## Points (tags)

| Equipment | Point | Type | Access | Meaning |
| :-- | :-- | :-- | :-- | :-- |
| Lamp | `<room>.lamp.on` | BOOLEAN | read | state: on / off |
| | `<room>.lamp.turn_on` | BOOLEAN | write | write `true` to turn on |
| | `<room>.lamp.turn_off` | BOOLEAN | write | write `true` to turn off |
| Sound sensor | `<room>.sound_sensor` | REAL | read | noise level |

## Parameters (`proj/house.pc`)

| Parameter | Where | Value |
| :-- | :-- | :-- |
| Sensor threshold | `sound_sensor.threshold` | `bathroom` 5, `kitchen` 5, `bedroom` 15, `living_room` 15 |
| Turn-off time | `room_lighting.t_off_s` | 20 s |
| Read period | `room_lighting.t_cycle_s` | 0.5 s |

The HMI sends noise 10 when the mouse enters a room and 30 on click: hovering turns on the bathroom
and the kitchen (threshold 5); the bedroom and the living room (threshold 15) need a click.

## Files

| File | Content |
| :-- | :-- |
| `proj/lighting.mpam` | classes `lamp`, `sound_sensor`, `room_lighting` (reuses `timer`, `esperar` = wait, `obter_tempo` = get_time from `lib-time-1_2.mpam`) |
| `proj/house.pc` | plant: 4 rooms (`LAMP-*`, `SND-*`, `TMR-*`, `ROOM-*`) and the points above |
| `proj/main.fc` | `[[MAIN]]` (one parallel branch per room) and `Lighting: Room Control` (control loop) |
| `proj/sim.fc` | `[[[SIM]]]`: simulation time scale 1 -> executes `[[MAIN]]` |
| `proj/tst.fc`, `proj/tst.mpam` | `[[[TST]]]`: automated test and its helper functions |
| `sim.lua` | initial values and PLC emulation (`turn_on`/`turn_off` change `on`) |
| `ihm.lua` | HMI (IUP) |

`room_lighting` also has a `heartbeat` attribute incremented on every control cycle. The HMI reads it to
know that the application diagram is executing.

## How to export

The executor only loads exported applications. Run `0_export.bat`, or manually (absolute destination
folder, which must exist):

```
call ..\..\env.bat
"%MPA_BIN%\mpa-ide.exe" proj --compile C:\Users\estephanem\mpa\apps\lighting\sim --autoclose
"%MPA_BIN%\mpa-ide.exe" proj --compile C:\Users\estephanem\mpa\apps\lighting\tst --autoclose
```

Check that `sim\exported.mpaa` and `tst\exported.mpaa` were generated.

## How to run (simulation + HMI)

1. `2_run-sim.bat`: executor on port 9090 running `[[[SIM]]]` with the simulated bridge (`sim.lua`),
   log `log-run.txt` (`--logflags m`).
2. `3_ihm.bat`: opens the HMI. **The HMI only runs while the application diagram is executing**: it
   refuses to start if `[[MAIN]]` is not running (no executor, or heartbeat not advancing) and closes
   itself when the application stops.
3. Hover/click the rooms: light panel = lamp on, dark panel = lamp off. `log-run.txt` shows each
   `turn_on command` / `turn_off command`.

## How to test

`2_run-tst.bat` runs `[[[TST]]]` (port 9092, log `log-tst.txt`). The test executes `[[MAIN]]`, writes
noise to the sensors from `tst.mpam` (no CSV injection) and logs PASS/FAIL lines with the elapsed time:

- noise above the threshold turns the lamp on only once;
- noise with the lamp on only restarts the countdown, without a new turn-on command;
- noise below the threshold does not turn the lamp on;
- the lamp turns off about 20 s after the last noise, only once;
- a lamp turned on externally starts the countdown and is turned off 20 s later.

It ends with `TST SUMMARY: ... ALL TESTS PASSED` and the executor exits. The batch file prints the result
lines (exit code 0 when all pass).
