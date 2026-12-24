# TMS5220 Speech Synthesizer for Minimal 64x4 Computer
This project creates a TMS5220-based speech synthesizer board for the [Minimal 64x4](https://github.com/slu4coder/Minimal-64x4-Home-Computer) expansion port. The high-level design criteria are:

1. **Accommodate the “slow memory” nature of the TMS5220** by using hardware to buffer the interactions between the CPU and the TMS5220 such that the CPU is free to do other tasks while the TMS5220 processes data. This contrasts with typical 1980s computer hardware designs, which would halt the CPU while the TMS5220 processed data.
2. **Only support “external” speech data; PHROMs are not supported.** Not supporting PHROMs greatly simplifies the board and saves money, as original PHROMs are hard to come by in the modern age. Most games of the 1980s did not use PHROM data, instead providing their own LPC-encoded speech data.

This board supports both the TMS5220 and TMS5220C variants of the speech synthesizer chip.

## Hardware Design
The board responds to three memory-mapped addresses (the board is adjustable to set the `_` value below, but it defaults to `0xC`):

* `0xFE_0` – **TMS5220 Command Register**
  This address allows the host computer to write data to the TMS5220’s command register, which is used for sending “external speech” data to the TMS5220. In general, the host computer will write certain TMS5220 commands and speech data to this address.

* `0xFE_1` – **TMS5220 Status Register**
  This address allows the host computer to fetch the internal TMS5220 status register. To do that, the host computer writes some data to this address (any value, as the value is not actually used) to start the sequence of events to get the internal status from the TMS5220. When this is done, the status value will be readable by the host computer at this address. The status data being ready is indicated by the board’s `BUSY` line, which is readable at the **Board Status Register**. The `BUSY` line will be asserted high from the moment this address is written to until the status value is ready to be read.

* `0xFE_2` – **Board Status Register**
  This address exposes several internal states of this board, independent of the TMS5220, and can be read by the host computer at any time. The individual bits within the byte value read are below. Of these lines, the host computer generally only interacts with the `/INT` and `BUSY` bits.

  * **bit 0 – `BUSY`**
    Indicates whether the TMS5220 or the board, in general, is working on something. The host computer should not interact with the TMS5220 Command or Status registers while this bit is high. A write to the Command or Status register while `BUSY` is high is silently dropped: the board does not queue it and gives no error, so always poll `BUSY` low before each write.
  * **bit 1 – `/INT`**
    The current value of the active-low interrupt line coming out of the TMS5220. When this bit is low, it indicates that the TMS5220 requires attention. The specific issue can be determined by reading the TMS5220 Status Register.
  * **bit 2 – `/READY`**
    The current value of the active-low `READY` line out of the TMS5220. Host computer software should use the `BUSY` line to arbitrate interaction with the board, but the `READY` line is exposed here for diagnostic purposes.
  * **bit 3 – `WS`**
    The current status of the `WS` flip flop (active high). Exposed for diagnostic purposes.
  * **bit 4 – `RS`**
    The current status of the `RS` flip flop (active high). Exposed for diagnostic purposes.

* `0xFE_3` – **TMS5220C Reset** – *TMS5220C PLD variant only*
  The TMS5220C variant can be reset by holding both the `/RS` and `/WS` lines low at the same time. This action has undefined results for the non-C TMS5220 variant, so there are two versions of the ATF22V10C configuration in [pld-files](./pld-files/), and the one programmed must match the chip that is fitted:

  * `minimal-64x4-speech-controller-tms5220.pld` – for the original TMS5220. Writes to `0xFE_3` are ignored, so `/RS` and `/WS` can never be asserted together.
  * `minimal-64x4-speech-controller-tms5220c.pld` – for the TMS5220C. Adds the reset described here. Do not use it with an original TMS5220.

  With the TMS5220C variant, the host computer times the reset:

  1. Poll `BUSY` low, then write to `0xFE_3`. The board asserts `/RS` and `/WS` together. Write `0xFF`: the value is driven onto the TMS5220C data lines for the duration of the reset, and `0xFF` is also the TMS5220 reset command.
  2. Wait for the reset hold time. `BUSY` reads high for the whole reset.
  3. Write to `0xFE_3` again (this write is accepted even though `BUSY` is high). The board releases `/WS`, then `/RS` one clock later.
  4. Poll `BUSY` low before using the board again.

  The reset logic has been compiled and simulated but not yet tested on hardware, and the hold time the TMS5220C needs has not been measured.


### Supporting Circuitry
Besides the bus interface described below, the board has a few parts that keep the TMS5220 and its audio output well behaved:

* **Data line pull-downs.** The eight data lines between the TMS5220 and the two 74HCT374 latches are only driven during a read or a write. The rest of the time neither the TMS5220 nor the write latch `U5` drives them, so `RN2` (47K, 9-pin bussed SIP) pulls them to ground to keep the inputs of the read latch `U4` from floating. `RN2` sits between the `U5` and `U4` sockets, where each of its pins is next to a data pin of one of the two latches. It is a close fit: the footprints leave about 3.2 mm between the two socket bodies, so use a network with a body no thicker than 2.5 mm.
* **Local decoupling for the TMS5220.** `C11` and `C12` (100 nF) decouple the TMS5220's `+5V` and `-5V` supply pins to ground right at pins 5 and 4, and `C13` (10 µF) adds bulk capacitance to the `-5V` rail from the converter module. `C13` is polarized: because it sits on a negative rail, its positive lead goes to ground.
* **Audio output.** The TMS5220's speaker pin is a current output. `R1` (1K8) converts it to a voltage and `C2` filters it, `C1` AC-couples the result to the 3.5 mm jack, and `R2` (100K) bleeds the jack side of `C1` to ground so that plugging in a cable does not pop.

### TMS5220 “Slow Memory” Issue
A key pin to understand on the TMS5220 is the `READY` signal at pin 18. The TMS5220 drives the `READY` pin low when it is ready to accept input or provide output to the host computer. When the `READY` pin is high, the TMS5220 is busy processing data and does not immediately act on—if not outright ignore—any interactions the CPU initiates. In many 1980s-era computers, the `READY` pin was connected to the CPU’s halt or wait-state pin, causing the CPU to stop while the TMS5220 processed data. This board takes a different approach. In some ways, this is necessary because the Minimal 64x4 has no line that would allow an accessory to pause or halt the CPU. However, this design choice is otherwise agnostic of that limitation.

As a result, data interactions between the host computer and the TMS5220 must be cached to handle the timing differences. The key to caching these CPU interactions is the ATF22V10C programmable logic chip and the 74HCT74 flip flops. The flip flops hold the `/WS` and `/RS` signals on the TMS5220, and the ATF22V10C is programmed to create a state machine that manages these flip flops. For example, here is the sequence of events for writing a byte of data to the TMS5220:

1. When the address bus is set to the memory-mapped address of `0xFEC0`, the 74HCT688s will assert this `MMAP` line, and the `M0` and `M1` address lines will be 0. To write to the TMS5220, the host computer `/RI` line will be asserted. The ATF22V10C’s programmable logic then asserts `WS_CLK`, which is the clock line that drives the `WS` flip flop, in turn asserting the active-low `/WS` line to the TMS5220. This tells the TMS5220 that we want to write data to its data lines.
2. At the same time `WS_CLK` causes the `WS` flip flop to set its state, `WS_CLK` also causes the data bus input 74HCT374 flip flop to load the contents of the host computer’s data bus. Because of this, the expansion board can capture and hold the data bus value the host computer is writing to the TMS5220, allowing the host computer to move on to other tasks while this flip flop holds the data bus value. Furthermore, the `/WS` line to the TMS5220 also drives the output enable on the 74HCT374 octal flip flop, so the buffered data will be held and driven onto the board’s internal data bus for the entire time `/WS` is low—even as the host computer does other work. This is the essence of the “slow memory” issue: the TMS5220 requires several host-computer clock cycles to read in the data, and its data lines must be held for the entire duration. The 74HCT374 flip flop buffers the data and holds the lines active as long as needed.
3. In response to the `/WS` line being asserted, the TMS5220 drives the `READY` line high. When this occurs, the ATF22V10C waits until the `READY` line transitions from high to low, which indicates that the TMS5220 has finished processing the input data. When the `READY` line goes low, the ATF22V10C then asserts `WS_RST`, the reset line for the `WS` flip flop. This brings `/WS` high, which tells the TMS5220 that the write operation is complete. It also disables the output enable on the 74HCT374 that was buffering the data. In this way, `/WS` remains asserted until the TMS5220 indicates it is done reading the data from the buffers, as indicated by the `READY` line.
4. During this entire sequence, the ATF22V10C asserts the `BUSY` line for the board, which can be read by the host computer at address `0xFE_2` via the 74HCT245. This allows the host computer to query the board to see if the TMS5220 is done processing data.

A similar sequence is used when reading data from the TMS5220, centered around the `/RS` line.


### Undocumented Timing Issues
The TMS5220 appears to have some timing requirements that are not documented in its datasheet. These requirements were exposed by the Minimal 64x4, which runs at a clock speed faster than the typical host computers for which the TMS5220 was designed. These undocumented timing requirements were determined empirically and could likely be tweaked further:

* **Read Cycle for Status Transfers to External Speech Data Write**
  The datasheet indicates that the `t_wait` after `/RS` goes high is 12 µs. However, I found that something closer to 175 µs was needed between a status read and a subsequent external speech data write.

* **External Speech Data Write to Read Cycle for Status Transfers**
  Similarly, extra time is needed between writing external speech data and then reading the TMS5220 status. Again, I found that about 175 µs was needed.

These values were “tweaked until it worked.” The issues seem related to switching modes of interaction with the TMS5220. By contrast, writing an external speech data byte after a prior external speech data byte does adhere to the timing diagrams in the TMS5220 datasheet. Further experimentation might uncover better or smaller delays for these undocumented requirements.

### Bus Timing Notes
Worked out from the Minimal 64x4 manual's "Timing Signals" diagram, the [Revision 1.1 schematic](https://github.com/slu4coder/Minimal-64x4-Home-Computer/blob/main/Revision%201.1/Schematics.pdf), the Rev 1.1 microcode, and TI's CD74HCT688 datasheet. Times are measured from the CPU clock edge.

* **Writes are captured synchronously.** The port's `/RI` is the control-word level, not the SRAM's write pulse. It goes low about 50 ns into the write step and stays low until about 50 ns into the next step. `WS_CLK.R` and `RS_CLK.R` sample it on the port CLK edge that ends the write step, and the 74HCT374 latches the bus on `WS_CLK`'s rising edge, about 15 to 20 ns after that edge. `STB` and `MIB` write from register A (`AO|RI|MC|MIL|MIH|IC`), which stays on the bus until about 45 to 50 ns after the edge, so the data hold margin is about 25 ns.
* **A0/A1 hold at that sample is tight.** The same write step reloads the address register from the program counter (`MC|MIL|MIH`), so A0 and A1 change 10 to 15 ns after the edge. The port's CLK is the CPU clock delayed by one 74HC32 (U33C on the Minimal), so it reaches the PLD at about the same time. `/MMAP` is safe because it changes only after both 74HCT688s. The margin on A0/A1 is the difference between a 74HC161 and a 74HC32 delay, a few ns. The timer card has the same race, and both work in practice.
* **INH is raised only on reads** (`RI * /RO`), so writes to `$FE_0` and `$FE_1` also land in the Minimal's SRAM. That is harmless.
* **INH release matters as much as INH assertion.** INH drives the SRAM's `~CE` directly, and every read step is followed by an opcode fetch from RAM. After `ldb $FE_2`, INH falls only when the decode sees the new address. Through U8 (`A8..A15`), then U7's enable input, then the PLD, that is about 15 + 14 + 9 + 7.5 = 46 ns typical, and 80 / 95 ns at the datasheet maximums. The SRAM then needs up to 55 ns to deliver the opcode, against a deadline of about 115 ns. The typical case fits; stacked worst cases do not. A faster release happens when the program counter's A0..A7 differ from the card's address, because those bits reach the PLD through U7's inputs or directly. A future revision could compare the page and the base address in two parallel 74HCT688s combined in the PLD, as the breadboard adapter does.

## Software Design
The provided `speechlib.min64x4` file contains all the subroutines needed to use this board on the Minimal 64x4 home computer:

* `speech_init`
  Call this to initialize the board.

* `speak_synchronous`
  Speaks the LPC data in a passed buffer synchronously. Push the following arguments on the stack (in push order):
  1. **Buffer End Address** – 2-byte end address of the data buffer
  2. **Buffer Start Address** – 2-byte start address of the data buffer

* `speech_start`
  Speaks the LPC data in a passed buffer asynchronously, after synchronously waiting for any currently active talking to finish. Push the following arguments on the stack (in push order):
  1. **Buffer End Address** – 2-byte end address of the data buffer
  2. **Buffer Start Address** – 2-byte start address of the data buffer

* `speech_start_if_not_talking`
  Speaks the LPC data in a passed buffer asynchronously if there is no currently active speech. Push the following arguments on the stack (in push order):
  1. **Buffer End Address** – 2-byte end address of the data buffer
  2. **Buffer Start Address** – 2-byte start address of the data buffer

* `speech_update_buffer`
  Call this periodically (about every 1 ms) to enable asynchronous speech. No arguments.

* `speech_get_status`
  Gets the contents of the TMS5220 status register, which is returned in the `A` register. The following bit masks are defined to help interpret the results:
  * `SPEECH_STATUS_TALK` – The TMS5220 is currently talking.
  * `SPEECH_STATUS_BUFFER_LOW` – The TMS5220 FIFO buffer is half-empty. More LPC data needs to be sent.
    *_Note_*: The `speech_update_buffer` function automatically updates the FIFO if needed.
  * `SPEECH_STATUS_BUFFER_EMPTY` – The TMS5220 FIFO buffer is empty.


# Compiling the Software
All software found in the [software](./software/) directory is compiled with [BespokeASM](https://github.com/michaelkamprath/bespokeasm), which supports the Minimal 64x4. [Carsten Herting](https://github.com/slu4coder), the creator of the Minimal 64x4, also provides an assembler for it, but that assembler is quite minimal. One key shortcoming is the inability to import library code into the current compilation. BespokeASM enables importing libraries and includes several other features that this project’s software depends on.

To compile the speech code in this repository, use the following command:

```sh
bespokeasm compile -c /path/to/bespokeasm/examples/slu4-minimal-64x4/slu4-minimal-64x4.yaml -n -p -t intel_hex lpc_player.min64x4
```
Where `/path/to/bespokeasm` is the path to the BespokeASM repository on your computer. This will produce an Intel HEX representation of the compiled program, which can then be sent to the Minimal 64x4 using its `receive` command.

# Resources
The following resources I found useful when putting together this project

* [TMS5220 Datasheet](./datasheets/tms5220.pdf) - Always consult the datasheet first.
* [Thierry Nouspikel's "The Speech Synthesizer module"](https://www.unige.ch/medecine/nouspikel/ti99/speech.htm) - A detailed overview of how the TMS5220 is used in the TI 99/4a.
* [TI 99/4a Development forum on AtariAge](https://forums.atariage.com/topic/352156-looking-for-help-on-tms5220-circuit-software-design-and-usage/) - These folks are legends, helpful and knowledgable about anything related to Texas Instruments.
