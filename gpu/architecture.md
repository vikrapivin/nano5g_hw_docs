# Architecture and software stack

The graphics library is integrated into the iPod OS. The recovered path uses
ordinary function calls, service objects, locks and worker threads. No Linux
kernel interface or modern DRM submission ABI should be assumed for this stack.
The exact application-facing ABI remains only partly identified.

```mermaid
flowchart TD
    A[Application / UI] --> B[OpenGL ES wrappers and context state]
    B --> C[State conversion, geometry and render descriptors]
    C --> D[Graphics services: allocations, context slots, queues]
    D --> E[Clock and register programming]
    D --> F[FIFO word streams]
    E --> G[MBXLite / VGPLite]
    F --> G
    G --> M[Parameter memory and render target in memory]
    G --> I[IRQ53: completion and resource bookkeeping]
    I --> D
    M -. Presentation handoff not fully traced .-> P[LCD compositor / display transfer]
```

The upper arrows describe recovered call and data relationships. The dashed
presentation edge is an open investigation, not a tested integration.

## The layers

**API and context state.** The query wrapper at `osos mem:0x0801894c` resolves an
explicit context argument and returns vendor/renderer/version strings for the
usual query selectors. Its extension query uses a pointer in the context at
`+0x1524`. This wrapper is not automatically callable with the standard public
`glGetString(GLenum)` ABI. See [OpenGL ES](opengl-es.md).

**Rendering preparation.** `osos mem:0x082c1a88` updates state, swaps the red and
blue byte positions of a packed color, fills register/value pairs, invokes the
submission-building helper `0x082ced24`, writes six pairs, and writes one to
register `+0x800`. It touches memory, context and synchronization records as
well as registers; extracting just that final start write is insufficient.
The precise color layout and six-pair state interpretation remain partial.

**Services and device objects.** `osos mem:0x082859b8` initializes a global
services record and named parameter/texture memory records. Registration at
`0x0828ac00` installs initialization, destruction, another device callback and
an ARM interrupt callback. Initialization at `0x082900fc` allocates a `0x19c`-byte
hardware state, maps apertures, probes identity, sets up reset/events, and
registers callbacks. See [memory](memory-and-commands.md).

**Queues and threads.** `osos mem:0x082a2ce0` creates `MBXFlushThread`; its worker
is `0x082aed8e`, reached through `0x082a886c`. The worker's state includes queue
indices, shutdown state, records, locks and wakeups. It dispatches through a
Thumb byte-table switch; a decompiler listing that stops at the switch omits
real work. `0x082a4334` creates `MBXFlipHandlerThread`, whose worker at
`0x082b0d3e` consumes an eight-entry ring of two-word records, calls an object's
method at vtable `+0x28` for a nonempty record, clears it, and advances modulo 8.
The exact display ownership transferred by that method is unresolved.

**Register and FIFO layer.** This is the best recovered layer. It programs
clocks and reset, identifies a core, manages event masks, emits ordered
register pairs, initializes parameter pages, and streams FIFO words. Its
behavior is precise enough for selected original-vs-replacement trace tests.

## Rendering architecture context

Imagination describes MBX as a tile-based deferred rendering family targeting
OpenGL ES 1.x. That is useful architectural context, but it does not define this
SoC's register layout or packet format. [Imagination's MBX overview](https://www.nxp.com/docs/en/fact-sheet/GLOBALLCTECOFS.pdf)
provides the family-level description. The local evidence for separate parameter
memory, context transfers, and queued rendering comes from the routines cited
here; their exact correspondence to every pipeline stage is still inferred.

This GPU is separate from the [LCD compositor](../hardware/display-compositor.md),
[video decoder](../hardware/video-decoder.md), and
[video encoder](../hardware/video-encoder.md). Their working display/video paths
are not evidence that an MBX job has completed correctly.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Context query has an explicit handle and per-context extensions | `osos mem:0x0801894c` | observed | Query wrapper | Public entry ABI and initialization |
| Services have parameter/texture memory records | `osos mem:0x082859b8` | observed | Services initialization | Full allocation and translation policy |
| Hardware state is 0x19c bytes | `osos mem:0x082900fc` | observed | Device initializer | Every field's semantics |
| Rendering preparation mixes state, pairs and a start write | `osos mem:0x082c1a88` | observed | One submission path | Complete render-state generator |
| Flush and flip workers are separate | `osos mem:0x082a2ce0`, `0x082aed8e`, `0x082a4334`, `0x082b0d3e` | observed | Constructors and workers | All switch cases and presentation contract |
| MBX family uses tiled deferred rendering | Linked Imagination family overview | external primary-source context | MBX family | Exact nano 5G configuration |
