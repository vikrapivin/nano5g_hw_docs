# Bring-up and validation

The current evidence supports register/transport and VGPLite program-loading analysis, backed by device tests on one unit. The device tests cover the register path (identity, reset,
parameter set-up, MMU, events), 2-D and 3-D frames of 32 x 16 and 64 x 32 pixels and 51 test vertex programs; they
did not cover a GLES conformance run, performance, depth buffer format, blending or multi-tile targets.

## Executed original routines

Original ARM/Thumb routines were executed with controlled inputs, using the nano 5G OSOS
scatter layout and scripted register responses. Ordered MMIO writes, return/output values
and reset delay arguments were recorded. The parameter set-up trace is in
[the driver walk-through](submission-driver.md#executed-parameter-set-up-routine).

| Area | Executed cases |
|---|---|
| Identity | Both encodings, types 1/2, feature-bit thresholds and invalid IDs |
| Event masks | Forty enable/disable operations with deterministic varied 32-bit masks |
| Parameter seed | All 104 output bytes |
| Register pairs | Ordered writes at representative render/start offsets |
| Reset | Partial masks and full `0x111`, 1/2/16 cycles; old mask restored |
| Parameter setup | Four page-count/bias cases; six register pairs and completion/ack sequence |
| FIFO transport | 0/1/7/31/32/33/64/86 words, including the switch and unrolled loop |
| FIFO terminator | Payload followed by the seven-word constant tail |
| Context transfers | Both slots and both directions; OS synchronization wait stubbed after writes |

The cold initializer (`0x082900fc`, OS services stubbed) and the render-target tile
grid (`0x082e072c`, core types 1 and 2) were executed as well. The original delay
routines ran against a synthetic counter, including counter wraparound; only
context-transfer OS synchronization was stubbed.

The scripted parameter memory raises event `0x40` immediately or after four status
reads. This shows software control flow and the written values, **not** the GPU's
handling of the page table. No VGPLite instruction execution, rasterization, cache
coherency or physical bus timing is involved.

The [VGPLite page](vgp-lite.md) describes the original container loader, packet
builders and reservation/copy path executed with OS services stubbed and scripted
occupancy. No uploaded VGP instruction was executed.

## Device results

Device test, one unit: identity read through the second encoding (core type 2, revision 3,
major 1, minor 5) with every other identity word 0; sixteen reset cycles of `0x111`/`0` with 500 us waits, `+0x85c = 0x80`,
completed (`+0x85c` before: `0x8000`); events: status `0x100`, `0x10`, `0x4c` and `0x40` appeared where expected, IRQ 53 itself was not
exercised and `0x39400004` read 0 before and after the reset (it read 1 once at the end of a register walk); the six-pair parameter set-up and the MMU were accepted
and event `0x40` appeared; an empty-scene clear drew nothing, while a 2-D fill drew exactly the requested rectangle once the stage-11
program was resident; a 3-D quad through a pass-through program drew the rectangle the viewport formulas give once the state packet held the words its mask selects (an extra zero word had quartered the area in the first frames), an 8 x 8 texture was
sampled (red and green seen, blue not) and 21 of 22 programs matched the instruction-set model; 29 further programs (arl forms, constant and register limits, 17 absent opcodes) then executed, three of which stopped the vertex processor; 48 more (five absent opcodes measured, `arl` lane and rounding, the 128-entry constant file, temporaries, bank 3, encoding bits and precision) all completed.

## Progress against the original questions

| Question | Status | Result / next dependency |
|---|---|---|
| Which graphics stack is in the image? | answered for software | ES-CM 1.1, MBXLite/VGPLite identity and extension resolver |
| Where are registers/FIFOs and clocks? | answered statically; read on a device | [Register map](registers.md); identity, write masks and status values measured |
| How does reset/identity work? | answered for the recovered paths | Original routines executed; sixteen reset cycles completed on the unit |
| How are commands transported? | recovered for selected paths | Register pairs, FIFO-B transport, FIFO-A streaming, FIFO-C delimiters |
| How are VGP programs loaded? | upload layer recovered | Compiled container and instruction/slot/constant packets; ISA, bindings and vertex execution unresolved |
| How is GPU memory organized? | layouts recovered | Parameter/context/list allocations and seed patches; physical translation/cache behavior unresolved |
| How is completion handled? | normal exclusive path recovered | Geometry event 10, paired render events 4/40; physical behavior and partial-render scheduler unresolved |
| Has a frame been drawn on a device? | frames drawn by a test sequence | 2-D rectangle exact, 3-D quad at the exact formula rectangle |

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Selected helper outputs and write traces from original instructions | Routines listed in [evidence](evidence.md) | executed | Controlled inputs, scripted status; context wait stubbed | Device behavior and untested branches |
| Physical graphics is partly demonstrated | Register walk, status values, 2-D and 3-D frames, texture sample and 51 programs on one unit ([MBX Lite](mbx.md), [instruction set](vgp-lite-isa.md)) | device test | 32 x 16 and 64 x 32 targets; core type 2 with a tile plan for type 1 | Depth buffer format, blend, multi-tile, GLES |
