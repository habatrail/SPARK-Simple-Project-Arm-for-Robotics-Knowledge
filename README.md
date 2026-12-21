# SPARK: Simple Project Arm for Robotics Knowledge

A 3D-printed, three-joint robot arm with a swappable end effector. It's meant as a cheap, hands-on way to learn robotics basics. The arm is driven by hobby servos and controlled by hand (teleoperation) with three potentiometers, through an Adafruit Feather RP2040 running CircuitPython.

## What's in the repo

| File | What it is |
|---|---|
| `SPARK_base_bracket.3mf` | Base bracket |
| `SPARK_first_section.3mf` | First arm section |
| `SPARK_second_section.3mf` | Second arm section |
| `SPARK_end_effector_mount.3mf` | Mount that end effectors attach to |
| `SPARK_end_effector_pinion.3mf` | Pinion gear for the end effector |
| `SPARK_end_effector_rack.3mf` | Rack for the end effector (rack-and-pinion) |
| `circuitpython_three_joint_teleoperation_control.py` | Control code: each pot moves one joint |

The `.3mf` files open in Bambu Studio, PrusaSlicer, Orca Slicer and most other slicers.

## Parts

- Adafruit Feather RP2040
- 2 × MG996R servos (joints 1 and 2)
- 1 × SG90 servo (joint 3 / end effector)
- 3 × potentiometers
- A separate **5 V supply** for the servos. The MG996Rs draw too much current to run from the Feather's USB power.

## Wiring

| Signal | Feather pin |
|---|---|
| Pot 1 → joint 1 (base/shoulder) | A1 |
| Pot 2 → joint 2 (elbow) | A0 |
| Pot 3 → joint 3 (wrist/gripper) | A3 |
| Servo 1 (MG996R) | D5 |
| Servo 2 (MG996R) | D6 |
| Servo 3 (SG90) | D9 |

The servos take power from the external 5 V supply. Join its ground to the Feather's ground.

## Software

1. Install CircuitPython on the Feather RP2040.
2. Copy `adafruit_motor` and `simpleio` from the Adafruit CircuitPython library bundle into the board's `lib` folder.
3. Copy `circuitpython_three_joint_teleoperation_control.py` to the board as `code.py`.

At startup all three servos move to 90°. After that, each pot sets its joint's angle from 0° to 180°.

## Calibration

You may need to tune these values at the top of the script:

- `POT_MIN_RAW` / `POT_MAX_RAW` (default 88 / 65200): the raw readings at each end of the pots' travel. Print `pot_j1.value` at both ends to find your own.
- `MG996R_MIN_PULSE` / `MG996R_MAX_PULSE` and `SG90_MIN_PULSE` / `SG90_MAX_PULSE`: servo pulse widths in microseconds. Narrow them if a servo buzzes or strains at the ends of its range.

## License

MIT. See `LICENSE`.
