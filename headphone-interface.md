# Headphone jack and accessory controller

Jack status is read from a separate controller at **7-bit I2C address `0x39`**
(wire write address `0x72`)
and classic. The OSOS worker calls this accessory path "Mikey"; that is a name,
not a part number. The diagnostics module for it is `CD3282`; the chip ID is
register `07` = `51` or `52` (`diag CD3282.pe+0x4d8`, `TestI2CStress.pe+0xe90`).

## Bus operations and registers

`osos mem:0x08190350` locks the shared bus, sends a one-byte register index, then
reads one byte; it writes the output only when both transactions succeed.
`mem:0x08205186` chooses bus 0 for model `001c` revision <4, bus 1 for revision
>=4, from system descriptor word `+0x84`; any other model enters WaitForReset. The
diagnostics hard-code bus 1 (`diag CD3282.pe+0xcbc`); both diagnostics modules
assume the revision >=4 board.

| Register | Access | Meaning / values |
|---|---|---|
| `00` | W | OSOS idle setup writes `01`; the diagnostics idle setup writes `25` (`diag CD3282.pe+0x6a4`, called from `+0x3a4`). Command/mode register: diagnostics modes write `2d`,`af`,`2e` (mode 1), `2d`,`af` (mode 2), `65`,`66` (mode 4), `af` (mode 5); bit 4 is pulsed to sample `0c` bit 1; bit 7 cleared first (`diag CD3282.pe+0x6bc,+0x5bc`) |
| `01` | W | Diagnostics: bits 5:0 threshold, `38` at init, settable (`diag CD3282.pe+0x800,+0x838`) |
| `02` | RMW | Diagnostics: bits 6:3 = 3 (`18`) at init; bit 0 set in mode 1; bit 1 pulsed (set, wait, read `0c` bit 2, clear) (`diag CD3282.pe+0x7e4,+0x614`) |
| `03` | W | Idle setup writes `16` (OSOS and diagnostics); `00` = off in the diagnostics; bits 7:5 settable (`diag CD3282.pe+0x558,+0x80e`); mode-byte fields not decoded |
| `05` | W | Diagnostics: bits 4:0 = 31 (`diag CD3282.pe+0x820`) |
| `07` | R | Chip ID `51` or `52` |
| `08` | RMW | Idle setup ORs `df`, masking accessory events (event mask A; diagnostics idle value `df`, `diag CD3282.pe+0x4f4,+0x512,+0x558`) |
| `09` | RMW | Idle setup writes `(old \| dc) & ~03` (event mask B; diagnostics `or dc`, `and fc`) |
| `0a`, `0b` | RMW | Detect-level fields: `0a` bits 6:4, `0b` bits 4:2 and 7:5, combined into an 11-bit "Detect Level" (`diag CD3282.pe+0x770`); bit names not decoded |
| `0c` | R | Status. Bit 1 tone, bit 2 S0/short, bit 3 jack-inserted flag (polarity unresolved, see below) (`diag CD3282.pe+0x5bc,+0x614,+0x668`) |
| `0d`, `0e` | R | Event status, read twice between steps (read-to-clear inferred). `0d` bit 6 = SHORT; `0e` bits 3/4 = TxAck/open-mic (`diag CD3282.pe+0x5a0,+0x440,+0xbd8`); other bits not decoded |

These are byte register indices, not SoC MMIO offsets. `mem:0x0819f2ec` reads
`0c` and returns `value&8`. The worker calls the status wrapper at `mem:0x080181d8`
(stores nonzero as inserted) and branches on that flag at `mem:0x08018238`; the
zero path restores idle detection on removal. The wrapper ignores the read
function's error result, so a failed read must not be treated as a removal.

Polarity of `0c` bit 3 is unresolved. OSOS returns `value&8` as "inserted"
(`osos mem:0x0819f2ec`). The diagnostics GPIO test labels bit 3 = 0 "Headphone
Status: 0,detect" and bit 3 = 1 "1,no detect", the opposite; the plain `-2`/`hpdet`
print shows only the raw bit (`diag TestGpio.pe+0x1d62..0x1d70`, strings
`+0x1de8`, `+0x1e08`). That detect test (jack controller protocol
`4993c92a-7ade-41e8-a243-e6d403904813`: slot +0 write(reg,val), +4 read(reg,&val),
+0x38 status byte) does reg 3 `&= ~0x1c`, `|= 2`, waits 7000 us, then reads `0c`
bit 3 (`diag TestGpio.pe+0x1098..0x1176,+0x1930..0x1970,+0x1d2a..0x1d70`).

Idle initialization at `mem:0x0819f338` does the 08, 09, 03, 00 operations in
that order; the diagnostics idle sequence is the same for 08, 09, 03.

Interrupt line `MIKEY_INT_L` is read twice by `TestMikey`: AP side = SoC GPIO
`0xa0000` (port 10.0, `MIKEY_INT_C`, input cfg 0, level read), PMU side = PMU
diagnostics protocol pin 8 (configured with `0x210`, bit 0 read)
(`diag CD3282.pe+0x8dc..0x9a8`, `TestMikey.pe` strings `+0x10e4/+0x10fc`; `diag TestGpio.pe+0x137c..0x15f0`).
PMU reg `06` bit 2 = `MIKEY_INT_P`, read after `0e &= 5f` (`diag TestGpio.pe+0x1d78..0x1db8`).

Mikey init waits 20 ms (`Stall 0x4e20`) after enabling "device 0x42" through
DevicePowerManagement; device `0x42` is not in the board's 46-entry table, so the
call returns UNSUPPORTED and the wait is skipped (`diag CD3282.pe+0xa70`,
`DevicePowerManagement.pe+0x3cc..0x35e`).
 The OS interrupt routing and the accessory/remote classification are in the section below; the microphone negotiation and the remaining mask bits are not decoded.

## OS interrupt, event and button path

Observed in the OS code unless marked inferred. Routines: accessory task loop `osos mem:0x080181ac`, jack callback `0x0800149c`, classifier `0x08012b34`, button dispatcher `0x0819f3d4`, controller initialiser `0x0819c8b4` (entry sets `r0 = df` for the first mask write; the body starts at `0x0819c8b6`), event read `0x0819cb08`, modes `0x0819cb56`, button logger `0x0819c800`.

**Interrupt line and task.** The jack controller's interrupt output is read as GPIO pin `0x50` (port 10 bit 0, `MIKEY_INT_C`), configured as an input with a
callback (`osos mem:0x0801818a..0x08018190`, registration `0x0819f2a2`). The callback (`osos mem:0x0800149c`) only posts message `0x42` to the
accessory task. The task (loop at `osos mem:0x080181ac`) reads the pin first: pin low gives message `0x42` directly, otherwise it blocks for the next message
(`0x42` interrupt, `0x44` and `0x45` timer expiries). Task state lives at `osos mem:0x085516d0` (byte 2 = previous inserted flag, byte 6 = accessory class, byte 7 = last button). PMU reg `06` bit 2 is not read by the OS; the
line is not routed through the PMU event latches in OS use (no OS read of reg `06` other than the FireWire level).

**Insert/remove.** After each message the task calls the event read (`osos mem:0x0819cb08`: reads `0d`, `0e`, `0c` into a 3-byte buffer at `0x0866dc2c`, `0c` masked with `0x70`;
whether reading clears `0d`/`0e` is inferred from the repeated double read in every sequence, not shown) and then the status wrapper
(`osos mem:0x0819f2ec`: reg `0c` bit 3, nonzero = inserted). It compares with the stored previous state (`osos mem:0x080181d8..0x08018216`). On
removal it sends event id `0x0c`, button 5, up (`osos mem:0x08018250`) to release a pressed button and restores idle detection (`0x0819f338`). On insertion it
sets a re-arm flag, waits 60 ticks, clears message `0x42` and runs the controller initialisation (`0x0819c8b4`). A 200-tick wait (`osos mem:0x08018232`) precedes the removal/insertion handling; the tick unit of `0x08190a9c` was not established (milliseconds is the likely unit, inferred).

**Controller initialisation** (`osos mem:0x0819c8b6`): `08 |= df`, `09 |= dc`, `03 = 16` (after `00`-clear), then reg `02` bits 6:3 = `(20000 / 4570) - 1` = 3 (`osos mem:0x08002b78`),
reg `05` bits 4:0 = `113150 / 3650` = 31 (`osos mem:0x080029ec`), reg `01` bits 5:0 = `0x38` (`osos mem:0x0819c7da`), reg `00 = 01`, a 10-tick wait, two double event reads,
`09 &= ~18` (bits 4:3 unmasked, `osos mem:0x0819cb38`), two more double reads, then mode 1 (`0x0819cb56`). Mode 1 writes `00 = 2d`, pulses reg `03` bit 2 (clear then set,
`osos mem:0x081cd5d4`), re-reads events, a 10-tick wait, then `00 = af`; mode 2 writes `00 = 65`, the pulse, a 10-tick wait, then `00 = 66`; any other mode writes `00 = 00`. The values match the
diagnostic's (`01` threshold `38`, `02` bits 6:3 = 3, `05` = 31).

**Accessory classification** (`osos mem:0x08012b34`, run on message `0x42`): samples `0d`, `0e`, the 11-bit detect level, `0c`, and two probes that pulse `00` bit 4 / bit 6 and read `0c` bit 1 / bit 0
after a 50-tick wait (unit as above) (`osos mem:0x0819c760`, `0x08002b94`). The detect level (`osos mem:0x08002998`) is `0a` bits 6:4 (level bits 2:0), `0b` bits 4:2 (bits 6:4) and `0b` bits 7:5 (bits 10:8), so three 3-bit fields. Result:

| Condition | Class |
|---|---|
| `0d` bit 6 set (short) | 0, nothing usable attached |
| `0e` bit 3 set (TxAck), tone probe = 1: level `0x444` / `0x333` / `0x111` / `0x222` (1092 / 819 / 273 / 546) | 4 / 5 / 8 / 10 |
| `0e` bit 3 set, tone probe = 0: same levels | 2 / 6 / 7 / 9 |
| no TxAck, probe `bit 6` result set | 1 |
| no TxAck, probe result clear, tone probe = 0 | 11 |
| otherwise | 3 if the later tone probe is set, else 0 |

The class is stored in task state byte 6 (`osos mem:0x085516d6`) and selects the input route and idle handling (`0x0819f354`: classes 3, 4, 5, 8, 10 re-run mode 1,
others mode 2). The meaning of each class number as a product (headphones, mic headphones, remote, line) is not established (inferred only for class 1 being the plain-jack case).

**Button events** (`osos mem:0x0819f3d4`, called with mode 0 or 1; reads `0d` through `0x0819c750`):

| Source | Event passed to the button logger `0x0819c800` (id, button, state) | Meaning |
|---|---|---|
| `0d` bit 6 | id 5, button 0, down (state 0) | in-line switch pressed |
| `0d` bit 7 | id 6, button 0, up (state 1) | in-line switch released |
| `0c` bits 6:4 = 1 (class not 3) | id 7, button 1, down | remote button 1 |
| `0c` bits 6:4 = 2 | id 8, button 2, down | remote button 2 |
| `0c` bits 6:4 = 3 | id 9, button 3, down | remote button 3 |
| `0c` bits 6:4 = 4 | id 10, button 4, down | remote button 4 |
| `0c` bits 6:4 = 6 | id 11, last stored button, up | release |

The stored last button (task state byte 7, `osos mem:0x085516d7`) is the pressed button number. In class 3, `0c` codes `10/20/30/40` (bits 6:4 = 1..4) force a re-initialisation instead of a button event.
The logger prints "(%d) Button down (%d)" / "(%d) Button up (%d)" (`osos mem:0x0819c874`, `0x0819c87c`) and forwards the event to the registered consumer
(`osos mem:0x0819c96a`). The strings "HandleMikeyCenter", "HandleMikeyPrevious", "HandleMikeyNext" and "HandleMikeyVolume" exist (`osos mem:0x080514b8`, `0x08076f44`, `0x08076f58`, `0x08076f68`);
which button number maps to which name was not traced (inferred: 1 center, 2/3 next/previous or volume up/down).

## Interaction with audio

Headphone state controls output policy; PCM still goes through I2S2 and the
codec. The external amplifier shares this revision-dependent I2C bus.

Source 1 in the OSOS recorder calls accessory setup `mem:0x0819f354`; contacts
and bias voltages (TRRS pin assignment) are not identified.

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| I2C0/1 selection and address | `mem:0x08190350`, `0x08205186` | observed |
| Reg 0c bit 3 is the status flag; OSOS reads set as inserted | `mem:0x0819f2ec`, worker branches | observed (caller interpretation) |
| Diagnostics label bit 3 = 0 "detect", bit 3 = 1 "no detect" | `diag TestGpio.pe+0x1d62..0x1d70` | observed; polarity unresolved |
| Chip ID reg 07 = `51`/`52`; diagnostics idle reg 00 = `25` | `diag CD3282.pe+0x4d8,+0x6a4` | observed |
| Diagnostics register use for `01`..`0e` | `diag CD3282.pe+0x4f4..0xc9c` | observed (access order); bit names from `TestMikey` strings |
| Idle literals | `mem:0x0819f338` | observed; some mask meanings unknown |
| `0x39` on bus 1 acknowledges a one-byte read and an address-only write; a read without register index returns `0x01` | device test (bus scan in two modes) | device; no register was read by index, so the chip ID `07` was not checked |
| Jack interrupt = GPIO pin `0x50` (port 10 bit 0), callback posts message `0x42` to the accessory task | `osos mem:0x0801818a`, `0x0800149c`, `0x080181ac` | observed |
| Event read of `0d`, `0e`, `0c` (`0c` masked `0x70`) | `osos mem:0x0819cb08` | observed |
| Idle values `08 \|= df`, `09 \|= dc`, `03 = 16`, `00 = 01`; modes `00 = 2d/af` and `65/66` | `osos mem:0x0819f338`, `0x0819cb56` | observed |
| Init values `01` bits 5:0 = `38`, `02` bits 6:3 = 3, `05` bits 4:0 = 31, then `09 &= ~18` | `osos mem:0x0819c8b4`, `0x08002b78`, `0x080029ec`, `0x0819c7da` | observed (the divisor inputs 20000 and 113150 are literals at `0x0819c904`, `0x0819c908`); equal to the diagnostics' values |
| Accessory class from detect level `0x444/0x333/0x111/0x222`, TxAck, tone probe | `osos mem:0x08012b34`, `0x08002998`, `0x0819c760`, `0x08002b94` | observed; class meanings not established |
| Button codes: `0d` bit 6 down / bit 7 up (button 0); `0c` bits 6:4 = 1..4 down, 6 = release | `osos mem:0x0819f3d4`, `0x0819c750`, `0x0819c8a4` | observed; names not mapped |
| Remote/mic protocol bits and the consumer of the button events | accessory worker partly traced | partly decoded |
| Bit names of `0a`/`0b` fields and `0d`/`0e` bits other than 6/3/4; whether `0d`/`0e` clear on read; slot +0x38 provider (`fwdetect` status byte); DevicePowerManagement ids `0x3d`, `0x3f` consumers | `diag CD3282.pe`, `TestAudioIpod.pe` | not decoded |
