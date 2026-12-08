# FMSS sequencer: instruction set, events, registers and programs

The NAND controller (`FMC`, MMIO `0x38a00000`; register map in
[NAND bus controller and FMSS](nand-fmss.md)) contains a small programmable
sequencer that Apple's driver calls the "M2 engine" / FMSS. The CPU writes
parameter words, points the sequencer at a program in system memory, starts
it and waits for a completion interrupt; the program itself drives chip
select, NAND command/address cycles, status polls, the two sector buffers and
two parity buffers, the BCH engine and the controller's own DMA into system
memory. One start handles a whole list of pages over up to eight chips.
The sequencer does not use the PL080 DMA controllers.

The microcode is not ARM code. Everything below was recovered from the
program bytes, from the CPU code that starts and services the sequencer, and
from the dataflow inside the programs, and from device tests that run probe
programs on the sequencer and read back registers, buffers and timing. There
is no data sheet.
Evidence tags: **obs** = seen in the bytes or in named CPU code (address given);
**inf** = inferred from the instruction stream and its callers;
**dev** = measured by a device test (a test program run on the sequencer).

Coordinates: citations use the standard forms. `bootloader NandReadOnly.pe+0xN`
is an offset into the N33 bootloader NandReadOnly module (flat PE); the DFU
loader module `wtf NandReadOnly.pe` has the same bytes at the same offsets;
`disk mem:0xN` is the restore/disk OS image and `osos mem:0xN` the iPod OS image.

## Encoding (obs)

Every instruction is eight bytes, two little-endian words:

```
word0 = opcode << 24 | R << 16 | arg (u16)
word1 = imm (u32)
```

- The program counter is a byte offset from the start of the program; branch
  targets (`imm` of `bz`/`bnz`) and the fault vector are byte offsets. Programs
  are placed at an eight-byte-aligned bus address written to `FMSS_PROG`
  (`FMC+0xc04`) and D-cache-cleaned by the CPU before the start (obs:
  _m2fmssInit `bootloader NandReadOnly.pe+0x591c`, `disk mem:0x08054cc8`).
- Eight 32-bit registers `r0..r7`. They are CPU-visible as `FMC+0xc18..0xc34`
  (stride 4). The CPU writes `r5/r6/r7` (`0xc2c/0xc30/0xc34`) as inputs of the
  boot-page programs and reads `r6` (`0xc30`, `FMSS_SEQ_RESULT`) after END
  (obs: m2fmssReadBLPage `disk mem:0x08055586..0x08055590`,
  m2fmssWriteBLPage `disk mem:0x08055ad6..0x08055ae0`; result reads in
  m2fmssReadPages `disk mem:0x0803a7c0`, m2fmssWritePages `disk mem:0x0803b12a`,
  m2fmssEraseSingleBlock `disk mem:0x080549a2`).
- `arg` of an MMIO operation is a 12-bit offset from the FMC base
  (`0x000..` FMC, `0x800..` ECC, `0xc00..` FMSS, `0xd00..` parameter RAM).
- Re-assembling the six programs from their decoded instruction streams
  reproduces every copy in every image byte for byte (18 copies; obs).

## Opcodes (obs for the encoding and the counts; semantics inf)

Seventeen opcode values occur in the six distinct programs; no other value
occurs in any copy (obs: opcode histogram over the 1,372 instructions of the
six programs, counted from the image bytes).

| op | mnemonic | semantics (inf) | count |
|---|---|---|---:|
| `00` | `end` | Stop; raise `CS_IRQ` bit 0; `r6` is presented as `FMSS_SEQ_RESULT`. Both words zero. | 12 |
| `01` | `wr [REG], #imm` | `MMIO[arg] = imm` | 450 |
| `02` | `st [REG], rR` | `MMIO[arg] = rR` | 137 |
| `03` | `ldi rR, [rA]` | `rR = mem32[rA]` (system memory through a bus-address pointer held in `rA`) | 24 |
| `04` | `ld rR, [REG], mask` | `rR = MMIO[arg] & imm` (`imm = 0xffffffff` reads the whole word) | 198 |
| `05` | `movi rR, #imm` | `rR = imm` | 33 |
| `06` | `mov rR, rA` | `rR = rA` | 9 |
| `07` | `wait EVT[, arg, mask]` | Block until event `R` fires (table below); event 12 also takes `arg` and `imm` (status-byte test) | 138 |
| `0a` | `and` | ALU, see operand rule | 42 |
| `0b` | `or` | ALU | 75 |
| `0c` | `add` | ALU | 43 |
| `0d` | `sub` | ALU | 21 |
| `0e` | `bnz rR, label` | `if (rR != 0) pc = imm` | 42 |
| `11` | `sti [rA], rR` | `mem32[rA] = rR` | 41 |
| `13` | `shl` | ALU (shift amount in `imm` or in a register) | 42 |
| `14` | `shr` | ALU | 53 |
| `17` | `bz rR, label` | `if (rR == 0) pc = imm`; a `bz`/`bnz` pair on the same register is an unconditional jump | 12 |

Per-program counts: READID 46, READ 547, BLREAD 120, ERASE 94, WRITE 456,
BLWRITE 109 instructions; every program contains exactly two `end`
instructions (normal end and fault-handler end).

### Opcodes outside the six programs (dev)

The sequencer decodes opcodes `0x00..0x19` and `0xff`; `0x1a..0xfe` are
undefined. Device test: all 19 values `00..07`, `0a..0e`, `11`, `13`, `14`,
`17`, `18`, `19` run as described here (531 of 531 test programs gave the
predicted end state, result registers and scratch words; `18` and `19` occur in
none of the six programs). The remaining defined values were run with three
operand forms and in every pending state (command, address, DMA, ECC, status
latch):

| op | behaviour (dev) | side effect |
|---|---|---|
| `08` | no-op-like; completes in 6..7 us in every state. With `R` = 0..7 it ends, with `R` >= 8 it stalls and faults | `FMSS_C14` 0x7f -> 0xff |
| `09` | waits for raw VIC line N (see "Interrupt-line wait"): N = 5 and 8 pass in every state, others fault after the idle timeout | none |
| `0f` | does not end in an idle engine (fault after the idle timeout, or no end inside the host window); in pending states the result depends on the operand form (ends in the command and status states, faults in the address and ECC states); the operand words are latched in `FMSS_C40`/`FMSS_C44` | `C08`, `C40`, `C44` |
| `10` | signal: ends at once with `CS_IRQ` = 3 (END plus bit 1) | `CS_IRQ` bit 1 |
| `12` | pause: stops with `CS_IRQ` = 8, `FMSS_C08` = 0xa, `C40` = `op<<24 \| R<<16 \| arg`, `C44` = `imm`; resumes only when the CPU writes `FMSS_PC` = pause address + 8 and starts again (ends 2.0 ms after a delayed resume); writes of `C0C`, `C08`, `C40`, `C14`, `C10`, `C38`, `C50`, `C58` or `D60` alone never release it | `C08`, `C40`, `C44` |
| `15` | timer wait: ends after 122.1 ms with `CS_IRQ` = 1 whatever the operands and pending state | `C14` 0x7f -> 0x00 |
| `16` | event jump: in an idle engine it faults after the idle timeout; with a pending event it ends with `CS_IRQ` = 1 after jumping to the `FMSS_C4C` vector without raising the fault bit (15 of 15 pending-state cases); `C08` = 0xb while it stalls | none |
| `18` | register-window load: `rR` = the word at window offset `arg` (12 bits); with `R`, `arg`, `imm` all 0 it hangs | destination register |
| `19` | register-window store: writes the window word (parameter RAM words verified) | parameter word |
| `ff` | no-op; an all-ones word (erased program memory) ends in 11 of 11 cases | none |
| `1a..fe` | undefined, not trapped (229 values): the engine stalls on the instruction like an unmet `wait` and faults after the idle timeout (median 122.6 ms, range 122.3..125.2 ms; 1130 of 1130 cases with a count-1 timeout fault after 1.1..4.0 ms); no pending event releases the stall | only the fault bookkeeping (`C10`, `C4C`, `C50`, `C58`, `C5C`); no register, scratch or parameter word changes |

There is no illegal-instruction trap: the fault of an undefined opcode is the
timeout of an unmet wait, reached with the program counter held on the
instruction, and with `FMSS_C58` bit 2 clear the program continues after the
faulting instruction. The nine values `08 09 0f 10 12 15 16 18 19` and `ff` are
not decoded from any program in these images; their names above describe the
measured behaviour only.

**Execution details (dev).** Shifts saturate: a count of 32 or more gives 0 for
`shl` and `shr`, immediate or register form; `shr` is logical; `add` and `sub`
wrap at 32 bits. `ld rR, [REG], mask` returns `value & mask`. `ldi` and `sti`
use the word-aligned-down address (`[base+2]` reads the word at `base`;
`[base+0x81]` stores to `base+0x80`). The offset of `wr`/`st`/`ld` is 12 bits;
a parameter-RAM pointer ignores its high bits (`0xd00` and `0x1d00` address the
same word). Branch targets ignore their low three bits (instructions are eight
bytes) and reach 15 bits of byte offset without wrap; an `imm` bit 31 is
ignored. `ld r, [0xc38]` reads the program counter of the executing
instruction; `wr`/`st` to `0xc38` jumps. `bz`/`bnz` use only `R`; `arg` is
ignored. There are no hazards between consecutive register-writing and
register-reading instructions. Cost per instruction: `movi`, `mov`, `add`,
`nop` about 29..32 ns (one cycle; a two-instruction loop measures 32.8 ns per
instruction), `08` +7 ns, `ld`/`wr` of a parameter-RAM, FMC or ECC word 57..58
ns, `sti` 87..95 ns, `ldi` 172..205 ns; program memory in SDRAM or SRAM costs
the same.

**Register selectors above 7 (dev).** Register fields name `r0..r7`; larger
values are defined as follows (744 selector cases, no deviation):

| field | selector | effect |
|---|---|---|
| destination of `movi`/`mov`/ALU | 0..7 | that register |
| | 8 | the program counter: the result is a jump target |
| | 10 | the result is written to all eight registers |
| | 9, 11..255 | result discarded, no register changes |
| source in `arg` | 0..7 | `r(n)` |
| | 8 | byte address of the executing instruction |
| | 10 | the destination register of the same instruction |
| | 9, 11..255 | `r0` |
| `bz`/`bnz` register | 0..7 | tested register; 8 and above never branch |
| address of `ldi`/`sti`/`pld`/`pst` | 0..7 | `r(n)`; 9..255 and 10 use `r0` |
| `jr` target register | 0..7 | `r(n)`; 9..255 use `r0`; 8 loops on itself |
| `st` source | 8..255 | the last value carried on the register-read path, not `r0` |

Selector bits above bit 7 (`0x103`, `0x808`, `0x8003`, `0xff03`) read the value
last carried on the register-read path (after `movi r3`: `r2` = the value of
`r3`; after `ld`, `st`, `wr` or no predecessor: 0), not the register named by
the low bits.

**ALU operand rule (inferred).** For `and/or/add/sub/shl/shr`:
`imm != 0`: `rR = r(arg) OP imm`; `imm == 0`: `rR = rR OP r(arg)` (register
form). The alternative model (`imm != 0`: `rR = rR OP imm`, `arg` ignored)
was rejected by a dataflow check over all programs: under the documented rule
no instruction reads a register that was never defined and no definition is
dead, under the alternative both occur. A device test confirms the rule
(`add` with `imm` 0 gives `r2 = r2 + r1`; 531 of 531 test programs of the
common opcodes match).

**Branch encoding (obs).** `bz`/`bnz` carry the register in `R` and the target
byte offset in `imm`; `arg` is zero.

## WAIT events (inf)

A `wait` blocks until the controller event numbered by the `R` field fires.
The event numbers were matched to the `FMC_STATUS` (`FMC+0x048`) bits that the
program acknowledges immediately afterwards; `FMC_STATUS` is write-1-to-clear,
so every `wait` is followed by `wr [FMC_STATUS], #bit`.

| event | meaning | acknowledged with |
|---:|---|---|
| 0 | command byte sent (`FMC_STATUS` bit 1) | `wr [FMC_STATUS], #0x2` |
| 1 | address cycles sent (bit 2) | `#0x4` |
| 2 | DMA transfer done (bit 20) | `#0x100000` |
| 3 | data transfer done (bit 3) | `#0x8` |
| 4 | ECC engine done | `ECC_STATUS` write 1 (`FMC+0x810`) |
| 5 | status latch: the NAND status byte was latched by `FMCTRL1 = 0xca` (`FMC_STATUS` bit 23; `FMSS_C50` bit 5) (dev) | `#0x800000` |
| 11 | always true: passes in every state (dev) | none |
| 12 | NAND status poll: after `FMCTRL1 = 0xca` the controller latches the NAND status byte into `FMC_NSTAT` (`FMC+0x04c`); the wait completes when `(FMC_NSTAT & arg & mask) != 0` (dev, 18 of 18 cases; the equality `(NSTAT & mask) == arg` is excluded: arg 0x00 / mask 0x00 times out, arg 0x60 / mask 0x40 and arg 0x41 / mask 0x41 pass with NSTAT 0xe0). Used with mask/arg `0x40` (status bit 6 READY after command 70h) and `0x20` (bit 5 ARRAY READY after command 78h) | status-bit acknowledgements `#0x800000`/`#0x1000000` |

Pass rules measured on the device (dev):

- With nothing pending only event 11 passes (7 us). Events 0..10 and 12..15
  time out. A pending flag releases its own event: command (`FMSS_C50` bit 0)
  event 0, address (bit 1) event 1, DMA (bit 2) event 2, ECC (bit 4) event 4,
  status latch (bit 5) event 5. Event 3 (data) was released by none of the
  tested states (no data phase was left pending).
- Events 6..10 and 13..15 never passed in 192 cases that varied the pending
  source (unacknowledged DMA, data and parity reads, FIFO latches, FMC
  interrupt enable, ECC encode and decode results, chip-enable selection, CPU
  writes to the control words, VIC soft lines, signal pending). Event numbers
  above 15 (27, 0x8b, 0xff) never pass; only the low four bits would be
  decoded, yet 27 does not alias to 11.
- The pending flag stays set after the wait (sticky): the same event waited
  twice without acknowledgement passes twice. After an acknowledgement a second
  wait on command, address or DMA times out; ECC and status pass at once.
- A wait that is not satisfied does not depend on the chip-enable selection.
- Reading `FMC_STATUS` or `FMC_NSTAT` clears no flag.

A timed-out `wait` raises the fault bit after a hardware timeout (next
section). Whether the program then jumps to the vector in `FMSS_C4C` is set by
`FMSS_C58` bit 2: with it set the program continues at the vector (dev); every
program's prologue writes its fault handler's byte offset there and sets
`FMSS_C58` = 4, and the handler ends the program with a fault code (see
below). Nothing in the CPU code reads `FMSS_C4C` back.

## Timeout and fault behaviour (dev)

**Timeout length.** The hardware timeout of a stalled instruction (an unmet
`wait`, an undefined opcode, `09`, `0f`, `16` in an idle engine) is set by the
start word: bits 15:8 are the count `N`, bits 7:4 the prescaler exponent `x`,
bit 2 enables the timeout. With `x` >= 0xb (the start words `0xffb5` and
`0xfff5` use `0xb` and `0xf`) the fault is raised after
`430 us + 477.2 us * (N + 1)` for `N` >= 1: `N` = 1, 2, 3, 7, 0x10, 0x20,
0x40, 0x80, 0xfe, 0xff give 1384, 1862, 2338, 4248, 8542, 16178, 31448, 61948,
122116 and 122594 us (consecutive slopes 476.6..478.0 us per count). `N` = 0
faults at the first tick, 430 us. The idle timeout of the programs' start
words is therefore 122594 us. `x` <= 0xa shortens the timeout: for `N` = 0xff
`x` = 0xa and 9 give 61.1 and 30.6 ms, `x` = 8 15.3 ms, 5 1.9 ms, 4 958 us,
then a factor four per step (`x` = 3 240 us, 2 60 us, 1 16 us); `x` = 0
faults within 2 us whatever `N`. For `x` = 4..0xb the first tick (count 0)
arrives at 2, 6, 12, 12, 12, 72, 190 and 430 us. Clearing start-word bit 2
removes the timeout: stalled programs then never fault. The fault times quoted
include about 4 us of polling granularity; single outliers of up to several
milliseconds occur. The `FMSS_C14` readout holds `N` for the first tick period
after a wait begins and 0x7f otherwise.

**Fault routing (`FMSS_C58`).** `FMSS_C58` keeps bits 1, 2, 4, 6, 7 (a write
of `0xffffffff` reads `0xd6`; `0x1` reads 0, `0x3` reads 2, `0x7` reads 6,
`0x18` reads `0x10`). It does not scale the timeout (35 values of `C58` all
fault at 122.4..124.4 ms with start word `0xffb5`). Bit 2 set: a timeout
raises `CS_IRQ` bit 2 and the program continues at the `FMSS_C4C` vector;
`FMSS_C5C` reads 1 only then. Bit 2 clear: the fault bit is raised and the
program continues after the faulting instruction. A second fault inside the
handler vectors again (two timeouts, 245 ms in total). The same routing applies
to every `wait`, undefined opcodes and `tmwait`. Bit 1 has no observable
effect. `FMSS_C5C` and `C4C` are cleared at the next start; `C4C` reads the
byte offset of the last executed word plus 8 after a run.

**Timer wait (`15`) and `FMSS_C48`.** The timer wait ends when the count has
run down from `N` to the low byte of `FMSS_C48` (bits 31:8 are ignored). With
`N` = 7, `C48` = 0..7 ends after 3.8 ms down to 0.4 ms in steps of 477 us and
`C48` = 8 faults; with `N` = 1, `C48` = 0 ends after 910 us, 1 after 435 us,
2 and above fault. The timer wait ends one timeout step before an unmet `wait`
with the same count would fault (count 255: about 122.1 ms against 122.6 ms).

**Interrupt-line wait (opcode `09`).** The instruction waits until raw VIC
line N is pending (operand N in the instruction). Lines 5 and 8 pass in every
state (6 us and 47..894 us; both lines read pending at baseline), line 19
passes in the command, address, DMA and ECC states and only intermittently
otherwise (it follows the run order), line 20 passes in 5..10 us for the DMA,
command and status states once the FMC interrupt enable `FMC+0x044` is set,
and lines 32 and 33 pass after about 0.76 ms when the external input behind
that GPIO-group line is driven low. The sequencer's own line, VIC1 bit 22
(source 54), reads pending at END in 27869 of 29019 runs but is never
accepted: 0 of 24 gated cases, and a free wait on it faults. Every other line
of 0..255 faults after the idle timeout; selecting a chip enable changes none
of this.

**`FMSS_C08` state codes.** 0 idle or ended; 1 and 2 running after a fault
and in the fault handler; 3 paused by start-word bit 1; 4 stalled in `wait` or
timer wait; 5, 8, 9 transient while running (sampling phase); 0xa paused by
`12`; 0xb stalled in `16`.

## Registers the microcode touches (obs: access pattern; meaning inf unless noted)

Offsets are from `0x38a00000`. The CPU-side register map is in
[NAND bus controller and FMSS](nand-fmss.md); this table records what the
programs do with each word.

| offset | listing name | use by the microcode |
|---|---|---|
| `0x000` | `FMC_CTRL0` | Chip-enable bits `[8:1]` (`CE n = 1 << (n+1)`); timing hold `[14:12]`, setup `[18:16]`, EDO `[30:28]` from `P_TIMING`/`P_WTIMING` or the fixed slowest `0x77000`; bits 0 and 11 always set (`0x801`); READ also sets bit 24 (`0x01000801`), WRITE sets and clears bit 24 around its DMA phases. Deselect = `& 0xfffffe01`. |
| `0x004` | `FMCTRL1` | Transfer trigger; codes below. |
| `0x008` | `FMC_CMD` | NAND command byte (CLE cycle). |
| `0x00c/0x010` | `FMC_ADDR0/1` | Address bytes. Page operations: `ADDR0 = row << 16` (column 0), `ADDR1 = row >> 16`; erase and 78h: `ADDR0 = row`. |
| `0x014` | `FMC_DATA_SEL` | Buffer routing, codes below. |
| `0x018` | `FMC_18` | Written 1 before a data read; meaning unknown. Stores 4 bits (1, 2, 3, 0xff read 1, 2, 3, 0xf); no payload changes (dev). |
| `0x01c` | `FMC_1C` | Which buffer (0/1) the ECC engine works on. |
| `0x028` | `FMC_28` | Written 0 in WRITE; meaning unknown. A 9-bit word (mask `0x1ff`); reads 0 after every operation and does not advance with `0x080` reads (dev). |
| `0x02c` | `FMC_ANUM` | Address cycles minus 1 (4 = full page address, 2 = row only, 0 = one byte). |
| `0x030` | `FMC_DNUM` | Transfer length minus 1 (`0x1ff` = 512-byte sector; `P_SPARELEN`/`P_PARLEN` for parity; 4 = READ ID). 13 bits stored (mask `0x1fff`); the dedicated DMA ignores it and moves 512 bytes (`DNUM` 0, 0xf, 0xff, 0x1ff, 0x200, 0x3ff, 0x7ff, 0x1fff: 22 of 22) (dev). |
| `0x034/0x038` | `FMC_DMA_ADDR/CTRL` | DMA bus address, set once per 2 KiB chunk (the engine advances it per sector, inf); `CTRL = 7` before DMA use. `CTRL` stores bits 12:0; a DMA completes only with bits 12:6 and 5:4 clear (see [the controller page](nand-fmss.md)) (dev). |
| `0x040` | `FMC_40` | FIFO command: `0x52` latch READ ID bytes; `0xc2` latch corrected meta (poll bit 1 clear); `0xc1` load `FMC_60..68` into the encoder (poll bit 0 clear). |
| `0x048` | `FMC_STATUS` | Event flags, write-1-to-clear: bit 1 cmd, 2 addr, 3 data, 20 DMA, 23/24 NAND status; `0x0ff00ffe` clears all. |
| `0x04c` | `FMC_NSTAT` | NAND status byte latched by `FMCTRL1 = 0xca`. |
| `0x058` | `FMC_58` | Destination of NAND data: 1 data buffer, `0x10`/`0x20` parity buffer 0/1. Not a separate register: bits 7:0 of `FMC_DATA_SEL` (`0x014`) (dev). |
| `0x05c` | `FMC_5C` | `0x200` before the last DMA of a page. Not a separate register: bits 15:8 of `FMC_DATA_SEL`, read as `0x014 & 0xff00` (dev). |
| `0x060..0x068` | `FMC_60/64/68` | 12-byte FIFO: READ ID bytes (after `FMC_40 = 0x52`), corrected meta (after `0xc2`), meta to encode (before `0xc1`). |
| `0x804` | `ECC_CTRL` | Start: 1/5 = BCH8/BCH16 decode, 2/6 = encode; `\| 0xa00` when sector 0 also covers the ten meta bytes. |
| `0x808` | `ECC_808` | `0x80` in the boot-page programs; unknown. |
| `0x80c` | `ECC_RESULT` | Bit 0 uncorrectable; bits `[20:16]` corrected-bit count. |
| `0x810` | `ECC_STATUS` | Write-1-to-clear: `0x1ff` before a run, 1 acknowledges done; bit 6 = sector was all `0xff` (erased). |
| `0xc0c` | `CS_IRQ` | Write-1-to-clear interrupt flags: bit 0 END, bit 1 signal (opcode `10`), bit 2 fault, bit 3 pause (value 8, END not set), bit 4 FMC interrupt (see `FMC+0x044`). The prologue writes `0xff`. |
| `0xc00` | `FMSS_CTRL` | Start word; bit 0 starts and clears itself (reads `0xffb4` after a run). See the start word below (dev). |
| `0xc08` | `FMSS_C08` | Engine state; codes under the timeout section (dev). |
| `0xc10` | `FMSS_C10` | Prologue writes 1. Not an execution or timeout enable: programs run, wait and fault with it 0 (dev). It reads 1 after any start; function unknown. |
| `0xc14` | `FMSS_C14` | Timeout counter readout: `N` during the first tick of a wait, 0x7f otherwise; writes have no effect (dev). |
| `0xc38` | `FMSS_PC` | Byte offset of the executing instruction; a CPU write while paused sets the resume point (dev). |
| `0xc40`, `0xc44` | `FMSS_C40/C44` | Latch of the operand words of the last stalled or paused instruction: `C40 = op<<24 \| R<<16 \| arg`, `C44 = imm` (dev). |
| `0xc48` | `FMSS_C48` | Target count of the timer wait (opcode `15`); only the low byte is used (dev). |
| `0xc30` | `SEQ_RESULT` | `r6` after END. |
| `0xc3c` | `FMSS_C3C` | Read by the fault handler (fault information, unused afterwards). A write of ones reads 0 after END (dev). |
| `0xc4c` | `FMSS_C4C` | Fault vector: every prologue writes the byte offset of its fault handler. |
| `0xc50` | `FMSS_C50` | Event-pending flags on a constant `0x00ff1800`: bit 0 command (`0xff1801`), bit 1 address (`0xff1802`), bit 2 DMA (`0xff1804`), bit 4 ECC (`0xff1810`), bit 5 status latch (`0xff1820`), bit 3 after faulted status-latch waits (`0xff1809`). A fault does not change it; the fault handler's write of 1 clears nothing (a pending command stays set) (dev). |
| `0xc58` | `FMSS_C58` | Prologue writes 4. Fault routing, not a timeout scale: bit 2 set sends a timeout to the `FMSS_C4C` vector (`FMSS_C5C` = 1), clear continues after the faulting instruction; implemented bits 1, 2, 4, 6, 7 (readback mask `0xd6`) (dev). |
| `0xc5c` | `FMSS_C5C` | 1 exactly when the fault vector was taken; cleared at the next start (dev). |
| `0xd00..0xd7c` | parameter RAM | 32 words: `0xd80..0xdfc` read 0 and are not kept by a write from the CPU or the sequencer (dev). Per-program parameter and scratch words (per-listing headers): `P_IDBUF d08`, `P_ROWS d0c`, `P_CEMASKS d10`, `P_ECCBUF d14`, `P_COUNT d18`, `P_META d1c`, `P_DMALIST d20`, ECC words `d2c..d38`, timing words. Pointer parameters are advanced in place (load, add 4, store), so the CPU rewrites them for every run. Several words are reused under different names by different programs. |

The CPU-side code never reads `0xc10/0xc38/0xc3c/0xc4c/0xc50/0xc58` in the
restore OS (obs: no cross-references to those words in `disk`); the
bootloader pause handler is the one CPU write to `FMSS_PC` (`0xc38`), below.

## Code tables (inf)

**`FMCTRL1` transfer codes seen.** The low bits agree with the older Apple
FMC convention (bit 0 address, bit 1 read from NAND, bit 2 write to NAND,
bits 6/7 clear FIFOs): `0x1` send address cycles; `0xe2` read `DNUM+1` bytes
into the buffer chosen by `DATA_SEL`; `0x42` same for sector 0 of a page;
`0x12`/`0x32` read parity/header bytes into a parity buffer; `0xe4` write the
data buffer to NAND; `0x34` write a parity buffer to NAND; `0x2e0` DMA memory
to data buffer; `0x2e4` write the data buffer to NAND while DMA fills the
other; `0x100` DMA data buffer to memory; `0x180`/`0x1e0` same for the last
sector; `0xca` latch the NAND status byte; `0x033338e0` program-start
initialization. `0x20`, `0x10020`, `0x20020`, `0x30020`, `0x100e0` follow
status or data reads and look like transfer-end commands; their meaning is
unknown. The CPU's own status read uses `0xea` then `0x20`
(obs: `disk mem:0x0803ed64`).

**`FMC_DATA_SEL`.** Low byte = buffer being filled (1 data buffer 0, 2 data
buffer 1, `0x10`/`0x20` parity buffer 0/1); bits `[15:8]` = buffer being
drained (`0x100` data buffer 0, `0x200` data buffer 1); `0x1000`/`0x2000` =
parity buffer 0/1 to NAND (encoder output); `0x102`/`0x201` = ping-pong.

**NAND commands issued by the programs.** 90h READ ID (one address byte 00h,
five data bytes); 00h + five address cycles + 30h READ PAGE; 70h READ STATUS
(bit 6 READY, bit 0 FAIL); 00h again to return to data output; 78h READ STATUS
ENHANCED + three row cycles (bit 5 ARRAY READY); 80h + five address cycles +
data + 10h PAGE PROGRAM; 60h + three row cycles + D0h BLOCK ERASE. FFh RESET
is issued by the CPU, not by microcode: there is no RESET program on the 5G
(obs: m2fmssResetAndReadIds `bootloader NandReadOnly.pe+0x5f28` writes
`FMC_CTRL0 = 0x77001 | mask << 1` and `FMC_CMD = 0xff` itself).

**On-flash page format produced and consumed.** Sector 0 =
`[meta 10][parity P][data 512]` with one BCH codeword over meta + data
(device test: raw reads without ECC place the metadata at bytes 0..9 and data
sector k at `P+10+k*(P+0x200)`; m2GetPageLayout `bootloader NandReadOnly.pe+0x53d4`
returns the same data offsets but `{P, 10}` for the meta entry);
sectors 1.. = `[parity P][data 512]`; `P` = 13 (BCH8) or 26 (BCH16); eight
sectors per 4 KiB page, sixteen per 8 KiB page. The READ/WRITE loops handle
four sectors per 2 KiB chunk and repeat `P_CHUNKS` times. Boot-region pages
(BLREAD/BLWRITE) are `3 x [parity 26][data 512] = 0x600` bytes, BCH16, no
meta, slowest timing.

## Program structure

Every program has the same six-instruction prologue, a body, `end`, and a
fault handler (obs: all six programs):

```
wr [CS_IRQ], #0xff          ; clear all sequencer IRQ flags
wr [FMSS_C10], #0x1         ; reads 1 after any start; not an enable (dev)
wr [FMSS_C58], #0x4         ; fault routing: bit 2 = take the C4C vector (dev)
wr [FMSS_C4C], #fault       ; byte offset of this program's fault handler
wr [FMCTRL1], #0x033338e0   ; start-up init value, meaning unknown
wr [FMC_STATUS], #0x0ff00ffe ; acknowledge every pending FMC event
```

The fault handler reads `FMSS_C3C`, writes 1 to `FMSS_C50` (which clears nothing, dev), records the
selected chip-enable mask and bit 27 (`0x08000000`) in `r6`, and ends.
READ reports in `r6`: bit 30 uncorrectable-sector summary, bit 29
erased-sector summary, low 16 bits a corrected-count mask; per-sector result
bytes in the ECC buffer are `0..16` (corrected bits), `0xfe` erased, `0xff`
uncorrectable (obs: evaluated by _m2EvalReadResult in `bootloader NandReadOnly.pe`). WRITE
and ERASE report failure in bit 28, evaluated by the callers
(m2fmssWritePages `disk mem:0x0803b12a`, m2fmssEraseSingleBlock `disk mem:0x080549a2`).

Debug constants never read by the CPU: READ `r5` seed `0xa4a3a2a1`, ERASE
`P_STATROW = 0xcafebabe`, BLREAD/BLWRITE `r4` markers
`0x11111111`/`0x22222222`/`0xaaaaaaaa` (obs in the listings; inf that they are
debug markers).

## The six programs (obs)

Sizes are stored in a
u32 word before each program and used by `_m2fmssInit` to clean the D-cache
over the arrays (obs: words at `bootloader NandReadOnly.pe+0x6868`: BLREAD `0x3c0`, READ
`0x1118`, READID `0x170`).

| program | role | insns | bytes | fault vector | SHA-1 of the bytes | started by |
|---|---|---:|---:|---:|---|---|
| READID | probe up to eight CE slots with READ ID (90h), store the first four ID bytes per CE | 46 | `0x170` | `0x128` | `f63cce9c461d69595b437129a989178d09b722b9` | m2fmssResetAndReadIds `bootloader NandReadOnly.pe+0x5f28`; `disk mem:0x080558fc` |
| READ | read pages with BCH decode and DMA, three-stage pipeline over chips | 547 | `0x1118` | `0x10d0` | `814fc8d229467f8d2413ddf5cb2d5351b1ac3307` | `bootloader NandReadOnly.pe` page read; m2fmssReadPages `disk mem:0x0803a7c0` region |
| BLREAD | read one `0x600`-byte boot-region page (BCH16) | 120 | `0x3c0` | `0x370` | `517c578388244f88205e5528bd9a6cf809bf3dc1` | m2fmssReadBLPage `disk mem:0x08055586` region |
| ERASE | erase blocks (60h/D0h) with a status sweep | 94 | `0x2f0` | `0x288` | `512bd93992fe54c8ad89edb1f2c9e380e34cc928` | m2fmssEraseSingleBlock `disk mem:0x080548fc` |
| WRITE | program pages with BCH encode and DMA (80h/10h), multi-chip pipelined | 456 | `0xe40` | `0xdd8` | `084b4a4d9592ed49e80bad8990c7c5949e15d44c` | m2fmssWritePages `disk mem:0x0803b12a` |
| BLWRITE | program one `0x600`-byte boot-region page (BCH16) | 109 | `0x368` | `0x318` | `60b6c6ad38f4f62ddd80b1cad41bbd90154617d4` | m2fmssWriteBLPage `disk mem:0x08055ac4` |

Where the bytes are (mapped addresses):

| program | `bootloader NandReadOnly.pe` and `wtf NandReadOnly.pe` (identical) | disk | osos |
|---|---|---|---|
| READID | `+0x8bb0` | `disk mem:0x08080af8` | `osos mem:0x086bb880` |
| READ | `+0x7a98` | `disk mem:0x0807f9d8` | `osos mem:0x086ba760` |
| BLREAD | `+0x76d8` | `disk mem:0x08081ab8` | `osos mem:0x086bc840` |
| ERASE | not present | `disk mem:0x0807f6e0` | `osos mem:0x086ba468` |
| WRITE | not present | `disk mem:0x08080c70` | `osos mem:0x086bb9f8` |
| BLWRITE | not present | `disk mem:0x08081e80` | `osos mem:0x086bcc08` |

The bootloader and the DFU loader carry only the three read programs. Bounded
search: the program prologue occurs in the osos, disk, N33 bootloader and WTF
images and their extracted EFI modules exactly at the copies above, and nowhere
in the diagnostics image (all 217 extracted module files and the raw image were
searched). Other bootloader or restore-OS builds were not searched.

### Diagnostics image

The diagnostics image carries no sequencer program and its NAND tests do not
touch the FMC, FMSS or ECC registers (`diag TestNand.pe`, whole module). They
reach the NAND through an EFI protocol, `NANDChipID`
(`d5406504-2822-4af7-ab27-71eae90e1e4d`; `diag TestNand.pe+0xb8c`, `+0xf50`):

- method 0 returns eight 64-bit chip IDs, one per CE 0..7 (low word 0 = no chip);
- method 1 returns 64 slots of 16 bytes, a unique ID per die (slot `2*CE` lower
  die, `2*CE+1` upper die).

No provider of this protocol exists in the diagnostics, bootloader or WTF
images: a byte search of all images and modules finds its GUID only in the
test itself. Dynamic analysis confirms it for the shipped pairing. In a
simulated boot of the N33 bootloader into the diagnostics (diagnostics branch
taken through the wheel input the bootloader reads), every driver of both
images is loaded and started: 340 protocol installs of 111 distinct protocols,
after which the diagnostics shell waits for input. The bootloader's own
protocols stay resident and are used by the diagnostics (system configuration
`ca7feebd…`, timer `4eeecd0c…`), and the bootloader's NAND driver installs its
NAND protocol `c4fe7984…`, which no diagnostics module uses. `NANDChipID` is
never installed, so with this bootloader the diagnostics NAND commands find no
provider. The per-die 16-byte unique ID is also something none of the six
programs above reads (READID returns 4 ID bytes per CE); the driver that
supplies it, with either a further sequencer program or CPU-driven NAND cycles,
belongs to a firmware build that is not among these images.

Checks behind this conclusion:

- Both bootloader builds shipped for this model (with iPod OS 1.0.1 and 1.0.2)
  were unpacked: 43 drivers each, the same set, no `NANDChipID`.
- The diagnostics image is byte-identical in the 1.0.1 and 1.0.2 restore
  bundles (only the disk OS, resource volume and iPod OS differ).
- Neither the GUID's first word nor the strings "NANDChipID", "ChipID" or
  "Unique" occur in any driver outside the diagnostics tests.
- The test loads no driver before its lookup; on failure it prints
  "ERROR: could not locate NANDChipID protocol".

A GUID assembled at run time from immediates would evade the byte search;
none of the examined drivers stores GUIDs that way. The likely provider is a
factory or engineering bootloader build that was not shipped.

## How the CPU runs a program (obs)

1. Write the parameter words (`+0xd00..`). `_m2SetEccMode(dir, bch16)`
   (`bootloader NandReadOnly.pe+0x4f4c`) fills the ECC words: decode (dir 2)
   `P_ECCMODE (0xd2c) = 1` (BCH8) / `5` (BCH16), `P_ECCCFG (0xd30) = 0xa01/0xa05`;
   encode (dir 1) `2/6` and `0xa02/0xa06`; `P_SPARELEN (0xd34) = parity + 9`
   (22/35); `P_PARLEN (0xd38) = parity - 1` (12/25), parity = 13 or 26.
2. `FMSS_PROG (0xc04)` = bus address of the program.
3. `_startFMSS` (`bootloader NandReadOnly.pe+0x513c`; `disk mem:0x08043268`):
   `CS_IRQ (0xc0c) = 0xff`; then either the buffer-reset handshake
   (`BUF_CFG (0xc6c) = 0; CS_BUF_RST (0xc60) = 1; poll CS_BUF_RST_OK (0xc64) != 0;
   CS_BUF_RST = 0`) when the context's buffer-reset flag is set, or
   `BUF_CFG = 0x10` otherwise; then `FMSS_CTRL (0xc00) = start word`.
4. The start word is `0xffb5` in the bootloader and the DFU loader
   (obs: literal at `bootloader NandReadOnly.pe+0x5174`) and `0xfff5` in the restore
   OS and iPod OS (obs: literal at `disk mem:0x080432a8`). They differ in
   bit 6 only. The bootloader polls `CS_IRQ` and never touches the VIC; the
   restore OS binds VIC source 54 (`0x36`) to `fmss_isr` (`disk mem:0x0803b2ac`,
   pointer at `disk mem:0x08055060`) in _m2fmssInit (`disk mem:0x08054cc8`) and sleeps on
   an event in its wait routine. Device tests on the start word (420 start-word
   variants over six program bodies) found: bit 0 starts (self-clearing); bit 2
   is the timeout enable (with it clear every stalled body hangs without a
   fault); bits 15:8 are the timeout count and bits 7:4 the prescaler exponent
   (timeout section above); bits 1, 3, 16 and 19 set hold the engine at program
   counter 0 until the start word is rewritten without them; bits 6, 17, 18 and 20..31 have no
   visible effect. Bit 6 changes neither the polled outcome nor the timing
   (`0xfff5`, `0xffd5` and `0xffb5` all fault at 122.4..122.6 ms and end at the
   same time), and the raw VIC1 line 22 (source 54) reads pending at the end of
   every run with both words, so bit 6 does not gate that raw line; whether it
   enables the interrupt in the VIC path is not shown. A separate device test of
   CPU-driven program and erase sequences found the chips ignoring them with `0xffb5`
   and accepting them with `0xfff5`, an effect on the write path that the polled
   sequencer tests do not show.
5. Wait: _waitForCSInterrupt `bootloader NandReadOnly.pe+0x51b4` polls
   `CS_IRQ & 0xd`: bit 0 END, bit 2 fault (the handler hook runs and the
   sequencer is reset), bit 3 pause, handled by _m2HandlePauseIrq (`bootloader NandReadOnly.pe+0x4b04`):
   `FMSS_PC (0xc38) += 8; CS_IRQ = 8; FMSS_CTRL |= 1` (dev: the program
   resumes after the pause instruction; a start without the PC advance, or a
   `CS_IRQ` acknowledge alone, leaves it paused). The timeout argument is
   in milliseconds (multiplied by 1000 against the microsecond timer); callers
   pass 2000. On timeout `_resetFMSS` runs and the call fails.
   `disk mem:0x0803cce8` waits on the RTXC event signalled by `fmss_isr`.
6. The caller evaluates `FMSS_SEQ_RESULT (0xc30)` as described under
   program structure.

## Known unknowns

- Meaning of `FMSS_C10` and `FMSS_C3C`; the effect of start-word bit 6 on the
  interrupt path (no polled test shows one); the bits of `FMSS_C58` other than
  bit 2.
- `FMCTRL1` codes `0x20/0x10020/0x20020/0x30020/0x100e0` and `0x033338e0`;
  the purpose of the values written to `FMC_18`, `FMC_28`, `ECC_808`.
- The cause of the timeout's 430 us first tick and the exact prescaler step
  from `x` = 4 down to 1.
- Whether the sequencer executes these byte-identical programs unchanged on
  the 8 KiB-page / BCH8 population (sixteen sectors = four chunks fit the loop
  structure; not run on the device for this reference).

## Finding ledger

| Finding | Evidence | Type / limit |
|---|---|---|
| Eight-byte encoding, 17 opcodes, counts | Image bytes at the offsets above | Observed; semantics are a model |
| ALU operand rule | Dataflow check over all programs (no undefined reads / dead definitions under the documented rule) | Inferred |
| WAIT event numbers | `FMC_STATUS` bits acknowledged after each wait in every listing | Inferred from pairing |
| Start words `0xffb5` / `0xfff5` | `bootloader NandReadOnly.pe+0x5174`, `disk mem:0x080432a8`, IRQ 54 binding `disk mem:0x08054cc8` | Literals observed |
| Start-word bit 6 has no effect on polled outcome or timing; raw VIC1 line 22 reads pending at END for both words | device test: `0xfff5`, `0xffd5`, `0xffb5` fault at 122412..122636 us; `0xffb5` with bit 6 flipped ends in 6..13 us or faults at 122456..122690 us | Device; an interrupt-path role of bit 6 is not shown |
| Start-word decode: bit 0 start, bit 2 timeout enable, bits 15:8 count, bits 7:4 prescaler, bits 1/3/16/19 hold, others none | device test: 420 start-word variants x six bodies, hold and release cases | Device |
| Timeout = 430 us + 477.2 us x (N+1), N >= 1; idle 122594 us; prescaler saturates at x >= 0xb | device test: N = 1..255 (1384..122594 us), x = 0..0xf sweeps | Device |
| `FMSS_C58` is fault routing: bit 2 selects the `C4C` vector, readback mask `0xd6`; it does not scale the timeout | device test: 35 values fault at 122.4..124.4 ms; vector taken iff bit 2 set (`C5C` = 1); mask over 68 writes | Device; replaces the earlier timeout-scale reading |
| A timed-out wait vectors through `FMSS_C4C` when `C58` bit 2 is set; a second fault in the handler vectors again | device test: wait 0..15, illegal opcodes, timer wait with count 0; nested fault 245 ms | Device; replaces the earlier inference |
| `FMSS_C10` is not an enable | device test: programs run, wait and fault with `C10` = 0; fault 122374 / 122584 / 122354 us for `C10` = 0 / 1 / 0xff | Device |
| `FMSS_C50` = pending-event flags, not an acknowledgement register | device test: values `0xff1801/02/04/10/20/09`; fault leaves it unchanged; handler write of 1 clears nothing | Device; replaces the earlier acknowledgement reading |
| Opcodes `00..19` and `ff` exist; `1a..fe` stall and fault, no trap | device test: 531 of 531 common-opcode programs; 717 + 1422 + 1130 cases of the other values | Device; names of `08 09 0f 10 12 15 16 18 19` describe behaviour |
| Side effects: `08` and `15` change `C14`, `10` sets `CS_IRQ` bit 1, `12` latches `C40/C44` and pauses, `18`/`19` access window words | device test: `C14` 0x7f -> 0xff / 0x00; `CS_IRQ` 3 / 8; `C08` 0xa | Device |
| Wait rule: only event 11 passes idle; a pending flag releases its event 0, 1, 2, 4, 5; event 12 passes iff `(NSTAT & arg & mask) != 0`; events 6..10 and 13..15 never passed | device test: 160 + 192 + 18 cases | Device; the `==` rule is excluded |
| Register selector semantics 8, 10 and 9/11..255 for destination, source, branch, address, jump and store fields | device test: 744 selector cases, 0 deviations | Device |
| Parameter RAM is 32 words (`d00..d7c`) | device test: `d80..dfc` read 0 and are not kept | Device |
| Widths: `FMC_18` 4 bits, `FMC_28` 9 bits, `FMC_DNUM` 13 bits (ignored by the DMA), `FMC_DMA_CTRL` bits 12:0; `0x058`/`0x05c` are halves of `FMC_DATA_SEL` | device test: write/readback sweeps, DMA length 22 of 22, data-select alias 19 of 19 | Device |
| Register file at `0xc18..0xc34`, result in `0xc30` | `disk mem:0x08055586..0x08055590`, `0x08055ad6..0x08055ae0`, `0x0803a7c0`, `0x0803b12a`, `0x080549a2` | Observed CPU accesses |
| Pause handling `FMSS_PC += 8` | `bootloader NandReadOnly.pe+0x4b04` | Observed in the bootloader only |
| No RESET program on the 5G | CPU reset in `bootloader NandReadOnly.pe+0x5f28`; prologue search over all decrypted images | Bounded negative search |
| Diagnostics image has no sequencer program; its NAND tests use the `NANDChipID` protocol (per-CE IDs, per-die 16-byte unique IDs) whose provider is not in the examined images | prologue and GUID search over all images and modules; `diag TestNand.pe+0xb8c`, `+0xf50`; simulated bootloader-to-diagnostics boot (111 installed protocols, `NANDChipID` not among them) | observed; dynamic analysis of the bootloader and diagnostics images |
| Unknown words retained | Tables above | Not decoded |
