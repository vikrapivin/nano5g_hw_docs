# VGP Lite: machine model and instruction set

The VGP Lite is the vertex processor in front of the MBX Lite tile accelerator
on the nano 5G (S5L8730). Every vertex the CPU writes into FIFO window A
(`0x3b800000`) is run through the loaded vertex program; its outputs (clip-space
position, colours, texture coordinates, fog, clip distances) go to the tile
accelerator. This page is the reference for the machine model, the instruction
encoding and every opcode value 0x00 to 0x1f, as recovered from the iPod OS and
measured on one unit, and describes how the OS builds its fixed-function
OpenGL ES 1.1 pipeline from built-in program pieces.

The instruction set is Imagination Technologies' and is not published. The
description rests on the 468 built-in instructions in the image, the code that
selects and uploads them, the constant layout the OS writes, and short vertex
programs executed on one unit. Each statement carries one of these evidence
classes:

- **observed**: read directly from code or data (in the opcode entries: "observed
  in the iPod OS built-ins");
- **consistent**: one interpretation fits every one of the 468 instructions and
  the GL semantics of the piece that contains it;
- **inferred**: fits the cases that exist but is not forced by them;
- **device test**: the result of a program run on the unit.

Statements that are not established are marked **Unknown** (nothing is known) or
**Unclear** (a partial reading exists) in the section where they arise. Each has
an identifier GPU-Qnn; section 9 lists them and points back to the sections.
The same identifiers are used in the other GPU pages.

## Contents

1. [Image and addresses](#1-image-and-addresses)
2. [Machine model](#2-machine-model)
3. [Instruction encoding](#3-instruction-encoding)
4. [Opcode reference](#4-opcode-reference)
5. [How programs reach the hardware](#5-how-programs-reach-the-hardware)
6. [The fixed-function pipeline](#6-the-fixed-function-pipeline)
7. [Constant memory map](#7-constant-memory-map)
8. [Worked examples](#8-worked-examples)
9. [Open questions](#9-open-questions)
10. [Finding ledger](#10-finding-ledger)


## 1. Image and addresses

All addresses are from iPod OS 1.0.2, build 34A20020, called OSOS on this page.
`mem:` addresses are run-time addresses; file offsets are offsets in the
decrypted OSOS image: `file = mem − 0x08000000 + 0x2e87c` for `mem 0x08xxxxxx`.

| Item | mem | file |
|---|---|---|
| Built-in piece table: 75 × {pointer, first slot, instruction count} | `0x0843ec94` | `0x46d510` |
| Piece range words: 75 × one word (section 5) | `0x0843eb54` | `0x46d3d0` |
| Built-in instruction data, 54 pieces, 468 instructions | `0x0843f068`–`0x0843ffdf` | `0x46d8e4`–`0x46e85b` |
| `VGP_UploadProgram` | `0x081eab44` | `0x2193c0` |
| `VGP_UploadBuiltin` | `0x082d5fe4` | `0x304860` |
| `VGP_UploadConstants` | `0x081f744c` | `0x225cc8` |
| `VGP_SelectBuiltinStages` (GL state → piece per stage) | `0x082c11c4` | `0x2efa40` |
| `VGP_UploadFixedConstants` (dirty constants → upload) | `0x082c27dc` | `0x2f1058` |
| `VGP_AttributeLayout` | `0x081ffa68` | `0x22e2e4` |
| `VGP_OutputSelection` | `0x08209f38` | `0x2387b4` |
| `VGP_StreamWords` (FIFO A copy) | `0x08228222` | `0x256a9e` |

21 of the 75 table entries are empty (pointer 0). Each non-empty piece ends with
one zero word after its last instruction.


## 2. Machine model

The vertex processor runs one program per vertex. A program is a list of
two-word instructions (section 3) held in instruction slots, grouped into
stages (section 3.3). All data are 4-lane vectors (x, y, z, w) in IEEE single-precision
format (24-bit significand, exponent range of a single; section 2.6).

### 2.1 Register files

| File | Names | Count | Access | Reset / initial value | Notes |
|---|---|---:|---|---|---|
| Inputs | `v0`..`v7` | 8 | read | the vertex words the CPU sent | `v0` position, `v2` packed colour and `v3` texture coordinates verified by the stage-11 pass-through (device test); `v1`, `v4`..`v7` observed in the built-ins. An input the layout word does not name reads (0, 0, 0, 0) in all four lanes (`v1`, `v3`..`v7` tested, device test). An input sent as three values arrives as (a, b, c, 1): w reads 1 (`v1`, `v3`..`v7` tested with a three-word attribute, each in its own nibble of the layout word, device test; this includes `v6`, which no built-in uses). |
| Constants | `c0`..`c127` | 128 vec4 | read-only to the program, written by the CPU through packets | a constant that was never written reads (0, 0, 0, 0) (`c60`, `c90`; device test); a written constant keeps its value in later frames until it is written again (device test) | the index wraps at 128 (2.4); the built-ins use `c0`..`c102` |
| Temporaries | `r0`..`r13` | 14 | read/write | not initialised; the content before the first write is **Unknown** | `r13` holds a value (device test). A temporary is not clamped: values above 1 and below 0 are kept (device test). |
| Temporaries | `r14` | 1 | write ignored, reads 0 | 0 | The primitive was drawn: `mov r14, c0`; `mov r4, r14`; `mov o1` through `0.5 x + 0.25` gave 0.251 in every lane, the biased zero (a lost primitive would give 0). The same for `r15`. The earlier all-zero frame of `mov o1, r14` was a drawn zero colour (device test). |
| Temporaries | `r15` | 1 | write ignored, reads 0 | 0 | The primitive was drawn: writing only lanes x and y of `r15` and copying them to a preset output left the other lanes at the preset and set the copied lanes to 0 (device test). |
| Outputs | `o0`..`o5` | 6 | write-only | | `o0` position and `o1` colour used by the tests; `o2`..`o5` used by the built-ins. A write to `o6` is ignored (device test). A program that wrote `o1 = c0` and one of `o2`..`o5` = `c1` (0.5, 0.25, 0.75, 1) drew the colour of `c0` unchanged, with the fog bits of state word 0 (bits 23 and 24) clear or set (device test). With a 32-bit texture bound to unit 0 and the texture coordinate `v3` = (0.5, 0.5) written to one of them, only `o3` changed the sampled texel (bytes (0, 57, 85, 203) against (0, 6, 9, 203) with no coordinate written; `o2`, `o4` and `o5` gave the latter): `o3` carries the coordinate of texture unit 0 (device test). **Unclear** (GPU-Q09): fog (the one factor tried, `o2.w` = 1, would be the no-fog value), `o4` for unit 1 and `o5` for clip distances were not exercised with other values. |
| Address register | `a0` | 1 integer | written by `arl` only | 0 assumed; not measured | 2.3 |
| Bank 3 | any index | | read-only fixed vector | | 2.5 |

### 2.2 Roles in the fixed-function pipeline

Observed from use; the meaning is inferred from the GL semantics of each piece.

| Register | Role |
|---|---|
| `v0` | position |
| `v1` | normal (decoded with scale/bias constant `c92`) |
| `v2` | colour array (packed bytes; read as `.zyxw`, red and blue swapped) |
| `v3`, `v4` | texture coordinates, units 0 and 1 |
| `v5` | point size array |
| `v7` | point-sprite corner / generated texture coordinate |
| `o0` | clip-space position |
| `o1` | colour |
| `o2.w` | fog factor |
| `o3`, `o4` | texture coordinates, units 0 and 1 |
| `o5` | clip distances: `x` near plane, `y` far plane, `z` user clip plane |
| `r0` | eye-space position |
| `r1` | eye-space normal |
| `r2` | accumulated lit colour |
| `r3` | clip-space position |
| `r9` | fog distance, \|eye z\| |
| `r12` | running light-record address (loaded into `a0`) |

The input layout word built by `VGP_AttributeLayout` gives the format of the
attributes the CPU sends: one nibble per input register, `3` = position (3
values), `5` = packed 4-byte colour, `2` = 2-value texture coordinate; in the
fixed-function path position is register 0, colour 2 and texture coordinate 3.

### 2.3 The address register `a0`

| Rule | Evidence |
|---|---|
| `arl a0, s` sets `a0 = floor(lane)` of one source lane. The identity swizzle selects lane x; a swizzle that repeats one lane (`.y`) selects that lane. 2.7 gives 2, -0.6 gives -1, (1, 5, 2, 3) gives 1, `.y` of it gives 5. | device test |
| Truncation and rounding are excluded: -0.6 read the constant one below the truncated one, 2.7 read the constant one below the rounded one. | device test |
| `a0` is added to the constant index of a source that has word 1 bit 15 set, after the constant base. The sum wraps at 128. | consistent; device test (wrap) |
| A read of `a0` three or more instructions after the `arl` returns the new value (3, 4 and 5 instructions tested, temporary and constant source, in stage 2 and in stage 9; unrelated instructions between the two, including writes to the `arl` source register and to `o1`, change nothing). | device test |
| A read by the next instruction, or by the instruction after it, stops the vertex processor: the geometry-done event never appeared in 200 ms. Both the form `arl a0, r12` (temporary source, the OS form) and `arl a0, c7` (constant source) stalled at distance 1 and at distance 2, in stage 2 and in stage 9 (the stage-9 programs `arl a0, r12` then `mov r2, c0`, `mov o1, c[a0+20]` and the same with the constant source, each at distance 2, and distance 1 with both sources, all four stalled). Each stalled frame ended only by the 200 ms limit with the new-context bit seen and the geometry-done bit never set. | device test |
| `arl` with no later read of `a0` completes. | device test |
| With two `arl` in a row, the second wins. | device test |
| The light loops of the built-ins place the first relative read exactly 3 instructions after the `arl` (counting the wrap to the first instruction of the stage) in seven pieces and 4 after in one. | observed |
| `a0` keeps its value across stages: the normal-transform pieces 40 and 41 contain an `arl` and no relative read, and the first pass of the light stage reads `a0` before any `arl` of its own. | observed; the carry-over is inferred |
| `a0` = 100, 127 and 128 with `c[a0+0]` read `c100`, `c127` and `c0` (128 wraps to 0); `a0` = 129, 140, 160 and 180 read `c1`, `c12`, `c32` and `c52`, so the sum wraps modulo 128 up to at least 180; `a0` = 185 and 190 read `c57` and `c62`. `a0` = 195, 199, 200, 255, 256, -100 and -129 gave an all-zero frame although the constants at the wrapped indices (`c71`, `c72`, `c127`, `c0`, `c28`, `c127`) held a distinct colour: a constant index sum of 195 or more, or below 0, does not wrap to the constant the 7-bit index would name; the limit lies between 191 and 195 (191 to 194 not run). A frame with nothing drawn and a frame drawn with a zero colour look the same for these programs, so the read returning zero and the vertex being lost are not separated, except for -1 (next row). | device test |
| `a0` = -1 with `c[a0+0]` read through `0.5 x + 0.25` gave 0.251 in every lane: the read returned zero and the vertex was drawn (not a wrap to `c127`, which held a distinct colour, and not a lost vertex). | device test |
| **Unknown** (GPU-Q03): why distance 1 and 2 stop the processor (it does so in stage 2 and stage 9, for a temporary and for a constant source, with or without unrelated instructions around), the upper limit of the index sum between 191 and 194, and what the stalled processor leaves in its registers. Recovery after a stall is separate (GPU-Q33). | |

### 2.4 Constant file

128 vectors. Constants are written with `0xa0000000`-class packets (section 5);
a packet whose first index is above 127 wraps modulo 128 (an upload to index
130 overwrote `c2`, device test). A read adds the piece's constant base and,
for relative sources, `a0`; the sum wraps at 128 (`a0` = 3 with field 127 read
`c2`; sums from 0 to 190 were read, 2.3 gives the larger ones). A constant that was never written reads (0, 0, 0, 0): `c60` and `c90`, read through `0.5 x + 0.25`, gave 0.25 in every lane, a colour that separates a read of zero from a lost primitive. A constant written in one frame was read again in the next frame without a new upload (`c60` = (0.8, 0.6, 0.4, 0.2) gave (0.65, 0.55, 0.45, 0.35) through the same bias). The constant base is added to every constant source, including those that hold scale constants: a program with base 0x10 that read `c44`, `c6` and `c11` read the constants 60, 22 and 27, which were never written, and drew all zero (device test).

### 2.5 Bank 3

A source with bank 3 returned the same vector for index 0, 1, 2 and 15:
(0.749, 0.000, 0.502, 1.000) as an 8-bit colour, which is (191, 0, 128, 255)
over 255. The source swizzle applies (`.wzyx` returned (1.000, 0.502, 0.000, 0.749)).
Bank 3 never occurs in the built-ins. The vector does not change with the
constant base (0x10 with `c16` written), with a new value in `c0` (0.9 in all
lanes) or with the stage that runs the instruction (stage 2 and stage 9): it is
a fixed value (device test). The negate bit applies: bank 3 index 0 negated and
passed through `0.5 x + 0.25` gave (0, 0.624, 0, 0). From the two results the
vector is (0.75, -0.75, 0.5, w) with w at least 1: the y lane read 0 in the plain
read because a negative colour is clamped, and it gives +0.75 when negated
(0.75 x 0.5 + 0.25 = 0.625); x and z negated land at or below 0, and a w of 1 or more
negated lands below 0. The exact w above 1 and the y lane's low digits are not
separated (the 8-bit steps are 1/255). Index 0 was used for the new tests; indices
1, 2 and 15 gave the plain vector in the earlier tests.

### 2.6 Number format and precision

Registers hold IEEE single-precision values (device test, section 4.4 gives the programs):

| Property | Result |
|---|---|
| Significand | 24 bits. `(1 + 2^-k) - 1` times `2^k` returned 1 for k = 8..23 in the adder, and `(2^k + 1) - 2^k` returned 1 for k = 20..23 and 0 for k = 24..31. (A constant `1 + 2^-24` cannot be uploaded; the k = 24..27 rows of the first test read 0 because the upload already rounds.) |
| `mad` | Not fused. `(1 + e)(1 - e) - 1` with `e` = 2^-13..2^-23 read 0: the product was rounded to a single before the add. The rounding of the product is to nearest, not truncation: the exact product `1 - e^2` lies between 2^-26 and 2^-46 below 1, which nearest rounds to 1 and truncation would turn into `1 - 2^-24`. With `e` = 2^-24 the constant `1 + e` rounds to 1 during the upload and the result is `1 - 2^-24`, as a rounded constant predicts. |
| Add rounding | To nearest, ties to even. `(1 + m 2^-23) + e` minus 1, times 2^23, with m = (1, 2, 1, 1) and e = (2^-24, 2^-24, 0.75 x 2^-23, 2^-25) gave (2, 2, 2, 1) in the four lanes: a tie goes to the even significand (m = 1 up, m = 2 stays), three quarters of a step rounds up, a quarter rounds down. Truncation, round half up and a wider internal sum each give a different pattern (device test). |
| Overflow | `2^100 x 2^100` and `2^70 x 2^70` (2^140) gave infinity (colour 255 through log2 / 512 + 0.5); `ex2(128)` and larger, `exp(130)` and `1e30 x 1e30` also overflow. `ex2(127)` is exact (2^127), so the largest exponent is 127. |
| Underflow and denormals | `2^-100 x 2^-100` gave 0 (log2 of the result read -infinity). `ex2(-126)` is exact (2^-126, the smallest normal); `ex2(-127)`, `ex2(-150)` and `ex2(-200)` read as 0 in a following `lg2`. A denormal result is flushed to zero: `1.1754944e-38 + (-1e-38)` (a normal plus a denormal operand, exact sum 1.75e-39) read as 0 in a following `lg2`; the denormal operand was not read as 0 there (if it had been, the sum would have been the normal 1.1754944e-38, which `lg2` returns as -126). `lg2` of a denormal constant (1e-40, 1e-39, 5e-39) returned the value of `lg2(0)` (-infinity, stored 0), while 1.5e-38 gave log2 = -125.5 as expected: `lg2` reads a denormal operand as zero. Adding two denormals, adding a denormal to 0 and `frc` of a denormal all read 0 in a following `lg2`, which `lg2`'s own input rule explains; a denormal operand of the other opcodes was not separated. Two further programs read 0 in a following `lg2` in all four lanes where operands used as themselves give a `lg2` of about -33 to -126: a denormal constant (1e-40 to 1.1e-38) times 2^100 (the exact products are normal) and two denormal operands (6e-39 to 1.1754942e-38) added (the exact sums are normal). A denormal operand is therefore not used as itself in every pairing; whether a denormal constant, a denormal temporary or any denormal operand gives the 0 was not separated (**Unclear**, GPU-Q11) (device test). |
| Zero | `-0` is kept as a value (it selects `-inf` in `rcp`, and sorts below `+0` in comparisons). `0 x inf` and `inf - inf` give a value whose colour is 255 (nan or infinity; not zero). Compared with `+inf` and `-inf`, `0 x inf` and `inf x 0` read as a positive nan and `-0 x inf` and `0 x -inf` as a value at or below `-inf` (a negative nan or `-inf`, not separated): a zero times an infinity is a nan, signed by the product of the operand signs (device test, inferred); `inf - inf` was not compared. |
| Comparisons | `slt`, `sge`, `min` and `max` order values as sign-magnitude numbers: `-0 < +0`, a nan (positive, 0x7fc00000) is greater than `+inf`, and a negative nan (0xffc00000) is smaller than `-inf`. `min(nan, 1)` = 1, `max(nan, 1)` = nan, `1 < nan` is 1, `nan < 1` is 0, `inf >= inf` is 1. A nan is told apart from an infinity of the same sign: `1e30 < inf` and `1e30 < nan` are 1 while `1e30 < -inf` and `1e30 < -nan` are 0; `inf < nan` is 1, `nan < inf` is 0, `nan < nan` is 0 and `-nan < nan` is 1. It is not the case that every comparison with a nan is false (device test). Whether `0 x inf` or `inf - inf` produce a nan or an infinity was not tested with a comparison (both store as 255). |
| Colour output | The colour output `o1` is clamped to [0, 1] and stored in 8 bits by `v = floor(256 c)` (0 to 256), byte = `v` for `v` up to 128 and `v - 1` above. 512 test values (`k/255` and `(k + 0.5)/255` for k = 0..255) matched: code 128 covers (127.5 .. 129.5)/255, every other code one count; 0.5 stores as 128, 0.6 as 152, 0.8 as 203, 0.25 as 64 and 1.0 as 255. A nan colour stores as 255 (as +infinity does); `-inf` and negative values store as 0. |
| Accuracy of the transcendental functions | Better than 4e-6 relative at the points tried (about 18 bits, section 4.5); `ex2` and `exp` were exact at the integer arguments tried (-126, -50, 50, 88, 127) and `lg2` at the powers of two tried (0.5, 2^-126, 2^-50, 2^50, 2^88, 2^127). |

### 2.7 Hazards and timing

| Case | Result | Evidence |
|---|---|---|
| A temporary written by one instruction and read by the next (for example `mul r1, ...` then `dp3 o1, r1, ...`; `rcp r1` then `mov o1, r1`) | the new value is read | device test; observed in every built-in dot-product chain |
| Two instructions writing disjoint lanes of one register (`dp4 r3.x` .. `r3.w`) | both lanes stored | observed; device test (masks) |
| `a0` read within 2 instructions of the `arl` | stops the vertex processor in stage 2 and in stage 9, for a temporary and a constant source | 2.3 |
| Geometry-done wait of a one-quad frame with a short stage-2 program | 0 or 1 us (1 us poll granularity) in 352 of 354 frames; two frames waited 38 us and 115 us; a program in stage 9 waited 118 to 121 us in all 5 frames (`arl` with a read three or five instructions later, bank-3 read) | device test |
| 102 further frames of one stage-2 program (a no-result opcode) | the wait never exceeded 1 us: no 3.25 ms wait occurred | device test |
| A frame of 2, 3, 4, 6, 8, 12 or 24 quads (one state packet before the first primitive, then one primitive per quad, all with the same corner positions, with a one-word marker after each and 1 after the last) with a program of 8 adds, and of 24 quads with programs of 8 to 250 instructions | none completed: the new-context bit was seen and the geometry-done bit never appeared in 200 ms; the one-quad frame of the same 8-add program completed. The quad count, not the program length, decides here. Frames of two different overlapping quads (drawn with a colour pass-through program) completed, so the cause is not the count alone (**Unclear**, GPU-Q13) | device test |
| Time per instruction (one quad, 64 frames per length) | geometry-done wait of dependent `add r4, r4, c` chains: 1 add 0 to 1 us (mean 0.8); 125 adds 13 to 14 us in 59 of 64 frames (mean of those 13.3); 250 adds 27 to 29 us in 54 of 64 frames (mean 27.7); a straight line through the three means gives 0.108 us (about 108 ns) per instruction. The draw-complete wait after geometry done was 17 to 18 us at every length. 4 of 64 frames at 125 adds and 9 of 64 at 250 adds waited 41 to 130 us and 42 to 460 us (one frame in 7 to 16, none of the 64 one-add frames), a tail like the 38 us and 115 us waits of the first row | device test |
| The colour of a long chain | 125 adds of 0.004 and 250 adds of 0.002 into `r4`, then `mov o1, r4`, gave 255 in every lane in all 128 frames; their exact sum is 0.5 (colour 128) and the 1-add and 8-add chains gave exactly 128. Chains of 16, 32, 63, 64, 100 and 125 adds of 0.002 into an `r4` that no instruction had written, then `o1 = r4 x scale + 0.125` (scale 0.25 and 1.0, one quad), gave an excess over the bias of 2.94 to 3.17 times the exact chain at every length and both scales: a constant factor of about 3, absent at 1 and 8 adds (which clamps the 0.5 sums to 255). It is not a chain-length limit; a 115-instruction user program drew correctly in a driving program. The cause of the factor is **Unclear** (GPU-Q13): temporaries that keep the previous vertex's value (a case that writes `r4` first or reads a vertex index would show it; it must also explain the 1 times at 1 and 8 adds), or a longer stage body that runs three times (the time per executed instruction would then be a third of the 0.108 us above) | device test |
| Instruction latency, issue rate, dual issue, cost of a scalar operation or of a stage with a loop | **Unknown** (GPU-Q13); only the chain above was timed | device test |


## 3. Instruction encoding

An instruction is two little-endian 32-bit words, `w0` then `w1`.

### 3.1 Word 0

| Bits | Field | Evidence |
|---|---|---|
| 4:0 | opcode (section 4) | consistent |
| 5 | negate source 0 | consistent |
| 6 | negate source 1 | consistent |
| 7 | negate source 2 | device test (clear in all 468 built-in instructions; no effect on a one-source `mov`) |
| 15:8 | source 0 swizzle | consistent |
| 23:16 | source 1 swizzle | consistent |
| 31:24 | source 2 swizzle | consistent |

A swizzle byte holds four 2-bit lane selectors, x first in the low bits:
`0xe4` = `.xyzw` (identity), `0x00` = `.xxxx`, `0x55` = `.yyyy`, `0xaa` = `.zzzz`,
`0xff` = `.wwww`, `0xc6` = `.zyxw`, `0xe1` = `.yxzw`. Swizzle bytes of sources an
opcode does not use are `0xe4` in all built-ins. The negation applies after the swizzle.

### 3.2 Word 1

| Bits | Field | Evidence |
|---|---|---|
| 3:0 | source 0 index (low 4 bits when the bank is constant) | consistent |
| 7:4 | source 1 index | consistent |
| 11:8 | source 2 index | consistent |
| 14:12 | bits 6:4 of the constant index; bit 13 (index bit 5, value 32) is clear in all built-in instructions | consistent; device test: `mov r4, c0` with bit 13 set and `c32` = (0.7, 0.7, 0.7, 1) uploaded gave 0.596 0.596 0.596 0.749 through `0.5 x + 0.25`, the value of `c32` (`c0` would give 0.35 in the first three lanes): bit 13 is bit 5 of the constant index |
| 15 | constant index is relative to `a0` | consistent |
| 17:16 | source 0 bank | consistent |
| 19:18 | source 1 bank | consistent |
| 21:20 | source 2 bank | consistent |
| 25:22 | write mask: bit 22 = x, 23 = y, 24 = z, 25 = w | observed |
| 29:26 | destination index | consistent |
| 30 | destination bank: 0 = output `o`, 1 = temporary `r` | consistent |
| 31 | ignored | device test (`mov o1, c0` with it set left the colour unchanged; clear in all built-ins) |

Source banks: `0` = input `v`, `1` = constant `c`, `2` = temporary `r`, `3` =
fixed vector (section 2.5; never in the built-ins). A destination index above 5
in the output bank is ignored (`o6`), and 14 and 15 in the temporary bank do not
store (section 2.1).

Constants are addressed by a 7-bit index: the 4-bit source index plus bits
14:12 as bits 6:4. The two sets of bits are shared: they extend whichever
source reads bank 1.

**One constant per instruction.** Bits 14:12 and 15 are shared: they are never
set in an instruction without a constant source, and no instruction reads two
different constants (the two instructions with two constant operands read the
same one, possibly with different swizzles; a program that read one constant
twice with two swizzles ran correctly on the device). The 7-bit constant index
is relative to the piece's constant base (3.3); with bit 15 set the address
register is added as well. The sum wraps at 128 (device test): with `a0` = 3 and
the field 127, a relative read returned `c2`. With these rules every constant
address in the 54 pieces lands on the register the OS uploads for that purpose
(section 7).

Write mask and swizzle are confirmed by the position transform, whose four `dp4`
instructions write x, y, z and w in turn with the four matrix rows.

### 3.3 Program slots, range word and constant base

Instruction memory is addressed by an 8-bit slot number. The built-ins occupy
slots 0 to 118; programs of one instruction (two slots) placed at slot 0, 100, 200, 253, 254 and 255 all ran and drew the colour of `c0` (device test), and so did a program whose range word has first slot 255 and last slot 256 (the 8-bit last field overflows into bit 16; the colour was unchanged). All 256 slots are usable; the compiled-program loader accepts up to 256 instructions. **Unknown** (GPU-Q13): the most instructions one stage can hold (programs of 127 and 252 instructions ran and took time in proportion to their length, but their colour was not the expected one, 2.7).

Each stage is described by one range word, sent in a packet with first word
`0x80000000 | 1 << stage`:

| Bits | Field | Evidence |
|---|---|---|
| 7:0 | first instruction slot | observed (matches the piece table for all 54 pieces) |
| 15:8 | last instruction slot | observed |
| 19:16 | loop field: zero in the table, filled at upload for the light loops with the repeat count minus 1 | observed (`VGP_UploadBuiltin`). Device test: with the field set to N the stage body runs N + 1 times with the temporaries kept: `add r4, r4, c` (c = 0.1) then `mov o1, r4` gave 0.098 (field 0), 0.2 (field 1) and 0.4 (field 3). Whether `a0` is kept between the passes and the largest working value were not run |
| 23:20 | constant base / 16 | consistent (device test: base 0x10 made `c0` read `c16`) |
| 31:24 | not read by any CPU code; values `0x00`, `0x01`, `0x05`, `0x06` fit floor((M + 3) / 16) with M the highest constant the piece reads (53 of 54 pieces; the exception, piece 24, is never selected) | inferred. Device test: no effect found. A program `mov o1, c0` gave the colour of `c0` with the field set to `0x00`, `0x01`, `0x03`, `0x05`, `0x06`, `0x10`, `0x80` and `0xff`; programs that read `c53` or `c100` read them with the field `0x00`, `0x03` and `0x06`, so the field does not bound the constants a stage may read. Its function (a prefetch or size hint that a straight program does not show) is **Unknown** (GPU-Q08) |

An empty stage uses range word `0xffffff00`. The count field is 4 bits and is
not masked by the upload code, so a count above 16 would run into the
constant-base field (not tested).

The hardware runs a program as an ordered list of up to 15 stages, selected by
the stage-enable mask in the primitive header's output word (section 5).

### 3.4 Instruction-field summary

| Field | Where | Width | Values |
|---|---|---:|---|
| opcode | w0 [4:0] | 5 | 0x00..0x1f, all executed without fault |
| negate s0, s1, s2 | w0 [5], [6], [7] | 1 each | s2 negate device test |
| swizzle s0, s1, s2 | w0 [15:8], [23:16], [31:24] | 8 each | 4 lane selectors |
| source index | w1 [3:0], [7:4], [11:8] | 4 each | 0..15 (constants extended to 7 bits) |
| constant index high bits | w1 [14:12] | 3 | index bits 6:4 |
| relative to `a0` | w1 [15] | 1 | |
| source bank | w1 [17:16], [19:18], [21:20] | 2 each | 0 v, 1 c, 2 r, 3 fixed vector |
| write mask | w1 [25:22] | 4 | x y z w |
| destination index | w1 [29:26] | 4 | 0..15 |
| destination bank | w1 [30] | 1 | 0 o, 1 r |
| ignored | w1 [31] | 1 | device test |


## 4. Opcode reference

The opcode field `w0[4:0]` has 32 values. All 32 were executed on the device
without a fault; 15 occur in the built-ins (468 instructions in 54 pieces), 6
more have a measured meaning (`slt`, `exp`, `log`, `frc`, `lg2`, and `sge` which
the built-ins also use), and 12 (0x00, 0x15 to 0x1f) write no register.

### 4.1 Conventions

- `d` is the destination (`o<n>` or `r<n>`, optional write mask), `s0`, `s1`,
  `s2` are sources, each with its bank, index, swizzle and negate bit
  (section 3). `.k` is a lane.
- "Operation" is computed per lane after each source's swizzle and negation. A
  result is stored in the lanes selected by the write mask; unselected lanes
  keep their value.
- **Scalar rule.** `rcp`, `rsq`, `ex2`, `lg2`, `exp` and `log` read the **w**
  lane of the swizzled source. A source written `c3.x` (swizzle `xxxx`) therefore
  supplies x; an identity swizzle supplies w (device test). `rcp`, `rsq`, `ex2`
  and `lg2` write the one result to all four lanes; `exp` and `log` write a
  four-component result (x, y, z, w as listed). `dp3` and `dp4` also write their
  one result to all four lanes. `arl` reads lane x of the swizzled source, not w.
- The negate bits 5, 6 and 7 apply to sources 0, 1 and 2 after the swizzle.
- Written mnemonics (`slt`, `exp`, `log`, `frc`, `lg2`) for codes that do not
  occur in the built-ins are names for their measured behaviour. Codes with no
  measured behaviour are written `op<hex>`.
- Example encodings are `w0 w1`, both hexadecimal.
- Evidence classes: "observed in the iPod OS built-ins", "device test",
  "inferred" (section 3 wording).

### 4.2 Opcode table


| Code | Mnemonic | Sources | Function | Built-in uses | Evidence class |
|---|---|---|---|---:|---|
| `00` | `op00` | 3 encoded | no result; no other effect found | 0 | device test |
| `01` | `mov` | 1 | move | 62 | observed in the built-ins; device test |
| `02` | `add` | 2 | add (subtract with a negated source) | 54 | observed in the built-ins; device test |
| `03` | `mad` | 3 | multiply-add | 25 | observed in the built-ins; device test |
| `04` | `mul` | 2 | multiply | 102 | observed in the built-ins; device test |
| `05` | `rcp` | 1 | reciprocal of w, scalar | 12 | observed in the built-ins; device test |
| `06` | `rsq` | 1 | reciprocal square root of w, scalar | 18 | observed in the built-ins; device test |
| `07` | `dp3` | 2 | 3-component dot product | 46 | observed in the built-ins; device test |
| `08` | `dp4` | 2 | 4-component dot product | 87 | observed in the built-ins; device test |
| `09` | `min` | 2 | minimum | 8 | observed in the built-ins; device test |
| `0a` | `max` | 2 | maximum | 20 | observed in the built-ins; device test |
| `0b` | `slt` | 2 | set if less than | 0 | device test |
| `0c` | `sge` | 2 | set if greater or equal | 4 | observed in the built-ins; device test |
| `0d` | `exp` | 1 | exponent split (2^floor, frac, 2^x, 1) of w | 0 | device test |
| `0e` | `log` | 1 | logarithm split (exponent, mantissa, log2, 1) of w | 0 | device test |
| `0f` | `lit` | 1 | lighting coefficients | 8 | observed in the built-ins; device test |
| `10` | `dst` | 2 | distance vector (1, y*y, z, w) | 10 | observed in the built-ins; device test |
| `11` | `frc` | 1 | fraction x - floor x | 0 | device test |
| `12` | `arl` | 1 | load address register with floor | 10 | observed in the built-ins; device test |
| `13` | `ex2` | 1 | 2^w, scalar | 2 | observed in the built-ins; device test |
| `14` | `lg2` | 1 | log2 of w, scalar | 0 | device test |
| `15` | `op15` | 3 encoded | no result; no other effect found | 0 | device test |
| `16` | `op16` | 3 encoded | no result; no other effect found | 0 | device test |
| `17` | `op17` | 3 encoded | no result; no other effect found | 0 | device test |
| `18` | `op18` | 3 encoded | no result; no other effect found | 0 | device test |
| `19` | `op19` | 3 encoded | no result; no other effect found | 0 | device test |
| `1a` | `op1a` | 3 encoded | no result; no other effect found | 0 | device test |
| `1b` | `op1b` | 3 encoded | no result; no other effect found | 0 | device test |
| `1c` | `op1c` | 3 encoded | no result; no other effect found | 0 | device test |
| `1d` | `op1d` | 3 encoded | no result; no other effect found | 0 | device test |
| `1e` | `op1e` | 3 encoded | no result; no other effect found | 0 | device test |
| `1f` | `op1f` | 3 encoded | no result; no other effect found | 0 | device test |


### 4.3 Opcode entries

Entries are in opcode order. The destination in the examples is an output or a
temporary as shown. The numbers under "Evidence" are the results of programs
run on the unit (section 4.4 gives the programs).


#### 0x00 `op00`

| Field | Description |
|---|---|
| Syntax | `op00 d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with a destination in the output bank (`o1`, preset 0.502) and with a destination in the temporary bank (`r4`, preset 0.502) the destination kept its preset in all four lanes. The vertex was drawn at the same place with the same colour as without the instruction. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found (GPU-Q01), with the operands `s0` = (0.2, 0.4, 0.6, 0.8), `s1` = (0.5, 0.25, 0.75, 1), `s2` = (0.1, 0.3, 0.05, 0.6) unless stated: (1) flow: `o1` = c6, the opcode, then `o1` = c0 gave c0, so it neither ended the program nor skipped instructions; (2) destination `o0`: the quad was drawn at the same place with the same colour; (3) address register: with `a0` = 1, sources (5, 5, 5, 5) and a read `c[a0+20]` three instructions later, `a0` was unchanged (`c21` read, not `c25`); (4) skip and condition: `o1` preset 0.25, the opcode with `s0 < s1` true and with `s0 > s1`, then four instructions that each set one lane of `o1` to 1: all four lanes were 1 both times, so the opcode skipped nothing and gated nothing; (5) constant store: destination `r13`, then `c13` read: unchanged (0.3, 0.3, 0.3, 1); (6) multi-register write: `r4`..`r7` preset 0.5, the opcode with destination `r4`, then `r5` read: unchanged. A snapshot of 101 GPU registers (status, event, control, state and test registers) taken after every frame had the same values in all 101 programs, so no counter, trace or other register changed either. The operand data of tests 1 to 6 were one set per test; an effect that depends on other operand values, on write masks other than `xyzw` or on an earlier instruction's state was not excluded. |
| Example | `op00 o1, c0, r2, r3` = `e4e4e400 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x01 `mov`

| Field | Description |
|---|---|
| Syntax | `mov d, s0` |
| Sources read | `s0` only. The built-ins encode the `s1` and `s2` fields as swizzle `0xe4`, index 0, bank 0 and never read them. |
| Operation | `d.k = s0.k` for each lane k after the swizzle and the negation of `s0`. |
| Write mask | Per-lane: only lanes in the mask are stored (mask `xz` of `mov o1.xz, c0` left y and w at the preset). |
| Special cases | None. Values above 1 and below 0 are kept in temporaries; an output colour is clamped to [0, 1] when it is stored (device test). |
| Example | `mov o1, c0` = `e4e4e401 07c10000` |
| Built-in uses | 62 (of them 37 to an output, 25 to a temporary, 12 with a write mask, 31 with a swizzle, 4 `a0`-relative) |
| Evidence | Observed in the iPod OS built-ins; device test: all four lanes, swizzles `.wzyx` and `.y`, mask `xz`, temporaries `r7` and `r13`, constant `c127`, constant base 0x10, program in slots 200 and 201. |

#### 0x02 `add`

| Field | Description |
|---|---|
| Syntax | `add d, s0, s1` |
| Sources read | `s0`, `s1`. |
| Operation | `d.k = s0.k + s1.k`. A subtraction is an `add` with bit 5 or bit 6 of word 0 set (`-s0` or `-s1`). |
| Write mask | Per-lane. |
| Special cases | Single-precision: overflow gives infinity; `inf + (-inf)` gives a value whose colour is 255 (nan or infinity); results below 2^-126 are zero, also when one operand is a denormal; two denormal operands with a normal sum gave 0; the sum is rounded to nearest, ties to even (2.6). |
| Example | `add o1, c0, r2` = `e4e4e402 07c90020` |
| Built-in uses | 54 (27 with a negated source: 18 with `-s0`, 9 with `-s1`; 16 to an output, 38 to a temporary, 6 `a0`-relative) |
| Evidence | Observed in the iPod OS built-ins (fog `end - z`, point-sprite offsets); device test: plain, `-s1` and `-s0` forms (0.298 0.698 0.647 1.0 and 0.400 0.000 0.698 0.400). |

#### 0x03 `mad`

| Field | Description |
|---|---|
| Syntax | `mad d, s0, s1, s2` |
| Sources read | `s0`, `s1`, `s2` (the only three-source opcode in the built-ins). |
| Operation | `d.k = s0.k * s1.k + s2.k`. Bit 7 of word 0 negates `s2` (`c0 * c1 + c2` became `c0 * c1 - c2`). |
| Write mask | Per-lane. |
| Special cases | Not fused: the product is rounded to a single (to nearest) before `s2` is added (2.6). |
| Example | `mad o1, c0, r2, r3` = `e4e4e403 07e90320` |
| Built-in uses | 25 (all to temporaries, 11 `a0`-relative, 8 with a swizzle; bit 7 clear in all) |
| Evidence | Observed in the iPod OS built-ins (light accumulation `r2 += factor * colour`); device test: 0.200 0.400 0.502 1.000, and with bit 7 set 0.000 0.000 0.400 0.200 (`c0 * c1 - c2`). |

#### 0x04 `mul`

| Field | Description |
|---|---|
| Syntax | `mul d, s0, s1` |
| Sources read | `s0`, `s1`. |
| Operation | `d.k = s0.k * s1.k`. |
| Write mask | Per-lane. |
| Special cases | Single precision; `0 x inf` and `inf x 0` give a positive nan and `-0 x inf` and `0 x -inf` a negative nan or `-inf` (colour 255), not 0; a denormal constant times 2^100 gave 0; overflow gives infinity (2.6). |
| Example | `mul o1, c0, r2` = `e4e4e404 07c90020` |
| Built-in uses | 102 (11 to an output, 91 to a temporary, 15 `a0`-relative, 48 with a swizzle, 2 with a write mask) |
| Evidence | Observed in the iPod OS built-ins (colour scale `c84.y`, light products); device test: `c0 * r2` = 0.098 0.098 0.451 0.796, and one constant read with two swizzles in one instruction (`mul o1, c0, c0.wzyx` = 0.161 0.239 0.239 0.161). |

#### 0x05 `rcp`

| Field | Description |
|---|---|
| Syntax | `rcp d, s0` |
| Sources read | `s0`; only its **w** lane after the swizzle (scalar rule). |
| Operation | `t = 1 / s0.w`; every lane of the result is `t`. `rcp r5, v3.w` is the projective texture divide in the built-ins. |
| Write mask | Per-lane on the replicated result (the mask selects which lanes receive `t`). |
| Special cases | `rcp(+0)` = +inf and `rcp(-0)` = -inf (the sign of a zero is kept); `rcp(inf)` = 0; `rcp` of a negative value is 1/w; `rcp(1e-30)` = 1e30; a nan input gives a value whose colour is 255; a denormal input (1e-40) gave a value of 4 or more in the colour (infinity or a large value; flush of the input not separated) (device test). |
| Example | `rcp r1, c3.x` = `e4e40005 47c10003` |
| Built-in uses | 12 (all to temporaries; 4 with a swizzle) |
| Evidence | Observed in the iPod OS built-ins; device test: `rcp` of `c3.x` (swizzle `xxxx`, value 4) = 0.251 in every lane; `rcp r, c3` with the identity swizzle read w = 2 and gave 0.502 in every lane; `rcp` of w = 2 scaled by 0.25 = 0.125; `rcp(3) * 3 - 1` within one output step. |

#### 0x06 `rsq`

| Field | Description |
|---|---|
| Syntax | `rsq d, s0` |
| Sources read | `s0`; only its **w** lane after the swizzle. |
| Operation | `t = 1 / sqrt(s0.w)`; every lane receives `t`. The built-ins apply it to `dp3 r, n, n` (a non-negative value) before a normalising `mul`. |
| Write mask | Per-lane on the replicated result. |
| Special cases | The absolute value is used: `rsq(-1)` = 1 and `rsq(-1e-30)` = 1e15; `rsq(+0)` and `rsq(-0)` = +inf; `rsq(inf)` and `rsq(-inf)` = 0; a nan input gives a value whose colour is 255 (device test). |
| Example | `rsq r1, c3.x` = `e4e40006 47c10003` |
| Built-in uses | 18 (all to temporaries) |
| Evidence | Observed in the iPod OS built-ins; device test: `rsq(4)` = 0.502 (0.5); `rsq(2)^2 * 2 - 1` within one output step. |

#### 0x07 `dp3`

| Field | Description |
|---|---|
| Syntax | `dp3 d, s0, s1` |
| Sources read | `s0`, `s1`; lanes x, y, z after the swizzle (w is not read). |
| Operation | `t = s0.x*s1.x + s0.y*s1.y + s0.z*s1.z`; every lane receives `t`. |
| Write mask | Per-lane on the replicated result (`dp3 r6.x, r1, c[a0+0x1c]` writes one lane). |
| Special cases | None known. |
| Example | `dp3 o1, r1, c2` = `e4e4e407 07c60021` |
| Built-in uses | 46 (4 with `-s0`, 13 `a0`-relative, 14 with a write mask; all to temporaries) |
| Evidence | Observed in the iPod OS built-ins (normal matrix rows, N.L, N.H); device test: `(0.1, 0.2, 0.3, 0.4) . (0.1, 0.3, 0.05, 0.6)` = 0.086 in every lane (0.085 without the w product; with it 0.325, which is the `dp4` result). |

#### 0x08 `dp4`

| Field | Description |
|---|---|
| Syntax | `dp4 d, s0, s1` |
| Sources read | `s0`, `s1`; all four lanes. |
| Operation | `t = s0.x*s1.x + s0.y*s1.y + s0.z*s1.z + s0.w*s1.w`; every lane receives `t`. |
| Write mask | Per-lane; every built-in `dp4` writes one lane (`dp4 r3.x, v0, c0`), four of them make a matrix transform. |
| Special cases | None known. |
| Example | `dp4 o1, r1, c2` = `e4e4e408 07c60021` |
| Built-in uses | 87 (all with a write mask; 29 to an output, 58 to a temporary) |
| Evidence | Observed in the iPod OS built-ins (position transforms, clip distances); device test: 0.325 in every lane for the operands of `dp3`. |

#### 0x09 `min`

| Field | Description |
|---|---|
| Syntax | `min d, s0, s1` |
| Sources read | `s0`, `s1`. |
| Operation | `d.k = min(s0.k, s1.k)`. |
| Write mask | Per-lane. |
| Special cases | Operands are ordered as sign-magnitude numbers (2.6): `min(nan, 1)` = `min(1, nan)` = 1, `min(inf, 1)` = 1, `min(-inf, -inf)` = -inf (device test). |
| Example | `min o1, c0, r2` = `e4e4e409 07c90020` |
| Built-in uses | 8 (point size upper clamp; all to temporaries, 8 with a swizzle) |
| Evidence | Observed in the iPod OS built-ins; device test: 0.200 0.251 0.596 0.796. |

#### 0x0a `max`

| Field | Description |
|---|---|
| Syntax | `max d, s0, s1` |
| Sources read | `s0`, `s1`. |
| Operation | `d.k = max(s0.k, s1.k)`. `max r9, r0.z, -r0.z` is the absolute value. |
| Write mask | Per-lane. |
| Special cases | `max(nan, 1)` = `max(1, nan)` = nan (colour 255), `max(inf, 1)` = inf, `max(-inf, -inf)` = -inf (device test). |
| Example | `max o1, c0, r2` = `e4e4e40a 07c90020` |
| Built-in uses | 20 (2 with `-s1`; all to temporaries) |
| Evidence | Observed in the iPod OS built-ins (minimum point size, `\|z\|` for fog); device test: 0.502 0.400 0.749 1.000. |

#### 0x0b `slt`

| Field | Description |
|---|---|
| Syntax | `slt d, s0, s1` |
| Sources read | `s0`, `s1`. |
| Operation | `d.k = 1.0` if `s0.k < s1.k`, else `0.0`. Equal lanes give 0, so swapping the operands does not complement the result on equal lanes: lanes that differ invert, equal lanes stay 0. |
| Write mask | Per-lane. |
| Special cases | Same order as `min` and `max`: `nan < 1` is 0, `1 < nan` is 1, `inf < inf` is 0, `-inf < inf` is 1, `0 < -0` is 0 and `-0 < 0` is 1 (device test). |
| Example | `slt o1, c0.xxzz, c0` = `e4e4a00b 07c50000` |
| Built-in uses | 0 |
| Evidence | Device test: `(0.2, 0.2, 0.6, 0.6) < (0.2, 0.4, 0.6, 0.8)` = 0 1 0 1; `(0.5, 0.25, 0.75, 1) < (0.2, 0.4, 0.6, 0.8)` = 0 1 0 0; `(0.2, 0.4, 0.6, 0.8) < (0.5, 0.25, 0.75, 1)` = 1 0 1 1. |

#### 0x0c `sge`

| Field | Description |
|---|---|
| Syntax | `sge d, s0, s1` |
| Sources read | `s0`, `s1`. |
| Operation | `d.k = 1.0` if `s0.k >= s1.k`, else `0.0`. The built-ins use it as an on/off factor for the spot cut-off test. |
| Write mask | Per-lane. |
| Special cases | Equal lanes give 1 (`inf >= inf`, `0 >= -0`); `nan >= 1` is 1, `1 >= nan` is 0, `-inf >= inf` is 0, `-0 >= 0` is 0: the exact complement of `slt` (device test). |
| Example | `sge o1, c0, r2` = `e4e4e40c 07c90020` |
| Built-in uses | 4 (all `a0`-relative, to temporaries) |
| Evidence | Observed in the iPod OS built-ins; device test: `(0.2, 0.4, 0.6, 0.8) >= (0.5, 0.25, 0.75, 1)` = 0 1 0 0. |

#### 0x0d `exp`

| Field | Description |
|---|---|
| Syntax | `exp d, s0` |
| Sources read | `s0`; only its **w** lane after the swizzle. |
| Operation | With `x = s0.w`: `d = (2^floor(x), x - floor(x), 2^x, 1)`. |
| Write mask | Per-lane on the four-component result (x, y, z, w of the result as listed). |
| Special cases | `x` is floor-split for any magnitude: for x = -50 and 50 the first and third lanes are exactly 2^-50 and 2^50 and the second lane is 0; x = 88 is exact; x = 130 and 200 give infinity in lanes 1 and 3 (the single-precision limit is 2^127); x = -200 gives 0 in lanes 1 and 3 (device test). |
| Example | `exp r4, c9.x` = `e4e4000d 53c10009` |
| Built-in uses | 0 |
| Evidence | Device test: x = 1.5 gave (2, 0.5, 2.83, 1) (after a scale by 0.25: 0.502 0.125 0.706 0.251); identity swizzle with w = 0.125 gave (1, 0.125, 1.09, 1) (0.251 0.031 0.271 0.251); `exp(0.5)` z lane squared minus 2 within one output step. |

#### 0x0e `log`

| Field | Description |
|---|---|
| Syntax | `log d, s0` |
| Sources read | `s0`; only its **w** lane after the swizzle. |
| Operation | With `x = \|s0.w\|`: `d = (floor(log2 x), x / 2^floor(log2 x), log2 x, 1)`. The sign of the input is dropped. |
| Write mask | Per-lane on the four-component result. |
| Special cases | `log(+0)` and `log(-0)`: exponent and log2 are -infinity; the second lane (read minus 1) is 0 or less. `log(1e30)` = (99, 1.578, 99.66, 1) and `log(1e-30)` = (-100, 1.268, -99.66, 1); `log(0.5)` = (-1, 1, -1, 1); `log(-1)` = (0, 1, 0, 1). `log(inf)`: first and third lanes infinity, second lane 1. `log(nan)`: first and third lanes colour 255, second lane 1.5, which is the mantissa field of the nan 0x7fc00000: the second lane is `1 + mantissa field / 2^23`, taken from the bits. The handling of denormals was not separated (device test). |
| Example | `log r4, c9.y` = `e4e4550e 53c10009` |
| Built-in uses | 0 |
| Evidence | Device test: x = 3 gave (1, 1.5, 1.585, 1); x = -0.25 gave (-2, 1, -2, 1) (the absolute value); `log(3)` z lane minus `log2 3` showed no error at the output step. |

#### 0x0f `lit`

| Field | Description |
|---|---|
| Syntax | `lit d, s0` |
| Sources read | `s0`: x = N.L, y = N.H, w = exponent (lane z not read). |
| Operation | `d = (1, max(x, 0), (x > 0) ? max(y, 0)^w : 0, 1)` (device test: x = 0.5 and 0.75 as listed; for x <= 0 the third lane is 0). |
| Write mask | Per-lane on the four-component result (`lit r6, r6`). |
| Special cases | For `x` = 0.5: `y` = 0 gives z = 0 for `w` = 0 and for `w` = 2 (0^0 is 0 here, not 1); `y` = 0.5 gives z = 1 for `w` = 0, 2 for `w` = -1, 0.707 for `w` = 0.5, and 0 for `w` = 128 and 200 (the results 0.5^128 and 0.5^200 are below the single-precision normal range). A clamp of `w` to 128 is therefore not visible; for `x` = -1, 0 and -0 (with `y` = 0.5 and 0, `w` = 2) the result was (1, 0, 0, 1) (device test: x 0.625, y 0.5, z 0.5, w 0.625 through `0.125 r + 0.5`): z is 0, the power is not evaluated, and `max(x, 0)` is 0 for a negative zero. |
| Example | `lit o1, c8` = `e4e4e40f 07c10008` |
| Built-in uses | 8 (all to temporaries) |
| Evidence | Observed in the iPod OS built-ins (`r6 = (N.L, N.H, -, shininess)`; `.y` scales diffuse, `.z` specular); device test: `(0.75, 0.5, 0, 2)` gave (1, 0.75, 0.25, 1). |

#### 0x10 `dst`

| Field | Description |
|---|---|
| Syntax | `dst d, s0, s1` |
| Sources read | `s0`, `s1`. |
| Operation | `d = (1, s0.y * s1.y, s0.z, s1.w)`. With `s0 = (-, d^2, d^2, -)` and `s1 = (-, 1/d, -, 1/d)` it gives the distance vector (1, d, d^2, 1/d) that the attenuation `dp3` uses. |
| Write mask | Per-lane on the four-component result. |
| Special cases | None known. |
| Example | `dst o1, c6, r2` = `e4e4e410 07c90026` |
| Built-in uses | 10 (all to temporaries) |
| Evidence | Observed in the iPod OS built-ins (attenuation); device test: `s0` = (0.5)x4, `s1` = (0.5, 0.25, 0.75, 1) gave (1, 0.125, 0.5, 1). |

#### 0x11 `frc`

| Field | Description |
|---|---|
| Syntax | `frc d, s0` |
| Sources read | `s0`. |
| Operation | `d.k = s0.k - floor(s0.k)`: the result is in [0, 1) also for negative inputs (-0.25 gives 0.75). |
| Write mask | Per-lane. |
| Special cases | Computed as `x - floor(x)` in single precision: 1e7, 1e30, -1e7 and -0 give 0; 8388607.5 gives 0.5; 1e-30 gives 1e-30 (reads 0); -1e-30 gives 1.0 (the result rounds up to 1); `frc(inf)` gives a value whose colour is 255 (device test). |
| Example | `frc o1, c10` = `e4e4e411 07c1000a` |
| Built-in uses | 0 |
| Evidence | Device test: (1.25, 2.5, -0.25, 3.75) gave (0.25, 0.5, 0.75, 0.75); with the negated source (0.75, 0.5, 0.25, 0.25). |

#### 0x12 `arl`

| Field | Description |
|---|---|
| Syntax | `arl a0, s0`  (the built-ins encode the destination field as `r1.xyzw`) |
| Sources read | `s0`; the lane is lane x of the swizzled source (identity swizzle: x; swizzle `.y`: y). |
| Operation | `a0 = floor(s0.x)` after the swizzle (2.7 gives 2; -0.6 gives -1). It writes no output or temporary register: in the light loops the normal in `r1` is read again after the `arl` (the destination field `r1` is not stored; inferred from that reuse). `a0` is then added to the constant index of every source with word 1 bit 15 set. |
| Write mask | Not applicable (the mask field is `xyzw` in all built-ins; effect of other masks **Unknown**). |
| Special cases | Of two `arl` in a row the second wins. **Hazard**: `a0` is usable by the third instruction after the `arl` or later; a relative read by the next instruction or the one after it stops the vertex processor (geometry done never appears). The stall occurred for the temporary source form and for the constant source form, in stage 2 and in stage 9; an `arl` whose result is never read completes. An `arl` from an input-register source, with constant offsets indexing a matrix array per vertex, drew correctly in a driving program (device test; distance and stage not recorded). Cause **Unknown** (GPU-Q03). A constant index sum from 0 to 190 reads the constant at the index modulo 128; a sum of 195 or more reads zero or loses the vertex, and `a0` = -1 reads zero with the vertex drawn (2.3). |
| Example | `arl a0, r12` = `e4e4e412 47c2000c` |
| Built-in uses | 10 (8 in the light-loop pieces 47 to 54, 2 in the normal-transform pieces 40 and 41 whose `a0` is read by a later stage). In pieces 47 and 49 to 54 the first relative read comes exactly 3 instructions after the `arl`, counting the wrap to the first instruction of the stage (piece 48: 4) |
| Evidence | Observed in the iPod OS built-ins; device test: floor of 2.7, -0.6, lane x of (1, 5, 2, 3), lane y with swizzle `.y`, two in a row, reads 3 and 4 instructions later, wrap at 128. |

#### 0x13 `ex2`

| Field | Description |
|---|---|
| Syntax | `ex2 d, s0` |
| Sources read | `s0`; only its **w** lane after the swizzle. |
| Operation | `t = 2^s0.w`; every lane receives `t`. Fog: `ex2(-(density * log2 e) * z)` = e^(-density z). |
| Write mask | Per-lane on the replicated result (`ex2 o2.w, -r..` writes one lane). |
| Special cases | Exact at the integer inputs tried, -126, -50, 50 and 127 (`lg2` of the result returned the input); `ex2(128)` and above (200, 1e30) = infinity; `ex2(-127)`, `ex2(-150)`, `ex2(-200)` and `ex2(-1e30)` read as 0 (no denormal results); `ex2(+0)` and `ex2(-0)` = 1 (device test). |
| Example | `ex2 r1, c4.x` = `e4e40013 47c10004` |
| Built-in uses | 2 (both with `-s0`; both to an output with a write mask) |
| Evidence | Observed in the iPod OS built-ins; device test: 2^-0.5 = 0.706, 2^-2 (negated w lane of 2) = 0.251, `ex2(0.5)^2 - 2` within one output step. |

#### 0x14 `lg2`

| Field | Description |
|---|---|
| Syntax | `lg2 d, s0` |
| Sources read | `s0`; only its **w** lane after the swizzle. |
| Operation | `t = log2(s0.w)`; every lane receives `t`. Not a floor: 3.75 gave about 1.9 and 1.25 about 0.3. |
| Write mask | Per-lane on the replicated result. |
| Special cases | The absolute value is used (as in `log`): `lg2(-1)` = 0 and `lg2(-1e-30)` = -99.7; `lg2(+0)`, `lg2(-0)` and a denormal input (1e-40) read -infinity or less than -4; `lg2(inf)` and `lg2(-inf)` = +inf; `lg2(1e30)` = 99.7 (above 4), `lg2(0.5)` = -1 exactly; a nan input gives a value whose colour is 255 (device test). |
| Example | `lg2 r4, c10` = `e4e4e414 53c1000a` |
| Built-in uses | 0 |
| Evidence | Device test: `lg2` of w = 3.75 gave 0.737 after `* 0.125 + 0.5` (1.9); w = 1.25 gave 0.537 (0.3). |

#### 0x15 `op15`

| Field | Description |
|---|---|
| Syntax | `op15 d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op15 o1, c0, r2, r3` = `e4e4e415 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x16 `op16`

| Field | Description |
|---|---|
| Syntax | `op16 d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op16 o1, c0, r2, r3` = `e4e4e416 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x17 `op17`

| Field | Description |
|---|---|
| Syntax | `op17 d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op17 o1, c0, r2, r3` = `e4e4e417 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x18 `op18`

| Field | Description |
|---|---|
| Syntax | `op18 d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op18 o1, c0, r2, r3` = `e4e4e418 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x19 `op19`

| Field | Description |
|---|---|
| Syntax | `op19 d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op19 o1, c0, r2, r3` = `e4e4e419 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x1a `op1a`

| Field | Description |
|---|---|
| Syntax | `op1a d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op1a o1, c0, r2, r3` = `e4e4e41a 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x1b `op1b`

| Field | Description |
|---|---|
| Syntax | `op1b d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op1b o1, c0, r2, r3` = `e4e4e41b 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x1c `op1c`

| Field | Description |
|---|---|
| Syntax | `op1c d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op1c o1, c0, r2, r3` = `e4e4e41c 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x1d `op1d`

| Field | Description |
|---|---|
| Syntax | `op1d d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op1d o1, c0, r2, r3` = `e4e4e41d 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x1e `op1e`

| Field | Description |
|---|---|
| Syntax | `op1e d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op1e o1, c0, r2, r3` = `e4e4e41e 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |

#### 0x1f `op1f`

| Field | Description |
|---|---|
| Syntax | `op1f d, s0, s1, s2` (no mnemonic is known) |
| Sources read | Encoded with three sources in every test; no operand value changed any result, so which fields the instruction reads cannot be observed. |
| Operation | No result: with an output destination (`o1`, preset 0.502) and with a temporary destination (`r4`, preset 0.502) the destination kept its preset in all four lanes. |
| Write mask | Nothing is written; only the mask `xyzw` was tried. |
| Special cases | No effect besides the missing write was found: the same seven programs as 0x00 gave the same results (see 0x00). |
| Example | `op1f o1, c0, r2, r3` = `e4e4e41f 07e90320` |
| Built-in uses | 0 |
| Evidence | Device test (2 programs, both completed, destination unchanged). Not in the built-ins. |


### 4.4 Measured programs (device test)

Each program was `mov o0, v0` followed by instructions that write the colour output `o1`, run on a 32 x 16 target with a
quad (clip-space corners +-0.75, z 0.5; the pass-through position program above is not changed). The drawn pixels' colour,
read back from the frame buffer, was compared with the instruction set as modelled here (device test). Colour output is clamped to [0, 1]
and stored in 8 bits by the rule of 2.6 (so 0.6 stores as 152/255 = 0.596 and 0.8 as 203/255 = 0.796; 0.2 and 0.4 store as 51 and 102).
Constants: `c0 = (0.2, 0.4, 0.6, 0.8)`, `c1 = (0.5, 0.25, 0.75, 1)`, `c2 = (0.1, 0.3, 0.05, 0.6)`, `c3 = (4, 0.25, 1, 2)`,
`c4 = (-0.5, -1, -2, -3)`, `c6 = (0.5, 0.5, 0.5, 0.5)`, `c8 = (0.75, 0.5, 0, 2)`.

| Instructions after `mov o0, v0` | Result `o1` (r, g, b, a) | Agrees with section 4.3 |
|---|---|---|
| `mov o1, c0` | 0.200 0.400 0.596 0.796 | match |
| `mov o1, c0.wzyx` | 0.796 0.596 0.400 0.200 | match |
| `mov o1, c0.y` | 0.400 in every lane | match |
| `mov o1, c1`; `mov o1.xz, c0` | 0.200 0.251 0.596 1.000 | match |
| `mov r7, c0`; `mov o1, r7` | 0.200 0.400 0.596 0.796 | match |
| `mov r2, c2`; `add o1, c0, r2` | 0.298 0.698 0.647 1.000 | match |
| `mov r2, c2`; `add o1, c1, -r2` | 0.400 0.000 0.698 0.400 | match |
| `mov r2, c2`; `add o1, -r2, c1` | 0.400 0.000 0.698 0.400 | match |
| `mov r2, c1`; `mul o1, c0, r2` | 0.098 0.098 0.451 0.796 | match |
| `mov r1, c2`; `mov r2, c1`; `mad o1, c0, r2, r1` | 0.200 0.400 0.502 1.000 | match |
| `mov r2, c6`; `mul r1, c0, r2`; `dp3 o1, r1, c2` | 0.086 in every lane | match |
| same with `dp4` | 0.325 in every lane | match |
| `mov r2, c1`; `min o1, c0, r2` | 0.200 0.251 0.596 0.796 | match |
| `mov r2, c1`; `max o1, c0, r2` | 0.502 0.400 0.749 1.000 | match |
| `mov r2, c1`; `sge o1, c0, r2` | 0.000 1.000 0.000 0.000 | match |
| `rcp r1, c3.x`; `mov o1, r1` | 0.251 in every lane | match |
| `rcp r1, c3`; `mov o1, r1` | 0.502 in every lane | x lane predicted 0.25: the w lane (2.0) was read |
| `rsq r1, c3.x`; `mov o1, r1` | 0.502 in every lane | match |
| `ex2 r1, c4.x`; `mov o1, r1` | 0.706 in every lane | match |
| `ex2 r1, -c3.w`; `mov o1, r1` | 0.251 in every lane | match |
| `lit o1, c8` | 1.000 0.749 0.251 1.000 | match |
| `mov r2, c1`; `dst o1, c6, r2` | 1.000 0.125 0.502 1.000 | match |

Twenty-one of the 22 cases agree with the model within 2.5 counts of 255; the exception is the lane read by a scalar operation with an
identity swizzle (above). The 23rd case, `arl a0, c7` (`c7 = (3, 0, 0, 0)`) followed by `mov o1, c[a0 + 0]` (relative bit set,
`c3 = (0.9, 0.7, 0.5, 0.3)`), did not complete: after the geometry words and the end-of-scene word `0xf0000000` were all written to window A,
the geometry-done status never appeared in 200 ms and `+0x12c` read 0; the render phase was not started and the run
ended with an error. Each further program was run separately, after the first one.

#### Further programs

Each case below is `mov o0, v0` followed by the listed instructions, drawn as one quad, read back as in the table above. Constants: `c0` = (0.2, 0.4, 0.6, 0.8), `c1` = (0.5, 0.25, 0.75, 1.0), `c2` = (0.1, 0.3, 0.05, 0.6),
`c6` = (0.5, 0.5, 0.5, 0.5), `c7` = (3, 0, 0, 0); in the `arl` cases `c3` = (0.9, 0.7, 0.5, 0.3).

| Program | Instructions | Result `o1` | Agrees with section 4.3 |
|---|---|---|---|
| `arl` from a temporary, `a0` not used | `mov r12, c7`; `arl a0, r12`; `mov o1, c0` | 0.200 0.400 0.596 0.796 | match |
| `arl`, `a0` read three instructions later | `mov r12, c7`; `arl a0, r12`; three `mov` to temporaries; `mov o1, c[a0+0]` | 0.898 0.698 0.502 0.298 (= `c3`) | match |
| `arl`, `a0` read by the next instruction | `mov r12, c7`; `arl a0, r12`; `mov o1, c[a0+0]` | stall: geometry done never appeared | — |
| `arl`, `a0` read two instructions later | `mov r12, c7`; `arl a0, r12`; one `mov`; `mov o1, c[a0+0]` | stall: geometry done never appeared | — |
| `arl a0, c7` (constant source), `a0` read by the next instruction | `arl a0, c7`; `mov o1, c[a0+0]` | stall (reproduced) | — |
| constant base 0x10 | `mov o1, c0` with the piece constant base 0x10 | 0.149 0.349 0.545 0.949 (= `c16`) | match |
| two swizzles of one constant | `mul o1, c0, c0.wzyx` | 0.161 0.239 0.239 0.161 | match |
| highest temporary | `mov r15, c0`; `mov o1, r15` | 0 0 0 0 | model 0.2 0.4 0.6 0.8: no match; `r15` reads 0 (below) |
| highest constant | `mov o1, c127` | 0.451 0.545 0.647 0.749 | match |
| output above `o5` | `mov o6, c6`; `mov o1, c0` | 0.200 0.400 0.596 0.796 | match: the write to `o6` is ignored |
| source bank 3 | `mov o1, c6`; `mov o1, bank 3 index 0` | 0.749 0.000 0.502 1.000 | model 0 (recorded only); indices 1, 2 and 15 read the same (below) |
| program in slots 200..201 | `mov o1, c2` | 0.098 0.298 0.051 0.596 | match |

Two readings need care. A stalled case never produced a frame: the poll for geometry done ran its full 200 ms, `+0x12c` stayed 0 and no pixel was read. A case that reads back 0 in all four lanes
(the first runs of the `r15`, `r14`, negative-index and word-1-bit-13 programs, below) left all 512 sampled pixels at the buffer's initial value 0, which cannot tell a primitive that was not drawn from one drawn in colour 0. The `r15` case was settled by writing only the x and y lanes and presetting the output: the other lanes showed the preset, so the primitive was drawn and the register read 0. The `r14`, negative-index and bit-13 programs were settled by repeating them through the bias form `0.5 x + 0.25`, in which a drawn zero is 0.251 and a lost primitive 0 (below). The same all-zero frame from opcode `0x14` is explained by a negative logarithm clamped to 0.

The iPod OS's own form (`arl a0, r12` with a temporary source) therefore works when `a0` is read three or more instructions later and stalls the vertex processor when `a0` is read by the next instruction or two instructions later; the
constant-source form with the next-instruction read stalled twice. The stall is therefore tied to a read of `a0` shortly after `arl`, not to `arl` itself: `arl` with no later read of `a0` completes.

**Opcodes absent from the built-ins.** Seventeen opcodes were first executed as `mov o1, c6`; `mov r2, c1`; `mov r3, c2`; `op o1, c0, r2, r3`, so `o1` starts at 0.5 and the operands are
`s0` = (0.2, 0.4, 0.6, 0.8), `s1` = (0.5, 0.25, 0.75, 1.0), `s2` = (0.1, 0.3, 0.05, 0.6). All 17 completed. The later programs below fix the meaning of the five that changed `o1`:

| Opcode | `o1` after the instruction (r, g, b, a) | Meaning |
|---|---|---|
| `0x00` | 0.502 in every lane (unchanged) | writes nothing |
| `0x0b` | 1.000 0.000 1.000 1.000 | `slt`: per lane `s0 < s1` |
| `0x0d` | 1.000 0.796 1.000 1.000 | `exp` of w = 0.8: (1, 0.8, 1.74, 1) clamped |
| `0x0e` | 0.000 1.000 0.000 1.000 | `log` of w = 0.8: (−1, 1.6, −0.32, 1) clamped |
| `0x11` | 0.200 0.400 0.596 0.796 (equals `s0`) | `frc` of values already in [0, 1) |
| `0x14` | 0 0 0 0 | `lg2` of w = 0.8 = −0.32, clamped to 0 |
| `0x15`..`0x1f` | 0.502 in every lane (unchanged) | write nothing |

The same twelve codes (`0x00`, `0x15`..`0x1f`) executed with a temporary destination preset to 0.5 and then copied to `o1` left that temporary at 0.502 in every lane, so they write neither bank. Seven further programs per code (flow, destination `o0`, `a0`, skip, condition, constant store and multi-register write, described under 0x00) left every observation unchanged, 84 programs in all, and the 101 registers snapshotted after each frame did not change.

**Measured operations (device test).** Each program was `mov o0, v0` plus the listed instructions, with `c9` = (1.5, 3, 0.25, 0.125), `c10` = (1.25, 2.5, −0.25, 3.75), `c11` = 0.25 and `c12` = 0.125 added to the constants above; results above 1 were scaled by a following `mul` with `c11`.

| Program | Result `o1` | Reading |
|---|---|---|
| `slt o1, c0.xxzz, c0` | 0 1 0 1 | lanes with equal operands give 0 |
| `mov r2, c1`; `slt o1, r2, c0` | 0 1 0 0 | operands swapped: the complement of `slt c0, c1` (1 0 1 1) |
| `exp r4, c9.x`; scale by 0.25 | 0.502 0.125 0.706 0.251 | x = 1.5: (2, 0.5, 2.83, 1) × 0.25 |
| `exp r4, c9` (identity swizzle); scale | 0.251 0.031 0.271 0.251 | w = 0.125: (1, 0.125, 1.09, 1) × 0.25 |
| `log r4, c9.y`; scale | 0.251 0.376 0.396 0.251 | x = 3: (1, 1.5, 1.585, 1) × 0.25 |
| `log r4, c10.z`; `mad o1, r4, 0.25, 0.5` | 0.000 0.749 0.000 0.749 | x = −0.25: (−2, 1, −2, 1) × 0.25 + 0.5, so the absolute value is taken |
| `frc o1, c10` | 0.251 0.502 0.749 0.749 | (0.25, 0.5, 0.75, 0.75): −0.25 gives 0.75 |
| `frc o1, -c10` | 0.749 0.502 0.251 0.251 | (0.75, 0.5, 0.25, 0.25) |
| `lg2 r4, c10`; `mad o1, r4, 0.125, 0.5` | 0.737 in every lane | log2 of the w lane, 3.75: 1.9 (exact 1.907) |
| `lg2 r4, c10.wzyx`; same | 0.537 in every lane | log2 of 1.25: about 0.3 (exact 0.322) |
| `rcp r4, c3`; scale by 0.25 | 0.125 in every lane | w = 2 |

**Address register and constant file (device test).** Each program wrote a vector into `r12`, executed `arl a0, r12`, three `mov` to temporaries, and read `c[a0 + k]`, with eight distinct colours uploaded as `c20`..`c27`.

| `r12` / `arl` form | Read | Result | Reading |
|---|---|---|---|
| (2.7, 0, 0, 0) | `c[a0+20]` | colour of `c22` | floor (truncation and rounding both excluded: rounding gives `c23`) |
| (−0.6, 0, 0, 0) | `c[a0+24]` | colour of `c23` | floor gives −1; truncation would read `c24` |
| (1, 5, 2, 3) | `c[a0+20]` | colour of `c21` | the x lane |
| (1, 5, 2, 3), `arl a0, r12.y` | `c[a0+20]` | colour of `c25` | the source swizzle selects the lane |
| two `arl` in a row, 3 then 1 | `c[a0+20]` | colour of `c21` | the second wins |
| (3, 0, 0, 0), four `mov` between | `c[a0+0]` | `c3` | a read 4 instructions later works |
| (3, 0, 0, 0) | `c[a0+127]` | `c2` | the index 130 wraps to 2 |
| constant 130 uploaded as (0.7, 0.7, 0.7, 1) | direct `c2` | 0.698 in every lane | the upload to 130 landed on `c2` |
| (−1, 0, 0, 0) | `c[a0+0]` through `0.5 x + 0.25` | 0.251 in every lane | reads zero, the vertex is drawn |
| (100, 0, 0, 0), (127, 0, 0, 0), (128, 0, 0, 0) | `c[a0+0]` | colours of `c100`, `c127`, `c0` | the sum wraps at 128 |
| (129), (140), (160), (180), (185), (190) | `c[a0+0]` | colours of `c1`, `c12`, `c32`, `c52`, `c57`, `c62` | the sum wraps modulo 128 |
| (195), (199), (200), (255), (256), (−100), (−129) | `c[a0+0]` | all zero | the wrapped constants held a colour: no wrap for these (2.3) |
| (3, 0, 0, 0); distance 1, 2 / 3, 4, 5 | `c[a0+20]` | stall / `c23` | temporary and constant source forms; 3 and 5 also in stage 9; distance 1 and 2 in stage 9 stall for both sources |

**Temporaries, bank 3 and encoding bits (device test).**

| Program | Result `o1` | Reading |
|---|---|---|
| `mov r13, c0`; `mov o1, r13` | 0.200 0.400 0.596 0.796 | `r13` holds a value |
| `mov r14, c0`; `mov r4, r14`; `mad o1, r4, 0.5, 0.25` | 0.251 in every lane | `r14` reads 0 after a write, the primitive was drawn (the same for `r15`) |
| `mov o1, c6`; `mov r15.xy, c0`; `mov o1.xy, r15` | 0.000 0.000 0.502 0.502 | the primitive was drawn, `r15` read 0 in x and y, the other lanes kept their preset |
| `mov o1, c6`; `mov o1, bank 3 index 1`, 2 or 15 | 0.749 0.000 0.502 1.000 | same as index 0; swizzle `.wzyx` gives 1.000 0.502 0.000 0.749 |
| `mov o1, bank 3 index 0` with constant base 0x10, with `c0` = 0.9, or in stage 9 | 0.749 0.000 0.502 1.000 | a fixed vector |
| `mov r4, -bank 3 index 0`; `mad o1, r4, c6, c11` (0.5 x + 0.25) | 0.000 0.624 0.000 0.000 | the negate bit applies; the y lane is -0.75 |
| `mov o1, c0` with word 0 bit 7 set | 0.200 0.400 0.596 0.796 | no effect on a one-source instruction |
| `mad o1, c0, r2, r3` (`r2` = `c1`, `r3` = `c2`) with word 0 bit 7 set | 0.000 0.000 0.400 0.200 | source 2 negated: c0·c1 − c2 (without it 0.2 0.4 0.5 1.0) |
| `mov r4, c0` with word 1 bit 13 set, `c32` = (0.7, 0.7, 0.7, 1); `mad o1, r4, 0.5, 0.25` | 0.596 0.596 0.596 0.749 | bit 13 is bit 5 of the constant index: `c32` was read |
| `mov o1, c0` with word 1 bit 31 set | 0.200 0.400 0.596 0.796 | ignored |

**Constants, inputs, outputs and the range word (device test).** The bias form `0.5 x + 0.25` shows a zero as 0.251 (64/255); a lost primitive shows as 0.

| Program | Result `o1` | Reading |
|---|---|---|
| `c60`, `c90` never uploaded, `0.5 x + 0.25` | 0.251 in every lane | read as zero |
| `c60` uploaded as (0.8, 0.6, 0.4, 0.2) and read; then read again in the next frame without an upload | 0.647 0.545 0.451 0.349 both times | the constant persists |
| `v1`, `v3`, `v4`, `v5`, `v6`, `v7` read with only the position sent | 0.251 in every lane | unsent inputs read zero |
| the same inputs sent as three words (0.3, 0.6, 0.9), layout nibble 3 at that input | 0.400 0.545 0.698 0.749 | (0.3, 0.6, 0.9, 1): w = 1 |
| `mov o1, c0`; `mov oN, c1` for N = 2, 3, 4, 5, plain and with the fog bits of state word 0 set | 0.200 0.400 0.596 0.796 | no effect on the colour |
| `mov o1, c0`; `mov oN, v3` with a textured draw, N = 2, 3, 4, 5 | N = 3: 0.000 0.224 0.333 0.796; N = 2, 4, 5 and no write: 0.000 0.024 0.035 0.796 | `o3` is the unit-0 coordinate |
| `mov o1, c0` with range-word bits 31:24 = 0x00, 0x01, 0x03, 0x05, 0x06, 0x10, 0x80, 0xff | 0.200 0.400 0.596 0.796 | no effect |
| `mov o1, c53` and `mov o1, c100` with bits 31:24 = 0x00, 0x03, 0x06 | 0.451 0.545 0.647 0.749 | the field does not bound the constants |
| `mov o1, c0` at first slot 0, 100, 200, 253, 254, 255 (and a range ending at slot 256) | 0.200 0.400 0.596 0.796 | all slots usable |

**Operand domain (device test).** Four lanes per program, `[x, y, z, w]` of the listed input; the result is read through `0.125 r + 0.5` ("scaled": 0.5 means 0, 1.0 means 4 or more or +inf, 0.0 means -4 or less or -inf, a nan reads as 1.0), through `r / 512 + 0.5` after `lg2` (exponent test), or directly. "Colour 255" means the output byte read 255, which a nan and an infinity both produce.

| Instruction | Inputs | Result |
|---|---|---|
| `rcp` | 0, -0, -1, 1e30 | +inf, -inf, -1, about 0 |
| `rcp` | 1e-30, inf, -inf, nan | 4 or more, 0, 0, colour 255 |
| `rcp` | 1e-40, 1e38, -1e-30, 0.5 | 4 or more, about 0, -4 or less, 2 |
| `rsq` | 0, -0, -1, 1e30 | +inf, +inf, 1, about 0 |
| `rsq` | 1e-30, inf, -inf, nan | 4 or more, 0, 0, colour 255 |
| `rsq` | 1e-40, 1e38, -1e-30, 0.5 | 4 or more, about 0, 4 or more, 1.414 |
| `lg2` | 0, -0, -1, 1e30 | -4 or less, -4 or less, 0, 4 or more |
| `lg2` | 1e-30, inf, -inf, nan | -4 or less, 4 or more, 4 or more, colour 255 |
| `lg2` | 1e-40, 1e38, -1e-30, 0.5 | -4 or less, 4 or more, -4 or less, -1 |
| `ex2` | -50, 50, -200, 200 | about 0, 4 or more, about 0, 4 or more |
| `ex2` | 0, -0, 1e30, -1e30 | 1, 1, 4 or more, about 0 |
| `ex2` then `lg2`, then `r / 512 + 0.5` | -50, 50, -200, 200 | exact (-50, 50), then -inf and +inf |
| `ex2` then `lg2`, then `r / 512 + 0.5` | -126, -127, -150, 127 | exact for -126 and 127; -inf for -127 and -150 |
| `exp`, lanes 1 and 3 through `lg2` | 50, -50, 88 | exactly 2^x in both lanes; lane 2 is 0 |
| `exp`, lanes 1 and 3 through `lg2` | 130, 200, -200 | +inf, +inf, -inf (0) |
| `log` | 0, -0 | lanes 1 and 3 -inf; lane 2 (minus 1) 0 or less |
| `log` | -1, 0.5, 1e30, 1e-30 | (0, 1, 0), (-1, 1, -1), (99, 1.578, 99.66), (-100, 1.268, -99.66) |
| `log` | inf, nan | (inf, 1, inf); (255, 1.5, 255) |
| `frc` | 1e7, 1e30, -1e7, -0 | 0 in all lanes |
| `frc` | 8388607.5, 1e-30, -1e-30, inf | 0.5, about 0, 1.0, colour 255 |
| `lit` x = 0.5 | y = 0, w = 0 or 2 | (1, 0.5, 0, 1) |
| `lit` x = 0.5, y = 0.5 | w = 0, -1, 200, 0.5, 128 | z = 1, 2, 0, 0.707, 0 |
| `slt` | (nan, 1, inf, -inf) < (1, nan, 1, -inf) | 0, 1, 0, 0 |
| `slt` | (inf, -inf, 0, -0) < (inf, inf, -0, 0) | 0, 1, 0, 1 |
| `sge` | (nan, 1, inf, -inf) >= (1, nan, 1, -inf) | 1, 0, 1, 1 |
| `sge` | (inf, -inf, 0, -0) >= (inf, inf, -0, 0) | 1, 0, 1, 0 |
| `min` | (nan, 1, inf, -inf), (1, nan, 1, -inf) | 1, 1, 1, -inf |
| `max` | the same operands | nan (255), nan (255), inf, -inf |
| `min`, `max` | (inf, -inf, 0, -0), (inf, inf, -0, 0) | `min` inf, -inf, zero, zero; `max` inf, inf, zero, zero |
| `mul` | (0, inf, nan, 1e30) x (inf, inf, 1, 1e30) | colour 255 in all lanes |
| `add` | (inf, inf, 1e38, -0) + (-inf, 1, 1e38, 0) | colour 255, 255, 255, 0.5 (zero) |
| `slt` | 1e30 < (inf, -inf, nan, -nan) | 1, 0, 1, 0 |
| `slt` | (inf, -inf, nan, -nan) < 1e30 | 0, 1, 0, 1 |
| `slt` | (inf, nan, nan, -nan) < (nan, inf, nan, nan) | 1, 0, 0, 1 |
| `lit` | x = -1, 0, -0 with y = 0.5 or 0, w = 2 | (1, 0, 0, 1) |
| `lg2` | 1e-40, 1e-39, 5e-39, 1.5e-38 (through `lg2 / 512 + 0.5`) | -infinity, -infinity, -infinity, -125.6 |
| `frc` then `lg2` | the same four values | 0, 0, 0 (stored), and the normal 1.5e-38 kept (frc of a denormal reads 0 or `lg2` reads it as 0) |
| `add` then `lg2` | (1e-40 + 1e-40, 1.1754944e-38 + -1e-38, 1e-40 + 0, 1.5e-38 + -1.4e-38) | 0 in all four lanes (stored 0) |
| `add`, `mul` | (1 + m 2^-23) + e, minus 1, times 2^23 | (2, 2, 2, 1): round to nearest, ties to even |

**Number format (device test).** `(1 + 2^-k) - 1` scaled by 2^k, k = 8..23: 1 in all lanes (0.749 through the bias form); k = 24..27: 0 (the constants round at upload). `(2^k + 1) - 2^k`, the `+ 1` added on the unit: 1 for k = 20..23, 0 for k = 24..31. `(1 + e)(1 - e) - 1` times `-2^2k`, e = 2^-k: 0 for k = 13..23, and the k = 24 lane 2^24 (clipped to 1.0). `2^100 x 2^100` gives infinity, `2^-100 x 2^-100` gives 0, `2^100 x 2^-100` gives 1, `2^70 x 2^70` gives infinity. Ramp of 512 colour values: section 2.6.

### 4.5 Precision (device test)

 Each program formed a result that is exactly 1 or 2 times a reference, subtracted the reference, multiplied the difference by 1024 and added 0.5, so the stored colour is 0.5 plus 1024 times the error. A colour of exactly 0.5 stores as 0.502 (128 of 255). One output step is 1/255 = 3.9e-3, which is an error of 3.8e-6 before the gain of 1024.

| Quantity | Stored result | Error |
|---|---|---|
| `rcp(3) · 3 − 1` | 0.498 | within one step |
| `rsq(2)² · 2 − 1` | 0.498 | within one step |
| `ex2(0.5)² − 2` | 0.498 | within one step |
| `exp(0.5).z² − 2` | 0.498 | within one step |
| `log(3).z − log2 3` | 0.502 | none visible |

Every result is within one step of exact, so each function is accurate to better than about 4e-6 (relative, on values between 1 and 2; roughly 18 bits). The four results that read one step low do not separate a rounding bias from a smaller error. With the storage rule of 2.6 a result of exactly 0.5 stores as 128 and anything from 0.496 up to but below 0.5 as 127, so the 0.498 readings are errors between -3.8e-6 and 0 (a result the function returned slightly low); none read above 0.5.


## 5. How programs reach the hardware

Programs, constants and per-stage descriptors are sent as packets through FIFO
window A (`VGP_StreamWords`, `mem:0x08228222`). The first word of each packet:

| First word | Payload | Sent by |
|---|---|---|
| `0x80000000 \| 1 << stage` | one range word for that stage | `VGP_UploadBuiltin` |
| `0x90000000 \| first << 16 \| last` | `2 · (last − first + 1)` instruction words into slots first..last | `VGP_UploadBuiltin`, compiled programs |
| `0xa0000000 \| first << 16 \| last` | `4 · (last − first + 1)` constant words (vec4 first..last) | `VGP_UploadConstants` |

Instruction memory has at least 119 slots (0–118 are used by the built-ins; the
compiled-program loader accepts up to 256 instructions).

**Range word** (one per piece, `mem:0x0843eb54 + 4·index`): the fields are in section 3.3.

An empty stage uses range word `0xffffff00`.

**Stage enable.** The 16-bit mask in the low half of the primitive header's
output word (GL context `+0x114`, `VGP_OutputSelection` `mem:0x08209f38`) is a
stage-enable mask: bit n runs stage n. The unlit fixed-function word
`0xf0020004` enables stage 2 only; the 2-D word `0xb00b0800` enables stage 11,
the pass-through piece; fog adds stages 3 and 14 (`0x400c`), lighting stage 10.
Bits 19:16 hold the lowest enabled stage.

So the hardware runs a program as an ordered list of up to 15 **stages**. Each
stage is a range of instruction slots with its own constant base and, for the
light stages, a repeat count; the OS changes the pipeline by sending a new range
word for a stage, without touching the others.

## 6. The fixed-function pipeline

The OS implements OpenGL ES 1.1 fixed-function vertex processing as 15 stages,
one built-in piece per stage. `VGP_SelectBuiltinStages` (`mem:0x082c11c4`) picks
the piece for each stage from GL state and returns a mask of the stages that
changed; `VGP_UploadProgram` then re-sends only those. Defaults are set when the
GL context is created (`mem:0x082cf4c4`).

| Stage | Slots | Pieces | Function | Choice |
|---|---|---|---|---|
| 0, 1 | – | none | unused | always empty |
| 2 | 0–7 | 8, 10, 13, 14, 22, 23, 25, 26 | position to clip space, colour, near/far clip distances | matrix palette (uses projection only, the CPU has already applied the palette) × display orientation (x/y swap) × colour array present |
| 3 | 8–12 | 27, 28 | eye-space position, fog distance | 27 = model-view transform; 28 = palette (position already in eye space) |
| 4 | 13–29 | 30–37 | point size and point-sprite corners | point-size array × distance attenuation × orientation |
| 5 | 30 | 39 | user clip plane distance | static |
| 6 | 31–42 | 40, 41 | normal transform, material set-up | colour material off / on with colour array |
| 7 | 51–53 | 46 | normalise the normal | static |
| 8 | 54–64 | 47, 48 | directional-light loop | material specular non-zero (47) or zero (48) |
| 9 | 65–98 | 49–54 | positional and spot light loop | specular × positional/spot light counts |
| 10 | 99–100 | 56, 57 | final colour | lit (56) or current colour (57) |
| 11 | 101–104 | 59 | pass-through of colour and texture coordinates | static |
| 12 | 105–109 | 60–65 | texture coordinate unit 0 | texture matrix identity or not, rectangle texture, point-sprite coordinate replace |
| 13 | 110–114 | 66–71 | texture coordinate unit 1 | same as stage 12 (piece = stage-12 piece + 6) |
| 14 | 115–118 | 72, 73, 74 | fog factor | GL_LINEAR, GL_EXP (default), GL_EXP2 |

The light stages loop: stage 8 runs once per enabled directional light and
stage 9 once per positional or spot light. Their repeat counts are the light
counts the OS keeps at GL context `+0x624` (directional), `+0x628` (positional)
and `+0x62c` (spot), computed at `mem:0x082c2638`; each pass reads its light's
seven constants through `a0`.

Piece 58 (`mov o0, v0; mov o1, v2.zyxw; mov o3, v3; mov o4, v4`) is a complete
pass-through program for vertices that are already in clip space, but the
selector never chooses it. Stage 11's piece 59 is the pass-through the OS's own
2-D draws run (their output word enables stage 11 alone); it scales the colour
by `c84.y` = 256/255.

**Compiled programs.** The container (magic `VGP `, version `0x0101`,
instructions from `+0x50`, then 16 output words and 28-byte records) is loaded
by `VGP_ProgramBinary` (`mem:0x08335ffc`). Its 16 output words are indexed by
stage and hold a semantic id per stage: 1 the 2-D pass-through, 2 the 3-D
draw, 3/4/5 fog (linear, exp, exp2, chosen by GL context `+0x32c`), 6 point
size. The records are typed: 2–7 bind the position, normal, colour, texture
coordinate n and generic attribute n inputs; 10–60 bind GL state to constant
registers; 61, 62 and 63 are environment parameters, local parameters and
literal vectors. Input registers `v0`–`v7` are free for compiled programs; the
input layout word is built from the position, colour and texture-coordinate
records. No compiled program exists in any of the images or in the resource
volume (searched for the magic in any byte order and for instruction tables),
so the 54 built-in pieces are all the VGP code there is.

**Flow control.** None is seen (GPU-Q02): the only repetition is the stage's loop
count (stages 8 and 9), which re-runs the stage body with the temporaries kept (device test, 3.3). Of the twelve opcodes that write nothing, none ends the program, skips instructions or gates them on a comparison (4.3, 0x00). The count field is 4 bits and is not masked by the
upload code, so a count above 16 would run into the constant-base field. The
8-bit first/last slot fields and the loader's limit suggest 256 instruction
slots (inferred).

## 7. Constant memory map

Written by `VGP_UploadFixedConstants` (`mem:0x082c27dc`) through `VGP_UploadConstants`.
The OS keeps a dirty bit per group in GL context `+0x14fc` and uploads only
changed groups.

| vec4 | Contents |
|---|---|
| 0–3 | model-view-projection matrix rows |
| 4–7 | projection matrix rows |
| 8–11 | model-view matrix rows |
| 12–14 | normal matrix rows |
| 15 | current colour × 256/255 |
| 16, 17 | near and far clip planes `(0,0,1,1)`, `(0,0,−1,1)` |
| 18, 19 | colour-material selection |
| 20 | scene ambient |
| 22–26 | material ambient, diffuse, specular, emission, shininess |
| 27 + 7n … 33 + 7n | light n, n = 0–7 (27–82): half-vector or position, direction, ambient, diffuse, specular, spot (exponent, cutoff, on), attenuation |
| 83 | `(0, 0, 1, 0)` |
| 84 | `(7, 256/255, 7, 7)`: light-record stride and colour scale |
| 85–87 | texture matrix, unit 0 (rows 0, 1, 3) |
| 88–90 | texture matrix, unit 1 |
| 91 | fog: end, 1/(end − start), density · log2 e, density · √(log2 e) |
| 92 | normal decode scale and bias for the normal array type |
| 93–98 | user clip planes 0–5 |
| 99 | point distance attenuation (a, b, c) |
| 100 | point size, minimum, maximum |
| 101 | viewport scale |
| 102 | zero |

The light records are filled in list order (directional lights first, then
positional and spot), so the loop's address register steps through them.

## 8. Worked examples

Listings use the decoding above; constant indices are absolute.

Stage 2, piece 13 (default: no colour array):

```
  0: dp4  r3.x, v0, c0        ; clip position = MVP · position
  1: dp4  r3.y, v0, c1
  2: dp4  r3.z, v0, c2
  3: dp4  r3.w, v0, c3
  4: mov  o1, c15.zyxw        ; colour = current colour
  5: mov  o0, r3
  6: dp4  o5.x, r3, c16       ; near-plane distance
  7: dp4  o5.y, r3, c17       ; far-plane distance
```

Stage 8, piece 47 (one directional light per pass):

```
 54: add  r12, r12, c84             ; advance the light address by 7
 55: dp3  r6.x, r1, c[a0+0x1c]      ; N · L
 56: dp3  r6.y, r1, c[a0+0x1b]      ; N · H
 57: mov  r6.w, c26.x               ; shininess
 58: mul  r5, r11, c[a0+0x1e]       ; diffuse material · light diffuse
 59: mad  r2, r10, c[a0+0x1d], r2   ; + ambient
 60: lit  r6, r6
 61: mad  r2, r6.y, r5, r2          ; + diffuse term
 62: mul  r5, r13, c[a0+0x1f]       ; specular material · light specular
 63: arl  a0, r12
 64: mad  r2, r6.z, r5, r2          ; + specular term
```

Stage 14, piece 72 (GL_LINEAR fog):

```
115: add  r5, c91.x, -r9            ; end − |z|
116: mul  o2.w, c91.y, r5           ; × 1/(end − start)
```


## 9. Open questions

Each question is described where it arises; this list points back to those
places. Identifiers are shared with the other GPU pages.

| ID | Question | Where |
|---|---|---|
| GPU-Q01 | What, if anything, do opcodes `0x00` and `0x15`..`0x1f` do besides not writing a register? Answered (device test): nothing that was observable. For each of the twelve codes the program continued to its end, no later instruction was skipped or gated (operands with `s0 < s1` and `s0 > s1`), `a0`, `o0`, a constant (`c13`) and the neighbouring register (`r5` after a destination `r4`) were unchanged, and 101 GPU registers read after each frame did not change. Open: an effect that depends on other operand values or write masks. | 4.3 (entries 0x00, 0x15..0x1f), 4.4 |
| GPU-Q02 | Is there any flow control (branch, call, end-of-program, loop)? What does range-word field 19:16 do to the hardware? Answered: no instruction does (GPU-Q01); the loop field N runs the stage body N + 1 times with the temporaries kept (N = 0, 1, 3 gave 1, 2, 4 passes of an accumulating add). Open: whether `a0` is kept between passes and the largest field value. | 3.3, 6 |
| GPU-Q03 | Why does a read of `a0` one or two instructions after `arl` stop the vertex processor, while three or more later works? Answered: distance 1 and 2 stall for the temporary and the constant source in stage 2 and in stage 9, distance 3, 4 and 5 work for both (stage 2; 3 and 5 in stage 9), unrelated instructions between do not matter, the sum `a0` + index reads the constant modulo 128 up to 190 (`a0` = 129, 140, 160, 180, 185, 190 gave `c1`, `c12`, `c32`, `c52`, `c57`, `c62`) and reads zero for 195, 199, 200, 255, 256 and negative sums. Open: the cause, the exact upper limit of the index sum (191..194), the register state after a stall; recovery is GPU-Q33. | 2.3, 4.3 (0x12) |
| GPU-Q04 | What does `c[a0 + 0]` return with `a0` = -1? Answered: zero, with the vertex drawn (0.251 through `0.5 x + 0.25`). | 2.3 |
| GPU-Q05 | `r14`: does it store? Answered: no, it reads 0 after a write, the primitive is drawn (0.251 through `0.5 x + 0.25`, as for `r15`). | 2.1 |
| GPU-Q06 | Word 1 bit 13: is it bit 5 of the constant index? Answered: yes (`c32` was read). Does a constant that was never written read as 0? Answered: yes, and a written constant persists between frames (2.4). | 2.4, 3.2 |
| GPU-Q07 | What does source bank 3 name? Answered: a fixed vector (0.75, -0.75, 0.5, w >= 1), independent of the constant base, `c0`, the stage and the index; the negate bit applies (2.5). | 2.5 |
| GPU-Q08 | What is range-word field 31:24? Partly answered: no effect on reads of constants up to c100 or on the result for any of eight values; not a bound. The function (if any) stays open. | 3.3 |
| GPU-Q09 | Inputs and outputs: the content of an input the CPU did not send (answered: zero in all four lanes; a three-word input has w = 1; `v6` behaves like the others), the effect of outputs `o2`..`o5` (answered for the colour and for the unit-0 texture coordinate, which is `o3`; fog with factors other than 1, `o4` with a second texture unit and clip distances in `o5` were not exercised). | 2.1 |
| GPU-Q10 | Operand-domain behaviour. Answered in the opcode entries and 2.6 (0, negative, infinite and nan operands of `rcp`, `rsq`, `lg2`, `log`; large and small `exp`/`ex2`; `lit` with `y` = 0, `w` = 0, large `w` and `x` <= 0; `frc` of large values; `sge` on equal lanes; `min`/`max`/`slt` order, with a nan told apart from an infinity and a negative nan below `-inf`). `0 x inf` and `inf x 0` were compared with `+inf` and `-inf` and read as a positive nan, `-0 x inf` and `0 x -inf` as a negative nan or `-inf`. Open: `inf - inf`, and whether the negative cases are a negative nan or `-inf`. | 4.3 |
| GPU-Q11 | Number format. Answered: single precision, 24-bit significand, exponent range of a single (overflow to infinity from 2^128, results below 2^-126 read as 0), `mad` not fused with a rounded-to-nearest product, an add rounds to nearest with ties to even, an add flushes a denormal result, `lg2` reads a denormal operand as zero (2.6); a denormal constant times 2^100 and two denormals added (normal results) both read 0, so an add does not use a denormal operand as itself in every pairing. Open: which operand form (constant, temporary, any) reads as zero, and the other opcodes. | 2.6 |
| GPU-Q12 | The conversion of a colour output to 8 bits. Answered: `v = floor(256 c)`, byte `v` up to 128 and `v - 1` above (2.6). | 2.6 |
| GPU-Q13 | Timing and capacity. Answered: all 256 slots are usable (3.3); a chain of dependent adds takes about 0.108 us per instruction in a one-quad frame (2.7). Open: frames of 2 or more identical quads never complete in the form tested; the colour of chains of 16 to 125 adds into an unwritten temporary is a constant 3 times the expected excess, so the 125- and 250-add chains clamp (cause of the factor open); the most instructions in one stage; issue rate and latency. | 2.7, 3.3 |

## 10. Finding ledger


| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| 54 built-in pieces, 468 two-word instructions, fixed slots | tables `osos mem:0x0843ec94`, `0x0843eb54` | observed | all 75 entries | — |
| Range word = first \| last<<8 \| loop<<16 \| base<<20 \| ?<<24 | `0x0843eb54`, `VGP_UploadBuiltin` `0x082d5fe4` | observed (first/last, loop); consistent (base) | all 54 pieces | bits 31:24 |
| Word-0 field layout (opcode, negation, three swizzles) | all 468 instructions | consistent | built-ins only | flow-control encodings |
| Word-1 layout (indices, banks, mask, destination) | all 468 instructions | consistent | built-ins only | unseen banks/indices |
| One constant per instruction, shared high bits, `a0`-relative bit 15 | all 468 instructions; constant flush `0x082c27dc` | consistent | built-ins only | — |
| Constant addresses match the OS constant layout after adding the piece base | `0x082c27dc`, `0x081f744c` callers | consistent | every constant reference in the built-ins | registers above 102 |
| 15 opcodes and their meanings | built-in pieces in their GL roles | consistent; `sge` also device test | 468 instructions | `arl` pipeline hazard |
| `mov`, `add` (both negation bits), `mul`, `mad`, `dp3`, `dp4`, `min`, `max`, `sge`, `rcp`, `rsq`, `ex2`, `lit`, `dst`, source swizzles, write masks and temporaries behave as modelled (21 of 22 programs) | colour read back from the frame buffer for each program, 72 pixels each | device test | one unit, constants as listed, 32 x 16 target | operations on inputs outside [0, 1]; precision |
| Scalar operations with an identity swizzle read the w lane and fill all four lanes | `rcp` of `c3` with identity swizzle: 0.502; with `.x`: 0.251 | device test | `rcp` identity and `.x` forms; `rsq`, `ex2` replicate | other swizzles of scalar sources |
| `arl a0, c7` then `mov o1, c[a0+0]` stops the vertex processor: geometry done never appeared in 200 ms, status 0 | two attempts | device test | the constant-source form | cause |
| The OS form `arl a0, r12`: `a0` read three instructions later works (`c3` read), read by the next instruction or two later stops the vertex processor; with no read of `a0` it completes | single-case tests, calibration first | device test | reads at distance 1, 2, 3 and none | distances above 3; the cause of the stall |
| Constant base 0x10, two swizzles of one constant, `c127`, slots 200..201 and a write to `o6` behave as modelled (`o6` ignored) | single-case tests | device test | one unit | — |
| `slt` (`0x0b`): per lane `s0 < s1`; equal lanes give 0; swapping the operands inverts the result | operands (0.2, 0.2, 0.6, 0.6) vs (0.2, 0.4, 0.6, 0.8) gave 0 1 0 1; swapped operands gave 0 1 0 0 | device test | those operands | NaN and infinite operands |
| `exp` (`0x0d`) reads lane w and gives (2^floor x, x − floor x, 2^x, 1) | x = 1.5: 0.502 0.125 0.706 0.251 after × 0.25; identity swizzle with w = 0.125: 0.251 0.031 0.271 0.251 | device test | x = 1.5, 0.125 | negative x, large x |
| `log` (`0x0e`) reads lane w and gives (floor log2\|x\|, \|x\| / 2^floor, log2\|x\|, 1) | x = 3: 0.251 0.376 0.396 0.251 after × 0.25; x = −0.25: 0 0.749 0 0.749 after × 0.25 + 0.5 | device test | x = 3, −0.25 | x = 0 |
| `frc` (`0x11`) is x − floor x per lane, for negative inputs and a negated source | (1.25, 2.5, −0.25, 3.75) gave 0.25 0.5 0.75 0.75; the negated source gave 0.75 0.5 0.25 0.25 | device test | those operands | large magnitudes |
| `lg2` (`0x14`) is scalar log2 of lane w in every lane, not a floor | 3.75 gave 0.737 (about 1.9) and 1.25 gave 0.537 (about 0.3) after × 0.125 + 0.5; 0.8 gave a clamped 0 | device test | w = 3.75, 1.25, 0.8 | zero and negative operands |
| Scalar operations read lane w with the identity swizzle (`rcp` of w = 2 gave 0.125; `exp` used w = 0.125) | single-case tests | device test | `rcp`, `exp`, `lg2` identity swizzles | — |
| `0x00` and `0x15`..`0x1f` write neither an output nor a temporary, and have no other observable effect: no flow, `o0`, `a0`, constant, neighbouring-register or GPU-register effect | `o1` stayed 0.502; a temporary preset to 0.5 stayed 0.502; 84 further programs (7 per code) left every observation unchanged; 101 registers identical after every frame | device test | 12 codes, one operand set per test | effects that depend on other operands or masks |
| `arl` sets `a0` to the floor of a source lane: 2.7 gives 2, −0.6 gives −1, (1, 5, 2, 3) gives 1 | relative reads picked `c22`, `c23`, `c21` | device test | three values | other magnitudes |
| The `arl` source swizzle selects the lane (`r12.y` of (1, 5, 2, 3) gives 5) | relative read picked `c25` | device test | one swizzle | — |
| Of two `arl` in a row the second wins; a read of `a0` 4 instructions after `arl` works | `c21`; `c3` | device test | one program each | distances above 4 |
| The constant index wraps at 128: `a0` = 3 plus field 127 reads `c2`; an upload to index 130 overwrites `c2` | `c2` colour (0.098 0.298 0.051 0.596); direct read of `c2` gave 0.698 | device test | one unit | the stop at 128 for the other banks |
| `a0` = −1 through `c[a0]` read zero with the vertex drawn (0.251 through the bias); `a0` = 129, 140, 160, 180 read `c1`, `c12`, `c32`, `c52`; `a0` = 185 and 190 read `c57` and `c62`; `a0` = 195, 199, 200, 255, 256, −100 and −129 gave an all-zero frame although the wrap targets held a colour; 100, 127 and 128 read `c100`, `c127`, `c0` | single-case tests | device test | those values, offset 0 | the limit between 191 and 194; colour 0 or no draw for the all-zero frames |
| `arl`: distance 1 and 2 stall (temporary and constant source, stage 2 and stage 9); distance 3, 4, 5 work for both sources, and 3 and 5 also in stage 9, with unrelated instructions or writes of the source register and `o1` between | 8 stalled and 10 completed single-case frames | device test | stage 2 distances 1..5; stage 9 distances 1, 2, 3, 5 | cause |
| `r13` holds a value; `r14` and `r15` read 0 after a write and the primitive is drawn | `r13` 0.200 0.400 0.596 0.796; the `r15` x and y lanes 0 with the other lanes at their preset 0.502; `r14` 0.251 through the bias | device test | those registers | — |
| Bank 3 returns (0.749, 0, 0.502, 1) for indices 0, 1, 2 and 15; the swizzle applies (`.wzyx` gives 1 0.502 0 0.749); the vector is the same with constant base 0x10, with `c0` changed and in stage 9; the negate bit applies (negated and biased: 0 0.624 0 0), so the vector is (0.75, −0.75, 0.5, w ≥ 1) | single-case tests | device test | four indices (index 0 for the later tests), one swizzle | exact w |
| Word 0 bit 7 negates source 2 (`mad` c0·c1 + c2 became c0·c1 − c2 = 0 0 0.4 0.2); no effect on `mov` | single-case tests | device test | `mad`, `mov` | other opcodes |
| Word 1 bit 31 is ignored; word 1 bit 13 is bit 5 of the constant index (`c32` was read) | `mov o1, c0` with bit 31; `mov r4, c0` with bit 13 and `c32` = (0.7, 0.7, 0.7, 1): 0.596 through the bias | device test | one instruction each | — |
| Accuracy of `rcp`, `rsq`, `ex2`, `exp` (z lane) and `log` (z lane) at 3, 2, 0.5, 0.5 and 3: within one output step (3.8e-6 after a gain of 1024) | stored 0.498 0.498 0.498 0.498 0.502 against 0.5 | device test | five operands | other operands, bias direction |
| Packets `0x8…`, `0x9…`, `0xa…` | `0x082d5fe4`, `0x081f744c` | observed | built-in and constant upload paths | compiled-program extras |
| Stage choice from GL state | `VGP_SelectBuiltinStages` `0x082c11c4`, defaults `0x082cf4c4` | observed | selector and context init | ARM-mode writers not searched |
| Light loop counts | `0x082c2638`, `0x082d5fe4` | observed | count routine and upload | hardware loop limit |
| Piece 58 is a clip-space pass-through never chosen | `0x0843fe3c`, selector `0x082c11c4` | observed | selector | whether the hardware accepts it alone |
| The header's 16-bit output mask enables stages | `VGP_OutputSelection` `osos mem:0x08209f38`, output words of the compiled container | observed | built-in and compiled paths | — |
| No other vertex programs in any image or resource file | magic and instruction-table searches | observed (bounded) | all images, the resource volume | — |
| Compiled-container records and output ids | `VGP_ProgramBinary` `osos mem:0x08335ffc` | observed; executed | loader and binding code | GL meaning of record types 20–31 |
| Per-opcode built-in counts (mov 62, add 54, mad 25, mul 102, rcp 12, rsq 18, dp3 46, dp4 87, min 8, max 20, sge 4, lit 8, dst 10, arl 10, ex2 2; total 468; none for 0x00, 0x0b, 0x0d, 0x0e, 0x11, 0x14, 0x15..0x1f) | all 54 pieces from `osos mem:0x0843f068` | observed | the 54 pieces | — |
| In the light-loop pieces the first read of `a0` after the `arl` is 3 instructions later (4 in piece 48), counting the wrap to the stage start | pieces 47..54 | observed | the 8 pieces with a relative read | pieces 40, 41 (`a0` read by a later stage) |
| `arl`'s destination field (`r1`) is not stored: the normal in `r1` is read after the `arl` in the next loop pass | piece 47 slots 55 and 63 | inferred | piece 47 | not run on the unit |
| The stage-11 pass-through reads `v2` (colour) and `v3` (texture coordinates) correctly | 2-D fill (768 of 768 pixels `0xffcc6633`) and the textured quad | device test | one program | other inputs |
| Source bank 3 reads (0.749, 0, 0.502, 1) as a colour: (0.75, −0.75, 0.5, ≥ 1) | 8-bit values `0xbf 0x00 0x80 0xff`; negated `0x00 0x9f 0x00 0x00` | device test | four indices, one swizzle | exact w |
| Colour output byte = `v` for `v` = floor(256 c) up to 128 and `v − 1` above; nan stores as 255 | 512 ramp values matched exactly (k/255 and (k+0.5)/255, k = 0..255), 0.596 and 0.796 for 0.6 and 0.8, 0.251 for 0.25 | device test | one unit | — |
| A constant that was never written reads 0 and a written one persists across frames; the constant base applies to every constant source | `c60`, `c90`: 0.251 through the bias; the same `c60` read again with no upload: 0.647 0.545 0.451 0.349; base 0x10 program read unwritten constants | device test | `c60`, `c90`, base 0x10 | — |
| An input the layout does not name reads (0, 0, 0, 0); a three-word input has w = 1 | `v1`, `v3`..`v7`: 0.251 unsent; 0.400 0.545 0.698 0.749 sent | device test | six inputs | two-word and packed inputs of unusual positions |
| `o2`, `o3`, `o4`, `o5` do not alter the colour (fog bits clear or set, factor 1); `o3` carries the unit-0 texture coordinate (sampled texel changed; `o2`, `o4`, `o5` as no write) | colour 0.200 0.400 0.596 0.796 in all eight cases; textured 0 0.224 0.333 0.796 for `o3` against 0 0.024 0.035 0.796 | device test | one 32-bit texture, one coordinate | fog factors other than 1, unit 1, clip distances |
| Range-word bits 31:24 have no effect on the programs tried and do not bound the readable constants | eight values with `c0`; `c53`, `c100` with 0, 3, 6 | device test | those values | any function (GPU-Q08) |
| All 256 instruction slots run: a one-instruction program at first slot 0, 100, 200, 253, 254, 255 (and range 255..256) | colour of `c0` each time | device test | six placements | a stage of many instructions |
| The range-word loop field N runs the stage body N + 1 times with temporaries kept | `add r4, r4, c` (c = 0.1), `mov o1, r4`: 0.098 (N = 0), 0.2 (N = 1), 0.4 (N = 3) | device test | N = 0, 1, 3 | `a0` across passes; larger N |
| Single-precision registers: 24-bit significand, exponent limit 2^127 / 2^-126 with overflow to infinity and results below the normal range read as 0; `mad` is not fused and rounds the product to nearest; an add rounds to nearest, ties to even; a denormal result reads 0; `lg2` reads a denormal operand as zero; a denormal constant times 2^100 and two denormals added read 0 | adder and product tests of 2.6; rounding pattern (2, 2, 2, 1) of four operand sets; denormal sets of 4.4 | device test | k = 8..31, the exponent cases listed, four rounding operand sets, four denormal operand sets | which denormal operand forms read as zero in `add` and `mul`; other opcodes |
| Special values: `rcp(±0)` = ±inf, `rsq` and `lg2` use the absolute value (`rsq(±0)` = +inf, `lg2(0)` = −inf), `rcp` and `rsq` of infinity = 0, `ex2` exact from −126 to 127, `exp`/`log` as listed, `log` y lane from the mantissa bits (nan 1.5), `lit` 0^0 = 0 and for x <= 0 the third lane is 0, `frc` as `x − floor x` in single precision | operand-domain programs of 4.4 | device test | the operand sets listed | nan against infinity in arithmetic results |
| `slt`, `sge`, `min`, `max` order values as sign-magnitude numbers: −0 < +0, nan above +inf, negative nan below −inf (a nan is told apart from an infinity); `sge` is the exact complement of `slt` | the 4-lane operand sets of 4.4 | device test | those operands | — |
| Geometry-done wait of one-quad frames is at most 1 us for short programs (100 frames, no long wait) and grows by about 0.108 us per dependent `add` (125 adds 13 to 14 us, 250 adds 27 to 29 us in most of 64 frames each, with occasional waits of 41 to 460 us); frames of 2 to 24 identical quads with 8..250 adds do not complete | the repeated frames of each length; 6 stalled quad counts and 16 stalled 24-quad frames | device test | one program for the repeats | cause of the multi-quad stall; the colour of the 125- and 250-add chains (255 against an exact 0.5) |
| Every opcode 0x00..0x1f executes without a fault; 12 of them write no register and have no other observable effect | 24 programs for 0x00 and 0x15..0x1f (output and temporary destination) and 84 further | device test | one operand set | — |
