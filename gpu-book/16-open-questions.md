# Chapter 16 — Open questions

<a id="open-questions"></a>

Every point that the other chapters mark as open, not measured, unexplained or only inferred, listed once. Each entry
gives what is known so far and the chapter with the details. Question names GPU-Qnn are those of the question table
in [section 12.3](12-experiments.md), and the status after each name is the status column of that table: an item
tagged "answered; residual" is the residual open part that the table names for an answered question; items tagged
"partly answered", "open" or "not testable" are the open part of that question. Every question whose status is
answered is listed in [section 16.7](#167-settled-since-the-first-round).

## 16.1 Vertex processor

| # | open point | known so far | details |
|---|---|---|---|
| 1 | GPU-Q03 (partly answered): why a read of `a0` one or two instructions after `arl` stalls the frame; the register state after a stall | the stalled and working distances, sources and stages are in the hazard table of chapter 6, section 6.4 (G-107); recovery by the 16 reset cycles (G-65); the OS light-loop built-in programs keep a distance of 3 or 4 (G-100) | [chapter 6](06-opcode-reference.md) |
| 2 | GPU-Q03 (partly answered): the upper limit of the index sum `a0` + index, between 191 and 194 | modulo 128 up to 190 (`a0` = 129, 140, 160, 180, 185, 190 gave `c1`, `c12`, `c32`, `c52`, `c57`, `c62`); an all-zero frame (read zero or vertex lost, not separated) for 195, 199, 200, 255, 256 and negative sums; `a0` = -1 reads zero with the vertex drawn (G-108, G-134) | [chapter 6](06-opcode-reference.md) |
| 3 | GPU-Q10 (partly answered): whether `inf - inf` gives a nan or an infinity, and whether the negative cases of `0 x inf` are a negative nan or -inf | `0 x inf` and `inf x 0` compare as a positive nan; `-0 x inf` and `0 x -inf` as a negative nan or -inf (G-135); nan is told apart from infinity in comparisons (G-116); `inf - inf` was not compared | [chapter 6](06-opcode-reference.md) |
| 4 | GPU-Q11 (partly answered): which denormal operands `add`, `mul` and the other opcodes use as themselves and which they read as 0 | an add result below 2^-126 reads 0 and `lg2` reads a denormal operand as 0 (G-114); a denormal constant times 2^100 and two denormals with a normal sum read 0, contradicting the first reading that an add uses a denormal operand as itself (G-136); the next cases use temporaries only, then one denormal and one normal operand | [chapter 6](06-opcode-reference.md) |
| 5 | GPU-Q13 (partly answered), the multi-primitive stall: what lets a second primitive complete, how many primitives a frame holds, and why frames of two or more quads stall, also with programs of 8 to 250 adds | two or more primitives without a state packet between them stall the frame (2 to 160 quads; 19 scripts; also three quads and two quads with no marker, 22 frames); a state packet before the second primitive lets the frame complete (145 frames, and 28 two-quad depth frames with a mask-1 packet and marker 0) (G-54, G-141, G-138); the long-program frames stall the same way (G-121) | [chapter 9](09-renderer.md) |
| 6 | GPU-Q13 (partly answered), the long-chain colour: why chains of 16 to 125 adds into an unwritten temporary read 3.0 times the exact excess at every length and not at 1 and 8 adds | a constant factor, so the 255 of the 125- and 250-add chains is 3 x 0.5 clamped; a 115-instruction user program drew correctly (G-121, G-137, G-145). Candidates, inferred: temporaries keep the previous vertex's value, or a longer stage body runs three times; a case that writes `r4` first, or reads a vertex index, separates them | [chapter 6](06-opcode-reference.md) |
| 7 | GPU-Q13 (partly answered), the capacity: the largest number of instructions in one stage; issue rate and latency | all 256 slots are usable (G-109); about 0.108 us per dependent add (G-68) | [chapter 5](05-instruction-encoding.md) |
| 8 | GPU-Q01 (answered; residual): an effect of opcodes `0x00` and `0x15..0x1f` that depends on other operand values or write masks | none observed for 12 codes with `s0 < s1` and `s0 > s1`; 101 GPU registers unchanged (G-103) | [chapter 6](06-opcode-reference.md) |
| 9 | GPU-Q02 (answered; residual): whether `a0` is kept between loop passes; the largest loop-field value | N = 0, 1, 3 gave 1, 2, 4 passes with temporaries kept (G-104) | [chapter 6](06-opcode-reference.md) |
| 10 | GPU-Q08 (partly answered): the function of range-word bits 31:24 | no effect on any program tried, eight values, constants up to `c100` (G-112) | [chapter 5](05-instruction-encoding.md) |
| 11 | GPU-Q09 (partly answered): fog factors other than 1, `o4` with a second texture unit, clip distances in `o5` (`o4` never clips, G-140) | unnamed inputs read 0, a three-word input has w = 1 (G-113); `o3` is the unit-0 texture coordinate, `o2`, `o4`, `o5` constants do not alter colour (G-91) | [chapter 5](05-instruction-encoding.md) |
| 12 | GPU-Q30 (partly answered): what each clip-plane enable bit 21..25 reads, and why a write to `o8` removes the primitive | negative x or y of `o5` removes the primitive with no enable bit, z only with bit 20, w never alone; bits 21..25 changed no result; `o4`, `o6`, `o7` never clip with any bit; a write to `o8` draws nothing (G-81, G-140) | [chapter 9](09-renderer.md) |
| 13 | the arl destination field (`r1`) | not stored, inferred from the OS built-in programs; not run on the unit (G-101) | [chapter 5](05-instruction-encoding.md) |
| 14 | compiled VGP containers and a complete instruction-set specification | no compiled program exists in any image of the unit (G-99) | [chapter 5](05-instruction-encoding.md) |
| 15 | whether the hardware can take already-transformed vertices that bypass the vertex processor | the OS uses no bypass: its 2-D draws and clears are quads through stage 11 (G-77); a 2-D fill without stage 11 resident drew nothing (G-76) | [chapter 1](01-overview.md) |

## 16.2 Renderer

| # | open point | known so far | details |
|---|---|---|---|
| 16 | GPU-Q15 (answered; residual): whether texel alpha is delivered; how the environment word nibbles combine; whether masked bytes are written as 0 or left unchanged | blue is removed by the colour-mask field (G-88); the test texture had alpha `0xff` everywhere; nibbles 0..2 change only the alpha lane, 3..7 the G and B lanes (G-89) | [chapter 9](09-renderer.md) |
| 17 | GPU-Q16 (partly answered): the depth buffer: whether any memory buffer exists, its format, the roles of the `+0x6dc` value and bit 0, depth functions other than LESS and GREATER, depth write off with the test on, `+0x610` bit 0 | the test runs inside a frame: LESS with `+0x6dc` = `0x3f800001` shows the nearer quad in both orders, unwritten LESS fails and GREATER passes, no depth word reached memory, nothing carries to the next frame; `+0x674`, `+0x85c` bit 19, `+0x610` low form 2 changed nothing and `+0x610` low form 3 with the tile field blanks every frame (G-138, G-139, G-84) | [chapter 9](09-renderer.md) |
| 18 | GPU-Q17 (partly answered): blending against a non-empty destination, logic-op codes, partial colour mask | alpha test functions 0..7 follow the GL order (G-82); a state packet with mask 1 between two primitives changed no blend factor (128), logic op (16) or colour write (G-83); the three-quad form meant to test a change before the middle quad did not complete (G-141) | [chapter 9](09-renderer.md) |
| 19 | GPU-Q19 (partly answered): trilinear filtering, PVRTC decode, the combiner, stride-mode textures, YCbCr | word 1 bit 30 alone stalls the render; bits 30 + 29 show level 0; formats 8 and `0xe` draw 768 pixels, decode not compared; two units draw a product-like result (G-90) | [chapter 9](09-renderer.md) |
| 20 | GPU-Q21 (open): anti-aliasing, including what `+0x644` = `0xc` changes | the anti-aliasing registers, `+0x644` = `0xc` alone included, make frames complete and draw nothing; a plain slanted quad has binary edges (G-85) | [chapter 9](09-renderer.md) |
| 21 | GPU-Q32 (answered; residual): what bits 3 and 5 of state word 0 do on the unit | bit 3 has no OS meaning and drew nothing; bit 5, which the OS builder sets for source factor SRC_ALPHA_SATURATE, gave colour lanes 0 with alpha `0xc0`; the mechanism of neither result was separated (G-78). Bits 17 to 19 are the texture stage count and are not open | [chapter 9](09-renderer.md) |
| 22 | why header payload bit 27 stalls the frame in the 3-D pass-through frame while the OS 2-D draws keep it | payload bit 27 flipped: geometry done never raised (G-78, G-47) | [chapter 9](09-renderer.md) |
| 23 | fractional edge coverage of triangle edges; line ends and joins | headers 4, 5, 6, 7 and `e` draw (G-79) | [chapter 9](09-renderer.md) |
| 24 | GPU-Q18 (answered; residual): targets larger than 200 x 120 | 16 x 16 to 200 x 120 draw exactly with both tile plans (G-73) | [chapter 9](09-renderer.md) |
| 25 | fog, lighting, polygon offset, cull and front-face selection (payload bits 18 and 19), point-sprite corner selection | not run or not established on the unit (G-78, G-47) | [chapter 9](09-renderer.md) |
| 26 | the constants `+0x614`, `+0x618`, `+0x61c`, `+0x854`, `+0x858` and the writer of the device-limits word that selects anti-aliasing | not recovered | [chapter 8](08-control-registers.md) |
| 27 | how the 16-pixel unit of the clip-rectangle word relates to the 8 x 16 render tile | the clip word has 7-bit fields in 16-pixel units on both axes (G-46); the render tile is 8 x 16 (G-08, G-74) | [chapter 4](04-fifos-and-memory-maps.md) |
| 28 | presentation: CLCD layer z-order, blending against the UI layer, the low byte of the layer control word, the display ownership the flip method hands over | layer 1 is RGB565, 376 x 240 for GL views with own frames (G-124) | [chapter 10](10-os-driver.md) |

## 16.3 Events

| # | open point | known so far | details |
|---|---|---|---|
| 29 | GPU-Q22 (answered; residual): the hardware sources of status bits `0x1`, `0x2`, `0x200` and `0x8000` (`0x20` has one, G-142) | seen only after a CPU store (G-21); `0x80` and `0x400` have sources (a write to `+0x834`, the window-B tail) (G-19, G-43); the handler cases are known (G-22, G-200, G-201) | [chapter 7](07-events-and-waits.md) |
| 30 | GPU-Q28 (partly answered): whether the interrupt line depends on enable bit 15 (`0x8000`); interrupt behaviour with other handlers | the line was read only with enable `0x8775` and 0 (G-16); a driver with enable `0x8775` received 3 interrupts per frame and one with single-event enables and no bit 15 received none at its first wait, which is consistent with bit 15 gating the line but not established, as the two drivers differed in more than that bit (G-143). Follow-up Q28b: VIC1 raw bit 21 around one frame with enable `0x8775`, `0x0775`, `0x8054` and `0x0054` | [chapter 7](07-events-and-waits.md) |
| 31 | GPU-Q23 (answered; residual): identities of the blocks at `0x39400000` and `0x3d500400` | static words and two plain read/write words with no effect on a frame (G-24, G-25, G-130); the handler polls `0x39400004` until it differs from 1 (G-23) | [chapter 3](03-cpu-memory-map.md) |
| 32 | GPU-Q23 (answered; residual): `0x39400004` = 1: what sets it | read 0 at every point of a frame, 1 once at the end of a register walk (G-24) | [chapter 3](03-cpu-memory-map.md) |
| 33 | GPU-Q40 (partly answered): the internal effect of `+0x804`, `+0x808`, `+0x80c`, `+0x834` | visible effects only: `+0x804` then `+0x808` raises `0x10`, `+0x834` raises `0xc0` (G-62, G-19) | [chapter 8](08-control-registers.md) |
| 34 | GPU-Q26 (answered; residual): the cause of the single 3.25 ms geometry-done wait | it did not repeat in 102 repeated one-quad frames (G-68) | [chapter 7](07-events-and-waits.md) |

## 16.4 Memory and MMU

| # | open point | known so far | details |
|---|---|---|---|
| 35 | GPU-Q24 (partly answered): what sets MMU control bit 24 (a flush range ending at `0x2000`, or the first flush after enabling) and what bit 16 records | bit 24 stays set for 100 ms and the next flush clears it; bit 16 stays set from the first enable-and-flush (G-32) | [chapter 4](04-fifos-and-memory-maps.md) |
| 36 | GPU-Q24 (partly answered): the entry flag bits, and where the pixels went after a flush that redirected a page | an entry is the physical page address with no flag bits seen; after a flush of `0x100..0x100` the old page received nothing and the new page read zero (G-33, G-31) | [chapter 4](04-fifos-and-memory-maps.md) |
| 37 | GPU-Q25 (partly answered): what releases the core after `0x20` (acknowledge, growth buffer, `+0x80c` = 0 and `+0x808` = 1) and whether a frame that exhausts parameter memory then completes; 16 and 32 quads at 3 pages; the forms with a mask-1 packet between the quads | paced scenes at 3 and 5 pages raised `0x20` after 67 and 134 quads and the core stopped taking the stream (occupancy 7); 160 unpaced quads at 6 pages left no status (G-142); the growth buffer and partial-render restart are observed in the OS (G-61) | [chapter 4](04-fifos-and-memory-maps.md) |
| 38 | GPU-Q25 (partly answered): the cause of the unit freeze with 160 unpaced quads at 3 and 5 pages | froze at 3 pages (twice) and 5, not at 6, 7 or 31; those are the sizes below the capacity found with pacing (about 33.5 quads per page), so a CPU write blocked on a FIFO the core stopped taking fits but is not shown: CPU writes into an undrained stream window did not hang the unit in the recovery tests (G-66, G-142, G-65, G-26) | [chapter 2](02-architecture.md) |
| 39 | GPU-Q29 (partly answered): whether a context load restores the vertex-processor state of the slot | store, load and a second slot completed; the picture after the load came from the tile list in memory (G-28, G-29) | [chapter 4](04-fifos-and-memory-maps.md) |
| 40 | GPU-Q33 (answered; residual): the smallest reset-cycle count between 2 and 15 that recovers a stalled core | 1 cycle gives events but no pixels, 16 cycles recover (G-65) | [chapter 2](02-architecture.md) |
| 41 | the GPU address translation and allocation helper; how the 12 MiB limit of the device-page counter relates to the 32 MiB device space | masks and counters known; the mapping path panics when the counter passes `0xbfffff`, the allocator rejects a range ending above `0x2000000`; the full translation formula was not reconstructed (G-38, G-30) | [chapter 4](04-fifos-and-memory-maps.md) |
| 42 | the entry size, entry format and entry count of the 16 KiB parameter page table (`+0x824`) | allocated with parameter memory and written to `+0x824` by the set-up (G-34, G-37, G-40); the unit accepted a set-up with it (G-35) | [chapter 4](04-fifos-and-memory-maps.md) |

## 16.5 Driver and OS

| # | open point | known so far | details |
|---|---|---|---|
| 43 | GPU-Q35 (not testable): the power states other than 0, 1 and 3; any idle timer | callbacks and clock policy seen in the OS (G-59) | [chapter 10](10-os-driver.md) |
| 44 | GPU-Q36 (not testable): what the hardware does when a wait without a limit never ends; recovery other than the panic | the OS has no hang detector and its 0.5 s waits panic (G-60); the device side is G-65 | [chapter 10](10-os-driver.md) |
| 45 | GPU-Q37 (answered; residual): which OS path issues the window-B command, and so which OS condition leads to event `0x400` | the tail raises `0x400` and does not end a scene (G-43); no producer found (G-42) | [chapter 4](04-fifos-and-memory-maps.md) |
| 46 | GPU-Q39 (not testable): the producers of flush-thread types 4, 5, 6 and 9 and of `state+0x8c`; the setter of `state+0x154`, which triggers the software re-raise of `0x20` | the flush thread and its rings are known (G-58); the store of `0x20` to the status register after the `+0x85c` read-modify-write is observed (G-22, G-61) | [chapter 10](10-os-driver.md) |
| 47 | other firmware revisions, other units and other core types | the scope of [chapter 1](01-overview.md), section 1.1 (G-07); the type 1 plan is known from the OS only (G-74) | [chapter 1](01-overview.md) |
| 48 | the public GL and EGL dispatch, the full list of advertised extensions and limits | the query wrapper and 30 extension names are identified (G-125, G-126) | [chapter 10](10-os-driver.md) |
| 49 | cache visibility of the frame buffer, repeated-frame stability, display handoff, physical performance | the OS never invalidates the frame buffer after GPU writes (G-63); not tested on the unit | [chapter 10](10-os-driver.md) |

## 16.6 Findings that are interpretations

| # | open point | known so far | details |
|---|---|---|---|
| 50 | direction naming of `+0x814` and `+0x818` | store and load both raise `0x100` (G-27, G-28) | [chapter 8](08-control-registers.md) |
| 51 | the emitter table beyond the 20 of 32 read emitters | inferred (G-45) | [chapter 4](04-fifos-and-memory-maps.md) |
| 52 | the base field of the range word | consistent with the OS tables (G-93) | [chapter 5](05-instruction-encoding.md) |

## 16.7 Settled since the first round

The questions whose status in [section 12.3](12-experiments.md) is answered (21 questions), taken from that column; where the
table names a residual open part, it is the item given in the last column.

| question | answer | findings | residual |
|---|---|---|---|
| GPU-Q01 | opcodes `0x00` and `0x15..0x1f` write nothing and have no other observable effect | G-103 | item 8 |
| GPU-Q02 | no flow control; the loop field N runs the body N + 1 times | G-104 | item 9 |
| GPU-Q04 | `a0` = -1 reads zero, vertex drawn | G-108 | - |
| GPU-Q05 | `r14` and `r15` read 0 after a write | G-110 | - |
| GPU-Q06 | word 1 bit 13 is bit 5 of the constant index; a never-written constant reads 0; a written one persists | G-109, G-112 | - |
| GPU-Q07 | source bank 3 is a fixed vector | G-111 | - |
| GPU-Q12 | colour byte conversion | G-118 | - |
| GPU-Q14 | the formula rectangle; the quarter area was an extra zero word | G-51..G-53 | - |
| GPU-Q15 | the texel's blue value: the colour-mask field zeroes byte n for bit n; the OS value 1 zeroes blue | G-87, G-88 | item 16 |
| GPU-Q18 | targets up to 200 x 120, both tile plans | G-73, G-74 | item 24 |
| GPU-Q20 | 16-bit formats `0x01` and `0x13` | G-72 | - |
| GPU-Q22 | `0x80` and `0x400` have hardware sources (a write to `+0x834`, the window-B tail); `0x1`, `0x2`, `0x200` were set only by CPU stores (`0x20` also by a full parameter memory, GPU-Q25) | G-18..G-21, G-43 | item 29 |
| GPU-Q23 | as to behaviour: static words and two plain read/write words with no effect on a frame | G-24, G-25 | items 31, 32 |
| GPU-Q26 | the 3.25 ms wait did not repeat | G-68 | item 34 |
| GPU-Q27 | stage 11 residency needed for 2-D draws | G-76 | - |
| GPU-Q31 | primitive headers 4, 5, 6, 7, `e` | G-79 | - |
| GPU-Q32 | every bit of state word 0, state word 1 and the header payload flipped alone | G-78 | item 21 |
| GPU-Q33 | the 16 reset cycles plus `+0x85c` = `0x80` recover a stalled core; one cycle does not | G-65 | item 40 |
| GPU-Q34 | the clock gates closed for 1 s keep the state | G-05 | - |
| GPU-Q37 | as to effect: the window-B tail raises `0x400` and does not end a scene | G-43 | item 45 |
| GPU-Q38 | CPU stores into the status register | G-20, G-21 | - |
