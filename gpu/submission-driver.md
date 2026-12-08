# The OS graphics driver, end to end

This page follows the driver in the iPod OS (called OSOS here) from bring-up to
power-down: how the core is started, how a GL context and a render target come
into being, how GL calls become state words and vertex words, how vertex programs
are selected and uploaded, what goes through each FIFO, how a frame is
submitted, completed and presented, and what happens on errors and at
shutdown. Registers and command words are defined on the other pages
([registers](registers.md), [MBX Lite](mbx.md), [memory and commands](memory-and-commands.md),
[vertex instruction set](vgp-lite-isa.md)); this page gives the order and the
routines.

Every step has an `osos mem:` address and an evidence class: **observed** (read
in the code), **inferred** (an interpretation of observed code), **device test**
(the register sequence was run on the unit and the status values measured; see
[capabilities](capabilities.md)). Routine names are descriptive labels. Where
something is not established it is marked **Unknown** or **Unclear** with an
identifier GPU-Qnn; section 14 lists them. A few routines on the draw path
are not recognised as functions in the image analysis; where a statement rests
on raw instruction words rather than a decompilation it says so.

## Contents

1. [Layers, threads and the call-flow table](#1-layers-threads-and-the-call-flow-table)
2. [Initialisation and power](#2-initialisation-and-power)
3. [Context creation](#3-context-creation)
4. [From GL calls to state words and vertex words](#4-from-gl-calls-to-state-words-and-vertex-words)
5. [Vertex-program selection and upload](#5-vertex-program-selection-and-upload)
6. [FIFO A, B and C](#6-fifo-a-b-and-c)
7. [Frame submission](#7-frame-submission)
8. [Completion and interrupts](#8-completion-and-interrupts)
9. [Errors, timeouts and recovery](#9-errors-timeouts-and-recovery)
10. [Buffer and texture management](#10-buffer-and-texture-management)
11. [Power-down and between frames](#11-power-down-and-between-frames)
12. [Target memory and register plan](#12-target-memory-and-register-plan)
13. [Primitive headers and job order](#13-primitive-headers-and-job-order)
14. [Open questions](#14-open-questions)
15. [Finding ledger](#15-finding-ledger)

## 1. Layers, threads and the call-flow table

The driver has the shape of a PowerVR "services" stack inside one address space:

| Layer | What it is | Entry points |
|---|---|---|
| GL / EGL client | `EGL_*` calls, the GL function table at `osos mem:0x08534ec0`, the state code (`GLES_*`) and the vertex-program and vertex emitters (`VGP_*`). The GL context is a `0x160c`-byte record (`osos mem:0x082ba9c6`, literal `0x082baa84`). | `eglCreateContext` `0x08266848`, `eglInitialize` `0x08275f44`, `EGL_SwapBuffers` `0x08332768` |
| Services | A call/dispatch layer: `MBX_SvcCall` `0x082520f4` to `MBX_SvcCallDispatch` `0x082c511c` to `MBX_SvcServerDispatch` `0x082cf7d4` (byte-table switch, codes 0 to `0x26`). Its state is the `0x19c`-byte hardware-state record built by `MBX_DeviceInit` and a global services record at `0x085514d8`. | codes below |
| Hardware | Registers `0x3b000000`, windows A, B, C, interrupt 53, two context slots. | |
| Threads | `MBXFlushThread` (every GL draw, clear and swap runs here; the caller blocks on a semaphore), `MBXFlipHandlerThread` (presents frames). The command pump also runs from the interrupt handler. | `0x082aed8e`, `0x082b0d3e` |

Service command codes (observed in the client wrappers and the server switch):

| Code | Client wrapper | Server handler | Function |
|---|---|---|---|
| 0, 1 | `EGL_SvcEnumConfigs` `0x08252774`, `EGL_SvcGetDisplayInfo` `0x082527ce` | `0x082d5a92`, `0x082d57e6` (raw) | display configurations and information |
| 3, 4 | `MBX_SvcAllocTexMem` `0x082f00da`, `MBX_SvcTexFreeCall` `0x082234e4` | `0x081f2e64`, `0x082d5ae0` (raw) | texture-memory allocate and free |
| 6, 7 | `0x082c0d38`, `0x081c6baa` | `0x082d5b38` (raw) | command ring create and destroy |
| `0x13` | `MBX_SvcKickAndRelease` `0x08272ee8` | `0x082d5cc0` | power state set, retry, get |
| `0x19`, `0x1a` | `0x082c0dac`, `0x082c0dda` | `MBX_AllocateParameterMemory` `0x082d843c`, `0x082d8628` (raw) | parameter memory allocate and release (reference counted) |
| `0x1b` | `0x08247db4` | `0x082d6af8` | growth list buffer after parameter-memory exhaustion |
| `0x1c`, `0x1d` | `0x082d582c`, `0x082d5cf6` | `MBX_RenderTargetCreate` `0x082d7f18`, `0x082d8264` | render target create and destroy |
| `0x20`, `0x21` | `0x0825280a`, `0x081e2790` | (raw), `0x082d7678` | connect (maps state, registers and FIFOs into the client) and disconnect |
| `0x22` | `0x081d33a8` | `0x082d80c8` (raw) | hardware-context operation with argument `0xf`, issued before a new or stored context when device flag `+0x164` is set |

**Call-flow table.** Nesting reads downward; `->` is a call, indentation is
depth.

| Phase | Call flow (each routine at `osos mem:`) |
|---|---|
| Bring-up | `DispMgr_Construct` `0x081a5f98` -> `DispMgr_InitMbxServices` `0x081af724` -> `MBX_PowerClocks(0)` `0x0824d862` (clocks on) -> `MBX_ServicesInit` `0x082859b8` -> `MBX_ServicesDispatchById` -> `MBX_DeviceInit` `0x082900fc`: threads `0x0829a68c`, `0x0829a56c`; identity `0x08299ff4`; command handlers `0x082a7c08`; 16 resets; `0x85c = 0x80`; `MBX_InstallIrq` `0x082a19ac`; events `0x8775`; `MBX_BufferManagerCreate` `0x08299c58` -> `MBX_BufMgrProgramRegs` `0x082ace28`; power callbacks `0x08299a64`; bus words -> `MBX_PowerClocks(1)` (clocks off) |
| Context and surface | `eglCreateContext` -> `GLES_InterfaceConstruct` `0x08333418`, hook `0x082ba9b8` (context record) ; `eglCreateWindowSurface` `0x082669a0` -> hook `0x082baa88` -> ring (service 6) + parameter memory (service `0x19`) -> `MBX_ProgramParameterMemory` `0x082df920`; `eglMakeCurrent` -> `MBX_MakeCurrentTarget` `0x082c08f8` -> `GLES_InitDefaultState` `0x082cf3c0` |
| One draw | `gl_DrawArrays` `0x08334bbc` -> `GLES_QueueDrawArrays` `0x08339aa0` (ring entry, caller blocks) -> `MBX_FlushThread` `0x082aed8e` case 2 -> `MBX_FlushTarget` `0x0825beb4` (first draw of a frame: `MBX_SetCurrentTarget` `0x082c4258`, `MBX_ProgramTargetStrideRegs` `0x082c0fc0`, `MBX_EndFrameFlush` `0x081ecbd8` -> `MBX_AcquireForEndFrame` `0x082104e4` -> `MBX_NewHardwareContext` `0x081cd060`, `MBX_BeginTargetGeometry` `0x082c1a88` -> geometry registers, `0x800 = 1`) -> `VGP_ValidateDraw` `0x081dbf70` -> `VGP_SelectBuiltinStages` `0x082c11c4`, `VGP_UploadProgram` `0x081eab44`, `VGP_UploadFixedConstants` `0x082c27dc`, `VGP_BuildStateWords` `0x082c107c` -> `VGP_FlushStateWords` `0x081dbeb4` -> primitive header and emitter -> FIFO A words, FIFO C markers |
| Swap | `EGL_SwapBuffers` -> `GLES_SwapFlush` `0x0831a7fc` (blocks) -> flush-thread case 7 or 8 -> `VGP_EndTargetGeometry` `0x082b46b8` -> `MBX_EndFrameFlush` -> `VGP_FlushGeometry` `0x082bb186` (`0xf0000000` to FIFO A) -> `GLES_FlushRender` `0x0825d7a8`; then `EGLWindow_PostFrame` `0x082ebb7c` -> `MBX_SubmitFlipCommand` `0x0823b02a` (ring command, same ring as the render job) |
| Interrupt | IRQ 53 -> `irq_dispatch_vic` `0x22006638` -> `MBX_IrqTrampoline` `0x082a8070` -> `MBX_IrqHandler` `0x083ac144`: event `0x10` -> `MBX_GeometryDone` `0x0829a1b8` -> `MBX_CmdRingPump` `0x0822d99c` -> `MBX_CmdDispatch` `0x082c22c8` -> `MBX_SubmitCallback` `0x08299d58` (patch seed, render pairs); events `0x4` and `0x40` -> `MBX_RenderDone` `0x0829a0c0` -> `MBX_CmdCompletion` `0x082bb49c` -> flip callback `0x08299c24` -> `MBXFlipHandlerThread` -> display |
| Power state | GL view show or hide -> `MBX_SvcKickAndRelease` -> service `0x13` -> `0x082df510` -> `MBX_PowerBefore` `0x0829a280` -> `MBX_PowerClocks` -> `MBX_PowerAfter` `0x0829a3c8` |

## 2. Initialisation and power

| # | Step | Routine (`osos mem:`) | Action | Evidence |
|---|---|---|---|---|
| 2.1 | First use of the display manager | `DispMgr_GetInstance` `0x0827f570` -> `DispMgr_Construct` `0x081a5f98` | A lazily created display-manager singleton calls `DispMgr_InitMbxServices` on first construction, before the frame pool and heap binding. Any display user can trigger it, so the core is brought up with the display, not at the first GL call. | observed (trigger); inferred (early bring-up) |
| 2.2 | Clocks on around bring-up | `DispMgr_InitMbxServices` `0x081af724`, `MBX_PowerClocks` `0x0824d862` | With the reference count at zero: `MBX_PowerClocks(0)` opens all three gates (3D `0x3d`, core `0x3e`, bus `0x3c`, bit 7/6/5 of `0x3c500068`, active low, then a 16-count empty loop), `MBX_ServicesInit`, then `MBX_PowerClocks(1)` closes them. The device-initialisation routine itself makes no clock call; its caller does. | observed |
| 2.3 | Services record | `MBX_ServicesInit` `0x082859b8` | Clears the `0xb4`-byte global record at `0x085514d8`; sets up pool descriptors named "Param Memory" and "Texture Memory" (`0x08285a5c`, `0x08285a6c`); creates the device object with `MBX_RegisterDevice` `0x0828ac00` (callbacks: init `0x082900fd`, destroy `0x082904c9`, device callback `0x082905e5`, interrupt handler `0x083ac144`) and calls its init. | observed |
| 2.4 | Device initialisation | `MBX_DeviceInit` `0x082900fc` | In code order: allocate and zero the `0x19c`-byte state; create the flip thread and the flush thread; set polarities and fields; bookkeeping blocks and five locks; store the window and register addresses (`+0x104..+0x14c`, memory base `+0x110` = `0x0a000000`); read the identity (`0x08299ff4`; core type 1 or 2, else error 10; tile geometry `+0xdc..+0xe8`); register three command handlers (`0x08299d58`, `0x08299b10`, `0x08299c24`) and the completion callback `0x082bb49c`; **16 reset cycles** (`0x80 = 0x111`, 500 us, events off, `0x80 = 0`, 500 us, `0x134 = 0xffff`); `0x85c = 0x80`; install the interrupt; enable events `0x130 \|= 0x8775`; create the buffer manager; register the power callbacks; write `0x3d500400 = 7`, `0x3d500404 = 0`. Errors: 1 services missing, 2 allocation, 8 resource, `0xc` mapping, 10 bad core type. | observed; device test (reset, events, identity) |
| 2.5 | Interrupt install | `MBX_InstallIrq` `0x082a19ac` | Stores the device object at `0x085514d0`, disables IRQ source 53 (`0x00200000` to `0x38e01014`), sets handler `0x082a8071`, enables it (`0x00200000` to `0x38e01010`). | observed |
| 2.6 | GPU MMU | `MBX_BufferManagerCreate` `0x08299c58` -> `MBX_BufMgrInitPools` `0x082a1cf0` -> `MBX_BufMgrProgramRegs` `0x082ace28` | Creates the "GKPrivate" heap with eight 4 KiB level-2 tables (every entry `0xdeadbeef`, a reverse table of `0x4000` entries, a device-address counter starting at 0) and the two pools (page size `0x1000`). `MBX_BufMgrProgramRegs` writes the eight table addresses to `0x3b001000..0x3b00101c` (table `0x084526e8`), clears bit 0 of `0x3b001020`, waits for bit 16 to clear, sets bit 0 and waits for bit 16 to set. Both waits have no time limit. | observed; device test (the same sequence; control read `0x01010001`) |
| 2.7 | Mapping a region | `GKPrivateHeap_MapRegion` `0x08294b34` -> `GKPrivateHeap_MapPage` `0x082d3064` -> `GKPrivateHeap_MmuFlushPage` `0x082acd74` | Per 4 KiB page: next device address from the counter (`+= 0x1000`, panic above `0xbfffff`), physical address = CPU address with bit 31 cleared, entry stored in the level-2 table and in the reverse table (both checked still to hold the sentinel), then flush: `0x1024 = device page`, `0x1028 = physical page`, `0x1020 \|= 0x100`, wait for bit 24 clear for fewer than `0x10` timer counts, retry up to 100 times, then panic. After the region the eight tables (`0x8000` bytes) are cleaned from the data cache. Regions mapped: the GKPrivate heap (`0x320060` bytes) and the frame-buffer pools. | observed |
| 2.8 | Parameter memory | service `0x19` `0x082d843c`, `MBX_ProgramParameterMemory` `0x082df920` | Allocated when a window surface is created, not at bring-up (section 3). Size from the global attribute record at `0x086d135c`; default `0x80000` (512 KiB) copied from `0x084320bc`. Reference counted at `state+0xf4`; the first allocation rounds to 4 KiB, adds a page, caps at 8 MiB, builds the 26-word seed, a `0x208`-byte auxiliary area (aligned `0x4000`) and a `0x4000`-byte page table (aligned `0x100`), turns the 3D clock on, writes the six pairs (`0x824`, `0x828`, `0x82c`, `0x838`, `0x83c`, `0x6d8`), spins until status bit `0x40` (no time limit), acknowledges, and turns the clock off. The six pairs are kept in the manager record and replayed after a power resume. | observed; device test (set-up raises `0x40`) |
| 2.9 | Power-state machine | `0x082df510`, server `0x082d5cc0` | Callback list at global `+0x28`: `{before, after, cookie, id, next}`. A change of state calls every `before`; a non-zero return keeps the request pending; then `MBX_PowerClocks(new)` (0 = on, any other = off); then every `after`; the current state is stored at global `+0x2c`. | observed |
| 2.10 | Power callbacks | `MBX_PowerBefore` `0x0829a280` | If the new state equals the current one, or the current state is 3, nothing. Otherwise: clocks on, take the device locks (`+0xc4`, `+0xb4`), wait up to 0.5 s for the engine to be idle (`+0x30` and `+0x34` both 1); if `+0x2c` is 0, send up to 100 times `FIFO C = 1; FIFO A = 0xf0000000` and wait up to 0.5 s each for the geometry-done flag, with `+0x88 = 1` so the interrupt handler only sets `+0x2c`. | observed |
| 2.11 | Power callbacks | `MBX_PowerAfter` `0x0829a3c8` | No action for the same state or for state 3. Resuming from state 3: one reset cycle (`0x111`), events `0x130 \|= 0x8775`, restore the MMU directory (`MBX_BufMgrProgramRegs`), clear the context backing of every target and mark it lost (`+0x4c = 1`), replay the six parameter-memory pairs and wait 0.5 s for the event `0x40` flag, release the locks. Otherwise, if geometry was open (`+0x78`), write `0x800 = 1`. | observed |
| 2.12 | Who changes the power state | GL view methods (vtable entries `0x084f5208..0x084f5214`) | Show: `MBX_SvcKickAndRelease(view+0x68, 0, state 0)`; hide: state 1 or 3 and the display tick count stored at `view+0x88`. State 0 is active, 1 keeps the context with the clocks off, 3 is the full resume path (reset, MMU and parameter replay). | observed (call sites); inferred (state meanings, GPU-Q35) |
| 2.13 | On-demand clock gating | `MBX_SubmitCallback` `0x08299d58`, `MBX_AcquireForEndFrame` `0x082104e4`, `MBX_RenderDone` `0x0829a0c0`, `MBX_KickFifosClocks` `0x08227bf6` | The 3D clock is turned on before work (submission, acquiring a context) and off when a render completes (`state+0x2c != 0`) and after parameter-memory work. The core and bus clocks are kept on while an EGL display is connected (`state+0x198 != 0`, set by `eglInitialize`); with no display connected each call gates core and bus. | observed |

**Unclear** (GPU-Q35): the numeric power states other than 0, 1 and 3, whether
the OS ever requests the full resume path in normal use, and whether any idle
timer gates the clocks (none was found: the only time stamp tied to the GL
power state, `view+0x88`, has no reader among the callers searched).

### Executed parameter set-up routine

`MBX_ProgramParameterMemory` (`osos mem:0x082df920`) was executed as original
code with a page-table address of `0x0a800000`, parameter base `0x0a100000`, one
page, bias one, initial event-enable word `0x8775` and a scripted peripheral
(executed original routine, synthetic completion). It issued exactly these ten
32-bit writes, in this order:

| Step | Physical address | 32-bit value | Role |
|---:|---|---|---|
| 1 | `0x3b000134` | `0x00000040` | Clear prior completion |
| 2 | `0x3b000130` | `0x00008735` | Mask completion event |
| 3 | `0x3b000824` | `0x0a800000` | Page table |
| 4 | `0x3b000828` | `0x0000a101` | First page |
| 5 | `0x3b00082c` | `0x0000a101` | Last page |
| 6 | `0x3b000838` | `0x00000001` | Page control |
| 7 | `0x3b00083c` | `0x0a100000` | Parameter base |
| 8 | `0x3b0006d8` | `0x09000000` | Parameter trigger |
| 9 | `0x3b000134` | `0x00000040` | Acknowledge completion |
| 10 | `0x3b000130` | `0x00008775` | Restore enable bits |

The scripted completion came either immediately or after four status reads. The
routine polls without a time limit. The original delay routines (`osos
mem:0x08251a60`, `0x2200241e`, `0x220023c6`), executed against a synthetic
timer counter, survive counter wraparound; the sixteen-cycle reset performs at
least 16,000 timer reads. These runs show loop behaviour, not instruction counts
or elapsed time. The event-mask helpers (`0x0823ab0e` enable with `ORRS`,
`0x0823ab2c` disable with `BICS`) each end in a register store.

## 3. Context creation

| # | Step | Routine | Action | Evidence |
|---|---|---|---|---|
| 3.1 | EGL context | `EGL_CreateContext` `0x08266848` | Validates the display, allocates a `0x5c`-byte EGL context object, constructs the GL interface object (`GLES_InterfaceConstruct` `0x08333418`; its bytes `+0x14` and `+0x15` are display flags that make a draw an automatic swap-flush), parses the configuration attributes and calls the context hook (thread slot 2). | observed |
| 3.2 | GL context record | hook `0x082ba9b8` | Allocates `0x160c` bytes; copies the configuration (`0x30` bytes) to `+0x15d8`; copies seven words of the global attribute record to `+0x15b4` (`+0x15cc` is the anti-aliasing switch, taken from byte `+0x1c` of the record, default 0; `+0x15bc` = parameter-memory size, default `0x80000`); requires the pixel code in {1, `0x13`, `0x14`}; stores the display record (`+0x138`), the client handle (`+0x120`) and the mapped hardware structure (`+0x124`: state, registers, status pointer, FIFO A at `+0x10`, B at `+0x20`, C at `+0x30`); creates the default textures and the default program object (`0x288` bytes, `+0x14a0`). | observed (raw disassembly) |
| 3.3 | Default state | `MBX_MakeCurrentTarget` `0x082c08f8`, `GLES_InitDefaultState` `0x082cf3c0` | Not done at creation: the first `eglMakeCurrent` queries the surface descriptor into `+0x1534`; on the first bind sets the vertex-function table, `+0x110 = 0x20000`, `+0xdc = 0x10000000`, the per-stage built-in program defaults at `+0x14c0` (`100, 100, 0x0d, 0x1b, 0x1e, 0x27, 0x28, 0x2e, 0x30, 0x34, 0x39, 0x3b, 0x3c, 0x42, 0x49`), state word 0 `+0xe4 = 0x600000`, depth clear `+0xcfc = 1.0`, the default matrix stacks, lights, material and the viewport. It ends by marking everything dirty: `+0x5d0 = +0x14fc = 0xffffffff`. | observed |
| 3.4 | Surface backing | hook `0x082baa88`, called from `eglCreateWindowSurface` `0x082669a0` | Creates the client command ring (service 6, `0x400` bytes; the ring's kick word is at ring `+0x18`) and allocates parameter memory (service `0x19`). The destroy hook `0x082bab40` reverses it. | observed (raw disassembly) |
| 3.5 | Render target | `MBX_FlushTarget` `0x0825beb4` -> `MBX_SetCurrentTarget` `0x082c4258` -> `MBX_AllocTargetForAA` `0x082ceb36` -> service `0x1c` `MBX_RenderTargetCreate` `0x082d7f18` | Created lazily at the first flush. Copies the surface descriptor, decides the anti-aliasing mode (bit 2 = no depth buffer; bits 0 and 1 from multisampling), releases the previous target, allocates context, slot word, auxiliary storage and the two tile lists (section 12), maps the target record into the client; stores the context-buffer device address as the first geometry pair (`+4 = 0x840`, `+8`). | observed |
| 3.6 | Hardware context (slot) | `MBX_AcquireForEndFrame` `0x082104e4` | At the first use of a target in a frame: take the device lock `+0xb4`; if the previous owner (`+0x64`) is the same target, wait for the geometry-done flag, turn the 3D clock on, acquire a slot (`MBX_AcquireContextSlot` `0x081ccfb8`: owner tags at `+0x54` and `+0x58`, a 0.5 s wait, then panic) and create a new context. If another target owned the core: if it still holds an open geometry, send a dummy flush (`0xf0000000` to FIFO A, `+0x88 = 1`) and wait; load or store the previous context (`MBX_ContextLoad` `0x081c78e4`, `MBX_ContextStore` `0x082f0744`) as needed, then acquire and create. | observed |
| 3.7 | New context | `MBX_NewHardwareContext` `0x081cd060` | `0x810 = slot`; if `state+0x164` is set, service `0x22` first; pick a free tile-list index (target `+0x44`, `+0x48`); `0x81c = 1`; if the previous owner was another target, clear the new context's backing memory; wait up to 0.5 s for the event `0x100` flag (`+0x44`) and clear it. | observed; device test (`0x100` after the write) |
| 3.8 | Load and store | `0x081c78e4`, `0x082f0744` | Load: pairs `0x864 = auxiliary & 0x01ffc000`, `0x820 = backing & 0x01ffff00`, `0x810 = slot`, `0x818 = 1`; store: the same with `0x814 = 1`. Both wait on the `0x100` flag. | observed |
| 3.9 | Release of a slot | `MBX_ClearOwnerSlot` `0x082a1dcc`, `MBX_RenderDone` | A slot is released when a render completes and by a load of the current context. | observed |
| 3.10 | Destroy a target | service `0x1d`, `0x082ea874` | Waits (50 us steps, 0.5 s) for the target's two list states to become 0; if geometry is open or exhausted marks the target for release and waits again; if a list is complete but never rendered and the engine is not idle, resets the core with 16 cycles of mask 1 (`0x082df7b8`); then clears the owner slots and flags and frees the target. | observed |

## 4. From GL calls to state words and vertex words

**Dirty words in the GL context** (observed from the setters and the validator):

| Word | Meaning |
|---|---|
| `+0x5d0` | state-dirty. Set by `glBlendFunc`, `glDepthFunc`, `glDepthMask`, `glLogicOp`, `glShadeModel` (bit 0), `glAlphaFunc` (bits 0 and 1), texture parameters (bits 2 and 12), material and light model (bit 3), array pointers (`0x40`), buffer binds (`0x100`), cull and front face (`0x200`), polygon offset (`0x400`), client-state enables (`0x800`), light counts (`0x4000`), matrix changes and rotation (`0x8000`), program bind (`0x28000`). Consumed and cleared by `VGP_ValidateDraw`. |
| `+0x14fc` | constant-dirty, one bit per constant group: 0 model-view, 1 projection, 2 and 3 texture matrices, 4 and 5 colour-material selection, 6 material, 7 fog, 8..15 lights, 16..21 clip planes, 24 viewport scale, 25 point size, 26 current colour, 28 normal scale. A change of the stage-9 piece sets `0xff00`. Cleared after the upload. |
| `+0xdc` | state-packet mask: which state blocks `VGP_FlushStateWords` sends (bit 0 `+0xe4`, 1 `+0xe8`, 2 `+0xec`, 3 `+0xf8`, 5 `+0x118`, 6 `+0xe0`, 7 `+0x394`, 8 constant `0x3727c5ac`); the mask word itself is sent first and the low 12 bits are cleared. |
| `+0xce4` | deferred clear flags: `glClear` draws nothing itself; it records the colour and depth values (`+0xcf8`, `+0xcfc`) and sets bit 0 or 1; the clear is drawn as a full-target quad at the next flush (`VGP_ClearTargetQuad` `0x081e2ed8`). |

| # | Step | Routine | Action | Evidence |
|---|---|---|---|---|
| 4.1 | Draw call | `gl_DrawArrays` `0x08334bbc`, `gl_DrawElements` `0x0815f34c` | Checks arguments (GL error `0x501` or `0x500`), maps modes 7 and 8 to 6 and 5, returns if no array is enabled, toggles the point-class flag `+0x14b8`, sets `0x5d0 \|= 0xa000`, calls the entry, sets `+0xdc \|= 1` for points and lines, counts the draw, and if the interface's auto-present flags are set calls `GLES_PostDrawPresentCheck` `0x08267dbc` (an automatic swap flush). | observed |
| 4.2 | Queue | `GLES_QueueDrawArrays` `0x08339aa0`, `GLES_QueueDrawElements` `0x0812838a` | Puts an entry into the flush thread's ring (`*(0x0866cd5c + 8)`, 16 entries): type 0 flush target, 1 draw-texture, 2 draw arrays, 3 draw elements, 7 and 8 swap or finish; posts the thread and blocks on the entry's own semaphore until the thread has executed it. | observed |
| 4.3 | Worker | `MBX_FlushThread` `0x082aed8e` | Loops on the ring; type 0 `MBX_FlushTarget` then `GLES_FlushRender`; 1 `0x082b4bb4`; 2 `0x082b49ec`; 3 `0x082b4ea0`; 4 submits a flip command; 7 and 8 `VGP_EndTargetGeometry`; types 5, 6, 9 do nothing. | observed (ring, types 7 and 8); raw disassembly (case bodies) |
| 4.4 | Validate | `VGP_ValidateDraw` `0x081dbf70` | In order: texture units (`0x082c1948`), light counts (`0x082c2638`), stage selection (section 5), program upload, output selection (`0x08209f38`), constants (MVP `0x082c525c`, fixed constants `0x082c27dc`, or the program's own `0x082c4114`), polygon-offset word (`0x082c1624`), cull word (`0x082c23a4`), texture build (`0x082c1648`, section 10), state words (`0x082c107c`); then clears `+0x5d0` and `+0x14fc`. | observed |
| 4.5 | State words | `VGP_BuildStateWords` `0x082c107c` | Recomputes state words 0 and 1 (`+0xe4`, `+0xe8`) from blend factors, depth function, alpha test, logic op, colour mask, fog and shading; sets `+0xdc` bit 0 or 1 when one changes. The layout is in [MBX Lite](mbx.md#13-scene-words-in-window-a). | observed |
| 4.6 | Output word | `VGP_OutputSelection` `0x08209f38` | 2-D draws: `0xb0000000` plus the stage mask. 3-D: `0xf0000000`, the user clip-plane enables, the index of the lowest set stage in bits 19:16 and the stage mask in bits 15:0 (built-in path: stage 2 is `4`, plus the fog, lighting, texture-generation and texture-unit stages). | observed |
| 4.7 | State packets | `VGP_FlushStateWords` `0x081dbeb4` | Streams the mask word, then the selected state blocks, through `VGP_StreamWords` (section 6). | observed |
| 4.8 | Headers and vertices | `VGP_Header4` `0x0821a3e0`, `Header5` `0x081cf94c`, `Header6` `0x081d919e`, `Header7` `0x0820afae`, `HeaderE` `0x081c66a0`, `VGP_TileClip` `0x081daef2` | Header words are `+0x110 \| 0x40000000` then the output word; per vertex the GL path builds a `0x9c`-byte record (`VGP_GatherVertexAttribs` `0x081d3e3c`, matrix-palette transform `0x0820a200`) and calls the emitter from the 32-entry table at `0x0843e814`, stored at `+0x61c`; 2-D draws use `VGP_StreamVertices` `0x0821a40c`. | observed |
| 4.9 | Batching markers | `VGP_NextPrimitive` `0x0820a13c`, `VGP_EndVertexBatch` `0x0821a3d6`, `VGP_StreamControlC` `0x081e2706` | A word to FIFO C: 0 between primitives of one draw, 1 at the end of a vertex batch. | observed |

There is no display list in memory: every word is stored directly into a FIFO
window as it is produced. A scene exists only as the contents of the tile
accelerator's lists in parameter memory.

## 5. Vertex-program selection and upload

| # | Step | Routine | Action | Evidence |
|---|---|---|---|---|
| 5.1 | Selection | `VGP_SelectBuiltinStages` `0x082c11c4` | Per draw, chooses the built-in piece for stages 2, 3, 4, 6, 8, 9, 10, 12, 13 and 14 from the target rotation (`+0x1534`), the enable words (`+0x144`, `+0x148c`), the point mode, the texture units (`+0x6bc`, `+0x6c0`) and the fog mode (`+0x32c`); stores them at `+0x14c0 + 4 * stage` and returns the mask of changed stages; piece index 100 means no piece. | observed |
| 5.2 | Upload | `VGP_UploadProgram` `0x081eab44` | User-program path (enable bit 19 of `+0x144`): header `((bytes >> 3) - 1) \| 0x90000000`, the instruction words, then `0x8000ffff` and 16 range words from the program object (`+0x1e4`). Built-in path: for each stage `VGP_UploadBuiltin`; then three fixed constants: two vectors at `c16` (from `+0x3ac`), two at `c83` (table `0x081eac20`) and one zero vector at `c102`; sets `+0x15d0 = 1`. | observed |
| 5.3 | Per stage | `VGP_UploadBuiltin` `0x082d5fe4` | Skips index 100. If the slot mask has the stage: range word `0x80000000 \| 1 << stage`, then the table word with `(count - 1) << 16` (count from `+0x624` for stage 8, a switch for stage 9, else 1). If the instruction mask has the stage: header `0x90000000 \| first << 16 \| last` and the piece's `2 * count` words (descriptor table `0x0843ec94`). | observed |
| 5.4 | Constants | `VGP_UploadConstants` `0x081f744c`, `VGP_UploadFixedConstants` `0x082c27dc` | Header `0xa0000000 \| first << 16 \| last` then `4 * n` words; the fixed groups follow the dirty bits above, the map is in [the instruction-set page](vgp-lite-isa.md#7-constant-memory-map). | observed |
| 5.5 | Compiled containers | `VGP_ProgramBinary` `0x08335ffc` (GL table slot 169), `VGP_ProgramBind` `0x0824a5f8` | Reachable through the extension entry `glProgramStringARB` (`0x082cc328`, resolved by name): validates target `0x8620` and format `0x8c0b`, normalises the byte lanes in place, stores instructions, 16 range words and the record arrays in the program object, sets `program+8 = 1`. Binding sets `0x5d0 \|= 0x28000`; the draw then takes the user-program path of 5.2. No built-in path needs this. | observed |

## 6. FIFO A, B and C

| FIFO | Window | What goes through it | Writer | Evidence |
|---|---|---|---|---|
| A | `0x3b800000` | everything the vertex processor and tile accelerator consume: state packets, program, range and constant packets, primitive headers, vertex words, the end-of-scene word `0xf0000000` | `VGP_StreamWords` `0x08228222` (identical copy `0x0822190c`): while words remain, if the credit `+0x11c` is zero call `MBX_ReserveFifoA` `0x081eedfc`; if that fails (non-zero) **stop and drop the remaining words silently**; copy `min(bytes, credit)` through `MBX_CopyFifoA` `0x081ed870` (blocks of up to 32 words, all stored to the same address) | observed |
| C | `0x3bc00000` | batch markers (0: next primitive, 1: end of batch) and `1` before the dummy-flush `0xf0000000` | `VGP_StreamControlC` `0x081e2706`, shares the credit with A (4 bytes per word) | observed |
| B | `0x3ba00000` | only the command-FIFO callback `MBX_FifoSubmitCallback` `0x08299b10`: payload from the command, then the seven-word tail `f0000000, 6 x 70000000` (`0x084526cc`) | **No producer of this command was found** (the ring allocations come from the render job, index 0, and the flip command, index 2) | observed (callback); device test (the tail through window B raises status `0x400`, does not end a scene and, with six `0x70000000` words alone, does nothing; see 8.3); **Unknown**: which OS path issues the command |

Executed with FIFO lengths of 0, 1, 7, 31, 32, 33, 64 and 86 words, the
transport routine `0x082a2044` (a Thumb switch into a 32-word unrolled loop)
writes every payload word and every trailer word to the same address,
`0x3ba00000`; the destination does not advance like an ordinary memory copy
(executed original routine).

Free space: `MBX_ReserveFifoA` returns `0x11` if the target's context was lost
in a power resume; otherwise it locks `state+0xcc`, powers the clocks, and loops
until `free = 4 * (0x7b - (status[23:16])) >= reservation + wanted`, where
`status` is `0x3b00012c` and `state+0xb0` is window B's reservation. It has **no
time limit**. The grant is `min(free - reserved, 0x174)` bytes, stored in the
context credit `+0x11c` and `state+0xac`. The same arithmetic appears at
`0x0820cb18` and `0x08299b10`. Window B and window A share one occupancy count
in the status register (observed).

## 7. Frame submission

| # | Step | Routine | Action | Evidence |
|---|---|---|---|---|
| 7.1 | Open the frame | `MBX_FlushTarget` `0x0825beb4` | If the target has no open geometry: create the target if needed (3.5), `MBX_ProgramTargetStrideRegs` `0x082c0fc0` (seed controls `+0x128`, `+0x12c`: format bits and frame-buffer address >> 7 with pitch >> 4 in bits 31:18), `MBX_EndFrameFlush` `0x081ecbd8`, `MBX_BeginTargetGeometry` `0x082c1a88`, then the pending clear quad and the clip rectangle. | observed |
| 7.2 | Acquire the core | `MBX_EndFrameFlush` `0x081ecbd8` | If no geometry is open and the FIFO accounting differs, wait for the FIFOs to drain (`0x082cecdc`, 50 us steps, 0.5 s); `MBX_AcquireForEndFrame` (3.6); any failure is a panic. On a restart: read-modify-write `0x85c = (plan & 0xfffffc77) \| (old & 0x388) \| 0x80`, re-raise status bit `0x20` if flagged (`state+0x154`), write the six geometry pairs and `0x800 = 1`, set `+0xdc \|= 0x1ff`, send the clip, re-upload all programs (`VGP_UploadProgram(ctx, 0x7fff, 0x7fff)`), mark every dirty bit. | observed |
| 7.3 | Plan and start | `MBX_BeginTargetGeometry` `0x082c1a88` with `MBX_BuildTargetRegisterPlan` `0x081e35e0` | Fills the geometry pairs at `ctx+4` (6 pairs: `0x840`, `0x844`, `0x84c`, `0x850`, `0x854`, `0x858`) and the render pairs at `ctx+0x3c` (20 pairs, section 12); updates the mode bits for anti-aliasing and clear; builds the render job (`MBX_BuildRenderJob` `0x082ced24`: a ring command of class 0, index 0 = `MBX_SubmitCallback`, with the seed controls and the 20 pairs) and commits it; then writes `0x85c`, the six geometry pairs and `0x800 = 1`; marks geometry open. | observed; device test (register sequence and `0x10` after the end of scene) |
| 7.4 | Scene | executors, section 4 | state, programs, constants, headers, vertices to FIFO A; markers to FIFO C. | observed |
| 7.5 | End of scene | `VGP_EndTargetGeometry` `0x082b46b8`, `VGP_FlushGeometry` `0x082bb186` | Draws a pending clear; if geometry is open, `MBX_EndFrameFlush(…, 1)` then `0xf0000000` to FIFO A; `GLES_FlushRender` `0x0825d7a8` (clears the credit, `MBX_KickAndRelease` `0x08227c66`: `state+0x78 = 0`, clock policy, release the lock `+0xb4`, retry a pending power change); geometry closed; if the caller waits, `MBX_WaitTargetIdle` `0x08227a78` (50 us steps, 0.5 s). | observed; device test (`0x10`) |
| 7.6 | Swap | `EGL_SwapBuffers` `0x08332768` | `GLES_SwapFlush` blocks until 7.5 is done; then the window's `EGLWindow_PostFrame` `0x082ebb7c` builds a flip command (`MBX_SubmitFlipCommand` `0x0823b02a`: class 0, index 2, payload `{0x10, state+8, window, frame}`, the frame's resource as an input) in the **same ring** as the render job and commits it; `os_set_flag1` stores 1 to the status word. There is no vertical-sync wait. | observed; device test (a CPU store of 1 to the status word sets status bit `0x1` at once, with any enable word) |
| 7.7 | Ring commands | `MBX_RingAllocCommand` `0x082d5bb6`, `MBX_RingCommitCommand` `0x082d5d66` | A ring record holds size, class, handler, input and output counts, resource triples `{id, reader ticket, writer ticket}`. Inputs take the next reader ticket and snapshot the writer counter; outputs increment the writer counter. | observed |
| 7.8 | Pump and dispatch | `MBX_CmdRingPump` `0x0822d99c`, `MBX_CmdDispatch` `0x082c22c8` | Try-lock `+0x4c` (busy: set a retry flag, retry up to seven times); for each ring while read is not write: an entry runs only if every input resource's completed-input count equals its ticket minus one and its writer snapshot matches, and every output's completed-input count equals its ticket minus one (else return `0x14`, not ready); the handler `ctx+0x98[class][idx]` is called; 1 consumes the entry. | observed |
| 7.9 | Render job | `MBX_SubmitCallback` `0x08299d58` | Ready when the job slot is idle and the target's list state is 3 (set at geometry done); if the state is 2 (exhaustion) and a growth buffer exists, resume (`0x800 = 1`, `0x804 = 1`). Executes: 3D clock on; `MBX_PatchParameterSeed` `0x082a1f04`; `state+0x144 = 1`; job slot filled; `0x6ec = slot`; for partially built lists OR `0x40000000` into every list entry; `MBX_WriteRegisterPairs` of the 20 render pairs (ending `0x680 = 1`). It normally runs from the interrupt handler (section 8). | observed |
| 7.10 | Partial-render restart | `MBX_SubmitProcessCmds` `0x082a2124` | After exhaustion: mask events, write `0x80c = 0`, `0x808 = 1`, wait (10 us steps, up to 100 ms) for event `0x10`, acknowledge, patch the pair for `0x610` (tile pitch and flags) and `0x674` (growth buffer address), OR `0x20000000` and `0x40000000` into every list entry and `0x80000000` into the last, link a new list record, write the pairs with `0x608` replaced. | observed (skeleton); inferred (purpose); device test for the two registers alone: on an idle core `0x808 = 1` and `0x80c = 0` raised nothing, `0x804 = 1` raised nothing, and `0x804 = 1` followed by `0x808 = 1` raised `0x10` with no scene sent (geometry-done is the event the OS waits for here) |
| 7.11 | Presentation | `MBX_FlipCallback` `0x08299c24`, `MBX_FlipThread` `0x082b0d3e` | Pushes `{window, frame}` into the 8-entry flip ring; the thread calls the window's vtable `+0x28` (`EGLWindow_DeliverFrame` `0x082d92c6`) and the display driver takes over ([MBX Lite](mbx.md#15-presentation-from-the-swap-to-the-panel)). | observed |

The register traffic of 7.1 to 7.9 (new context `0x100`, geometry registers,
scene, end of scene `0x10`, render pairs, `0x4c`) ran on the unit with the same
register order and produced the status values given in
[capabilities](capabilities.md#9-completion-events-and-status-bits). The
OS-side ordering around them (rings, locks, clocks) was not exercised.

## 8. Completion and interrupts

`MBX_IrqHandler` `0x083ac144` (ARM) is reached from interrupt 53 through
`irq_dispatch_vic` `0x22006638` and the trampoline `0x082a8070`, which walks the
device records from `0x085514d0`.

| # | Step | Action | Evidence |
|---|---|---|---|
| 8.1 | Entry | Get the device instance; save and clear the event enables (`0x130 &= ~0xffff`, `MBX_EventsSave` `0x0829a54c`); **poll `0x39400004` until it differs from 1, with no time limit**; `status = *0x3b00012c & saved`. On the unit `0x39400004` read 0 at every point of a frame job and was not seen to read 1 except once at the end of a register walk, so the poll falls through in the frame sequence. | observed; device test |
| 8.2 | Event `0x20` | `MBX_EventParamExhausted` `0x0829a21c`: acknowledge `0x20`; pump; if the job slot is idle, request a growth buffer (`state+0x98 = 1` if the target has none, `+0x3c = 1`) and set the target's list state to 2; if a render is running, set `state+0x38 = 1` (restart geometry after the render). | observed |
| 8.3 | Event `0x400` | acknowledge; `MBX_Event400` `0x0829a0b4` calls method 0 of a listener held by a lazily created singleton (`0x0825bd90`). Device test: the condition is the seven-word tail `0xf0000000, 6 x 0x70000000` written through window B (the tail `MBX_FifoSubmitCallback` appends to a command): it raised status `0x400`, which stayed pending until acknowledged; six `0x70000000` words alone raised nothing. The listener is therefore a command-FIFO completion callback. A CPU store of `0x400` to the status word raises it too. | observed; device test |
| 8.4 | Event `0x10` | acknowledge. If `state+0x88` is set (a dummy flush): `+0x2c = 1`, `+0x88 = 0`. Else `MBX_GeometryDone` `0x0829a1b8`: OR `0x20000000` into the first word of every list entry, `+0x2c = 1`, list state 3, **pump the command rings, which writes the render job's 20 register pairs from interrupt context**. | observed; device test (status `0x10`) |
| 8.5 | Events `0x4` and `0x40` | `0x4`: acknowledge `0xc`, `state+0x80 = 1`; `0x40`: acknowledge `0x40`, `state+0x84 = 1`. When both flags are set: clear both and call `MBX_RenderDone` `0x0829a0c0`. | observed; device test (`0x4c`) |
| 8.6 | `MBX_RenderDone` | If the job slot is idle return; `+0x144 = 1`; for a normal job clear the list state, release the owner slot, increment the completed-output count of the job's resources, restart geometry if `state+0x38` (`0x800 = 1`, `0x804 = 1`), call the completion callback `MBX_CmdCompletion` `0x082bb49c` (increments the command's input and output counts, frees the command slot, pumps); for a resume job write `0x85c = state+0xec`, `0x800 = 1`, `0x804 = 1`; then, under the lock `+0xb4`, **turn the 3D clock off if `+0x2c != 0`**; `state+0x30 = 1`; job slot idle. | observed |
| 8.7 | Events `0x100`, `0x200`, `0x1` | `0x100`: acknowledge, `state+0x44 = 1`. `0x200`: acknowledge, `state+0x48 = 1`, **no reader found**; no hardware source was seen on the unit, only a CPU store of `0x200` sets it. `0x1`: acknowledge, `MBX_CmdRingPump`, and its retry if `+0xb0` is set; the OS raises it by a CPU store (7.6, waits in 8.9), which the device test confirmed sets the bit. Bit `0x8000` has no handler: on the unit it is the summary bit that reads set together with an enabled pending bit when the enable word has bit 15 set, and a store cannot set it. | observed; device test |
| 8.8 | Exit | Restore the event enables (`MBX_EventsRestore` `0x0829a3a8`). | observed |
| 8.9 | Waiters | `MBX_WaitCounterUs` `0x0821ca4c` and `os_poll_reg_timeout` `0x082464be` busy-wait with 50 us steps (a total of `0x7a120` timer counts, 0.5 s) on flags the interrupt sets: `+0x2c` (geometry done), `+0x44` (context), `+0x84` (event `0x40`), the list-state words. Several waits also store 1 to the status word to kick the pump. The flush-thread callers wait on a semaphore instead. | observed |

The geometry-done to render-start path therefore runs entirely inside the
interrupt handler: the handler marks the lists, pumps the ring, and the ring's
dispatch calls the submit callback that writes the render registers. A
completion callback then retires the command and its resources.

On the unit the interrupt line (interrupt 53, VIC1 raw bit 21) was read with the enable word `0x8775` around a frame (device test, no handler installed): it was 0 at idle, 1 at geometry done and during render done, and 0 after the acknowledge; with the enable word 0 it never rose. The line follows the status ANDed with the enable word (level sensitive) for these two enable words; whether it depends on enable bit 15 (`0x8000`) was not tested at the controller. A driver program that enabled only the event it was about to wait for (no bit 15) received no interrupt 53 at its first wait, at every start of three programs; with `0x8775` written once after the reset cycles and a handler that saved, cleared and restored the word it received three interrupts per frame (1,746 entries for 582 frames; 207 for 69; 813 in a third run). This is consistent with bit 15 gating the line, not established, because the two drivers differed in more than that bit (open, GPU-Q28: raw bit 21 with enable `0x8775`, `0x0775`, `0x8054`, `0x0054`); the handler's first action (8.1), clearing the enable bits, therefore drops the line.

## 9. Errors, timeouts and recovery

| # | Case | Behaviour | Evidence |
|---|---|---|---|
| 9.1 | Time limits | Almost every wait is 0.5 s (`0x7a120`): context-slot acquire (returns 1), new context (code 1 or the wait result), context load (`0xd`), store (ignored), drain and idle waits (`0xd`), the dummy-flush wait (`0xd`, retried up to 100 times by `0x082d5940`), power callbacks (non-zero: the request stays pending at global `+0x30`), target destroy (2 x 0.5 s), partial-render wait (100 ms). The callers `MBX_EndFrameFlush` and `MBX_AcquireForEndFrame` turn any failure into a **panic** (`os_panic` `0x081940f0`, which does not return). | observed |
| 9.2 | Waits with no limit | `MBX_ReserveFifoA` (FIFO space), the two waits in `MBX_BufMgrProgramRegs`, the status-bit-6 spin in `MBX_ProgramParameterMemory`, and the `0x39400004` poll in the interrupt handler. | observed |
| 9.3 | Hang recovery | **None specific to the GPU**: no timer-based hang detector and no reset on a timeout. `MBX_Reset` `0x08242064` is called only from `MBX_DeviceInit` (16 cycles), `MBX_PowerAfter` (1 cycle, resume from state 3) and the target-destroy path (16 cycles of mask 1, when a list is complete but not rendered). | observed (bounded cross-reference); device test (see 9.8) |
| 9.4 | Parameter-memory exhaustion | Event `0x20` (8.2) and service `0x1b` (`0x082d6af8`): allocate a growth list buffer from texture memory (size from the tile counts, times 8 when `target+0x58` bit 3), fill with ones, mark `target+0x90 = 1`; the submit callback resumes (7.9, 7.10) as a partial render of the lists already built and then continues geometry. The parameter memory itself is fixed at creation (default 512 KiB, cap 8 MiB); no growth of it was found. Device test: scenes of 160 small quads (14 words each, 2,240 words) with parameter memory limited to 31, 7 and 3 pages, and of 8 quads with 3 pages, did not produce this event (see 9.9); none of those scenes completed, so none shows what an exhausted scene does. | observed (flow); inferred ("partial render"); device test (event not seen) |
| 9.5 | Allocation failure | Heap allocation panics when every heap fails; the device-page counter above `0xbfffff` and any sentinel mismatch panic; GPU memory and pool failures return codes (`MBX_AllocateGpuMemory` returns 5). Texture allocation tries `MBX_AllocTextureMemory`, then reclaims the oldest unused texture (`0x081f2254`) and retries, then waits for idle (`0x082df5c0`), reclaims and retries; the last failure is a GL error, and a panic only if the target's geometry is open. | observed |
| 9.6 | Lost context | After a resume from state 3 every target's context backing is zeroed and `+0x4c = 1`. `MBX_ReserveFifoA` then returns `0x11` and the stream routine drops the words. At the next frame start `MBX_AcquireForEndFrame` sets `needsRestart` and `MBX_EndFrameFlush` re-sends everything (7.2). If the geometry was open the sequence ends in a panic. | observed |
| 9.7 | Software status write | After the `0x85c` read-modify-write, if `state+0x154` is set it is cleared and `0x20` is stored to the status word (a software re-raise of the exhausted event); the setter of `+0x154` was not found. | observed (write); inferred |
| 9.8 | Recovery after a stalled vertex processor | Device test: a frame whose vertex program reads an address register in the next instruction raised no event; the status stayed 0. A following good frame after (a) nothing, (b) an acknowledge of `0xffff`, (c) `+0x85c = 0x80`: no pixels, status `0x00800000` (the occupancy field reads `0x80`, more than the 123 entries the reserve calculation allows, and the CPU writes of the next frame completed without blocking); (d) one reset cycle (`+0x80 = 0x111`, 500 us, 0, 500 us, acknowledge `0xffff`): the frame ran and raised `0x4c` but drew no pixels; (e) the 16 reset cycles and `+0x85c = 0x80`: the frame drew exactly as before the stall, with no MMU or parameter-memory re-set-up (those registers survive the reset); (f) the 16 cycles followed by the MMU and parameter-memory set-up: also drew. The recovery that worked is the OS's own initial reset sequence. | device test |
| 9.9 | Parameter memory exhaustion on the unit | Device tests on a 32 x 16 target after a reset, the MMU and a parameter set-up of N pages (a seed page and N - 1 pages): a pass-through program, position-only vertices, 14 words per quad (header, output word, four vertices of three words) and one FIFO-C marker per quad, 2,240 words for 160 quads, 8,960 bytes of vertex words. **160 quads, 31 pages**: the script ran to its end; the status read 0 at every point (3 ms after the scene, after the render registers, after the acknowledge): no `0x10`, `0x4c` or `0x20`; the frame buffer was untouched and the occupancy field was 0. **160 quads, 7 pages** (two runs, as 31 pages): the same; the following steps (acknowledge, `+0x800 = 1`, set-up grown to 31 pages by `+0x82c` and `+0x6d8`, `+0x804 = 1`) raised nothing, and the grown set-up did not raise the `0x40` that the first set-up raises. **160 quads, 7 pages, writes paced** (an empty-FIFO wait, status bits 23:16 = 0, after the state packet and after every sixth quad, bursts of 84 words and markers): 27 waits, each satisfied within 1 us; then the same silence as the unpaced run. **8 quads, 3 pages**: the same silence. **160 quads, 3 pages** (two runs) and **160 quads, 5 pages** (one run), writes unpaced: the unit stopped answering on USB, at the same step each time, after the checkpoint that precedes the frame had been acknowledged and before any record of that script was returned; a reboot was needed. **160 quads, 3 pages and 5 pages, writes paced** by an empty-FIFO wait before every quad (marker 0 after each quad, marker 1 after the last): the status read 0 for 67 polls at 3 pages and 134 at 5 pages, then `0x20` four times, then `0x00070020` (occupancy field 7) until the 200 ms poll timeout ended the script; no freeze; geometry done never appeared. That is 33.5 quads per page after the seed page at both sizes (122 bytes per quad of this scene). **160 quads, 6 pages, unpaced**: the script ran to its end; status 0 after the stream, after the acknowledge and after `+0x800 = 1`, occupancy 0, no `0x20` (5 pages x 33.5 = 167 quads fit). Not run: 16 and 32 quads at 3 pages; the acknowledge of `0x20`, a growth buffer and the restart. The silent scenes (status 0, FIFO drained) occur at 31 pages and with 8 quads, so they are not caused by the parameter memory size; they are the two-or-more-primitives-without-a-state-packet case of [MBX Lite](mbx.md#13b-drawing-state-on-the-device), which stalls the geometry in scenes with ample memory. The stop of the unit depends on the page count and happens only with 160 unpaced quads at 3 and 5 pages, not at 6, 7 and 31: the sizes below the paced capacity of 67 and 134 quads, consistent with (inferred) the core ceasing to take the stream when the parameter memory is full, as the paced runs show, and the CPU's write into window A then blocking on the bus. The vertex words alone (8,960 bytes) exceed the 2 pages after the seed page of the 3-page set-up (8,192 bytes); the paced runs measured about 122 bytes per quad including lists. The stalled-core recovery test (9.8) shows that CPU writes to a full stream window do not by themselves hang the unit, so the stop is not shown to be the CPU blocking. | device test; the cause of the stop of the unit is not shown (see the unclear list) |

**Unknown** (GPU-Q36): what the hardware does when a wait without a limit never
ends (a stalled vertex processor leaves geometry done unseen); the OS has no
path for it other than the panic of the 0.5 s waits. The device behaviour of a
stalled core and of the recoveries tried is in 9.8.

## 10. Buffer and texture management

| # | Step | Routine | Action | Evidence |
|---|---|---|---|---|
| 10.1 | GPU memory | `MBX_AllocateGpuMemory` `0x081ed230` -> `MBX_GpuMemBlockAlloc` `0x082ead5e` -> `0x082e7730` -> `MBX_GpuHeap_AllocBlock` `0x082f513a` | Returns separate CPU, device and handle values. Blocks come from boundary-tag free lists; a shortage imports a page-aligned chunk (pool callback "BMImport" `0x082a809d`): physical = CPU address with bit 31 cleared, device address from `MBX_AddrToDevice` `0x082cb9a0`, rejected when `device + size > 0x2000000`. | observed |
| 10.2 | Device addresses | `0x08294b34`, `MBX_AddrToDevice` `0x082cb9a0` | The device-page counter only grows (`+0x1000` per page, panic above 12 MiB); unmapping clears entries without lowering it (inferred). `MBX_AddrToDevice` requires `0x08000000 <= address < 0x0c000000`, takes the reverse-table entry for the page, and cross-checks it against the level-2 table (mismatch: panic). | observed |
| 10.3 | Arenas | services record `+0x7c`, `+0x88` | "Param Memory" and "Texture Memory". Texture allocations use service 3 (`0x082f00da`: a `0x30`-byte record with the CPU pointer, device address) with flags `0x82` and alignment `0x80`; auxiliary target buffers use flags `0x84`, alignment 4. | observed; inferred (which pool each flag selects) |
| 10.4 | Texture build | `GLES_ValidateTexEnv` `0x082c1648` -> `GLES_TexBuildDevice` `0x082cf230` | For each active unit: stride mode when `tex+0x2c == 1` and a size is not a power of two; allocate (`GLES_TexAllocDevice` `0x082d4748`, sizes from `0x08244028` and the PVRTC counter `0x08243fdc`); word 0 = format, size bits and mip field, word 1 = device address >> 7 (or `(stride >> 4) << 18`); per level `GLES_TexUploadLevel` `0x082d5e58` with the Morton conversion `0x082e0a02`, `0x082e0b7c`, `0x082e0c2e`; the CPU copy is freed unless client storage is used. | observed |
| 10.5 | Lifetime | `0x0820819e`, `GLES_TexInFlight` `0x0820ade8`, `GLES_TexDeferFree` `0x0820ad80`, `GLES_TexReleaseDeferred` `0x0822d81e` | A least-recently-used list; a texture used within the last two frame counts is "in flight"; rebuilding one queues the old device block on an age list; the queue is freed (service 4) and the frame counter advances in `MBX_BeginTargetGeometry` and `VGP_EndTargetGeometry`. | observed |
| 10.6 | Frame buffers | `EGL_CreateDisplayBufferPool` `0x083344c0`, `DispMgr_CreateFramePool` `0x08212e0e`, `FrameBuf_Alloc` `0x0832e808` | Pixel pages come from the GKPrivate heap and are registered in the GPU MMU (`FramePoolSlot_RegisterGKHeap`); the frame's resource is the input of the flip command. | observed |
| 10.7 | Cache maintenance | `os_dcache_flush_range` `0x0818e732` | Ranges of `0x200` bytes or more use a whole-cache operation, shorter ranges a per-line clean-and-invalidate. `MBX_SvcHeapAlloc` `0x0823e858` flushes a new block and returns the uncached alias (bit 31 set) unless flag bit 0 is set; the level-2 tables are cleaned after mapping and unmapping; the frame buffer after allocation. **No invalidate in the render-complete path**. | observed (calls); inferred (policy) |
| 10.8 | Synchronisation | `MBX_ResourceCreateDefault` `0x0825b44c` | A sync record has reader-ticket (`+8`), completed-input (`+0xc`), completed-output (`+0x10`), writer-ticket (`+0x14`) counters and an id (`+0x20`). Client resource nodes (`0x0822d8dc`) are reference counted and released through a callback; `MBX_ClientRefAcquire` `0x0828aa30` releases seven resource classes when the last client goes. | observed |
| 10.9 | Release after render | `MBX_RenderDone`; last parameter-memory release `0x082eaa34` | Resources' completed-output counts advance at render done; the last release of parameter memory turns the clock on, sends a dummy flush (`FIFO C = 1`, `FIFO A = 0xf0000000`, `0x800 = 1`), waits for geometry done, releases, frees and turns the clock off. | observed |

## 11. Power-down and between frames

| # | Case | Behaviour | Evidence |
|---|---|---|---|
| 11.1 | `eglTerminate` | `EGL_TerminateDisplay` `0x082748b0` destroys surfaces (`0x081e25e4`), contexts (`0x081f0d18` -> hook `0x082bab06`: default textures, state buffers, the context record) and, when nothing remains, `EGL_DisplayDisconnect` `0x081e92ce`: free client buffers, `state+0x198 = 0`, service `0x21` (release client resources and ring locks), restore the attribute record. **No clock, interrupt or register write and no power-state request.** | observed |
| 11.2 | Surface destroy: hook `0x082bab40` | `MBX_TargetReleaseAll` `0x081f4160` -> `0x082d5940` (dummy flush, `0x3b000834 = 1` from literal `0x082d5a40`, wait for the target flags, mark the context lost), service `0x1a` (parameter-memory release), ring destroy. | observed |
| 11.3 | Device destroy: `MBX_DeviceDestroy` `0x082904c8` | Order: flip and flush threads, command handlers, power callbacks, events off, buffer manager, **disable IRQ 53** (the routine named "ClockOff13" at `0x08299b06` calls `0x082a19e0`, which does not touch the clock gates), `0x80 = reset value`, release rings and locks, unmap, free. It is reached only when services initialisation fails; not in normal operation. | observed |
| 11.4 | Between frames | The 3D clock is off after every render completion (8.6); the core and bus clocks stay on while an EGL display is connected and are gated by the power-state changes of 2.9 (GL view hidden). Device test: with the three gates (bus, 3D, core) closed together for 0 us, 1 ms, 10 ms and 1 s and reopened, the identity register, the MMU control (`0x01010001`), `+0x85c` (`0x001400e1`) and `+0x130` read as before and the first frame after each drew exactly as the frame before; a variant that also repeated the reset, the MMU and the parameter set-up after the 1 ms closure drew the same. The core keeps all its state over at least one second with its clocks gated; no register was accessed while the gates were closed. | observed; device test |
| 11.5 | System sleep | No call from a system power or sleep path into the driver was found (callers of service `0x13` are the four GL-view power methods and the retry in `MBX_KickAndRelease`). | observed (bounded) |

## 12. Target memory and register plan

`osos mem:0x082d843c` rounds usable parameter space to 4096 bytes, adds a seed
page, and limits the total to 8 MiB. Its page table is 16 KiB aligned to 256
bytes; a separate 520-byte auxiliary buffer is aligned to 16 KiB.
`osos mem:0x081ed230`, `0x082e7730` and `0x082f513a` keep distinct CPU and GPU
addresses; a GPU address is not a constant offset from a CPU pointer.

`osos mem:0x082df608` allocates per target:

| Storage | Bytes | GPU alignment |
|---|---:|---:|
| Context | `align32(4 * max(Morton(X,Y), Morton(Y,X)))` | 256 |
| Slot word | 4 | 256 |
| Context auxiliary storage | 520 | 16384 |
| Each of two tile lists | `8 * X * Y` | 4 |

`X = macro_w * macros_x` and `Y = macro_h * macros_y`, from the tile layout in
[memory and commands](memory-and-commands.md). Morton interleaves the low 16
bits of its first argument into even positions and its second into odd
positions (`osos mem:0x082e9b44`); the arguments are padded dimensions. Each
list is grouped by macro tile in row order; every entry in one group starts as
`{0x22000000 | macro_x * macro_w | (macro_y * macro_h << 8), 0}`.

**Seed.** `osos mem:0x082e9898` computes four positive fixed-point-to-float
values with `0x081b76f4`: without anti-aliasing, padded width and height times
`0x20000`, then 64. `osos mem:0x082a1f04` patches the seed before each render:

| Word offset | Value |
|---|---|
| `04` | `(old & 0xfffc3ffe) \| control0` |
| `08` | `(old & 0xfe000000) \| control1` |
| `1c`, `28` | first two converted dimensions |
| `54`, `64` | last two converted dimensions |

The controls come from GL context `+0x128` and `+0x12c`.

**Render pairs.** For the no-anti-aliasing, no-depth-buffer branch
`osos mem:0x081e35e0` builds twenty pairs, in order: `608, 610, 614, 618, 61c,
63c, 644, 648, 64c, 650, 654, 658, 65c, 660, 674, 6d0, 6dc, 860, 60c, 680`.
Format codes `1`, `0x13` and `0x14` give register `650` values `1`, `2`, `6`
(observed). Caller `0x082c1a88` supplies the list (`608`), the background
colour (`63c`) and the depth clear (`6dc`).

## 13. Primitive headers and job order

Header opcodes `4`, `5`, `6`, `7` and `e` come from `osos mem:0x0821a3e0`,
`0x081cf94c`, `0x081d919e`, `0x0820afae` and `0x081c66a0`; all include an
output-control word, `6` and `e` also the line or point size word; the low 28
header bits come from GL context `+0x110`. `osos mem:0x081ffa68` packs the input
formats into four-bit slots (position 3, packed colour 5, texture coordinate 2).
`osos mem:0x081daef2` builds the 16-pixel tile rectangle, sent after
`0x10000010`. `osos mem:0x081e2706` writes through handle offset `0x30`, FIFO C;
its callers `0x0820a13c` and `0x0821a3d6` supply 0 and 1.

The order of one job as the OS performs it: new context (`0x100`); geometry
registers and `0x800 = 1`; scene words with the end-of-scene word `0xf0000000`;
geometry done (`0x10`); seed patch, slot to `0x6ec`, the twenty render pairs;
render done (`0x4` and `0x40`, acknowledged with `0xc` and `0x40`). Each step
and its address is in sections 7 and 8.

## 14. Open questions

| ID | Question | Where |
|---|---|---|
| GPU-Q35 | The power states other than 0, 1 and 3 and what each does to the hardware; whether any idle timer exists. | 2 |
| GPU-Q36 | The hardware behaviour when a wait without a limit never ends, and whether any recovery exists beyond a panic. | 9 |
| GPU-Q37 | Which OS path issues the window-B command (the effect of the tail is known: event `0x400`, 8.3). | 6 |
| GPU-Q39 | The producers of flush-thread types 4, 5, 6 and 9, and of `state+0x8c` and `state+0x154`. | 4, 8, 9 |
| GPU-Q40 | What `0x3b000804`, `0x808`, `0x80c` and `0x834` do to the core's internal state (their visible effects are in 7.10 and the register inventory). | 7, 11 |
| GPU-Q25 | What releases the core after `0x20` and whether the scene then completes (the paced scenes raised `0x20` and the stream stopped; none completed), and whether the unit stop with 3 and 5 pages is a blocked CPU write (9.9). | 9 |
| GPU-Q29 | Whether a context load restores the vertex-processor state of the slot (store, load and a second slot completed; the picture after the load came from the tile list in memory). | 7 |

## 15. Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| The core is brought up by the display manager's first construction, with the three clock gates opened by the caller of device initialisation | `osos mem:0x081a5f98`, `0x081af724`, `0x0824d862` | observed | the display-manager constructor and its callers | GPU-Q35 |
| Device initialisation order: state, threads, identity, command handlers, 16 resets, `0x85c`, interrupt, `0x8775`, buffer manager, power callbacks, bus words | `osos mem:0x082900fc` | observed; reset and events device test | the routine and direct callees | the bus words' effect |
| GPU MMU programmed by `MBX_BufMgrProgramRegs`; pages mapped one at a time with a growing device counter and a per-page flush | `osos mem:0x082ace28`, `0x08294b34`, `0x082d3064`, `0x082acd74` | observed | map, flush and lookup routines | page-table entry flags |
| Parameter memory is allocated at window-surface creation; default 512 KiB; reference counted; pairs kept for replay | `osos mem:0x082baa88`, `0x082d843c`, `0x082df920`, `0x086d135c`, `0x084320bc` | observed | creation hook and allocator | — |
| Power-state machine with before and after callbacks and clock policy | `osos mem:0x082df510`, `0x0829a280`, `0x0829a3c8`, `0x08227bf6` | observed | the routines and the four view callers | GPU-Q35 |
| Context slot acquisition, new, load and store | `osos mem:0x082104e4`, `0x081ccfb8`, `0x081cd060`, `0x081c78e4`, `0x082f0744` | observed; new context device test | the listed routines | store and load on the unit |
| GL state is tracked by dirty words and flushed per draw by `VGP_ValidateDraw` | `osos mem:0x081dbf70` and the setters | observed | setters in the `gl_*` and `GLES_*` routines | — |
| Draws run on the flush thread through a 16-entry ring; the caller blocks | `osos mem:0x08339aa0`, `0x082aed8e` | observed; raw disassembly for case bodies | producers of types 0 to 3, 7, 8 | types 4, 5, 6, 9 |
| No in-memory display list: every word is stored into FIFO A or C | `osos mem:0x08228222`, `0x081ed870`, `0x081e2706` | observed | the stream routines | — |
| Built-in piece selection per stage, upload by stage with a repeat count | `osos mem:0x082c11c4`, `0x081eab44`, `0x082d5fe4` | observed | selector and uploaders | — |
| A compiled container is reachable through `glProgramStringARB` | `osos mem:0x082cc328`, `0x08335ffc` | observed | the loader and its dispatch | no compiled program exists |
| FIFO A streaming drops words silently when the reserve fails; the reserve has no time limit | `osos mem:0x08228222`, `0x081eedfc` | observed | the two routines | — |
| FIFO B is written only by the command callback; no producer found; its tail `0xf0000000, 6 x 0x70000000` raises status `0x400` and does not end a scene | `osos mem:0x08299b10`, ring allocations; device test (tail replacing the end word, tail after it, six `0x70000000` alone) | observed (bounded); device test | callers of the ring allocator; one scene | The producer (GPU-Q37) |
| Frame submission order and register groups | `osos mem:0x082c1a88`, `0x081e35e0`, `0x082bb186`, `0x08299d58` | observed; register sequence device test | the listed routines | — |
| The render job is written from interrupt context after geometry done | `osos mem:0x0829a1b8`, `0x0822d99c`, `0x082c22c8`, `0x08299d58` | observed | the handler and the pump | — |
| Interrupt handler events and acknowledgements | `osos mem:0x083ac144`, `0x0829a21c`, `0x0829a0b4`, `0x0829a1b8`, `0x0829a0c0` | observed | the handler and helpers | `0x20` never seen, `0x200` and `0x1` only by CPU store |
| A CPU store to the status register sets the stored bits (`0x1`, `0x2`, `0x20`, `0x80`, `0x200`, `0x400`; not `0x8000`); `0x8000` is an enable-gated summary; the VIC line follows status AND enable | device test (eight stores with three enable words; raw VIC read around frames) | device | The listed values | Whether enable bit 15 gates the line (a driver's handler ran with `0x8775`) |
| `0x804`, `0x808`, `0x80c` alone do nothing visible; `0x804` then `0x808` raises `0x10`; `0x834` raises `0xc0`; later frames unaffected | device test (one write each on an idle core, then the four in turn) | device | Idle core | Internal effect |
| Store (`0x814`) and load (`0x818`) each raise `0x100`; a second slot renders; the picture after a load of slot 0 equals the second scene because both scenes use one tile list | device test (render slot 0, store, render slot 1, load, render slot 0) | device | One run | Whether the load restores the vertex state |
| A stalled vertex processor is recovered by the 16 reset cycles and `0x85c = 0x80` (MMU and parameter set-up survive); acknowledge, `0x85c` alone or one reset cycle are not enough (one cycle: events but no pixels) | device test (six recoveries, one run each) | device | 2 to 15 cycles untested | Smallest cycle count |
| With the 3 gates closed for up to 1 s the core keeps identity, MMU, `0x85c` and the next frame | device test (five closures) | device | Closure with no register access | Closures longer than 1 s |
| 160-quad scenes with 31 and 7 pages of parameter memory (paced or not) and 8 quads with 3 pages raise no status; 160 unpaced quads with 3 pages (two runs) and 5 pages (one run) stop the unit on USB; 6, 7 and 31 pages do not; 160 paced quads raise `0x20` after 67 quads at 3 pages and 134 at 5 pages and the occupancy sticks at 7 | device test | device | 3, 5, 6, 7, 31 pages, one scene | What releases the core after `0x20`; behaviour of a scene that completes and exhausts |
| The 3D clock is gated off at render completion; core and bus stay on while a display is connected | `osos mem:0x0829a0c0`, `0x08227bf6` | observed | the routines listed | — |
| Waits are 0.5 s; failures in frame start are panics; no GPU hang detector | `osos mem:0x0821ca4c`, `0x082464be`, `0x081ecbd8`, `0x082104e4` | observed (bounded) | reset callers and wait callers | GPU-Q36 |
| Reset is called only from device initialisation, power resume and target destroy | cross-references of `osos mem:0x08242064` | observed (complete) | all callers | — |
| Exhaustion handling by growth buffer and partial-render restart | `osos mem:0x0829a21c`, `0x082d6af8`, `0x082a2124` | observed (flow); inferred (purpose) | the three routines | not run on the unit |
| Texture memory management: LRU, in-flight deferral, reclaim on failure | `osos mem:0x082d4748`, `0x082cf230`, `0x0822d81e` | observed | listed routines | — |
| No invalidate of the frame buffer after the GPU writes it | calls to `0x0818e732` | observed (bounded) | callers found | cache policy |
| `eglTerminate` makes no clock, interrupt or register write | `osos mem:0x082748b0`, `0x081e92ce` | observed | the destroy path | — |
| The routine named for turning the clock off at device destroy disables interrupt 53 only | `osos mem:0x08299b06`, `0x082a19e0` | observed | the routine | — |
| Target tables, seed patch and render pair order | `osos mem:0x082df608`, `0x082e9898`, `0x082a1f04`, `0x081e35e0` | observed | the listed routines | device consumption beyond the tested frames |
| Primitive header and FIFO-C routines | `osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`, `0x081c66a0`, `0x081e2706` | observed | header and control routines | full field mapping (GPU-Q32) |
