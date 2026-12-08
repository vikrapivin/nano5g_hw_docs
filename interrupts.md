# Interrupt controllers: VIC and GPIO interrupt groups

Two VIC instances route up to 64 numbered sources to the CPU. A separate GPIO
interrupt block groups pin events before they enter the VIC. Four layers must
each be cleared: peripheral pending state, GPIO-group state, the VIC side-clear
words, and VIC end-of-interrupt.

Evidence: the boot ROM, the restore
dispatch routine (`disk mem:0x08044054`).
Register names follow the PL192-style interface used by the firmware.

## VIC registers

`V(n)=0x38e00000 + n*0x1000`, n = 0, 1. Sources 0..31 use VIC0; 32..63 use
VIC1 with local bit `source-32`. 32-bit accesses.

| Offset | Register | Evidence |
|---|---|---|
| `+0x000` | IRQSTATUS | pending-IRQ test; restore `0x08044054` |
| `+0x004` | FIQSTATUS | ROM FIQ dispatch `0x2000159c` |
| `+0x008` | raw pending | interface name; source polarity unknown |
| `+0x00c` | IRQ/FIQ selection | ROM `0x200013d8` writes zero |
| `+0x010` | interrupt enable | set bit enables the source. Restore `vic_enable_line` `0x08044038` / `irq_enable` `0x0804d62c`, bootloader `bootloader InterruptController.pe+0x2a0` |
| `+0x014` | interrupt enable-clear | write bit disables the source (restore `vic_disable_irq` `0x08043fc0`, bootloader `+0x254`); reset writes `0xffffffff` |
| `+0x018/+0x01c` | software interrupt set/clear | defined by the VIC interface; firmware use not established |
| `+0x020/+0x024/+0x028` | protection, software priority mask, daisy priority | interface only; semantics not validated |
| `+0x100 + 4*i` | vector slot, i=0..31 | restore init stores numeric source IDs; ROM stores callback addresses |
| `+0x200 + 4*i` | vector priority | layout from headers; priority policy not established |
| `+0xf00` | selected vector / EOI | read selects the vector; write completes service. ROM init writes 0 (`0x200013d8`) after the reset entry wrote `0xffffffff` (`0x200000bc/0x200000c8`); the ROM IRQ handler writes no EOI. Restore dispatch writes `0x01010101`, bootloader dispatch writes `0xffffffff` |
| `0x38e02008` | VIC0 source-side clear | write `1<<source` during dispatch |
| `0x38e0200c` | VIC1 source-side clear | write `1<<(source-32)` during dispatch |

The side-clear words are outside both VIC windows and are not the standard
`INTENCLEAR` (which masks a source). "Edge clear" describes their firmware use;
integration semantics unknown.

## Startup and dispatch

Restore init `mem:0x080440b0` masks both VICs and writes the vector slots. The
dispatcher `0x08044054`:

1. Check VIC0 IRQSTATUS, otherwise VIC1.
2. Read `VICADDRESS`.
3. Call the registered callback.
4. Clear the side word.
5. Write EOI.

ROM init `0x200013d8` also clears IRQ/FIQ selection and initializes the
GPIO-group handlers. A driver acknowledges its own pending condition before
the final VIC completion.

ROM IRQ handler `0x20001570` calls the function returned in VICADDRESS. Its
FIQ path `0x2000159c` appears to re-test VIC0 in the branch meant for VIC1
(firmware behavior). At handoff the CPU IRQ/FIQ mask still matters even with
sources enabled. Bds's CPU teardown does not mask all VIC sources.

## Source assignments

| VIC source | Block | Evidence |
|---:|---|---|
| 0,1,2,3,31,32,33 | GPIO groups 6,5,4,3,2,1,0 respectively | ROM init/group ISR map; restore uses groups 0..4 |
| 7 | bootloader timer 5 tick | `bootloader Timer.pe+0x2fc/+0x408` |
| 8 | general timer dispatcher | `disk mem:0x0802f51c`, registration `0x08031844` |
| 16,17 | DMAC0, DMAC1 | restore ISR `0x0802efb0/0x0802efb4`; device test: a 4 KiB PL080 memory copy with the terminal-count interrupt enabled raised raw VIC0 bit 16 (DMAC0) or bit 17 (DMAC1) and the bit stayed high in every sample until the terminal-count status was cleared |
| 19 | USB OTG | restore `0x08048adc` |
| 20 | NAND controller (FMC) flags, enabled through `FMC+0x044` (command, address, data, DMA, status latch; not ECC) | device test: raw VIC0 bit 20 follows `FMC+0x044` bits 0, 1, 2, 11, 12 while the flag is pending and drops with the acknowledge; see [NAND controller](nand-fmss.md) |
| 21,22 | I2C0, I2C1 | restore registration `0x08031844` |
| 23 | click wheel | OSOS wheel thread `0x080005f0`, ISR `0x08000534` |
| 29 | DMA block `0x38800000` | restore ISR `0x0802ef7c` |
| 50 | USB PHY | restore `0x080726c0`, ISR `0x08038c51` |
| 52 | PMU single-wire interface ([backlight](backlight.md)) | restore `0x080720b0` |
| 53 (`0x35`) | MBX Lite 3-D core | OSOS install `0x082a19ac` (VIC1 bit 21); handler table entry `0x2200e9f0`; device test: status AND enable drives VIC1 raw bit 21 (level): 0 at idle, 1 from geometry done until the acknowledge (no handler installed) |
| 54 (`0x36`) | FMSS sequencer completion (restore OS binding) | restore `0x08054cc8`; device test: VIC1 raw bit 22 reads pending at the end of 27,869 of 29,019 sequencer runs, for both start words, and is not accepted by the sequencer's interrupt-line wait |
| 57 (`0x39`) | camera interface | diag `IspDriver.pe+0x60c` installs the handler; it sets Scaler `0x39000004 \|= 1` when CAMIF `+44` bit 0 is set, then clears `+44` and `+40` (`+0x5e8`) |

Video, NAND and other driver IRQs are in their subsystem references. Raw pending reads of VIC0 bits 5 (always), 8 and 19 (intermittent) and VIC1 bit 22 are present in the baseline of device tests that use none of these sources, so a single raw read cannot attribute them to the source under test. VIC1 lines 32 and 33 read pending only while the external input behind their GPIO group is driven low (device test). Two idle samplings of the raw pending words with a tight read loop for 50 ms (52,154 and 49,805 reads) with the VIC0 enable mask at `0x000b0100` (lines 8, 16, 17, 19) and VIC1's at 0: VIC0 raw `0x00000020` before and after (line 5 high in every read); line 19 went high during the window in both samplings and line 8 in one; no VIC1 line was ever set (device test). The same 50 ms sampling around a DMAC0 copy and around a DMAC1 copy (about 51,000 reads each, enable words `0x000b0100` and `0x000a0100`) saw the same background: line 5 high in every read, line 8 and line 19 rising during the window and low again at its end, and no VIC1 line; the only additional line was 16 (DMAC0) or 17 (DMAC1), high in every read after the copy (device test). The eight edge-latch words `0x38e02000..0x38e0201c` all read 0 at idle.
Header constants labelled `TBC` in related chips are not confirmed routing.

## GPIO interrupt controller

Base `G=0x39700000`, seven groups `g=0..6`, 32 bits per group.

| Offset | Operation | Meaning |
|---|---|---|
| `+0x00` | bits 25:24 set by the diag IRAM sleep code before WFI; bits 10:9 (`0x600`) cleared by the `TestHighPower` low-battery stop before WFI | meaning unknown (`diag IramRoutines.pe+0xbb8..0xd0c`, `TestHighPower.pe+0xeb0..0xec0`) |
| `+0x80+4*g` | read/modify; ISR may toggle a bit | polarity / active level. Toggling emulates both-edge handling; truth table not decoded |
| `+0xa0+4*g` | read status, write bit one | pending status and acknowledge (W1C) |
| `+0xc0+4*g` | set/clear enable bits | per-pin interrupt enable |
| `+0xe0+4*g` | event type | header names suggest edge=0 / level=1; per-pin configuration not known |

Device read-back at rest (device test): `+00` reads `0x01021002`; flipping each of bits 9, 10, 24 and 25 (the bits the firmware touches before WFI) and writing the word back showed that all
four hold a written value (mask `0x03000600`), and every restore read back `0x01021002`; the other bits were not flipped. The seven words of each group array, `+80..+98`, `+a0..+b8`,
`+c0..+d8` and `+e0..+f8`, all read 0, twice in a row.

GPIO interrupt numbering (7*32 slots) differs from GPIO pad numbering
(18*8 pads). The pad-to-group wiring map is not recovered. The GPIO interrupt
registration table is separate from pinmux commands.

PreEfi zeros `+80`/`+c0`/`+e0` and writes all ones to `+a0` for all groups.
Restore `0x08040bc8` uses these nonzero defaults:

| Address | Value |
|---|---|
| `0x397000c0` | `0x00000040` |
| `0x397000c8` | `0x80000000` |
| `0x397000cc` | `0x00010000` |
| `0x397000e8` | `0x80000000` |
| `0x3970008c` | `0x00010000` |

Restore `0x080409f8` clears status at `0x397000a0/a8/ac` with all ones. The
physical signals behind these masks are not identified. ROM group handlers
dispatch a set bit through the RAM table at state offset
`+0x19c + group*0x80 + bit*4` (software table, not MMIO).

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| Two VICs, side-clear and EOI sequence | ROM `0x200013d8/0x20001570`, restore `0x08044054` | observed; timing not measured |
| Vector register holds a number (restore) or a callback (ROM) | restore init vs ROM dispatch | observed |
| Seven GPIO groups and per-group offsets | ROM `0x200011f0..0x20001614`; restore `0x08071ae8/0x08071b50` | observed |
| Wheel IRQ 23 | OSOS `0x080005f0` | observed |
| Camera IRQ 57 handler in the diag | `diag IspDriver.pe+0x5e8/+0x60c` | observed |
| `0x39700000` bits 25:24 / 10:9 touched before WFI | `diag IramRoutines.pe+0xbb8..0xd0c`; `TestHighPower.pe+0xeb0` | observed; meaning unknown; device test: the word reads `0x01021002` and all four bits hold a written value |
| Pad/source wiring | no complete map | unknown |
| FMC flags raise VIC0 line 20 through `FMC+0x044` | per-bit routing, 3 of 3 repetitions; interrupt-line wait on line 20 passes in 5..10 us for DMA, command and status flags | device test |
| Sequencer line 54 reads pending at END | 27,869 of 29,019 runs | device test; no accepted wait on it |
| A DMAC0 or DMAC1 memory copy with terminal-count interrupt raises raw VIC0 bit 16 or 17 respectively and keeps it high until cleared; lines 5, 8, 19 behave as at idle | device test (two 50 ms windows) | device |
| GPIO interrupt block at rest: `+00` `0x01021002` (bits 9, 10, 24, 25 hold writes), the 28 group words read 0 | device test (29 words; 4 flips with restore) | device |
| At idle, VIC0 raw bit 5 is high in every read; bit 19 goes high within 50 ms in two of two samplings, bit 8 in one; no VIC1 line; edge-latch words `0x38e02000..1c` read 0 | device test (two 50 ms samplings of about 50,000 reads; eight words) | device |
