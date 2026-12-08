# Open questions

Everything in these pages comes from what the firmware does. That leaves three
kinds of gap, listed separately below because they need different evidence:

1. **Registers written with unknown meaning.** The firmware stores a value and
   never reads it back or branches on it, so the pages record the value and
   the order but not what the bits mean. More firmware paths (other modes,
   the diagnostics image) or a data sheet would settle these.
2. **Parts not identified.** The firmware talks to a chip through registers but
   never prints a part number, so the exact device is inferred from the
   register map or a module name.
3. **Physical facts no firmware can give.** Voltages, currents, frequencies,
   pinouts, timing margins. Only a measurement, a schematic or a data sheet
   settles these.

"Not found" in a page means not found in the named images or routines, not
that the hardware lacks the feature.

## 1. Registers and fields with unknown meaning

| Block | What is open |
|---|---|
| [CPU/memory](cpu-memory.md) | SRAM capacity: declared 448 KiB and tested at one address; no full memory test of `0x22030000..0x2206ffff` (a repeat with period `0x10000`..`0x50000` was excluded by device tests); the source of the words a data read of the mask ROM returns |
| [Bus fabric](bus-fabric.md) | The seven startup words at `3ff00104/0x77c/0x220/0x100` and `3810008c`, `38501000 = 2`, `3e000008 = 1f`, `3d500400 = 7`: values, order and read-back values known, block identity and bit meanings not; `3ff00104` and `3ff00220` read back other than written; bits 1:0 of `3e00000c` hold 0..3 but change no measured copy rate |
| [SDRAM](sdram.md) | Units of the timing fields, the meaning of the setup literals written once, why the IRAM re-init writes different timing literals than PreEfi, and why `+0x140` is `15 << 20` above the documented final formula on both boots measured (the tap field in `+0x144` varies between boots) |
| [Clocks](clocks-reset.md) | Unexplained CLKCON bits, the `+70 = 0x8000` write (bits 0..14 and 16 of `+70` hold a write; bit 15 was not flipped), the per-ID CLKCON2..5 fields, the unit of the PLL-speed whitelist and of the lock delay, the `clkmon --off` path, why a read with the gate bit set returns the register value for most blocks |
| [Interrupts](interrupts.md) | Which pad feeds which GPIO-interrupt group (no complete map), trigger type per line, whether timers 4..7 also raise VIC line 8, what bits 1, 12, 16 and 24 of `0x39700000` (reads `0x01021002`) do |
| [Timers](timers-watchdog.md) | The function of timer CON bits that hold a write but that no firmware sets (timer 7: bits 3..5, 11, 24, 28), watchdog modes other than the reset write |
| [DMAC2](dma2.md) | Channel control bits 16/17/18 (the ROM copy runs with bit 16 clear and still advances), error register `+10` handling |
| [I2C](i2c.md) | What the unnamed init writes mean (`+14 = 1`, `+18 = 0`, `+28 = 0` in the disk image only; the device shows which of their bits hold a write: `0x1`, `0x3f1`, `0x1`), the word `+24` (reads 6), why the first transaction after initialisation is NACKed, and the error paths |
| [NAND / FMSS](nand-fmss.md), [instruction set](nand-fmss-isa.md) | `FMSS_C10/C3C`, the interrupt-path effect of start-word bit 6 (no polled test shows one), `FMSS_C58` bits other than 2, transfer codes `0x20/0x10020/0x20020/0x30020/0x100e0/0x033338e0`, the purpose of `FMC_18/28`, `ECC_808`, the 430 us first tick of the timeout, the ECC result ring and per-location words (no device case ran), the immediate branch-target width (no test program took the jump) |
| [ECC](ecc.md) | The sequencer-side `0x80c` ring depth and decode correction-location words (no device case ran); the BCH code itself is fixed by parity vectors |
| [AES](aes.md) | Mode and key-size combinations the firmware never uses; hardware-key selectors; why a one- or two-block run takes 17..19 ms |
| [SHA](sha.md) | Unused command bits, fault bits, the behaviour with a byte count that is not a multiple of 64 |
| [Public-key accelerator](pka.md) | `+0x04` (unused), `+0x18` (no caller), `+0x08` bit 3, `+0x14` bits 0/1 (`+0x14` reads 1 at rest), the per-slot flag word `+0x10`; whether the multiply is modular with the modulus in slot 0 (inferred); whether the operand RAM keeps its words while the gate bit is set (reads return 0 then) |
| [PRNG](prng.md) | Which of the three ready bits means what; what `+00 = 0x60` and the seed word at `+08` do (with both written, words 0..4 of the stream were unchanged and it differed from word 5) |
| [Chip ID](chipid.md) | Encoding of the revision fields and of the 7-bit field in word `08`; fuses beyond the die-ID words |
| [USB core](usb-controller.md) | `GGPIO` integration bits 21/16 (it reads `0x00210000` at idle), PCGCCTL behavior, the stage-specific setup-size literals; host, isochronous and OTG modes are never used |
| [USB PHY](usb-phy.md) | Units of the tuning words; `+0x48` beyond the values 2/4/0 used for DP/DM measurement |
| [PMU](pmu.md) | Rail nibble fields at `0b..0f`; what reg `00` = `0x63` encodes; event-mask polarity of `07..09`; reg `32` pin 7 target; reg `35` (reads `0xe1`; times 120, unit unknown); reg `34` (`7c`/`0`/`54`, never read by any image); whether reg `33` bits 7:2 are charge current (label only); the block `a0..bf` (nonzero, only `b3..b7` equal `44..48`) and the other readable bytes (`23`, `43`, `58`, `5b`, `5e`, `7f`, `89`); where the seconds counter `5d:5c` starts |
| [ADC](adc.md) | Reg `44 = 72` fields (reads `0x66`); channel code 0; the channel-0 capture through `b3/b9/ba` with flag bit 8; the converter's own conversion time (only the software poll time, 249..3303 µs, was measured) |
| [RTC](rtc.md) | The two uses of bit 6 (reg `50` read mask versus reg `56` write in the bootloader; bit 6 reads set), the alarm IRQ bit, read atomicity across a rollover, where the seconds counter `5d:5c` starts |
| [Backlight](backlight.md) | Single-wire block: register `24` period units, status bits, registers `00/04/10` beyond the observed values (resting `0b06 / 0 / 7`, unchanged during a 15 s watch) |
| [Click wheel](clickwheel.md) | Control bits other than 21/22, the `0x3a980` timing word (a polled watch with it halved and doubled saw no packets at all),  flag bits 1/2 of `+14`, controller registers other than 0..2, the update-file layout, the provider of protocol `99722de2…` |
| [Accelerometer](accelerometer.md) | Why the first recovery write goes to slave `0x19` (the device NACKs `0x19`), sample-rate encodings of power fields 0..4 and of the rate field, what holds the interrupt pad low, the step size and static posture means (510..767 mg phase magnitudes), what the bytes `0x10..0x1b` hold |
| [SPI / NOR](spi-nor.md) | The literal `0x40618`, register `+0c = 6`, the all-ones writes to `+3c/+40` (the device shows both are 32-bit storage), CPOL/CPHA fields |
| [UART](uart.md) | RX, interrupt and flow-control registers (only init and TX are exercised; UART3's writable bits are measured); which UART the fifth DMA endpoint belongs to (its words `+00/+04` read 0 and the read does not hang) |
| [I2S](audio-i2s.md) | TX/RX control bitfields beyond the literals `0x03100099`, `0x0b000019`, `0x1000` |
| [Codec](audio-codec.md) | Registers the firmware writes but never reads (`0d/0e`, `12/13`, `18/19`, `20`), the `TestAudioIpod` routing tables; no register of the codec has been read on a device (the part NACKs every address in the resting state) |
| [Headphone controller](headphone-interface.md) | Polarity of status reg `0c` bit 3 (OSOS reads 1 = inserted, the diagnostics print 0 = detect), the remote/microphone protocol beyond detection; no register has been read by index on a device (only the address ACK and one raw byte, `0x01`) |
| [FM radio](fm-radio.md) | Commands `80/81` beyond "antenna switch", the patch stream, property `1404` (10 in OSOS, `0x14` in the diagnostics), RF units; the tuner NACKs `0x63` in the resting state, so no response byte has been read on a device |
| [Camera interface](camera-interface.md) | Format modes other than 1/2/3, auxiliary block masks (`+04 = 0x98000001`), input signal polarity |
| [Sensors](camera-sensors.md) | Meaning of most of the 240 vendor register writes; why the diagnostics 7739 table is a different register set |
| [Video encoder](video-encoder.md) | Whether the byte reversal of a word reaching SDRAM through table RAM and a mode-5 copy happens at the table-RAM store or in the copy, why mode-5 copies of 64 and 65 words stop the device while up to 63 complete (larger sizes untested), bitstream engine bits `+20/+50/+dc/+f0`, picture engine `+168..+184`, mode-engine words `+04[31:26]` and `+08`, what `0x550174` accumulates, host `904/908/910` beyond their formulas, the slice-limit unit, the embedded processor's core and clock, local RAM size, DMA modes 3/7 (with a whole `014` they start, stay silent and move no data) and whether the processor can copy system memory in |
| [H.264 decoder](video-decoder.md) | Status bits beyond the ones polled, the per-entry type byte that adds `0x8080` to a reference-list entry, which sub-block the `0x3e0` reset form resets (the written bits read back 0 within 2 µs), whether the CABAC/B/interlace/High-profile modes programmed by the iPod OS decode correctly on the silicon |
| [JPEG encoder](jpeg-encoder.md) | The gate that enables it (reads 0 and holds no write while it is closed), pixel formats other than the one used, control fields written as constants |
| [Compositor](display-compositor.md) | Per-layer nibbles in `010` (diagnostics) versus background use (OSOS; the register holds 12 bits, enough for either), filter-threshold classes, fields named by bit position only |
| [LCD controller](lcd-controller.md) | Registers `18/68/78/7c/88` (`78` does not change the DMA transfer time), the fields of `20` (raising it from `11` to `22` lengthens a transfer by about a third), every LCDCON bit |
| [LCD panels](lcd-panels.md) | Why the high byte (bits 15:8) of a read-back pixel is unreliable, why the red-ramp read-back layout differs from the other patterns, and the compositor-picture read-back |
| [GPU capabilities](gpu/capabilities.md), [3-D graphics](gpu/mbx.md), [vertex instruction set](gpu/vgp-lite-isa.md), [driver walk-through](gpu/submission-driver.md) | Vertex processor: GPU-Q03 the cause of the stop when `a0` is read one or two instructions after `arl` (distances 1 and 2 stall in stages 2 and 9 for both sources; the index sum reads modulo 128 up to 190 and zero from 195, limit 191..194 not run); GPU-Q08 the function of range word bits 31:24 (no effect found); GPU-Q09 fog factors other than 1, `o4` with a second texture unit and `o5` clip distances; GPU-Q10 whether `inf − inf` gives nan or infinity (`0 × inf` gives a nan); GPU-Q11 which denormal operand forms `add` and `mul` read as zero (a denormal constant times 2^100 and two denormals added read 0), and the other opcodes; GPU-Q13 why frames of two or more identical quads do not complete (also 2 to 12 quads of an 8-instruction program), why add chains into an unwritten temporary read a constant 3 times the exact excess (the 125- and 250-add chains clamp to 255), and the most instructions in one stage (about 0.108 us per dependent instruction measured). Answered: GPU-Q01 (the twelve no-result opcodes have no other observable effect), GPU-Q02 (no flow control; loop field N runs the body N + 1 times), GPU-Q04 (`a0` = −1 reads zero), GPU-Q05 (`r14` reads 0), GPU-Q06 (word 1 bit 13 is index bit 5), GPU-Q07 (bank 3 is a fixed vector), the add rounding of GPU-Q11 (nearest-even) and GPU-Q12 (colour byte = floor(256 c) minus 1 above 128). Renderer: GPU-Q15 texel alpha delivery and the environment word's nibble decoding (the colour-mask field explains the missing blue); GPU-Q16 depth (the test works inside one frame with `0x6dc` = `0x3f800001`; any memory buffer, its format and the other functions are open); GPU-Q17 blend factors against a destination, logic-op codes and the partial colour mask (alpha-test functions answered; a mask-1 state packet before a second primitive changed nothing); GPU-Q19 trilinear, PVRTC decode, combiner; GPU-Q21 anti-aliasing coverage; GPU-Q22 hardware sources of `0x1`, `0x2`, `0x200`, `0x8000` (only CPU stores set them, `0x20` also comes from a full parameter memory; `0x80` and `0x400` have known sources); GPU-Q23 the identities of the blocks at `0x39400000` and `0x3d500400` (static words and two plain read/write words); GPU-Q24 MMU control bits 16 and 24, the meaning of the flush page numbers and page-table entry flags; GPU-Q25 parameter-memory exhaustion (paced scenes raise `0x20` after 67 quads at 3 pages and 134 at 5 and the core stops taking the stream; what releases it and whether a scene then completes is open; 160 unpaced quads stopped the unit at 3 and 5 pages, not at 6, 7 and 31); GPU-Q26 the early 3.25 ms geometry wait (did not repeat in 102 frames); GPU-Q28 whether enable bit 15 gates interrupt 53 (the line follows status AND enable with enable words `0x8775` and 0; a driver with `0x8775` received three interrupts per frame); GPU-Q29 whether a context load restores vertex state; GPU-Q30 what clip-plane bits 21..25 read (`o5` x and y clip with no enable bit, z with bit 20, w never alone; `o4`, `o6`, `o7` never clip, a write to `o8` draws nothing); GPU-Q32 the mechanism of state word 0 bits 3 and 5; frames of two or more primitives without a state packet between them do not complete (what lets the second primitive complete); GPU-Q33 the smallest recovery cycle count (1 cycle: events but no pixels; 16 cycles: works). Answered: GPU-Q14, Q18 (up to 200 x 120), Q20, Q27, Q31, Q34. Driver: GPU-Q35 power states and idle timers; GPU-Q36 behaviour of waits without a limit; GPU-Q37 which OS path issues the window-B command (the tail raises `0x400`); GPU-Q39 producers of the unseen flush-queue types and state fields; GPU-Q40 the internal effect of registers `0x804`, `0x808`, `0x80c`, `0x834` (visible effects measured; GPU-Q38 answered) |
| [Scaler](scaler.md) | The clock gate that enables it (id `0x40` leaves every register 0), status bit 1 polarity, `0c` bit 0, pairing of the source-origin halves; no frame has been run through it |
| [TV output](tvout.md), [scaler](tv-scaler.md), [mixer](tv-mixer.md), [encoder](tv-encoder.md) | Why `39300000` reads 0 with all three clocks on and 6 with the first off; most of the 398 written values: known as values and order, not as fields; format enums; which clock selectors (`06/44/45` on, `47` off) map to which gate bits |

## 2. Parts not identified from the firmware

| Device | What is known | What is not |
|---|---|---|
| PMU | D1759 family (driver name), I2C `0x73`, register map as used | exact part, thresholds (termination voltage, taper, recharge, thermal, timers) |
| Audio codec | CS42L55-compatible register map, I2C `0x4a` | exact part and revision, analog pinout |
| Speaker amplifier | command-only I2C `0x6f`, 36 gain codes; module named LM48557 | exact part, dB scale, wiring |
| Headphone/accessory controller | CD3282-style register map, I2C `0x39` | exact part, pinout |
| FM radio | Si47xx command set, I2C `0x63` | part and firmware revision |
| Accelerometer | LIS331DLM register map, WHO_AM_I `0x12`, I2C `0x09` | retail part suffix, mounted revision |
| Click wheel controller | Cypress (`0x104`) or Synaptics (`0x1288`), read at run time | which one a given unit carries; its firmware |
| Camera sensor | OV7692 or OV7739 by ID bytes | board population per revision |
| NAND | 18 geometry rows; one unit identified (Samsung, 4 CE) | other populations in the field |
| SDRAM | 64 MiB reported by the firmware | vendor, part, bus width |
| Serial NOR | SPI read/ID/status path in the ROM | whether any NOR is populated |
| LCD panels | five IDs with full command scripts | panel part numbers |
| Bus-fabric blocks | addresses and writes | block identities |

## 3. Physical and electrical facts

Not derivable from firmware; listed so they are not mistaken for decoded facts:

- Supply voltages beyond the PMU codes (the codes give 1200 mV core, 3000 mV
  LDO1/2/5/7, 1800 mV LDO9; actual rails are unmeasured), charge currents
  (the selector is a budget, not a measured current), battery thresholds as
  measured on a cell.
- Clock frequencies of every source (216/108/54 MHz and 274.67/137.33 MHz are
  derived from the PLL words, not measured), oscillator tolerance, PLL lock
  time.
- Pinouts: package pins, connector pins, pull strengths, drive levels, the
  panel data width, the wheel link's clock rate and edge polarity.
- Timing margins: NAND bus setup/hold, SDRAM stability, cache retention in
  sleep, self-refresh current, I2C bus speeds per divider.
- Analog paths: codec gains and biases, speaker impedance and power, headphone
  detection thresholds, TV output levels, backlight LED current and the
  luminance curve, sensor electrical limits.
- Anything measured on a device appears in the pages as "device" evidence.
