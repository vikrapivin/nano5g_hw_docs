# Video encoder engine

The encoder is at **`0x3e400000`**, **IRQ59**, OSOS clock ID `0x42`. It is a
separate engine from the AVC decoder and the JPEG encoder. Before recording it
runs an embedded `0x4760`-byte program uploaded by DMA. That program is ARM code
for a processor inside the encoder (see [Embedded firmware](#embedded-firmware)).
The commands and register packing are listed here; some configuration
fields are not decoded.

Offsets below are 32-bit MMIO relative to the encoder base. Addresses such as
`086bdbf4` are OS event objects in RAM, not registers. The
tables cover all 66 reconstructed MMIO expressions of the register layer,
including fields of unknown meaning.

## DMA, command, reset and completion registers

| Offset | Observed use / values |
|---|---|
| `000` | write 1 to start internal DMA/program transfer |
| `00c` | DMA transfer length in 32-bit words (`bytes>>2`) |
| `014` | DMA source address |
| `018`, `01c` | output ring start and end (`start+bytes`) |
| `020` | DMA setup writes 0; meaning unknown |
| `024`, `034` | previous/current output cursor; getter synchronizes `024` to `034` |
| `044`, `048` | reset writes 1 to each (order below); bit meanings incomplete |
| `108`, `134` | enable writes 1; disable writes 0 |
| `10c` | idle request 1; after idle event write 0 |
| `110` | set 1 around program/DMA load, clear after event |
| `114` | command trigger 1 |
| `118`, `11c` | actual width/height, without macroblock padding |
| `130` | disable pulses 1 then 0 |
| `138`, `600` | reset writes 0; function unknown |
| `500` | IRQ/reset initialization writes 0 |
| `508` | IRQ acknowledge/reset writes 1 |
| `514` | IRQ status: bit 5 idle, bit 7 DMA event, bit 8 command event |
| `518` | reset writes `1a2`; fields not fully decoded |
| `a00` | two 16-bit partition counts |
| `a04` | status result; not fully decoded |
| `a08` | two 16-bit header lengths |
| `a0c` | encoded output byte count |
| `c0c` | `(stream<<8) \| command`; command 1 header, 2 frame submission |

ISR `mem:0x08133018` reads `514`, writes `508=1`, then signals only the
**first** matching event, in priority 5, 7, 8. The three RAM events are
`086bdbec`, `086bdbf0`, `086bdbf4` respectively. IRQ installation is in
`mem:0x0812d21c`.

Reset `mem:0x0812d014` writes, in order:
`048=1`, `500=0`, `508=1`, `518=1a2`, `138=0`, `044=1`, `600=0`.

Program load `mem:0x08120bf0`:

1. IRQ reset (`500=0`, `518=1a2`, `508=1`; `mem:0x0812d1bc`).
2. `110=1`; `00c=0x11d8`, `014=0x086bf000`, `020=0`, `000=1` (`mem:0x0812d044`, `0x08136390`); wait for the DMA
   event (status bit 7). `014` is the image address as stored (bit 31 clear); no cache maintenance in this path.
3. `110=0`, then reset.

Source is RAM `086bf000`, length read from `086bdbe4` (`4760`).

Configuration after the reset (`mem:0x081207e8`, observed order): `118, 11c`; `31c, 320, 324, 328, 344`;
`34c + 4i` (i = 0..31); `300, 308`; `314`; `310`; `32c`; `904` (`| 0x10000`), `900, 90c, 908, 910`; `914`; `3cc`;
`3d0`; `330`; `810`; `c00` (bit 24, bit 16, mode); `c04` (byte 3, 2, 1, 0). A restore pass
(`mem:0x0812d100`) then rewrites `118, 11c, 300, 308, 314, 32c, 310, 31c, 320, 324, 810, 328, 344, 330, 904, 900,
90c, 908, 910, 914, c00, c04` with the same values. Then `814` (scratch), `348`, `018, 01c, 024`, `108=1`, `134=1`.

## Configuration and buffer fields

Arguments keep the original packing; unnamed ones are not decoded.

| Offset/range | Written value / interpretation |
|---|---|
| `300`, `308` | `(coding<<2)\|mode`; `308` value is independent |
| `310` | `(b<<2)\|a` |
| `314` | `(motion_a<<7)\|(motion_b<<2)\|mode`; negative motion values use a five-bit complement-plus-one conversion |
| `31c`, `320`, `324`, `328`, `344` | five cached buffer/configuration values; meanings incomplete |
| `32c` | `(a<<8)\|(b<<5)\|(c<<4)\|(d<<1)\|e` |
| `330` | `(enable<<31)\|(value<<8)` |
| `334`, `338` | reference-write plane 0 and plane 0 + padded_width*padded_height |
| `33c`, `340` | reference-read planes in the same layout |
| `348` | metadata address OR `80000000` (bit 31 is an enable, not an alias-removal bit) |
| `34c..3c8` | 32 matrix words, 4-byte stride; on the device words 0..3 keep 12 bits and word 4 keeps 8 (values written by the host, read by the core) |
| `3cc`, `3d0` | `(enable<<31)\|value` |
| `3d4` | `(repeat<<1)\|mode` |
| `800`, `804` | input planes |
| `810`, `814` | cached `810` value; scratch address at `814` |
| `900` | slice packing `(a<<9)\|(b<<8)\|c`; QP setter replaces low 6 bits without masking the caller QP |
| `904` | configured value OR `10000` |
| `908`, `910` | cached slice values; fields incomplete |
| `90c` | `(max_qp<<8)\|min_qp`; invalid bounds use `3301`; valid when 0 <= min <= max < 52 |
| `914` | `(a<<3)\|(b<<2)\|(c<<1)\|d` |
| `918` | read low 6 bits for last QP |
| `c00` | low 2 bits mode; bits 16 and 24 have independent setters |
| `c04` | four byte fields set independently, byte 3 at bits 31:24 |

- Dimensions are cached padded as `(n+15)&~15`; only actual dimensions go to `118`/`11c`.
- Two alternating read/write references are selected by repeat bit 0.
- The encoder object holds the reference plane array at RAM object `+88` and the IRQ object at `+110` (not MMIO offsets).
- Config application takes a `0x164`-byte software record and maps its fields to the config offsets above.

Enable: `108=1`, then `134=1`.

Command: write `c0c`, write `114=1`, wait on the command event. The output
getter returns `024` minus `018`, plus `a0c`, advancing `024` if needed.

Disable:

1. `10c=1`, wait for idle, clear `10c`.
2. `134=0`.
3. Pulse `130` = 1 then 0.
4. `108=0`.

Buffers stay owned until completion/idle, not just until submission returns.

Session order (`osos mem:0x08113ef0` open, `0x081d0588` job, `0x08113d1a` close; static, observed):

- **Clock gate.** Clock `0x42` is bit 7 of `0x3c500058` and bits 16..17 of `0x3c500068`, active-low (enable clears
  them). Entry `mem:0x08551db0` = `{0x42, 0, 0, 0x80, 0x30000, 0}` in the table at `0x08551780` (0x18-byte entries);
  `mem:0x220002f4` returns `0x13` for a non-zero selector or an id above `0x49`. The bit changes are two
  read-modify-writes with CPSR I and F set; `3c500048/4c/6c` are not touched. Only the open, job and close functions
  use id `0x42` (5 call sites); no other clock-controller write and no power-manager call is made for the encoder.
  The clock is on from the start of open until right after `108=1, 134=1` (set-up `mem:0x08113fa8`, call `0x08113fac`),
  on again for each job (`0x081d05ae` to `0x081d0abe`; the off runs on every exit path, early exits included) and for
  close (`0x08113eb0` to `0x08113ed4`). If the encoder object cannot be allocated, open returns with the clock still on
  (`0x08113f1c`). The core is clock-gated between open and the first job and between jobs; whether it keeps its state
  or keeps running while gated is not established.
- **IRQ line.** The handler is installed and VIC1 bit 27 (vector 59) unmasked inside the encoder constructor
  (`mem:0x0812d21c` via `0x0818e6ca`, `0x0826857c`, `0x081934b8`): `0x38e01014 = 0x08000000` (mask),
  `vic_table[59] = 0x08133019`, `0x38e01010 = 0x08000000` (enable), before any encoder register is written; a status
  left pending therefore raises the interrupt before the first `508=1` (inferred). The dispatcher
  (`mem:0x22006638`) reads `0x38e00000`, `0x38e01000` and `0x38e01f00`, calls the handler, then writes
  `0x38e0200c = 0x08000000` and `0x38e01f00 = 0x01010101`.
- **ISR and events.** The ISR reads `514`, writes `508=1` before any decision and signals one event; `500` and `518`
  are not touched, and a second status bit arriving together with the first is lost. The events are counting
  semaphores with initial count 0 (constructor `mem:0x081208fc` through `0x08218814`): wait (`0x082187e4` ->
  `0x2200626e` -> `0x220030d8`) decrements and blocks while the count is negative, signal (`0x0820f974` ->
  `0x22003074` -> `0x220030f0`) increments. No wait has a timeout, no event is ever cleared (a signal with no waiter
  stays queued and satisfies a later wait), and the driver has no register polling loop and no sleep: a missing
  completion blocks forever.
- **Open.** Clock on; allocate the `0x114`-byte register cache (`mem:0x08120bb4`; vector `0x3b` IRQ object) and
  unmask the IRQ as above; upload and configuration in the orders listed under program load (`mem:0x08120bf0`,
  `0x081207e8`); `814` = scratch `& 0x7fffffff`; `348`; `018, 01c, 024`; `108=1`, `134=1`; clock off.
- **Job** (`mem:0x081d0588`): clock on when the encoder and the rate-control object exist. With rate control active
  `90c = (max<<8)|min` (`3301` when invalid), then `900` read-modify-write of the low 6 bits (QP). First job of a
  stream only: `c0c = stream<<8|1`, `114=1`, wait for the command event, output read (command 1 inside the first job,
  after `90c`/`900`). Then the references (`33c, 340` = read slot `frame & 1`; `334, 338` = write slot
  `(frame & 1) ^ 1`), `3d4 = (type or 0)<<1 | mode` (the type only when the configuration's mode is non-zero), and
  the planes `800, 804` (`& 0x7fffffff`) before `344`. A repeated input instead writes `3d4 = 2|mode` and
  `344 = repeat`, with no planes. Frame command `c0c = stream<<8|2`, `114=1`, wait: issued when `repeat == 0` or the
  stream is 0. Afterwards: `918` read (low 6 bits, only if the configuration asks for the last QP), the output read,
  optionally `a08`, and with rate control `a00`, `a04` (only when `repeat == 0` or stream 0). Rate mode 2 sends the
  stream 1 command with each incoming frame and the stream 0 command `delay - 1` frames later; an I frame after an I
  frame is given type 0.
- **Output cursor** (`mem:0x0812d0b0`, after each command): read `018`, `01c` (value discarded), `034`, `024`; write
  `024 = 034` only if they differ; then `a0c`. The frame is at ring start + (`024` - `018`). When offset + bytes exceed
  the ring size (`01c - 018`), the first `offset + bytes - ring` bytes of the ring are copied to `output + ring`:
  headers by CPU copy (`mem:0x220001ec`), frame data by DMA copy (`0x081916cc`, bit 31 of both addresses masked, at
  most `0xff00` bytes per block) only if the overshoot is at most `0x38400`. The slack after `01c` exists because the
  engine can write past it (inferred from this copy).
- **Results.** The OS reads the metadata buffer big-endian: word 0 = header bits (`>> 3` = header bytes); the record
  of slice 0 at `+4..+0x10` = macroblock count, cost, bits (`>> 3` = bytes), auxiliary word, the next slices at
  16-byte stride. `a00` low half = intra, high half = inter macroblocks; `a04` = status.
- **Buffers.** One arena `"MeCCA_VdRecBufferMgr"`, `0x2f8000` bytes, is created at the first wake-up of the encode
  thread (`mem:0x08135df8`, `0x0827ee88`), before any recording, and freed at capture end without cache
  maintenance. Seven blocks, each `alloc(arena, size, align index 3, uncached 1)`:

| # | Block | Size | Register | Value |
|---|---|---|---|---|
| 1-4 | references [stream][slot] | `0x7e900` (720x480 4:2:0) | `334/338` write, `33c/340` read | `addr & 0x7fffffff`; chroma = `+padded_w*padded_h` |
| 5 | scratch | `0x5a00` | `814` | `addr & 0x7fffffff` |
| 6 | metadata | `0x210` (`0x10` header + 32 x `0x10`) | `348` | `(addr & 0x7fffffff) \| 0x80000000` |
| 7 | output | `0x96800` = ring `0x5e400` + slack `0x38400` | `018` = addr, `01c` = addr + `0x5e400`, `024` = addr | masked |

- **Alignment and alias.** Index 3 is `{extra 0x3ff, mask 0xfffffc00}` (table `mem:0x08552610`): each block starts on a
  1 KiB boundary with the allocator's size word in the 4 bytes before it; sizes are not rounded. `uncached = 1`
  (`mem:0x0823ec30`): D-cache clean and invalidate over `[block - 4, block + size)` (`0x0818e732`: set/way per line
  below 128 bytes, otherwise the whole D-cache plus a write-buffer drain), then the returned pointer has bit 31 set
  (uncached alias of the same SDRAM); the memory is not cleared. The OS reads metadata, ring and slack through the
  alias; every address handed to the encoder is `& 0x7fffffff`, except `348`, where bit 31 is the enable flag
  (`mem:0x08120b94`; written once per recording after `814`, before the ring registers, never cleared or read).
  No cache maintenance exists in the open, job or close paths; the input planes (`800/804`, from the frame object) and
  the upload source `0x086bf000` (unmasked) are not maintained either. Coherence rests on the alias (inferred).
- **Close** (`mem:0x08113d1a`, after the queued jobs drained): clock on; `10c=1`, wait for the idle event, `10c=0`,
  `134=0`, `130=1`, `130=0`, `108=0`; `500=0`, `518=1a2`, `508=1` (`mem:0x0812d1d4`); the IRQ line is masked last
  (`0x081934a4`: mask, `vic_table[59] = 0`, object freed); clock off. No write to `048` or `600` and no `514` read.
- **Never accessed.** Writes: `008`, `c08` (the vector-row dump enable keeps its power-up value, so vector rows stay
  off), `010`, `03c`, `030`, `50c`, `510`, `504`, `600` other than 0. The only registers read are `018, 01c, 024,
  034` (output cursor), `514` (ISR), `900`, `918`, `a00`, `a04`, `a08`, `a0c`. Commands 4 and 5 are never sent (the
  command writer `mem:0x0813632c` has callers with 1 and 2 only; stop is `10c=1`). Bounded negative search: every
  word of the image with high half `3e40`/`be40`/`7e40` (55 literal-pool loads, all inside `0x08120b78..0x08120bea`,
  `0x0812cd44..0x0812d21c`, `0x08133018`, `0x0813632c..0x081363a2`), the three `movs #0xf9; lsls #22` sites
  (`0x08120be0`, `0x0812d0ba`, `0x08136390`), and register-offset tracking over those ranges; no exact `0x3e400000`
  literal and no uncached-style `0xbe4xxxxx` literal exists.

## Unknowns

The six-slot delayed pipeline and session lifetime are host software above
the engine. Not known: physical throughput, fault-bit meanings, the engine
fields listed as unknown in the firmware sections, the embedded processor's
core type and clock, the width of matrix words 5..31, the meaning of DMA
modes 3 and 7, what each mode does with a valid system address, whether the
embedded processor can start a system-to-local copy, whether its
load/store unit can reach any address outside the encoder, whether the core's copies to system memory depend on
the busy window or the frame configuration (every copy of the original program runs inside `52005c = 1` with
the mode-3 start outstanding), whether `030` stays 1 after a transfer until the next start re-arms it,
whether the core keeps its state while the clock gate is off, whether the byte reversal of the mode-5 path happens at the table-RAM store or in the copy, and why a mode-5 copy of 64 or 65 words stops the device while up to 63 words complete (sizes above 65 not tested; the firmware's own copies are at most 32 words).

## Embedded firmware

The uploaded program (`osos mem:0x086bf000`, `0x4760` bytes) is not microcode
in a private instruction set: it is a 32-bit ARM image (ARMv4/v5 instruction
encodings, no Thumb), built with the ARM RealView C library, that runs on an
ARM processor inside the encoder block. Its first eight words are the ARM
exception vector table (`b` to reset, undefined, SWI, prefetch abort, data
abort, a `b .` in the reserved slot, IRQ, FIQ). The undefined, SWI, abort,
IRQ and FIQ stubs (`firmware 0x24..0xb0`) do not return: each loads a handler
address from a RAM word (`0x5fc4`, `0x5fc8`, `0x5fcc`, `0x5fd0`, `0x5fd8`,
`0x5fdc` through the literals at `firmware 0xd4..0xe8`) and jumps to it. No code in
the image writes those words, and they lie above the uploaded image and above
the stack, so their content after an upload is whatever the RAM held. The
firmware never enables interrupts and polls every engine. The C-library
semihosting call (`swi 0x123456`) in the start-up code is never reached on
hardware.

Layout and memory map as seen by the embedded processor (observed in the
firmware image; names are ours):

| Range | Use |
|---|---|
| `0x00000000..0x0000475f` | code and literal pools (the uploaded image, executed at address 0) |
| `0x00004760..0x00005fdc` | zero-initialised data and the context block (`0x2ec` bytes allocated at start-up), stack above |
| `0x00200000` | mode/motion engine output: read per macroblock (`+00..+3c`), only `+a0` written (role inferred; details below) |
| `0x00500000..0x00500c0c` | the host-visible register file: the same offsets the CPU writes at `0x3e400000+off` appear here at `0x00500000+off` |
| `0x00520000` | bitstream writer and entropy coder: raw-bit, Exp-Golomb and kick ports, `+34` polled before each port write (non-zero for the raw-bit port, exactly 1 for the Golomb port), `+44` bit counter, `+78` escape-byte count (details below) |
| `0x00550000` | picture/macroblock engine: `+00` picture size from host `600>>1`, `+18/+24` from host `120/124`, `+1c=4`, `+20=1`, `+4c` from host `810`, `+140..+190` per-frame parameters |
| `0x00560000` | reference and prediction set-up (role inferred; details below) |
| `0x00600000` | table RAM: running bit count, a 32-entry per-slice statistics table and vector rows (inferred; details below) |

Host registers from the firmware's side (all reads of `0x005xxxxx` in the
firmware are reads of the host-written words at the same offset):

| Host offset | Firmware use |
|---|---|
| `000`, `008` | DMA start and mode: `008=3`, `000=1` before the command loop (see [DMA registers](#embedded-processor-local-ram-and-dma)); the `008=7`, `010`, `510=1` writes after the loop call in `firmware 0x2038..0x2070` are never reached |
| `010` | written 0 in the end-of-NAL flush (`firmware 0x25c`, after `bs+30 &= 0x1f`); the write of `((bitstream_engine+a8 & 0x1f) + 7) >> 3` in `main` is in the unreachable tail |
| `03c`, `038` | read in the end-of-NAL flush: `03c` polled until below 8, `038` until `0x80` or 1, then `03c` read again for the padding count and polled to 0 (the `03c < 8` poll in `main` is in the unreachable tail) |
| `10c` | abort request: non-zero forces command 4 |
| `114` | doorbell: the command loop reads `c0c` only while this is non-zero |
| `118/11c`, `120/124` | per-picture parameters read at command time; `120/124` copied to the picture engine `+18/+24` |
| `300` | bits `[1:0]` profile (0 Baseline `0x42`, 1 Main `0x4d`, 2 High `0x64`; 3 writes no profile and constraint bytes, so the SPS is malformed), bits above = `level_idc` (SPS writer `0x68c`) |
| `314` | deblocking: `[1:0]` disable_deblocking_filter_idc, `[6:2]` beta offset, `[11:7]` alpha offset |
| `3d4` | bit 0 force-picture-type enable, `[2:1]` forced type |
| `31c..330`, `344`, `348`, `3cc/3d0` | slice and rate parameters copied into the context at each frame command: `324` minus `0x780` clamped at 0; `3cc/3d0/348` as sign bit plus 31-bit magnitude; `330` bit 31 and bits `[3:0]` (rate path below) |
| `50c`, `510` | `50c=1` after the header command and at the end of each picture; `510=1` by command 4 just before its endless loop (`firmware 0x1e8c..0x1e98`) (completion flags, inferred) |
| `600` | picture size source (`>>1` into the picture engine) |
| `810` | copied to the picture engine `+4c` |
| `900` | bits `[5:0]` and bit 8 (QP and a flag) |
| `904`, `908`, `910` | read at frame start and copied to the picture engine `+144/+148/+150` |
| `90c` | bits `[5:0]` = QP; clamped against the min/max QP fields of the context |
| `918` | written with `picture_engine+158 & 0x3f` (QP used) |
| `a00` | frame result (CAVLC): non-skipped inter macroblock count (`P+0xd4`) in the upper half, intra count (`P+0xd8`) in the lower half (`0xe64`; counters incremented in `0x38b0`); markers `0xdeaddead` at start-up (`firmware 0x2018`, literal `0x2084`), then `0x87301018` when the context is set up on entry to the command loop (`firmware 0x188`, literal `0x10f4`), `0xbad0cafe` after command 5 |
| `a08` | after a header command: `(bits_a >> 3) << 16 \| (bits_b >> 3)`, two header lengths in bytes |
| `a0c` | after the header command `(sps_bits + pps_bits) >> 3`; after a frame command the frame's bit total (slices, escape bytes and padding, header excluded) `>> 3`; `a10` (frame only) is `a0c` minus the number of padding bytes |
| `c08` | bit 31 and bits `[30:0]` copied into the context at each frame |
| `c0c` | command word: bits `[15:8]` stream index, bits `[7:0]` command |

Host registers read per command (observed): header `0x924`: `118, 11c, 300, 308, 310, 810, 3d4, 80c, 330, 900`; header
rate set-up: `904, 908, 910` (targets), `910` and `90c` (twice; defaults). Frame, `0x3b88`: `3d4, 330, 324, 31c, 320,
328, 344, 3cc, 3d0, 314, 348, c08` (twice), `900`; the clamp of `324 - 0x780` tests the sign of the subtraction, and the
dump enable is `c08 & 0x80000000` (not shifted). Frame, `0x4084`: `32c, 900, 914`, `90c` only when firmware rate
control A is off, `908, 910, 904, 814, 800, 804`; in bypass mode also `90c, 91c, 920, 924, 928, 92c, 930, 934, 938`
(twice for frame type 0), `93c, 940, 944`; the forced engine rate flag writes `900` and `914` back (`PIC+140 | 0x100`,
`PIC+154 = 0xf`). `0x2320` reads `90c`.

Command loop (firmware `0x1f98`, wait routine `0x1f08`): the processor spins
until `114` is non-zero, then takes `c0c`; if `10c` is non-zero the command
becomes 4 regardless. The loop accepts stream indices 0..8, but only 0..3 stay inside the eight-slot stream array, because the pre-frame backup goes to slot `stream+4`: the slot array is `0x2c0` bytes (eight slots of `0x58`), streams 4..8 write the backup beyond it, and stream 8 also overruns the `0x2a0`-byte result-record array. Each pass reads `c0c` twice (stream from bits 15:8, then command from bits 7:0) and exits when `stream <= 8 && command <= 5` (signed test).

| Command | Handler | What it does |
|---|---|---|
| 0, 3 | none | ignored |
| 1 | `0x1ef8` | header: resets the bitstream engine (`+30 = 0x32`, `+44/+78/+b4 = 0`), writes the sequence and picture headers (two bit counts reported in `a08`), optionally runs the table set-up routines, reports the byte count in `a0c`, sets `50c = 1` |
| 2 | `0x1ee4` | encode one picture: frame set-up (`0x1834`: loads the stream slot, copies the host configuration, clamps the QP in rate-control A mode, selects one of two alternating reference sets by the parity of `P+0xbc` through `0x560008`), then one pass per slice (`0x1550`, slice header `0x352c`, the entropy-coder handler selected through a function pointer: CAVLC `0x1ca8` or CABAC `0x1d88`, which loops over the macroblocks; `0x1104`), then rate-control bookkeeping (`0xf3c`, writes `a0c/a10`), and the per-stream rate-control state (21 words at `context[0] + stream*0x54`, restored at the next frame) |
| 4 | `0x1e9c`, `0x1e8c` | stop: frees the context, writes `510=1`, then an endless loop at `0x1e98` (the host resets the engine) |
| 5 | `0x1ebc` | stores the stream byte as the global bypass flag `ctx+0x288` and writes `50c = 1` (`0x248`), then `a00 = 0xbad0cafe` |

This matches the host driver, which uses command 1 for the header and
command 2 per frame (`osos mem:0x0812cd80`, `0x0812d080`) with the stream index
in bits `15:8` of `c0c` and `114 = 1` as the doorbell.

The image carries no strings of its own beyond the C library's run-time
error messages. The engine blocks, header writer, macroblock loop and rate
control follow.

## Embedded processor, local RAM and DMA

**Processor.** The program is compiled for ARMv4T: it uses `bx` (27 sites), and
the whole image contains no ARMv5 or later instruction (no `clz`, `blx`, `ldrd`,
`strd`, saturating or halfword-multiply forms), no long multiply, no halfword
load/store, and no coprocessor access (no CP15 cache/MMU/ID reads, no VFP). The
rate-control floating-point arithmetic is done by the C library's software
floating point. Observed in the disassembly of all 4,368 instructions.

The device tests below identify it as an ARM7TDMI-class core: ARMv4T instructions, no CP15 (an `mrc p15`
returns the prefetched instruction word), CP14 debug communications present, and loop timings of about 98 M ALU,
51 M load and 34 M multiply instructions per second.

**Instruction behaviour** (device tests: 843 single-instruction tests in five test programs). A word load from an
address 1, 2 or 3 bytes past a word boundary returns the aligned word rotated right by 8, 16 or 24 bits (ARMv4).
`swp` and `swpb` return the old word or byte but leave memory unchanged. `muls` and `mlas` set N and Z and clear
C. All other data-processing, shift, multiply, branch, `ldm`/`stm` and word load/store forms tested give the ARMv4
result. Byte and halfword accesses follow the byte-order rules below.

### Byte order between the host and the core

The host CPU is little-endian. Every path between host memory and the core moves whole 32-bit words and keeps
each word's **value** between the host and the core: host DMA into the core's RAM and the registers both
sides see (`c0c`, the matrix words `34c..`, `a00..a10`) (device: word patterns sent each way arrive with every
word equal, 0 byte-swapped, in transfers of 1 word to 256 KiB). The exception is the mode-5 copy from table RAM to SDRAM: a word the core stores into table RAM reaches SDRAM byte-reversed (path test below; whether the store or the copy reverses
is not distinguishable). The core's word loads, word stores and ARM instruction fetches use the whole word, so ARM code needs no conversion on upload.

**Corrected reading.** The table and consequences that follow were first read out through the mode-5 copy, which reverses the bytes of every word. With that undone the core's byte and halfword loads and stores are all plain little-endian
and a byte stored at `a` loads back from `a` (see the lane test and path test below). The table is kept as first measured:

| Core access at address `a` (word `W` at `a & ~3`, `k = a & 3`) | Bits of `W` used | `W = 0xa3a2a1a0` at `a`, `k = 0` |
|---|---|---|
| `ldr`, `str`, ARM fetch | all 32 | `0xa3a2a1a0` |
| `ldrb`, `ldrsb`, `swpb` | `[31-8k : 24-8k]`: big-endian lane (BE-32) | `0xa3`; at `a+3`: `0xa0` |
| `ldrh`, `ldrsh` (`k` = 0 or 2) | `[31-8k : 16-8k]`: big-endian half | `0xa3a2`; at `a+2`: `0xa1a0` |
| Thumb fetch (`k` = 0 or 2) | big-endian half: the instruction at `a` is bits 31:16 | |
| `strb` | `[8k+7 : 8k]`: little-endian lane | `strb 0xee` gives `0xa3a2a1ee` |
| `strh` (`k` = 0 or 2) | `[8k+15 : 8k]`: little-endian half | `strh 0xbeef` gives `0xa3a2beef` |

As first measured, neither a little-endian, a BE-8 nor a BE-32 ARM matches all rows: loads looked like BE-32, stores like little-endian. That was the reversal of the copy path; the corrected reading is little-endian throughout. The consequences below are kept as first measured:

| Situation | What the core or the host sees |
|---|---|
| The core stores a byte at `a` and loads it back from `a` | a different byte; the byte stored at `a` is read at `a ^ 3` (halfword: `a ^ 2`). Bytes `11 22 33 44` stored at ascending addresses read back as the word `0x44332211` and, by byte loads, as `44 33 22 11` |
| The host sends a byte stream (bytes `b0 b1 b2 b3` at ascending host addresses, word value `b3b2b1b0`) | core byte loads at `a..a+3` read `b3 b2 b1 b0`; with each word byte-swapped by the host before the transfer they read `b0 b1 b2 b3` |
| The host sends a structure with little-endian 16-bit fields | a halfword load reads the other half of the word, a byte load the mirrored byte: a field holding 20 at bytes 14, 15 reads as 264; a word holding 1 read by a byte load at its address gives 0 |
| The core builds a byte stream with stores at `a ^ 3` (bytes in the big-endian lanes, word value `b0b1b2b3`) and copies it out | without a swap the host reads `b3 b2 b1 b0`; with each word byte-swapped by the core before the copy, `b0 b1 b2 b3` (1,600 of 1,600 bytes in order); plain `strb` at `a` with the swap puts every byte at the mirrored lane |
| Thumb code assembled little-endian | its two halfwords in each word run in swapped order (a routine computing 3x + 1 returned x + 5); with the halfwords of each word swapped it runs correctly |

**Table-RAM stores (device test).** The core stored the bytes 1..128 into the table-RAM window with `strb` at `a`, with `strb` at
`a ^ 3`, with `strb` at `a ^ 3` followed by a byte reversal of every word in the core, and with `strh` of byte pairs, and copied
them to SDRAM with mode 5 (32 words). The host read, for the three `strb` variants, words whose four bytes are all equal to the last
byte stored into that word (`04 04 04 04 08 08 08 08 0c 0c 0c 0c 10 10 10 10 ...`: 32 of the 128 bytes equal their ordinal, in
byte order and in lane order alike); for the `strh` variant words whose two halfwords are equal (`04 03 04 03 08 07 08 07 0c 0b 0c 0b
10 0f 10 0f ...`: 0 of 128 bytes equal their ordinal, 64 equal it in lane order). A byte store into table RAM therefore reaches every
byte lane of the word and a halfword store both halves, so only the last store to a word survives; the `a ^ 3` rule and the word
reversal above do not apply to that window.

**Lane test with a calibration word (device test).** The core's program stored the word `0xa3a2a1a0` into each of five
regions (local RAM at `0x1000`, `0x9000`, `0x11000`, `0x19000` and table RAM at `0x600100`), read bytes and halfwords back, stored
`0xee` and `0xbeef` into each lane, stored `0x5a` and read it from the same address, and finally stored the word with `str` and read it back with `ldr` through the reference
copy at `0x1000` (word 18 of every region, the calibration word: it passes only through word accesses). The core wrote the 95 result words to local
RAM, staged them in the table-RAM window and a mode-5 copy delivered them to SDRAM. The four local regions gave identical words. As the host read them (local RAM):
`ldrb` at `+0..+3`: `a0000000 a1000000 a2000000 a3000000`; `ldrh` at `+0`, `+2`: `a0a10000 a2a30000`; the word after `strb 0xee`
at `+0..+3`: `eea1a2a3 a0eea2a3 a0a1eea3 a0a1a2ee`; after `strh 0xbeef` at `+0`, `+2`: `efbea2a3 a0a1efbe`; `strb 0x5a` then `ldrb` of the same
address, four lanes: `5a000000` each; `strh 0xbeef` then `ldrh`: `efbe0000` twice; the calibration word `0xa0a1a2a3` in all five regions, although the stored value was
`0xa3a2a1a0`. In table RAM the same test gave `eeeeeeee` for every `strb 0xee` and `beefbeef` for every `strh 0xbeef`
(the replication in the previous paragraph), `5a000000` and `efbe0000` for the same-address round trips and the same load words as local RAM.

*Reading with the calibration word.* The word stored as `0xa3a2a1a0` arrived as `0xa0a1a2a3`. Reversing all 95 words back gives, identically at `0x1000`, `0x9000`, `0x11000` and `0x19000`:
`ldrb` at `+0..+3` `000000a0 000000a1 000000a2 000000a3` (byte `k` in bits 7:0); `ldrh` at `+0`, `+2` `0000a1a0 0000a3a2`; the word after `strb 0xee` at `+0..+3`
`a3a2a1ee a3a2eea0 a3eea1a0 eea2a1a0` (the addressed byte is replaced); after `strh 0xbeef` at `+0`, `+2` `a3a2beef beefa1a0`; the same-address round trips `0000005a` (four lanes)
and `0000beef` (two lanes). Every sub-word access in local RAM then uses the plain little-endian lane, and a byte or halfword stored at an address loads back from that address. In table RAM
the loads are the same, `strb 0xee` gives `eeeeeeee` and `strh 0xbeef` gives `beefbeef` (all lanes written), and a stored byte or halfword still reads back from its own address.

**Path test (device test).** A further test had the core produce the word `K = 0x11223344` eight ways and deliver each through the same path, a store into the table-RAM window and a
mode-5 copy to SDRAM. The host read `0x44332211` (`K` byte-reversed) for every whole word: the literal `K` stored straight to table RAM; `K` built with `mov`/`orr` (no memory involved) and stored
straight to table RAM; `K` after one and after two local-RAM store/load round trips; the bytes `44 33 22 11` written with `strb` at `a..a+3` and loaded as a word; `K` after a table-RAM store/load round
trip. `ldrb` at local `+0` after a word store of `K` arrived as `0x44000000` and `ldrh` at `+0` as `0x44330000`, which reversed are `0x44` and `0x3344`, the little-endian values. A pattern `0xc0de0001 + i` placed in the table-RAM window by the core
and copied with mode 5 landed in place, byte-swapped, in the same way.

So a word held in a core register reaches SDRAM, through a table-RAM store and a mode-5 copy, with its four bytes reversed, whatever produced it; inside the core everything is plain little-endian: byte and halfword
lanes, `strb` assembly of a word, round trips through local RAM and table RAM. Whether the reversal happens at the table-RAM store or in the copy cannot be told apart, because a table-RAM store/load round trip is the identity.
Host-to-core uploads keep word values: little-endian ARM code and its literal words run correctly (inferred from execution).

**Corrections.** The earlier readings in this chapter that the core's byte and halfword loads use the big-endian lane (BE-32), that stores and loads differ, that a byte stored at `a` loads back at `a ^ 3`, and
that the mode-5 copy keeps each word's value were made through the reversing copy path (or from byte streams compared through it) and are superseded; the rows that carry them are marked below. The measured values in those rows are unchanged.

The original encoder program is ARM code built little-endian. It uses 3 byte loads and 1 byte store and no
halfword access in 4,368 instructions; its results reach the host through word stores, the registers above and
the bitstream writer, whose output ring holds the stream in byte order, most significant bit first (raw-bit
example below).

### Transfer and restart behaviour

The device tests in the rest of this section give the following behaviour; the details and counts follow.

| Path | Behaviour (device) |
|---|---|
| Host to core RAM: host writes `00c` (words), `014` (SDRAM), `020` (local), `000=1` inside `110=1 .. 110=0` | lands only while the core is stopped (stop answered); no DMA event; 8 KiB in 250..500 µs; up to 2,048 words per transfer proven, a single 9,312-byte transfer did not deliver its tail |
| Same, source address | bits 2:0 of `014` are ignored: a source 4 bytes past an 8-byte boundary delivers the words from 4 bytes below |
| Same, destination end | writing continues to the next 32-byte boundary of the local destination (an odd-ended transfer changes the words after it) |
| Same, into a halted but still enabled core | a transfer starting at local `0x5000` landed one word late in 78 of about 125 tries, and 4 of 1,000 restarts lost the core; with the core disabled first (`134` cleared, `130` pulsed, `108` cleared) 0 of 1,000 and 0 of 125 at `0x5000` landed wrong and 0 of 1,552 restarts lost the core |
| Core to SDRAM: mode 5 from table RAM `0x600000` (`020`, `014`, `00c`, `008=5`, `000=1`, poll `030 == 1`) | 32-, 2- and 1-word copies complete (32-word chunks at 17..19 MB/s, at most 4 polls of `030` each); words arrive byte-reversed (path test); copies up to 63 words complete, copies of 64 and 65 words stopped the whole unit (below) |
| Same, destination address | bits 2:0 of `014` are ignored: `+4` lands at `+0`, `+8` and `+16` land in place |
| Same, length | an odd word count writes one word more; multiples of 2 words write exactly |
| Host to core registers | `c0c`: all 32 bits; matrix words `34c..3c8`: low 12 bits (word 4, `35c`, kept 8 bits in the first test) |
| Core to host registers | `a00..a10`: 32 bits; a host write to `a00` does not change what the host reads back |
| Restart (`134` cleared, `130` pulsed, `108` cleared, then `108=1`, `134=1`) | the core runs from its reset vector with RAM kept; first register write after 1..2 µs for a resident program, 45..175 µs for the first start after an upload |
| Stop request (`10c`) | the idle event (`514` bit 5) follows only before the first restart |
| Local RAM | stores hold up to `0x5ffc`; `0x6000..0x7fff` does not hold stores; `0x8000` aliases `0` |

### Core address map, local RAM and DMA registers

**Core address map** (device test: a program in the core read four words at every 16 KiB of its 24-bit address
space while the host filled `0x22030000..0x2206ffff` with words naming their own SRAM offset):

| Core addresses | What a read returns |
|---|---|
| `0x000000..0x01ffff` | local RAM (the 32 KiB space, four times) |
| `0x500000..` | the core's registers (not swept) |
| `0x510000..0x52ffff`, `0x550000..0x55ffff`, `0x564000..0x56ffff` | zeros |
| `0x600000..0x60ffff` | table RAM, 64 KiB, not repeated above it |
| every other address up to `0xffffff` | the instruction word at the load's address + 8, the word the core fetched last |

No read faulted, and no read returned a host SRAM word, tagged or live, from any of the seven 64 KiB SRAM
blocks. Patterns the core left in its local RAM and table RAM did not appear anywhere in the host's SRAM: the
core and the host share no internal SRAM. A load that returns the word fetched at its own address + 8 fits a
three-stage pipeline that fetches during the load's memory cycle, as an ARM7TDMI does, as do the loop timings
under Clock (inferred).

**Local RAM** (observed in the start-up code, size inferred):

| Range | Content | Evidence |
|---|---|---|
| `0x0000..0x475f` | uploaded image, executed in place | upload length `0x4760` |
| `0x4760..0x47bf` | the only zero-initialised region (`0x60` bytes) | scatter table at `firmware 0x474c`: `{0x4760, 0x4760, 0x60, zero-init 0x130}` |
| `0x47c0..` | heap base; the `0x2ec`-byte context is its only allocation (`firmware 0x1f78`) | literal `0x47c0` at `firmware 0x3528` |
| `..0x5eff` | one stack, top `0x5f00`, shared by FIQ, IRQ, abort, undefined and SVC mode (`firmware 0x34f4..0x351c` sets every mode's SP to the same value) | |
| `0x5fc4..0x5fe0` | exception handler pointers read by the vector stubs | literals `firmware 0xd4..0xec` |

The highest address the program touches in its own RAM is `0x5fe3`, so the
local RAM is at least 24 KiB (`0x6000`) (inferred). There is no evidence of a
cache or of a direct path from the processor's load/store unit to SDRAM: every
transfer between the encoder and system memory in the firmware goes through
the DMA registers below. The 1.0.1 program uses the same stack top `0x5f00` and
the same vector-stub layout.

**DMA registers.** The registers at the start of the host window are one DMA
channel between encoder-local memory and system memory. The host and the
embedded processor drive it through the same offsets:

| Offset | Meaning | Host use (program upload) | Firmware use |
|---|---|---|---|
| `000` | start, write 1 | 1 | 1 |
| `008` | mode | never written | `5` for every local-to-system copy; `3` before the command loop (`firmware 0x202c`); mode 3 not decoded (a `7` after the loop is unreachable) |
| `00c` | length in 32-bit words | `0x11d8` (`0x4760 >> 2`) | `0x20` (128 bytes) per chunk, `2` or `1` in the statistics copy, the tail of a vector row |
| `014` | system-memory address | SDRAM address of the image | host `348[30:0]` (statistics table) and host `c08[30:0]` (vector rows) plus offsets |
| `020` | encoder-local address | `0` | `0x600000 + n*0x80` (statistics table), `0x6002a0 + n*0x80` (vector rows) |
| `030` | done, reads 1 | not read; the host waits for `514` bit 7 (IRQ59) | polled until it reads exactly 1 after every chunk |

Host upload sequence (`osos mem:0x08120bf0`, the DMA start `osos mem:0x08136390` is
its only use): IRQ reset (`500=0`, `518=1a2`, `508=1`); `110=1`; `00c`, `014`,
`020=0`, `000=1`; wait for the DMA event; `110=0`; engine reset. The host
never writes `008`. Observed in both images; that `008` selects the direction is
inferred from the firmware writing `5` only for copies whose data flows from
table RAM to a host-supplied address.

**Firmware-side sequence** (observed; complete inventory of the core's accesses to the window below `0x100`:
register-tracking scan plus manual reading of the whole image). The core writes `000`, `008`, `00c`, `010`, `014`,
`020` and reads `030`, `038`, `03c`; it never accesses `004`, `018..02c` other than `020`, `034`, or anything from
`040` up. `008`, `00c`, `014` and `020` are never read; `030` is never written and never read before a start. Every
mode-5 copy writes `020` (local), `014` (system; the load of the `P` field that supplies it sits between the two
stores), `00c` (words), `008 = 5` (rewritten for every transfer), `000 = 1`, in that order, then loops
`while (030 != 1)`: a fresh read on each pass compared for equality with 1 (not a bit test), no delay.

| Site | Transfers | `020` | `014` | `00c` |
|---|---|---|---|---|
| statistics copy `firmware 0xd60`, warm-up (`0xd84..0xdb4`) | 40 identical (loop to `0x28`), after the header total was stored at `0x600000` and before the table is padded | `0x600000` | `348[30:0]`, no offset | 2 |
| same, table (`0xdf4..0xe2c`) | 4 (chunk i = 0..3) | `0x600000 + i*0x80` | `348[30:0] + i*0x80` | `0x20` |
| same, last word (`0xe30..0xe5c`) | 1 | `0x600200` | `348[30:0] + 0x200` | 1 |
| vector row `firmware 0x1a7c` (called from `0x1ca4`) | `len >> 7` chunks, then one tail of `(len >> 2) % 32` words if non-zero | `0x6002a0 + i*0x80` | `c08[30:0] + row*0x280 + i*0x80` (`row` = `S+0xdc`, incremented after the row) | `0x20`, tail |
| `main` `firmware 0x2018..0x2034` | one start, mode 3 | not written | not written | not written; `030` not polled |
| `main` dead tail `0x203c..0x2074` | mode 7 after `010 = ((+a8 & 0x1f) + 7) >> 3` and `03c < 8` (unsigned) | | | never executed |

- The vector-row length is `0x280` (a full row of 40 macroblocks) or `(mb % 40 + 1) * 16` at the last macroblock, and
  the copy happens only when host `c08` bit 31 is set (`P+0xe0`).
- The system address is the 31-bit field of `348`/`c08` (`& 0x7fffffff`; bit 31 is the enable) plus the offsets,
  exactly as the host wrote it; the firmware enforces no alignment of the base.
- Before the table copy, record indices from the slice count (`ctx+0x2a4`) up to 31 are padded: five zero words
  (`+4..+0x14`) per index (signed compare against `0x20`, so nothing is padded for 32 or more slices); the fifth word
  overlaps the next record's first word and for index 31 reaches `0x600204`. The table words were stored by CPU
  stores long before the copy; only the header total (`TBL(0)`) is stored directly before the first warm-up copy.
- The mode-3 start is the only one of its kind: issued once, with `00c/014/020` as the host upload left them, never
  polled; the later `008` writes replace the mode. In the device tests below a mode-3 start left `030` at 0
  (never completed), so all mode-5 copies of the original program are issued while that start is outstanding
  (inferred).
- Engine state at each copy (observed): both copy kinds run with `52005c == 1` (see the busy window below) and the
  frame configuration programmed. The vector-row copy is issued mid-slice, after the record decode and before the
  macroblock syntax or kick; the writer holds the slice header and earlier macroblock bits and its output DMA may
  still be draining (nothing waits for `038/03c` there). The statistics copy follows the end-of-frame flush, so the
  writer FIFO is empty and its output DMA idle, and then (when not bypassed) `PIC+168/16c`, `PIC+160` (only with rate control A), `a00` and `TBL(0)` have been written.

**Device tests with a test program in the core** (the program was uploaded by
the host sequence above). The test program took its arguments from the matrix
words `34c..`; the host wrote 32-bit values and the core read back only the
low 12 bits of words 0..3 and the low 8 bits of word 4. Every system address
in the DMA rows below therefore reached `014` as the low 12 bits of the
intended buffer address, inside the first 4 KiB of the system address space.
Those rows record what the engine does with such an address, not with a
valid buffer:

| Test | Result | Type |
|---|---|---|
| Start-up | the core did not reach its first marker within 500 ms after the upload; it started once the host wrote `108=1` and `134=1` | device |
| Local RAM | reads at `0x8020..0x802c` return the words at `0x20..0x2c` (the address space wraps at `0x8000`); reads at `0x6020..` do not. Whether `0x6000..0x7fff` holds stores is not shown by this test | device |
| Local RAM above `0x6000` | a program whose stack sat just below `0x8000` answered every command that does not touch the stack and none that does; a host transfer to `0x6400` read back, through the core, as other words; stores at `0x6000..0x7ffc` do not hold, at `0x5ffc` they do | device: 24 KiB |
| Matrix words | host wrote `11111111..55555555` to words 0..4, the core read `111, 222, 333, 444, 55`; loop counts `0x4e20`, `0x30d40` arrived as `e20`, `d40`, and loop times scaled with the truncated counts | device |
| `008=5`, 8 words, `020` = core RAM `0x3400` or table RAM `0x600000`; `014` truncated | `030` reads 1; the intended buffer is unchanged | device |
| `008=3,0,1,2,6`, `020` in core RAM, `014` truncated | `030` never read 1 within 200,000 polls | device |
| `008=4`, `020` in core RAM, `014` truncated | `030` read 1; the core's buffer did not receive the intended data | device |
| `008=7`, `020` in core RAM, `014` truncated | the whole device stopped responding (no further screen update, hard reset needed); twice | device |
| `008=3`, `020` = table RAM `0x600000`, `014` truncated | the whole device stopped responding; once | device |
| `008=3`, started by the core, `020` in core RAM, `014` a whole SDRAM buffer address, 16 words | `030` never read 1 in 200,000 polls; no word arrived; the device kept answering | device |
| `008=7`, started by the core, same setup as the previous row | same result as mode 3: `030` never read 1, no word arrived, the device kept answering (the earlier stops of mode 7 used a truncated `014`) | device |
| `008=3` and `008=7`, started by the host into core RAM after the core was stopped and disabled, 16 words | no word arrived in place; the core stopped answering afterwards and had to be restarted; the device kept answering | device |

With the arguments sent in 11-bit pieces and echoed back whole, so that `014`
held the intended SDRAM buffer address:

| Test | Result | Type |
|---|---|---|
| Matrix words | all 32 words read back 12 bits from the host; values sent in 11-bit pieces arrive whole | device |
| Clock | single loops: 98 M ALU, 51 M load, 34 M multiply instructions per second | device |
| Host programs `008` (untouched, 3, 0, 1, 2, 4, 6), `00c`, `014` in SDRAM, `020` in core RAM or table RAM, `000=1`, with or without `110=1` | nothing arrives at `020`; with `110=1` the event bit 7 is raised; table RAM with `110=1` stopped the core | device |
| Core reads SDRAM addresses `0x083b2200`, `0x883b2200`, `0x283b2200`, `0x483b2200` | each returns the word at local `0x2200` (the same as `0x003b2200`); in the later address-map test `0x3b2200` lies in a range with nothing behind it, where a read returns the last fetched instruction, so the match with local `0x2200` is not confirmed | device |
| `008=5`, 8 words, `020` = table RAM `0x600000`, `014` in SDRAM | `030` reads 1; the SDRAM buffer is unchanged | device |
| inbound `008` = 3, 0, 1, 2, 6, 32-word chunks, `020` = table RAM `0x600000`, `014` in SDRAM | `030` never reads 1 within 200,000 polls | device |
| inbound `008=4`, same | `030` reads 1; the local buffer does not hold the SDRAM data | device |
| host closes the engine (`10c=0`, `134=0`, `130=1`, `130=0`, `108=0`, `048=1`, `508=1`, clocks gated) after inbound transfers timed out | on four of eight runs the whole device stopped responding (hard reset needed) | device |
| original program, preset 5: header command, one 64x64 frame, commands 5 and 4 | completes and writes its output to the SDRAM ring | device |
| the lane test and the byte-record test above (mode-5 copies of 31 or 32 words from table RAM, outside any busy window and without a frame configuration) | both completed with status 0 in 4.1 and 9.2 ms | device |
| copy-rate run: after upload and boot, mode-5 copies from table RAM to SDRAM in chunks of 1, 2, 4, ... 512 words (32 KiB per chunk size), without busy window or frame configuration | the unit stopped answering over USB: the host's read timed out 1.03 s after the start command, with no result record and no earlier step reported; the same run limited to the copy-rate part stopped the same way when repeated | device (hang; the step was not identified in the run itself) |
| copy ladder, engine opened and idle for 50 ms, then one mode-5 copy at a time from table RAM with the start of each acknowledged first: 32 words, 2 words, 1 word, then 64 words | the first three copies completed (each next step was acknowledged only after the previous copy returned); the 64-word copy stopped the whole unit: the host's read timed out 1.0 s after the acknowledgement that preceded it, USB dead, reset needed | device (hang; identifies the copy-rate hang as the first chunk above the firmware's 32 words) |
| second copy ladder after a fresh start: idle 50 ms; 32, 2, 1 words; 2, 4, 8, 16 words; eight 32-word copies back to back; eight 1-word copies advancing by 4 bytes | all completed (4..5 µs per copy, 1..4 polls of `030`); a 1-word copy to an 8-byte-aligned destination also changed the next word, one at `+4` from such a boundary did not | device |
| single mode-5 copies of 33, 48, 56 and 63 words (each after a fresh start, start acknowledged first) | all completed in 4..6 µs; each wrote exactly its words, and the odd counts (33, 63) also changed the 1 word after the end; polls of `030` grew by about 1 per 8 words: 5, 6, 7, 8 | device |
| single mode-5 copies of 64 and 65 words | each stopped the whole unit (USB dead, the host's read timed out after the last acknowledged checkpoint, which came just before the copy) | device (hang) |
| mode-5 copy size limit | the largest single copy that completes is 63 words; both sizes at or above 64 that were tried (64, 65) stop the unit, and 65 did not behave as 1 word, so the count does not wrap at 6 bits; the original firmware copies at most 32 words (`0x20`) per transfer; sizes above 65 were not tested | device (single copies from table RAM to SDRAM) |
| core-started transfers with `008` = 0, 1, 2, 3 and 6 (window filled, `014` in SDRAM, `020` in local RAM or table RAM) | `030` never read 1 in 200,000 polls, nothing landed; the unit was not stopped, `008` = 3 included | device |
| core-started transfer with `008` = 4 | `030` read 1 after 4 polls, nothing landed | device |

The original program uses table-RAM addresses only for `020` (observed).

## Use by the iPod OS

All encoder MMIO in the iPod OS is in the register layer called by one thread,
`VideoEncodeThread` (created at `osos mem:0x080bb61c`, name string
`osos mem:0x080bb68c`), owned by the camera pipeline constructor
`osos mem:0x0809c478`. Its output goes to the MP4 writer for camera clips under
`/DCIM`. The encoder is used only for camera video recording (observed callers;
bounded negative search: all literals `0x3e400000..0x3e4fffff` and the
`movs #0xf9; lsls #22` construction in the image, the playback, voice-memo and
TV-out paths). No diagnostics, restore or bootloader module touches the block
(bounded negative search over all their programs for the same constants).

Preset selection (`osos mem:0x080f4ea0`, dispatcher `osos mem:0x0812010c`):

| Preset | Selected when | Picture | Rate | Rate mode | Streams |
|---|---|---|---|---|---|
| 5 | default | 640x480, 30 fps, IDR period 30 | 2.5 Mbit/s | 1 | 0 |
| 4 | `_look_ahead_video_encoding` exists | as 5 | 2.5 Mbit/s | 2 (delayed) | 1 and 0 |
| 6 | `_hifi_video_encoding` exists (checked first) | as 5 | 13.5 Mbit/s, QP 0 start | 0 | 0 |

Both files are looked up in `iPod_Control\Device\` only when
`_enable_options` exists there (names stored shifted left by one bit at
`osos mem:0x080d6728`, `0x080d7874`, `0x080d89b4`; checks `0x080d7824`, `0x080d895c`).
Preset 6 also writes a `.lum` side file. All three are Baseline level 3.0
CAVLC: the entropy flag (host `310` bit 0) is 0 for every preset, so the
firmware's CABAC path is never selected by the iPod OS. The dispatcher also
defines other presets (up to 1280x720) that no caller selects.

The host issues only commands 1 (header) and 2 (picture); the command word is
written in one place (`osos mem:0x0813632c`, callers `0x0812cd84` and `0x0812d084`).
Commands 4 (stop) and 5 (per-stream update) are never issued; the host stops
the engine by reset. Stream indices 2..8 are never used. The program image is
uploaded once per recording start; no other data is ever DMAed into the
encoder and nothing is read back from its local RAM.

A function-by-function walkthrough of the program, with start-up, every
command handler, the call tree, the record layouts and experiments run on the
image, is in [video-encoder-firmware.md](video-encoder-firmware.md).

## Firmware engine blocks, header writer, macroblock loop and rate control

Everything below comes from the 112-function disassembly of the uploaded program. Addresses are firmware addresses
(`firmware 0xADDR`). Value expressions are **observed** unless marked *inferred*. Register roles are inferred from
the access pattern, because the firmware contains no names.

Two entry points are stubs. `firmware 0x1ef8` (header) loads the context and jumps to the body at `firmware 0xbec`;
`firmware 0x1ee4` (frame) jumps to the body at `firmware 0x18c4`. Decompiler listings of these two merge stub and body.

### Firmware state used below

| Name | Where | Meaning |
|---|---|---|
| context (ctx) | block allocated at `firmware 0x1f78`, size `0x2ec` | base pointer; `ctx+0x00` points to the result records |
| P | `ctx+0x27c` = `ctx+0x18c`, `0xe8` bytes | per-stream parameters, filled from host registers by `0x924` and `0x3b88` |
| S | `ctx+0x278` = `ctx+0xac`, `0xe0` bytes | per-macroblock decoded fields, filled by `0x3688` from block `0x200000` |
| rate state | `ctx+0x20..+0xa8` | rate-control variables, saved per stream in the result record (see below) |
| stream slots | `ctx+0xa8`, eight slots of `0x58` bytes | P is copied in by `0x1674` and out by `0x368`; slots 4..7 hold the pre-frame backup (`stream+4`, `firmware 0x18e4`) |

| Frame type `ctx+0x298` | Meaning | Evidence |
|---|---|---|
| 2 | IDR picture (NAL `0x65`) | `0x1340` |
| 0 | I picture, not IDR (NAL `0x61`, I slice) | `0x1340` |
| 1 | P picture (NAL `0x61`, P slice) | `0x1340` |

Type choice (`firmware 0x1610`): the first frame, every frame when the period is 0, and every `period+1`-th frame is type 2, otherwise 1, where
`period = P+0x18` = host `308`. Host `3d4` overrides it: bit 0 enables, bits 2:1 give the forced type 0, 1 or 2
(`0x3b88` `P+0x48/+0x4c`). The frame counter since the last IDR is `P+0xb8`, the total frame counter `P+0xbc`;
both advance in `0xd10`.

## Register blocks

### Block `0x00520000` : bitstream writer and entropy coder (inferred)

Every header and slice-header bit goes through it. Raw bits use `+3c` (count), `+40` (value), `+38` (strobe) after
`+34` reads non-zero (`firmware 0x4374`). Exp-Golomb codes use `+0c` after `+34` reads exactly 1: `value<<16`
is `ue(v)` (`0x3894`), `value<<16 | 1` is `se(v)` (`0x3874`). The use sites confirm both (ue for sizes and
macroblock type, se for QP deltas).

| Offset | Access | Value / meaning | Routine | Stage |
|---|---|---|---|---|
| `+00` | W | `4` raw-bit mode; `2` then `4` at slice set-up; `0x10` CABAC slice init (after `+48`, `+4c`); `1` frame start | `0x68c`, `0x5c0`, `0x352c`, `0x4084` | header, slice, frame set-up |
| `+04` | W | kick: `4` macroblock residual/syntax (waits `+20`); `0x800` motion data of a P macroblock (waits `+50`); `0x80` intra prediction modes (waits `+50`); `0x10000` CABAC macroblock (waits `+20`) and end of slice | `0x3d04`, `0x38b0`, `0x1d88` | per macroblock |
| `+08` | W | entropy mode: `4` when `P+0x24 = 0` (CAVLC), `0x80` when 1 (CABAC) | `0x4084` | frame set-up |
| `+0c` | W | Golomb data port: `v<<16` ue, `v<<16\|1` se, `v<<16\|2` / `v<<16\|3` coded-block-pattern code (3 for inter, 2 for intra macroblocks; *inferred* me(v) tables) | `0x3894`, `0x3874`, `0x3d04`, `0x1340` | header, slice, macroblock |
| `+10` | R/W | macroblock address `ctx+0x2ac` written each macroblock; low 3 bits cleared at frame start | `0x4060`, `0x4084` | per macroblock, frame set-up |
| `+14` | W | `P+0x08 \| P+0x0c<<16` (padded width and height in pixels) | `0x4084` | frame set-up |
| `+20` | R | macroblock done (polled non-zero) | `0x1d88`, `0x3d04` | per macroblock |
| `+30` | R/W | writer control: `0x32` at header start; `&0x1f` inside the flush after the 32 one-bits and the alignment filler, and before the zero padding of `0xf3c` and the CABAC `00 00 03` units; `\|0x20` after final flush; bit 5 enables emulation-prevention bytes (it is set while start codes and NAL bodies are written: `0x32` at header start, set again by every flush; the start code is still not escaped) | `0xbec`, `0x25c`, `0xf3c`, `0xe8c` | header, end of frame |
| `+34` | R | ready flag for the data ports | `0x4374`, `0x3894` | all |
| `+44` | R/W | **total bits written** (*inferred*: `&7` is the bit position in `0x528` and `0x1104`, `>>3` gives bytes in `0x19d4`); zeroed at each header NAL and at frame end | `0x68c`, `0x5c0`, `0xf3c`, `0x1104` | all |
| `+48` | W | CABAC slice init: `P+0x40<<5 \| P+0x24<<3 \| mb_row<<15 \| mb_col<<8`; CAVLC macroblock: `skip<<7 \| cbp<<1 \| i16`, `i16` = 1 for Intra16x16 types (1..24 in I slices, 6..29 in P slices), 0 for I_NxN, inter and skipped macroblocks | `0x352c`, `0x3d04` | slice, macroblock |
| `+4c` | W | CABAC slice init: `P+0x54<<12 \| slice_type<<8 \| P+0x44<<6 \| slice_qp \| 0x800000` (slice type `ctx+0x29c`: 0 I, 1 P, 2 IDR); CAVLC macroblock: the record's type field `S+0x0c` (`+00[5:0]`), written before `write_mb_type` runs | `0x352c`, `0x3d04` | slice, macroblock |
| `+50` | R | motion/intra data kick done | `0x3d04`, `0x38b0` | per macroblock |
| `+54` | W | `0`, then `1` before the final `0x10000` kick; `0` after (end-of-slice request) | `0x1d88` | end of slice |
| `+58` | W | `P+0x34` (macroblock count of the picture) | `0x4084` | frame set-up |
| `+5c` | W | `2` then `1` at frame set-up, `0` at frame end (busy window; every mode-5 copy of the program runs inside it) | `0x1834`, `0xd10` | frame |
| `+60` | R/W | read and written back at frame end, after `+5c=0` (acknowledge) | `0xd10` | frame |
| `+68`, `+6c` | R | bit alignment state `8 / 0x10 / 0x18`; byte count that decides how many `00 00 03` units the tail needs | `0x25c`, `0xe8c` | end of frame |
| `+70` | W | `P+0x5c` (active reference count) | `0x4084` | frame set-up |
| `+78` | R/W | **escape-byte count**: bit total is `+44 + +78*8` everywhere (*inferred* emulation-prevention bytes); clamped to 1 in `0x1340`; written only with 0 (each header, each slice start, frame end) | `0x68c`, `0x1104`, `0xf3c` | all |
| `+b4` | W | `0` | `0xbec`, `0xf3c` | header, end of frame |
| `+c8` | W/R | handshake: write `1`, poll until `0`. Per macroblock fetch in `0x4060`; also at the last macroblock in `0x1104` | `0x4060`, `0x1104` | per macroblock, end of frame |
| `+a8`, `+dc`, `+f0` | R | start-up and flush-done status (`+a8&0x1f` feeds host-side offset `010`; `+dc` and `+f0` polled in the final flush) | `0x2018`, `0x25c` | start-up, end of frame |

Also accessed: `+60` read and written back unchanged at frame end, `+80` read once and discarded.

Device test (core idle, no frame configured): `+20`, `+34`, `+44`, `+50`, `+a8`, `+dc` and `+f0` of this block read 0 and read 0 again on a second read.

Unknown: bit meanings of `+20`, `+50`, `+30` low five bits, `+60`, `+dc`, `+f0`.

**Port protocol** (observed; `firmware 0x25c`, `0x352c`, `0x3874`, `0x3894`, `0x3d04`, `0x4060`, `0x4084`, `0x4374`):

- *Ready predicates.* The data ports test `+34` differently: raw bits wait for `!= 0`, the Golomb port (ue, se,
  coded block pattern) waits for `== 1` exactly. The firmware polls before every port write and never after one.
- *Raw-bit write order.* `+40 = value`, `+3c = count`, `+38 = 1` last (strobe); no completion poll, the next port
  write polls `+34`. Needs `+00 = 4`.
- *Golomb port.* `+0c = value<<16 | mode`; for modes 2 and 3 the value is the raw coded block pattern and the engine
  maps it to the code (inferred).
- *Kicks.* `+04 = 0x80` (intra prediction modes) and `0x800` (motion data) are followed by a poll of `+50 != 0`;
  `+04 = 4` (residual, or a skipped macroblock) and `0x10000` (CABAC) by a poll of `+20 != 0`. The firmware never
  writes `+20` or `+50`, so the engine clears them when a kick is written (inferred).
- *Macroblock parameter words (CAVLC).* `+4c = mb_type` before the type code; `+48 = skip<<7 | cbp<<1 | flag`
  (flag: type in the coded range) before kick 4; a skipped macroblock writes `+48 = 0x80 | cbp<<1`.
- *Fetch handshake.* `+c8 = 1`, poll until `0`, then `+10 = macroblock address`. Records at `0x200000` are valid only
  after it and are read with plain loads (words 0 and 4 once each).
- *`+00` sequence.* Header command: `+30 = 0x32`, `+44 = 0`, `+78 = 0`, `+b4 = 0` once, then `+00 = 4`, `+44 = 0`,
  `+78 = 0` at the start of each SPS and PPS. Frame set-up: `+14`, `+58`, `+70`, reference planes, `+10 &= ~7`,
  `+00 = 1`, then `+08` (`4` CAVLC, `0x80` CABAC). Slice set-up: `+00 = 2`, `+00 = 4`, read `+44` (slice start bits),
  `+78 = 0`, slice header; CABAC only: `+48`, `+4c`, `+00 = 0x10`.
- *Counters.* `+44` is only read in the slice and macroblock paths (written 0 at header NAL starts and frame end);
  `+78` is written only with 0 and clamped to 1 after a slice start code; `+30` is not touched in those paths.
- *Busy window.* `+5c = 2`, `+5c = 1` in frame set-up (the first write is visible only in the disassembly); `+5c = 0` in
  frame finish, after the statistics copy; then `+60` is read and written back unchanged, host `514` bit 1 is polled
  until clear and `50c = 1` is written. Every copy to system memory issued by the program lies inside this window.
- *Flush (`0x25c`).* 32 one-bits plus 0..24 more chosen by `+68` (state 8: 24 bits, `0x00ffffff`); `+30 &= 0x1f`;
  host `010 = 0`; wait `03c < 8`; wait `038` = `0x80` (a second read only if the first is not `0x80`) or 1; if `03c`
  (read again) is non-zero, pad `8 - n` words of ones, wait `03c == 0` and `038 == 0x80`; `+30 |= 0x20`; poll until `+f0` reads 0 and, unless the second argument is 1 (header flush), `+dc` reads 1 (each pass reads `+dc` first, then `+f0`).

### Block `0x00550000` : picture / macroblock pipeline parameters (inferred)

Frame-level configuration and rate-control feedback. The upper half (`+140..+190`) mirrors host `900..944`
with a fixed offset of `0x7c0` for the host copy done in `0x4084` (`900->140`, `904->144`, `908->148`, `90c->14c`,
`910->150`, `914->154`, `91c->15c` … `944->184`).

| Offset | Access | Value / meaning | Routine | Stage |
|---|---|---|---|---|
| `+00` | W | host `600>>1` (also kept in `ctx+0x294`; non-zero selects the tiled reference layout) | `0x1f78` | start-up |
| `+14` | W | slice limit: `P+0x80` (mode 0), table entry `host[34c+4*slice]` (mode 2), else `0xfff`; modes 0 and 2 write `0xfff` when the slice count is `>= 0x1f` (signed) or the limit is 0; mode 1 writes only `P+0x7c = 0x7fffffff` (slice count `>= 0x1f`) and never this register; other modes write nothing; slice mode off (`P+0x74 == 0`) writes `0xfff` | `0x12a4` | per slice (from `0x352c`) |
| `+18`, `+24` | W | host `120`, `124` | `0x1f78` | start-up |
| `+1c`, `+20` | W | constants `4`, `1` | `0x1f78` | start-up |
| `+30`, `+34` | W | host `800`, `804` (input planes) | `0x4084` | frame set-up |
| `+3c..+48` | W | four reference/reconstruction plane addresses: `base`, `base+N`, `base+2N`, `base+2.5N` with `base = P+0x60` (host `80c`) and `N = P+0x08 * P+0x0c`; written only when `P+0x58` is 0 (otherwise `+8c..+98` are written and these four are not); a tiled variant is written when host `600>>1` is non-zero | `0x3f0c` | frame set-up |
| `+4c` | W | host `810` | `0x1f78`, `0xbec` | start-up, header |
| `+80` | W | deblocking: `P+0x64 \| (P+0x6c&0xf)<<8 \| (P+0x70&0xf)<<3` | `0x352c` | per slice |
| `+84` | W | host `32c` | `0x4084` | frame set-up |
| `+88` | W | `P+0x58<<31 \| P+0x50<<8 \| P+0x5c` (reference configuration) | `0x3f0c` | frame set-up |
| `+8c..+98` | W | host `334`, `338`, `33c`, `340` when `P+0x58` is set | `0x3f0c` | frame set-up |
| `+140` | W/R | host `900`; low 6 bits read back as frame start QP | `0x4084`, `0x1834` | frame set-up |
| `+144`, `+148`, `+150` | W | host `904`, `908`, `910` | `0x4084`, `0x2104` | frame set-up, header |
| `+14c` | W | QP window `min \| max<<8` (host `90c` raw, or the computed window when rate control A is on) | `0x4084`, `0x1834` | frame set-up |
| `+154` | R/W | host `914` (`0xf` when `P+0xdc` is set); written back to host `914` | `0x4084` | frame set-up |
| `+158` | R | last QP, low 6 bits, copied to host `918` | `0xf3c` | end of frame |
| `+15c` | W | `bits_per_mb (16 bit, capped 0xffff) \| weight<<16` | `0x1834`, `0x2580` | frame set-up |
| `+160` | W | virtual buffer level in bits (`ctx+0x20`) | `0x2104`, `0x2628`, `0x27d4` | header, end of frame |
| `+164` | W | buffer size in bits (`ctx+0x28`) | `0x2104`, `0x27d4` | header |
| `+168` | W | `ctx+0x14<<28 \| ctx+0x2c<<16 \| ctx+0x48` (default `0x80460046`) | `0x2580`, `0x1834`, `0x26f8` | header, frame, end of frame |
| `+16c` | W | `ctx+0x54 \| ctx+0x4c<<16` (default `0x00640032`) | `0x2580`, `0x26f8` | header, end of frame |
| `+170`, `+17c`, `+180`, `+184` | W | defaults `0x0020003a`, `0x00015a30`, `0x00000090`, `0x00006478` | `0x2580` | header |
| `+174` | R | frame statistic, divided by the macroblock count in `0x26f8` | `0x26f8` | end of frame |
| `+178` | W | `ctx+0x10<<8 \| rate_flag<<7 \| ctx+0x5c` (default `0x000002b0`) | `0x2580`, `0x1834` | header, frame |
| `+190` | W | host `814` | `0x4084` | frame set-up |

Device test (picture block, stores and loads by the embedded processor, each word restored; every bit stored as `old ^ bit` and read back): `+174` reads 0 with no frame; the bits that hold a stored value are

| Offset | Bits that hold | Fit with the firmware's fields |
|---|---|---|
| `+168` | `0xf3ff13ff` | bits 31:28 (`ctx+0x14`), 25:16 (`ctx+0x2c`, capped `0x3ff`), 9:0 (`ctx+0x48`, capped `0x3ff`) and bit 12 |
| `+16c` | `0x01ff01ff` | two 9-bit fields (`ctx+0x4c`, `ctx+0x54`, clamped to `0x1ff`) |
| `+170` | `0x007f00ff` | not named |
| `+178` | `0x0000ffff` | bits 15:0 (`ctx+0x10<<8 \| rate_flag<<7 \| ctx+0x5c`) |
| `+17c` | `0x000fff7f` | not named |
| `+180`, `+184` | `0x0000ffff` | not named |

Every word was restored exactly after its walk.

Unknown: all bit meanings of `+168..+184`; what `+174` accumulates.

### Block `0x00560000` : reference and prediction set-up (inferred)

Written at frame start and per slice; the only value the firmware reads back is `+0c`.

| Offset | Access | Value / meaning | Routine | Stage |
|---|---|---|---|---|
| `+00` | W | `P+0x08 \| P+0x0c<<11` (padded size) | `0x4084` | frame set-up |
| `+04` | W | `is_P \| profile<<4` (`is_P = ctx+0x2a0`, profile `P+0x1c`) | `0x4084`, `0x352c` | frame, slice |
| `+08` | W | `0x1000000` when the frame counter `P+0xbc` is even, `1` when odd (two alternating reference sets) | `0x4084` | frame set-up |
| `+0c` | W, R | `is_P`; per slice `(old&0xf)`, `\|0x10` when the refresh flag `ctx+0x2b8` is set on a P picture without references | `0x4084`, `0x352c` | frame, slice |
| `+14` | W | `3` at frame start; `2` per slice when slice mode is on and the macroblock is not the first | `0x4084`, `0x352c` | frame, slice |

### Block `0x00200000` : mode and motion engine output (inferred)

The firmware never writes `+00..+3c`. It only reads them; the one write is `+a0`. The earlier page note of
"22 bulk writes" is **not found** in the image (searched: all immediate loads of `0x200000`, all literal-pool words,
whole `0x4760` image). The read pattern is a per-macroblock result record:

| Offset | Bits | Decoded into | Meaning (inferred) | Routine |
|---|---|---|---|---|
| `+00` | `5:0` | `S+0x0c` | type field: selects the vector words decoded in P slices (0 16x16, 1 16x8, 2 8x16, 3 and 4 8x8); written to `+4c` for every coded macroblock; coded as `mb_type` only for intra macroblocks of P slices (I_NxN 5, Intra16x16 6..29); a value of 3 in a P slice is coded as P_8x8ref0 (type 4) when `P+0x5c = 0` | `0x3688`, `0x38b0`, `0x3d04` |
| `+00` | `6` | `S+0x04` | intra flag | `0x3688` |
| `+00` | `9:7` | `S+0x10` | class field, the coded `mb_type` source: inter macroblocks code the class (3 becomes 4 when `P+0x58 = 0`, 4 becomes 3 when `P+0x58 = 1`); intra macroblocks of I slices code class 0 as Intra16x16 (type `1 + pred + 4*chroma_cbp`, `+12` with luma cbp), class 1 as I_NxN (type 0), class 2 as type 1; intra macroblocks of P slices take the type field `+00[5:0]` instead (static) | `0x3688`, `0x38b0` |
| `+00` | `10` | `S+0xd4` | skip flag | `0x3688` |
| `+00` | `13:12` | `S+0xd0` | Intra16x16 prediction mode | `0x3688`, `0x38b0` |
| `+00` | `15:14` | `S+0xcc` | intra chroma prediction mode, written with `ue` after the intra kick | `0x3688`, `0x38b0` |
| `+00` | `== 0xffffffff` | `ctx+0x2c8 = 1` | end-of-slice marker, honoured only when slice mode `P+0x74` is on | `0x1d88`, `0x1ca8` |
| `+04` | `19:14` | `S+0x24` | `mb_qp_delta` (6-bit, sign-extended before `se`) | `0x3688`, `0x3d04` |
| `+04` | `25:20` | `S[0]` | coded block pattern | `0x3688` |
| `+04` | `31:26` | `P+0xcc` | running value, stored per macroblock; at slice close, when `P+0xc8` is set, `P+0xcc - P+0xd0` is added to the record word before it goes into the statistics table and `P+0xd0` takes `P+0xcc` | `0x1ca8`, `0x1d88`, `0x1104` |
| `+08` | all | stats table word | unknown quantity, copied to table | `0x1104` |
| `+20..+2c` | `9:0` used | `S+0x2c,+0x34,+0x3c,+0x44` | per-partition vector component, P slices only: type field `+00[5:0]` 0 uses `+20`; 1 (16x8) uses `+20` and `+28`; 2 (8x16) uses `+20` and `+24`; 3 and 4 use `+20..+2c`; unused partitions read 0 | `0x3688`, `0x1b5c` |
| `+30..+3c` | `8:0` used | `S+0x30,+0x38,+0x40,+0x48` | partner component per partition | `0x3688`, `0x1b5c` |
| `+a0` | W | `1` when `P+0x74 == 1` (exactly), `P+0x78 == 1` and `+44 >> 3` is above `P+0x7c` (unsigned) while the macroblock address is below `P+0x34 - 5` (signed); `0` at the end marker when `P+0x74` is non-zero and `P+0x78 == 1` | `0x19d4`, `0x1d88` | per macroblock |

So the block is the motion/mode decision hardware: it hands the firmware the decisions, and the firmware only formats
them. `+a0` is a stop/degrade request toward it.

### Table RAM `0x00600000` (inferred)

| Address | Content | Routine |
|---|---|---|
| `0x600000` | header bit total `ctx+0x2d8 + ctx+0x2dc` (written when host `348` bit 31 is set) | `0xf3c` |
| `0x600004 + 0x10*slice` | per slice, written only when host `348` bit 31 is set: macroblock count `ctx+0x2a8`; `200004` word (plus `P+0xcc - P+0xd0` when `P+0xc8` is set); bits used `ctx+0x2e4 + ctx+0x2d4`; `200008` word. Index is the slice counter `ctx+0x2a4`, at most 32 entries | `0x1104` |
| `0x6002a0 + 0x10*(mb % 40)` | four vector words per macroblock (see below) | `0x1b5c` |

For CABAC `frame_end` (not the slice close; literal `firmware 0x1100`) rewrites the bits word of the last slice record with `ctx+0x2e4 + ctx+0x2d4` at `0x5ffffc + 16*slice_count`, after the CABAC zero words and only when host `348` bit 31 is set; with
slice count 0 that is one word below table RAM (observed).

Vector words (`0x1b5c`): word 0 `(type&7)<<28 \| (v20&0x3ff)<<16 \| v30&0x1ff`; words 1..3 the same pair for partitions 1..3.
Intra and skipped macroblocks get `intra<<31 \| skip<<15` instead (P pictures only); other types get 0.
`0x1c4c` ships a full row (`0x280` bytes = 40 macroblocks x 16) through the `0x500000` DMA registers to
`host c08[30:0] + row*0x280`, enabled by host `c08` bit 31. The table in `0x600004..` goes out at end of frame through
`0xd60` to the address in host `348[30:0]`. Before that copy `0xd60` issues 40 identical 2-word
mode-5 transfers from `0x600000` to the same address, each polled until `030` reads 1 (`firmware 0xd60`, observed).
The program's only other engine start is in `main` (`firmware 0x2018`): `008=3`, `000=1` with the length and
addresses the host's upload left in `00c/014/020`, not polled, before the command loop; every mode-5 transfer
follows it. The test program in the core started no such transfer in the device tests above.

A test program in the core that starts the writer stream the same way (`008=3`, `000=1`), sets the writer
up as `0xbec` does and writes 97 bits gets them, padded to 32 bytes, into the host's ring: the ring holds
the written bytes and the cursor `034` advanced by `0x20` (device). Mode-5 copies keep each word's value
(byte order above): a two-word copy issued by a test program at the nine points where the original program could copy, from `main`
right after the stream start to the end of the frame, lands at every point (device). After a mode-5 copy the host reads back its own values in `00c/014/020/008`, while the
core reads back the ones it programmed: host and core keep separate copies of these registers (device).
The original program's slice-statistics copy arrives (130 of 136 poisoned words at host `348[30:0]` change
after one frame) (device).

Host DMA into the core's RAM (`000` with `00c/014/020` from the host) lands while the core is stopped
(stop request answered) and inside the `110` bracket the program upload uses; without the bracket, or into a
running core, nothing arrives (device). With stop, DMA, disable, restart, 8 of 8 blocks of 8 KiB arrived and the core
kept answering. With the disable (`134` cleared, `130` pulsed, `108` cleared) before the transfer, test
programs whose stack lay above `0x6000` (outside the RAM that holds stores, below) lost the core after the
first blocks; a program with everything below `0x6000` received all 128 words of such a transfer and kept
answering (device, three runs). Likewise a restart 50 µs after a 64-byte transfer started lost the core for a
program with its stack above `0x6000`, while restarts 100..2,000 µs after the start of a 256- or 2,048-byte
transfer keep the core when the program lies below `0x6000` (12 tries at each of 9 times: the words that had
arrived are there, 2 of 12 transfers of 2,048 bytes partly at 100 µs, all whole from 150 µs on) (device).
A transfer into a core that is halted but still enabled (stop answered, `134` set) now and then lands one
word late with no error: in 1,000 cycles of stop, 256-byte transfer, restart, every transfer that started at the
4 KiB-aligned local address `0x5000` (about 125) was checked, and 78 of them read back one word further on, while
transfers starting elsewhere landed in place; 4 of the 1,000 restarts lost the core (device). With the disable
(`134` cleared, `130` pulsed, `108` cleared) between the stop answer and the transfer, the same 1,000 cycles had no
transfer land wrong, none of the 125 starting at `0x5000`, and no restart lose the core; 552 such restarts while
decoding two clips lost none either. After the disable `a00` and `a04` read 0 (device).
Transfers of up to
2,048 words are the largest proven; a single 9,312-byte transfer into a stopped core did not deliver its last
1,120 bytes as far as the program could tell (device, inferred from the program's state). No DMA event is raised
for such a transfer. 8 KiB take between 250 and 500 µs (none of 2048 words after 100 µs, 2047 after
250 µs, all after 500 µs); a core restarted immediately after the start holds only the first 80 words.
Host DMA with the `110` bracket into a running core lost the core in one run and stopped the whole device in
another (device). Restarting a stopped core (`134` cleared, `130` pulsed, `108` cleared, then `108=1`, `134=1`)
runs it again from its reset vector with its RAM kept (device).
After such a restart a stop request no longer raises the idle event (`514` bit 5): a test program that answers
it with `510=1` raised it 16 µs after the first request and never after a restart (device). Every bit the host
writes to `c0c` reaches the core: each of bits 8..31 alone and `0xffffff00`, `0xfe`, `0x00ff00f0` read back
exactly in the core (device). A host write to `a00` does not change it: a host write of 0 reads back the
program's value at once (device). A restart of a program already in RAM reaches its first register write in
1..2 µs; the first start after an upload takes 45..175 µs (device: a fresh value the host leaves in `c0c` before
each restart comes back through the core every time).
Raw 32-bit words written through the raw-bit port after a writer flush come out one bit late: the ring holds
a leading 1 bit and then the words (`0x0bad5540` arrives as `85 d6 aa a0`); 16 KiB written that way take
1.7 ms once the stream runs, and with emulation prevention on the writer counts 1024 escape bytes for that
data and writes 1024 more bytes (device). The original program starts every NAL with a start code; a start
code written into a fresh stream comes out aligned (device).
The program's bitstream reaches SDRAM through the writer: bits go to `0x520038..0x520040`, the
writer's FIFO level is `03c`, its output DMA state `038` (`0x80` idle, waited for after a flush,
`firmware 0x25c`), and the bytes land in the ring at `018..01c` with the cursor at `024/034`. A stop
request (`10c != 0`) is taken as command 4 by the command wait (`firmware 0x1f08`): the program frees its
context, writes `510=1` and spins forever (`firmware 0x1e8c`); `main`'s code after the command loop (`010`,
mode 7, `510`) is never reached (observed).
The flush's second argument skips the `5200dc` wait: the header path passes 1 (`firmware 0xcfc`), the end of
frame 0 (`firmware 0x1078`); after a header-only flush `5200dc` reads 0 (device). A test program that answers
`10c` the same way (`510=1`, then no further bus access) was opened and closed 22 times in one run, the host
waiting for `514` bit 5 before gating the clocks, without the device stopping (device).

## Header writer

The writer is called by the header handler `firmware 0xbec` in the order `0x858`, `0x68c`, `0x5c0`.
Each NAL starts with a 32-bit start code `00 00 00 01` written as `(1, 32 bits)`, then the NAL byte.

### `0x858` : picture geometry

| Result | Formula |
|---|---|
| width in macroblocks `P+0x38` | `(W>>4)`, plus 1 when `W & 15` |
| height in macroblocks `P+0x3c` | `(H>>4)`, plus 1 when `H & 15` |
| padded size `P+0x08`, `P+0x0c` | `mbw*16`, `mbh*16` |
| macroblock count `P+0x34` | `mbw * mbh` |
| crop `P+0x10` / `P+0x14` | `(mbw*16 - W) >> 1` / `(mbh*16 - H) >> 1` (2-pixel units); flag `P+0x8c = 1` when either dimension is not a multiple of 16 |

The crop flag is cleared by the stream defaults and only ever set here; `P+0x10/+0x14` and the padded sizes are not
cleared by the defaults and keep the previous header's values when the new size is aligned (the cleared flag keeps
them unused).

### `0x68c` : sequence parameter set, NAL byte `0x67`

| Syntax element | Emitted as | Source |
|---|---|---|
| `profile_idc` and constraint byte | 16 bits: `0x4200` Baseline, `0x4d00` Main, `0x6400` High (constraint flags all 0) | `P+0x1c` = host `300[1:0]` (0, 1, 2) |
| `level_idc` | 8 bits | `P+0x20` = host `300>>2` (raw level value, no mask: bits above 8 stay in `P+0x20`, only 8 bits are written) |
| `seq_parameter_set_id` | `1` bit (ue 0) | constant |
| High-profile extras | 7 bits `0x2c`: chroma 4:2:0, 8-bit depth, no bypass, no scaling matrix | profile 2 only |
| `log2_max_frame_num_minus4` + `pic_order_cnt_type` | 10 bits `0x6b`: ue(12) then ue(2); frame number is 16 bits; POC type 2 | constant |
| `max_num_ref_frames` | ue(`P+0x50 + 1`) | host `330[11:8] + 1` |
| gaps flag | 1 bit 0 | constant |
| width, height | ue(`mbw-1`), ue(`mbh-1`) | `P+0x38`, `P+0x3c` |
| `frame_mbs_only`, `direct_8x8` | 2 bits `11` | constant |
| cropping | flag 0, or flag 1 with ue(0), ue(`P+0x10`), ue(0), ue(`P+0x14`) | `P+0x8c` |
| VUI | 1 bit 0 | constant |
| trailing | `0x528`, see below | |

### `0x5c0` : picture parameter set, NAL byte `0x68`

| Syntax element | Emitted as | Source |
|---|---|---|
| ids, entropy mode, field flags, slice groups | 5 bits `0x19` (CAVLC) or `0x1d` (CABAC): pps id 0, sps id 0, entropy flag, bottom-field flag 0, ue(0) | `P+0x24` = host `310` bit 0 |
| `num_ref_idx_l0_default_active_minus1` | ue(`P+0x54`) | host `330[11:8]` (`P+0x50` and `P+0x54` both get this field at header time; `P+0x5c` keeps its default 0) |
| l1 default, weighted prediction | 4 bits `1000` | constant |
| `pic_init_qp_minus26` | se(`P+0x30 - 26`); also copies `P+0x30` to `P+0x2c` | host `900[5:0]` |
| QS, chroma offset, deblocking control, constrained intra, redundant count | 5 bits `11100` | constant |
| trailing | `0x528` | |

### `0x528` : trailing bits

It reads `+44 & 7` and writes `8 - pos` bits whose value has a single `1` at the current position (`0x80 >> pos`):
the RBSP stop bit followed by zero alignment (*inferred*) through the raw-bit port; the routine itself does not wait after the write (the next port write polls `+34`). The written value contains the stop bit (`0x80` for position 0, else a single `1` in the top of the `8 - pos` bits), so every header ends byte aligned.

### `0xe8c` : CABAC zero words (end of frame, CABAC only)

Computes `q = (+6c + 2) / 3`, writes `q` units of `00 00 03` (24 bits each, with leading zero byte fix-up for
alignment states `0x10` and `0x18`) and returns `q`; `0xf3c` adds `q*0x18` to the bit totals (*inferred*:
`cabac_zero_words`).

### The two counts in host `a08`

`0xbec` zeroes `+44`, `+78`, `ctx+0x2d8`, `ctx+0x2dc`; `0x68c` and `0x5c0` each zero `+44`/`+78` again, write their NAL
(including start code) and finish with `0x528`. After each, the total is `+44 + +78*8` bits:
`ctx+0x2d8` after the SPS, `ctx+0x2dc` after the PPS. Then `a08 = (ctx+0x2d8 >> 3) << 16 | (ctx+0x2dc >> 3)`
(`firmware 0xc5c..0xc74`): upper 16 bits = SPS byte length, lower 16 bits = PPS byte length, each including start code,
NAL byte and escape bytes. Host `a0c` after the header is `(ctx+0x2d8 + ctx+0x2dc) >> 3`.

### Slice header (`0x1340`, per slice from `0x352c`)

| Element | Emitted as |
|---|---|
| start code, NAL byte | `1` in 32 bits; `0x65` (type 2) or `0x61` (types 0 and 1) |
| `first_mb_in_slice` | ue(`ctx+0x2ac`) |
| `slice_type` + `pps_id` | I: 4 bits `0111`; P: 2 bits `11` |
| `frame_num` | 16 bits `P+0xb8` (IDR also writes ue(`P+0xbc % 2`) as `idr_pic_id` and 2 zero bits for the marking flags) |
| P only: `num_ref_idx_active_override` | `0` when `P+0xb8 > P+0x50`, else `1` plus ue(`P+0x54`); then 1 zero bit (list modification); 1 zero bit (marking) |
| non-IDR I: marking | 1 zero bit |
| `cabac_init_idc` | ue(`P+0x44`) = host `310[3:2]`, CABAC and P only |
| `slice_qp_delta` | se(`P+0x2c - P+0x30`) |
| `disable_deblocking_filter_idc` | ue(`P+0x64`) = host `314[1:0]` |
| alpha / beta offsets | se(`P+0x6c`), se(`P+0x70`) when idc is not 1; 5-bit signed from host `314[11:7]` and `314[6:2]` |

The engine register `0x550080` is repacked from the same fields (`0x352c`, disassembly) as
`idc | (alpha<<8) & 0xf80 | (beta<<3) & 0x7c`: only the low 4 bits of each offset arrive, alpha at bits 11:8 and beta at
bits 6:3, so the sign bit of the 5-bit field does not reach the engine (inferred consequence).

## Macroblock loop (`firmware 0x18c4`, entered from `0x1ee4`)

Per frame: `0x16c` selects the stream slot, `0x1834` frame set-up, `0x368` backs up P to slot `stream+4`, then the loop
below, then `0xf3c`, `0xd10`, `0x368` (store P to slot `stream`), and `0x28fc` (store the result record) when rate
control is on and the bypass flag `ctx+0x288` is 0.

One iteration of the outer loop is one **slice**, not one macroblock:

| Step | Routine | Action |
|---|---|---|
| 1 | `0x1550` | refine picture type for this slice. With slice mode off (`P+0x74 = 0`) it only sets `ctx+0x2a0 = (type == 1)`. With slice mode on: bit `slice` of host `328` forces type 0 unless IDR; then, when `P+0xa0` is set, `ctx+0x2c4` is set and the slice type is not 2, the slice type is reset to the frame type (undoing the force-I) and a P frame without references (`ctx+0x2c0 = 0`) gets `ctx+0x2b8 = 1`; bit of host `344` forces a refresh (`ctx+0x2b8 = 1`) of a P slice when `ctx+0x2c0 = 0`; the per-slice bit tests are register shifts, so a slice number of 32 or more tests as 0. |
| 2 | `0x352c` | slice set-up: clears `ctx+0x2a8/+0x2bc/+0x2c8`, writes `bs+00 = 2` then `4`, reads `+44` and writes `+78 = 0`, writes the slice header (`0x1340`), `0x550080`, CABAC init words (`0x520048/4c`, `bs+00 = 0x10`), calls `0x12a4`, then writes `0x56000c`, `0x560004` and `0x560014` |
| 3 | handler through the pointer | codes every macroblock of the slice until `ctx+0x2c8` is set |
| 4 | `0x1104` | slice close: zero-aligns (CAVLC: stop bit and zeros through `0x528`; CABAC: zeros only), updates bit totals `ctx+0x2d0/+0x2e0/+0x2e4`, when `P+0xa0` is set sets the over-limit flag `ctx+0x2c4 = (P+0xa4 < ctx+0x2e0)` (signed, the frame total including this slice; the flag keeps its value when `P+0xa0` is clear), stores the statistics record, increments the slice counter `ctx+0x2a4`. At the last macroblock (`ctx+0x2cc`) it runs the `+c8` handshake first. |

**Function-pointer dispatch** (`0x1ee4` body, `firmware 0x1904..0x1928`): the pointer pair at `ctx+0x280/+0x284` is a
C++ pointer-to-member (low bit of the adjust word selects a virtual lookup). `0x4084` loads it from the table at
`firmware 0x45c8`: `{0x1ca8, 0}` when `P+0x24 = 0`, `{0x1d88, 0}` when 1. It selects the **entropy coder**,
CAVLC handler `0x1ca8` or CABAC handler `0x1d88`, not intra, inter or skip. Intra, inter and skip come per
macroblock from the `0x200000` record (`S+0x04`, `S+0xd4`, `S+0x0c`).

**Per-macroblock work inside the handlers** (same skeleton in both): `0x4060` (macroblock kick: `+c8` handshake, `+10` =
address), end-marker test on `200000`, last-macroblock test (`P+0x34 == ctx+0x2ac+1` sets `ctx+0x2c8` and `ctx+0x2cc`),
`0x3688` (decode the `0x200000` record into S), optional `0x1c4c` (vector dump, host `c08` bit 31), then
CAVLC: `0x3d04` (syntax, below); CABAC: kick `0x520004 = 0x10000` and wait `+20`. Finally `0x19d4`:
advance `ctx+0x2ac` (index), `ctx+0x2a8` (count), column `ctx+0x2b0` (row `ctx+0x2b4` on wrap at `P+0x38`), clear the skip run
`ctx+0x2bc` unless the macroblock was a skipped P macroblock, and raise `0x2000a0` as described above.

`0x3d04` (CAVLC macroblock layer): skipped macroblock: only `+48`/`+04` kick. Otherwise `+4c = mb_type`, `0x38b0`
(skip run as ue when the picture is P, macroblock type as ue (I16x16 type = `1 + pred_mode + 4*chroma_cbp + 12 if luma_cbp`),
sub-macroblock types `1111`, reference indices: none when `P+0x54 <= 0`; otherwise the value `P+0x5c` once per partition (1 for 16x16, 2 for 16x8 and 8x16, 4 for P_8x8, none for P_8x8ref0), as one inverted bit when `P+0x54 = 1`, else ue), motion kick `0x800` (every coded macroblock of a P slice, intra included), coded-block-pattern
code through `+0c` modes 2/3, `mb_qp_delta` se, residual kick `4`. At slice end a pending skip run is flushed with ue (`firmware 0x1d80`).

Disassembly corrections to the decompiler listing (observed): the `mb_qp_delta` se is written when the coded block
pattern is non-zero, or the slice type is 0 or 2 with a non-zero macroblock type, or a P macroblock has
`mb_type - 6 < 0x18` (unsigned); it is not written for every type 0. The macroblock-type writer `0x38b0` reads the
type class on the inter path, replaces the type by `S+0x0c` for intra macroblocks of P pictures, codes type 4 when
the type field `S+0x0c` is 3 and the reference count `P+0x5c` is 0, and ends in a tail branch to the ue writer after kick `0x80`, the chroma mode last.
`P+0xb0` accumulates `+44` deltas from before the macroblock-type code to after the `mb_qp_delta` se, so it covers the
whole macroblock header (type, references, coded block pattern, qp delta), not only the delta; the last `+44` read
follows the se port write without a poll, so the final code may not yet be counted. After the end marker
(`MBREC(0) == 0xffffffff` with slice mode on, read once) both loops go straight to their epilogue. `0x19d4` compares
`P+0x7c` unsigned with `+44 >> 3` and the macroblock address signed with `count - 5`.

Per-macroblock register **reads** from `0x550000` and `0x560000`: none, except the `0x56000c` read-modify-write in
`0x352c`. All other reads of those blocks are per frame (`0x550140`, `0x550158`, `0x550174`). All per-macroblock
information comes from `0x200000` and the `0x520000` status words.

## Rate control

Rate control is split: the firmware sets targets and windows per frame and updates its state after the frame, while
the per-macroblock QP adaptation runs in hardware (`0x550000`). Two enables come from host `900` through `0x924`:
bit 9 is `P+0xc4` (firmware rate control A: `0x2104`, `0x2628`, QP window), bit 8 is `P+0xc8` (engine rate flag,
`0x550178` bit 7). `0x3b88` re-reads only bit 8 of `900` into `P+0xc8` each frame (`P+0xc4` is not re-read; it is restored from the slot); when `P+0xc4` is set and bit 8 is clear it sets `P+0xc8` and `P+0xdc` (`P+0xdc` forces `900` bit 8 and
`0x550154 = 0xf` in `0x4084`). Command 5 with a non-zero stream byte sets the bypass flag `ctx+0x288`
(`firmware 0x248`): the firmware then skips its own rate control, copies host `91c..944` into
`0x55015c..0x550184` unchanged (with `928` and `938` ANDed against fixed masks), and answers `a00 = 0xbad0cafe`.

### Set-up at header time (`0x2104`, only when A or the engine flag is set)

With `R904`, `R908`, `R910` the host words and `period = P+0x18`:

| Result | Formula (*inferred* reading) |
|---|---|
| bits per frame | `R908 / R904` (at least 1); treat `R908` as bit rate and `R904` as frame rate |
| I-frame target `ctx+0x84` | `(R908/R904) * (period+1) / (1 + 60*period/160)` (the fraction is `(60*q1*period)/(160*q1)` with `q1 = R908/0x73`, so it is 0 when `R908 < 0x73`); the fixed ratio P : I = 0.375 comes from the constants `0x3c` and `0xa0` |
| P-frame target `ctx+0x88` | `((R908/R904)*(period+1) - I target) / period`; `I target*6/9` when `period = 0` |
| per-macroblock targets `ctx+0x7c`, `+0x80` | target `/ P+0x34`; `R908/(R904*8)` form when the target is below one frame of bytes |
| weights `ctx+0x34`, `+0x38` | constants 6 (I), 9 (P) |
| QP floor margin `ctx+0x8c` | `0x18 - (q2 * 0x24) / 1000000` with `q2 = max(R908 / R904, 1)`; 4 when `q2 >= 0x87a24` |
| buffer size `ctx+0x28` | `(period+1) * (q >> 1) + ((q * R910) >> 5)` with `q = max(R908/R904, 1)` |
| initial buffer level `ctx+0x20` | `((size * k * 8) / 0x1d1) >> 1`, `k = clamp(0x78 / i, 1, 0x1f)`, `i` = the triangular-number root of `(q / P+0x34) >> 2` (smallest `i` with `i(i+1)/2` not below it, at least 1) |
| buffer ceiling / floor | `ctx+0x94 = 3 * P target`, `ctx+0x98 = P target` |

`0x2580` first loads the engine defaults, `ctx+0x6c/+0x70` = host `90c` bits 13:8 / 5:0 (max / min QP).

### Per frame (`0x1834`)

| Step | Action |
|---|---|
| 1 | `0x1674` loads P from the stream slot; `0x27d4` restores the rate state record; `0x3b88` re-reads the host words; `0x1610` picks the type; `0x4084` writes the engine |
| 2 | steps 2 to 5 run only when `P+0xc4` (rate control A) is set. Type 0 or 2: `ctx+0x40 = ctx+0x7c`, target `ctx+0x78 = ctx+0x84`, weight `ctx+0x30 = ctx+0x34`, `ctx+0xa4 = 0`, `ctx+0xa0 = 0`; type 1: the `+0x80`, `+0x88`, `+0x38` set, `ctx+0xa4 = 1` and `ctx+0xa0` counts P frames since the last I |
| 3 | from the second frame (`P+0xbc > 0`): `QP = clamp(0x550140 & 0x3f, ctx+0x70, ctx+0x6c)` (the engine copy of host `900` written by `0x4084`, signed compares) stored in `P+0x2c` (it goes into `slice_qp_delta`); on the first frame `P+0x2c` is host `900[5:0]` unclamped (set by `0x3b88`) |
| 4 | new floor: `lo = min(ctx+0x6c, 4)` if `QP < 6`, else `lo = min(ctx+0x6c, ctx+0x8c, QP-1)`; then `lo = max(lo, host 90c[5:0])`; stored in `ctx+0x70` |
| 5 | `0x55014c = lo \| ctx+0x6c<<8`; `0x55015c = min(ctx+0x40, 0xffff) \| weight<<16` |
| 6 | whether or not rate control A is on (and when not bypassed): `ctx+0x08` = 1 when `P+0xc8` is set and `P+0xdc` is clear, else 0; `ctx+0x74 = 0`; `0x550168 = ctx+0x14<<28 \| ctx+0x2c<<16 \| ctx+0x48`; `0x550178 = ctx+0x10<<8 \| ctx+0x08<<7 \| ctx+0x5c` |

So the QP update the firmware performs is a window update, not a per-macroblock rule; the actual start value is
`host 900[5:0]` (set by the host after reading `918`) and the hardware moves QP per macroblock inside the window,
steered by `0x550160` (buffer level) and `0x55015c` (bits per macroblock). Whether the hardware itself clamps the
unmodified `0x550140` start value into the window is unknown.

### After the frame (`0xf3c`, `0x2628`, `0x26f8`)

| Step | Action |
|---|---|
| `918` | `0x550158 & 0x3f` (last QP) |
| padding | host `3d0` bit 31 enables; frame is padded with zero bytes up to `3d0[30:0] >> 3` bytes |
| `a0c` | total frame bytes `ctx+0x2e0 >> 3`, padding included; `a10` = the same minus the padding bytes |
| `a00` | `0xe64`: `P+0xd8 \| P+0xd4<<16` for CAVLC (counts of intra and of non-skipped inter macroblocks, from `0x38b0`), else 0 |
| buffer (`0x2628`, A only) | `d = bits - target`. I frames with overshoot bank `ctx+0x9c = d>>3`. Otherwise `level = max(level + d, 0)`, plus `ctx+0x9c` (when non-zero, and it is never cleared) on every frame while the P-frame counter `ctx+0xa0` is in `[period>>2, period>>2 + 8)` (unsigned); then, if the level is below the floor `ctx+0x98`, `ctx+0x90 += floor - level` and level = floor; otherwise, only when the level is above the ceiling `ctx+0x94` and `ctx+0x90 > 0`, the excess repays the shortfall (level -= shortfall and shortfall = 0 when the excess is at least the shortfall, else shortfall -= excess and level = ceiling); there is no ceiling clamp while the shortfall is 0; written to `0x550160` |
| thresholds (`0x26f8`) | `avg = 0x550174 / P+0x34`, floor `0x10`, cap `0x3ff` into `ctx+0x2c`, `ctx+0x48`; `ctx+0x4c = ctx+0x54 = 0x3000 / (2 * Qstep(QP))` clamped to 0..`0x1ff` (`0x19` when `avg = 0x10`); `Qstep` from the double table at `firmware 0x45d8` (0.625, 0.6875, 0.8125, 0.875, 1.0, 1.125, times 2^(QP/6)); written to `0x550168`, `0x55016c` |
| completion | `0xd10` clears `0x52005c`, waits for host `514` bit 1 to clear, writes `50c = 1`, increments `P+0xb8`, `P+0xbc` |

Division faults (library `__rt_sdiv` / `__rt_udiv`, disassembly): `0x2104` divides by host `904` and by the macroblock
count, so `904 == 0` or a zero count traps; `0x26f8` divides by `2 * (int) Qstep`, which is 0 for slice QP 0..3
unless the average statistic is at its floor `0x10`; `0x2088` with a negative remainder would index before the table
(unreachable, the slice QP is masked to 0..63). `0x2320` takes `P+0xbc` as its fourth argument and reads the engine QP
(`0x550140`) back only when it is above 0. In `0x2628` the clamp to 0 follows the N flag of the add (not a signed
compare) and the tests on the P-since-I counter are unsigned. `0x2104` with `idr_period == 0` uses divisor 9 and
numerator 6 times the I target.

### Host registers in the rate path

| Host reg | Role (firmware `P` field) |
|---|---|
| `900` | `[5:0]` start QP (`P+0x2c`, `P+0x30`, `0x550140`); bit 8 `P+0xc8`; bit 9 `P+0xc4` |
| `90c` | max `[13:8]` / min `[5:0]` QP: `ctx+0x6c/+0x70`, `0x55014c`; lower bound of the floor update |
| `904`, `908`, `910` | `0x550144/148/150`; frame-rate-like, bit-rate-like and buffer-ratio-like inputs of `0x2104` (*inferred* roles) |
| `918` | output: last QP |
| `324` | `P+0x80` slice limit; minus `0x780` (floor 0) is `P+0x7c`, byte threshold for the early-stop request |
| `328`, `344` | `P+0x84`, `P+0x88`: per-slice bit masks, force I / force refresh (`0x1550`) |
| `31c`, `320` | `P+0x74` slice mode on/off; `P+0x78` limit mode 0, 1 or 2 (`0x12a4`, `0x19d4`) |
| `34c..3c8` | 32 per-slice limits; `0x12a4` in mode 2 reads entry `slice_count` and uses it only for slice counts below `0x1f` (entry 31 is read but never used) |
| `3cc` | bit 31 enable, `[30:0]` bit limit: sets the over-limit flag `ctx+0x2c4` per slice (`0x1104`) |
| `3d0` | bit 31 enable, `[30:0]` minimum frame size in bits (padding) |
| `348` | bit 31 enable, `[30:0]` address for the per-slice statistics table |
| `c08` | bit 31 enable, `[30:0]` address for the vector rows |

## Result record (21 words at `ctx[0] + stream*0x54`)

Written by `0x28fc` after the header command and at the end of a frame, restored by `0x27d4` at the start of the next frame: it is the **persistent
rate-control state of the stream**, not a report to the host. The host reads its numbers from `a00`, `a0c`, `a10`, `918`.

| Word | Offset | Source | Quantity |
|---|---|---|---|
| 0 | `+00` | `ctx+0x20` | virtual buffer level, bits |
| 1 | `+04` | `ctx+0x90` | accumulated shortfall below the floor |
| 2 | `+08` | `ctx+0x94` | buffer ceiling (3 x P target) |
| 3 | `+0c` | `ctx+0x98` | buffer floor (P target) |
| 4 | `+10` | `ctx+0x84` | I-frame target bits |
| 5 | `+14` | `ctx+0x88` | P-frame target bits |
| 6 | `+18` | `ctx+0x7c` | I bits per macroblock |
| 7 | `+1c` | `ctx+0x80` | P bits per macroblock |
| 8 | `+20` | `ctx+0x9c` | banked I-frame overshoot / 8 |
| 9 | `+24` | `ctx+0xa0` | P frames since the last I |
| 10 | `+28` | `ctx+0x24` | copy of host `910` |
| 11 | `+2c` | `ctx+0x28` | buffer size, bits |
| 12 | `+30` | `ctx+0x34` | I weight (6) |
| 13 | `+34` | `ctx+0x38` | P weight (9) |
| 14 | `+38` | `ctx+0x4c` | Qstep-based threshold |
| 15 | `+3c` | `ctx+0x54` | same threshold, second copy |
| 16 | `+40` | `ctx+0x2c` | mean macroblock statistic |
| 17 | `+44` | `ctx+0x48` | same statistic, second copy |
| 18 | `+48` | `ctx+0x8c` | QP floor margin |
| 19 | `+4c` | `ctx+0x6c` | maximum QP |
| 20 | `+50` | `ctx+0x70` | minimum QP (current floor) |

On load (`0x27d4`) word 16 (`+0x40`) is read twice, into both `ctx+0x2c` and `ctx+0x48`; word 17 (`+0x44`) is stored but never loaded.

The record is only used when rate control is on (`P+0xc4` or `P+0xc8`) and the bypass flag `ctx+0x288` is 0.

## Firmware versions

iPod OS 1.0.1 uploads a different encoder program: `0x4624` bytes instead of
`0x4760`, with only 557 of the 1.0.2 program's 4,568 words unchanged. The
command protocol is the same (doorbell `114`, command word `c0c`, abort flag
`10c`; commands 1 header, 2 picture, 4 stop, 5 stream update). Differences seen
from the encoder side:

| | 1.0.1 program | 1.0.2 program |
|---|---|---|
| Stream indices accepted | 0..4 | 0..8 |
| Host words `c00`, `c04` | read by the firmware at frame set-up | not read by the firmware |
| Result word | writes `a04` | writes `a10` |
| `514` bit 1 | not polled | polled until clear before a frame completes |
| Rate control | integer arithmetic, table at `firmware 0x45f4`, no floating point | Qstep doubles and soft floating point |
| Context | fields from `0x274` up sit `0x1c` higher; no pre-frame backup of P | backup in slots 4..7 |

All other host registers the two programs use are the same.

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| Register offsets, command sequencing, events | original VAs, the 66-row source-access inventory | observed; finite original/clean comparisons |
| Embedded program upload | `mem:0x08120bf0`, RAM `086bf000`/`086bdbe4` | observed |
| Embedded program is ARM firmware with a command loop (commands 1 header, 2 frame, 4 stop, 5 update) | firmware image at `osos mem:0x086bf000`, vectors at offset 0, loop at `0x1f98`, wait at `0x1f08` | observed; engine register roles inferred |
| Host register file mirrored at `0x00500000` inside the encoder | firmware reads of `0x500114/0x500c0c/0x500300..` match the host writes at `0x3e400114/0x3e400c0c/0x3e400300..` | observed (same offsets), mirror inferred |
| CAVLC residual kick `+48` bit 0 is the Intra16x16 flag; intra types of I slices come from the record class field, of P slices from the type field; kick `0x80` only for I_NxN | `firmware 0x3d04`, `0x38b0` | static |
| Unexplained literals and fields | tables above | observed values, meaning unknown |
| SPS/PPS/slice-header fields and sources | `firmware 0x68c`, `0x5c0`, `0x1340`, `0x858`, `0x924`, `0x3b88` | observed (bit patterns decoded against H.264 syntax) |
| `a08`, `a0c` formation | `firmware 0xc5c..0xc74`, `0xcf0`, `0xf3c` | observed |
| `+44` is a bit counter | `&7` in `0x528`, `>>3` in `0x19d4` | inferred |
| Dispatch selects entropy coder | table `firmware 0x45c8`, `0x4084`, `0x1904..0x1928` | observed |
| `0x200000` is read-only mode/motion output | `0x3688`, `0x1104`, `0x1b5c`, `0x1d88` | inferred role, observed reads |
| Block roles `0x550000`, `0x560000` | access patterns above | inferred |
| Rate-control formulas | `0x2104`, `0x1834`, `0x2628`, `0x26f8`, `0xf3c` | observed arithmetic, inferred names |
| Result record is persistent state | `0x27d4`, `0x28fc`, `0x1834`, `0x18c4` | observed |
| Slice mode (`31c`, `320`, `328`, `344`, `34c..3c8`) | `0x12a4`, `0x1550`, `0x19d4`, `0x1d88` | inferred |
| Exception stubs jump through uninitialised RAM pointers `0x5fc4..0x5fe0` | `firmware 0x24..0xec` | observed |
| ARMv4T code, no coprocessor or ARMv5+ instructions, software floating point | whole-image disassembly | observed |
| Local RAM layout; at least 24 KiB | scatter table `0x474c`, heap `0x3528`, stacks `0x34f4`, vector literals | observed layout, inferred size |
| The local address space wraps at `0x8000` | test program read scan | device |
| Local RAM repeats up to `0x01ffff`; `0x510000..0x52ffff`, `0x550000..0x55ffff`, `0x564000..0x56ffff` read 0; table RAM is 64 KiB; every other core address up to `0xffffff` returns the instruction fetched at the load's address + 8, without a fault | address-map test (reads every 16 KiB) | device |
| The core and the host share no internal SRAM: no core address returns host SRAM words, and the core's local RAM and table RAM words do not appear in host SRAM | address-map test with self-naming SRAM words, live-SRAM comparison and a host scan of all 448 KiB | device |
| Stores at `0x6000..0x7fff` do not hold; the usable local RAM is 24 KiB (`0..0x5fff`) | store and read-back at eight addresses from `0x5f00` to `0x8000` | device |
| Core starts only after host `108=1`, `134=1` | test program boot marker | device |
| Matrix words 0..3 hold 12 bits and word 4 holds 8 | test program echo of host-written values | device |
| With `014` in the first 4 KiB: mode 5 completes, modes 0..3 and 6 time out, modes 7 (`020` core RAM) and 3 (`020` table RAM) hang the device | test program | device |
| DMA registers `000/008/00c/014/020/030` shared by host and firmware; mode 5 copies local to system memory | `osos mem:0x08136390`, `firmware 0xd60`, `0x1a7c`, `0x2018` | observed; direction semantics inferred |
| Encoder used only by camera video recording (`VideoEncodeThread`) | `osos mem:0x080bb61c`, `0x0809c478`, `0x080eb810`; constant scans of all images | observed callers, bounded negative |
| Presets 4/5/6 and their trigger files; all CAVLC Baseline 3.0 | `osos mem:0x080f4ea0`, `0x0812010c`, `0x080d7824`, `0x080d895c` | observed |
| Host issues only commands 1 and 2; streams 0 and 1 only | `osos mem:0x0813632c`, `0x08113bdc`, `0x08113d1a` | observed |
| 1.0.1 encoder program differs (`0x4624` bytes; stream indices 0..4; reads `c00/c04`; reports in `a04`) | 1.0.1 iPod OS image, program at body offset `0x6eac9c`, length word before it | observed |
| With a test program in the core no DMA form moves data between SDRAM and the core; closing the engine after timed-out inbound transfers can stop the whole device | device tests with a test program in the core | device |
| Modes 3 and 7 with a whole `014` and `020` in core RAM start without stopping the device (core-started: `030` stays 0; host-started: the core is lost) and move no data | device test (16 words, four cases) | device |
| Picture-block words `+168..+184` hold the bits listed in the register table; `+174` and the bitstream-block status words read 0 idle | device test (bit-walk of seven words, restored) | device |
| Bits a test program writes after the stream start (`008=3`, `000=1`) reach the host's ring | device test; `firmware 0x2018`, `0x25c` | device |
| Mode-5 copies work from boot on, at every point the original program could issue one; host and core keep separate DMA register copies | device tests (test program with marker copies; core and host read-back) | device |
| Host DMA into the core's RAM lands while the core is stopped and inside the `110` bracket, without a DMA event; 8 KiB in 250..500 µs; restart keeps RAM | device tests | device |
| A host DMA started after the disable lost the core only for programs whose stack lay above `0x6000`; with the program below `0x6000` the transfer lands (128/128 words) and the core answers; stop, DMA, disable, restart keeps it | device tests (held-core input; pipeline program in two layouts) | device |
| A restart while a host transfer is still arriving keeps a program that lies below `0x6000`; the words that arrived by then are in place (256 B whole at 100 µs; 2,048 B whole in 10 of 12 at 100 µs, all from 150 µs) | device test (restarts 100..2,000 µs after the start, 12 each) | device |
| A restart of a resident program answers in 1..2 µs; the first start after an upload in 45..175 µs | device test (fresh `c0c` value echoed by every restart) | device |
| Host DMA with the `110` bracket into a running core loses the core or stops the device | device tests | device |
| After a restart (`134` cleared, `130` pulse, `108` cleared, `108=1`, `134=1`) a stop request answered with `510=1` raises no idle event | device test (8 stop/restart cycles: 16 µs once, then none) | device |
| All 32 `c0c` bits written by the host reach the core | device test (every bit 8..31 alone, three mixed words) | device |
| A host write to `a00` leaves its value | device test (write of 0, read back at once) | device |
| (corrected for the mode-5 path, which reverses each word) Every host-core path (host DMA in, mode-5 copy out, `c0c`, matrix words, `a00..a10`) keeps 32-bit word values; a byte stream the core builds with stores at `a ^ 3` reaches the host in byte order only when the core byte-swaps each word before the copy | device tests (word patterns each way; record bytes from byte stores, 32..1,600 bytes, with and without the swap) | device |
| (corrected: the pattern test compared through a path that reverses; see the path test) Mode-5 copies of words the core stored into the table-RAM window (`0x600000`) arrive in the host's order without a byte swap (1, 6 and 256 KiB to 32-aligned SDRAM addresses); with the core's byte swap every word arrives swapped | device test (pattern through the window, 32-word transfers, 17 MB/s) | device |
| A mode-5 copy to an SDRAM address 4 bytes off an 8-byte boundary does not land in order | device test (1 KiB at +4, with and without the swap) | device |
| A host transfer into the core reads its source from the address with bits 2:0 cleared (sources at +4, +12, +20, +28 delivered the words from +0, +8, +16, +24) and writes one word more than asked, at the local address asked for | device test (5 transfers, 1..1016 words) | device |
| Stores by the core hold at `0x5f00` and `0x5ffc`; at `0x6000`, `0x6400`, `0x7000`, `0x7c00`, `0x7ffc` a stored word reads back as another value (and changes again on the next read); `0x8000` reads and writes the word at `0` | device test (store, read back, restore) | device |
| 1,000 cycles of stop, 256-byte host transfer (282 µs wait), restart, check: two cycles found other words, one lost the core | device test | device |
| A restart after a stop with a 256-byte host transfer (waited for in full) now and then never boots (the core copies no nonce and writes no boot word; a second restart does not boot either) until the program is uploaded again: 1 of 60, 1 of 500 and 5 of 216 such cycles in three tests; 0 of 500 restarts without a transfer; no word arrived wrong | device tests (stop, transfer, restart; checked by the core) | device |
| (corrected: read through the reversing mode-5 path; the loads are little-endian) The core's byte and halfword loads read the big-endian lane of their word (BE-32), while words keep their value between host and core: a program built little-endian that loads a byte from a word holding 1 reads 0, reads a header's 16-bit field 20 as 264; a four-instruction Thumb routine computing 3x + 1 returned x + 5 (its halfword pairs fetched swapped) | device tests (control-block tag and header read by byte loads; a word read by bytes and halfwords; `ldrb`/`ldrsb`/`ldrh`/`ldrsh`/`swpb` in every lane) | device |
| The core's byte and halfword stores write the little-endian lane of their word: bytes `11 22 33 44` stored at ascending addresses read back as the word `0x44332211`; a byte store to lane 0 of `0x13121110` gives `0x131211ee` | device tests (`strb` in 12 addressing forms and 4 lanes, `strh` in 2 lanes) | device |
| Table-RAM byte and halfword stores reach every lane: bytes 1..128 stored with `strb` (three variants) read back as words of four equal bytes, `strh` pairs as words of two equal halfwords | device test (128 bytes, four variants, mode-5 copy out) | device |
| Path test: `K = 0x11223344` produced eight ways by the core (literal, `mov`/`orr`, one and two local round trips, `strb` assembly, table-RAM round trip) reaches SDRAM as `0x44332211` every time; `ldrb`/`ldrh` of `K` at local `+0` arrive as `0x44000000`/`0x44330000`; the pattern `0xc0de0001 + i` lands in place, byte-swapped | device test (8 words; one 32-word mode-5 pattern) | device; reversal at the table-RAM store or in the copy not separable |
| A lane test with a calibration word (word, byte and halfword accesses in four local-RAM copies and table RAM, results copied out with mode 5): the calibration word `0xa3a2a1a0` arrived as `0xa0a1a2a3` in all five regions; with every result word reversed back all sub-word accesses in local RAM are plain little-endian and a stored byte loads back from its own address, in table RAM stores replicate across the word | device test (95 result words) | device; with the path test below it shows the byte reversal of the mode-5 path and corrects the BE-32 rows |
| A copy-rate run of mode-5 copies from table RAM in chunks of 1..512 words stopped the unit: the host's USB read timed out 1.03 s after the start, in two runs; a copy ladder then showed 32-, 2- and 1-word copies completing and the 64-word copy stopping the unit | device tests | device (hang; completes up to 63 words, stops at 64 and 65; larger sizes not tested) |
| A word load 1..3 bytes past a word boundary returns the aligned word rotated right by 8, 16, 24 bits; `swp` and `swpb` leave memory unchanged; `muls`/`mlas` clear C | device tests | device |
| Thumb code runs on the core (a Thumb routine built in the core's byte order returned 3x + 1) | device test | device |
| A host transfer writes on to the next 32-byte boundary of its local destination (the words after an odd-ended transfer change) | device test (transfers of 3, 37, 504 words from 8-aligned sources) | device |
| Into a halted, enabled core a transfer starting at the 4 KiB-aligned local address `0x5000` lands one word late on most tries (78 of about 125); 4 of 1,000 restarts after such transfers lose the core | device test (1,000 cycles of stop, 256-byte transfer, restart) | device |
| With the disable between the stop answer and the transfer no transfer lands wrong (0 of 1,000, 0 of 125 at `0x5000`) and no restart loses the core (0 of 1,000; 0 of 552 while decoding); `a00` and `a04` read 0 after the disable | device tests (same cycles; two-clip decode) | device |
| A mode-5 copy of an odd number of words writes one word more | device test (1, 3, 33 words) | device |
| A mode-5 copy to an address 8 bytes off a 32-byte boundary lands in order; 4 bytes off it lands one word early | device test (fill at +4, +8, +16) | device |
| After a writer flush, raw bits written next come out one bit late (a leading 1 bit) | device test | device |
| The core is an ARM7TDMI-class CPU without CP15 (MRC p15 returns the prefetched instruction word); CP14 debug comms present (`0x70000000`) | device test | device |
| Writer ports: raw bits wait `+34 != 0`, Golomb waits `+34 == 1`; raw-bit order `+40`, `+3c`, `+38`; kick polls `+50`/`+20` never cleared by the program; `+00` sequence at header, frame and slice set-up | `firmware 0x4374`, `0x3874`, `0x3894`, `0x3d04`, `0x38b0`, `0x4084`, `0x352c` | observed |
| Flush order, `038` second read only if the first is not `0x80`, `+dc` skipped when the second argument is 1 | `firmware 0x25c`, `0xcfc`, `0x1078` | observed |
| Header flush skips the `5200dc` wait (argument 1); end of frame waits | `firmware 0xcfc`, `0x1078`, `0x25c` | observed; device |
| Mode-5 copies of the program all run inside the `52005c` busy window (`2`, `1` ... `0`, `520060` acknowledge) | `firmware 0x1834`, `0xd10`, `0xd60`, `0x1a7c` | observed |
| Host gates clock `0x42` off between jobs, unmasks the IRQ before the IRQ reset, issues command 1 in the first job after `90c/900`, never writes `c08` | `osos mem:0x08113fa8`, `0x0812d21c`, `0x081d0644..0x081d066c`, `0x08120b9c` | observed |
| Answering `10c` with `510=1` and no further bus access, and the host waiting for `514` bit 5 before gating clocks, closes the engine without stopping the device | device test, 22 closes | device |
| Core accesses below `0x100`: writes `000/008/00c/010/014/020`, reads `030/038/03c`, nothing else; no reads of `008/00c/014/020`, no `030` read before a start; write order `020, 014, 00c, 008, 000`; loop `030 != 1` | register-tracking scan and reading of the whole image; `firmware 0xd84..0xda8`, `0xdf4..0xe5c`, `0x1a7c`, `0x2018` | observed |
| Statistics copy: 40 two-word warm-up copies, 4 chunks of `0x20` words, 1 word; table padded from the slice count with five words per index; vector rows `c08[30:0] + row*0x280`, chunks of `0x20` words plus a tail | `firmware 0xd60..0xe5c`, `0x1a7c` | observed |
| Mode-3 start is outstanding for every mode-5 copy | `firmware 0x2018`; device rows above | observed; completion behaviour device |
| Host registers read per header and frame command | `firmware 0x924`, `0x3b88`, `0x4084`, `0x2104`, `0x2580`, `0x2320` | observed |
| Quirks: stream index beyond 3 overruns the slot array, 8 the record array; alpha/beta repacked to 4 bits; `P+0xb0` covers the whole macroblock header; load of record word 16 reads it twice; division faults | `firmware 0x16c`, `0x18e4`, `0x352c`, `0x3d04`, `0x27d4`, `0x2104`, `0x26f8` | observed (disassembly over decompiler) |
| Clock gate `0x42` entry, two read-modify-writes under IRQ/FIQ mask, only 3 callers, off after `108/134` and between jobs | `osos mem:0x220002f4`, `0x08551db0`, `0x08113fac`, `0x081d05ae`, `0x081d0abe` | observed |
| Core state while gated | not tested | open |
| IRQ line unmasked in the constructor before the IRQ reset; dispatcher reads and acknowledge writes | `osos mem:0x0812d21c`, `0x0818e6ca`, `0x22006638` | observed |
| Events are counting semaphores, never cleared, waits without timeout, no polling loops in the driver | `osos mem:0x082187e4`, `0x0820f974`, `0x220030d8`, `0x220030f0` | observed |
| Upload, configuration and restore order; close order without `048`/`600`/`514` | `osos mem:0x08120bf0`, `0x081207e8`, `0x0812d100`, `0x08113d1a`, `0x0812d1d4` | observed |
| Job order, conditional reads of `918`, `a00`, `a04`; output cursor read order `018, 01c, 034, 024`; wrap copy with overshoot limit `0x38400` | `osos mem:0x081d0588`, `0x0812d0b0`, `0x081916cc` | observed |
| Slack after `01c` exists because the engine can write past it | wrap copy limit | inferred |
| Arena `0x2f8000`, seven blocks, 1 KiB alignment, uncached alias with bit 31, masked addresses, `348` bit 31 enable | `osos mem:0x08135df8`, `0x0827ee88`, `0x08552610`, `0x0823ec30`, `0x08120b94` | observed |
| Coherence rests on the uncached alias | no cache maintenance in the open, job or close paths | inferred |
| Host never writes `008`, `c08`, `010`, `03c`, `030`, `50c`, `510`, `504`; never sends commands 4 or 5 | 55 literal-pool loads and 3 base constructions over four address ranges | observed (bounded negative) |
