# Memory and command submission

The GPU consumes more than a framebuffer address. The recovered software keeps
parameter pages, page tables, context backing storage, render records, FIFO
streams, synchronization records and output surfaces. These have different
address domains and lifetimes.

## Address domains

Keep CPU pointers, CPU physical addresses and GPU-local address fields distinct.
The hardware initializer stores a memory-related base `0x0a000000` in its state
at `+0x110`; its complete interpretation has not been established. Context
transfer helpers explicitly mask two fields to `0x01ffc000` and `0x01ffff00`.
This is evidence of limited GPU address fields, **not** permission to truncate
an arbitrary CPU pointer and assume it addresses the desired allocation.
The allocator at `osos mem:0x081ed230` exposes separate CPU, GPU and handle
outputs. Its heap-block translation fields are described in
[target allocation and submission](submission-driver.md); a physical mapping
policy is still required from the platform.

The CPU's uncached alias and cache behavior are described in
[CPU and memory](../cpu-memory.md). A CPU barrier alone does not clean
cached vertex/parameter data or invalidate a cached render target. Ownership
must pass explicitly between CPU, GPU and display consumers.

## Hardware-state fields

These are byte offsets into the `0x19c`-byte record allocated at
`osos mem:0x082900fc`, not GPU registers:

| Offset | Observed meaning |
|---|---|
| `000`, `004` | event and reset polarity flags, initialized to 1 |
| `008` | core type, later populated by identity probe |
| `010`, `011` | major/minor bytes |
| `014` | core revision |
| `018` | feature flags |
| `01c` | aperture address bias, zero in this path |
| `02c` | operation-completion state, used in FIFO drain/power paths |
| `030`, `034` | queue/engine availability state |
| `044`, `048` | software completion flags for events `0x100`, `0x200` |
| `054`, `058` | ownership of the two context slots |
| `07c`, `0a0` | submission bookkeeping records, allocated as 0x1c/0x20 bytes |
| `080`, `084` | coupled completion flags for events `0x4`, `0x40` |
| `0ac`, `0b0` | FIFO reservation/capacity state |
| `0f0`, `0f4` | parameter-memory manager pointer and reference count |
| `104`, `108`, `10c` | mapped register pointer, physical register base, extent |
| `110` | initialized to `0x0a000000`, exact address-domain role unresolved |
| `114`, `118`, `120` | mapped window A, extent, physical base |
| `124`, `128`, `130` | mapped window B, extent, physical base |
| `134`, `138`, `140` | mapped window C, extent, physical base |
| `148`, `14c`, `150` | mapped timer pointer, physical counter, extent |
| `158`, `15c`, `160` | scratch allocation CPU address, device address, allocation handle |

Identical numeric offsets in this structure and in the register aperture must
not be confused. For example, state `+0x134` is a FIFO pointer, whereas register
`+0x134` clears events.

## Parameter-memory allocation and seed

`osos mem:0x082d843c` rejects requests below 4 KiB, rounds a size to a 4 KiB
boundary, reserves an additional page, and caps the main allocation at 8 MiB.
It also allocates a `0x208`-byte scratch area with requested alignment `0x4000`
and a `0x4000`-byte auxiliary area with requested alignment `0x100`. The helper
returns CPU/device/handle values separately. Their translation and initialization
must be understood before reproducing the whole allocator.

`osos mem:0x082e0898` fills the first 104 bytes of a parameter-memory allocation:

| Word indices | Values |
|---|---|
| 0..4 | `e0000000`, `a8800000`, `0e000000`, `d6887610`, `22220e80` |
| 5..10 | zero |
| 11..16 | `3f800000` |
| 17..25 | zero |

This is an observed seed record. The float-like `3f800000` pattern and the other
words do not yet establish a vertex or instruction format. The routine
produces this seed under controlled execution.

## Parameter setup

`osos mem:0x082df920` builds six offset/value pairs. With `P` the parameter
allocation's device base, `T` the auxiliary page-table device address, `B` the
first-page bias, and `N` the page count:

| Register | Value |
|---|---|
| `824` | `T` |
| `828` | `(P >> 12) + B` |
| `82c` | `(P >> 12) + B + N - 1` |
| `838` | `1` |
| `83c` | `P` |
| `6d8` | `0x09000000` |

The caller supplies bias 1 in the recovered allocation path. The helper clears
event `0x40`, disables its interrupt while preserving the old mask, writes the
six pairs, spins until status bit `0x40`, clears it and restores enabled bits.
The poll has no time limit. Scripted completion shows the control flow only; it
does not show that the physical GPU accepts these allocations (the set-up was
accepted on the unit, see [MBX Lite](mbx.md)).

## Context transfer

The software tracks two hardware context slots. Acquisition at
`osos mem:0x081ccfb8` chooses an unused ownership field at state `+0x54` or
`+0x58`; if neither is free it wakes service work and polls with a deadline.

Transfer paths at `0x081c78e4` and `0x082f0744` emit:

1. `+0x864 = auxiliary & 0x01ffc000`.
2. `+0x820 = backing & 0x01ffff00`.
3. `+0x810 = slot` for the explicit-slot path.
4. `+0x818 = 1` for the load path, or `+0x814 = 1` for the store path.

They wait for the software completion field at state `+0x44`, set by event
`0x100`. The new-context path at `0x081cd060` writes `+0x810` and `+0x81c` and
may clear backing storage before waiting. Load/store naming is inferred from
paired behavior; the sequences and masks are observed (executed original routines, OS synchronization stubbed after the register writes).

## FIFO-B words

`osos mem:0x082a2044` takes a pointer to a FIFO address, a source pointer and a
byte count. It shifts the count right by two, copies in blocks of up to 32
words using a Thumb switch into an unrolled block, and writes every word to the
**same FIFO address**. It does not increment the destination. Trailing bytes
are ignored by the original.

**Occupancy on the unit (device test).** With a pass-through program and 14-word quads, the occupancy field (status bits 23:16) read 0 within 1 us after every burst of 84
words plus markers written to window A (27 bursts, 160 quads, parameter memory of 7 pages), and read 0 after complete scenes whose geometry never finished, so the core took
the stream even when it raised no event. It read `0x80` after a stalled vertex processor had been fed a frame (submission-driver 9.8). With parameter memory of 3 pages
or 5 pages, a stream of 160 quads written without waiting stopped the unit on USB; written with a wait for an empty FIFO before each quad it raised `0x20` after 67 and 134 quads and the occupancy field stuck at 7 (submission-driver 9.9).

The call at `0x08299b10` uses window B and computes free bytes as:

`4 * (0x7b - ((status_at_12c >> 16) & 0xff)) - reserved_bytes`

It requires room for payload plus `0x1c` bytes, caps its published available
space at `0x174`, and updates queue state while holding locks. 
After the payload the original writes seven words from
`osos mem:0x084526cc`: `f0000000` followed by six `70000000` words. This is the
observed terminator/padding pattern, not a fully decoded opcode specification.
The power path also writes `f0000000` directly into window A after a write of
1 to window C, then waits for software state. Those are distinct paths; the
B terminator cannot be assumed sufficient for every engine operation.

## Render jobs

Submission callback `osos mem:0x08299d58` checks dependencies and slot state,
patches a render descriptor, writes a selected context value to `+0x6ec`, and
either emits a register-pair array or follows a resume path. Rendering setup
`0x082c1a88` calculates several address/color/dimension pairs and starts through
`+0x800`. The descriptor patcher `0x082a1f04` updates words at descriptor
`+0x04`, `+0x08`, `+0x1c`, `+0x28`, `+0x54`, and `+0x64` from state fields.
Those positions are useful anchors, but do not constitute a complete scene
format. [VGPLite program containers and upload packets](vgp-lite.md) are now
described separately; instruction semantics, full bindings, tile lists, texture
layout, resource relocation and render-target semantics remain open.

## Render-target tile grid

`osos mem:0x082d7f18` creates a render target of at most 2048 × 1024 pixels.
Flag bit 0 doubles the width and bit 1 the height before the grid is computed
(anti-aliasing). `osos mem:0x082e072c` then fills the target record from the
device state's tile geometry (`+0xdc` tile width 8, `+0xe0` tile height 16,
`+0xe4` horizontal rounding = core type, `+0xe8` vertical rounding 1):

| Target field | Value |
|---|---|
| `+0x0c` tiles across | `r_x · ⌈w / (r_x · 8)⌉` |
| `+0x10` tiles down | `r_y · ⌈h / (r_y · 16)⌉` |
| `+0x14`, `+0x18` tiles per macro tile | core type 1: 4, 8 or 16 for up to 32, 64, 128 tiles on that axis (`osos mem:0x082ea7a2`); core type 2: the whole grid |
| `+0x1c`, `+0x20` macro tiles | core type 1: ⌈tiles / macro size⌉; core type 2: 1 |

Other core types return error 10. On core type 1 a grid of more than 128 tiles
on one axis gives a macro size of 0, which the routine then divides by. The
grid, context/list allocation and selected register fields have been reproduced
under controlled execution for core types 1 and 2; see [target submission](submission-driver.md).

**Device test.** On the unit (core type 2) both plans were run: the core-type-1 plan (macro tiles of 4, 8 or 16 tiles; 16 x 4 tiles at
128 x 64, 25 x 8 at 200 x 120) and the core-type-2 plan (one macro tile, tiles across rounded up to an even count, 26 x 8 at 200 x 120).
Both completed and drew identical pictures at 16 x 16, 32 x 16, 64 x 32, 128 x 64 and 200 x 120: 2-D fills were exact to the pixel and the
written pixels were the fill rectangle only, so the output is not rounded to tiles. Larger targets were not run.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Render-target tile grid: 8 × 16-pixel tiles, macro tiles on core type 1 | `osos mem:0x082d7f18`, `0x082e072c`, `0x082ea7a2` | observed, executed | Render-target creation path | Targets larger than 200 × 120 |
| Both tile plans draw identical, exact pictures from 16 × 16 to 200 × 120 on the core-type-2 unit | 8 frames per kind | device test | five sizes | larger targets |
| Hardware state layout and aperture pointers | `osos mem:0x082900fc` and cited consumers | observed | Initializer, submission and ISR paths | Unlisted fields and translation |
| Main parameter storage uses 4 KiB page arithmetic and an 8 MiB cap | `osos mem:0x082d843c` | observed | Allocation entry | Helper allocation semantics |
| Seed is 26 words | `osos mem:0x082e0898` | observed, executed | Entire seed helper | Packet meaning |
| Parameter setup writes six ordered pairs | `osos mem:0x082df920` | observed, executed | Polarity 1, synthetic completion | Physical acceptance and timing |
| Two context slots and address masks | `osos mem:0x081ccfb8`, `0x081c78e4`, `0x082f0744` | observed; transfer naming inferred | Slot acquisition and transfer helpers | Full ownership lifecycle |
| FIFO destination is fixed across words | `osos mem:0x082a2044`, switch blocks `0x082a207e..0x082a2104` | observed, executed | Counts crossing 32-word boundary | FIFO A/C formats |
| FIFO-B room rule and seven-word tail | `osos mem:0x08299b10`, data `0x084526cc` | observed; transport executed | Payload/tail writes and capacity formula | Complete packet interpretation |
| Render descriptor has patches and dependencies | `osos mem:0x08299d58`, `0x082a1f04`, `0x082c1a88` | observed | Selected submission path | Independent scene generation |
| Occupancy field 0 within 1 us after each 84-word burst of window-A writes (27 bursts); 0 after scenes that raised no event; unpaced 160-quad streams stop the unit with 3 and 5 pages of parameter memory, not 7 or 31 | status reads after each burst; 5 stream runs | device test | one scene, one program | the stop mechanism; behaviour at 6 pages |
