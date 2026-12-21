# Safety

- Run new combos on the mock first (`python3 test_bittle.py`, or `bittle-mock`), then on the robot held in your hand or on a stand.
- Handstands and flips can drop the robot on its head. Use a soft surface, and keep the battery charged; low voltage makes servos sag mid-move.
- Keep `gB` (gyro balancing) on for normal play. The CLI turns it off around some moves and back on afterwards; if a run is interrupted, send `gB` yourself.
- Send `d` (rest) or switch the robot off to stop. Unplugging USB doesn't stop the robot if the battery is in.
- Patched firmware hasn't been flashed to a real robot yet (see FLASHING.md). Have the stock firmware ready before you try it.
- If a servo buzzes or a leg pushes against the body, stop and recalibrate in the Petoi Desktop App before running more moves.
