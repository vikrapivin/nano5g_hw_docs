# nano 5G GPU: reference

The nano 5G (S5L8730) has a PowerVR **MBX Lite** tile renderer fed by a **VGP Lite**
vertex processor. The OS identifies the stack as OpenGL ES-CM 1.1, renderer
"PowerVR MBXLite with VGPLite". The hardware path is a register aperture, three
FIFO apertures, parameter memory, a page-table MMU, two context slots and
interrupt 53. This section describes the hardware and the way the iPod OS drives
it. One unit (core type 2) was measured; the measurements are marked as device
tests.

**What is established:** identity, clocks, reset, parameter-memory set-up, the
MMU, context creation, 2-D fills, textured 2-D quads, 3-D quads through vertex
programs, and the vertex instruction set (all 32 opcode values executed).
**What is not:** a correct 3-D image (the quad covers a quarter of the
predicted area), depth, blending, anti-aliasing, most texture formats, and the
interrupt path. [Capabilities](capabilities.md) lists the status of each item.

The same hardware as one self-contained book with numbered chapters, finding IDs and the open questions:
[GPU book](../gpu-book/README.md).

## Reading order

1. [Capabilities](capabilities.md): what the GPU does on this unit, as measured
   and as used by the OS; limits; throughput; what is unproven.
2. [MBX Lite: the complete hardware path](mbx.md): addresses, clocks, the
   interrupt, registers, bring-up, one frame, scene words, textures,
   presentation.
3. [VGP Lite machine model and instruction set](vgp-lite-isa.md): register
   files, encoding, a reference entry for each of the 32 opcode values, the
   15-stage fixed-function pipeline and the constant map.
4. [Driver walk-through](submission-driver.md): how the OS initialises, creates
   contexts, turns GL calls into state words, uploads vertex programs, submits a
   frame, handles completion and errors, manages buffers and powers down.
5. [Architecture and software stack](architecture.md): interfaces, ownership and
   the path from an application to displayed pixels.
6. [Registers, clocks and interrupts](registers.md): physical map, identity,
   reset sequences, event handling and read-back masks.
7. [Memory and command submission](memory-and-commands.md): structures, address
   domains, page set-up, FIFO words and context transfers.
8. [OpenGL ES interface](opengl-es.md): identified API behaviour and the
   extension resolver.
9. [VGPLite program loading](vgp-lite.md): compiled container, byte order,
   instruction and constant packets.
10. [Bring-up and validation](bringup-and-validation.md): what is proven and what
    needs device evidence.
11. [Evidence and routine map](evidence.md): image identity and exact addresses.

## Evidence vocabulary

**Observed** means a value or control flow in an image; **inferred** means a
stated interpretation of that evidence; **executed** means execution of original
instructions with controlled inputs; **device** means observation on physical
hardware. Device results from one unit (core type 2) are in [registers](registers.md) (identity, read-back masks, status values), [MBX Lite](mbx.md)
(reset, parameter set-up, MMU, frames) and the [VGP Lite instruction set](vgp-lite-isa.md) (99 test vertex programs, three of which stopped the
vertex processor; 257 further single-case programs fixed the number format, the 8-bit colour rule, special values, bank 3, constants, unsent inputs, the `a0` range and the `arl` distances). 3-D quads cover the viewport-formula rectangle exactly once the state packet holds the words its mask selects; stage 11 must be resident for 2-D draws; both 2-byte frame-buffer formats and the triangle strip, fan and list headers work; targets up to 200 x 120 draw exactly. A stalled vertex processor is recovered by 16 reset cycles; the clock gates may be closed for at least 1 s without losing state; a CPU store sets status bits. The depth test works inside one frame (`0x6dc = 0x3f800001`); the parameter memory raises event `0x20` when full (67 quads at 3 pages, 134 at 5); the interrupt arrives three times per frame with enable `0x8775`. Depth buffer format, blending factors against a destination, anti-aliasing coverage, trilinear and compressed textures, larger targets, the role of enable bit 15 and any GLES result are not established.
General timer and memory-system device results are cited separately where relevant.

Addresses beginning with `osos mem:` are execution addresses, not file offsets.
The OS image is scatter-loaded; `mem:` addresses are run-time addresses. A
renderer string identifies the software's target; it is not a hardware ID read.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Software identifies as ES-CM 1.1, MBXLite with VGPLite | `osos mem:0x0801894c`, table `0x08431d14`, strings `0x0853c4d2..0x0853c500` | observed | OSOS query wrapper and referenced table | Device-reported IDs and conformance |
| Hardware transport and initialisation | `osos mem:0x082900fc`, `0x082df920`, `0x082a2044` | observed | listed routines and direct dependencies | complete scene encoding |
| VGP compiled programs and upload packets | [VGPLite program loading](vgp-lite.md) | observed | container, metadata paths, packet builders, FIFO-A transport | bindings, physical execution |
| The unit identifies as core type 2 and runs 2-D and 3-D frames and 96 of 99 test vertex programs; frames of two or more primitives without a state packet between them did not complete (2 to 160 quads); with a state packet before the second primitive they did | [registers](registers.md), [MBX Lite](mbx.md), [instruction set](vgp-lite-isa.md) | device test | one unit; 32 x 16 and 64 x 32 targets | depth buffer format, blend factors, anti-aliasing, trilinear and compressed textures, targets above 200 x 120, the `arl` stall's cause (GPU-Q03), the multi-quad stall and the factor of 3 in long chains (GPU-Q13), the release of the core after `0x20` (GPU-Q25), enable bit 15 and the line (GPU-Q28) |
| Open questions of the GPU pages are numbered GPU-Q01 to GPU-Q40 | [instruction set](vgp-lite-isa.md#9-open-questions), [capabilities](capabilities.md#12-open-questions), [driver walk-through](submission-driver.md#14-open-questions) | — | — | — |
