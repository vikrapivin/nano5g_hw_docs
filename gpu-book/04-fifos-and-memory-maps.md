# Chapter 4 — Command FIFOs, state packets and memory maps

<a id="fifos-and-memory-maps"></a>

This chapter describes the address domains, the three FIFO windows, the words of window A, parameter memory, the
MMU tables, contexts and tile lists, and the memory plan of the tile grid. Register values are in
[chapter 8](08-control-registers.md); what the state words make the renderer do is in [chapter 9](09-renderer.md).

## 4.1 Address domains

### 4.1.1 CPU addresses and device addresses

Three kinds of address occur and must not be mixed. A CPU pointer is what the ARM code dereferences. A CPU physical address is what the
register windows and DMA masters see. The core's own address fields are a third domain: the context-transfer helpers mask their two
address registers to `0x01ffc000` (`+0x864`) and `0x01ffff00` (`+0x820`), that is to 25-bit fields, so the core addresses at most
32 MiB (G-27, G-38; observed `osos mem:0x081ccfb8`, `0x081c78e4`, `0x082f0744`). The write masks measured on the unit agree: every
address register keeps bits 24:8, 24:12 or 24:2 of a 25-bit address ([chapter 8](08-control-registers.md), section 8.9; G-13). The
masks are evidence of limited fields; they do not
license truncating an arbitrary CPU pointer (open: the translation rule from CPU to device address is not reconstructed, G-38).

The OS allocator (`osos mem:0x081ed230`, with `0x082e7730` and `0x082f513a`) returns three separate outputs for one buffer: a CPU
address, a device address and a handle; a device address is not a constant offset from a CPU pointer (G-38, observed). Device pages are handed out from a running counter; two different limits apply: the page-mapping path panics when that counter passes
`0xbfffff` (12 MiB, observed `osos mem:0x08294b34`), and the memory allocator separately rejects a range whose device address ends above `0x2000000`
(the end of the 32 MiB device space); both checks are observed and how the 12 MiB counter limit relates to the 32 MiB space is not
established (open). CPU-side buffers are used
through the uncached alias, so the CPU address of such a buffer has bit 31 set (G-38, G-123, observed `osos mem:0x082acd74`,
`0x083344c0`). A CPU barrier alone neither cleans cached vertex or parameter data nor invalidates a cached frame buffer: the OS
never invalidates the frame buffer in the data cache after the core wrote it (G-63, observed, bounded). Ownership of a buffer must
therefore be passed explicitly between CPU, core and display scanout.

The hardware-state record initialiser stores `0x0a000000` at state `+0x110`; its role in the address domains is open (G-39, observed).

### 4.1.2 Hardware-state fields

The OS keeps a `0x19c`-byte hardware-state record allocated by the initialiser at `osos mem:0x082900fc` (G-39, observed). Its offsets
are software offsets, not core registers; the same number can name a state field and a register (state `+0x134` is a FIFO pointer, register
`+0x134` clears events).

| State offset | Meaning (observed unless stated) |
|---|---|
| `000`, `004` | event and reset polarity flags, initialised to 1 |
| `008` | core type, filled by the identity probe (G-06, G-08) |
| `010`, `011` | major and minor bytes |
| `014` | core revision |
| `018` | feature flags |
| `01c` | aperture address bias, zero on this path |
| `02c` | operation-completion state, used in FIFO drain and power paths |
| `030`, `034` | queue and engine availability |
| `044`, `048` | software completion flags for events `0x100` and `0x200` |
| `054`, `058` | ownership of the two context slots (G-27) |
| `07c`, `0a0` | submission bookkeeping records of `0x1c` and `0x20` bytes |
| `080`, `084` | coupled completion flags for events `0x4` and `0x40` |
| `0ac`, `0b0` | FIFO reservation and capacity state (G-42, G-48) |
| `0dc`..`0e8` | identity-derived: tile width 8, tile height `0x10`, horizontal rounding (the core type), vertical rounding 1 (G-08) |
| `0f0`, `0f4` | parameter-memory manager pointer and reference count (G-37) |
| `104`, `108`, `10c` | mapped register pointer, physical register base, extent |
| `110` | initialised to `0x0a000000`, role open |
| `114`, `118`, `120` | mapped window A, extent, physical base |
| `124`, `128`, `130` | mapped window B, extent, physical base |
| `134`, `138`, `140` | mapped window C, extent, physical base |
| `148`, `14c`, `150` | mapped timer pointer, physical counter, extent |
| `158`, `15c`, `160` | scratch allocation: CPU address, device address, handle |

The three window pointers at `+0x114`, `+0x124` and `+0x134` and the aperture bases of G-02 (A `0x3b800000`, B `0x3ba00000`, C `0x3bc00000`,
`0x200000` mapped each) are what the rest of this chapter writes to (G-02, G-39, observed `osos mem:0x082900fc`). State `+0xe0` (tile height) is
never written by the GL state code (G-50); that fact matters again in section 4.4.5.

## 4.2 The three FIFO windows

### 4.2.1 Words and destination rule

Each FIFO is a window in which every word is written to one fixed address: the destination does not increment. The writer routine
(`osos mem:0x082a2044`) takes a pointer to the window address, a source pointer and a byte count, shifts the count right by two,
copies in blocks of up to 32 words through a switch into unrolled blocks, and writes each word to the same address; trailing bytes of
a count that is not a multiple of four are ignored (G-41, observed and executed; switch blocks `0x082a207e..0x082a2104`, helper `0x0818f268`).
The destination is fixed across the words of one call and the count is processed in blocks of 32 words (G-41).

| Window | Base | Use seen in the OS | Evidence |
|---|---|---|---|
| A | `0x3b800000` | scene stream: primitive headers, vertex words, state packets, clip rectangle, program uploads, end word `0xf0000000` | G-44, G-46, G-55, G-97 |
| B | `0x3ba00000` | command stream with a free-space rule and the constant tail; no producer of window-B commands found | G-42 |
| C | `0x3bc00000` | batch markers of the scene stream; a write of 1 in the power path | G-47, G-55 |

There is no in-memory display list: every scene word goes straight to window A or window C (G-47, observed `osos mem:0x082c1624`,
`0x082c23a4`, `0x082c107c`, `0x082c0fc0`, `0x08228222`, `0x081ed870`, `0x081e2706`).

### 4.2.2 Window B: free-space rule and tail

The window-B call at `osos mem:0x08299b10` computes free bytes as `4 * (0x7b - ((status_at_0x12c >> 16) & 0xff)) - reserved_bytes`, that
is from the occupancy field of the status register (bits 23:16, G-26); it requires room for the payload plus `0x1c` bytes, publishes at
most `0x174` bytes of space and updates its queue state under locks (G-42, observed). After the payload it writes seven words from
`osos mem:0x084526cc`: `0xf0000000` followed by six `0x70000000` words (G-42, observed, data `0x084526cc`). The power path writes
`0xf0000000` directly into window A after a write of 1 to window C and then waits on a software flag (G-42, observed): the window-B tail
and the window-A end word are distinct paths and the window-B tail is not shown to be enough for every operation. Bounded search:
no producer of window-B commands was found among the callers of the ring allocator (G-42).

On the unit (device test), the seven tail words in place of the end word or after it raise event `0x400` and do not end a scene; no
geometry-done event appears from them; the six `0x70000000` words alone raised nothing (G-43). Reservation of window-A space shares the occupancy field
with window B (G-48, observed `osos mem:0x081eedfc`, `0x08299b10`).

### 4.2.3 Window A streaming and drops

window-A streaming (`osos mem:0x08228222`) reserves space and, when the reserve fails, silently drops the words; the reserve has no time
limit (G-48, observed). The loop runs while words remain: if the per-target credit (GL context `+0x11c`) is zero it calls the reserve routine (`osos mem:0x081eedfc`); a non-zero return stops the loop and the remaining words are dropped; otherwise `min(bytes, credit)` goes through the copy routine at `osos mem:0x081ed870` (G-48, observed). The reserve returns `0x11` when the target's context was lost in a power resume; otherwise it locks the hardware-state record (`state+0xcc`), powers the clocks and loops until `4 * (0x7b - status[23:16])` covers window B's reservation (`state+0xb0`) plus the wanted bytes; the grant is `min(free - reserved, 0x174)`, stored in the credit and in state `+0xac`, and the same arithmetic occurs at `osos mem:0x0820cb18` and `0x08299b10` (G-48, G-42, observed). Window B and window A share one occupancy count. A driver that never waits for room therefore either drops words or waits without bound. On the unit the occupancy field read 0 within 1 us after each 84-word burst (G-26; section 4.8).

### 4.2.4 End word and batch markers

A scene ends with the word `0xf0000000` written to window A (G-55, observed `osos mem:0x082bb186`); the end word is followed, within 0 to 3 us
on the unit, by geometry done `0x10` (G-67, device). Batch markers are written to window C (`osos mem:0x081e2706`, handle offset `0x30`, G-47, observed): 0 means next primitive, 1 end of batch, and a 1 precedes the dummy-flush `0xf0000000` of the power path; the callers `0x0820a13c` and `0x0821a3d6` supply 0 and 1. Window C shares the credit with window A, 4 bytes per word (observed). The 3-D passes of the device tests wrote each burst of 84 words followed by
markers (section 4.8).

## 4.3 Window-A packet kinds

The packet kinds, the state-update mask and the word counts of window A are fixed by the state-packet emitter `osos mem:0x081dbeb4` and
the two identical window-A copy loops `0x08228222` and `0x0822190c` with their callers (G-44, observed). The kinds seen are:

| Kind | Contents | Evidence |
|---|---|---|
| Primitive header | opcode in the header (4, 5, 6, 7, `e`), output-mask and control fields, point or line size word for 6 and `e` | G-46, G-47 |
| Vertex words | CPU-written, fixed attribute order, up to 13 words per vertex | G-45 |
| Clip rectangle | word `0x10000010` (a state packet with mask bit 4 alone) followed by the one rectangle word | G-46, G-51 |
| State packet | mask word followed by the selected state words | G-44, G-51 |
| Program upload | `0x8..`, `0x9..`, `0xa..` headers: instructions and the 16 range words, or constants | G-97 |
| End word | `0xf0000000` | G-55 |

The words of each kind are given in section 4.4; the rule that a state packet holds exactly the words its mask selects
follows in section 4.4.5, after the blocks it counts.

## 4.4 Scene word grammar

The grammar below is what the OS writes (observed) with the unit measurements (device) where they exist. Every word for window A
passes through the two identical copy loops `osos mem:0x08228222` and `0x0822190c` (G-44). The top four bits of the first word of a
packet select its kind. Rows marked "payload" are words that travel inside a state packet after its mask word; their top bits are part
of the value, not a packet kind.

### 4.4.1 Packet table

| Top bits | Packet | Content | Evidence |
|---|---|---|---|
| `0x1` | state update | low bits = mask from the GL context `+0xdc`; the words that follow in bit order: bit 0 one word (`+0xe4`, state word 0), bit 1 one (`+0xe8`, state word 1), bit 2 three (`+0xec`, texture block), bit 3 three (`+0xf8`, texture block), bit 4 one (the clip rectangle word), bit 5 one (`+0x118`, attribute layout), bit 6 one (`+0xe0`), bit 7 six (`+0x394`, viewport block), bit 8 the word `0x3727c5ac` | G-44, observed `osos mem:0x081dbeb4`; one word for bit 4: device G-51 |
| `0x2` (payload) | clip rectangle word (mask bit 4) | `0x20000000 \| x0 << 21 \| (x1 - 1) << 14 \| y0 << 7 \| (y1 - 1)`, in units of 16 pixels on both axes | G-46, observed `osos mem:0x081daef2` |
| `0x2` (payload) | state word 0 of the 2-D blits (mask bit 0) | `0x22200e00` or `0x22220e00` plus mode bits: bits 31:29 = 1 (source factor ONE) give the top bits 2 | G-44, observed; field layout in section 4.4.3 |
| `0xa`, `0xd`, `0x8`, ... | three-word surface block | blits; word 1 is address >> 7 (128-byte units) with top byte `0xae` or `0x0e`; size, format and sampler words not decoded (open) | observed `osos mem:0x081ff9b0` |
| `0x4`, `0x5`, `0x6`, `0x7`, `0xe` | primitive header | opcode, 28-bit payload from GL context `+0x110`, size word (6: line width; `e`: point size), then the output word `+0x114` | G-46, G-47 |
| `0x8`, `0x9`, `0xa` | vertex-program packets | range words, instructions, constants | G-97 |
| `0xf` | end of scene | `0xf0000000` | G-55, observed `osos mem:0x082bb186` |

The word `0x10000010` is sent before the rectangle word that `osos mem:0x081daef2` builds (G-46, observed). By the grammar above it is a
state-update packet whose mask selects bit 4 alone, so exactly one word, the rectangle, follows; the device word count of mask `0xb3`
(bits 0, 1, 4, 5, 7: 1 + 1 + 1 + 1 + 6 = ten words, G-51) confirms that the bit-4 block is one word (inferred from the grammar and
G-51). The rectangle fields are 7 bits each in units of 16 pixels on both axes, so it covers up to 2048 x 2048 pixels (observed). This
16-pixel unit is not the 8 x 16-pixel render tile of section 4.9; how the core relates the two is open.
The 3-word surface block and the 2-D values of state word 0 are used only by 2-D blits; the primitives (headers) are covered in chapter 9.

### 4.4.2 Output word, header payload

The output word (GL context `+0x114`, built by the output-selection routine at `osos mem:0x08209f38`, G-98, observed): bits 31:28 are `0xb`
for 2-D draws and `0xf` for 3-D draws; bits 25:20 are the six user clip-plane enables; bits 19:16 the index of the lowest set output bit; bits 15:0 the
stage-enable mask of the vertex program, bit n running stage n (the stages are described in [chapter 5](05-instruction-encoding.md),
section 5.6). Examples: `0xf0020004` runs stage 2; the 2-D word `0xb00b0800` runs stage 11
(the pass-through, G-76, G-77).

The header payload (GL context `+0x110`, G-47): bits 15:0 are polygon-offset units (`min(abs(units), 0xffff)`), bit 16 their sign, set only
with polygon-offset fill (observed `osos mem:0x082c1624`); bits 18 and 19 carry cull and front-face selection from the GL cull mode, front
face and display orientation (observed `osos mem:0x082c23a4`); bit 19 also picks the point-sprite corner table; the OS's 2-D draws keep only bit 27.
Bit 17 is set by the first context bind (the word starts as `0x20000`, `osos mem:0x082c0a86`), so 3-D draws normally carry `0x20000`; bits
20..26 and 28..31 have no writer (G-47, G-50, observed, bounded).

### 4.4.3 State words 0 and 1

State word 0 (GL context `+0xe4`, built at `osos mem:0x082c107c`, G-47; observed field meanings, device effects in section 9.8 of chapter 9):

| Bits | Content |
|---|---|
| 5 | source factor SRC_ALPHA_SATURATE |
| 7 | depth write off |
| 8 | colour write off (all channels masked, logic NOOP, blend ZERO/ONE, alpha test that never passes) |
| 11:9 | depth function NEVER .. ALWAYS (7 with depth test off) |
| 13 | frame buffer is read (logic op or non-trivial blend) |
| 14 | partial colour mask or non-trivial alpha test |
| 16 | two texture units |
| 19:17 | texture stage count |
| 21, 22 | initialised `0x600000`; bit 22 smooth shading; bit 21 constant 1 (G-50) |
| 23, 24 | fog |
| 25 | blend on |
| 28:26 | blend destination factor; with a logic op bits 29:26 are the logic op and bit 30 enables it |
| 31:29 | blend source factor |

State word 1 (`+0xe8`): bits 31:29 alpha function, 28:21 alpha reference, bits 20:0 a per-texture-unit combiner constant (observed,
G-47). The texture blocks (`+0xec`, `+0xf8`, three words each) carry size and format, the address >> 7 and a combiner word. Depth and
alpha function fields follow the GL comparison order (G-127, inferred from the state-bit frames).

### 4.4.4 Viewport block

The viewport block (GL context `+0x394`, six words, state mask bit 7; built at `osos mem:0x0825a8c4` from the box that glViewport
(`osos mem:0x08142b6c`) stores at `+0x37c..+0x388`) is x offset, x scale, y offset, y scale, depth offset, depth scale (G-49, observed).
For the normal orientation (target kind 0, GL context byte `+0x1534`) the words are `x + w/2`, `w/2`, `H - (y + h/2)`, `-h/2`, with H the
target height and the depth words 0.5 and 0.5: `[120, 120, 188, -188]` for the full-target viewport (0, 0, 240, 376) of a target 240 pixels wide
and 376 high in kind 0 (G-49, executed). Kinds 1 and 2 negate the x scale,
kind 4 drops the y flip, kinds 1 and 3 swap x with y; there is no half-pixel bias (G-49, observed and executed). No vertex program
divides by w; the divide and this mapping happen in the hardware (G-49, inferred; G-80 device).

### 4.4.5 State-packet word count

The state packet starts with a mask word that selects which state words follow (section 4.4.1). On the unit the exact word count
matters: a 3-D pass-through quad drew exactly the rectangle that the viewport formulas of section 4.4.4 give when the packet held
exactly the words its mask selects: mask `0xb3` selects ten words, mask `0xf3` with state `+0xe0` equal to 0 selects eleven (G-51,
device). The layout of the selected words is the attribute layout followed by the six-word viewport block (G-49, observed
`osos mem:0x0825a8c4`). One word too many shifts the viewport block by one word, which shrinks the drawn quad to a quarter of its
area; the shifted words are listed in [chapter 9](09-renderer.md), section 9.4.

| Probe | Result | Class |
|---|---|---|
| mask `0xb3`, ten words exactly | quad covers exactly the viewport rectangle | device (G-51) |
| mask `0xf3`, `+0xe0` = 0, eleven words | same rectangle | device (G-51) |
| one extra zero word before the viewport block | the six words are read one late; the quad covers a quarter of the area (chapter 9, section 9.4) | device (G-52) |
| mask bit 6 set, `+0xe0` word read | an oversized quad on a 64 x 32 target lost rows 24 to 31 (G-53) | device |
| state packet with mask 1 between two primitives | changed no blend factor, logic op or colour write (G-83) | device |

The `+0xe0` word is never written by the GL state code and state bit 21 is constant (G-50, observed `osos mem:0x082c0a86`, bounded to
the state writers). The extra word read with mask bit 6 is the `+0xe0` word (G-53). Two or more primitives without a state packet
between them stall the frame on the unit; with a state packet before the second primitive the frame completes (G-54, device;
counts in [chapter 9](09-renderer.md), section 9.5.1). The OS emits a state packet at every draw (G-58, observed).

### 4.4.6 Vertex words

Vertex data is written by the CPU directly into window A; there is no DMA or by-reference path (G-45, observed). For GL draws the OS converts
each vertex into a `0x9c`-byte record (array fetch, palette matrix on the CPU, attribute converters), then an emitter from the 32-entry
table at `osos mem:0x0843e814` writes, in this order and per vertex: position (4 words), a 3-word vector (normal), colour (one packed word),
texture coordinate 0 (2 words), texture coordinate 1 (2 words), point size (1 word); absent attributes are left out, at most 13 words (G-45,
observed for 20 of 32 emitters, the rest inferred). The 2-D draws send `{x, y, z, w}` and optionally `{u, v}` per vertex directly (observed
`osos mem:0x0821a40c`); a clear is a full-target quad (G-77, observed). The attribute layout word (`+0x118`, mask bit 5) tells the unit which
inputs a vertex carries (G-113: an input the layout does not name reads (0, 0, 0, 0), a three-word input has w = 1, device).

## 4.5 Parameter memory

### 4.5.1 Allocation

The parameter-memory allocator (`osos mem:0x082d843c`, G-37, observed) rejects requests below 4 KiB, rounds a size to 4 KiB, reserves an
extra page and caps the main allocation at 8 MiB. It also allocates the 16 KiB (`0x4000`-byte) parameter page table (256-byte aligned), whose
device address the set-up writes to `+0x824` (section 4.5.3), and a separate 520-byte (`0x208`) auxiliary area aligned to 16 KiB (G-40, observed
`osos mem:0x082d7f18`, `0x082df608`, `0x082e9898`). The parameter page table is not an MMU level-2 table (section 4.6); its entry size and
format are not established (open). The area is reference
counted, allocated at window-surface creation with a default of 512 KiB and the register pairs of the set-up are kept for replay (G-37, observed
`osos mem:0x082baa88`, `0x082df920`, `0x086d135c`, `0x084320bc`).

### 4.5.2 Seed: 26 words

The first 104 bytes of a parameter allocation are written by `osos mem:0x082e0898` (G-36, observed and executed): words 0..4 are
`0xe0000000`, `0xa8800000`, `0x0e000000`, `0xd6887610`, `0x22220e80`; words 5..10 are 0; words 11..16 are `0x3f800000`; words 17..25 are 0. The
words are not shown to be a vertex or instruction format (open). Before each render the OS patches seed words 4 (`(old & 0xfffc3ffe) | control0`) and 8 (`(old & 0xfe000000) | control1`) with two control values from
the client context (`+0x128`, `+0x12c`) and words `0x1c`, `0x28`, `0x54` and `0x64` with four floating-point values computed from the padded target
dimensions (observed `osos mem:0x082a1f04`, `0x082e9898`; word positions in bytes per the descriptor patcher): the first two at
`0x1c` and `0x28`, the last two at `0x54` and `0x64`. `osos mem:0x082e9898` computes the four positive values with the
fixed-point-to-float routine `0x081b76f4`: without anti-aliasing, the padded width and height times `0x20000`, then 64.

The two control values are built once per target flush (`osos mem:0x082c0fc0`, G-47, observed): `+0x128` holds format bits (code 1
gives `0x4000`, `0x13` gives `0x8000`, `0x14` gives `0x18000`, that is bits 16:14 = 1, 2, 6 as in register `+0x650`, G-70) plus bit 0
when the pitch in pixels is not a multiple of 16; `+0x12c` holds the frame-buffer device address >> 7 with the pitch in pixels >> 4
shifted to bit 18. The renderer therefore finds the frame buffer through the seed as well as through register `+0x65c` (observed;
which of the two the hardware honours is open).

### 4.5.3 Set-up pairs

Set-up (`osos mem:0x082df920`, G-34, observed and executed) writes six ordered pairs; with P the parameter-memory device base, T the device address
of the parameter page table, B the first-page bias (1 on the recovered allocation path) and N the page count:

| Register | Value |
|---|---|
| `+0x824` | T |
| `+0x828` | `(P >> 12) + B` |
| `+0x82c` | `(P >> 12) + B + N - 1` |
| `+0x838` | 1 |
| `+0x83c` | P |
| `+0x6d8` | `0x09000000` |

The routine clears event `0x40`, masks its interrupt keeping the old mask, writes the six pairs, spins on status bit `0x40`, acknowledges and restores the
mask (G-34, observed). On the unit a set-up with a seed page and 31 pages (128 KiB) and a 16 KiB parameter page table was accepted and
event `0x40` appeared in both runs (G-35, device). The record of that run also gives 1,024 entries for the table, which at 4 bytes an entry
fills only 4 KiB of the 16 KiB; how many entries of which size the core reads is not established (open). The parameter-memory set-up survives the recovery by 16 reset cycles (G-65, device). The register values and held bits of the six
pairs are in [chapter 8](08-control-registers.md), section 8.6.

### 4.5.4 Exhaustion

When the OS runs out of parameter memory it uses a growth buffer and restarts as a partial render through `+0x80c` = 0 and
`+0x808` = 1 (G-61, observed `osos mem:0x0829a21c`, `0x082d6af8`, `0x082a2124`; the purpose is inferred and the path was not run on
the unit; the OS path is in [chapter 10](10-os-driver.md), section 10.7). On the unit, 160 quads of 14 words (marker 0 after each, marker 1 after the last)
were written with the FIFO occupancy polled to 0 before each quad: with 3 pages the status read 0 until 66 quads and `0x20` after the
next one, with 5 pages 133 and 134; the occupancy field then read 7 and did not fall within 200 ms, and geometry done never appeared (device, G-142).
That is 33.5 quads per page after the seed page at both sizes for this scene (random small quads on a 32 x 16 target; the per-quad
space depends on the tiles a quad touches). The same 160 unpaced quads at 6 pages (5 x 33.5 = 167 quads) left the status 0 with the
occupancy 0, with no `0x20`. The unpaced scenes at 3 and 5 pages froze the unit (G-66), which fits a CPU write that blocks on a FIFO
the core no longer takes (inferred; GPU-Q25). The runs ended at the poll timeout, so the acknowledge of `0x20`, the growth buffer and
the restart through `+0x80c` and `+0x808` were not run (open).

## 4.6 MMU and level-2 tables

The core has its own MMU (G-30, observed `osos mem:0x082ace28`, `0x082acd74`, `0x08294b34`). It has eight directory words at
`0x3b001000..0x3b00101c`, each covering 4 MiB (so eight cover the 32 MiB device space of section 4.1), a control register at
`+0x1020` and two flush page-number registers `+0x1024` and `+0x1028`. The OS maps pages one at a time with a growing device counter
and flushes each page after mapping it (G-30, observed).

Each directory word holds the physical address of one MMU level-2 table: 1,024 four-byte entries, one per 4 KiB page, so one table
maps 4 MiB (observed; the OS allocates eight such 4 KiB tables, [chapter 10](10-os-driver.md), section 10.2). An entry is the physical
page address with no flag bits seen (G-31, observed and device; the flag bits are open, GPU-Q24). On the unit all eight directory
words pointed to one MMU level-2 table and the MMU worked (G-31, device); a changed entry is used only after a flush (G-33, device).
The control bits, the flush forms and the stale-entry results are in [chapter 8](08-control-registers.md), section 8.11.

## 4.7 Contexts, tile lists and the target allocation

### 4.7.1 Context slots

The OS tracks two hardware context slots (G-27, observed `osos mem:0x081ccfb8`, `0x081cd060`, `0x081c78e4`, `0x082f0744`). The transfer paths write
`+0x864` = auxiliary address & `0x01ffc000`, `+0x820` = backing address & `0x01ffff00`, `+0x810` = slot (explicit-slot path) and then `+0x818` = 1 (load) or
`+0x814` = 1 (store), and wait for the software flag at state `+0x44` that event `0x100` sets. The new-context path writes `+0x810` and `+0x81c` and may clear
the backing store before the wait. The load and store naming is inferred from paired behaviour; the sequences and masks are observed. When the slot-acquire
finds neither slot free it wakes service work and polls with a deadline (observed). The device results of new context, store, load
and the second slot are in [chapter 8](08-control-registers.md), section 8.5 (G-28, G-29).

### 4.7.2 Target allocation

Target creation (`osos mem:0x082d7f18`, `0x082df608`, `0x082e9898`, G-40, observed) allocates, for padded tile counts X and Y:

| Buffer | Size | Alignment |
|---|---|---|
| Context | `align32(4 * max(Morton(X,Y), Morton(Y,X)))`, register `+0x840` | 256 |
| Slot word | 4 | 256 |
| Context auxiliary | 520 | 16384 |
| Tile list, two of them | `8 * X * Y` | 4 |

X and Y are the padded tile counts, `X = macro_w * macros_x` and `Y = macro_h * macros_y` (section 4.9). Morton interleaves the low 16
bits of its first argument into even bit positions and its second into odd ones (`osos mem:0x082e9b44`). Each list is grouped by
macro tile in row order; every entry of one group starts as `{0x22000000 | macro_x * macro_w | (macro_y * macro_h) << 8, 0}`
(observed, G-40). The two lists are the lists the geometry pass fills and the render pass reads; on the unit a single shared list produced the effect of G-29. Target size
limits are 2048 x 1024 (G-40); the parameter page table is 16 KiB (section 4.5.1).

## 4.8 FIFO occupancy and pacing

Status bits 23:16 of register `+0x12c` carry the FIFO occupancy that windows A and B share (G-26, G-42, G-48); the OS-side
rule is in section 4.2. Any driver that streams more than the occupancy allows must pace by that field. The device reads of the
field, including a paced writer that waited for it after each burst, are in [chapter 7](07-events-and-waits.md), section 7.7; the
freeze of the unit with an unpaced stream at small parameter memory is in [chapter 15](15-device-findings.md) (G-66).

## 4.9 Render-target tile grid memory plan

The render-target record (`osos mem:0x082d7f18`, `0x082e072c`, G-74, observed and executed) takes the tile geometry from state `+0xdc` (width 8), `+0xe0` (height 16), `+0xe4`
(horizontal rounding, the core type) and `+0xe8` (vertical rounding 1); anti-aliasing flags double the width (flag bit 0) and the height (flag bit 1) before the grid is formed.

| Field | Value |
|---|---|
| `+0x0c` tiles across | `rx * ceil(w / (rx * 8))` |
| `+0x10` tiles down | `ry * ceil(h / (ry * 16))` |
| `+0x14`, `+0x18` tiles per macro tile | core type 1: 4, 8 or 16 for up to 32, 64 or 128 tiles on that axis (`osos mem:0x082ea7a2`); core type 2: the whole grid |
| `+0x1c`, `+0x20` macro tiles | core type 1: ceil(tiles / macro size); core type 2: 1 |

Other core types return error 10; a core-type-1 grid of more than 128 tiles on an axis gives a macro size of 0 that the routine then divides by (observed). Both plans
were run on the unit (core type 2): the core-type-1 plan (macro tiles; 16 x 4 tiles at 128 x 64, 25 x 8 at 200 x 120) and the core-type-2 plan (one macro tile, even tile count,
26 x 8 at 200 x 120) drew identical exact pictures at 16 x 16, 32 x 16, 64 x 32, 128 x 64 and 200 x 120; the written pixels were the fill rectangle only, not whole tiles
(G-73, device). Larger targets were not run (open).
