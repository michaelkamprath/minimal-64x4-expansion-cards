# Atari 2600 Style Joystick Adapter for Minimal 64x4 Computer
This expansion card lets the [Minimal 64x4](https://github.com/slu4coder/Minimal-64x4-Home-Computer) read an Atari 2600 style joystick: four direction switches and one fire button on a DE-9 connector. It plugs into the [expansion backplane](../expansion-backplane/), and a program reads the joystick with a single memory read. It comes with joystick libraries for assembly and for [Extended Min](https://github.com/michaelkamprath/extended-min), and with joystick versions of Alien Invaders and Blocks.


The same circuit can also be built on a solderless breadboard, without the card. See [Breadboard prototype](#breadboard-prototype).

## Hardware Design
The KiCad project is in [`hardware/joystick-adapter`](./hardware/joystick-adapter/), with a [parts list](./hardware/joystick-adapter/joystick-adapter-bom.csv) beside it.

| Ref | Part | Job |
|---|---|---|
| U1 | 74HC688 | Page match: `~PAGE` is low while A15..A8 = `0xFE` |
| U2 | 74HC688 | Low byte match: `~SEL` is low while A7..A0 equal SW1 and `~RO` is low (`~RO` drives the comparator's enable pin) |
| U3 | 74AHCT245 | Joystick buffer |
| U4 | 74AHCT02 | Gate A: `INH` = `~PAGE` low and `~SEL` low. Gate B inverts `INH` into U3's output enable. Two gates are spare |
| SW1, RN1 | 8-position DIP switch, 8 × 10 kΩ | Low address byte A7..A0, ON = 1. Set it to `0x70` (A6, A5 and A4 on) for `0xFE70` |
| RN2 | 5 × 10 kΩ | Joystick pull-ups |
| J1 | DE-9, pins, right angle | Joystick, at the top edge, facing away from the backplane |

* Each joystick switch connects its DE-9 pin to ground when closed. A 10 kΩ pull-up holds the line high while the switch is open.
* The five switch lines go to A0..A4 of U3, whose B side is wired to the data bus. A5..A7 are tied to ground. The direction pin (pin 1) is tied to +5 V, so data only ever flows from the joystick to the bus.
* U3 drives the bus only during a CPU read of the card's address. There is no register for the CPU to write.
* The card raises `INH` exactly while it drives the data bus, which keeps the Minimal's RAM off the bus for that read. The backplane combines the cards' `INH` outputs, so the card drives the line directly.
* The two comparators work side by side and U4 combines them, so `INH` falls one gate delay after the address moves off the card's address. That release is what the next opcode fetch waits for.
* `~RI`, CLK, `~RESET` and USER are not connected.
* U4 has to be a fast part (74AHCT02 or 74ACT02). A 74AHCT541 in U3's place could take `~PAGE` and `~SEL` on its two enable pins and save a gate delay, but the card is laid out for the 74AHCT245.

**Timing.** On a CPU read, data has to be on the bus about 115 ns after the clock edge (see the [breadboard adapter's timing notes](../expansion-backplane/hardware/breadboard-connector/README.md)). `~RO` settles at about 50 ns and is the later of the two inputs. From there the path is U2's enable to output, two gates of U4, and U3's output enable. With datasheet figures quoted from memory, that puts data on the bus at roughly 77 ns typically, 105 ns at the 25 °C maximums and 113 ns at the maximums over temperature. The typical margin is wide and the stacked worst case is thin, so check the figures against the datasheets of the parts you fit.

**Board.** Two layers, 84 × 68.4 mm including the connector tab, with the same tab and backplane connector position as the breadboard adapter's Board A and the body centred over the tab. Traces use 45° corners throughout. Five signals change layer once through a via; ground is a pour on both layers with stitching vias. The DE-9 overhangs the top edge. Its footprint is a KiCad library footprint with no part chosen yet, so match the connector to it, or the footprint to the connector, before ordering.

### Register
The software reads the joystick at `0xFE70`. Set SW1 to `0x70` (A6, A5 and A4 on, the rest off); the card then answers a CPU read of `0xFE70` only.

| Bit | Switch | DE-9 pin |
|---|---|---|
| 0 | up | 1 |
| 1 | down | 2 |
| 2 | left | 3 |
| 3 | right | 4 |
| 4 | fire | 6 |
| 5..7 | always 0 | |

A bit reads **0 while its switch is closed** and 1 while it is open. With no joystick plugged in the register reads `0x1F`. DE-9 pin 8 is ground. Pin 7 (+5 V) and the paddle pins 5 and 9 are not connected.

A CPU write to the card's address lands in the Minimal's RAM under it, as with the other cards. The libraries use that to detect the card: they write `0xFF` to `0xFE70` and read it back. The card answers with bits 5..7 at 0; without it the RAM answers `0xFF`.

`0xFE70` was chosen so the address differs from the other cards' addresses (`0xFEC0` speech, `0xFED0` multiplier, `0xFE28` timer) in at least two of the decoded bits A7..A3.

## Software Design
All software is in the [software](./software/) directory.

### Assembly library
`joysticklib.min64x4` provides:

* `joystick_init`
  Detects the adapter and remembers the result. Returns 1 in `A` if the adapter answered, 0 if not. Call it once at start.

* `joystick_read`
  Returns the closed switches in `A`, with a set bit meaning closed (the library inverts the hardware's value). Returns 0 if the adapter is not fitted, so a program does not have to check. The bit masks are `JOYSTICK_UP`, `JOYSTICK_DOWN`, `JOYSTICK_LEFT`, `JOYSTICK_RIGHT` and `JOYSTICK_FIRE`.

* `joystick_present`
  Returns in `A` what `joystick_init` found.

### Extended Min library
`joysticklib.xmin` provides:

* `joyInit()` detects the adapter and returns 1 or 0.
* `joyRead()` returns the closed switches as a sum of `kJoyUp`, `kJoyDown`, `kJoyLeft`, `kJoyRight` and `kJoyFire`, or 0 without the adapter.
* `joyKey()` turns the joystick into key presses for programs written around a keyboard: fire gives `" "`, up `"w"`, left `"a"`, right `"d"`, down `"s"`, and 0 when there is nothing new. A switch gives its key once when it closes; left, right and down repeat while held. Call it once per pass of the main loop. The repeat timing counts calls, so adjust `kJoyRptDly` and `kJoyRptRate` to the speed of the program's loop.

### Programs

* `joystick_test.min64x4` shows the raw register value and the closed switches until a key is pressed. Run it first to check the wiring.
* `joystick_invaders.min64x4` is the [speech synthesizer version of Alien Invaders](../speech-synthesizer/software/speech_invaders.min64x4) with joystick control added: left, right and fire. Fire also starts a game. The keyboard still works, and the game runs without the joystick adapter. Speech is a compile-time option: built without `ENABLE_SPEECH` the game is silent and does not need the speech synthesizer card; built with it, the card is required.
* `joystick_blocks.xmin` is slu4's Blocks with joystick control added through `joyKey()`: left and right move, down drops one row, up or fire rotates, and fire stands for SPACE on the title screens. The title screen and the game screen list the keyboard and joystick controls side by side; the joystick column appears only when the adapter is detected. Save `joysticklib.xmin` on the Minimal under that name so the `use` line finds it. Each pass of the game loop now also polls the joystick, so the game may run a little slower than the original; lower the starting value of `wait` if it does.

# Compiling the Software
The assembly sources are compiled with [BespokeASM](https://github.com/michaelkamprath/bespokeasm):

```sh
bespokeasm compile -c /path/to/bespokeasm/examples/slu4-minimal-64x4/slu4-minimal-64x4.yaml -n -p -t intel_hex joystick_test.min64x4
```

`joystick_invaders.min64x4` compiles the same way and gives the game without speech. To build the speech in, define `ENABLE_SPEECH` and add the speech library's directory to the include path:

```sh
bespokeasm compile -c /path/to/bespokeasm/examples/slu4-minimal-64x4/slu4-minimal-64x4.yaml -n -p -t intel_hex -D ENABLE_SPEECH -I ../../speech-synthesizer/software joystick_invaders.min64x4
```

Send the Intel HEX output to the Minimal 64x4 with its `receive` command. The `*.xmin` files are run by Extended Min on the Minimal itself.

# Breadboard prototype
The joystick circuit was first designed as a breadboard prototype, and that version is kept here as a worked example of using the [breadboard adapter](../expansion-backplane/hardware/breadboard-connector/). The breadboard adapter does the address decoding and drives `INH`, so the prototype needs only one chip, a 74HC245, and five pull-up resistors. It looks the same to software as the card, and the programs above need no changes for it. The KiCad project is in [`hardware/breadboard`](./hardware/breadboard/); it has a schematic only.

Set SW1 on the breadboard adapter's Board A to `7` (A7 off, A6 on, A5 on, A4 on). The prototype answers any address in `0xFE70`..`0xFE7F` with the same value, where the card answers only `0xFE70`.

| Ref | Part |
|---|---|
| U1 | 74HC245 octal bus transceiver, DIP-20 |
| RN1 | 5 × 10 kΩ bussed resistor network, SIP-6 (or five 10 kΩ resistors) |
| C1 | 100 nF ceramic capacitor, across U1's supply pins |
| J1 | DE-9 connector with pins (male), with a breakout or wire tails for the breadboard |

* The joystick side is wired as on the card: the switch lines go to A0..A4 with 10 kΩ pull-ups, A5..A7 are tied to ground, and the direction pin (pin 1) is tied to +5 V.
* The 74HC245's output enable (pin 19) is wired to the breadboard adapter's `~RO`, so it drives the cable's data lines during every CPU read. Board A passes them on to the CPU only for a CPU read inside its 16-byte window. Outside the window Board A's own transceiver is switched off, so the 74HC245 fights nothing there. On a CPU write `~RO` is high and the 74HC245 is off, which matters inside the window, where Board A drives the cable toward the breadboard. No other logic is needed.
* `INH_REQ` is tied to +5 V. Board A of the breadboard adapter raises `INH` only during a CPU read inside its window, whatever `INH_REQ` does at other times, so a prototype that answers every address in the window can ask permanently.
* `~MATCH`, A0..A3, `~RI`, CLK, `~RESET` and USER are not used.

**Timing.** Only the 74HC245's output-enable time matters, because the switch lines do not change during a CPU read. From `~RO` arriving at the breadboard, the breadboard adapter's budget for data on the cable is about 49 ns typical, 36 ns at the 25 °C maximum and 26 ns at the maximum over temperature (30 cm cable). A 74HC245 enables its outputs in about 15 ns typically and 30 ns at most at 25 °C, so it fits on the bench; its maximum over temperature, about 38 ns, does not fit the stacked worst case. These 74HC245 figures are from memory; check them against the datasheet of the part used. A 74AHCT245 wired the same way fits every case.
