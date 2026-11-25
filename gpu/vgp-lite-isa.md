# VGP Lite: machine model and instruction set

The VGP Lite is the vertex processor in front of the MBX Lite tile accelerator
on the nano 5G (S5L8730). Every vertex the CPU writes into FIFO window A
(`0x3b800000`) is run through the loaded vertex program; its outputs (clip-space
position, colours, texture coordinates, fog, clip distances) go to the tile
accelerator. This page describes the machine model and instruction encoding as
recovered from the iPod OS, and how the OS builds its fixed-function OpenGL ES
1.1 pipeline from built-in program pieces.

The instruction set is Imagination Technologies' and is not published. All of
it here is recovered from the 468 built-in instructions in the image, the code
that selects and uploads them, and the constant layout the OS writes. No
instruction has been executed on hardware. Each field and opcode is marked:

- **observed**: read directly from code or data;
- **consistent**: one interpretation fits every one of the 468 instructions and
  the GL semantics of the piece that contains it;
- **inferred**: fits the cases that exist but is not forced by them.

## Contents

1. [Image and addresses](#1-image-and-addresses)
2. [Machine model](#2-machine-model)
3. [Instruction encoding](#3-instruction-encoding)
4. [Opcodes](#4-opcodes)
5. [How programs reach the hardware](#5-how-programs-reach-the-hardware)
6. [The fixed-function pipeline](#6-the-fixed-function-pipeline)
7. [Constant memory map](#7-constant-memory-map)
8. [Worked examples](#8-worked-examples)
9. [Unknowns](#9-unknowns)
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

| Register file | Names | Count seen | Role |
|---|---|---|---|
| Inputs | `v0`–`v7` | 8 | vertex attributes, read-only |
| Constants | `c0`–`c102` | at least 103 vec4 | uploaded by the CPU, read-only to programs |
| Temporaries | `r0`–`r13` | 14 | read/write |
| Outputs | `o0`–`o5` | 6 | write-only results per vertex |
| Address register | `a0` | 1 | adds to a constant index (inferred) |

Every register is a 4-component vector (x, y, z, w). Instructions operate on all
four lanes; a write mask selects the lanes stored, and every source has a full
swizzle.

Roles in the fixed-function pipeline (observed from use; meaning inferred from
the GL semantics of each piece):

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

## 3. Instruction encoding

An instruction is two little-endian 32-bit words, `w0` then `w1`.

### Word 0

| Bits | Field | Evidence |
|---|---|---|
| 4:0 | opcode (section 4) | consistent |
| 5 | negate source 0 | consistent |
| 6 | negate source 1 | consistent |
| 7 | always 0 | observed |
| 15:8 | source 0 swizzle | consistent |
| 23:16 | source 1 swizzle | consistent |
| 31:24 | source 2 swizzle | consistent |

A swizzle byte holds four 2-bit lane selectors, x first in the low bits:
`0xe4` = `.xyzw` (identity), `0x00` = `.xxxx`, `0x55` = `.yyyy`, `0xaa` = `.zzzz`,
`0xff` = `.wwww`, `0xc6` = `.zyxw`, `0xe1` = `.yxzw`.

### Word 1

| Bits | Field | Evidence |
|---|---|---|
| 3:0 | source 0 index | consistent |
| 7:4 | source 1 index | consistent |
| 11:8 | source 2 index | consistent |
| 14:12 | high bits of the constant index | consistent |
| 15 | constant index is relative to `a0` | consistent |
| 17:16 | source 0 bank | consistent |
| 19:18 | source 1 bank | consistent |
| 21:20 | source 2 bank | consistent |
| 25:22 | write mask: bit 22 = x, 23 = y, 24 = z, 25 = w | observed |
| 29:26 | destination index | consistent |
| 30 | destination bank: 0 = output `o`, 1 = temporary `r` | consistent |
| 13, 31 | always 0 | observed |

Source banks: `0` = input `v`, `1` = constant `c`, `2` = temporary `r`; bank 3
never occurs.

**One constant per instruction.** Bits 14:12 and 15 are shared: they extend
whichever source reads bank 1. They are never set in an instruction without a
constant source, and no instruction reads two different constants (the two
instructions with two constant operands read the same one). The 7-bit constant
field is relative to the piece's constant base (section 5); with bit 15 set the
address register is added as well. With these rules every constant address in
the 54 pieces lands on the register the OS uploads for that purpose (section 7).

Write mask and swizzle are confirmed by the position transform, whose four `dp4`
instructions write x, y, z and w in turn with the four matrix rows.

## 4. Opcodes

19 distinct `w0[6:0]` values occur: 15 opcodes, some with negation bits.

| Code | Mnemonic | Sources | Uses | Evidence for the meaning | Confidence |
|---|---|---|---|---|---|
| `01` | `mov` | 1 | 62 | copies position, colour, texture coordinates to outputs | consistent |
| `02` | `add` | 2 | 27 (+18 with `-s0`, +9 with `-s1`) | fog `end − z`; point corner offset added to position | consistent |
| `03` | `mad` | 3 | 25 | only opcode with three sources; accumulates `r2 += factor · colour` in the light loops | consistent |
| `04` | `mul` | 2 | 102 | scales; colour × `c84.y` (= 256/255) | consistent |
| `05` | `rcp` | 1 | 12 | `rcp r5, v3.w` then `mul o3, r5, v3`: projective texture divide | consistent |
| `06` | `rsq` | 1 | 18 | `dp3 r, n, n; rsq; mul`: normalisation | consistent |
| `07` | `dp3` | 2 | 42 (+4 with `-s0`) | three rows of the normal matrix (`c12`–`c14`); N·L | consistent |
| `08` | `dp4` | 2 | 87 | four rows of a 4×4 matrix (`c0`–`c3`, `c4`–`c7`, `c8`–`c11`) | consistent |
| `09` | `min` | 2 | 8 | point size clamped to the maximum (`c100.y`) | consistent |
| `0a` | `max` | 2 | 18 (+2 with `-s1`) | point size clamped to the minimum; `max(z, −z)` = \|z\| for fog | consistent |
| `0c` | `sge` | 2 | 4 | spot test: −L·spot direction compared with the cutoff `c[a0+0x20].y`, result used as an on/off factor | inferred |
| `0f` | `lit` | 1 | 8 | input (N·L, N·H, –, shininess `c26.x`); `.y` scales diffuse, `.z` specular | consistent |
| `10` | `dst` | 2 | 10 | `dst(d², 1/d)` = (1, d, d², 1/d), then `dp3` with the attenuation (a, b, c) | consistent |
| `12` | `arl` | 1 | 10 | `a0 = r12` after `r12 += c84` (`c84.x` = 7 = registers per light); the next loop pass reads `c[a0+…]` | inferred |
| `13` | `ex2` | 1 | 2 (both with `-s0`) | fog: `ex2(−(density · log2 e) · z)` = e^(−density·z), and the squared form for exp2 fog | consistent |

Opcodes `00`, `0b`, `0d`, `0e`, `11` and `14`–`1f` do not occur. In the
standard vertex-program set the missing operations would be among `slt`, `exp`,
`log`, `frc`, `flr`, `lg2`, `sub` and branch/loop control; none is identified.

**Scalar operations.** `rcp`, `rsq`, `ex2` and `lit` are written with an explicit
swizzle where a single component is meant (`rcp r5, v3.w`). With an identity
swizzle (`rcp r13, r0`, `rsq r5, r2`), which lane is read and how the result is
replicated is not established.

**Negation.** `0x20` negates source 0, `0x40` negates source 1. Evidence: fog
`add r5, c91.x, −r9` (`end − z`, then × `1/(end − start)`), `max r9, r0.z, −r0.z`
(\|z\|), `add r5.y, −r5.y, c83.z` (point-sprite coordinate `1 − y`), and the
single-source `ex2` uses bit 5.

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

**Range word** (one per piece, `mem:0x0843eb54 + 4·index`):

| Bits | Field | Evidence |
|---|---|---|
| 7:0 | first instruction slot | observed (matches the piece table for all 54 pieces) |
| 15:8 | last instruction slot | observed |
| 19:16 | loop count − 1; zero in the table, filled at upload for the light loops | observed (`VGP_UploadBuiltin`) |
| 23:20 | constant base / 16 | consistent (section 3) |
| 31:24 | unknown: values `0x00`, `0x01`, `0x05`, `0x06` | — |

An empty stage uses range word `0xffffff00`.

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

| Stage | Slots | Pieces | Job | Choice |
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
selector never chooses it. Programs supplied through the compiled-program path
replace the built-in stages entirely.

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

## 9. Unknowns

- Opcodes that do not occur in the built-ins, and any flow control.
- Lane behaviour of scalar operations with an identity swizzle.
- `sge` and `arl` are inferred from one usage pattern each.
- Range word bits 31:24.
- Whether bank 3 or destination indices above those seen exist.
- Constant and temporary register counts (only lower bounds are known).
- Inputs `v6`; outputs beyond `o5`; how the 16-bit output mask in GL context
  `+0x114` maps onto `o0`–`o5`.
- Instruction timing, precision and any hazards between dependent instructions.
- Every statement on this page is from the image; no program has run on
  hardware.

## 10. Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| 54 built-in pieces, 468 two-word instructions, fixed slots | tables `osos mem:0x0843ec94`, `0x0843eb54` | observed | all 75 entries | — |
| Range word = first \| last<<8 \| loop<<16 \| base<<20 \| ?<<24 | `0x0843eb54`, `VGP_UploadBuiltin` `0x082d5fe4` | observed (first/last, loop); consistent (base) | all 54 pieces | bits 31:24 |
| Word-0 field layout (opcode, negation, three swizzles) | all 468 instructions | consistent | built-ins only | flow-control encodings |
| Word-1 layout (indices, banks, mask, destination) | all 468 instructions | consistent | built-ins only | unseen banks/indices |
| One constant per instruction, shared high bits, `a0`-relative bit 15 | all 468 instructions; constant flush `0x082c27dc` | consistent | built-ins only | — |
| Constant addresses match the OS constant layout after adding the piece base | `0x082c27dc`, `0x081f744c` callers | consistent | every constant reference in the built-ins | registers above 102 |
| 15 opcodes and their meanings | built-in pieces in their GL roles | consistent; `sge`, `arl` inferred | 468 instructions | absent opcodes |
| Packets `0x8…`, `0x9…`, `0xa…` | `0x082d5fe4`, `0x081f744c` | observed | built-in and constant upload paths | compiled-program extras |
| Stage choice from GL state | `VGP_SelectBuiltinStages` `0x082c11c4`, defaults `0x082cf4c4` | observed | selector and context init | ARM-mode writers not searched |
| Light loop counts | `0x082c2638`, `0x082d5fe4` | observed | count routine and upload | hardware loop limit |
| Piece 58 is a clip-space pass-through never chosen | `0x0843fe3c`, selector `0x082c11c4` | observed | selector | whether the hardware accepts it alone |
