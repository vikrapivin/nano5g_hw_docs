# Chapter 5 — VGP Lite instruction encoding

<a id="instruction-encoding"></a>

The instruction set is not published; this chapter rests on the 468 built-in instructions of the iPod OS image `osos`,
the code that selects and uploads them, the constant layout the OS writes, and short vertex programs run on the unit.
The per-opcode entries are in [chapter 6](06-opcode-reference.md).

## 5.1 Machine model

The vertex processor runs one program per vertex (G-92). A program is a list of two-word instructions held in
instruction slots and grouped into stages (section 5.3). All data are 4-lane vectors (x, y, z, w) in IEEE single
precision (section 5.8). Every vertex the CPU writes into window A (`0x3b800000`) is run through the loaded program;
the outputs (clip-space position, colours, texture coordinates, fog, clip distances) go to the tile accelerator
(G-97). The OS carries 54 built-in programs for fixed slots (468 two-word instructions summed over all built-in programs; the
alternative built-in programs of one stage share slots), 16 stages of which it uses 2 to 14, and constants up to `c102` (observed, `osos mem:0x0843ec94`, `0x0843eb54`, G-92).

### 5.1.1 Register files

| File | Names | Count | Access | Initial value | Notes |
|---|---|---:|---|---|---|
| Inputs | `v0`..`v7` | 8 | read | the vertex words the CPU sent | `v0` position, `v2` packed colour, `v3` texture coordinates verified by the stage-11 pass-through (device, G-120); `v1`, `v4`..`v7` observed in the built-in programs (G-94). An input the layout word does not name reads (0, 0, 0, 0) in all four lanes (`v1`, `v3`..`v7`, device, G-113). An input sent as three values arrives as (a, b, c, 1): w reads 1 (`v1`, `v3`..`v7` tested with a three-word attribute in its own nibble of the layout word, including `v6`, which no built-in uses; device, G-113). |
| Constants | `c0`..`c127` | 128 vec4 | read-only to the program, written by the CPU through packets | a never-written constant reads (0, 0, 0, 0) (`c60`, `c90`; device); a written constant keeps its value in later frames until written again (device) | the index wraps at 128 (section 5.1.3); the built-in programs use `c0`..`c102` (G-92, G-108, G-109) |
| Temporaries | `r0`..`r13` | 14 | read/write | not initialised; the content before the first write is open | `r13` holds a value (device, G-110). A temporary is not clamped: values above 1 and below 0 are kept (device). |
| Temporary | `r14` | 1 | write ignored, reads 0 | 0 | The primitive was drawn: `mov r14, c0`, `mov r4, r14`, `mov o1` through `0.5 x + 0.25` gave 0.251 in every lane, the biased zero (a lost primitive would give 0). The earlier all-zero frame of `mov o1, r14` was a drawn zero colour (device, G-110). |
| Temporary | `r15` | 1 | write ignored, reads 0 | 0 | The primitive was drawn: writing only lanes x and y of `r15` and copying them to a preset output left the other lanes at the preset and set the copied lanes to 0 (device, G-110). |
| Outputs | `o0`..`o5` | 6 | write-only | | `o0` position and `o1` colour used by the tests; `o2`..`o5` used by the built-in programs. A write to `o6` is ignored (device, G-110). A program that wrote `o1 = c0` and one of `o2`..`o5` = `c1` (0.5, 0.25, 0.75, 1) drew the colour of `c0` unchanged, with fog bits 23 and 24 of state word 0 clear or set (device, G-91). With a 32-bit texture on unit 0 and the coordinate `v3` = (0.5, 0.5) written to one output, only `o3` changed the sampled texel (bytes (0, 57, 85, 203) against (0, 6, 9, 203) with no coordinate written; `o2`, `o4`, `o5` gave the latter): `o3` carries the coordinate of unit 0 (device, G-91). Open (GPU-Q09): fog (only `o2.w` = 1, the no-fog value, was tried), `o4` for unit 1 and `o5` for clip distances with other values. |
| Address register | `a0` | 1 integer | written by `arl` only | 0 assumed; not measured | section 5.1.3 |
| Bank 3 | any index | | read-only fixed vector | | section 5.1.4 |

### 5.1.2 Roles in the fixed-function pipeline

Observed from use in the built-in programs; the meaning is inferred from the GL semantics of each built-in program (G-94).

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
| `r9` | fog distance, absolute eye z |
| `r12` | running light-record address (loaded into `a0`) |

The input layout word built by the OS (`osos mem:0x081ffa68`) gives the format of the attributes the CPU sends: one
nibble per input register, `3` = position (3 values), `5` = packed 4-byte colour, `2` = 2-value texture coordinate;
in the fixed-function path position is register 0, colour 2 and texture coordinate 3 (observed, G-45, G-94).

### 5.1.3 The address register `a0`

| Rule | Evidence |
|---|---|
| `arl a0, s` sets `a0 = floor(lane)` of one source lane. The identity swizzle selects lane x; a swizzle that repeats one lane (`.y`) selects that lane. 2.7 gives 2, -0.6 gives -1, (1, 5, 2, 3) gives 1, `.y` of it gives 5. | device, G-106 |
| Truncation and rounding are excluded: -0.6 read the constant one below the truncated one, 2.7 read the constant one below the rounded one. | device, G-106 |
| `a0` is added to the constant index of a source that has word 1 bit 15 set, after the constant base. The sum wraps at 128. | consistent with the built-in programs; device (wrap), G-94, G-108 |
| A read of `a0` 3 or more instructions after the `arl` returns the new value; a read 1 or 2 instructions after it stops the vertex processor (frame stalled); an `arl` with no later read completes. The distances, sources and stages tried are in the hazard table, [chapter 6](06-opcode-reference.md) section 6.4. | device, G-107 |
| With two `arl` in a row, the second wins. | device, G-106 |
| The light loops of the built-in programs place the first relative read 3 or 4 instructions after the `arl` (chapter 6 section 6.4). | observed, G-100 |
| `a0` keeps its value across stages: the normal-transform built-in programs 40 and 41 contain an `arl` and no relative read, and the first pass of the light stage reads `a0` before any `arl` of its own. | observed; the carry-over is inferred (G-100) |
| `a0` = 100, 127 and 128 with `c[a0+0]` read `c100`, `c127` and `c0` (128 wraps to 0); `a0` = 129, 140, 160 and 180 read `c1`, `c12`, `c32` and `c52`, so the sum wraps modulo 128 up to at least 180; `a0` = 185 and 190 read `c57` and `c62` (G-134). `a0` = 195, 199, 200, 255, 256, -100 and -129 gave an all-zero frame although the constants at the wrapped indices (`c71`, `c72`, `c127`, `c0`, `c28`, `c127`) held a distinct colour: an index sum of 195 or more, or below 0, does not wrap to the constant the 7-bit index would name; the limit lies between 191 and 195 (191 to 194 not run). A frame with nothing drawn and a frame drawn with a zero colour look the same for these programs, so "read returns zero" and "vertex lost" are not separated, except for -1 (next row). | device, G-108, G-134 |
| `a0` = -1 with `c[a0+0]` read through `0.5 x + 0.25` gave 0.251 in every lane: the read returned zero and the vertex was drawn (not a wrap to `c127`, which held a distinct colour, and not a lost vertex). | device, G-108 |
| Open (GPU-Q03): why distance 1 and 2 stop the processor, the exact upper limit of the index sum (191..195), and what the stalled processor leaves in its registers. Recovery after a stall is separate (GPU-Q33; G-65). | open |

### 5.1.4 Constant file

The file has 128 vectors. Constants are written with `0xa0000000`-class packets (section 5.4); a packet whose first
index is above 127 wraps modulo 128 (an upload to index 130 overwrote `c2`; device, G-108). A read adds the built-in program's
constant base and, for relative sources, `a0`; the sum wraps at 128 (`a0` = 3 with field 127 read `c2`; sums from 0 to
180 were read; device, G-108). A never-written constant reads (0, 0, 0, 0): `c60` and `c90`, read through
`0.5 x + 0.25`, gave 0.25 in every lane, a colour that separates a read of zero from a lost primitive (device, G-109).
A constant written in one frame was read again in the next frame without a new upload (`c60` = (0.8, 0.6, 0.4, 0.2)
gave (0.65, 0.55, 0.45, 0.35) through the same bias; device, G-109). The constant base is added to every constant
source, including those that hold scale constants: a program with base `0x10` that read `c44`, `c6` and `c11` read the
constants 60, 22 and 27, which were never written, and drew all zero (device, G-109).

### 5.1.5 Bank 3

A source with bank 3 returned the same vector for index 0, 1, 2 and 15: (0.749, 0.000, 0.502, 1.000) as an 8-bit
colour, that is (191, 0, 128, 255) over 255. The source swizzle applies (`.wzyx` returned (1.000, 0.502, 0.000,
0.749)). Bank 3 never occurs in the built-in programs. The vector does not change with the constant base (`0x10` with `c16`
written), with a new value in `c0` (0.9 in all lanes) or with the stage that runs the instruction (stage 2 and stage 9):
it is a fixed value (device, G-111). The negate bit applies: bank 3 index 0 negated and passed through `0.5 x + 0.25`
gave (0, 0.624, 0, 0). From the two results the vector is (0.75, -0.75, 0.5, w) with w at least 1: the y lane read 0
in the plain read because a negative colour is clamped, and gives +0.75 when negated (0.75 x 0.5 + 0.25 = 0.625); x and
z negated land at or below 0, and a w of 1 or more negated lands below 0. The exact w above 1 and the low digits of
the y lane are not separated (the 8-bit steps are 1/255). Index 0 was used for the later tests; indices 1, 2 and 15
gave the plain vector in the earlier tests (device, G-111).

## 5.2 The two-word instruction

An instruction is two little-endian 32-bit words, `w0` then `w1` (observed in all 468 built-in programs, G-94).

### 5.2.1 Word 0

| Bits | Field | Evidence |
|---|---|---|
| 4:0 | opcode (chapter 6) | consistent with all built-in programs (G-94) |
| 5 | negate source 0 | consistent |
| 6 | negate source 1 | consistent |
| 7 | negate source 2 | device (clear in all 468 built-in programs; no effect on a one-source `mov`; G-112) |
| 15:8 | source 0 swizzle | consistent |
| 23:16 | source 1 swizzle | consistent |
| 31:24 | source 2 swizzle | consistent |

A swizzle byte holds four 2-bit lane selectors, x first in the low bits: `0xe4` = `.xyzw` (identity), `0x00` =
`.xxxx`, `0x55` = `.yyyy`, `0xaa` = `.zzzz`, `0xff` = `.wwww`, `0xc6` = `.zyxw`, `0xe1` = `.yxzw`. Swizzle bytes of
sources an opcode does not use are `0xe4` in all built-in programs. The negation applies after the swizzle (G-94).

### 5.2.2 Word 1

| Bits | Field | Evidence |
|---|---|---|
| 3:0 | source 0 index (low 4 bits when the bank is constant) | consistent |
| 7:4 | source 1 index | consistent |
| 11:8 | source 2 index | consistent |
| 14:12 | bits 6:4 of the constant index; bit 13 (index bit 5, value 32) is clear in all built-in programs | consistent; device: `mov r4, c0` with bit 13 set and `c32` = (0.7, 0.7, 0.7, 1) uploaded gave 0.596 0.596 0.596 0.749 through `0.5 x + 0.25`, the value of `c32` (`c0` would give 0.35 in the first three lanes): bit 13 is bit 5 of the constant index (G-112) |
| 15 | constant index is relative to `a0` | consistent |
| 17:16 | source 0 bank | consistent |
| 19:18 | source 1 bank | consistent |
| 21:20 | source 2 bank | consistent |
| 25:22 | write mask: bit 22 = x, 23 = y, 24 = z, 25 = w | observed |
| 29:26 | destination index | consistent |
| 30 | destination bank: 0 = output `o`, 1 = temporary `r` | consistent |
| 31 | ignored | device (`mov o1, c0` with it set left the colour unchanged; clear in all built-in programs; G-112) |

Source banks: `0` = input `v`, `1` = constant `c`, `2` = temporary `r`, `3` = fixed vector (section 5.1.5; never in the
built-in programs). A destination index above 5 in the output bank is ignored (`o6`), and 14 and 15 in the temporary bank do not
store (section 5.1.1; G-110).

The constant is addressed by a 7-bit index: the 4-bit source index plus bits 14:12 as bits 6:4. The two sets of bits
are shared: they extend whichever source reads bank 1.

**One constant per instruction.** Bits 14:12 and 15 are shared: they are never set in an instruction without a
constant source, and no instruction reads two different constants (the two instructions with two constant operands read
the same one, possibly with different swizzles; a program that read one constant twice with two swizzles ran correctly
on the device). The 7-bit index is relative to the stage's constant base (section 5.3); with bit 15 set the address
register is added as well. The sum wraps at 128 (device): with `a0` = 3 and the field 127, a relative read returned
`c2`. With these rules every constant address in the 54 built-in programs lands on the register the OS uploads for that purpose
(section 5.7; G-94, G-95, G-108).

Write mask and swizzle are confirmed by the position transform, whose four `dp4` instructions write x, y, z and w in
turn with the four matrix rows (observed, G-94).

### 5.2.3 Field summary

| Field | Where | Width | Values |
|---|---|---:|---|
| opcode | w0 [4:0] | 5 | 0x00..0x1f, all executed without fault (device, G-103) |
| negate s0, s1, s2 | w0 [5], [6], [7] | 1 each | s2 negate by device test |
| swizzle s0, s1, s2 | w0 [15:8], [23:16], [31:24] | 8 each | 4 lane selectors |
| source index | w1 [3:0], [7:4], [11:8] | 4 each | 0..15 (constants extended to 7 bits) |
| constant index high bits | w1 [14:12] | 3 | index bits 6:4 |
| relative to `a0` | w1 [15] | 1 | |
| source bank | w1 [17:16], [19:18], [21:20] | 2 each | 0 v, 1 c, 2 r, 3 fixed vector |
| write mask | w1 [25:22] | 4 | x y z w |
| destination index | w1 [29:26] | 4 | 0..15 |
| destination bank | w1 [30] | 1 | 0 o, 1 r |
| ignored | w1 [31] | 1 | device (G-112) |

## 5.3 Program slots, range word and constant base

Instruction memory is addressed by an 8-bit slot number; one slot holds one two-word instruction. The built-in programs
occupy slots 0 to 118: the 468 built-in instructions are the sum over all 54 built-in programs, and the built-in programs that are
alternatives for one stage are loaded into the same slots (section 5.6.2; G-92). Programs of one instruction (one
slot) placed at slot 0, 100, 200, 253, 254 and 255 all ran and drew the colour of `c0` (device), and
so did a program whose range word has first slot 255 and last slot 256 (the 8-bit last field overflows into bit 16;
the colour was unchanged). All 256 slots are usable and the compiled-program loader accepts up to 256 instructions
(device, G-109, G-99). Open (GPU-Q13): the most instructions one stage can hold; programs of 127 and 252 instructions
ran and took time in proportion to their length, but their colour was not the expected one: a constant factor, not a limit (section 5.9; G-121, G-137); a 115-instruction program drew correctly (G-145).

Each stage is described by one range word, sent in a packet with first word `0x80000000 | 1 << stage` (observed,
G-93, G-97):

| Bits | Field | Evidence |
|---|---|---|
| 7:0 | first instruction slot | observed (matches the built-in program table for all 54 built-in programs; G-93) |
| 15:8 | last instruction slot | observed (G-93) |
| 19:16 | loop field: zero in the table, filled at upload for the light loops with the repeat count minus 1 | observed (`osos mem:0x082d5fe4`). Device: with the field set to N the stage body runs N + 1 times with the temporaries kept: `add r4, r4, c` (c = 0.1) then `mov o1, r4` gave 0.098 (field 0), 0.2 (field 1) and 0.4 (field 3) (G-104). Whether `a0` is kept between the passes and the largest working value were not run (open) |
| 23:20 | constant base / 16 | consistent (G-93); device: base `0x10` made `c0` read `c16` (G-112) |
| 31:24 | not read by any CPU code; the values `0x00`, `0x01`, `0x05`, `0x06` fit floor((M + 3) / 16) with M the highest constant the built-in program reads (53 of 54 built-in programs; the exception, built-in program 24, is never selected) | inferred (G-93). Device: no effect found (G-112). A program `mov o1, c0` gave the colour of `c0` with the field `0x00`, `0x01`, `0x03`, `0x05`, `0x06`, `0x10`, `0x80` and `0xff`; programs that read `c53` or `c100` read them with the field `0x00`, `0x03` and `0x06`, so the field does not bound the constants a stage may read. Its function (a prefetch or size hint that a straight program does not show) is open (GPU-Q08) |

The range word sits at `osos mem:0x0843eb54 + 4 * index`. An empty stage uses range word `0xffffff00`. The count field
is 4 bits and is not masked by the upload code, so a count above 16 would run into the constant-base field (not
tested).

The hardware runs a program as an ordered list of up to 16 stages (0 to 15; the OS uses 2 to 14), selected by the stage-enable mask in the primitive
header's output word (section 5.6). Each stage is a range of instruction slots with its own constant base and, for the
light stages, a repeat count; the OS changes the pipeline by sending a new range word for a stage, without touching
the others (observed, G-98).

## 5.4 Upload packets

### 5.4.1 Packets

Programs, constants and range words are sent as CPU-written 32-bit words through window A
(`0x3b800000`) by the stream routine `osos mem:0x08228222` (observed and executed, G-97). The first word of each
packet:

| First word | Payload | Sent by |
|---|---|---|
| `0x80000000 \| 1 << stage` (several stages: `0x80000000 \| mask`) | one range word per selected stage | built-in upload `osos mem:0x082d5fe4`, `0x081eab44` |
| `0x90000000 \| first << 16 \| last` | `2 * (last - first + 1)` instruction words into slots first..last | built-in upload `osos mem:0x082d5fe4`, compiled programs |
| `0xa0000000 \| first << 16 \| last` | `4 * (last - first + 1)` constant words (vec4 first..last) | constant upload `osos mem:0x081f744c` |

An instruction is transported as two words, `w0` then `w1`. The programmable upload branch (`osos mem:0x081eab44`)
emits an instruction range starting at slot zero, then `0x8000ffff` and all sixteen range words (one per stage 0 to 15); a 256-instruction
upload therefore occupies 530 words. It sets context word `+0x15d0` to zero; the alternative branch that uploads
selected built-in programs sets that word to one (observed and executed, G-97). The built-in descriptors at
`osos mem:0x0843ec94` are triples (CPU pointer, first instruction, count); of indices 0..74, 54 are nonempty (21 are
empty, pointer 0) and all lie within slots 0..255; each built-in program ends with one zero word after its last instruction; the
selector uses 100 as a skip sentinel, which does not show that the table has 100 entries (observed, G-92). The range-word
table is at `0x0843eb54` (section 5.3).

The constant encoder bounds its start and end indices to 12 bits so they cannot overlap the packet opcode; this is an
encoding check, not a measured capacity (observed, G-97). Device tests read constants 0..127 (`c127` read back; an
upload to index 130 landed on `c2`; a never-uploaded constant reads zero) and ran one-instruction programs at slots
0, 100, 200, 253, 254 and 255, so 128 constant vectors and 256 instruction slots are usable (device, G-108, G-109).
Known fixed-function calls use vectors `0x10..0x11`, `0x53..0x54` and `0x66` (observed). Larger test indices establish
software encoding equivalence only. Writes use window A and the fixed-destination copy (`osos mem:0x0825280a`,
`0x0824e884`, `0x081ed870`); no window-B terminator follows a program upload, and the upload does not submit a scene
or wait for completion (observed, G-97, G-41). Reservation shares occupancy with window B (G-48; [chapter 4](04-fifos-and-memory-maps.md)).

### 5.4.2 Compiled programs

Besides the built-in programs, the OS accepts compiled vertex programs through `glProgramStringARB`, uploaded as one
instruction range from slot 0 and sixteen range words (the `0x8000ffff` form above). No compiled program exists in any
image of the unit (G-99). The container format and the GL program objects are OS material and are described in
[chapter 10](10-os-driver.md), section 10.16.

## 5.5 Opcode summary table

The opcode field `w0[4:0]` has 32 values. All 32 were executed on the unit without a fault (device, G-103). Fifteen
occur in the 468 built-in instructions of the 54 built-in programs (G-96); `slt`, `exp`, `log`, `frc` and `lg2` have a measured
meaning but no built-in use; 12 values (`0x00`, `0x15`..`0x1f`) write no register and have no other observable effect
(G-103). Notation: `d` is the destination (`o<n>` or `r<n>`, optional write mask), `s0`, `s1`, `s2` the sources, each
with bank, index, swizzle and negate bit; operations are computed per lane after each source's swizzle and negation, and
the result goes to the lanes of the write mask, the others keep their value. Status: **confirmed** = used by the
built-in programs and measured on the unit; **tested** = measured on the unit only, in the forms listed in chapter 6; **open** =
no effect observed, an effect that depends on other operands is not excluded. Mnemonics `slt`, `exp`, `log`, `frc`,
`lg2` are names for measured behaviour; the values without one are written `op<hex>` in this table.

| Code | Mnemonic | Sources | Function | Built-in uses | Status | Evidence |
|---|---|---|---|---:|---|---|
| `00` | `op00` | 3 encoded | no result; no other effect found | 0 | open | G-96, G-103 |
| `01` | `mov` | 1 | move | 62 | confirmed | G-96, G-102 |
| `02` | `add` | 2 | add (subtract with a negated source) | 54 | confirmed | G-96, G-102 |
| `03` | `mad` | 3 | multiply-add | 25 | confirmed | G-96, G-102, G-112 |
| `04` | `mul` | 2 | multiply | 102 | confirmed | G-96, G-102 |
| `05` | `rcp` | 1 | reciprocal of w, scalar | 12 | confirmed | G-96, G-105, G-115 |
| `06` | `rsq` | 1 | reciprocal square root of w, scalar | 18 | confirmed | G-96, G-105, G-115 |
| `07` | `dp3` | 2 | 3-component dot product | 46 | confirmed | G-96, G-102 |
| `08` | `dp4` | 2 | 4-component dot product | 87 | confirmed | G-96, G-102 |
| `09` | `min` | 2 | minimum | 8 | confirmed | G-96, G-116 |
| `0a` | `max` | 2 | maximum | 20 | confirmed | G-96, G-116 |
| `0b` | `slt` | 2 | set if less than | 0 | tested | G-116, G-117 |
| `0c` | `sge` | 2 | set if greater or equal | 4 | confirmed | G-96, G-116 |
| `0d` | `exp` | 1 | exponent split (2^floor, frac, 2^x, 1) of w | 0 | tested | G-117 |
| `0e` | `log` | 1 | logarithm split (exponent, mantissa, log2, 1) of w | 0 | tested | G-117 |
| `0f` | `lit` | 1 | lighting coefficients | 8 | confirmed | G-96, G-115 |
| `10` | `dst` | 2 | distance vector (1, y*y, z, w) | 10 | confirmed | G-96, G-102 |
| `11` | `frc` | 1 | fraction x - floor x | 0 | tested | G-117 |
| `12` | `arl` | 1 | load address register with floor | 10 | confirmed | G-96, G-106, G-107 |
| `13` | `ex2` | 1 | 2^w, scalar | 2 | confirmed | G-96, G-115 |
| `14` | `lg2` | 1 | log2 of w, scalar | 0 | tested | G-105, G-117 |
| `15`..`1f` | `op15`..`op1f` | 3 encoded | no result; no other effect found (11 values) | 0 | open | G-96, G-103 |

Per-opcode built-in counts total 468 (mov 62, add 54, mad 25, mul 102, rcp 12, rsq 18, dp3 46, dp4 87, min 8, max 20,
sge 4, lit 8, dst 10, arl 10, ex2 2); none uses `0x00`, `0x0b`, `0x0d`, `0x0e`, `0x11`, `0x14` or `0x15..0x1f` (observed,
G-96). 21 of 22 first programs matched the model; the exception is the lane a scalar operation reads with an identity
swizzle (G-102, G-105).

**Scalar rule.** `rcp`, `rsq`, `ex2`, `lg2`, `exp` and `log` read the w lane of the swizzled source: a source written
`c3.x` (swizzle `xxxx`) supplies x, an identity swizzle supplies w. `rcp`, `rsq`, `ex2` and `lg2` write the one result
to all four lanes; `exp` and `log` write a four-component result; `dp3` and `dp4` also write their one result to all
four lanes; `arl` reads lane x of the swizzled source, not w (device, G-105, G-106).

**Flow control.** None exists (open GPU-Q02 for encodings not tried): the only repetition is the stage loop count
(stages 8 and 9), which re-runs the stage body with the temporaries kept (device, G-104). Of the twelve opcodes that
write nothing, none ends the program, skips instructions or gates them on a comparison (device, G-103).

## 5.6 Stage mask and the fixed-function pipeline

### 5.6.1 Stage-enable mask

The 16-bit mask in the low half of the primitive header's output word (GL context `+0x114`, output selection
`osos mem:0x08209f38`) is a stage-enable mask: bit n runs stage n. The unlit fixed-function word `0xf0020004` enables
stage 2 only; the 2-D word `0xb00b0800` enables stage 11, the pass-through built-in program; fog adds stages 3 and 14 (`0x400c`),
lighting stage 10. Bits 19:16 hold the lowest enabled stage (observed, G-98).

### 5.6.2 The stages 2 to 14

The OS implements OpenGL ES 1.1 fixed-function vertex processing in the 16 stages, one built-in program per stage;
it uses stages 2 to 14 and leaves 0, 1 and 15 empty (the table ends at 14; observed). The stage
selector (`osos mem:0x082c11c4`) picks the built-in program per stage from GL state and returns a mask of the stages that
changed; the program upload then re-sends only those; defaults are set when the GL context is created
(`osos mem:0x082cf4c4`) (observed, G-98).

| Stage | Slots | Built-in programs | Function | Choice |
|---|---|---|---|---|
| 0, 1 | none | none | unused | always empty |
| 2 | 0-7 | 8, 10, 13, 14, 22, 23, 25, 26 | position to clip space, colour, near/far clip distances | matrix palette (uses projection only, the CPU has already applied the palette) x display orientation (x/y swap) x colour array present |
| 3 | 8-12 | 27, 28 | eye-space position, fog distance | 27 = model-view transform; 28 = palette (position already in eye space) |
| 4 | 13-29 | 30-37 | point size and point-sprite corners | point-size array x distance attenuation x orientation |
| 5 | 30 | 39 | user clip plane distance | static |
| 6 | 31-42 | 40, 41 | normal transform, material set-up | colour material off / on with colour array |
| 7 | 51-53 | 46 | normalise the normal | static |
| 8 | 54-64 | 47, 48 | directional-light loop | material specular non-zero (47) or zero (48) |
| 9 | 65-98 | 49-54 | positional and spot light loop | specular x positional/spot light counts |
| 10 | 99-100 | 56, 57 | final colour | lit (56) or current colour (57) |
| 11 | 101-104 | 59 | pass-through of colour and texture coordinates | static |
| 12 | 105-109 | 60-65 | texture coordinate unit 0 | texture matrix identity or not, rectangle texture, point-sprite coordinate replace |
| 13 | 110-114 | 66-71 | texture coordinate unit 1 | same as stage 12 (built-in program = stage-12 one + 6) |
| 14 | 115-118 | 72, 73, 74 | fog factor | GL_LINEAR, GL_EXP (default), GL_EXP2 |

The light stages loop: stage 8 runs once per enabled directional light and stage 9 once per positional or spot light.
The repeat counts are the light counts the OS keeps at GL context `+0x624` (directional), `+0x628` (positional) and
`+0x62c` (spot), computed at `osos mem:0x082c2638`; each pass reads its light's seven constants through `a0`
(observed, G-98, G-100).

Built-in program 58 (`mov o0, v0; mov o1, v2.zyxw; mov o3, v3; mov o4, v4`) is a complete clip-space pass-through that the
selector never chooses (observed, G-100); whether the hardware accepts it alone is open. Built-in program 59 of stage 11 is the
pass-through the OS's own 2-D draws run (their output word enables stage 11 alone); it scales the colour by `c84.y` =
256/255 (observed, G-77, G-120). On the unit, a 2-D fill draws exactly (768 of 768 pixels) only with stage 11 resident
(G-76).

Stage choice: observed in the selector and context initialisation; ARM-mode writers of the choice were not searched.
The hardware loop limit is open.

## 5.7 Constant memory map

Written by the OS routine at `osos mem:0x082c27dc` through the constant upload `0x081f744c`; the OS keeps a dirty bit
per group in GL context `+0x14fc` and uploads only the changed groups (observed, G-95). Constant addresses in all 54
built-in programs match this layout after adding the stage's constant base (G-95); registers above 102 are open.

| vec4 | Contents |
|---|---|
| 0-3 | model-view-projection matrix rows |
| 4-7 | projection matrix rows |
| 8-11 | model-view matrix rows |
| 12-14 | normal matrix rows |
| 15 | current colour x 256/255 |
| 16, 17 | near and far clip planes `(0,0,1,1)`, `(0,0,-1,1)` |
| 18, 19 | colour-material selection |
| 20 | scene ambient |
| 22-26 | material ambient, diffuse, specular, emission, shininess |
| 27 + 7n .. 33 + 7n | light n, n = 0..7 (27..82): half-vector or position, direction, ambient, diffuse, specular, spot (exponent, cutoff, on), attenuation |
| 83 | `(0, 0, 1, 0)` |
| 84 | `(7, 256/255, 7, 7)`: light-record stride and colour scale |
| 85-87 | texture matrix, unit 0 (rows 0, 1, 3) |
| 88-90 | texture matrix, unit 1 |
| 91 | fog: end, 1/(end - start), density * log2 e, density * sqrt(log2 e) |
| 92 | normal decode scale and bias for the normal array type |
| 93-98 | user clip planes 0..5 |
| 99 | point distance attenuation (a, b, c) |
| 100 | point size, minimum, maximum |
| 101 | viewport scale |
| 102 | zero |

The light records are filled in list order (directional lights first, then positional and spot), so the loop's address
register steps through them (observed, G-95, G-100).

## 5.8 Number format and precision

Registers hold IEEE single-precision values (device; programs in section 5.8.1 and chapter 6; G-114).

| Property | Result |
|---|---|
| Significand | 24 bits. `(1 + 2^-k) - 1` times `2^k` returned 1 for k = 8..23 in the adder, and `(2^k + 1) - 2^k` returned 1 for k = 20..23 and 0 for k = 24..31. A constant `1 + 2^-24` cannot be uploaded: the k = 24..27 rows of the first test read 0 because the upload already rounds. |
| `mad` | Not fused. `(1 + e)(1 - e) - 1` with e = 2^-13..2^-23 read 0: the product was rounded to a single before the add. The rounding of the product is to nearest, not truncation: the exact product `1 - e^2` lies between 2^-26 and 2^-46 below 1, which nearest rounds to 1 and truncation would turn into `1 - 2^-24`. With e = 2^-24 the constant `1 + e` rounds to 1 during the upload and the result is `1 - 2^-24` (the k = 24 lane 2^24, clipped to 1.0), as a rounded constant predicts. |
| Add rounding | To nearest, ties to even. `(1 + m 2^-23) + e` minus 1, times 2^23, with m = (1, 2, 1, 1) and e = (2^-24, 2^-24, 0.75 x 2^-23, 2^-25) gave (2, 2, 2, 1): a tie goes to the even significand (m = 1 up, m = 2 stays), three quarters of a step rounds up, a quarter rounds down. Truncation, round half up and a wider internal sum each give a different pattern. |
| Overflow | `2^100 x 2^100` and `2^70 x 2^70` (2^140) gave infinity (colour 255 through log2 / 512 + 0.5); `2^100 x 2^-100` gave 1; `ex2(128)` and larger, `exp(130)` and `1e30 x 1e30` also overflow. `ex2(127)` is exact (2^127), so the largest exponent is 127. |
| Underflow and denormals | `2^-100 x 2^-100` gave 0 (log2 of the result read -infinity). `ex2(-126)` is exact (2^-126, the smallest normal); `ex2(-127)`, `ex2(-150)` and `ex2(-200)` read as 0 in a following `lg2`. A denormal result is flushed to zero: `1.1754944e-38 + (-1e-38)` (a normal plus a denormal operand, exact sum 1.75e-39) read as 0 in a following `lg2`; the denormal operand was not read as 0 there (had it been, the sum would have been the normal 1.1754944e-38, which `lg2` returns as -126). `lg2` of a denormal constant (1e-40, 1e-39, 5e-39) returned the value of `lg2(0)` (-infinity, stored 0), while 1.5e-38 gave log2 = -125.5 (-125.6 in the operand-domain program) as expected: `lg2` reads a denormal operand as zero. Adding two denormals, adding a denormal to 0 and `frc` of a denormal all read 0 in a following `lg2`, which the input rule of `lg2` explains; a denormal operand of the other opcodes was not separated (open, GPU-Q11). Two further programs (G-136): a denormal constant (1e-40 to 1.1e-38) times 2^100, whose exact product is normal, and two denormal operands (6e-39 to 1.1754942e-38) whose exact sum is normal, both read 0 in a following `lg2` in all four lanes, where operands used as themselves give `lg2` of about -33 to -126 (0.436 and 0.255 through `lg2 / 512 + 0.5`). The sum case cannot be the input rule of `lg2`, so a denormal operand is not used as itself in `add` for two denormals, nor in `mul` for a denormal constant; whether a denormal constant, a denormal temporary or any denormal operand causes it was not separated (open, GPU-Q11). |
| Zero | `-0` is kept as a value (it selects -inf in `rcp`, and sorts below +0 in comparisons). `0 x inf` and `inf - inf` give a value whose colour is 255 (nan or infinity, not zero). Compared with +inf and -inf, `0 x inf` and `inf x 0` read as a positive nan and `-0 x inf` and `0 x -inf` as a value at or below -inf (a negative nan or -inf, not separated): a zero times an infinity is a nan, signed by the product of the operand signs (device, inferred, G-135). `inf - inf` was not compared (open, GPU-Q10). |
| Comparisons | `slt`, `sge`, `min` and `max` order values as sign-magnitude numbers: -0 < +0, a nan (positive, `0x7fc00000`) is greater than +inf, and a negative nan (`0xffc00000`) is smaller than -inf. `min(nan, 1)` = 1, `max(nan, 1)` = nan, `1 < nan` is 1, `nan < 1` is 0, `inf >= inf` is 1. A nan is told apart from an infinity of the same sign: `1e30 < inf` and `1e30 < nan` are 1 while `1e30 < -inf` and `1e30 < -nan` are 0; `inf < nan` is 1, `nan < inf` is 0, `nan < nan` is 0 and `-nan < nan` is 1. Not every comparison with a nan is false. |
| Colour output | The colour output `o1` is clamped to [0, 1] and stored in 8 bits by `v = floor(256 c)` (0 to 256), byte = `v` for `v` up to 128 and `v - 1` above. 512 test values (k/255 and (k + 0.5)/255 for k = 0..255) matched: code 128 covers (127.5 .. 129.5)/255, every other code one count; 0.5 stores as 128, 0.6 as 152, 0.8 as 203, 0.25 as 64 and 1.0 as 255; 0.2 and 0.4 store as 51 and 102. A nan colour stores as 255 (as +infinity does); -inf and negative values store as 0. |
| Accuracy of the transcendental functions | Better than 4e-6 relative at the points tried (about 18 bits); `ex2` and `exp` exact at the integer arguments tried (-126, -50, 50, 88, 127) and `lg2` at the powers of two tried (0.5, 2^-126, 2^-50, 2^50, 2^88, 2^127). |

Evidence for the rows: single precision, overflow, underflow, rounding, denormals G-114; special values and comparisons
G-115, G-116; colour conversion G-118; accuracy G-119 (all device).

### 5.8.1 Precision programs

Each program formed a result that is exactly 1 or 2 times a reference, subtracted the reference, multiplied the
difference by 1024 and added 0.5, so the stored colour is 0.5 plus 1024 times the error. A colour of exactly 0.5 stores
as 0.502 (128 of 255). One output step is 1/255 = 3.9e-3, which is an error of 3.8e-6 before the gain of 1024
(device, G-119).

| Quantity | Stored result | Error |
|---|---|---|
| `rcp(3) * 3 - 1` | 0.498 | within one step |
| `rsq(2)^2 * 2 - 1` | 0.498 | within one step |
| `ex2(0.5)^2 - 2` | 0.498 | within one step |
| `exp(0.5).z^2 - 2` | 0.498 | within one step |
| `log(3).z - log2 3` | 0.502 | none visible |

Every result is within one step of exact, so each function is accurate to better than about 4e-6 (relative, on values
between 1 and 2; roughly 18 bits). The four results that read one step low do not separate a rounding bias from a
smaller error: with the storage rule a result of exactly 0.5 stores as 128 and anything from 0.496 up to but below
0.5 as 127, so the 0.498 readings are errors between -3.8e-6 and 0; none read above 0.5.

## 5.9 Hazards and instruction time

| Case | Result | Evidence |
|---|---|---|
| A temporary written by one instruction and read by the next (`mul r1, ...` then `dp3 o1, r1, ...`; `rcp r1` then `mov o1, r1`) | the new value is read | device; observed in every built-in dot-product chain (G-102) |
| Two instructions writing disjoint lanes of one register (`dp4 r3.x` .. `r3.w`) | both lanes stored | observed; device (masks) (G-94, G-102) |
| `a0` read 1 or 2 instructions after the `arl` | frame stalled; the hazard table is [chapter 6](06-opcode-reference.md), section 6.4 | device, G-107 |
| Geometry-done wait of a one-quad frame with a short stage-2 program | 0 or 1 us (1 us poll granularity) in 352 of 354 frames; two frames waited 38 us and 115 us; a program in stage 9 waited 118 to 121 us in all 5 frames (`arl` with a read three or five instructions later, bank-3 read) | device, G-67 |
| 102 further frames of one stage-2 program (a no-result opcode) | the wait never exceeded 1 us: no 3.25 ms wait occurred | device, G-68 |
| A frame of 2, 3, 4, 6, 8, 12 or 24 quads (one state packet before the first primitive, then one primitive per quad, same corner positions, a one-word marker after each and 1 after the last) with a program of 8 adds, and of 24 quads with programs of 8 to 250 instructions | none completed: the new-context bit was seen and geometry done never appeared in 200 ms; the one-quad frame of the same 8-add program completed. The quad count, not the program length, decides here. Frames of two different overlapping quads (colour pass-through program) completed, so the cause is not the count alone (open, GPU-Q13) | device, G-54, G-121 |
| Time per instruction (one quad, 64 frames per length) | geometry-done wait of dependent `add r4, r4, c` chains: 1 add 0 to 1 us (mean 0.8); 125 adds 13 to 14 us in 59 of 64 frames (mean 13.3); 250 adds 27 to 29 us in 54 of 64 frames (mean 27.7); a straight line through the three means gives 0.108 us (about 108 ns) per instruction. The draw-complete wait after geometry done was 17 to 18 us at every length. 4 of 64 frames at 125 adds and 9 of 64 at 250 adds waited 41 to 130 us and 42 to 460 us (one frame in 7 to 16, none of the 64 one-add frames), a tail like the 38 us and 115 us waits of the first row | device, G-68 |
| Colour of a long chain | 125 adds of 0.004 and 250 adds of 0.002 into `r4`, then `mov o1, r4`, gave 255 in every lane in all 128 frames; their exact sum is 0.5 (colour 128) and the 1-add and 8-add chains gave exactly 128. Chains of 16, 32, 63, 64, 100 and 125 adds of 0.002 into an `r4` that no instruction had written, followed by `o1 = r4 x scale + 0.125` (scale 0.25 and 1.0, one quad), gave an excess over the bias of 2.94 to 3.17 times the exact chain at every length and both scales: a constant factor of about 3, which clamps the 0.5 sums to 255 (G-137). The factor does not depend on the length from 16 to 125 adds and is absent at 1 and 8 adds (one-quad frames). Two readings fit and were not separated (open, GPU-Q13): temporaries that keep the value of the previous vertex of the quad, so that a temporary read before it is written accumulates (a case that writes `r4` first, or one that reads a vertex index, would confirm it; this reading must also explain why 1 and 8 adds read 1 times), or a stage body of longer programs that runs three times (the time per instruction would then be a third of 0.108 us per executed instruction). A 115-instruction user program drew correctly (G-145), so the length itself does not limit a program | device, G-121 |
| Instruction latency, issue rate, dual issue, cost of a scalar operation or of a stage with a loop | open (GPU-Q13); only the chain above was timed | device |

## 5.10 Worked examples

Listings use the decoding above; constant indices are absolute (observed, G-94, G-95).

Stage 2, built-in program 13 (default: no colour array):

```
  0: dp4  r3.x, v0, c0        ; clip position = MVP . position
  1: dp4  r3.y, v0, c1
  2: dp4  r3.z, v0, c2
  3: dp4  r3.w, v0, c3
  4: mov  o1, c15.zyxw        ; colour = current colour
  5: mov  o0, r3
  6: dp4  o5.x, r3, c16       ; near-plane distance
  7: dp4  o5.y, r3, c17       ; far-plane distance
```

Stage 8, built-in program 47 (one directional light per pass); the `arl` at slot 63 sets the address for the next pass, and its
first relative read in the next pass is three instructions later (G-100, G-101):

```
 54: add  r12, r12, c84             ; advance the light address by 7
 55: dp3  r6.x, r1, c[a0+0x1c]      ; N . L
 56: dp3  r6.y, r1, c[a0+0x1b]      ; N . H
 57: mov  r6.w, c26.x               ; shininess
 58: mul  r5, r11, c[a0+0x1e]       ; diffuse material . light diffuse
 59: mad  r2, r10, c[a0+0x1d], r2   ; + ambient
 60: lit  r6, r6
 61: mad  r2, r6.y, r5, r2          ; + diffuse term
 62: mul  r5, r13, c[a0+0x1f]       ; specular material . light specular
 63: arl  a0, r12
 64: mad  r2, r6.z, r5, r2          ; + specular term
```

Stage 14, built-in program 72 (GL_LINEAR fog):

```
115: add  r5, c91.x, -r9            ; end - |z|
116: mul  o2.w, c91.y, r5           ; * 1/(end - start)
```

Device programs. Each is `mov o0, v0` followed by the listed instructions, drawn as one quad of clip-space corners
+-0.75 at z 0.5 on a 32 x 16 target and read back from the frame buffer (72 pixels each; G-102). Constants:
`c0` = (0.2, 0.4, 0.6, 0.8), `c1` = (0.5, 0.25, 0.75, 1), `c2` = (0.1, 0.3, 0.05, 0.6), `c3` = (4, 0.25, 1, 2),
`c4` = (-0.5, -1, -2, -3), `c6` = (0.5, 0.5, 0.5, 0.5), `c8` = (0.75, 0.5, 0, 2). Colours are the stored values (0.6
stores as 0.596, 0.8 as 0.796).

| Instructions after `mov o0, v0` | Result `o1` (r, g, b, a) |
|---|---|
| `mov o1, c0` | 0.200 0.400 0.596 0.796 |
| `mov o1, c0.wzyx` | 0.796 0.596 0.400 0.200 |
| `mov o1, c1`; `mov o1.xz, c0` | 0.200 0.251 0.596 1.000 |
| `mov r2, c2`; `add o1, c1, -r2` | 0.400 0.000 0.698 0.400 |
| `mov r1, c2`; `mov r2, c1`; `mad o1, c0, r2, r1` | 0.200 0.400 0.502 1.000 |
| `mov r2, c6`; `mul r1, c0, r2`; `dp3 o1, r1, c2` | 0.086 in every lane |
| `rcp r1, c3`; `mov o1, r1` | 0.502 in every lane (the w lane, 2.0, was read) |
| `rcp r1, c3.x`; `mov o1, r1` | 0.251 in every lane |
| `lit o1, c8` | 1.000 0.749 0.251 1.000 |
| `mov r2, c1`; `dst o1, c6, r2` | 1.000 0.125 0.502 1.000 |
| `mov r12, c7`; `arl a0, r12`; three `mov` to temporaries; `mov o1, c[a0+0]` (`c7` = (3, 0, 0, 0), `c3` = (0.9, 0.7, 0.5, 0.3)) | 0.898 0.698 0.502 0.298 (= `c3`) |
| `mov r12, c7`; `arl a0, r12`; `mov o1, c[a0+0]` | stall: geometry done never appeared |

Twenty-one of the 22 first cases agree with the model within 2.5 counts of 255; the exception is the lane read by a
scalar operation with an identity swizzle. The 23rd program, `arl a0, c7` followed by `mov o1, c[a0 + 0]`, is the
first of the 29 further programs and one of the three stalls among the 99 (22 + 29 + 48 = 99; inferred from the
counts). The frame stalled: after the geometry words and the end word `0xf0000000` were written to window A, geometry done never
appeared in 200 ms and `+0x12c` read 0 (device, G-102, G-107). A case that reads back 0 in all four lanes cannot tell
a primitive that was not drawn from one drawn in colour 0; those cases were settled by presetting the output or by
the bias form `0.5 x + 0.25`, in which a drawn zero reads 0.251 and a lost primitive 0 (device, G-110).
