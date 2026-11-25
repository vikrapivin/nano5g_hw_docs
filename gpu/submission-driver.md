# VGPLite target memory and submission

The recovered single-target path now has an independent driver implementation:
parameter and target allocation through platform callbacks, new hardware
contexts, FIFO-A/FIFO-C submission, geometry completion, render-register
submission, fence polling, and explicit reset recovery. It accepts pre-encoded
geometry with resolved program and state bindings. It does not implement a GLES
state compiler, independently generate VGP instructions, or establish correct
pixels on hardware.

## Memory layout

`osos mem:0x082d843c` rounds usable parameter space to 4096 bytes, adds a seed
page, and limits the total to 8 MiB. Its page table is 16 KiB aligned to 256
bytes; a separate 520-byte auxiliary buffer is aligned to 16 KiB.
`osos mem:0x081ed230`, `0x082e7730` and `0x082f513a` maintain distinct CPU and
GPU addresses. An allocator callback must supply both; converting a CPU pointer
by an assumed constant offset is not justified by this evidence.

`osos mem:0x082df608` allocates the following per target:

| Storage | Bytes | GPU alignment |
|---|---:|---:|
| Context | `align32(4 * max(Morton(X,Y), Morton(Y,X)))` | 256 |
| Slot word | 4 | 256 |
| Context auxiliary storage | 520 | 16384 |
| Each of two tile lists | `8 * X * Y` | 4 |

Here `X = macro_w * macros_x` and `Y = macro_h * macros_y`, from the tile
layout in [memory and commands](memory-and-commands.md). Morton interleaves
the low 16 bits of its first argument into even positions and its second
argument into odd positions (`osos mem:0x082e9b44`). The arguments are padded
dimensions, not dimensions minus one.

Each list is grouped by macro tile in row order. Every entry in one group is
initialized to the same pair:

`{0x22000000 | macro_x * macro_w | (macro_y * macro_h << 8), 0}`

The original also allocates CPU bookkeeping for scheduling and exhaustion.
The independent driver supports one exclusive job and reports exhaustion as
a fault requiring recovery; it does not reproduce the original partial-render
and allocation-growth scheduler.

## Seed and register plan

`osos mem:0x082e9898` computes four positive fixed-point-to-float values using
`0x081b76f4`. Without antialiasing, these are conversions of padded pixel width
and height multiplied by `0x20000`, then by `64`. The conversion treats its
input as signed positive 16.16 and truncates the mantissa.

`osos mem:0x082a1f04` patches the parameter seed:

| Word offset | Value |
|---|---|
| `04` | `(old & 0xfffc3ffe) | control0` |
| `08` | `(old & 0xfe000000) | control1` |
| `1c`, `28` | first two converted dimensions |
| `54`, `64` | last two converted dimensions |

The two controls originate in client context offsets `128` and `12c`.
Their complete state-generation rules are not supplied by the submission
interface; the command producer must resolve them.

`osos mem:0x081e35e0` builds geometry and render register pairs. Its caller
`0x082c1a88` supplies list pointer `608`, background color `63c`, and depth
clear value at `6dc`. For the implemented no-antialiasing, no-depth-buffer
branch, the render list contains twenty pairs, in this order:

`608, 610, 614, 618, 61c, 63c, 644, 648, 64c, 650, 654, 658, 65c, 660,
674, 6d0, 6dc, 860, 60c, 680`

The framebuffer format codes `1`, `0x13`, and `0x14` map to register `650`
values `1`, `2`, and `6`. These numeric mappings are observed; channel order
and bytes-per-pixel have not been validated on a device. The driver conservatively
requires a word-aligned stride of at least four bytes per pixel and enough
mapped memory for every row. This is an implementation restriction, not a claim
that every format uses four bytes per pixel.

## Vertex packets and job order

The helpers at `osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`,
`0x0820afae`, and `0x081c66a0` emit header opcodes `4`, `5`, `6`, `7`, and
`e`. All include an output-control word; `6` and `e` also include the line/point
size word. The lower 28 header bits come from client context `110`. A complete
mapping of these fields to all GLES primitive and pipeline states is not claimed.

`osos mem:0x081ffa68` packs the observed input formats into four-bit slots:
position `3`, packed color `5`, and texture coordinates `2`.
`0x081daef2` builds a 16-pixel tile rectangle; it is emitted after `0x10000010`.
These helpers construct fields, not a complete independent vertex-state compiler.

`osos mem:0x081e2706` writes through handle offset `30`, hence physical FIFO C.
Its callers `0x0820a13c` and `0x0821a3d6` supply `0` and `1`. Capacity is shared
with FIFO A, using the same reservation arithmetic. FIFO C must remain ordered
with the A packets and vertex words it delimits.

The reconstructed exclusive-job sequence is:

1. Synchronize initialized context/list/framebuffer memory for device access.
2. Select context slot zero at `810`, write `81c = 1`, wait for event `100`,
   and acknowledge it (`osos mem:0x081cd060`).
3. Set `85c` while preserving bits `388`, write the six geometry pairs
   `840, 844, 84c, 850, 854, 858`, then `800 = 1`
   (`osos mem:0x082c1a88`).
4. Stream the producer's program/state/vertex segments to A and control
   words to C. Append `0xf0000000` to A (`osos mem:0x082bb186`). This is
   separate from the seven-word FIFO-B terminator.
5. Wait for geometry event `10`; acknowledge it. The original handler
   marks the target list ready for rendering (`osos mem:0x0829a1b8`).
6. Synchronize and patch the seed, select render slot zero at `6ec`, and
   write the twenty render pairs (`osos mem:0x08299d58`).
7. Accumulate render events `4` and `40`, even when they arrive in separate
   reads. Acknowledge `4` with mask `c` and `40` with mask `40`.
   Only their conjunction completes the render in `osos mem:0x083ac144` /
   `0x0829a0c0`. Invalidate the framebuffer before returning it to the CPU.

These steps combine recovered primitives under a new single-job ownership
policy. The whole sequence has not been demonstrated as an offscreen render on
hardware. Pixel correctness, framebuffer format interpretation, cache policy,
and the producer's complete state remain device-validation requirements.

## Lifetime and failure behavior

Opening the driver probes and resets the exclusive GPU, allocates its buffers,
initializes parameter memory and leaves interrupts disabled for polling.
Physical mappings, clocks and cache operations belong to the platform port.
The driver does not install interrupt 53 or program the shared bus words.

Allocation failures before submission unwind in reverse order. Once a kick or
context operation is issued, a timeout pins all allocations. A partial FIFO
upload records its segment and word progress and requires explicit recovery.
Closing or starting another job while broken or busy is rejected.

A render wait timeout leaves the fence active, so it may be polled again.
Completion requires both event bits; stale bits are cleared before each phase.
Event `20` during geometry/render is reported as a parameter-exhaustion fault.
Recovery resets the GPU, fails the outstanding fence, and reinitializes owned
storage. A failed recovery continues to pin memory. Successful reset-based
recovery is still a software sequence whose physical behavior needs testing.

The port must serialize all calls and preserve exclusive ownership of both FIFO
paths. It must keep external textures, framebuffer mappings and other referenced
resources valid until completion or successful recovery. The producer supplies
cache synchronization for its external input resources. No automatic reset,
allocation retry, or instruction-safety validation is hidden in submission.

## Validation

Original firmware instructions are executed for target allocation sizes and
initial contents, scale conversion, seed patching, render-register planning,
draw headers, input-layout fields, clip fields, FIFO-C writes and context-new
writes. Allocators, locks, scheduling, stream sinks and completion waits are
stubbed where explicitly outside the routine under test.

The same independent helpers execute as native C and linked ARM/Thumb code.
A separate runtime model exercises allocation failure at every allocation,
invalid descriptors without submission, split/stale completion bits, fence
reuse, partial packets, parameter/context/geometry timeouts, exhaustion,
failed recovery, and refusal to free outstanding storage. Native tests include
address and undefined-behavior sanitizers; ARM/Thumb execute the complete
runtime against the same scripted callbacks. None models VGP instructions or
rasterization. No physical pixel result is claimed.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| CPU and GPU allocation addresses are distinct | `osos mem:0x081ed230`, `0x082e7730`, `0x082f513a` | observed | allocator wrappers and heap block fields | Physical mapping/cache policy |
| Target sizes and list initialization recovered | `osos mem:0x082df608`, `0x082e9b44`, `0x082e9898` | observed, emulated | Two core types, no AA, bounded dimensions | Device consumption and partial-render growth |
| Seed patches and register plans recovered | `osos mem:0x082a1f04`, `0x081e35e0`, `0x082c1a88` | observed, emulated | No depth buffer or AA; three format codes | Complete state controls and pixel formats |
| Primitive headers and FIFO-C delimiters recovered | `osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`, `0x081c66a0`, `0x081e2706` | observed, emulated | Listed header/control branches | Full primitive/state mapping |
| Scene flush precedes geometry event, render needs two events | `osos mem:0x082bb186`, `0x0829a1b8`, `0x08299d58`, `0x083ac144`, `0x0829a0c0` | observed; replacement lifetime model tested | Exclusive normal submission, exhaustion treated as fault | Physical rendering and reset recovery |
