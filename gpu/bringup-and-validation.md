# Bring-up and validation

The current evidence supports register/transport, VGPLite program loading and
an experimental single-target submission driver, not working independent graphics. No GPU-specific physical device test, rendered
frame, GLES conformance run or performance result is available.

## What has been validated

The original ARM/Thumb routines execute under Unicorn using the nano 5G OSOS
scatter layout. Native C and linked ARM/Thumb builds execute against the same scripted register
responses. The linked builds run their own instructions and physical-I/O adapter
in separate ARM1176 Unicorn instances. The comparison observes ordered MMIO
writes, return/output values where relevant, and reset delay arguments. See the
[compiled-code comparison](code-comparison.md) for results and limitations.

| Area | Comparison |
|---|---|
| Identity | Both encodings, types 1/2, feature-bit thresholds and invalid IDs |
| Event masks | Forty enable/disable comparisons with deterministic varied 32-bit masks |
| Parameter seed | All 104 output bytes |
| Register pairs | Ordered writes at representative render/start offsets |
| Reset | Partial masks and full `0x111`, 1/2/16 cycles; old mask restored |
| Parameter setup | Four page-count/bias cases; six register pairs and completion/ack sequence |
| FIFO transport | 0/1/7/31/32/33/64/86 words, including original switch and loop |
| FIFO terminator | Payload followed by the original seven-word constant tail |
| Context transfers | Both slots and both directions; OS synchronization wait stubbed after writes |

Additional contract checks cover invalid offsets before any batch write,
parameter-setup timeout and mask restoration, invalid sizes/alignments,
preservation of neighboring clock bits, context address masks and a sweep of
all 256 occupancy-field values with four reservation values. Sixteen native test
methods and fifteen methods for each linked ARM/Thumb binary pass. Each binary
matches 79 traces containing 701 writes, including the cold initializer's
sequence (`0x082900fc`, its OS services stubbed). The render-target tile grid
(`0x082e072c`) is compared field by field for core types 1 and 2. Both builds use ARM1176 with warnings
treated as errors and no external runtime library.

The native suite intercepts the original delay wrapper. The linked-binary suite
executes both original and replacement timer loops, including counter wraparound;
only context-transfer OS synchronization is stubbed. The parameter-memory model
raises event `0x40` immediately or after four status reads. This verifies software
control flow and trace agreement, **not** the GPU's handling of the page table.
No VGPLite instruction execution, rasterization, cache coherency or physical
bus timing is modeled.

The separate [VGPLite suite](vgp-lite.md) adds ten test methods for each native,
ARM and Thumb build: compiled-container parsing, all 24 byte orders, instruction/
slot/constant packet encoding, FIFO-A mapping and streaming, and bounded
timeout/resumption. It runs the original loader and packet builders with OS
services stubbed, then tests the original reservation/copy path against scripted
occupancy. It does not execute any uploaded VGP instruction.

The [submission suite](submission-driver.md) adds six test methods and 78
comparisons per native/ARM/Thumb build, covering 266,568 bytes of target, list,
seed, register and packet outputs. Complete-runtime tests exercise allocation
failures, invalid submissions, stale/split events, partial uploads, timeouts,
resource retention and recovery. Native runtime tests include memory/undefined-
behavior sanitizers; both target instruction sets execute the same scenario code.
These checks use synthetic completion and do not produce a rendered image.

## Device sequence

Each stage should produce a report before the next stage changes hardware
state. USB is the reporting path; a reset may erase volatile results.

1. Establish exclusive ownership, a live timer4 counter, peripheral mappings,
   and serialized access to shared clock registers. Record current clock bits
   before applying the recovered enable sequence.
2. Read identity through both supported query layouts and report the raw
   registers, selected path and decoded fields. Readback is the first GPU
   milestone; do not infer the physical ID from the software renderer string.
3. Record event/reset values, execute bounded reset cycles, and report their
   timings and post-reset state. Investigate the shared bus-control writes
   before adding them to a general port.
4. Establish IRQ53 trigger/ack behavior with a documented, bounded operation.
   The original ISR's poll at `0x39400004` must also be explained. Preserve raw
   status before acknowledgement; log unexpected bits separately.
5. Allocate and map parameter, page-table and context memory; prove CPU/GPU
   address correspondence and cache visibility. Test the six-pair parameter
   setup with a timeout. Record whether event `0x40` actually appears.
6. Capture the original stack's smallest offscreen clear job, including all
   registers, FIFO words, referenced memory, relocations, alignment, and cache
   operations. Reconstruct it with independent allocations and compare every
   output pixel. Keep output away from the display until this succeeds.
7. Add an untextured triangle, then textures, depth/stencil/blend variations,
   multiple tiles and repeated frames. Verify context reuse and completion
   before display handoff.
8. Integrate the proven surface path with the LCD compositor and add GLES API
   coverage. Pixel tests and lifetime tests are separate from speed tests.

This sequence describes required evidence, not completed device work. The
register library does not silently perform memory allocation, IRQ registration,
shared bus programming or a speculative render.

## Progress against the original questions

| Question | Status | Result / next dependency |
|---|---|---|
| Which graphics stack is in the image? | answered for software | ES-CM 1.1, MBXLite/VGPLite identity and extension resolver |
| Where are registers/FIFOs and clocks? | answered statically | [Register map](registers.md); device probe pending |
| How does reset/identity work? | answered for the recovered paths | Original-vs-C equivalence; device timing pending |
| How are commands transported? | recovered for selected paths | Register pairs, FIFO-B transport, FIFO-A streaming, FIFO-C delimiters |
| How are VGP programs loaded? | upload layer recovered | Compiled container and instruction/slot/constant packets; ISA, bindings and vertex execution unresolved |
| How is GPU memory organized? | layouts recovered | Parameter/context/list allocations and seed patches; physical translation/cache port unresolved |
| How is completion handled? | normal exclusive path implemented | Geometry event 10, paired render events 4/40; physical behavior and partial-render scheduler unresolved |
| Can independent code render a frame? | unresolved | Submission driver exists; needs platform translation/cache port, resolved scene and pixel validation |
| Is a replacement GLES implementation ready? | unresolved | API/state/geometry/texture frontend and display integration remain |

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Selected helper outputs and traces match original instructions | Routines listed in [evidence](evidence.md); [binary comparison](code-comparison.md) | emulated | Controlled inputs, scripted status; context wait stubbed | Device behavior and untested branches |
| Parameter timeout is handled without claiming completion | Bounded replacement behavior, event disabled/restored as documented | implementation contract, emulated | Synthetic missing completion | Recovery/reset policy for real failures |
| Compile succeeds for ARM1176 | Core and physical adapter compiled with strict diagnostics | build validation | Linked ARM/Thumb execution; no full firmware integration | Device execution and system integration |
| Physical graphics remains unproven | No GPU-specific device trace or pixel comparison in this reference | scope statement | This investigation | First device probe and independent frame |
