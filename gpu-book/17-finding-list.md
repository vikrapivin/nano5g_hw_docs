# Chapter 17 — Finding list

<a id="finding-list"></a>

Every finding of this book with its stable `G-nn` ID, a one-sentence statement, its evidence class (D, S, X, I as
defined in [chapter 1](01-overview.md), section 1.1) and the evidence. The statement names the result; the measured
values are in the chapter the last column points to. The numbering has two gaps, after G-127 (the list continues at
G-130) and after G-133 (it continues at G-200); no finding is missing, the IDs were assigned in blocks and are kept
stable.

## 17.1 Identity, address map, clocks and reset

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-01 | The firmware identifies the graphics stack as OpenGL ES-CM 1.1 with the renderer string "PowerVR MBXLite with VGPLite"; the string is a software target name, not a hardware ID | S | `osos mem:0x0801894c`, table `0x08431d14`, strings `0x0853c4d2..0x0853c500`; [chapter 1](01-overview.md) |
| G-02 | Register aperture `0x3b000000` (`0x4000` bytes) and three FIFO windows A `0x3b800000`, B `0x3ba00000`, C `0x3bc00000` (`0x200000` mapped each) | S | `osos mem:0x082900fc`; [chapter 3](03-cpu-memory-map.md) |
| G-03 | No firmware, microcode or program image is written into the core by the bring-up, parameter set-up or submit paths | S | `osos mem:0x082900fc`, `0x082df920`, `0x08299d58`; bounded: an image-wide search for bulk writes into `0x3b000000..0x3bdfffff` was not done |
| G-04 | Three clock gates: bits 7, 6, 5 of `0x3c500068` (active low) for OS clock IDs `0x3c` (MBX bus), `0x3d` (MBX 3D), `0x3e` (MBX core); neighbouring bits belong to other peripherals | S | `osos mem:0x08551d20..0x08551d67`, setter `0x220002f4`, `0x082561ec`, names `0x08444f58..0x08444f78`; [chapter 3](03-cpu-memory-map.md) |
| G-05 | With the three gates closed for up to 1 s (five closures, no register access while closed) the identity, MMU control, `+0x85c` and the next frame were unchanged | D | clock-gate runs; [chapter 3](03-cpu-memory-map.md), [chapter 13](13-evidence.md) |
| G-06 | The identity probe accepts two encodings: `0xb105f00d` with part `0x910` (type 1) or `0x930` (type 2), or a word at `+0xf00` with top byte 1 and core type 1 or 2 in bits 23:16 | S,X | `osos mem:0x08299ff4`; [chapter 3](03-cpu-memory-map.md) |
| G-07 | The unit reads `+0xf00` = `0x01020003` and `+0xf10` = `0x01010504`, all other identity words 0: second encoding, core type 2, revision 3, major 1, minor 5 | D | identity reads, three runs; one unit |
| G-08 | Identity-derived state `+0xdc..+0xe8` holds 8, `0x10`, the core type and 1; the tile is 8 x 16 pixels | S,X | `osos mem:0x082900fc`, reader `0x082e072c` |
| G-09 | Cold initialisation order: state, threads, identity, command handlers, 16 reset cycles, `+0x85c` = `0x80`, interrupt install, enable `0x8775`, buffer manager, power callbacks, bus words | S,X | `osos mem:0x082900fc` with OS services stubbed |
| G-10 | Reset is cycles of `0x111` (or a subset) and 0 written to `+0x80` with 500 us waits on a free-running 1 MHz counter and an acknowledge `0xffff` each, followed by `+0x85c` = `0x80`; the reset helper saves, disables and restores the event enable mask `+0x130`, while the cold initialiser's own 16-cycle loop disables the events within each cycle and restores no mask (`0x8775` follows after the interrupt install, G-09) | S,X | helper `osos mem:0x08242064`, inline loop in `0x082900fc`, counter `0x3c7000b4`, delay `0x2200241e` |
| G-11 | On the unit 16 reset cycles of `0x111` / 0 with 500 us waits and `+0x85c` = `0x80` complete; `+0x85c` reads `0x8000` before and `0x80` after | D | reset runs; [chapter 2](02-architecture.md) |
| G-12 | Before the reset `+0x12c`, `+0x130`, `+0x80` and `+0x1020` read 0, and after it only six words besides the identity words are nonzero among 652 read | D | register walk; values in [chapter 8](08-control-registers.md), section 8.10 |
| G-13 | Write masks of `+0x600..+0x6fc` and `+0x820..+0x864` were measured by writing all ones and zero to 80 words and restoring the old value | D | write-mask walk; [chapter 8](08-control-registers.md) |
| G-14 | The core is reset only in device initialisation (the initialiser's inline loop, 16 cycles), power resume (the helper, 1 cycle) and target destroy (the helper, 16 cycles of mask 1); the helper has no other caller | S | cross-references of `osos mem:0x08242064` (complete: `0x0829a3f4` in the power-resume callback, `0x082df7bc` in the target-destroy path); loop in `0x082900fc` |

## 17.2 Interrupt, events and status

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-15 | The core interrupt is source 53 = VIC1 bit 21; the handler table entry for 53 is `0x2200e9f0` = `0x082a8071`; a trampoline walks device records and calls the device callback | S | `osos mem:0x082a19ac`, `0x2200661c`, `0x22006694`, `0x082a8070`, `0x22004888`; [chapter 3](03-cpu-memory-map.md) |
| G-16 | The interrupt line (VIC1 raw bit 21) is level sensitive and follows status AND enable: 0 at idle, 1 from geometry done until the acknowledge with enable `0x8775`, always 0 with enable 0 | D | raw VIC reads around frames; no handler was installed |
| G-17 | `+0x130` holds only bits `0x87ff`; the OS writes `0x8775` after bring-up; `+0x134` acknowledges | S,D | `osos mem:0x0823ab0e`, `0x0823ab2c`; device write of `0xffff` read back `0x87ff` |
| G-18 | Status values on the unit: new context `0x100`, geometry done `0x10`, parameter set-up `0x40`, render done `0x4c` (bits `0x40`, `0x08`, `0x04`, acknowledged with `0xc` for `0x4` and `0x8` and with `0x40` for `0x40`) | D | status at each wait; 13 ladder frames, 99 program frames; [chapter 7](07-events-and-waits.md) |
| G-19 | A write of 1 to `+0x834` raises `0xc0` (events `0x80` and `0x40`), also `0xd0` with `0x10` pending; it reads back 0 and the next frame is normal (the window-B tail is G-43) | D | one write each on an idle core |
| G-20 | The CPU can store bits `0x7ff` into the status register (also with enable 0); `0x8000` cannot be stored and reads set with a pending enabled bit when enable bit 15 is set | D | eight stores with three enable words |
| G-21 | Events `0x1`, `0x2`, `0x200` and `0x20` were seen only after a CPU store; no hardware source was found for them or for `0x8000` | D | scenes, context transfers, resets, tail, `+0x804`, `+0x808`, `+0x80c`, `+0x834` |
| G-22 | The handler cases: `0x1` pumps the command rings, `0x20` acknowledges itself and continues the frame as a partial render, `0x400` calls a listener, `0x200` sets a flag that nothing reads, nothing tests `0x8000` | S | `osos mem:0x083ac144`, `0x0829a21c`, `0x0829a0b4`, `0x0822d99c`, `0x0821ca4c`; reader search bounded to the MBX routines |
| G-23 | The handler polls `0x39400004` until it differs from 1 before reading the status; the initialiser writes 7 and 0 to `0x3d500400` and `0x3d500404`; no other user of these words exists | S | `osos mem:0x083ac144`, literal `0x083ac338`, `0x082900fc`, literal `0x082904c4`; literal searches over the image |
| G-24 | `0x39400004` reads 0 at every point of a frame and 1 once, at the end of a register walk; the neighbouring bus words read constants that do not move with the core | D | nine reads of one test script; values in [chapter 3](03-cpu-memory-map.md), section 3.6 |
| G-25 | `0x3d500400` and `0x3d500404` are plain read/write words: a stored 0 or 1 survives the reset cycles and later test scripts and leaves a drawn frame and the status unchanged | D | stores of 0 and 1, a frame after each |
| G-26 | `+0x12c` bits 23:16 carry FIFO occupancy: 0 within 1 us after each 84-word burst of window-A writes (27 bursts) and 0 after scenes that raised no event; read `0x80` after a stalled core was fed a frame | D | status reads after each burst |

## 17.3 Context, MMU and parameter memory

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-27 | Two hardware context slots; `+0x810` selects, `+0x81c` creates, `+0x820` (mask `0x01ffff00`) and `+0x864` (mask `0x01ffc000`) hold the backing and auxiliary addresses, `+0x814` and `+0x818` store and load | S | `osos mem:0x081ccfb8`, `0x081cd060`, `0x081c78e4`, `0x082f0744`; direction naming inferred |
| G-28 | New context, store and load each raise `0x100` within 3 ms; a second slot (`+0x810` = 1, `+0x81c` = 1, `+0x6ec` = 1) renders a second scene | D | context frames; [chapter 7](07-events-and-waits.md) |
| G-29 | After render in slot 0, store, render in slot 1, load and render in slot 0 the picture is the second scene because both scenes shared one tile list; a restore of vertex state is not shown | D | one run |
| G-30 | The core has its own MMU: eight directory words at `0x3b001000..0x3b00101c` (4 MiB each), control `+0x1020`, flush page numbers `+0x1024`, `+0x1028`; pages are mapped one at a time with a growing device counter and a flush per page | S | `osos mem:0x082ace28`, `0x082acd74`, `0x08294b34`, `0x082d3064`, literal `0x084526e8` |
| G-31 | The MMU works with all eight directory words pointing to one MMU level-2 table of 1,024 four-byte entries; control reads `0x01010001` after enable and a flush | D | three runs; [chapter 8](08-control-registers.md), section 8.11 |
| G-32 | MMU control bit 24 is not a busy flag: it stays set for 100 ms and the next flush of any range clears it; bit 16 stays set from the first enable-and-flush | D | flush forms `5..5`, `0..0x1fff`, `0x100/0x1ff`, `0x100..0x100` |
| G-33 | A changed MMU level-2 entry is ignored until a flush: the next frame wrote the old page (72 pixels); after a flush of `0x100..0x100` the old page received nothing and the new page read zero | D | one run |
| G-34 | Parameter set-up writes six ordered register pairs (`+0x824`, `+0x828`, `+0x82c`, `+0x838`, `+0x83c`, `+0x6d8` = `0x09000000`) and waits for event `0x40` | S,X | `osos mem:0x082df920` |
| G-35 | The set-up with a seed page and 31 pages (128 KiB) was accepted and event `0x40` appeared | D | two set-up runs |
| G-36 | The parameter seed is 26 words (104 bytes) with three literal words | S,X | `osos mem:0x082e0898`, `0x082e08e4..0x082e08ef` |
| G-37 | Parameter memory has 4 KiB granularity plus one extra page and an 8 MiB cap, is reference counted, and is allocated at window-surface creation (default 512 KiB); the register pairs are kept for replay | S | `osos mem:0x082d843c`, `0x082baa88`, `0x082df920`, `0x086d135c`, `0x084320bc` |
| G-38 | The device address space is 32 MiB; the OS hands out device pages from a running counter whose mapping path panics above `0xbfffff` (12 MiB), the allocator rejects a range ending above `0x2000000`, and CPU buffers are used through the uncached alias; how the two limits relate is open | S | `osos mem:0x081ed230`, `0x08294b34`, `0x082acd74`; translation helper not fully reconstructed |
| G-39 | The hardware-state record is `0x19c` bytes with the aperture pointers at `+0x114`, `+0x124`, `+0x134` | S | `osos mem:0x082900fc` |
| G-40 | Target creation: size limits up to 2048 x 1024, the context buffer at register `0x840`, two tile lists of `8 * X * Y` bytes, a 520-byte auxiliary buffer, a 16 KiB parameter page table (the table whose device address goes to `+0x824`; not an MMU level-2 table) | S | `osos mem:0x082d7f18`, `0x082df608`, `0x082e9898` |

## 17.4 FIFO windows, packets and state

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-41 | The FIFO destination is fixed across the words of one call; the writer switches on the count in blocks of 32 words | S,X | `osos mem:0x082a2044`, switch blocks `0x082a207e..0x082a2104`, switch helper `0x0818f268` |
| G-42 | Window B free space is derived from the occupancy field; the command ends with the constant tail `0xf0000000`, six words `0x70000000`; no producer of window-B commands was found | S,X | `osos mem:0x08299b10`, data `0x084526cc`; bounded: callers of the ring allocator |
| G-43 | The seven-word window-B tail in place of the end word or after it raises `0x400` and does not end the scene; the six `0x70000000` words alone raised nothing | D | three forms; [chapter 4](04-fifos-and-memory-maps.md) |
| G-44 | Window-A packet kinds, the state-update mask and the word counts are fixed by the state-packet emitter and the two identical window-A copy loops | S | emitter `osos mem:0x081dbeb4`; copy loops `0x08228222`, `0x0822190c`; their callers |
| G-45 | Vertex words are CPU-written in a fixed attribute order, at most 13 words per vertex | S,I | emitter table `osos mem:0x0843e814` (20 of 32 emitters read; the rest inferred) |
| G-46 | Primitive header opcodes 4, 5, 6, 7 and `e`; the clip rectangle is sent as `0x10000010` followed by one rectangle word in 16-pixel units (by the packet grammar a state packet with mask bit 4 alone; inferred with G-51) | S,X | `osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`, `0x081c66a0`, `0x081daef2` |
| G-47 | The header payload, state words 0 and 1 and the seed control words come from the GL state writers; there is no in-memory display list, every word goes to window A or C | S | `osos mem:0x082c1624`, `0x082c23a4`, `0x082c107c`, `0x082c0fc0`, `0x08228222`, `0x081ed870`, `0x081e2706` |
| G-48 | window A streaming drops words silently when the reserve fails and the reserve has no time limit; reservation shares occupancy with window B | S | `osos mem:0x08228222`, `0x081eedfc`, `0x08299b10` |
| G-49 | The viewport block is six words (x offset, x scale, y offset, y scale, depth offset, depth scale); for the normal orientation (kind 0) the OS writes `x + w/2`, `w/2`, `H - (y + h/2)`, `-h/2`, 0.5, 0.5 for a viewport (x, y, w, h) on a target of height H (`w/2`, `w/2`, `h/2`, `-h/2` only for a full-target viewport); other kinds negate, swap or drop the y flip; no half-pixel bias | S,X | `osos mem:0x0825a8c4`, glViewport `0x08142b6c` |
| G-50 | `+0xe0` is never written by the GL state code; state bit 21 is constant; header bit 17 is `0x20000` at bind | S | `osos mem:0x082c0a86` and the state writers; bounded |
| G-51 | A 3-D pass-through quad covers exactly the rectangle the viewport formulas give, with no half-pixel bias and on both tile plans, when the state packet holds exactly the words its mask selects (`0xb3`: ten words; `0xf3` with `+0xe0` = 0: eleven) | D | boxes of +-0.25, +-0.5, +-0.75, off-centre boxes, three viewport scales, 32 x 16 and 64 x 32 |
| G-52 | One extra zero word before the viewport block shifts the six words by one and quarters the quad; the shifted block reproduces every rectangle of the earlier frames | D | eight scenes per size and plan |
| G-53 | With mask bit 6 the `+0xe0` word is read: an oversized quad on 64 x 32 lost rows 24..31 | D | two plans, one scene |
| G-54 | Frames of two or more primitives without a state packet between them never raise geometry done (2 to 160 quads, 3, 7 and 31 pages, paced or not); frames with a state packet before the second primitive complete | D | 19 stalled scripts, 145 completed frames |

## 17.5 Frame life cycle, submission and driver

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-55 | One frame: new context, geometry registers and `+0x800` = 1, scene words, end word `0xf0000000`, geometry done `0x10`, 20 render pairs, render done `0x4c` | S,X | `osos mem:0x082c1a88`, `0x081e35e0`, `0x082bb186`, `0x08299d58` |
| G-56 | The frame completed in 13 ladder frames and 96 of 99 program frames; three program frames stalled because the vertex processor stopped | D | status at each wait; [chapter 2](02-architecture.md) |
| G-57 | The render job is written from interrupt context after geometry done | S | `osos mem:0x0829a1b8`, `0x0822d99c`, `0x082c22c8`, `0x08299d58` |
| G-58 | GL state is tracked in dirty words and flushed per draw; draws run on a flush thread through a 16-entry ring and the caller blocks; the flip thread consumes an 8-entry ring of two-word records | S | `osos mem:0x081dbf70`, `0x08339aa0`, `0x082aed8e`, `0x082a2ce0`, `0x082a4334`, `0x082b0d3e` |
| G-59 | The core is brought up by the display manager's first construction; the power-state machine has before and after callbacks and a clock policy; the 3D gate is closed at render completion while core and bus stay on with a display connected | S | `osos mem:0x081a5f98`, `0x081af724`, `0x0824d862`, `0x082df510`, `0x0829a280`, `0x0829a3c8`, `0x0829a0c0`, `0x08227bf6` |
| G-60 | Waits in the driver are 0.5 s; a failure at frame start is a panic; no hang detector exists | S | `osos mem:0x0821ca4c`, `0x082464be`, `0x081ecbd8`, `0x082104e4`; bounded to reset and wait callers |
| G-61 | Parameter-memory exhaustion is handled by a growth buffer and a partial-render restart through `+0x80c` = 0, `+0x808` = 1 | S,I | `osos mem:0x0829a21c`, `0x082d6af8`, `0x082a2124`; purpose inferred, not run on the unit |
| G-62 | `+0x804`, `+0x808`, `+0x80c` alone change nothing readable; `+0x804` then `+0x808` raises `0x10`; later frames are normal | D | one write each on an idle core |
| G-63 | Texture memory is managed with an LRU, deferral of in-flight textures and reclaim on failure; the frame buffer is never invalidated in the cache after the GPU writes it | S | `osos mem:0x082d4748`, `0x082cf230`, `0x0822d81e`, calls of `0x0818e732`; bounded |
| G-64 | `eglTerminate` makes no clock, interrupt or register write; the routine named for turning the clock off at device destroy disables interrupt 53 only | S | `osos mem:0x082748b0`, `0x081e92ce`, `0x08299b06`, `0x082a19e0` |
| G-65 | A stalled vertex processor is recovered by the 16 reset cycles plus `+0x85c` = `0x80` (MMU and parameter set-up survive); an acknowledge, `+0x85c` alone or one reset cycle are not enough (one cycle: events but no pixels) | D | six recoveries, one run each; 2 to 15 cycles untested |
| G-66 | No parameter-memory exhaustion run was a valid test: 160 unpaced quads froze the unit at 3 and 5 pages, and every scene whose script ended stalled in the two-primitive case with no `0x20` | D | 10 runs; [chapter 15](15-device-findings.md), section 15.1.2 |
| G-67 | Waits on the unit: new context to `0x100` typically under 1 us (256 us in one early run), end word to geometry done 0..3 us, render pairs to `0x4c` 16 us typical (1 to 85) | D | poll times of 354 + 102 frames |
| G-68 | The geometry-done wait grows by about 0.108 us per dependent `add` (125 adds 13 to 14 us, 250 adds 27 to 29 us), the draw-complete wait stays 17 to 18 us; a 3.25 ms wait seen once did not repeat in 102 frames | D | repeated frames of each length |
| G-69 | A full test script took 23 ms, 16 ms of it reset delay | D | one script |

## 17.6 Renderer: formats, targets, primitives, state

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-70 | Surface format codes 1, `0x13`, `0x14` map to register `+0x650` values 1, 2, 6 and to 2, 2, 4 bytes per pixel; code `0x13` is not produced for a window | S | `osos mem:0x0819a25c`, `0x0824b464`, `0x081e35e0` |
| G-71 | Format `0x14` is A:B:G:R in a 32-bit word (bytes R, G, B, A in memory); vertex word `0xff3366cc` gives buffer word `0xffcc6633` | D | 2-D fill and texture frames |
| G-72 | Formats `0x01` (5-6-5, R bits 4:0) and `0x13` (4-4-4-4, R 3:0, A 15:12) draw fills and quads | D | six fills and one quad per format |
| G-73 | Targets 16 x 16 to 200 x 120 (25 x 8 tiles) draw exactly with both tile plans; 2-D fills write the rectangle, not whole tiles | D | five sizes, two plans |
| G-74 | The render-target tile grid uses 8 x 16 tiles with macro tiles on core type 1 | S,X | `osos mem:0x082d7f18`, `0x082e072c`, `0x082ea7a2` |
| G-75 | An empty scene leaves the frame buffer unchanged in all three codes; the background register `+0x63c` never reached the frame buffer | D | three clears, background `0x80c04020` |
| G-76 | A 2-D fill draws exactly (768 of 768 pixels) only with stage 11 resident, at every slot position tried; a stage-2 program, an erased range word or nothing draws nothing | D | 3 fills without, 1 with, 8 residency frames |
| G-77 | The OS uses no bypass of the vertex processor: its 2-D draws and clears are quads through stage 11; whether the hardware has a bypass is not established | S | state flush, output selection and 2-D draw paths; bounded |
| G-78 | Every bit of state word 0, state word 1 and the header payload was flipped alone; the flips confirm blend on, source factor, colour write off, the depth- and alpha-function fields and the texture stage count (bits 19:17), and bits 18 and 19 of word 0 stall the render | D | 32 of 32 bits of word 0, word 1 and the payload; [chapter 9](09-renderer.md), section 9.8 |
| G-79 | Headers 4, 5 and 7 draw a strip, a fan and a list; header 6 draws connected line segments, header `e` independent squares; none stalls | D | 13 + 11 frames, rasteriser comparison |
| G-80 | The hardware divides x and y by w, rejects w <= 0, does not compare z with w, and clips vertices outside +-1 to the target | D | 10 divide frames |
| G-81 | A negative x or y lane of `o5` removes the primitive with no enable bit, the z lane only with enable bit 20, the w lane never alone; enable bits 21..25 changed no result | D | 12 + 42 plane frames |
| G-82 | Alpha test functions 0..7 follow the GL order against the 8-bit reference `0x80` | D | 16 frames, alpha `0x40` and `0xc0` |
| G-83 | A state packet with mask 1 between two primitives changed no blend factor (128 combinations), logic op (16) or colour write; blending against a destination, logic ops and the partial mask are not established | D | 145 two-primitive frames |
| G-84 | The depth registers `+0x674`, `+0x6dc`, `+0x610` and `+0x85c` bit 19, together and each alone, were followed by a two-quad frame that never completed; the same two-primitive form stalls with normal registers, so they are not shown to be the cause | D | 3 + 7 frames |
| G-85 | Setting the anti-aliasing registers (`+0x644` = `0xc` alone included) makes frames complete and draw nothing; a plain slanted quad has binary edges | D | 8 frames |
| G-86 | OSOS texture units: two, formats ARGB1555, RGB565, ARGB4444, LA88, A8/L8, ARGB8888, PVRTC 2 and 4 bpp and two YCbCr orders, Morton order with y lowest, mip levels largest first | S | `osos mem:0x08334de0`, `0x082c1648`, `0x082cf230`, `0x082e0c2e`, `0x081d8e76`; order executed |
| G-87 | On the 2-D textured quad the texel red value arrives in the B lane and green in the G lane, exactly, while blue and alpha are not delivered with the OS texture and environment words, in all four sampled formats | D | five sweeps of 64 texels; [chapter 9](09-renderer.md), section 9.7.3 |
| G-88 | The colour-mask field (texture word 0 bits 8:5): bit n zeroes byte n of the result; the OS value 1 zeroes blue, 0 delivers it, 8 zeroes alpha, 15 draws nothing | D | 16 mask frames |
| G-89 | Varying the environment word `0x86086610` one nibble at a time, nibbles 0..2 change only the alpha lane and 3..7 the G and B lanes; state word 0 `0x22224f80` (colour write off) draws nothing in the same series | D | 17 environment frames; [chapter 9](09-renderer.md), section 9.7.5 |
| G-90 | Repeat wrap, the linear bit, mip bit 29, formats 8 and `0xe` and two texture units all draw, while word 1 bit 30 alone stalls the render | D | 9 frames; [chapter 9](09-renderer.md), section 9.7.6 |
| G-91 | `o3` carries the unit-0 texture coordinate; `o2`, `o4`, `o5` written with constants do not alter the colour | D | colour and textured frames |

## 17.7 VGP Lite: program loading, encoding and machine model

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-92 | The OS carries 54 built-in programs for fixed slots, 468 two-word instructions summed over all built-in programs (the alternative built-in programs of one stage share slots, so slots 0 to 118 hold the resident built-in programs); of the 16 stages it uses 2 to 14; constants up to `c102` | S | tables `osos mem:0x0843ec94`, `0x0843eb54`; all 75 entries |
| G-93 | Range word = first, last << 8, loop << 16, base << 20 and a field at 31:24; the first, last and loop fields are certain, the base consistent | S,I | `osos mem:0x0843eb54`, `0x082d5fe4`; all 54 built-in programs |
| G-94 | Word 0 holds the opcode, negation bits and three swizzles; word 1 the indices, banks, write mask and destination; one constant index per instruction, shared high bits, bit 15 selects `a0`-relative | S,I | all 468 instructions, constant flush `0x082c27dc` |
| G-95 | Constant addresses match the OS constant layout after adding the stage's constant base | S,I | `osos mem:0x082c27dc`, `0x081f744c` callers |
| G-96 | Fifteen opcodes occur in the built-in programs (`mov` 62, `add` 54, `mad` 25, `mul` 102, `rcp` 12, `rsq` 18, `dp3` 46, `dp4` 87, `min` 8, `max` 20, `sge` 4, `lit` 8, `dst` 10, `arl` 10, `ex2` 2); none uses `0x00`, `0x0b`, `0x0d`, `0x0e`, `0x11`, `0x14` or `0x15..0x1f` | S | built-in programs from `osos mem:0x0843f068` |
| G-97 | Upload packets `0x8..`, `0x9..`, `0xa..`: instructions followed by the 16 range words, constants; transported through window A | S,X | `osos mem:0x082d5fe4`, `0x081f744c`, `0x081eab44`, `0x0825280a`, `0x0824e884` |
| G-98 | The header's 16-bit output mask enables the stages; stage choice follows GL state and light loop counts | S | `osos mem:0x08209f38`, `0x082c11c4`, `0x082cf4c4`, `0x082c2638` |
| G-99 | Compiled containers (magic `VGP `) are reachable through `glProgramStringARB`; the loader handles 24 byte orders; no compiled program exists in any image of the unit | S,X | `osos mem:0x082cc328`, `0x08335ffc`; magic and table searches bounded to all images and the resource volume |
| G-100 | Built-in program 58 is a clip-space pass-through that is never selected; in the light-loop built-in programs the first read of `a0` after `arl` is 3 instructions later (4 in built-in program 48) | S | `osos mem:0x0843fe3c`, `0x082c11c4`, built-in programs 47..54 |
| G-101 | The `arl` destination field (`r1`) is not stored: the normal in `r1` is read after the `arl` in the next loop pass | I | built-in program 47 slots 55 and 63; not run on the unit |

## 17.8 VGP Lite: measured behaviour

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-102 | 21 of 22 first programs matched the model (`mov`, `add` with both negation bits, `mul`, `mad`, `dp3`, `dp4`, `min`, `max`, `sge`, `rcp`, `rsq`, `ex2`, `lit`, `dst`, swizzles, masks, temporaries) | D | colour read back, 72 pixels each; [chapter 6](06-opcode-reference.md) |
| G-103 | All 32 opcode values execute without a fault; the 12 values `0x00` and `0x15..0x1f` write neither an output nor a temporary and have no other observable effect (no flow, `o0`, `a0`, constant, neighbouring register or GPU-register effect) | D | 24 + 84 programs, 101 registers read after each frame |
| G-104 | There is no flow control; the range-word loop field N runs the stage body N + 1 times with the temporaries kept (N = 0, 1, 3 gave 1, 2, 4 passes) | D | accumulating `add` programs |
| G-105 | Scalar operations (`rcp`, `rsq`, `ex2`, `exp`, `log`, `lg2`) read lane w with the identity swizzle and fill all four lanes | D | `rcp` of `c3` with identity (0.502) and `.x` (0.251) |
| G-106 | `arl` sets `a0` to the floor of a source lane (2.7 gives 2, -0.6 gives -1), the source swizzle selects the lane, and of two `arl` in a row the second wins | D | relative reads of `c22`, `c23`, `c21`, `c25` |
| G-107 | A read of `a0` one or two instructions after `arl` stops the vertex processor, for a temporary and a constant source, in stage 2 and in stage 9; distance 3, 4 and 5 work (3 and 5 in stage 9) | D | 8 stalled and 10 completed single-case frames |
| G-108 | The constant index wraps modulo 128 for index sums up to 180, sums of 199 or more and negative sums give all-zero frames (read zero or vertex lost, not separated), `a0` = -1 reads zero with the vertex drawn, and an upload to index 130 overwrites `c2` | D | `a0` = 129, 140, 160, 180 gave `c1`, `c12`, `c32`, `c52`; [chapter 5](05-instruction-encoding.md), section 5.1.3 |
| G-109 | All 256 instruction slots are usable and all 128 constants read back; a constant never written reads 0 and a written one persists across frames | D | six placements; constants 0..127 |
| G-110 | `r13` holds a value; `r14` and `r15` read 0 after a write and the primitive is drawn; `o6` is ignored | D | single-case tests |
| G-111 | Source bank 3 returns a fixed vector (0.75, -0.75, 0.5, w >= 1) for every index, constant base, `c0` and stage; the swizzle and the negate bit apply | D | four indices, `.wzyx` |
| G-112 | Word 0 bit 7 negates source 2; word 1 bit 31 is ignored; word 1 bit 13 is bit 5 of the constant index; range-word bits 31:24 have no effect on the programs tried | D | `mad`, `mov`, eight range values |
| G-113 | An input the layout does not name reads (0, 0, 0, 0); a three-word input has w = 1 | D | `v1`, `v3`..`v7` |
| G-114 | Registers are IEEE single precision: 24-bit significand, overflow to infinity from 2^128, results below 2^-126 read 0; `mad` is not fused and rounds the product to nearest; an add rounds to nearest, ties to even; a denormal add operand is used as itself, a denormal add result reads 0; `lg2` reads a denormal operand as 0 | D | adder, product, rounding and denormal programs |
| G-115 | Special values: `rcp(+-0)` = +-inf, `rsq` and `lg2` use the absolute value (`lg2(0)` = -inf), `rcp` and `rsq` of infinity = 0, `ex2` exact from -126 to 127, `lit` 0^0 = 0 and the third lane 0 for x <= 0 | D | operand-domain programs |
| G-116 | `slt`, `sge`, `min` and `max` order values as sign-magnitude numbers: -0 < +0, nan above +inf, negative nan below -inf; `sge` is the exact complement of `slt` | D | four-lane operand sets |
| G-117 | `slt` is per lane `s0 < s1` with equal lanes 0; `exp` gives (2^floor x, x - floor x, 2^x, 1); `log` gives (floor log2 \|x\|, \|x\| / 2^floor, log2 \|x\|, 1); `frc` is x - floor x per lane; `lg2` is a scalar log2, not a floor | D | operand sets of the opcode entries |
| G-118 | The colour output byte is v = floor(256 c) up to 128 and v - 1 above; a nan stores as 255 | D | 512 ramp values matched exactly |
| G-119 | `rcp`, `rsq`, `ex2`, `exp` and `log` are within one output step of the exact value (3.8e-6 after a gain of 1024) at five operands | D | five operands |
| G-120 | The stage-11 pass-through forwards `v2` (colour) and `v3` (texture coordinates) correctly | D | 2-D fill and the textured quad |
| G-121 | Programs of 127 and 252 instructions ran and took time in proportion to their length, but frames of 2 or more quads with 8 to 250 adds never completed and the colour of the 125- and 250-add chains read 255 where the exact sum is 0.5 | D | repeated frames; [chapter 6](06-opcode-reference.md) |

## 17.9 Presentation and OpenGL ES layer

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-122 | The path from a swap to the panel is: flush request, flip command in the render job's ring, flip thread, display sink, CLCD layer address register; the CLCD scans out the frame the core renders into, no copy is made | S | `osos mem:0x08332768`, `0x082ebb7c`, `0x0823b02a`, `0x08299c24`, `0x082d92c6`, `0x082917a4`, `0x081f0e40` (`0x38900024` = frame address) |
| G-123 | The frame pool is two frames from the GKPrivate heap; CPU addresses have bit 31 set; the panel is updated at most once per 10 ms from the CLCD interrupt | S | `osos mem:0x083344c0`, `0x08212e0e`, `0x0832e900`, `0x082cb9a0`, `0x0829cd02`, `0x082ae27c` |
| G-124 | GL views with their own frames use CLCD layer 1, RGB565, 376 x 240 | S | `osos mem:0x0827c700` and callers, Cover Flow `0x080b59b4` |
| G-125 | The query wrapper takes an explicit context and a private selector; the extension string is per context (`+0x1524`); the standard public ABI is not established | S,I | `osos mem:0x0801894c` |
| G-126 | Thirty extension names resolve to table entries; further GL and EGL candidate strings exist | S | `osos mem:0x082bab98`, `0x082bad84..0x082bb0c0`, `0x0853c519..0x0853c730`, `0x0800f768` |
| G-127 | Depth and alpha function fields follow the GL comparison order | I | state-bit frames and the alpha sweep (G-78, G-82) |

## 17.10 Further findings

| ID | Finding | Class | Evidence / reference |
|---|---|---|---|
| G-130 | Further bus words around `0x39400400`, `0x39400000` and `0x3d500000` read constants that did not move in any step of a frame | D | register reads at the steps of one drawn frame; values in [chapter 3](03-cpu-memory-map.md), section 3.6 |
| G-131 | In the interrupt-line runs the VIC1 masked status (`0x38e01000`) stayed 0 because source 53 was not enabled in the controller, and the VIC0 raw word (`0x38e00008`, `0x20`) did not change | D | raw and masked VIC reads around a frame; no handler installed |
| G-132 | The aperture addresses are the constants plus a state field at `+0x1c` that is zero on the analysed path; the two window-mapping calls (`osos mem:0x08249214`, `0x08249216`) are both `bx lr`, so the addresses pass through unchanged and the mapping flags (9 for the registers and window C, 0xc for windows A and B) have no effect | S | `osos mem:0x082900fc`, `0x08249214`, `0x08249216`; nonzero bias configurations not established |
| G-133 | The three MBX clocks are named next to three bus clocks in the OS clock table: `AXI-video` (id `0x36`, `0x3c500068` bit 14), `AXI-spine` (`0x37`, bit 13) and `XMC` (`0x38`, bit 12); the OS clock ids differ from the boot-ROM numbering | S | `osos mem:0x08444efc`, clock records `0x08551d20..0x08551d67` |
| G-200 | Render done is complete only when both status bits `0x4` (acknowledged with `0xc`, which also clears `0x8`) and `0x40` (acknowledged with `0x40`) have been seen, possibly in separate interrupts; the handler keeps one flag for each and runs the render-done routine when both are set | S | `osos mem:0x083ac144`, `0x0829a0c0` |
| G-201 | The OS stores 1 to the status register after a flip command and in several waits to make the handler's `0x1` case pump the command rings; on the unit a CPU store of 1 sets status bit `0x1` at once with any enable word | S,D | `osos mem:0x08299c24`, `0x0821ca4c`, `0x082464be`; store tests |
