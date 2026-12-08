# GPU capabilities on the nano 5G

This page states what the graphics core of the nano 5G (S5L8730: MBX Lite
tile renderer, core type 2 on the unit measured, with the VGP Lite vertex
processor in front of it) can do, in two columns of evidence: what was measured
on one unit, and what the iPod OS (called OSOS here) uses or advertises. It
does not describe the registers, command words or instructions themselves; those
are on the pages it links:
[MBX Lite](mbx.md), [registers](registers.md),
[memory and commands](memory-and-commands.md),
[vertex instruction set](vgp-lite-isa.md) and
[driver walk-through](submission-driver.md).

Evidence words: **observed** = read from the image; **device test** =
measured on the unit; **inferred** = an interpretation. A statement that is not
established is marked **Unknown** or **Unclear** where it arises and has an
identifier GPU-Qnn; the list is in section 12 (driver questions GPU-Q35 to GPU-Q40 are in the [driver walk-through](submission-driver.md#14-open-questions)).

## Contents

1. [Summary](#1-summary)
2. [Frame-buffer formats and targets](#2-frame-buffer-formats-and-targets)
3. [2-D fills and the stage-11 requirement](#3-2-d-fills-and-the-stage-11-requirement)
4. [3-D triangle and quad rendering](#4-3-d-triangle-and-quad-rendering)
5. [Texturing](#5-texturing)
6. [Vertex programs and their limits](#6-vertex-programs-and-their-limits)
7. [Parameter memory, page table and address space](#7-parameter-memory-page-table-and-address-space)
8. [Per-frame command flow](#8-per-frame-command-flow)
9. [Completion events and status bits](#9-completion-events-and-status-bits)
10. [Throughput](#10-throughput)
11. [What is unproven](#11-what-is-unproven)
12. [Open questions](#12-open-questions)
13. [Finding ledger](#13-finding-ledger)

## 1. Summary

| Capability | Status on the unit | Used by OSOS |
|---|---|---|
| Identity | core type 2, revision 3, major 1, minor 5 (device test) | accepts types 1 and 2 |
| Reset, clock gates, event masks, parameter-memory set-up, page-table MMU | worked (device test) | yes |
| Frame-buffer formats | codes `0x14` (4 bytes per pixel), `1` (5-6-5) and `0x13` (4-4-4-4) draw 2-D fills and 3-D quads (device test) | code 1 (2 bytes, the display default) for GL windows, code `0x14` for the 4-byte surfaces |
| Empty scene | leaves the frame buffer untouched in all three codes (device test) | clears are drawn as full-target quads |
| 2-D solid fill | exact (768 of 768 pixels) once the stage-11 program was resident; nothing without it (device test) | all 2-D draws run stage 11 |
| 2-D textured quad | drew 64 distinct texels; red arrives in the B lane and green in the G lane, blue and alpha are not delivered (device test) | blits |
| 3-D quad through a pass-through vertex program | covers the rectangle the viewport formulas give once the state packet holds exactly the words its mask selects; strips, fans, lists, lines and points draw (device test) | triangles, lines, points |
| Vertex programs | 99 programs, 96 completed, 3 stopped the vertex processor; 257 further single-case programs fixed the number format and limits; a 115-instruction user program, an `arl` from an input register, mixed built-in and user programs and shader texture coordinates in `o3` drew correctly in a driving program (device test) | 54 built-in pieces |
| Depth test, blending, alpha test, anti-aliasing, fog, lighting | state-word bit flips changed the picture (blend, colour write, depth and alpha function codes); the depth test works inside one frame with `0x6dc = 0x3f800001` and the anti-aliasing registers blanked the frame; fog and lighting not run (device test) | all in the state words |
| Interrupt-driven completion | the interrupt line follows status AND enable with the enable words `0x8775` and 0; a driver with its own handler and enable `0x8775` received three interrupts per frame (geometry done and two render events), one with single-event enables and no bit 15 received none at its first wait; whether bit 15 gates the line is open (device test) | interrupt 53 |
| Context save and restore, two scenes in turn | a second slot rendered a second scene; store and load raise status `0x100`; restore of vertex state not shown (device test) | yes |

## 2. Frame-buffer formats and targets

| Format code (surface descriptor) | Register `0x3b000650` value | Bytes per pixel | OSOS surface kind | Status |
|---:|---:|---:|---|---|
| `0x01` | 1 | 2 | kind 0; OS pixel enum 8 (the display default), RGB565 inferred from the size | draws 2-D fills and 3-D quads (device test): 5-6-5 with R in bits 4:0, G 10:5, B 15:11 (vertex R fill `0x001f`, G `0x07e0`, B `0xf800`, white `0xffff`; quad colour (0.2, 0.4, 0.6, 0.8) gave `0x9b26`); no alpha bit |
| `0x13` | 2 | 2 | never produced for a window (observed) | draws 2-D fills and 3-D quads (device test): 4-4-4-4 with R bits 3:0, G 7:4, B 11:8, A 15:12 (R fill `0xf00f`, G `0xf0f0`, B `0xff00`, white `0xffff`; quad gave `0xc963`; alpha 0.5 fill gave alpha nibble 8) |
| `0x14` | 6 | 4 | kind 2; OS pixel enum 9 or 10 | drew 2-D fills, textured quads and 3-D quads. The 32-bit word holds A in bits 31:24, B in 23:16, G in 15:8 and R in 7:0 (bytes R, G, B, A in memory) (device test) |

Targets: at most 2048 x 1024 pixels in OSOS (observed); the tile is 8 x 16
pixels. The unit's targets were 32 x 16 pixels (4 x 1 tiles by the tile
formula for core type 2) and 64 x 32 (8 x 2 tiles), pitch equal to the width.
Each tested frame was a single target. Targets of 16 x 16, 32 x 16, 64 x 32,
128 x 64 and 200 x 120 pixels (up to 25 x 8 tiles) drew exactly with both tile
plans (the core-type-1 plan with macro tiles and the core-type-2 plan); 2-D fills
were pixel exact and the written area was the fill rectangle, not whole tiles
(device test; larger targets not run, GPU-Q18). Anti-aliasing doubles the target
size in OSOS (register fields `0x644`, `0x654`..`0x658`); setting those registers
(also on a doubled target, and `0x644 = 0xc` alone) made the frames complete and
draw nothing; no coverage blending was seen (device test, **Unknown** GPU-Q21).

The display controller scans out the same buffer the core renders into; no
copy is made (observed, [MBX Lite](mbx.md#15-presentation-from-the-swap-to-the-panel)).
OSOS GL views are RGB565, 376 x 240 pixels, on CLCD layer 1 (observed).

## 3. 2-D fills and the stage-11 requirement

The OS draws clears, blits and stripes as quads of screen-space positions
`{x, y, z, w}` (and `{u, v}` when textured), with the output word
`0xb00b0800`, which enables only vertex-program stage 11 (the pass-through
piece, section 6 of the instruction-set page). Measured (device test, format
`0x14`):

| Scene | Result |
|---|---|
| Empty scene, background colour `0x80c04020` | frame buffer unchanged (all zero) in formats `0x14`, `1` and `0x13` |
| 2-D solid quad, state word 0 `0x22200f80`, `0x22200e80` or `0x22200e00`, vertex colour `0xff3366cc`, rectangle (8, 4)-(40, 28), no vertex program uploaded | no pixel drawn |
| The same quad after the four stage-11 instructions had been uploaded (slots 101..104, constant base `0x50`, `c84 = (7, 256/255, 7, 7)`) | the rectangle exactly: 768 pixels, none outside, each `0xffcc6633` |

So a draw does nothing unless stage 11 is resident: there is no path that
bypasses the vertex processor, and a clear is a quad that goes through it like
any other (observed for OSOS; device test for the unit). The same program also
forwards `v2` (colour) and `v3` (texture coordinates) correctly. A 2-D fill
draws only with stage 11 holding its instructions, at any slot position tried
(0..3, 2..5, 101..104, 120..123); a resident stage-2 program, an erased stage-11
descriptor (the erase persists across frames) or nothing at all draws nothing. An
empty scene (no primitive) draws nothing even with stage 11 resident, and the
background colour register `0x63c` never reached the frame buffer: a clear has to
be a full-target quad (device test, GPU-Q27).

## 4. 3-D triangle and quad rendering

**Measured (device test).** Each program was `mov o0, v0` plus instructions that
write the colour output `o1`, drawing one quad with clip-space corners
at +-0.75 and z 0.5, w 1. The viewport block was x offset `w/2`, x scale `w/2`,
y offset `h/2`, y scale `-h/2`, depth 0.5 and 0.5 (the OS's own mapping
for the normal orientation). In every case with a drawn primitive the colour
written by the program arrived in the frame buffer, with the byte order of
section 2.

The quartered area seen in the first frames came from the state packet used in
them, which carried one extra zero word between the attribute layout and the
viewport block, so the six viewport words were read one word late (x offset 0, x
scale `w/2`, y offset `w/2`, y scale `h/2`). Repeated with exactly the words the
mask selects (mask `0xb3`, ten words; or mask `0xf3` with the `+0xe0` word = 0,
eleven words) the quad covers exactly the rectangle the viewport formulas give
(for +-0.25, +-0.5 and +-0.75 boxes, off-centre boxes and viewport scales halved
and doubled, on 32 x 16 and 64 x 32, with both tile plans), with no half-pixel
bias; the shifted block reproduces every rectangle of the earlier frames. The
`0xf3` form lost rows 24..31 of 64 x 32 for a quad larger than the target, so the
`+0xe0` word is read by the unit. The tile plan for core type 1 on the type-2
unit is not the cause (device test, GPU-Q14).

Other primitive types (device test). Header 4 draws a triangle strip, 5 a fan, 7
a list (six vertices gave 190, 120 and 145 pixels, matching a rasteriser). With 3
and 4 vertices inside the target, header 4 draws one triangle for 3 vertices and
the whole rectangle for 4; header 5 draws one triangle and then three quarters of
the rectangle (a fan around vertex 0); header 7 draws one triangle for 3 and for 4
vertices (a leftover vertex is not drawn). Header 6 draws a line strip (four
vertices: three connected segments, 246 pixels at width word 2.0; two vertices: a
segment 4 pixels wide), the width word being a half width; header `e` draws
independent squares whose half extent is the size word; none stalls (GPU-Q31,
answered). The hardware divides x and y by w (w 2: a quarter of the area, w 0.5:
four times), rejects w <= 0, and does not compare z with w; vertices outside +-1
are clipped to the target.

Clip planes: with the output word `0xf0020004`, a negative x or y lane of `o5`
removes the primitive with no enable bit set, the z lane only with enable bit 20,
the w lane never alone, and enable bits 21..25 changed no lane's result, so the
earlier result (all four lanes negative draws nothing for every bit) came from the
x and y lanes; which output each plane reads is not found (GPU-Q30).

Frames with two or more primitives and no state packet between them did not
complete in any test (2 to 160 quads); with a state packet before the second
primitive two-quad frames completed ([MBX Lite](mbx.md#13b-drawing-state-on-the-device)).
Depth testing: the registers `0x674`, `0x6dc`, `0x610` and `0x85c` bit 19, set
together and each alone before a two-quad frame, left the geometry never done, but
that two-quad form stalls without them, so they are not shown to be the cause
(**Unknown**, GPU-Q16). Alpha test: functions 0..7 measured against reference
`0x80` follow exactly the GL order with an 8-bit reference. Blending against a
non-empty destination, logic ops and the partial colour mask are not established:
a state packet carrying only state word 0 between two primitives changed no blend
factor (128 combinations), logic op (16) or colour write (GPU-Q17). Polygon offset
is not established. From state-word bit flips: blend on with source ONE and
destination ZERO reproduces the colour, colour write off and source ZERO draw
nothing, depth function code 5 (NOTEQUAL) fails against an absent buffer, alpha
function code 3 (LEQUAL) with reference 0 rejects alpha 0.8. All 32 bits of state
word 0, all of state word 1 and the payload were flipped one at a time: bits
20..23 of state word 0 change nothing in a flat frame, bit 19 stops the render like
bit 18, and bits 19:17 are the texture stage count (counts 2
and 4 with no texture block sent stop the render; GPU-Q32; see
[MBX Lite](mbx.md#13b-drawing-state-on-the-device)).

## 5. Texturing

**OSOS** (observed): two texture units; formats ARGB1555, RGB565, ARGB4444,
LA88, A8/L8, ARGB8888, PVRTC 2 bpp and 4 bpp, two YCbCr orders; Morton-ordered
storage with y as the lowest bit, mip levels largest first, textures below 8
texels replicated; wrap repeat or clamp; nearest, linear, nearest-mipmap and
trilinear selection bits; level-of-detail bias; a per-unit
texture-environment descriptor; rectangle textures (level 0, clamp only) and
point-sprite coordinate replacement.

**Measured (device test).** An 8 x 8 texture, texel `(x, y)` = R `32x+16`,
G `32y+16`, B `0x80 + 8((x+y) & 7)`, A `0xff`, in Morton order, nearest
filtering, clamp, was sampled by the 2-D textured quad with the stage-11
program resident and state word 0 `0x22224e80`, over the rectangle (8, 4)-(40,
28). Both ARGB8888 (format 6) and RGB565 (format 1) textures drew 64 distinct
texels:

| Texel | Frame-buffer word | Reading |
|---|---|---|
| (7, 0) | `0xfff01000` | R lane 0, G lane `0x10`, B lane `0xf0` |
| (0, 7) | `0xff10f000` | R lane 0, G lane `0xf0`, B lane `0x10` |
| (5, 3) | `0xffb07000` | R lane 0, G lane `0x70`, B lane `0xb0` |

Sweeping each texel component over 0..255: red arrives exactly in the B lane,
green exactly in the G lane, and neither blue nor alpha reaches any lane (R lane
0, alpha lane `0xff`) for ARGB8888, with the same lanes in RGB565, ARGB1555 and
ARGB4444 (the RGB565 texture gave the 5-bit values expanded, `0xf7`, `0xf3`); LA88
puts L in the B and G lanes (R lane 0); A8 gave one value for all texels. The blue
is therefore not delivered by the OS-blit texture and environment words. State
word 0 `0x22224f80` drew nothing. The colour-mask field of texture word 0 (bits
8:5) accounts for the missing blue: each of the four texel bytes arrives in the
same byte of the frame-buffer word and bit n of the field zeroes byte n; the OS
value 1 zeroes the byte that holds texel blue (the R lane), value 0 delivers it
exactly (64 of 64 texels), value 8 zeroes the alpha lane, value 15 draws nothing.
The environment word `0x86086610` was varied one nibble at a time: nibbles 0..2
change only the alpha lane, nibbles 3..7 the G and B lanes ([MBX Lite](mbx.md#13a-textures)).
Whether texel alpha arrives is not separated (the test texture had alpha `0xff`
everywhere) (**Unclear**, GPU-Q15). Also measured (GPU-Q19): repeat wrap (code 0) repeats
exactly; the linear bit (word 1 bit 31) changes the sampled values; mip bit 29
selects the level that a 2 : 1 minification names while bit 30 alone stops the core
and bits 30 + 29 show level 0; format codes 8 and `0xe` draw 768 pixels (decode not
compared); two units draw with a product-like result. **Unknown**: trilinear blend,
PVRTC decode, the combiner, stride-mode textures, YCbCr. The 3-D path with a
textured primitive was not run.

## 6. Vertex programs and their limits

| Resource | Limit on the unit | Used by OSOS |
|---|---|---|
| Instruction slots | 8-bit slot numbers; one-instruction programs ran from slots 0, 100, 200, 253, 254 and 255 (the last with its range ending at slot 256), so all 256 slots are usable (device test); programs of 127 and 252 instructions ran and took time in proportion to their length, but their colour was not the expected one, so the most instructions in one stage is open | slots 0..118, 468 instructions, 54 pieces |
| Stages | up to 15, selected by a 16-bit enable mask in the primitive's output word | 15 stages (0 and 1 unused) |
| Loops | the stage loop field 19:16 of the range word runs the stage body N + 1 times with the temporaries kept (field 0, 1, 3 gave 1, 2, 4 passes; device test) | stages 8 and 9, once per light |
| Constants | 128 vectors; index wraps at 128; a constant never written reads 0 and a written one persists between frames (device test); a relative index sum from 0 to 190 wraps modulo 128, a sum of 195 or more or below 0 reads 0 | `c0`..`c102` |
| Temporaries | `r0`..`r13` hold values; `r14` and `r15` read 0 after a write (device test) | `r0`..`r13` |
| Inputs | 8 (`v0`..`v7`); an input the layout does not name reads (0, 0, 0, 0); a three-value input arrives with w = 1 (device test, `v1`, `v3`..`v7`) | `v0`..`v5`, `v7` |
| Outputs | 6 (`o0`..`o5`); `o6` write ignored; `o2`, `o4`, `o5` written with a constant did not change the colour, `o3` carries the unit-0 texture coordinate (device test) | `o0`..`o5` |
| Sources per instruction | 3; one constant index (with optional `a0` offset) per instruction | |
| Address register | one, loaded by `arl`; usable 3 instructions later (distance 1 and 2 stop the vertex processor, for a temporary and a constant source; distance 3 to 5 work, also in stage 9); a0 from 0 to 190 reads the constant modulo 128, 195 and above or negative reads zero, a0 = -1 reads zero with the vertex drawn; distance 1 and 2 stop the vertex processor in stage 9 as well (device test) | light-loop addressing |
| Precision | IEEE single (24-bit significand, overflow to infinity from 2^128, results below 2^-126 read as 0), `mad` not fused (product rounded to nearest), an add rounds to nearest with ties to even, a denormal add result reads 0, `lg2` reads a denormal operand as 0 and a denormal constant times 2^100 and two denormals added (normal sums) read 0, a zero times an infinity is a nan, comparisons order -0 < +0 and nan above +inf, negative nan below -inf; colour output stored as floor(256 c) minus 1 above 128 (device test); transcendental accuracy better than 4e-6 at the points tried | |
| Flow control | none: instructions 0x00, 0x15..0x1f write no register and have no other observable effect (no flow, `a0`, `o0`, constant or GPU-register effect; device test) | none |

Lights: 8, each with a 7-vector record (`c27 + 7n`); directional lights run
through stage 8 once each, positional and spot lights through stage 9; 6 user
clip planes (`c93`..`c98`); 2 texture units; point sprites and point-size
arrays; matrix palette (the CPU applies the palette; the program uses the
projection only); fog linear, exp and exp2.
Compiled program containers (magic `VGP `) can supply their own instruction
list and are loaded through the same packets; none exists in any image of this
unit, and no compiled program has run on the hardware.

## 7. Parameter memory, page table and address space

| Item | Value | Evidence |
|---|---|---|
| Device address space | 32 MiB (25 bits); every address in registers and command words is a device address | observed |
| GPU page table | 8 directory words at `0x3b001000`..`0x3b00101c`, one per 4 MiB; each page table 1,024 entries of 4 KiB; an entry is the physical page address (no flag bits seen) | observed; device test: with all eight directory words pointing to one page table the core read and wrote through it |
| MMU control `0x3b001020` | bit 0 enable, bit 8 flush trigger (reads back 0); read 0 before, `0x01010001` after enable and a flush with `0x1024 = 0`, `0x1028 = 0x2000`; bit 24 is not a busy flag: it stayed set for 100 ms and was cleared at once by the next flush of any range (`5..5`, `0..0x1fff`, `0x100/0x1ff`, `0x100..0x100`, each leaving `0x00010001`); bit 16 stayed set | device test. **Unclear** (GPU-Q24): whether bit 24 records a flush range ending at `0x2000` or the first flush after enabling; what bit 16 records; page-table entry flag bits |
| MMU flush and a changed entry | a page-table entry changed from one arena page to another without a flush: the next frame still wrote the old page (72 px there); after a flush with `0x1024 = 0x1028 = 0x100` the old page received nothing and the new page's first 2 KiB read zero; two later steps (entry changed back and a flush `0..0x1fff`; entry changed with the MMU switched off and on and no flush) also left the old page empty and the new page zero | device test, one run. **Unclear**: where the pixels went after the flush; whether `0x1028` is a physical page number as in the OS routine (the test wrote `0x100`, not the real physical page) |
| Parameter memory | 4 KiB granularity, one extra page, cap 8 MiB in OSOS; 128 KiB (a seed page and 31 pages) on the unit; a 16 KiB page table and a 520-byte auxiliary buffer; seed of 26 words | observed; device test (set-up accepted, status bit `0x40` appeared) |
| Exhaustion | event `0x20` makes OSOS continue as a partial render | observed; device test: 160 quads with the FIFO occupancy polled to 0 before each quad raised `0x20` after 67 quads at 3 pages and 134 quads at 5 pages (33.5 quads per page after the seed page for this scene) and the occupancy field then stayed at 7: the core stopped taking the stream and geometry done never came; 160 unpaced quads at 6 pages left the status 0 and the occupancy 0; 160-quad scenes at 31 and 7 pages and an 8-quad scene at 3 pages raised no `0x20`; 160 unpaced quads stopped the unit on USB with 3 pages (twice) and 5 pages, not with 6, 7 or 31. **Unclear** (GPU-Q25): what releases the core after `0x20` (acknowledge, growth buffer, restart), which was not run |
| Context | two hardware slots; per-target context buffer, a slot word, a 520-byte auxiliary area and two tile lists of `8 * X * Y` bytes | observed; device test: a second slot (`+0x810 = 1`, `+0x81c = 1`, `+0x6ec = 1`) rendered a second scene; store (`+0x814`) and load (`+0x818`) each raise status `0x100`; the render after the load showed the second scene because both scenes shared one tile list, so a restore of vertex state is not shown (GPU-Q29) |
| Allocation | OSOS hands out device pages from a running counter and rejects a range ending above `0x2000000`; CPU buffers are used through the uncached alias | observed |

## 8. Per-frame command flow

1. New context in a slot: `+0x810 = slot`, `+0x81c = 1`, wait for status `0x100`, acknowledge.
2. Geometry start: set `+0x85c` (keeping bits `0x388`), write the six geometry pairs (`0x840`, `0x844`, `0x84c`, `0x850`, `0x854`, `0x858`), `+0x800 = 1`.
3. Vertex-program set-up and scene words to FIFO A: range words, instruction packets, constant packets, state words, clip rectangle, primitive headers, vertex words; batch markers to FIFO C; `0xf0000000` ends the scene.
4. Geometry done: status `0x10`; acknowledge it.
5. Render: select the slot at `+0x6ec`, write the 20 render pairs; completion is both events `0x4` and `0x40`.
6. The frame buffer holds the image; the CLCD can scan it out.

Measured per frame on the unit: the sequence completed in 13 ladder frames and
in 96 of 99 program frames (three stalled in the vertex processor), with the
status values in section 9. Details and addresses: [MBX Lite](mbx.md#12-one-frame-as-register-traffic) and the
[driver walk-through](submission-driver.md).

## 9. Completion events and status bits

Status register `0x3b00012c`, enable `0x130` (0x8775 after OSOS bring-up),
acknowledge `0x134`.

| Bit | Seen on the unit | OSOS handler action |
|---|---|---|
| `0x100` | alone after a new-context write; also after a context store (`+0x814`) and load (`+0x818`) | state flag for context transfers |
| `0x10` | alone after the end-of-scene word `0xf0000000` (geometry done) | marks the tile list ready |
| `0x40` | after the parameter-memory set-up; with `0x4` after render | second half of render done |
| `0x4` | in `0x4c` after render (bits `0x40`, `0x08`, `0x04`); acknowledged with mask `0xc` | first half of render done |
| `0x8` | in `0x4c` | cleared with `0x4` |
| `0x80` | with `0x40` (`0xc0`) after a write of 1 to `+0x834` (the register walk's leftover) | not handled by name |
| `0x20` | raised by a full parameter memory (device test, 67 quads at 3 pages, 134 at 5); a CPU store also sets it | parameter memory exhausted |
| `0x400` | the window-B tail `0xf0000000`, 6 x `0x70000000` | calls a listener (command-FIFO completion) |
| `0x1`, `0x2`, `0x200` | only by a CPU store of the bit to `0x12c` (also with enable 0) | `0x1` pumps the command rings; `0x200` sets a flag nobody reads |
| `0x8000` | cannot be stored; reads set with a pending enabled bit when the enable word has bit 15 set | no handler: summary bit |

`+0x130` holds only bits `0x87ff`. Status measurements polled the register. The
interrupt line itself was read at the interrupt controller (VIC1 raw bit 21,
interrupt 53) around a frame: with the enable word `0x8775` it was 0 at idle, 1
at geometry done and render done, 0 after the acknowledge; with enable 0 it
stayed 0 (level, status AND enable with these two enable words; whether enable bit 15 matters was not tested at the controller). No handler ran in these reads; a driver with enable `0x8775` received three interrupts per frame and one with single-event enables and no bit 15 none at its first wait (GPU-Q28). The
poll of `0x39400004` precedes the status read in the OS handler; the word read 0
at every point of a frame job. `0x3d500400` and `0x3d500404` are plain read/write
words (stores of 0 and 1 stick, no effect on frames or status); `0x39400000` (5,
8, 0) did not move. Their identities remain unresolved (GPU-Q23).

## 10. Throughput

No pixel rate, vertex rate or instruction rate was measured. Observed waits
(32 x 16 and 64 x 32 frames, 72 and 288 drawn pixels, polling from the CPU):

| Wait | Typical | Range |
|---|---|---|
| new context to status `0x100` | under 1 us | 0 to 1 us (256 us in one early run) |
| end-of-scene word to geometry done | under 2 us | 0 to 3 us in stage 2 (2 of 354 further frames 38 and 115 us; a stage-9 program 118 to 121 us); 3.25 ms once in an early run, not seen again in 102 repeated frames (**Unclear**, GPU-Q26) |
| render registers to `0x4c` | 16 us | 1 to 85 us |

A full test script (16 reset cycles of 500 us on and 500 us off, set-up, two
frames, readback) took 23 ms, 16 ms of it reset delay. The per-frame figure
does not bound the core's throughput: the frames contain two triangles each.
Instruction timing (GPU-Q13): in a one-quad frame the geometry-done wait grows by about 0.108 us per dependent `add` (1 add 0 to 1 us; 125 adds 13 to 14 us; 250 adds 27 to 29 us in most of 64 frames each, with occasional waits of 41 to 460 us); the draw-complete wait after it stayed 17 to 18 us. Frames of 2 or more identical quads (8 adds; 2, 3, 4, 6, 8, 12 and 24 quads) and frames of 24 quads with programs of 8 to 250 instructions did not complete (geometry done never appeared in 200 ms), while a one-quad frame and two different overlapping quads did; the common factor found is two or more primitives without a state packet between them (section 4), not the instruction count. The colour of the 125- and 250-add chains read 255 where the exact sum is 0.5; chains of 16 to 125 adds into a temporary no instruction had written gave a constant 3 times the exact excess at every length (1 and 8 adds gave 1 times), so the cause is a constant factor, not a length limit (**Unclear**: whether temporaries keep the previous vertex's value or a longer stage body runs three times). A 115-instruction user program drew correctly. Per-frame timing of a driver waiting on the interrupt (240 x 376 target): 298 primitives and 7,181 words 2.38 ms to geometry done and 2.07 ms to render done; 19 primitives and 3,010 words 1.58 and 2.18 ms; a lit terrain strip of 348 triangles 2.80 and 2.39 ms, of 851 triangles 4.86 and 2.69 ms.

## 11. What is unproven

- Texel alpha delivery and the environment word's nibble decoding (GPU-Q15); trilinear, PVRTC
  decode, combiner (GPU-Q19).
- Depth buffer format, depth functions other than LESS and GREATER (GPU-Q16), blend factors against a destination, logic op, partial colour mask (GPU-Q17),
  fog, lighting, polygon offset, anti-aliasing (GPU-Q21).
- Targets larger than 200 x 120 (GPU-Q18).
- Fractional edge coverage (GPU-Q31); what lets a second primitive complete in a frame, and how many primitives a frame holds (state packet or other word).
- Whether interrupt line enable bit 15 gates the line (GPU-Q28), restore of vertex state by
  a context load (GPU-Q29), parameter-memory exhaustion (GPU-Q25), the smallest
  reset cycle count that recovers a stalled vertex processor (GPU-Q33).
- What remains open about the vertex processor, listed in
  [the instruction-set page](vgp-lite-isa.md#9-open-questions) (the cause of the
  GPU-Q03 stall and the index-sum limit between 191 and 194, the multi-quad stall,
  the factor of 3 in long chains and the stage size of GPU-Q13, `inf - inf` and the
  denormal operands of GPU-Q10 and GPU-Q11).

## 12. Open questions

| ID | Question and status | Where |
|---|---|---|
| GPU-Q01 | Effect of opcodes `0x00` and `0x15`..`0x1f`. **Answered**: nothing observable beyond the missing write (flow, `a0`, `o0`, a constant, a neighbouring register and 101 GPU registers unchanged; 12 codes, 7 programs each). | 6 |
| GPU-Q02 | Flow control and the loop field. **Answered**: no flow-control instruction; the range-word loop field N runs the stage body N + 1 times with temporaries kept. | 6 |
| GPU-Q03 | The stop when `a0` is read one or two instructions after `arl`. **Partly answered**: stalls at distance 1 and 2 also in stage 9, for both sources; index sums wrap modulo 128 up to 190, 195 and above read zero. **Open**: the cause; the limit between 191 and 194. | 6 |
| GPU-Q04 | A relative read with `a0` = -1. **Answered**: reads zero, vertex drawn. | 6 |
| GPU-Q05 | Register `r14`. **Answered**: reads 0 after a write (as `r15`). | 6 |
| GPU-Q06 | Word 1 bit 13. **Answered**: it is bit 5 of the constant index. | 6 |
| GPU-Q10 | Nan and infinity. **Partly answered**: a nan is told apart from an infinity in comparisons (nan above +inf, negative nan below -inf), `lit` with x <= 0 gives z = 0. `0 x inf` and `inf x 0` compare as a positive nan, `-0 x inf` and `0 x -inf` as a negative nan or -inf. **Open**: `inf - inf`. | 6 |
| GPU-Q11 | Rounding and denormals. **Partly answered**: the add rounds to nearest, ties to even; a denormal add result is flushed, `lg2` reads a denormal operand as 0; a denormal constant times 2^100 and two denormals added with a normal sum read 0, so a denormal operand is not used as itself in every pairing. **Open**: which operand form reads as 0, and the other opcodes. | 6 |
| GPU-Q13 | Instruction timing and stage size. **Partly answered**: about 0.108 us per dependent instruction. The colour excess of long chains is a constant factor of about 3. **Open**: the multi-quad stall, the cause of the factor, the most instructions in one stage. | 10 |
| GPU-Q14 | The clip-to-pixel mapping. **Answered**: the earlier quarter area came from an extra zero word in the state packet; mask `0xb3` with ten words gives the exact formula rectangle on every target and tile plan; `0xf3` with eleven words (a zero `+0xe0` word) does too, except that a quad larger than a 64x32 target lost its last 8 rows. | 4 |
| GPU-Q15 | The texel's blue value. **Answered**: the colour-mask field (texture word 0 bits 8:5) zeroes byte n for bit n; the OS value 1 zeroes blue, value 0 delivers it. **Open**: texel alpha delivery; the environment word's nibble decoding (nibbles 0..2 alpha lane, 3..7 colour lanes). | 5 |
| GPU-Q16 | Depth buffer. **Partly answered**: the test works inside one frame: with `0x6dc = 0x3f800001` function LESS shows the nearer of two quads in both draw orders, unwritten LESS draws nothing and GREATER draws everything; no depth word reached memory and nothing carries to the next frame; `0x674`, `0x85c` bit 19 and `0x610` (two forms) change nothing, `0x610` = `(tiles across - 1) << 7 \| 3` blanks every frame. **Open**: any memory buffer and its format, other functions, the role of the `0x6dc` value and bit 0. | 4 |
| GPU-Q17 | Blending, alpha test, logic ops, colour mask. **Partly answered**: alpha test functions 0..7 follow the GL order against reference `0x80`. **Open**: blend factors, logic ops and colour write off had no effect through a mask-1 state packet before a second primitive, and the three-quad frames meant to retest them did not complete; destination factors, logic-op codes and partial mask unmeasured. | 4 |
| GPU-Q18 | Targets with several tiles. **Answered** up to 200 x 120 (both tile plans exact); larger sizes not run. | 2 |
| GPU-Q19 | Other texture formats, filters, mipmaps, wrap modes, environment, two units. **Partly answered** (section 5: wrap repeat, linear bit, mip bits, format codes 8 and `0xe`, two units). **Open**: trilinear, PVRTC decode, combiner. | 5 |
| GPU-Q20 | 16-bit frame-buffer formats. **Answered**: both draw; `0x01` is 5-6-5 with R in bits 4:0, `0x13` is 4-4-4-4 with R in bits 3:0 and A in 15:12. | 2 |
| GPU-Q21 | Anti-aliasing. **Open**: no coverage blending seen; the registers (`0x644 = 0xc` alone included) blank the frame; a plain slanted quad has binary edges (185 pixels of one value). | 2 |
| GPU-Q22 | Sources of the status bits. **Answered**: `0x80` and `0x400` have hardware sources (write to `+0x834`, window-B tail); `0x1`, `0x2`, `0x200` and `0x8000` were only set by CPU stores; `0x20` is also raised by a full parameter memory (GPU-Q25). | 9 |
| GPU-Q23 | The blocks at `0x39400000` and `0x3d500400`. **Answered** as far as behaviour: static words and two plain read/write words with no effect; identities not named. | 9 |
| GPU-Q24 | MMU control bits and flush. **Partly answered**: bit 24 is not a busy flag; a changed entry needs a flush. **Open**: what sets bit 24, bit 16, entry flags, where the pixels went after the flush. | 7 |
| GPU-Q25 | Parameter-memory exhaustion. **Partly answered**: paced scenes raise `0x20` after 67 quads at 3 pages and 134 at 5 pages and the core then stops taking the stream; 160 unpaced quads at 6 pages leave no status; no scene completed (two or more primitives without a state packet stall); 160 unpaced quads stop the unit on USB at 3 and 5 pages, not at 6, 7 and 31. **Open**: what releases the core after `0x20` and whether a frame then completes; 16 and 32 quads at 3 pages. | 7 |
| GPU-Q26 | The 3.25 ms geometry wait. **Answered**: it did not reproduce; 102 repeated one-quad frames of one stage-2 program waited at most 1 us, so it depended on the earlier set-up. | 10 |
| GPU-Q27 | Which program residency a draw needs. **Answered**: stage 11 instructions are needed, slot positions do not matter; an empty scene draws nothing. | 3 |
| GPU-Q28 | Interrupt-driven completion. **Partly answered**: the line follows status AND enable with enable words `0x8775` and 0; a driver's handler received three interrupts per frame with `0x8775`. **Open**: whether enable bit 15 gates the line (follow-up: VIC1 raw bit 21 with enable `0x8775`, `0x0775`, `0x8054`, `0x0054`). | 9 |
| GPU-Q29 | Context store and load, two slots. **Partly answered**: a second slot renders; store and load raise `0x100`. **Open**: whether a load restores vertex state. | 7 |
| GPU-Q30 | Perspective divide and clipping. **Partly answered**: negative `o5` x and y remove the primitive with no enable bit, z only with bit 20, w never alone; bits 21..25 changed nothing; `o4`, `o6`, `o7` never clip, a write to `o8` draws nothing. **Open**: what bits 21..25 read. | 4 |
| GPU-Q31 | Primitive types. **Answered**: with 3 and 4 vertices headers 4, 5, 7 draw 256 / 512, 256 / 384, 256 / 256 pixels; header 6 draws connected segments; `e` independent squares. | 4 |
| GPU-Q32 | Header and state-word fields. **Answered** for all 32 bits of state word 0 (bit 19 stops the render like bit 18; bits 20..23 change nothing in a flat frame; bits 19:17 are the texture stage count), state word 1 and the payload. **Open**: what bits 3 and 5 of state word 0 do. | [MBX Lite](mbx.md#13-scene-words-in-window-a) |
| GPU-Q33 | Recovery after a stalled vertex processor. **Answered**: 16 reset cycles plus `+0x85c = 0x80` recover it (one cycle gives events but no pixels). **Open**: the smallest count between 2 and 15. | 11 |
| GPU-Q34 | Clock gating and power-down. **Answered**: the core's state was retained for 1 s with the three clock gates closed. | 11 |

## 13. Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Format codes 1, `0x13`, `0x14` map to register values 1, 2, 6 and 2, 2, 4 bytes per pixel | `osos mem:0x0819a25c`, `0x0824b464`, `0x081e35e0` | observed | surface-info query and plan builder | — |
| Word in format `0x14` holds A:B:G:R (bytes R, G, B, A in memory); vertex word `0xff3366cc` (A, R, G, B) gives buffer word `0xffcc6633`; the colour channels are not exchanged (vertex R = buffer R in bits 7:0), the byte order of the two words is reversed | 2-D fill and texture frames; 16-bit fills (R fill `0xffff0000` gives R bits) | device test | 4 fills | — |
| Formats `0x01` (5-6-5, R 4:0) and `0x13` (4-4-4-4, R 3:0, A 15:12) draw fills and quads | R, G, B, white fills and one quad in each | device test | one quad colour | — |
| Targets up to 200 x 120 (25 x 8 tiles) draw exactly with both tile plans; fills write the rectangle only | 5 target sizes | device test | no larger target | GPU-Q18 |
| Empty scene leaves the frame buffer unchanged in all three codes | 3 clears | device test | background `0x80c04020` | whether any clear draws |
| 2-D fill draws exactly (768 of 768) only with stage 11 resident, at any slot position tried; a stage-2 program, an erased descriptor or nothing draws nothing; an empty scene draws nothing | 3 fills without, 1 with, 8 residency frames | device test | format `0x14`, 64 x 32 | — |
| 3-D pass-through quad covers exactly the viewport-formula rectangle with the words the state mask selects (`0xb3`: ten words; `0xf3` with `+0xe0` = 0: eleven), no half-pixel bias, both tile plans | boxes, off-centre boxes and halved and doubled viewport scales on 32 x 16 and 64 x 32 | device test | one quad per frame | — |
| An extra zero word before the viewport block shifts the six viewport words by one and reproduces the earlier 72 of 288 and 288 of 1,152 pixel rectangles | state packets with and without the word | device test | same frames | — |
| State-word bit flips: blend ONE/ZERO reproduces the colour, colour write off and source ZERO draw nothing, depth function 5 fails without a buffer, alpha function 3 with reference 0 rejects alpha 0.8; state word 0 bit 18 stops the render, bit 19 likewise, bits 20..23 change nothing; alpha function 0..7 follows the GL order against reference `0x80`; a mask-1 state packet before a second primitive changes no blend factor, logic op or colour write; payload bit 27 stops the geometry | 32 of 32 bits of state word 0; 16 alpha-test frames; 145 two-primitive frames | device test | one flip per frame; alpha never equal to the reference | destination blend, logic op, partial mask (GPU-Q17) |
| Headers 4, 5, 7 draw 190, 120, 145 pixels; 6 draws lines and `e` points; none stalls; with 3 and 4 vertices: 256 / 512, 256 / 384, 256 / 256; header 6 connected segments (246 px); `e` independent squares | 13 + 11 frames | device test | one rectangle of vertices | line joins and ends |
| x and y are divided by w; w <= 0 draws nothing; no z-versus-w rejection; negative `o5` x and y remove the primitive with no enable bit, z only with bit 20, w never alone; bits 21..25 change nothing; `o4`, `o6`, `o7` never clip with any bit and a write to `o8` draws nothing | 10 divide frames, 12 + 42 + 31 scripts of plane frames | device test | one program writing one output | what bits 21..25 read (GPU-Q30) |
| Depth registers set together (3 variants) and each alone (7 frames): a two-quad frame never completes, the same form stalls with normal registers; with one primitive per frame and with a mask-1 packet and marker between two quads the depth test works with `0x6dc = 0x3f800001` and only in the frame (46 + 28 frames); anti-aliasing registers: frames complete and draw nothing | 3 + 7 + 8 + 74 frames | device test | depth buffer format not seen | other depth functions, any memory buffer (GPU-Q16, GPU-Q21) |
| Textured quad: sweeps of each texel component give red to B lane, green to G lane, no blue and no alpha with colour mask 1, in ARGB8888, RGB565, ARGB1555, ARGB4444; LA88 to B and G lanes; colour-mask field bit n zeroes byte n (mask 0 delivers blue, 15 draws nothing); environment nibbles 0..2 alpha lane, 3..7 colour lanes; `0x22224f80` draws nothing | sweep frames, 8 x 8 texture; 16 mask + 17 environment frames | device test | nearest, clamp; texture alpha `0xff` everywhere | texel alpha, nibble decoding (GPU-Q15, GPU-Q19) |
| Vertex-program limits (slots 0..255, 128 constants, never-written constants 0, unsent inputs 0, bank 3 fixed vector, `a0` range and arl distances, loop field, no-result opcodes without side effects, `r14`, word 1 bit 13, single-precision format with nearest-even add rounding, 8-bit colour rule) | 99 test programs and single-case programs of the vertex-program question tests (all but the long add chains and the denormal operands of add and mul byte-exact against the reference rules) | device test | listed in [the instruction-set page](vgp-lite-isa.md) | cause of the Q03 stall, Q13 (multi-quad stall, factor of 3 in long chains, stage size), Q11 |
| OSOS uses 54 pieces, 15 stages, 468 instructions, constants up to `c102`, 8 lights, 6 clip planes, 2 texture units | tables `osos mem:0x0843ec94`, `0x0843eb54` and the upload and constant routines | observed | the built-in tables | compiled programs |
| Parameter-memory set-up raised `0x40`; new context `0x100`; geometry done `0x10`; render `0x4c`; `0x80` by a write to `+0x834`; `0x400` by the window-B tail; `0x1`, `0x2`, `0x200` only by CPU stores (`0x20` also by a full parameter memory) | status at each wait | device test | 2 set-up runs, 13 ladder frames, 99 program frames | hardware sources of `0x1`, `0x2`, `0x200`, `0x8000` (GPU-Q22) |
| Waits: render 16 us typical (1 to 85), geometry done 0 to 1 us for 352 of 354 stage-2 frames and 102 repeated frames, growing 0.108 us per dependent instruction in long programs (13 to 14 us at 125, 27 to 29 us at 250 instructions); the 3.25 ms wait did not repeat | poll times of 98 + 54 + 22 program frames, one-quad frames and 3 x 64 repeated frames | device test | one-quad frames | GPU-Q26, GPU-Q13 |
| GPU MMU works through eight directory words and one page table; control `0x01010001` after enable and flush; bit 24 stays set for 100 ms and is cleared by the next flush; a changed entry is ignored until a flush | 3 runs | device test | one unit | GPU-Q24 |
| Parameter-memory exhaustion: 160 quads at 31, 7 (paced, unpaced) and 3 pages and 8 quads at 3 pages raised no `0x20` and no status; 160 paced quads raised `0x20` after 67 quads at 3 pages and 134 at 5 pages and the occupancy stuck at 7; 160 unpaced quads at 6 pages left no status; 160 unpaced quads stop the unit on USB at 3 pages (twice) and 5 pages, not at 6, 7 or 31 | 13 runs | device test | one scene shape | what releases the core after `0x20` (GPU-Q25) |
| Frames of two or more primitives without a state packet between them (2 to 12 identical quads, 8 and 160 quads, two depth quads) never raise geometry done at 3, 7 and 31 pages, paced or not; two-quad frames with a state packet before the second complete (145 frames, and 28 with a mask-1 packet and marker); three quads and two quads with no marker stall too | 19 + 22 stalled scripts or frames, 173 completed frames | device test | one vertex layout for the stalls | what lets the second primitive complete |
| Second context slot renders a second scene; store and load raise `0x100` | context frames | device test | shared tile list | GPU-Q29 |
| Interrupt line 53 follows status AND enable (VIC1 raw bit 21); a driver with enable `0x8775` received 3 interrupts per frame, one with single-event enables and no bit 15 received none at its first wait | raw VIC read around frames, enable `0x8775` and 0; three driver programs | device test | the drivers differed in more than bit 15 | whether bit 15 gates the line (GPU-Q28) |
| Closing the three clock gates for 1 s left identity, MMU control, `+0x85c` and the next frame unchanged; 16 reset cycles recover a stalled vertex processor, one does not | gate and recovery runs | device test | one unit | cycle count between 2 and 15 (GPU-Q33, GPU-Q34) |
