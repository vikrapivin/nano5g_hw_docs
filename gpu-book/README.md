# nano 5G GPU: MBX Lite tile renderer and VGP Lite vertex processor

These documents describe the graphics hardware of the iPod nano 5G (S5L8730): the MBX Lite tile renderer
(the tile accelerator that rasterises, textures and blends into a frame buffer in memory), the VGP Lite vertex
processor in front of it, the page-table MMU, the parameter memory, the three command FIFO windows, the status and
interrupt path, and the way the original firmware drives them. They cover the engine's behaviour, registers, memory
maps, command words, instruction set, events, timing and interfaces. Each statement about the hardware carries its
evidence class and a finding ID.

The documents form a book of numbered chapters with evidence classes, per-chapter anchors and finding IDs.
Chapter 1 defines the evidence classes, the numbering and the
terms ([conventions](01-overview.md#12-numbering-names-and-notation)). Chapters 2 to 11 are the reference chapters
that describe the hardware and the driving of it. Chapter 12 describes the experiments. Chapters 13 to 15 hold the
evidence: the outcomes, their interpretation and the device findings. Chapter 16 lists the open questions, and
chapter 17 is the finding list with the `G-nn` IDs cited throughout.

The compiled book [N5G_GPU.pdf](N5G_GPU.pdf) contains the same 17 chapters with a linked contents page and
chapter/section bookmarks.

## Chapters

| chapter | title | content |
|---|---|---|
| 1 | [Overview and terms](01-overview.md) | evidence classes and the caveats that hold for the whole book (defined only here), numbering, outcome names, terms, the blocks (MBX Lite tile accelerator, VGP Lite vertex processor, MMU, parameter memory), a short overview of the data path, scope of the device evidence, how the core draws a frame in two passes (geometry into parameter memory, then tile by tile) |
| 2 | [Architecture: frame life cycle, start, stop, reset and fault handling](02-architecture.md) | the frame from new context to render done, start and completion, reset, clock-gate retention, faults and stalls, with pointers to the register and hazard chapters |
| 3 | [The register window as the CPU sees it](03-cpu-memory-map.md) | apertures and extents, clock gates, the identity decode, the wiring of interrupt 53, the bus-word blocks, an index of register offsets into chapter 8 |
| 4 | [Command FIFOs, state packets and memory maps](04-fifos-and-memory-maps.md) | address domains, windows A, B and C, state packets and mask words, parameter memory and seed, page table and MMU, contexts and tile lists, occupancy and pacing |
| 5 | [VGP Lite instruction encoding](05-instruction-encoding.md) | register files, the two instruction words, the range word, upload packets, opcode summary table, stages, number format, instruction time, constant map |
| 6 | [VGP Lite opcode reference](06-opcode-reference.md) | one entry for each of the 32 opcode values (`0x15..0x1f` in one entry), special values, precision, the `arl` hazard table |
| 7 | [Events, status bits and waits](07-events-and-waits.md) | status, enable and acknowledge, every status bit and its source, completion rules, the interrupt line, measured waits |
| 8 | [Control registers](08-control-registers.md) | the only place with register values: reset, start and trigger registers, context, parameter set-up, geometry and render pairs, write masks, read-back values, MMU and identity registers |
| 9 | [Renderer: rasterisation, primitives, clipping, texturing, blending, frame-buffer formats and tile plans](09-renderer.md) | what the renderer draws and how, measured and as used by the OS, state-word bits, textures, formats, targets, depth, blending and anti-aliasing status |
| 10 | [How the iPod OS drives the GPU](10-os-driver.md) | the original driver step by step, citing the hardware chapters: initialisation, contexts, state words, program upload, submission, interrupt install and dispatch, completion, partial-render restart, errors, buffers and texture memory, power, presentation, the GL layer, the compiled container format |
| 11 | [CPU interface: driving rules for an independent driver](11-cpu-interface.md) | what a driver must do, in order, each rule with its evidence |
| 12 | [Experiments: what was done and why](12-experiments.md) | the experiment families and every question GPU-Q01 to GPU-Q40 with its follow-ups, purpose and status |
| 13 | [Evidence: outcomes](13-evidence.md) | the measured outcomes of the device experiments and of the analysis of the original firmware |
| 14 | [Evidence interpretation](14-evidence-interpretation.md) | what the outcomes are taken to show, by topic |
| 15 | [Device findings: risks and what only the device settled](15-device-findings.md) | the hazards that stall or freeze the unit, the recovery of a stalled core, the unit freeze, and the results that contradicted a first reading |
| 16 | [Open questions](16-open-questions.md) | every point marked open, not measured or unexplained |
| 17 | [Finding list](17-finding-list.md) | `G-nn` findings: one statement each with its class, evidence and a pointer to the values |

## Evidence labels

Every statement carries an evidence class: **device** (measured on one nano 5G unit, graphics core type 2),
**observed** (read in the original firmware, `osos mem:0xADDR`), **executed** (an original routine run with controlled
inputs, the unit not involved), **inferred** or **open**. The finding list abbreviates them as D, S, X and I. The
classes and the caveats that apply to all findings are defined in [chapter 1](01-overview.md), section 1.1.
