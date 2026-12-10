# Noise-Gated Distortion Pedal — 1590B-Size PCB

A two-layer PCB implementation of a JFET-gated distortion circuit for electric guitar, redesigned to fit a 1590B-size pedal enclosure.

The underlying circuit is not mine. It comes from Almqvist and Nordberg's 2019 thesis, *Noise-free distortion pedal for electric guitars: Designing and constructing a unique distortion pedal for live playing guitarists*. My contribution is the PCB: shrinking the original layout to enclosure dimensions, arranging the I/O and potentiometer connections for practical wiring, and taking the design through to fabrication outputs.

<!-- ![3D render](images/SeniorProj.png) -->
<!-- ![3D render](images/SeniorProj_angled.png) -->

## Overview

The circuit combines a conventional op-amp distortion stage — gain stage into clipping diodes, followed by tone and volume controls — with a JFET-based noise gate. The gate is driven by a sidechain that senses input level and pinches off the signal path when the player isn't playing, which suppresses the hiss and hum that high-gain distortion otherwise amplifies between notes.

The published design was laid out on a board larger than a standard stompbox enclosure. This project reworks it into the 1590B footprint that most commercial pedals use, so the result is something that could actually be built into a pedal a guitarist would put on a board.

## Specifications

| | |
|---|---|
| Layers | 2 |
| Dimensions | 87.0 × 55.0 mm |
| Enclosure | 3D-printed PLA, 1590B size |
| Supply | 9 V DC |
| Assembly | Mixed through-hole and SMD |
| Mounting | Jack-supported |
| Distortion | Op-amp gain stage with clipping diodes |
| Noise gate | JFET signal path, level-sensing sidechain |
| Controls | Drive, Tone, Volume, Gate Threshold |
| Tool | KiCad |

## Layout Work

The main design task was mechanical. The board had to drop into a 1590B alongside four panel-mounted potentiometers, two jacks, and a footswitch, with no interference and without making the internal wiring a nightmare to assemble by hand.

Choices that came out of that:

- **Board outline sized to the 1590B interior** with clearance for the enclosure's internal corner radii and the jack bodies.
- **Jack-supported mounting.** The board is held by the input and output jack hardware rather than standoffs, which is standard practice in this enclosure size and saves the vertical space that standoffs would consume under a 1590B lid.
- **Pot connections grouped along one edge** in the same left-to-right order as the panel layout, so the wire harness runs straight from board to pots without crossing.
- **Input, output, and footswitch pads placed at the ends nearest their respective hardware**, keeping the bypass wiring short.
- **Mixed assembly retained from the original design** rather than converting everything to one package family — a decision I would revisit (see below).

## Outcome

The fabricated and populated board did not function as a distortion pedal. The tone and volume sections worked; neither the distortion nor the noise gate did.

Rather than leave that as an unexplained failure, I traced it back through the schematic and netlist. Four faults account for the behavior, and all four are design-side errors that would have been caught by a more careful review before sending the board out.

### 1. Reversed supply pins on both TL061s

U1 and U2 were placed with a vertical mirror, which swaps the on-screen positions of pins 4 and 7. The supply nets were wired to match the picture instead of the pin names:

- U1 pin 4 (V−) → 9 V, U1 pin 7 (V+) → GND
- U2 pin 4 (V−) → 9 V, U2 pin 7 (V+) → GND

Both op-amps are powered backwards. That kills the sidechain and the virtual-ground rail together, so the JFET gates never receive a control voltage and the bias rail is dead. This is the primary cause of the gate failing.

**Fix:** swap the two supply nets on each part, and rely on pin names rather than visual position when a symbol is mirrored.

### 2. RC4558 power unit never placed

The library symbol splits the part into three units — A (pins 1/2/3), B (pins 5/6/7), and C (pin 4 = V−, pin 8 = V+). Only units A and B were placed on the schematic sheet. Pins 4 and 8 therefore have no connection anywhere in the netlist, and the drive and tone section came out with no supply routed to it on the board.

**Fix:** place unit C and wire pin 8 to 9 V, pin 4 to GND. More generally: check that every multi-unit symbol has all of its units placed before generating the netlist.

### 3. Footprint mismatch across the JFET pairs

Q4, Q6, and Q8 are MMBFJ113 — the MMBF prefix denotes the SOT-23 surface-mount version — but were assigned the `TO-92_Inline` footprint. Q3, Q5, and Q7 (MMBF4393) were correctly assigned `SOT-23`. The result is three surface-mount and three through-hole packages in what are meant to be matched parallel pairs.

**Fix:** commit to one package family. For through-hole, the correct symbols are `J113` and `PN4393`, and the TO-92 pad numbering needs to be checked against the datasheet's D-S-G order for the specific part being purchased, since TO-92 pinouts are not consistent between manufacturers.

### 4. Potentiometers with no assigned values

`Pot_Drive1`, `Pot_Tone1`, `Pot_Sensitivity1`, and `Pot_Level1` all still carried the default `R_Potentiometer` value. Beyond leaving four unspecified line items in the BOM, this matters electrically — the drive gain is `1 + (33k + Rpot)/4.7k` and the sidechain gain is `1 + (22k + Rpot)/1k`, so both depend directly on values that were never fixed.

**Fix:** assign values from the reference design and add an ERC rule to flag unset values before output generation.

## What I Would Change in Rev 2

Beyond correcting the four faults above:

- **Run a full ERC and a manual pin-by-pin supply check** before generating fabrication outputs. Three of the four faults — reversed supplies, missing power unit, unset values — are exactly what those checks exist to catch, and skipping them cost a board spin.
- **Verify every footprint against its datasheet**, not against the part name. The MMBF/J-prefix distinction is the kind of detail that is obvious in hindsight and invisible when moving quickly.
- **Standardize on SMD throughout.** The mixed assembly was inherited from the reference design, but committing to surface mount would simplify the build, shrink the board further, and remove the package-mismatch class of error entirely.
- **Add test points** on the virtual-ground rail, both op-amp supply rails, and the sidechain control voltage. Any one of these would have made the supply fault a two-minute diagnosis rather than a schematic archaeology exercise.
- **Silkscreen polarity and supply markings** on the op-amps to make a mirrored placement visually obvious during assembly.

## Repository Contents

```
hardware/
  kicad/            KiCad project files (schematic, PCB, project)
  Schematic.pdf     Full schematic, exported
  BOM.csv           Bill of materials
  gerbers/          Fabrication outputs
docs/               Senior project final report
images/             3D renders of the board
```

## Credits

Original circuit design: Tobias Almqvist and David Nordberg, *Noise-free distortion pedal for electric guitars: Designing and constructing a unique distortion pedal for live playing guitarists*, 2019.

PCB layout (including fitting the board to the 1590B-size enclosure) and fabrication outputs: mine. This was my part of a two-person senior project at CSU Bakersfield; my teammate Martin Caballero built the project's central controller.