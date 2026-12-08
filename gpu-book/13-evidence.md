# Chapter 13 — Evidence: outcomes

<a id="evidence-outcomes"></a>

The outcomes of the device experiments of [chapter 12](12-experiments.md) and of the analysis of the original
firmware, by family, with the measured values. This chapter holds the numbers; what they are taken to show is in
[chapter 14](14-evidence-interpretation.md), the hazards and the contradicted readings in
[chapter 15](15-device-findings.md).

## 13.1 Original-firmware observations

The firmware outcomes are addresses and control flow in the iPod OS image `osos`; `mem:` addresses are execution
addresses of the scatter-loaded image.

| Topic | Outcome | Findings |
|---|---|---|
| Identity | the probe at `osos mem:0x08299ff4` accepts the form with word `0xb105f00d` (part `0x910` type 1, `0x930` type 2) and the form with `+0xf00` top byte 1 | G-06 |
| Clocks | three active-low gates, bits 7, 6, 5 of `0x3c500068`, OS IDs `0x3c`, `0x3d`, `0x3e` | G-04 |
| Initialisation | state, threads, identity, command handlers, 16 resets, `+0x85c`, interrupt, enable `0x8775`, buffer manager, power callbacks, bus words | G-09 |
| Interrupt | source 53 = VIC1 bit 21, table entry `0x2200e9f0` = `0x082a8071` | G-15 |
| Parameter set-up | six ordered pairs; seed of 26 words | G-34, G-36 |
| Contexts | two slots, masks `0x01ffff00` and `0x01ffc000` | G-27 |
| FIFO transport | fixed destination; window-B free-space formula and a seven-word tail | G-41, G-42 |
| Frame | new context, geometry pairs and `+0x800`, scene words, end word, 20 render pairs | G-55 |
| Vertex programs | 54 built-in programs, 468 instructions, 15 opcodes in use, range word and packet encodings | G-92..G-97 |
| Presentation | the CLCD scans out the frame the core renders into | G-122 |
| GL layer | query wrapper with an explicit context, thirty extension names | G-125, G-126 |

The bounds of each observation are stated in its finding; G-03, G-22, G-23 and G-99 rest on bounded searches.

## 13.2 Identity, reset and register read-back

| Item | Outcome | Findings |
|---|---|---|
| `+0xf00` / `+0xf10` | `0x01020003` / `0x01010504`; other identity words 0: second encoding, core type 2, revision 3, major 1, minor 5 | G-07 |
| Before reset | `+0x85c` = `0x8000`; `+0x12c`, `+0x130`, `+0x80`, `+0x1020` = 0 | G-12 |
| Reset | 16 cycles of `0x111` / 0 with 500 us waits, `+0x85c` = `0x80`; completed | G-11 |
| After reset, nonzero words of 652 | `+0x100` = `0x0000ffff`, `+0x104` = `0x000000ff`, `+0x140` = 2, `+0x61c` = 4, `+0x640` = `0x80`, `+0x85c` = `0x80`, `+0xf00`, `+0xf10` | G-12 |
| Write masks | all ones and zero written to the 80 words of `+0x600..+0x6fc` and `+0x820..+0x864` (except the start actions `+0x680`, `+0x6d8`) and the old value restored; the held bits are in [chapter 8](08-control-registers.md), section 8.9 | G-13 |
| Status after the register walk | `0xc0` (events `0x80` and `0x40`, both raised by the write to `+0x834`) | G-19 |
| Enable word | `0xffff` reads back `0x87ff`; `0x8775` reads back as written | G-17 |
| Gates closed up to 1 s | five closures (0 us, 1 ms, 10 ms, 1 s), no register access while closed: identity, MMU control (`0x01010001`), `+0x85c` (`0x001400e1`), `+0x130` and the next frame unchanged | G-05 |
| Script time | 23 ms, 16 ms of it reset delay | G-69 |

## 13.3 Status, events and the interrupt line

| Step or write | Status seen | Findings |
|---|---|---|
| new context, store (`+0x814`), load (`+0x818`) | `0x100`, within 3 ms | G-18, G-28 |
| parameter set-up | `0x40` | G-35 |
| end-of-scene word | `0x10` alone (geometry done) | G-18 |
| render | `0x4c` (`0x40`, `0x08`, `0x04`); acknowledged with `0xc` | G-18 |
| `+0x834` = 1 | `0xc0`; `0xd0` with `0x10` pending | G-19 |
| `+0x804` then `+0x808` = 1 | `0x10` with no scene sent; each alone and `+0x80c` alone: nothing | G-62 |
| window-B tail (instead of or after the end word) | `0x400`; the scene does not end; six `0x70000000` words alone: nothing | G-43 |
| CPU store of `0x1`, `0x2`, `0x20`, `0x80`, `0x200`, `0x400` | the bit is set, also with enable 0; bits `0x7ff` are storable, a store of `0xffff` reads `0x7ff` | G-20, G-21 |
| event sources | `0x1`, `0x2`, `0x200` seen only after a CPU store; no hardware source found for them or for `0x8000`; `0x20` is raised by a full parameter memory (section 13.4) | G-21, G-142 |
| CPU store of `0x8000` | not stored; reads set with a pending enabled bit when enable bit 15 is set | G-20 |
| `0x20` in the parameter-memory exhaustion runs | not raised in the first ten runs (two-primitive stall, or the unit froze and returned no status); raised by the paced runs at 3 and 5 pages (section 13.4) | G-21, G-66, G-142 |

Interrupt line (VIC1 raw bit 21, source 53): with enable `0x8775` it read 0 at idle, 1 at geometry done and at
render done and 0 after the acknowledge; with enable 0 it stayed 0. No handler ran (G-16). The VIC1 masked status
stayed 0 because source 53 was not enabled in the controller (G-131). Only the enable words `0x8775` and 0 were read. A driver that wrote `+0x130` with single events and no bit 15 received no interrupt at its first wait, at every start of three programs; with `0x8775` it received 3 interrupts per frame: 1,746 entries for 582 frames, 207 for 69 frames, 813 in a third run (G-143).

Bus words: `0x39400004` read 0 at every point of a frame and 1 once, at the end of a register walk;
`0x39400000` = 5, `0x39400008` = 8, `0x39400400` = 5, `0x39400404` = 1, `0x39400408` = 8; `0x3d500400` = 7,
`0x3d500404` = 0, `0x3d500408` and `0x3d50040c` = `0x200`; the other words read 0. `0x3d500400` and
`0x3d500404` stored 0 and 1 across the reset cycles and later test scripts with no effect on a frame; none of the
words moved with the core (G-24, G-25, G-130).

The occupancy field (`+0x12c` bits 23:16) read 0 within 1 us after each of 27 bursts of 84 window-A words and read
`0x80` after a stalled core had been fed a frame (G-26).

## 13.4 MMU, parameter memory and contexts

| Item | Outcome | Findings |
|---|---|---|
| MMU with eight directory words on one MMU level-2 table (1,024 four-byte entries, one per 4 KiB page) | the core read and wrote through it (three runs); control `0x01010001` after enable and a flush with `0x1024` = 0, `0x1028` = `0x2000` | G-31 |
| Bit 24 | set after that flush, still set 100 ms later, cleared at once by the next flush of any range (`5..5`, `0..0x1fff`, `0x100/0x1ff`, `0x100..0x100`, each leaving `0x00010001`); bit 16 stayed set | G-32 |
| Changed MMU entry | without a flush the next frame wrote the old page (72 pixels); after a flush `0x100..0x100` the old page received nothing and the new page's first 2 KiB read zero; two later steps left the old page empty | G-33 |
| Parameter set-up | seed page and 31 pages (128 KiB) accepted, `0x40` appeared | G-35 |
| Exhaustion runs, script ended | 160 quads at 31 pages, 160 quads at 7 pages (paced and unpaced), 8 quads at 3 pages: frame stalled (the two-primitive stall); no `0x20`, no other status | G-54, G-66 |
| Exhaustion, paced | 160 quads with the occupancy polled to 0 before each: 3 pages, polls 0 for 67 polls then `0x20` four times (after 67 quads) then `0x00070020` for 200 ms; 5 pages, 134 polls 0, then `0x20` four times, then `0x00070020`; geometry done never raised; the poll timeout ended each script | G-142 |
| Exhaustion, 6 pages unpaced | 160 quads written, status 0 at every later read (after the stream, after acknowledge, after `+0x800` = 1), occupancy 0, no `0x20`, no geometry done | G-142 |
| Unit froze | 160 unpaced quads at 3 pages (twice) and 5 pages: unit froze after the checkpoint before the frame; no status was read; not at 7 or 31 pages (the paced run at 7 pages: 27 waits, each within 1 us) | G-66 |
| Second slot | rendered a second scene (`+0x810`, `+0x81c`, `+0x6ec` = 1) | G-28 |
| Store and load | `0x100` each; the picture after the load equals the second scene (one shared tile list) | G-29 |

## 13.5 Frame-buffer formats, targets and 2-D fills

| Item | Outcome | Findings |
|---|---|---|
| Format `0x14` | word A:B:G:R; vertex word `0xff3366cc` gave `0xffcc6633` | G-71 |
| Format `0x01` | 5-6-5: R fill `0x001f`, G `0x07e0`, B `0xf800`, white `0xffff`; quad (0.2, 0.4, 0.6, 0.8) gave `0x9b26` | G-72 |
| Format `0x13` | 4-4-4-4: R fill `0xf00f`, G `0xf0f0`, B `0xff00`, white `0xffff`; quad gave `0xc963`; alpha 0.5 gave nibble 8 | G-72 |
| Targets | 16 x 16, 32 x 16, 64 x 32, 128 x 64, 200 x 120 (25 x 8 tiles) exact with both tile plans; fills write the rectangle only | G-73 |
| Empty scene, background `0x80c04020` | frame buffer unchanged in all three codes | G-75 |
| 2-D solid quad, no program uploaded | no pixel drawn | G-76 |
| The same quad after stage 11 was uploaded (slots 101..104, base `0x50`, `c84` = (7, 256/255, 7, 7)) | rectangle (8, 4)-(40, 28) exactly: 768 pixels, each `0xffcc6633` | G-76 |
| Residency forms | slots 0..3, 2..5, 101..104, 120..123 draw; stage-2 only, erased range word, nothing, or an empty scene: nothing | G-76 |

## 13.6 3-D quads, primitives, clipping and state

| Item | Outcome | Findings |
|---|---|---|
| Exact rectangle | with mask `0xb3` and ten words, or `0xf3` with `+0xe0` = 0 and eleven words, the quad covers the viewport-formula rectangle (for example x 4..27, y 2..13 on 32 x 16; 1,152 pixels on 64 x 32) on both tile plans; no half-pixel bias | G-51 |
| Quartered area | an extra zero word before the viewport block shifts it by one; the shifted block reproduces every earlier rectangle (72 of 288, 288 of 1,152) | G-52 |
| `0xf3` form | an oversized quad on 64 x 32 lost rows 24..31 | G-53 |
| Headers, six vertices | 4 = strip 190 px, 5 = fan 120 px, 7 = list 145 px | G-79 |
| Headers, 3 and 4 vertices | 4: 256 / 512 px, 5: 256 / 384, 7: 256 / 256 | G-79 |
| Lines and points | header 6 with four vertices: connected segments (246 px at width word 2.0); two vertices: a segment 4 px wide; `e`: independent squares of half extent the size word; no header stalled the core | G-79 |
| Divide and clipping | w 2 gives a quarter of the area, w 0.5 four times; w <= 0 draws nothing; z is not compared with w; vertices outside +-1 are clipped to the target | G-80 |
| Clip-plane word `o5` (output word `0xf0020004`) | negative x or y lane removes the primitive with no enable bit; z lane only with bit 20; w lane never alone; bits 21..25 changed no result | G-81 |
| Outputs `o4`..`o8` with bits 20..25 | `o4`, `o6`, `o7`: 512 of 512 pixels with every lane pattern and bit; `o5`: bit 20 lanes 0, 1, 2 remove alone, bits 21..25 lanes 0 and 1; `o8`: 0 pixels for +1, one lane -1 and all -1 | G-140 |
| Three quads, two quads without marker | the reference frame of 20 scripts (status `0x100`, then 0) and 2 runs of two quads with nothing between them did not complete | G-141 |
| Alpha test | functions 0..7 follow the GL order against reference `0x80`, alpha `0x40` and `0xc0` | G-82 |
| Blend, logic op, colour write | a mask-1 packet between two primitives changed no blend factor (128 combinations), logic op (16) or colour write | G-83 |
| State word 0 | blend ONE/ZERO reproduces the colour; colour write off and source ZERO draw nothing; depth function 5 fails without a buffer; alpha function 3 with reference 0 rejects alpha 0.8; bits 18 and 19 stop the render (status `0x8`); bits 20..23 change nothing in a flat frame; bits 19:17 are the texture stage count | G-78 |
| State word 1 and payload | word 1 bit 31 (alpha function 3) rejects; payload bit 18 draws nothing; payload bit 27 stops the geometry | G-78 |
| Depth registers, two-quad frames of the first round | `+0x674`, `+0x6dc`, `+0x610`, `+0x85c` bit 19 together (3 variants) and each alone (7 frames): the two-quad frame never completed (status `0x100`, then 0 after 200 ms) | G-84 |
| Depth, one primitive per frame | control (nothing written): LESS drew 0 of 128 pixels in 4 frames, GREATER 128 in 4 frames; `+0x6dc` = `0x3f800001`: LESS 128 in 4 frames; `+0x674`, `+0x85c` bit 19, `+0x610` = `0x30003` and `(X - 1) << 7 \| 2` as the control; `+0x610` = `(X - 1) << 7 \| 3`: 0 pixels in every frame, the reference frames included; depth words read back 0 in all 46 frames | G-138, G-139 |
| Depth, two quads per frame | mask-1 packet and marker 0 between the quads, 28 frames, all completed; depth off 184 pixels, the later quad on the overlap; LESS with `+0x6dc` = `0x3f800001`: 184 pixels, quad A (z 0.3) on the overlap in both orders; LESS without it: 0 pixels | G-138 |
| Anti-aliasing registers | frames complete and draw nothing, also on a doubled target and with `+0x644` = `0xc` alone; a plain slanted quad has binary edges (185 pixels of one value) | G-85 |
| Multi-primitive frames | 2 to 160 quads without a state packet: status stays 0 for 200 ms with the occupancy field 0; with a state packet before the second primitive: 145 frames completed | G-54 |

## 13.7 Textures

| Item | Outcome | Findings |
|---|---|---|
| 8 x 8 texture, texel `(x, y)` = R `32x+16`, G `32y+16`, B `0x80 + 8((x+y) & 7)`, A `0xff` | ARGB8888 and RGB565 drew 64 distinct texels; texel (7, 0) gave `0xfff01000`, (0, 7) `0xff10f000`, (5, 3) `0xffb07000` | G-87 |
| Component sweeps | red arrives in the B lane and green in the G lane, 256 of 256 exact; no blue and no alpha with the OS words (R lane 0, alpha lane `0xff`); same lanes for RGB565, ARGB1555, ARGB4444 (5-bit values expanded, `0xf7`, `0xf3`); LA88 puts L in B and G; A8 gives one value | G-87 |
| Colour-mask field, texture word 0 bits 8:5 | bit n zeroes byte n; value 0 delivers blue exactly (64 of 64); value 1 (the OS value) zeroes the R lane that holds blue; 8 zeroes alpha; 15 draws nothing | G-88 |
| Environment word `0x86086610`, one nibble at a time | nibbles 0..2 change only the alpha lane; nibbles 3..7 the G and B lanes | G-89 |
| State word 0 `0x22224f80` | draws nothing | G-89 |
| Wrap, filter, mip, formats | repeat wrap repeats exactly; the linear bit (word 1 bit 31) changes sampled values; mip bit 29 selects the level a 2 : 1 minification names; bit 30 alone stops the core (geometry done, render never) and bits 30 + 29 show level 0; formats 8 and `0xe` draw 768 pixels (decode not compared); two units draw a product-like result | G-90 |
| Output `o3` | carries the unit-0 texture coordinate (textured 0 0.224 0.333 0.796 against 0 0.024 0.035 0.796) | G-91 |

## 13.8 Vertex programs

First programs (99): 21 of 22 matched the model, 96 of 99 completed and 3 stopped the vertex processor (G-56,
G-102). The single-case programs gave these outcomes.

| Topic | Outcome | Findings |
|---|---|---|
| Opcodes `0x00`, `0x15..0x1f` | every program executed to its last instruction; no later instruction was skipped or gated; `a0`, `o0`, `c13` and the neighbouring register unchanged; 101 GPU registers unchanged after each frame (12 codes, 7 programs each, 24 + 84 programs) | G-103 |
| Loop field | 0, 1, 3 gave 0.098, 0.2, 0.4: N runs the stage body N + 1 times (1, 2, 4 passes) with the temporaries kept | G-104 |
| Scalar lane | `rcp` of `c3` with the identity swizzle 0.502 (lane w), with `.x` 0.251; `rcp`, `rsq`, `ex2`, `exp`, `log`, `lg2` read lane w with the identity swizzle | G-105 |
| `arl` | 2.7 gives 2, -0.6 gives -1, (1, 5, 2, 3) gives 1; `r12.y` of (1, 5, 2, 3) gives 5; the second of two `arl` wins | G-106 |
| `arl` distance | 1 and 2 stall (temporary and constant source, stages 2 and 9); 3, 4, 5 work (3 and 5 in stage 9) | G-107 |
| `a0` index | 129, 140, 160, 180 read `c1`, `c12`, `c32`, `c52`; 185 and 190 read `c57` and `c62`; 100, 127, 128 read `c100`, `c127`, `c0`; 195, 199, 200, 255, 256, -100, -129 gave all-zero frames; -1 reads 0 with the vertex drawn | G-108, G-134 |
| Slots and constants | slots 0, 100, 200, 253, 254, 255 (and range 255..256) run: all 256 slots usable; constants 0..127 read back; a never-written constant reads 0; upload to index 130 overwrote `c2`; `c60` persisted with no upload (0.647 0.545 0.451 0.349) | G-109 |
| Registers | `r13` holds 0.200 0.400 0.596 0.796; `r15` x, y lanes 0; `r14` 0.251; `o6` ignored | G-110 |
| Bank 3 | (0.749, 0, 0.502, 1) for indices 0, 1, 2, 15; `.wzyx` gives 1 0.502 0 0.749; negated and biased 0 0.624 0 0; same with base `0x10`, `c0` changed and in stage 9: a fixed vector (0.75, -0.75, 0.5, w >= 1) | G-111 |
| Encoding bits | word 0 bit 7 turned `mad` c0·c1 + c2 into c0·c1 - c2 (0 0 0.4 0.2); word 1 bit 31 ignored; bit 13 read `c32`; range bits 31:24 no effect (8 values; `c53`, `c100` with 0, 3, 6) | G-112 |
| Inputs and outputs | unsent input 0.251 through the bias (reads (0, 0, 0, 0)), sent 0.400 0.545 0.698 0.749; a three-word input has w = 1; `o2`, `o4`, `o5` did not change the colour 0.200 0.400 0.596 0.796 in eight cases | G-113, G-91 |
| Number format | 24-bit significand; exponent range of a single (overflow to infinity from 2^128, results below 2^-126 read 0); `mad` not fused, product rounded to nearest; add ties to even (pattern 2, 2, 2, 1); denormal add result 0; `lg2` denormal operand 0; a denormal constant times 2^100 and two denormals with a normal sum read 0 | G-114, G-136 |
| Special values | `rcp(+-0)` = +-inf; `rsq(+-0)` = +inf; `rsq` and `lg2` use the absolute value; `lg2(0)` = -inf; `rcp` and `rsq` of infinity 0; `ex2` exact from -126 to 127; `lit` 0^0 = 0, third lane 0 for x <= 0 | G-115 |
| Ordering | -0 < +0, nan above +inf, negative nan below -inf; `sge` complements `slt` | G-116 |
| Zero times infinity | (0, -0, 0, inf) x (inf, inf, -inf, 0) compared with +inf and -inf: lanes false, true, true (positive nan) / true, false, false / true, false, false / false, true, true | G-135 |
| Opcode samples | `exp` = (2^floor x, x - floor x, 2^x, 1), `log` = (floor log2 abs x, abs x / 2^floor, log2 abs x, 1), `frc` = x - floor x per lane; `slt` of (0.2, 0.2, 0.6, 0.6) with (0.2, 0.4, 0.6, 0.8): 0 1 0 1, swapped 0 1 0 0; `exp` of 1.5: 0.502 0.125 0.706 0.251; `log` of 3: 0.251 0.376 0.396 0.251; `frc` of (1.25, 2.5, -0.25, 3.75): 0.25 0.5 0.75 0.75; `lg2` 3.75 gave 0.737 | G-117 |
| Colour conversion | 512 ramp values exact: byte = floor(256 c) up to 128, minus 1 above; nan stores 255 | G-118 |
| Accuracy | `rcp`, `rsq`, `ex2`, `exp`, `log` within one output step (3.8e-6 after a gain of 1024) at five operands | G-119 |
| Pass-through | stage 11 forwards `v2` and `v3` (768 of 768 pixels `0xffcc6633`) | G-120 |
| Long programs | 127 and 252 instructions ran and took time in proportion to their length, with an unexpected colour; 125 and 250 add chains gave 255 where the sum is 0.5 | G-121 |
| Chains into an unwritten temporary | bytes 38, 44, 56, 56, 70, 79 (scale 0.25) and 56, 81, 128, 129, 184, 222 (scale 1.0) for 16, 32, 63, 64, 100 and 125 adds, against bias byte 32: excess 3.0 times the exact chain (2.94 to 3.17) | G-137 |
| User programs in a driving program | a 115-instruction program, an `arl` from an input register, mixed built-in and user programs with packets between primitives, the depth test with `+0x6dc` and shader texture coordinates in `o3` drew correctly (visual check) | G-145 |

## 13.9 Timing

| Wait | Outcome | Findings |
|---|---|---|
| new context to `0x100` | under 1 us (256 us once) | G-67 |
| end word to geometry done | 0 to 3 us in stage 2 (2 of 354 further frames: 38 and 115 us); a stage-9 program 118 to 121 us; 3.25 ms once, not seen in 102 repeated frames | G-67, G-68 |
| render pairs to `0x4c` | 16 us typical, 1 to 85 | G-67 |
| per dependent `add` | about 0.108 us: 1 add 0 to 1 us, 125 adds 13 to 14 us, 250 adds 27 to 29 us in most of 64 frames each, occasional 41 to 460 us; draw-complete wait 17 to 18 us | G-68 |
| scenes on a 240 x 376 target, driver waiting on interrupt 53 (means; interrupt-driven, no expired wait) | stream start to geometry done / render start to both render events: 298 primitives, 7,181 words, 582 frames 2.38 / 2.07 ms; 19 primitives, 3,010 words, 69 frames 1.58 / 2.18 ms; terrain strip 348 triangles 2.80 / 2.39 ms, 851 triangles 4.86 / 2.69 ms | G-144 |

## 13.10 Recovery

The recovery trials after a stalled vertex processor (G-65) and their outcomes are in the recovery table of
[chapter 15](15-device-findings.md), section 15.1.2.
