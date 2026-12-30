# Task: automatic lighting control (`lighting` project)

## Objective

Create an MPA project that automatically controls the lamps in a house based on sound sensors.

## Domain

The house has 4 rooms: `bathroom` (bathroom), `kitchen` (kitchen), `bedroom` (bedroom) and `living_room` (living room). Each one has:

| Equipment | Point (tag) | Type | Access | Meaning |
| :---- | :---- | :---- | :---- | :---- |
| Lamp | `<room>.lamp.on` | BOOLEAN | read | State: on or off |
|  | `<room>.lamp.turn_on` | BOOLEAN | write | Write `true` to turn on |
|  | `<room>.lamp.turn_off` | BOOLEAN | write | Write `true` to turn off |
| Sound sensor | `<room>.sound_sensor` | REAL | read | Noise level |

The sensitivity threshold of each sensor is a plant parameter. The thresholds are bathroom 5, kitchen 5, bedroom 15 and living room 15. The interface sends noise 10 when the mouse enters a room and 30 on click. Therefore, moving around turns on the bathroom and the kitchen, while the bedroom and the living room require a click.

## Behavior (each room independently)

1. **Turn on:** when the noise exceeds the room's threshold and the lamp is off, write `true` to `turn_on`.
2. **Turn off:** when 20 s in a row pass without noise above the threshold and the lamp is on, write `true` to `turn_off`.
3. **Do not repeat commands:** before issuing a command, read `on`. Never turn on a lamp that is already on or turn off one that is already off.
4. **Restart the timer:** noise above the threshold with the lamp already on only restarts the 20 s countdown.
5. **Lamp turned on externally:** if the lamp is on with no countdown in progress (turned on manually, for example), start the countdown instead of turning it off immediately.
6. **Parameters in the plant:** the turn-off time (20 s) and the read period (0.5 s) are kept in the plant, not hard-coded in the logic.

## Deliverables

- **Libraries:**
  - `proj\lighting.mpam` with the classes `lamp`, `sound_sensor` and `room_lighting`;
  - reuse `timer`, `wait` and `get_time` from `lib-time-1_2.mpam`.
- **Plant:** `proj\house.pc` with the 4 rooms, using the tags above.
- **Diagrams:**
  - `proj\main.fc`: `[[MAIN]]` creates one parallel branch per room, and a function diagram runs the control loop;
  - `proj\sim.fc`: `[[[SIM]]]` runs `[[MAIN]]`;
  - `proj\tst.fc` \+ `proj\tst.mpam`: `[[[TST]]]`, automated test.
- **Simulation and interface:** `sim.lua` and `ihm.lua`.
- **Scripts:**
  - `1_edit.bat`: opens the IDE;
  - `2_run-sim.bat`: executor on port 9090, with `--logflags m` and log in `log-run.txt`;
  - `2_run-tst.bat`: runs the automated test;
  - `3_ihm.bat`: opens the interface.
- **`README.md`:** behavior, parameters, how to export, run and test.
- **Export:** applications exported to `sim\` and `tst\` with `mpa-ide proj --compile <absolute folder> --autoclose`.

## Acceptance criteria

1. **Export:** the export generates `exported.mpaa` in `sim\` and in `tst\`.
2. **Automated test:** `[[[TST]]]` records in the log, with timestamps:
   - noise above the threshold turns the lamp on only once;
   - noise with the lamp on only restarts the countdown, without a new turn-on command;
   - noise below the threshold does not turn the lamp on;
   - the lamp turns off about 20 s after the last noise, only once.
3. **Interface:** with the executor and the "IHM" (HMI) open, when hovering the mouse over the rooms and clicking them, the colors lighten and darken according to the rules. `log-run.txt` confirms each turn-on and turn-off.

## Known constraints

- **Encoding:** files in Latin-1, and `.bat` files with CRLF.
- **Diagram expressions:** do not use `time()` or call methods (`:read()`, `:write()`) in expressions or messages. These go into library functions or methods.
- **Tests:** do not depend on data injection via CSV in the simulated bridge.
- **Interaction:** testing with the interface requires the user to interact with the window. Ask for their intervention and then check the log.

## Project-specific decisions

- Project folder: `C:\Users\estephanem\mpa\apps\lighting`. Reference project: none (no lighting project in `apps`).
- `wait` and `get_time` are the library functions `esperar` and `obter_tempo` of `lib-time-1_2.mpam`.
- HMI pulses: noise 10 on mouse enter, 30 on click, held for 1 s then back to 0.
- Extra requirement: the HMI only runs while the application diagram is executing
  (attribute `room_lighting.heartbeat`, incremented every control cycle, watched by `ihm.lua`).
