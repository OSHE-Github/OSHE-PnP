# Roadmap

V3.0.1 is released and the team's work on it ended in December 2026. This page is for whoever continues
it: what is unsolved, and what we would do next.

## Open problems

What is known about the first three is on [Start Here](../start-here.md#open-problems).

- **Cameras dropping off USB** while feeder F1 worked: cause not found
- **Feeder F1**: out of service, needs a new servo and a retest
- **0402 feeding**: the parts place fine, but the feeders don't present them reliably
- **Hardware emergency stop** in the 24 V line (today it is software only)
- **45° rotation error**: parts turned by 45° landed about 4 - 5° short

## Worth doing on the machine

- **Time a full run** with the final settings (the ~511 parts per hour figure is from November)
- **Record the software versions** on the Pi (`~/venv-pnp/bin/pip freeze`, and Mainsail's Update Manager)
- **Label the ports and cables**

## Next improvements

- **Better feeders**: stronger servos, and a lever that reliably catches the tape without being pressed
- Overlap the feeder stroke with motion; pre-turn the nozzle on the way to the up camera (speed)
- More packages: 1206, SOIC-8, with tested tip heights
- **Simpler staging plate brackets**: replace the adjustable-height brackets (designed for another project) with a fixed bracket and less hardware
- **Printed covers instead of the acrylic panel**: the same dust and electronics protection without a CNC
- Run the dry-run G-code on the machine (`PNP_BOARD_MOVE` with the saved board alignment)

## Ideas for later

- More than one nozzle / a tip changer
- More reel space and larger reels; front and back loading
- A soldering or paste module
- OpenPnP support
