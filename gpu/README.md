# nano 5G GPU: OpenGL ES to hardware

The nano 5G OS contains a PowerVR MBXLite/VGPLite graphics stack identifying
itself as OpenGL ES-CM 1.1. Its hardware path uses a dedicated register aperture,
three FIFO apertures, parameter memory, two context slots, and interrupt 53.
These are findings from the nano 5G firmware, with a subset independently
reproduced by executing its ARM/Thumb routines.

A register-level implementation now covers identity, clock control, event masks,
reset, parameter-memory initialization, context transfers and raw FIFO-B writes.
The [VGPLite layer](vgp-lite.md) additionally reads compiled program containers,
encodes instruction/slot/constant uploads and streams through FIFO A with bounded
polling and partial-progress reporting. The [submission driver](submission-driver.md)
adds allocation callbacks, target memory, new contexts, FIFO-C controls,
render-register submission, fences and explicit recovery.
**Independent scene generation, hardware rendering and a replacement OpenGL ES
implementation remain unresolved.** A successful FIFO write means data was
issued, not that a frame was rendered or displayed.

## Reading order

0. [MBX Lite: the complete hardware path](mbx.md): one self-contained page with
   addresses, file offsets, the interrupt install, registers, bring-up, one frame,
   and the name of every routine.
0. [VGP Lite machine model and instruction set](vgp-lite-isa.md): registers,
   instruction encoding, opcodes, the 15-stage fixed-function pipeline and the
   constant map.
1. [Architecture and software stack](architecture.md): interfaces, ownership and
   the path from an application to displayed pixels.
2. [Registers, clocks and interrupts](registers.md): physical map, identity,
   reset sequences and event handling.
3. [Memory and command submission](memory-and-commands.md): recovered structures,
   address domains, page setup, FIFO words and context transfers.
4. [OpenGL ES interface](opengl-es.md): identified API behavior, extension
   resolver and the separation between strings and verified functionality.
5. [Bring-up and validation](bringup-and-validation.md): what is proven, what
   needs device evidence, and the route to a first independent frame.
6. [Compiled-code comparison](code-comparison.md): ARM/Thumb execution against
   OSOS, exact GPU write traces and instruction-level differences.
7. [Evidence and routine map](evidence.md): image identity, exact addresses,
   unanswered questions and reproducibility boundaries.
8. [VGPLite program loading](vgp-lite.md): compiled container, byte order,
   instruction/constant packet framing, FIFO-A mapping and validation limits.
9. [Target memory and submission](submission-driver.md): allocation layout,
   draw headers, geometry/render phases, fences, failure policy and test scope.

## Evidence vocabulary

**Observed** means a value or control flow in an image; **inferred** means a
stated interpretation of that evidence; **emulated** means execution of original
instructions with controlled inputs; **device** means observation on physical
hardware. No GPU-specific device result is claimed here. General timer and
memory-system device results are cited separately where relevant.

Addresses beginning with `osos mem:` are execution addresses, not file offsets.
The [image layout](../00-images-and-tooling.md) describes scatter loading. A
renderer string identifies the software's target; it is not a hardware ID read.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Software identifies as ES-CM 1.1, MBXLite with VGPLite | `osos mem:0x0801894c`, table `0x08431d14`, strings `0x0853c4d2..0x0853c500` | observed | OSOS query wrapper and referenced table | Device-reported IDs and conformance |
| Hardware transport and initialization are recoverable | `osos mem:0x082900fc`, `0x082df920`, `0x082a2044` | observed; selected helpers emulated | Listed routines and direct dependencies | Complete scene encoding and physical rendering |
| Replacement includes exclusive single-target submission | [Submission evidence](submission-driver.md) | observed helpers, emulated software | No-AA/no-depth branch, pre-encoded geometry, scripted completion | Platform port, complete state producer, pixels, GLES, display |
| VGP compiled programs and upload packets are recovered | [VGPLite routine map and validation](vgp-lite.md) | observed, emulated | Container, selected metadata paths, packet builders, FIFO-A transport | ISA, complete bindings, physical execution |
