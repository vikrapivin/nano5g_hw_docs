# Chapter 10 — How the iPod OS drives the GPU

<a id="os-driver"></a>

A walk-through of the graphics driver of the iPod OS (`osos`), from bring-up to power-down. Every step carries an
`osos mem:` address; routine names are descriptive labels. The hardware the steps drive is described in
[chapter 4](04-fifos-and-memory-maps.md) (windows, packets, memory), [chapter 7](07-events-and-waits.md) (events),
[chapter 8](08-control-registers.md) (registers) and [chapter 9](09-renderer.md) (renderer); this chapter cites those
chapters instead of repeating them. The rules derived for an independent driver are in
[chapter 11](11-cpu-interface.md).

## 10.1 Layers, threads and the call-flow table

The driver has the shape of a PowerVR "services" stack inside one address space (observed).

| Layer | What it is | Entry points |
|---|---|---|
| GL / EGL client | `EGL_*` calls, the GL function table at `osos mem:0x08534ec0`, the state code (`GLES_*`) and the vertex-program and vertex emitters (`VGP_*`). The GL context is a `0x160c`-byte record | `eglCreateContext` `0x08266848`, `eglInitialize` `0x08275f44`, `EGL_SwapBuffers` `0x08332768`; record `0x082ba9c6`, literal `0x082baa84` |
| Services | A call and dispatch layer: `MBX_SvcCall` `0x082520f4`, then `MBX_SvcCallDispatch` `0x082c511c`, then `MBX_SvcServerDispatch` `0x082cf7d4` (byte-table switch, codes 0 to `0x26`). Its state is the `0x19c`-byte hardware-state record built by `MBX_DeviceInit` and a global services record at `0x085514d8` (G-39) | codes below |
| Hardware | Registers `0x3b000000`, windows A, B, C, interrupt 53, two context slots (G-02, G-15, G-27) | |
| Threads | `MBXFlushThread` (every GL draw, clear and swap runs here; the caller blocks on a semaphore), `MBXFlipHandlerThread` (presents frames). The command pump also runs from the interrupt handler. The flush worker dispatches through a Thumb byte-table switch, so a listing that stops at the switch omits real work (G-58) | constructors `0x082a2ce0`, `0x082a4334`; workers `0x082aed8e`, `0x082b0d3e` |

Service command codes (observed in the client wrappers and the server switch):

| Code | Client wrapper | Server handler | Function |
|---|---|---|---|
| 0, 1 | `EGL_SvcEnumConfigs` `0x08252774`, `EGL_SvcGetDisplayInfo` `0x082527ce` | `0x082d5a92`, `0x082d57e6` (raw) | display configurations and information |
| 3, 4 | `MBX_SvcAllocTexMem` `0x082f00da`, `MBX_SvcTexFreeCall` `0x082234e4` | `0x081f2e64`, `0x082d5ae0` (raw) | texture-memory allocate and free |
| 6, 7 | `0x082c0d38`, `0x081c6baa` | `0x082d5b38` (raw) | command ring create and destroy |
| `0x13` | `MBX_SvcKickAndRelease` `0x08272ee8` | `0x082d5cc0` | power state set, retry, get |
| `0x19`, `0x1a` | `0x082c0dac`, `0x082c0dda` | `MBX_AllocateParameterMemory` `0x082d843c`, `0x082d8628` (raw) | parameter memory allocate and release, reference counted (G-37) |
| `0x1b` | `0x08247db4` | `0x082d6af8` | growth list buffer after parameter-memory exhaustion (G-61) |

Call-flow table (nesting reads left to right; `->` is a call). All routines at `osos mem:`; observed unless noted.

| Phase | Call flow |
|---|---|
| Bring-up | `DispMgr_Construct` `0x081a5f98` -> `DispMgr_InitMbxServices` `0x081af724` -> `MBX_PowerClocks(0)` `0x0824d862` (clocks on) -> `MBX_ServicesInit` `0x082859b8` -> `MBX_DeviceInit` `0x082900fc` (threads `0x0829a68c`, `0x0829a56c`; identity `0x08299ff4`; command handlers `0x082a7c08`; 16 resets; `+0x85c` = `0x80`; `MBX_InstallIrq` `0x082a19ac`; events `0x8775`; `MBX_BufferManagerCreate` `0x08299c58` -> `MBX_BufMgrProgramRegs` `0x082ace28`; power callbacks `0x08299a64`; bus words) -> `MBX_PowerClocks(1)` (clocks off) (G-09, G-59) |
| Context and surface | `eglCreateContext` -> `GLES_InterfaceConstruct` `0x08333418`, hook `0x082ba9b8`; `eglCreateWindowSurface` `0x082669a0` -> hook `0x082baa88` -> ring (service 6) and parameter memory (service `0x19`) -> `MBX_ProgramParameterMemory` `0x082df920`; `eglMakeCurrent` -> `MBX_MakeCurrentTarget` `0x082c08f8` -> `GLES_InitDefaultState` `0x082cf3c0` |
| One draw | `gl_DrawArrays` `0x08334bbc` -> `GLES_QueueDrawArrays` `0x08339aa0` (ring entry, caller blocks) -> `MBX_FlushThread` `0x082aed8e` case 2 -> `MBX_FlushTarget` `0x0825beb4` (first draw of a frame: `MBX_SetCurrentTarget` `0x082c4258`, `MBX_ProgramTargetStrideRegs` `0x082c0fc0`, `MBX_EndFrameFlush` `0x081ecbd8` -> `MBX_AcquireForEndFrame` `0x082104e4` -> `MBX_NewHardwareContext` `0x081cd060`, `MBX_BeginTargetGeometry` `0x082c1a88` -> geometry registers, `+0x800` = 1) -> `VGP_ValidateDraw` `0x081dbf70` -> `VGP_SelectBuiltinStages` `0x082c11c4`, `VGP_UploadProgram` `0x081eab44`, `VGP_UploadFixedConstants` `0x082c27dc`, `VGP_BuildStateWords` `0x082c107c` -> `VGP_FlushStateWords` `0x081dbeb4` -> primitive header and emitter -> window A words, window C markers (G-55, G-58) |
| Swap | `EGL_SwapBuffers` -> `GLES_SwapFlush` `0x0831a7fc` (blocks) -> flush-thread case 7 or 8 -> `VGP_EndTargetGeometry` `0x082b46b8` -> `MBX_EndFrameFlush` -> `VGP_FlushGeometry` `0x082bb186` (`0xf0000000` to window A) -> `GLES_FlushRender` `0x0825d7a8`; then `EGLWindow_PostFrame` `0x082ebb7c` -> `MBX_SubmitFlipCommand` `0x0823b02a` (ring command, same ring as the render job) (G-122) |
| Interrupt | IRQ 53 -> `irq_dispatch_vic` `0x22006638` -> `MBX_IrqTrampoline` `0x082a8070` -> `MBX_IrqHandler` `0x083ac144`: event `0x10` -> `MBX_GeometryDone` `0x0829a1b8` -> `MBX_CmdRingPump` `0x0822d99c` -> `MBX_CmdDispatch` `0x082c22c8` -> `MBX_SubmitCallback` `0x08299d58` (patch seed, render pairs); events `0x4` and `0x40` -> `MBX_RenderDone` `0x0829a0c0` -> `MBX_CmdCompletion` `0x082bb49c` -> flip callback `0x08299c24` -> `MBXFlipHandlerThread` -> display (G-15, G-57, G-200) |
| Power state | GL view show or hide -> `MBX_SvcKickAndRelease` -> service `0x13` -> `0x082df510` -> `MBX_PowerBefore` `0x0829a280` -> `MBX_PowerClocks` -> `MBX_PowerAfter` `0x0829a3c8` (G-59) |

## 10.2 Initialisation and power

The cold bring-up order is state, threads, identity, command handlers, 16 reset cycles, `+0x85c` = `0x80`, interrupt
install, enable `0x8775`, buffer manager, power callbacks, bus words (G-09, executed with the OS services replaced by
stubs). The steps:

| # | Step | Routine (`osos mem:`) | Action | Evidence |
|---|---|---|---|---|
| 2.1 | First use of the display manager | `DispMgr_GetInstance` `0x0827f570`, `DispMgr_Construct` `0x081a5f98` | A lazily created singleton calls `DispMgr_InitMbxServices` on first construction, before the frame pool and heap binding; any display user can trigger it, so the core is brought up with the display, not at the first GL call | observed (trigger), inferred (early bring-up); G-59 |
| 2.2 | Clocks on around bring-up | `DispMgr_InitMbxServices` `0x081af724`, `MBX_PowerClocks` `0x0824d862` | With the reference count at zero: `MBX_PowerClocks(0)` opens all three gates (3D `0x3d`, core `0x3e`, bus `0x3c`; bits 7, 6, 5 of `0x3c500068`, active low; then a 16-count empty loop), `MBX_ServicesInit`, then `MBX_PowerClocks(1)` closes them. The device-initialisation routine makes no clock call itself | observed; G-04 |
| 2.3 | Services record | `MBX_ServicesInit` `0x082859b8` | Clears the `0xb4`-byte global record at `0x085514d8`; sets up pool descriptors "Param Memory" and "Texture Memory" (`0x08285a5c`, `0x08285a6c`); creates the device object with `MBX_RegisterDevice` `0x0828ac00` (callbacks: init `0x082900fd`, destroy `0x082904c9`, device callback `0x082905e5`, interrupt handler `0x083ac144`) and calls its init | observed |
| 2.4 | Device initialisation | `MBX_DeviceInit` `0x082900fc` | In code order: allocate and zero the `0x19c`-byte state; create the flip and flush threads; set polarities and fields; bookkeeping blocks and five locks; store the window and register addresses (`+0x104..+0x14c`, memory base `+0x110` = `0x0a000000`); read the identity (`0x08299ff4`; core type 1 or 2, else error 10; tile geometry `+0xdc..+0xe8`); register three command handlers (`0x08299d58`, `0x08299b10`, `0x08299c24`) and the completion callback `0x082bb49c`; 16 reset cycles (`+0x80` = `0x111`, 500 us, events off, `+0x80` = 0, 500 us, `+0x134` = `0xffff`); `+0x85c` = `0x80`; install the interrupt; `+0x130 \|= 0x8775`; create the buffer manager; register the power callbacks; write `0x3d500400` = 7, `0x3d500404` = 0. Errors: 1 services missing, 2 allocation, 8 resource, `0xc` mapping, 10 bad core type | observed; device for reset, events, identity (G-06, G-07, G-08, G-10, G-11, G-17, G-23) |
| 2.5 | Interrupt install | `MBX_InstallIrq` `0x082a19ac` | Stores the device object at `0x085514d0`, disables source 53 (`0x00200000` to `0x38e01014`), sets handler `0x082a8071`, enables it (`0x00200000` to `0x38e01010`) | observed; G-15 |
| 2.6 | GPU MMU | `MBX_BufferManagerCreate` `0x08299c58`, `MBX_BufMgrInitPools` `0x082a1cf0`, `MBX_BufMgrProgramRegs` `0x082ace28` | Creates the "GKPrivate" heap with eight 4 KiB level-2 tables (every entry `0xdeadbeef`, a reverse table of `0x4000` entries, a device-address counter from 0) and two pools (page `0x1000`). `MBX_BufMgrProgramRegs` writes the eight table addresses to `0x3b001000..0x3b00101c` (table `0x084526e8`), clears bit 0 of `0x3b001020`, waits for bit 16 to clear, sets bit 0 and waits for bit 16 to set; neither wait has a time limit | observed; device for the sequence, control reads `0x01010001` (G-30, G-31) |
| 2.7 | Mapping a region | `GKPrivateHeap_MapRegion` `0x08294b34`, `GKPrivateHeap_MapPage` `0x082d3064`, `GKPrivateHeap_MmuFlushPage` `0x082acd74` | Per 4 KiB page: next device address from the counter (`+= 0x1000`, panic above `0xbfffff`), physical address = CPU address with bit 31 cleared, entry stored in the level-2 and reverse tables (both checked still to hold the sentinel), then flush: `+0x1024` = device page, `+0x1028` = physical page, `+0x1020 \|= 0x100`, wait for bit 24 clear for fewer than `0x10` timer counts, retry up to 100 times, then panic. After the region the eight tables (`0x8000` bytes) are cleaned from the data cache. Regions: the GKPrivate heap (`0x320060` bytes) and the frame-buffer pools | observed; G-30, G-32, G-38 |
| 2.8 | Parameter memory | service `0x19` `0x082d843c`, `MBX_ProgramParameterMemory` `0x082df920` | Allocated when a window surface is created, not at bring-up. Size from the attribute record `0x086d135c`, default `0x80000` (copied from `0x084320bc`); reference counted at `state+0xf4`; the first allocation rounds to 4 KiB, adds a page, caps at 8 MiB, builds the 26-word seed, a `0x208`-byte auxiliary area (aligned `0x4000`) and a `0x4000`-byte parameter page table (aligned `0x100`; its device address goes to `+0x824`), turns the 3D clock on, writes the six pairs (`+0x824`, `+0x828`, `+0x82c`, `+0x838`, `+0x83c`, `+0x6d8`), spins until status bit `0x40` (no time limit), acknowledges and turns the clock off. The pairs are kept and replayed after a power resume | observed; device (set-up raises `0x40`) (G-34, G-35, G-36, G-37) |
| 2.9 | Power-state machine | `0x082df510`, server `0x082d5cc0` | Callback list at global `+0x28`: `{before, after, cookie, id, next}`. A change calls every `before` (a non-zero return keeps the request pending), then `MBX_PowerClocks(new)` (0 on, any other off), then every `after`; the state is stored at global `+0x2c` | observed; G-59 |
| 2.10 | Before-callback | `MBX_PowerBefore` `0x0829a280` | Nothing when the new state equals the current or the current is 3. Otherwise: clocks on, take the device locks (`+0xc4`, `+0xb4`), wait up to 0.5 s for the engine to be idle (`+0x30` and `+0x34` both 1); if `+0x2c` is 0, send up to 100 times `window C = 1; window A = 0xf0000000` and wait up to 0.5 s each for the geometry-done flag, with `+0x88` = 1 so the interrupt handler only sets `+0x2c` | observed; G-59, G-60 |
| 2.11 | After-callback | `MBX_PowerAfter` `0x0829a3c8` | No action for the same state or state 3. Resuming from state 3: one reset cycle (`0x111`), `+0x130 \|= 0x8775`, restore the MMU directory (`MBX_BufMgrProgramRegs`), clear the context backing of every target and mark it lost (`+0x4c` = 1), replay the six parameter-memory pairs and wait 0.5 s for the event `0x40` flag, release the locks. Otherwise, if geometry was open (`+0x78`), write `+0x800` = 1 | observed; G-59 |
| 2.12 | Who changes the state | GL view methods (vtable entries `0x084f5208..0x084f5214`) | Show: `MBX_SvcKickAndRelease(view+0x68, 0, state 0)`; hide: state 1 or 3 and the display tick count stored at `view+0x88`. State 0 is active, 1 keeps the context with the clocks off, 3 is the full resume path | observed (call sites), inferred (state meanings); GPU-Q35 |
| 2.13 | On-demand gating | `MBX_SubmitCallback` `0x08299d58`, `MBX_AcquireForEndFrame` `0x082104e4`, `MBX_RenderDone` `0x0829a0c0`, `MBX_KickFifosClocks` `0x08227bf6` | The 3D clock is turned on before work and off when a render completes (`state+0x2c != 0`) and after parameter-memory work. Core and bus clocks stay on while an EGL display is connected (`state+0x198 != 0`, set by `eglInitialize`); with none connected each call gates core and bus | observed; G-59 |

Open (GPU-Q35): the numeric power states other than 0, 1 and 3, whether the OS ever requests the full resume path in
normal use, and whether any idle timer gates the clocks; none was found, and the time stamp stored at `view+0x88`
has no reader among the callers searched. The device test of closing the three gates for up to 1 s with no access
while closed left the identity, MMU control, `+0x85c` and the next frame unchanged (G-05).

## 10.3 Context creation

| # | Step | Routine (`osos mem:`) | Action | Evidence |
|---|---|---|---|---|
| 3.1 | EGL context | `EGL_CreateContext` `0x08266848` | Validates the display, allocates a `0x5c`-byte EGL context object, constructs the GL interface object (`GLES_InterfaceConstruct` `0x08333418`; its bytes `+0x14`, `+0x15` are display flags that make a draw an automatic swap-flush), parses the configuration attributes, calls the context hook | observed |
| 3.2 | GL context record | hook `0x082ba9b8` | Allocates `0x160c` bytes; copies the configuration (`0x30` bytes) to `+0x15d8` and seven words of the attribute record to `+0x15b4` (`+0x15cc` anti-aliasing switch, default 0; `+0x15bc` parameter-memory size, default `0x80000`); requires pixel code 1, `0x13` or `0x14` (G-70); stores the display record (`+0x138`), client handle (`+0x120`) and the mapped hardware structure (`+0x124`: state, registers, status pointer, window A `+0x10`, B `+0x20`, C `+0x30`); creates the default textures and the default program object (`0x288` bytes at `+0x14a0`) | observed (raw instruction words) |
| 3.3 | Default state | `MBX_MakeCurrentTarget` `0x082c08f8`, `GLES_InitDefaultState` `0x082cf3c0` | Not at creation: the first `eglMakeCurrent` queries the surface descriptor into `+0x1534`; on the first bind it sets the vertex-function table, `+0x110` = `0x20000`, `+0xdc` = `0x10000000`, the per-stage built-in defaults at `+0x14c0` (`100, 100, 0x0d, 0x1b, 0x1e, 0x27, 0x28, 0x2e, 0x30, 0x34, 0x39, 0x3b, 0x3c, 0x42, 0x49`), state word 0 `+0xe4` = `0x600000`, depth clear `+0xcfc` = 1.0, the matrix stacks, lights, material and viewport; it ends with everything dirty (`+0x5d0` = `+0x14fc` = `0xffffffff`) | observed; G-50 |
| 3.4 | Surface backing | hook `0x082baa88`, from `eglCreateWindowSurface` `0x082669a0` | Creates the client command ring (service 6, `0x400` bytes; kick word at ring `+0x18`) and allocates parameter memory (service `0x19`); the destroy hook `0x082bab40` reverses it | observed (raw instruction words); G-37 |
| 3.5 | Render target | `MBX_FlushTarget` `0x0825beb4`, `MBX_SetCurrentTarget` `0x082c4258`, `MBX_AllocTargetForAA` `0x082ceb36`, service `0x1c` `MBX_RenderTargetCreate` `0x082d7f18` | Created lazily at the first flush. Copies the surface descriptor, decides the anti-aliasing mode (bit 2 no depth buffer; bits 0 and 1 from multisampling), releases the previous target, allocates context, slot word, auxiliary storage and two tile lists (section 10.12), maps the target record into the client; stores the context-buffer device address as the first geometry pair (`+4` = `0x840`, `+8`) | observed; G-40 |
| 3.6 | Hardware context slot | `MBX_AcquireForEndFrame` `0x082104e4` | At the first use of a target in a frame: take the device lock `+0xb4`; if the previous owner (`+0x64`) is the same target, wait for geometry done, turn the 3D clock on, acquire a slot (`MBX_AcquireContextSlot` `0x081ccfb8`: owner tags `+0x54`, `+0x58`, a 0.5 s wait, then panic) and create a new context. If another target owned the core and holds an open geometry, send a dummy flush (`0xf0000000` to window A, `+0x88` = 1) and wait; load or store the previous context (`MBX_ContextLoad` `0x081c78e4`, `MBX_ContextStore` `0x082f0744`) as needed, then acquire and create | observed; G-27, G-60 |
| 3.7 | New context | `MBX_NewHardwareContext` `0x081cd060` | `+0x810` = slot; if `state+0x164` is set, service `0x22` first; pick a free tile-list index (target `+0x44`, `+0x48`); `+0x81c` = 1; if the previous owner was another target, clear the new context's backing memory; wait up to 0.5 s for the event `0x100` flag (`+0x44`) and clear it | observed; device (`0x100` after the write, G-18, G-28) |
| 3.8 | Load and store | `0x081c78e4`, `0x082f0744` | Load: `+0x864` = auxiliary & `0x01ffc000`, `+0x820` = backing & `0x01ffff00`, `+0x810` = slot, `+0x818` = 1; store: the same with `+0x814` = 1. Both wait on the `0x100` flag | observed; G-27 |
| 3.9 | Slot release | `MBX_ClearOwnerSlot` `0x082a1dcc`, `MBX_RenderDone` | Released when a render completes and by a load of the current context | observed |
| 3.10 | Destroy a target | service `0x1d`, `0x082ea874` | Waits (50 us steps, 0.5 s) for the two list states to become 0; if geometry is open or exhausted marks the target for release and waits again; if a list is complete but never rendered and the engine is not idle, resets the core with 16 cycles of mask 1 (`0x082df7b8`); then clears the owner slots and flags and frees the target | observed; G-14 |

## 10.4 From GL calls to state words and vertex words

The GL context keeps four dirty or mask words (observed from the setters and the validator).

| Word | Meaning |
|---|---|
| `+0x5d0` | state-dirty. Set by `glBlendFunc`, `glDepthFunc`, `glDepthMask`, `glLogicOp`, `glShadeModel` (bit 0), `glAlphaFunc` (bits 0 and 1), texture parameters (bits 2 and 12), material and light model (bit 3), array pointers (`0x40`), buffer binds (`0x100`), cull and front face (`0x200`), polygon offset (`0x400`), client-state enables (`0x800`), light counts (`0x4000`), matrix changes (`0x8000`), program bind (`0x28000`). Consumed and cleared by `VGP_ValidateDraw` |
| `+0x14fc` | constant-dirty, one bit per constant group: 0 model-view, 1 projection, 2 and 3 texture matrices, 4 and 5 colour-material selection, 6 material, 7 fog, 8..15 lights, 16..21 clip planes, 24 viewport scale, 25 point size, 26 current colour, 28 normal scale. A change of the stage-9 built-in program sets `0xff00`. Cleared after the upload |
| `+0xdc` | state-packet mask: which blocks `VGP_FlushStateWords` sends (bit 0 `+0xe4`, 1 `+0xe8`, 2 `+0xec`, 3 `+0xf8`, 4 the clip rectangle word, 5 `+0x118`, 6 `+0xe0`, 7 `+0x394`, 8 the constant `0x3727c5ac`); the mask word itself is sent first and its low 12 bits are cleared |
| `+0xce4` | deferred clear flags: `glClear` draws nothing itself; it records the colour and depth (`+0xcf8`, `+0xcfc`) and sets bit 0 or 1; the clear is drawn as a full-target quad at the next flush (`VGP_ClearTargetQuad` `0x081e2ed8`) |

| # | Step | Routine (`osos mem:`) | Action | Evidence |
|---|---|---|---|---|
| 4.1 | Draw call | `gl_DrawArrays` `0x08334bbc`, `gl_DrawElements` `0x0815f34c` | Checks arguments (GL error `0x501` or `0x500`), maps modes 7 and 8 to 6 and 5, returns if no array is enabled, toggles the point-class flag `+0x14b8`, sets `+0x5d0 \|= 0xa000`, calls the entry, sets `+0xdc \|= 1` for points and lines, counts the draw; if the interface's auto-present flags are set calls `GLES_PostDrawPresentCheck` `0x08267dbc` (an automatic swap flush) | observed |
| 4.2 | Queue | `GLES_QueueDrawArrays` `0x08339aa0`, `GLES_QueueDrawElements` `0x0812838a` | Puts an entry into the flush thread's ring (`*(0x0866cd5c + 8)`, 16 entries): type 0 flush target, 1 draw-texture, 2 draw arrays, 3 draw elements, 7 and 8 swap or finish; posts the thread and blocks on the entry's own semaphore | observed; G-58 |
| 4.3 | Worker | `MBX_FlushThread` `0x082aed8e` | Loops on the ring; type 0 `MBX_FlushTarget` then `GLES_FlushRender`; 1 `0x082b4bb4`; 2 `0x082b49ec`; 3 `0x082b4ea0`; 4 submits a flip command; 7 and 8 `VGP_EndTargetGeometry`; types 5, 6, 9 do nothing | observed (ring, types 7 and 8), raw instruction words (case bodies) |
| 4.4 | Validate | `VGP_ValidateDraw` `0x081dbf70` | In order: texture units (`0x082c1948`), light counts (`0x082c2638`), stage selection (10.5), program upload, output selection (`0x08209f38`), constants (MVP `0x082c525c`, fixed `0x082c27dc`, or the program's own `0x082c4114`), polygon-offset word (`0x082c1624`), cull word (`0x082c23a4`), texture build (`0x082c1648`, 10.10), state words (`0x082c107c`); then clears `+0x5d0` and `+0x14fc` | observed; G-47, G-58 |
| 4.5 | State words | `VGP_BuildStateWords` `0x082c107c` | Recomputes state words 0 and 1 (`+0xe4`, `+0xe8`) from blend factors, depth function, alpha test, logic op, colour mask, fog and shading; sets `+0xdc` bit 0 or 1 when one changes. Layout in [chapter 4](04-fifos-and-memory-maps.md) | observed; G-47, G-78 |
| 4.6 | Output word | `VGP_OutputSelection` `0x08209f38` | 2-D draws: `0xb0000000` plus the stage mask. 3-D: `0xf0000000`, the user clip-plane enables, the index of the lowest set stage in bits 19:16 and the stage mask in bits 15:0 (built-in path: stage 2 is `4`, plus the fog, lighting, texture-generation and texture-unit stages) | observed; G-98 |
| 4.7 | State packets | `VGP_FlushStateWords` `0x081dbeb4` | Streams the mask word, then the state words it selects, through `VGP_StreamWords` (10.6) | observed; G-44 |
| 4.8 | Headers and vertices | `VGP_Header4` `0x0821a3e0`, `Header5` `0x081cf94c`, `Header6` `0x081d919e`, `Header7` `0x0820afae`, `HeaderE` `0x081c66a0`, `VGP_TileClip` `0x081daef2` | Header words are `+0x110 \| 0x40000000` then the output word; per vertex the GL path builds a `0x9c`-byte record (`VGP_GatherVertexAttribs` `0x081d3e3c`, matrix-palette transform `0x0820a200`) and calls the emitter from the 32-entry table `0x0843e814`, stored at `+0x61c`; 2-D draws use `VGP_StreamVertices` `0x0821a40c` | observed; G-45, G-46 |
| 4.9 | Batching markers | `VGP_NextPrimitive` `0x0820a13c`, `VGP_EndVertexBatch` `0x0821a3d6`, `VGP_StreamControlC` `0x081e2706` | A word to window C: 0 between primitives of one draw, 1 at the end of a vertex batch | observed; G-47 |

There is no display list in memory: every word is stored into a FIFO window as it is produced, and a scene exists only
as the contents of the tile accelerator's lists in parameter memory (G-47).

## 10.5 Vertex-program selection and upload

| # | Step | Routine (`osos mem:`) | Action | Evidence |
|---|---|---|---|---|
| 5.1 | Selection | `VGP_SelectBuiltinStages` `0x082c11c4` | Per draw, chooses the built-in program for stages 2, 3, 4, 6, 8, 9, 10, 12, 13 and 14 from the target rotation (`+0x1534`), the enable words (`+0x144`, `+0x148c`), the point mode, the texture units (`+0x6bc`, `+0x6c0`) and the fog mode (`+0x32c`); stores them at `+0x14c0 + 4 * stage` and returns the mask of changed stages; built-in program index 100 means no built-in program | observed; G-98 |
| 5.2 | Upload | `VGP_UploadProgram` `0x081eab44` | User-program path (enable bit 19 of `+0x144`): header `((bytes >> 3) - 1) \| 0x90000000`, the instruction words, then `0x8000ffff` and 16 range words from the program object (`+0x1e4`). Built-in path: per stage `VGP_UploadBuiltin`, then three fixed constants: two vectors at `c16` (from `+0x3ac`), two at `c83` (table `0x081eac20`) and one zero vector at `c102`; sets `+0x15d0` = 1 | observed; G-97 |
| 5.3 | Per stage | `VGP_UploadBuiltin` `0x082d5fe4` | Skips index 100. If the slot mask has the stage: range word `0x80000000 \| 1 << stage`, then the stage's range word from the table with `(count - 1) << 16` added (count from `+0x624` for stage 8, a switch for stage 9, else 1). If the instruction mask has the stage: header `0x90000000 \| first << 16 \| last` and the built-in program's `2 * count` words (descriptor table `0x0843ec94`) | observed; G-92, G-93, G-97 |
| 5.4 | Constants | `VGP_UploadConstants` `0x081f744c`, `VGP_UploadFixedConstants` `0x082c27dc` | Header `0xa0000000 \| first << 16 \| last` then `4 * n` words; the fixed groups follow the dirty bits of 10.4. The constant map is in [chapter 5](05-instruction-encoding.md) | observed; G-95, G-97 |
| 5.5 | Compiled containers | `VGP_ProgramBinary` `0x08335ffc` (GL table slot 169), `VGP_ProgramBind` `0x0824a5f8` | Reachable through extension entry `glProgramStringARB` (`0x082cc328`, resolved by name): validates target `0x8620` and format `0x8c0b`, normalises the byte lanes in place, stores instructions, 16 range words and the record arrays in the program object, sets `program+8` = 1. Binding sets `+0x5d0 \|= 0x28000`; the draw then takes the user-program path of 5.2. No built-in path needs this | observed; G-99 |

## 10.6 Windows A, B and C

| Window | Address | What goes through it | Writer | Evidence |
|---|---|---|---|---|
| A | `0x3b800000` | everything the vertex processor and tile accelerator consume: state packets, program, range and constant packets, primitive headers, vertex words, the end-of-scene word `0xf0000000` | `VGP_StreamWords` `0x08228222` (identical copy `0x0822190c`): while words remain, if the credit `+0x11c` is zero call `MBX_ReserveFifoA` `0x081eedfc`; if that fails (non-zero) stop and drop the remaining words silently; copy `min(bytes, credit)` through `MBX_CopyFifoA` `0x081ed870` (blocks of up to 32 words, all stored to the same address) | observed; G-41, G-48 |
| C | `0x3bc00000` | batch markers (0: next primitive, 1: end of batch) and 1 before the dummy-flush `0xf0000000` | `VGP_StreamControlC` `0x081e2706`, sharing the credit with A (4 bytes per word) | observed; G-47 |
| B | `0x3ba00000` | only the command-FIFO callback `MBX_FifoSubmitCallback` `0x08299b10`: payload from the command, then the seven-word tail `f0000000, 6 x 70000000` (`0x084526cc`) | no producer of this command was found (the ring allocations come from the render job, index 0, and the flip command, index 2) | observed (callback); device (the tail through window B raises status `0x400` and does not end a scene; six `0x70000000` words alone do nothing, G-43); open: which OS path issues the command (G-42) |

The free-space rule of `MBX_ReserveFifoA` (`4 * (0x7b - status[23:16])` bytes, no time limit, a grant of at most `0x174`
bytes in the context credit `+0x11c` and `state+0xac`, the same arithmetic at `0x0820cb18` and `0x08299b10`, return `0x11`
after a lost context) is in [chapter 4](04-fifos-and-memory-maps.md), section 4.2.3 (G-42, G-48).

## 10.7 Frame submission

| # | Step | Routine (`osos mem:`) | Action | Evidence |
|---|---|---|---|---|
| 7.1 | Open the frame | `MBX_FlushTarget` `0x0825beb4` | If the target has no open geometry: create it if needed (3.5), `MBX_ProgramTargetStrideRegs` `0x082c0fc0` (seed controls `+0x128`, `+0x12c`: format bits, frame-buffer address >> 7, pitch >> 4 in bits 31:18), `MBX_EndFrameFlush` `0x081ecbd8`, `MBX_BeginTargetGeometry` `0x082c1a88`, then the pending clear quad and the clip rectangle | observed; G-47 |
| 7.2 | Acquire the core | `MBX_EndFrameFlush` `0x081ecbd8` | If no geometry is open and the FIFO accounting differs, wait for the FIFOs to drain (`0x082cecdc`, 50 us steps, 0.5 s); `MBX_AcquireForEndFrame` (3.6); any failure is a panic. On a restart: read-modify-write `+0x85c` = `(plan & 0xfffffc77) \| (old & 0x388) \| 0x80`, re-raise status bit `0x20` if flagged (`state+0x154`), write the six geometry pairs and `+0x800` = 1, `+0xdc \|= 0x1ff`, send the clip, re-upload all programs (`VGP_UploadProgram(ctx, 0x7fff, 0x7fff)`), mark every dirty bit | observed; G-60 |
| 7.3 | Plan and start | `MBX_BeginTargetGeometry` `0x082c1a88`, `MBX_BuildTargetRegisterPlan` `0x081e35e0` | Fills the geometry pairs at `ctx+4` (`0x840`, `0x844`, `0x84c`, `0x850`, `0x854`, `0x858`) and the render pairs at `ctx+0x3c` (20 pairs; values in [chapter 8](08-control-registers.md), sections 8.7 and 8.8; the colour layout and the interpretation of the six geometry pairs are only partly recovered); updates the mode bits for anti-aliasing and clear; builds the render job (`MBX_BuildRenderJob` `0x082ced24`: ring command class 0, index 0 = `MBX_SubmitCallback`, with the seed controls and the 20 pairs) and commits it; writes `+0x85c`, the six geometry pairs and `+0x800` = 1; marks geometry open | observed; device (register order and `0x10` after the end of scene, G-55, G-56) |
| 7.4 | Scene | the executors of 10.4 | state, programs, constants, headers, vertices to window A; markers to window C | observed |
| 7.5 | End of scene | `VGP_EndTargetGeometry` `0x082b46b8`, `VGP_FlushGeometry` `0x082bb186` | Draws a pending clear; if geometry is open, `MBX_EndFrameFlush(..., 1)` then `0xf0000000` to window A; `GLES_FlushRender` `0x0825d7a8` (clears the credit; `MBX_KickAndRelease` `0x08227c66`: `state+0x78` = 0, clock policy, release lock `+0xb4`, retry a pending power change); geometry closed; if the caller waits, `MBX_WaitTargetIdle` `0x08227a78` (50 us steps, 0.5 s) | observed; device (`0x10`, G-67) |
| 7.6 | Swap | `EGL_SwapBuffers` `0x08332768` | `GLES_SwapFlush` blocks until 7.5 is done; then `EGLWindow_PostFrame` `0x082ebb7c` builds a flip command (`MBX_SubmitFlipCommand` `0x0823b02a`: class 0, index 2, payload `{0x10, state+8, window, frame}`, the frame's resource as an input) in the same ring as the render job and commits it; `os_set_flag1` stores 1 to the status register. There is no vertical-sync wait | observed; device (a CPU store of 1 sets status bit `0x1` at once, with any enable word; G-201, G-122) |
| 7.7 | Ring commands | `MBX_RingAllocCommand` `0x082d5bb6`, `MBX_RingCommitCommand` `0x082d5d66` | A ring record holds size, class, handler, input and output counts and resource triples `{id, reader ticket, writer ticket}`. Inputs take the next reader ticket and snapshot the writer counter; outputs increment the writer counter | observed |
| 7.8 | Pump and dispatch | `MBX_CmdRingPump` `0x0822d99c`, `MBX_CmdDispatch` `0x082c22c8` | Try-lock `+0x4c` (busy: set a retry flag, retry up to seven times); for each ring while read is not write: an entry runs only if every input resource's completed-input count equals its ticket minus one and its writer snapshot matches, and every output's completed-input count equals its ticket minus one (else `0x14`, not ready); the handler `ctx+0x98[class][idx]` is called; 1 consumes the entry | observed |
| 7.9 | Render job | `MBX_SubmitCallback` `0x08299d58` | Ready when the job slot is idle and the target's list state is 3 (set at geometry done); if the state is 2 (exhaustion) and a growth buffer exists, resume (`+0x800` = 1, `+0x804` = 1). Executes: 3D clock on; `MBX_PatchParameterSeed` `0x082a1f04`; `state+0x144` = 1; job slot filled; `+0x6ec` = slot; for partially built lists OR `0x40000000` into every list entry; `MBX_WriteRegisterPairs` of the 20 render pairs (ending `+0x680` = 1). It normally runs from the interrupt handler (10.8) | observed; G-57 |
| 7.10 | Partial-render restart | `MBX_SubmitProcessCmds` `0x082a2124` | After exhaustion: mask events, write `+0x80c` = 0, `+0x808` = 1, wait (10 us steps, up to 100 ms) for event `0x10`, acknowledge, patch the pair for `+0x610` (tile pitch and flags) and `+0x674` (growth buffer address), OR `0x20000000` and `0x40000000` into every list entry and `0x80000000` into the last, link a new list record, write the pairs with `+0x608` replaced | observed (skeleton), inferred (purpose); the device behaviour of the trigger registers alone is in [chapter 8](08-control-registers.md), section 8.4: `+0x804` then `+0x808` raised `0x10` with no scene, so geometry done is the event this wait expects (G-61, G-62). The path was not run with a real exhaustion on the unit |
| 7.11 | Presentation | `MBX_FlipCallback` `0x08299c24`, `MBX_FlipThread` `0x082b0d3e` | Pushes `{window, frame}` into the 8-entry flip ring; the thread calls the window's vtable `+0x28` (`EGLWindow_DeliverFrame` `0x082d92c6`) and the display driver takes over (10.14) | observed; G-58 |

The register traffic of 7.1 to 7.9 (new context `0x100`, geometry registers, scene, end of scene `0x10`, render
pairs, `0x4c`) was run on the unit with the same register order and gave the status values of
[chapter 7](07-events-and-waits.md) (G-18, G-55). The OS-side ordering around it (rings, locks, clocks) was not
exercised.

## 10.8 Completion and interrupts

`MBX_IrqHandler` `0x083ac144` (ARM) is reached from interrupt 53 through `irq_dispatch_vic` `0x22006638` and the
trampoline `0x082a8070`, which walks the device records from `0x085514d0` (G-15). The interrupt-controller registers
are in [chapter 3](03-cpu-memory-map.md), section 3.5.

**Install** (observed; G-15). The OS keeps one table in SRAM (`osos mem:0x2200e914`): `+0x0` holds the VIC0 enable
register address (`0x38e00010`), `+0x4` the VIC1 enable register address (`0x38e01010`), and `+0x8 + 4 * n` the
handler of source n. The entry for 53 is at `mem:0x2200e9f0` and holds `0x082a8071`, the trampoline (`0x082a8070`;
the low bit marks Thumb code). `MBX_InstallIrq` (`osos mem:0x082a19ac`, reached from the device initialiser through
`0x08299ae4`) stores the device record at `mem:0x085514d0`, disables source 53 and clears its table entry, stores the
handler and enables source 53 with `0x00200000` to `0x38e01010`. The table is built once on first use: it disables
every source (`0xffffffff` to `0x38e00014` and `0x38e01014`), clears all 64 handlers and writes each source's own
number into its vector slot. The device initialiser then enables the core's own events: `+0x130` = `0x8775` (G-09,
G-17).

**Dispatch** (observed; G-15). The IRQ exception enters the OS IRQ entry (`osos mem:0x22004888`, ARM), then
`0x2200239c` and the dispatcher `0x22006638`. The dispatcher reads VIC0's status and only if it is zero VIC1's, reads
the vector register (`0x38e00f00` or `0x38e01f00`) to get the source number (here 53), calls the table entry, writes
`1 << (n - 32)` to the source-side clear word (`0x38e0200c`) and writes the end-of-interrupt value to the vector
register. The trampoline walks a linked list of device records and calls each record's callback at `+0x1c` with
`+0x20`; for the core, `+0x1c` is the ARM handler `0x083ac144` and `+0x20` the hardware-state record. The handler's
steps:

| # | Step | Action | Evidence |
|---|---|---|---|
| 8.1 | Entry | Get the device instance; save and clear the event enables (`+0x130 &= ~0xffff`, `MBX_EventsSave` `0x0829a54c`); poll `0x39400004` until it differs from 1, with no time limit ([chapter 3](03-cpu-memory-map.md), section 3.6: on the unit the poll falls through); `status = *0x3b00012c & saved` | observed; device (G-23, G-24) |
| 8.2 | Event `0x20` | `MBX_EventParamExhausted` `0x0829a21c`: acknowledge `0x20`; pump; if the job slot is idle, request a growth buffer (`state+0x98` = 1 if the target has none, `+0x3c` = 1) and set the target's list state to 2; if a render is running, set `state+0x38` = 1 (restart geometry after the render) | observed; G-22, G-61 |
| 8.3 | Event `0x400` | Acknowledge; `MBX_Event400` `0x0829a0b4` calls method 0 of a listener held by a lazily created singleton (`0x0825bd90`). On the unit the source of `0x400` is the seven-word tail written through window B ([chapter 7](07-events-and-waits.md), section 7.2), so the listener is a command-stream completion callback (inferred) | observed; device (G-19, G-22, G-43) |
| 8.4 | Event `0x10` | Acknowledge. If `state+0x88` is set (a dummy flush): `+0x2c` = 1, `+0x88` = 0. Else `MBX_GeometryDone` `0x0829a1b8`: OR `0x20000000` into the first word of every list entry, `+0x2c` = 1, list state 3, pump the command rings, which writes the render job's 20 register pairs from interrupt context | observed; device (`0x10`); G-57 |
| 8.5 | Events `0x4` and `0x40` | `0x4`: acknowledge `0xc`, `state+0x80` = 1; `0x40`: acknowledge `0x40`, `state+0x84` = 1. When both flags are set: clear both and call `MBX_RenderDone` `0x0829a0c0` | observed; device (`0x4c`); G-200 |
| 8.6 | `MBX_RenderDone` | If the job slot is idle return; `+0x144` = 1; for a normal job clear the list state, release the owner slot, increment the completed-output count of the job's resources, restart geometry if `state+0x38` (`+0x800` = 1, `+0x804` = 1), call the completion callback `MBX_CmdCompletion` `0x082bb49c` (increments the command's input and output counts, frees the command slot, pumps); for a resume job write `+0x85c` = `state+0xec`, `+0x800` = 1, `+0x804` = 1; then, under lock `+0xb4`, turn the 3D clock off if `+0x2c != 0`; `state+0x30` = 1; job slot idle | observed; G-59 |
| 8.7 | Events `0x100`, `0x200`, `0x1` | `0x100`: acknowledge, `state+0x44` = 1. `0x200`: acknowledge, `state+0x48` = 1; no reader found. `0x1`: acknowledge, `MBX_CmdRingPump` and its retry if `+0xb0` is set; the OS raises it by a CPU store (7.6, 8.9). Bit `0x8000` has no handler. The device sources of these bits are in [chapter 7](07-events-and-waits.md), section 7.2 | observed; device (G-20, G-21, G-22, G-201) |
| 8.8 | Exit | Restore the event enables (`MBX_EventsRestore` `0x0829a3a8`) | observed |
| 8.9 | Waiters | `MBX_WaitCounterUs` `0x0821ca4c` and `os_poll_reg_timeout` `0x082464be` busy-wait in 50 us steps (a total of `0x7a120` timer counts, 0.5 s) on flags the interrupt sets: `+0x2c` (geometry done), `+0x44` (context), `+0x84` (event `0x40`), the list-state words; several also store 1 to the status register to kick the pump. The flush-thread callers wait on a semaphore | observed; G-60, G-201 |

The path from geometry done to render start runs inside the interrupt handler: it marks the lists, pumps the ring,
and the ring's dispatch calls the submit callback that writes the render pairs; a completion callback then retires
the command and its resources (G-57). Because the line follows status AND enable, the handler's first action (8.1,
clearing the enable bits) drops the line ([chapter 7](07-events-and-waits.md), section 7.5; G-16).

## 10.9 Errors, timeouts and recovery

| # | Case | Behaviour | Evidence |
|---|---|---|---|
| 9.1 | Time limits | Almost every wait is 0.5 s (`0x7a120`): context-slot acquire (returns 1), new context (code 1 or the wait result), context load (`0xd`), store (ignored), drain and idle waits (`0xd`), the dummy-flush wait (`0xd`, retried up to 100 times by `0x082d5940`), power callbacks (non-zero: the request stays pending at global `+0x30`), target destroy (2 x 0.5 s), partial-render wait (100 ms). `MBX_EndFrameFlush` and `MBX_AcquireForEndFrame` turn any failure into a panic (`os_panic` `0x081940f0`, which does not return) | observed; G-60 |
| 9.2 | Waits with no limit | `MBX_ReserveFifoA` (FIFO space), the two waits in `MBX_BufMgrProgramRegs`, the spin on status bit `0x40` in `MBX_ProgramParameterMemory`, the `0x39400004` poll in the interrupt handler | observed; G-48, G-60 |
| 9.3 | Hang recovery | None specific to the GPU: no timer-based hang detector and no reset on a timeout. The core is reset in three places: `MBX_DeviceInit` with its own inline loop of 16 cycles (it does not call the helper), and the helper `MBX_Reset` `0x08242064`, which is called only from `MBX_PowerAfter` (1 cycle, resume from state 3) and the target-destroy path (16 cycles of mask 1) | observed (complete cross-references of the helper); G-14, G-60 |
| 9.4 | Parameter-memory exhaustion | Event `0x20` (8.2) and service `0x1b` (`0x082d6af8`): allocate a growth list buffer from texture memory (size from the tile counts, times 8 when `target+0x58` bit 3), fill with ones, mark `target+0x90` = 1; the submit callback resumes (7.9, 7.10) as a partial render of the lists already built, then continues geometry. The parameter memory itself is fixed at creation (default 512 KiB, cap 8 MiB); no growth of it was found. No device test produced the event ([chapter 15](15-device-findings.md), section 15.1.2) | observed (flow), inferred ("partial render"), device (event not seen); G-37, G-61, G-66 |
| 9.5 | Allocation failure | Heap allocation panics when every heap fails; the device-page counter above `0xbfffff` and any sentinel mismatch panic; GPU memory and pool failures return codes (`MBX_AllocateGpuMemory` returns 5). Texture allocation tries `MBX_AllocTextureMemory`, then reclaims the oldest unused texture (`0x081f2254`) and retries, then waits for idle (`0x082df5c0`), reclaims and retries; the last failure is a GL error, and a panic only if the target's geometry is open | observed; G-63 |
| 9.6 | Lost context | After a resume from state 3 every target's context backing is zeroed and `+0x4c` = 1. `MBX_ReserveFifoA` then returns `0x11` and the stream routine drops the words. At the next frame start `MBX_AcquireForEndFrame` sets a restart flag and `MBX_EndFrameFlush` re-sends everything (7.2). If the geometry was open the sequence ends in a panic | observed; G-48 |
| 9.7 | Software status write | After the `+0x85c` read-modify-write, if `state+0x154` is set it is cleared and `0x20` is stored to the status register (a software re-raise of the exhausted event); the setter of `+0x154` was not found | observed (write), inferred |
| 9.8 | Recovery on the unit | The OS has no recovery path. On the unit the 16 reset cycles plus `+0x85c` = `0x80` recovered a stalled vertex processor, the OS's own initial reset sequence; the trials are in [chapter 15](15-device-findings.md), section 15.1.2, and the parameter-memory runs (event `0x20` and the stopped stream in the paced runs, the unit freeze at 3 and 5 pages unpaced) in the same section | device; G-26, G-54, G-65, G-66, G-142 |

Open (GPU-Q36): what the hardware does when a wait without a limit never ends (a stalled vertex processor leaves
geometry done unseen); the OS has no path for it other than the panic of the 0.5 s waits.

## 10.10 Buffer and texture management

| # | Step | Routine (`osos mem:`) | Action | Evidence |
|---|---|---|---|---|
| 10.1 | GPU memory | `MBX_AllocateGpuMemory` `0x081ed230`, `MBX_GpuMemBlockAlloc` `0x082ead5e`, `0x082e7730`, `MBX_GpuHeap_AllocBlock` `0x082f513a` | Returns separate CPU, device and handle values. Blocks come from boundary-tag free lists; a shortage imports a page-aligned chunk (pool callback "BMImport" `0x082a809d`): physical = CPU address with bit 31 cleared, device address from `MBX_AddrToDevice` `0x082cb9a0`, rejected when `device + size > 0x2000000` | observed; G-38 |
| 10.2 | Device addresses | `0x08294b34`, `MBX_AddrToDevice` `0x082cb9a0` | The device-page counter only grows (`+0x1000` per page, panic above `0xbfffff`, 12 MiB); unmapping clears entries without lowering it (inferred). This mapping-path limit is separate from the allocator's rejection of a range ending above `0x2000000` (the 32 MiB device space, 10.1 and G-38); how the two relate is open. `MBX_AddrToDevice` requires `0x08000000 <= address < 0x0c000000`, takes the reverse-table entry for the page and cross-checks it against the level-2 table (mismatch: panic) | observed; G-30, G-38 |
| 10.3 | Arenas | services record `+0x7c`, `+0x88` | "Param Memory" and "Texture Memory". Texture allocations use service 3 (`0x082f00da`: a `0x30`-byte record with CPU pointer and device address) with flags `0x82` and alignment `0x80`; auxiliary target buffers use flags `0x84`, alignment 4 | observed; inferred (which pool each flag selects) |
| 10.4 | Texture build | `GLES_ValidateTexEnv` `0x082c1648`, `GLES_TexBuildDevice` `0x082cf230` | Per active unit: stride mode when `tex+0x2c` = 1 and a size is not a power of two; allocate (`GLES_TexAllocDevice` `0x082d4748`, sizes from `0x08244028` and the PVRTC counter `0x08243fdc`); word 0 = format, size bits and mip field, word 1 = device address >> 7 (or `(stride >> 4) << 18`); per level `GLES_TexUploadLevel` `0x082d5e58` with the Morton conversion `0x082e0a02`, `0x082e0b7c`, `0x082e0c2e`; the CPU copy is freed unless client storage is used | observed; G-86 |
| 10.5 | Lifetime | `0x0820819e`, `GLES_TexInFlight` `0x0820ade8`, `GLES_TexDeferFree` `0x0820ad80`, `GLES_TexReleaseDeferred` `0x0822d81e` | Each level keeps a linear CPU copy that is converted on first use into the device image in the "Texture Memory" arena (128-byte aligned; device address from the allocation record `+8`). Texture memory is managed with an LRU, deferral of in-flight textures and reclaim on failure: a least-recently-used list; a texture used within the last two frame counts is in flight; rebuilding one queues the old device block on an age list; the queue is freed (service 4) and the frame counter advances in `MBX_BeginTargetGeometry` and `VGP_EndTargetGeometry` | observed; G-63 |
| 10.6 | Frame buffers | `EGL_CreateDisplayBufferPool` `0x083344c0`, `DispMgr_CreateFramePool` `0x08212e0e`, `FrameBuf_Alloc` `0x0832e808` | Pixel pages come from the GKPrivate heap and are registered in the GPU MMU (`FramePoolSlot_RegisterGKHeap`); the frame's resource is the input of the flip command | observed; G-123 |
| 10.7 | Cache maintenance | `os_dcache_flush_range` `0x0818e732` | Ranges of `0x200` bytes or more use a whole-cache operation, shorter ranges a per-line clean-and-invalidate. `MBX_SvcHeapAlloc` `0x0823e858` flushes a new block and returns the uncached alias (bit 31 set) unless flag bit 0 is set; the level-2 tables are cleaned after mapping and unmapping; the frame buffer after allocation. No invalidate occurs in the render-complete path | observed (calls), inferred (policy); G-38, G-63 |
| 10.8 | Synchronisation | `MBX_ResourceCreateDefault` `0x0825b44c` | A sync record has reader-ticket (`+8`), completed-input (`+0xc`), completed-output (`+0x10`) and writer-ticket (`+0x14`) counters and an id (`+0x20`). Client resource nodes (`0x0822d8dc`) are reference counted and released through a callback; `MBX_ClientRefAcquire` `0x0828aa30` releases seven resource classes when the last client goes | observed |
| 10.9 | Release after render | `MBX_RenderDone`, last parameter-memory release `0x082eaa34` | Completed-output counts advance at render done; the last release of parameter memory turns the clock on, sends a dummy flush (window C = 1, window A = `0xf0000000`, `+0x800` = 1), waits for geometry done, releases, frees and turns the clock off | observed |

## 10.11 Power-down and between frames

| # | Case | Behaviour | Evidence |
|---|---|---|---|
| 11.1 | `eglTerminate` | `EGL_TerminateDisplay` `0x082748b0` destroys surfaces (`0x081e25e4`), contexts (`0x081f0d18`, hook `0x082bab06`: default textures, state buffers, the context record) and, when nothing remains, `EGL_DisplayDisconnect` `0x081e92ce`: free client buffers, `state+0x198` = 0, service `0x21` (release client resources and ring locks), restore the attribute record. No clock, interrupt or register write and no power-state request | observed; G-64 |
| 11.2 | Surface destroy | hook `0x082bab40`: `MBX_TargetReleaseAll` `0x081f4160`, `0x082d5940` (dummy flush, `+0x834` = 1 from literal `0x082d5a40`, wait for the target flags, mark the context lost), service `0x1a`, ring destroy | observed; G-19 |
| 11.3 | Device destroy | `MBX_DeviceDestroy` `0x082904c8`: flip and flush threads, command handlers, power callbacks, events off, buffer manager, disable IRQ 53 (the routine named for turning the clock off, `0x08299b06`, calls `0x082a19e0` and does not touch the clock gates), `+0x80` = reset value, release rings and locks, unmap, free. Reached only when services initialisation fails | observed; G-64 |
| 11.4 | Between frames | The 3D clock is off after every render completion (8.6); core and bus clocks stay on while an EGL display is connected and are gated by the power-state changes of 10.2. Device: with the three gates closed together for 0 us, 1 ms, 10 ms and 1 s and reopened, the identity, the MMU control (`0x01010001`), `+0x85c` (`0x001400e1`) and `+0x130` read as before and the first frame after each drew exactly as the frame before; a variant that repeated the reset, MMU and parameter set-up after the 1 ms closure drew the same. No register was accessed while the gates were closed | observed; device (G-05, G-59) |
| 11.5 | System sleep | No call from a system power or sleep path into the driver was found (callers of service `0x13` are the four GL-view power methods and the retry in `MBX_KickAndRelease`) | observed (bounded) |

## 10.12 Target memory, seed and register plan

The per-target allocation (`osos mem:0x082df608`: context, slot word, auxiliary storage, two tile lists) and the
tile-list entry format are in [chapter 4](04-fifos-and-memory-maps.md), section 4.7.2; the parameter-memory
allocation (`0x082d843c`) in section 4.5.1; the seed and its patch before each render (`0x082e9898`, `0x082a1f04`,
control values from GL context `+0x128`, `+0x12c`) in section 4.5.2 (G-36, G-37, G-38, G-40). The twenty render
pairs built by `0x081e35e0` for the no-anti-aliasing, no-depth-buffer branch, with the caller `0x082c1a88` supplying
the list (`+0x608`), the background colour (`+0x63c`) and the depth clear (`+0x6dc`), are in
[chapter 8](08-control-registers.md), section 8.8 (G-55, G-70).

## 10.13 Primitive headers and job order

The header emitters (`osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`, `0x081c66a0`), the input
layout word (`0x081ffa68`), the clip rectangle (`0x081daef2`) and the window-C markers (`0x081e2706`, callers
`0x0820a13c`, `0x0821a3d6`) are described in [chapter 4](04-fifos-and-memory-maps.md), section 4.4, and
[chapter 9](09-renderer.md), section 9.5 (G-46, G-47, G-79). The OS performs one frame in the order of
[chapter 2](02-architecture.md), section 2.1, with the render pairs written from the interrupt handler (10.7, 10.8;
G-55, G-57).

## 10.14 Presentation path

A GL frame is not copied. The core renders into one frame of a two-frame pool and the display controller (CLCD,
`0x38900000`) is pointed at that same buffer (G-122). Steps, all observed:

1. `EGL_SwapBuffers` (`osos mem:0x08332768`) calls `GLES_SwapFlush` (`0x0831a7fc`), `GL_QueueFlushRequest`
   (`0x081a12f0`) and `MBXFlushQueue_PushSwap` (`0x082eb8d4`): a swap request goes to the flush thread's queue and the
   call waits until the thread has run it. The thread ends the scene (`VGP_EndTargetGeometry` `0x082b46b8`); the
   render job was created when the frame's geometry was opened (`0x082c1a88`) and its register pairs are written from
   the interrupt handler after geometry done (G-57).
2. `EGL_SwapBuffers` then calls the window's vtable `+0x18`, `EGLWindow_PostFrame` (`0x082ebb7c`), which calls
   `MBX_SubmitFlipCommand` (`0x0823b02a`): command `{0x10, state, window, frame}`, handler index 2, in the same ring as
   the render job and with the frame's resource as an input, so it runs only after the render has finished with that
   frame.
3. `MBX_CmdDispatch` runs `MBX_FlipCallback`, which pushes `{window, frame}` into the flip ring (`MBX_FlipRingPush`
   `0x082a4314`).
4. `MBXFlipHandlerThread` (worker `0x082b0d3e`, eight-entry ring of two-word records) calls the window's vtable `+0x28`
   (vtable `0x085019ac`, entry `0x082d92c7`): `EGLWindow_DeliverFrame` (`0x082d92c6`) hands the frame to the window's
   display sink and releases its own reference.
5. The sink: `DispNative_PresentFrame` (`0x0833a098`), `DispMgr_PresentFrame` (`0x08258908`), then the CLCD driver's
   `DispClcd_PresentFrame` (`0x082917a4`, vtable `+0x54`; the layer is switched on through `+0x24`). The frame becomes
   the layer's pending frame; a newer one before the next update replaces it and the older is released.
6. `DispClcd_ProgramRegs` (`0x081f0e40`) is the first hardware write:

| Register | Value |
|---|---|
| `0x38900024` (layer 0), `0x38900044` (layer 1) | frame address & `0x7fffffff` (the frame object's own buffer) |
| `0x38900004` | `\|= 0x10` (layer 0) or `0x20` (layer 1) to enable; cleared when the layer is hidden |
| `0x38900020`, `0x38900040` | layer control: format, rotation, direction (when the layer is dirty) |
| `0x38900028`, `0x38900048` | pitch |
| `0x38900030`, `0x38900050` | width << 16 \| height |
| `0x38900034`, `0x38900054` | x << 16 \| y |

7. The CLCD interrupt (VIC source 14) callback `DispClcd_IrqBody` (`0x0829cd02`) starts at most one panel update per
   10 ms and none while `0x3830008c & 3` is non-zero: `LcdPanel_BeginGram` (`0x082ae27c`) writes `0x38300080` = 1,
   sends the panel window commands, then `0x38300080` = 0 (G-123).
8. `DispClcd_ReleaseTask` (`0x08291960`) makes the pending frame the shown frame and returns the previously shown frame
   to the pool.

The exact display ownership that the flip method hands over is open.

**Buffers.** `EGL_CreateDisplayBufferPool` (`0x083344c0`, at `eglInitialize`) and `DispMgr_CreateFramePool`
(`0x08212e0e`) create two frames (three for one configuration value), each a `FrameBuf_Ctor` (`0x0832e900`) object whose
pixels come from the "GKPrivate" heap (`0x320060` bytes, page aligned) and are registered in the MMU level-2 tables. The CPU
address is stored with bit 31 set (the uncached alias); the CLCD gets it without bit 31; the core gets the device
address from `MBX_AddrToDevice` (`0x082cb9a0`). Acquiring a frame blocks while both are in use; `EGL_SwapBuffers` has no
vertical-sync wait. The window format comes from the frame's pixel enum: 8 gives code 1 (2 bytes per pixel, the display
default), 9 or 10 give `0x14`; code `0x13` is never produced for a window (G-70, G-123).

**Which layer.** Every GL view is created through one routine (`0x0827c700`, the only caller of
`eglCreateWindowSurface`) from a descriptor holding the pixel enum, size, position, display type (`+0x24`), layer group
(`+0x25`) and frame count (`+0x27` = 5 gives three frames). The views that own a frame pool all use type 1, group 1,
that is CLCD layer 1 (`0x38900040..0x38900054`, enable bit `0x20`), RGB565, 376 x 240 landscape: Cover Flow
(`0x080b59b4`, three frames) and two 376 x 240 two-frame views (`0x0812e558`, reached from the Photos code, and
`0x08111574`). Views with enum 9, the camera's 640 x 480 view and the UI layer renderer create no pool of their own
(G-124). Layer 1's control word for these frames is `0x00e00480` (bits 23 and 22 rotation and direction, bits 15:8 = 4
for RGB565, low byte `0x80`); the meaning of the low byte is not shown by the code (open).

The core and the display meet at one buffer: the frame address in render register `+0x65c` (device address) and in CLCD
`0x38900024`/`0x38900044` (physical address) are the same memory (G-122). The OS never invalidates the frame buffer in
the data cache after the core writes it (G-63).

## 10.15 The OpenGL ES interface

The software reports OpenGL ES-CM 1.1, "PowerVR MBXLite with VGPLite" and "Imagination Technologies". The values are
connected to code: the query wrapper at `osos mem:0x0801894c` reads the pointer table at `0x08431d14`, whose entries
reference the strings at `0x0853c500`, `0x0853c4e3` and `0x0853c4d2` (observed; G-01). They identify the firmware
library's advertised target, not conformance or the silicon's measured capabilities.

### 10.15.1 Context and queries

The wrapper receives an explicit context argument before the selector and resolves it with `osos mem:0x0819fb1c`
(observed; G-125):

| Selector | Behaviour |
|---|---|
| `0x1f00` | returns the vendor string |
| `0x1f01` | returns the renderer string |
| `0x1f02` | returns the version string |
| `0x1f03` | returns context field `+0x1524` (the per-context extension string) |
| other values except -1 | records error `0x500` through `0x0819fddc`, returns null |
| -1 | returns a separate literal pointer; private behaviour not decoded (open) |

An unresolved context returns null. The -1 case and the explicit handle are reasons not to assume a standard exported
GL ABI (inferred; G-125). The module-name strings `OpenGLES` and `OpenGLES_extras` occur at `osos mem:0x086c3a90` and
`0x086c3d7c`; their registration ABI is open.

### 10.15.2 Extension resolver

`osos mem:0x082bab98` compares function-name strings and returns adjacent function-pointer literals (observed; G-126).
The addresses below are even execution addresses; every literal selects Thumb code. They are recovered entry points,
not declarations of a verified callable ABI. Unmatched names go to `osos mem:0x082c343c`, so the table is not an
exhaustive export list; the presence of vertex-program entries does not imply a programmable fragment pipeline.

| Group | Names and entries (`osos mem:`) |
|---|---|
| Vertex attributes | `glVertexAttrib4fARB` `0x082cc354`, `glVertexAttrib4xIMG` `0x082cc386`, `glVertexAttribPointerARB` `0x082cc3b8`, `glEnableVertexAttribArrayARB` `0x082cc11c`, `glDisableVertexAttribArrayARB` `0x082cbfb4` |
| Program parameters | `glProgramEnvParameter4fARB` `0x082cc1a8`, `...4fvARB` `0x082cc1e0`, `glProgramLocalParameter4fARB` `0x082cc268`, `...4fvARB` `0x082cc2a0`, `glProgramLocalParameter4xIMG` `0x082cc2c8`, `...4xvIMG` `0x082cc300`, `glProgramEnvParameter4xIMG` `0x082cc208`, `...4xvIMG` `0x082cc240` |
| Programs | `glProgramStringARB` `0x082cc328`, `glBindProgramARB` `0x082cbf4c`, `glDeleteProgramsARB` `0x082cbf90`, `glGenProgramsARB` `0x082cc13c` |
| Matrix palette | `glCurrentPaletteMatrixOES` `0x082cbf70`, `glLoadPaletteFromModelViewMatrixOES` `0x082cc160`, `glMatrixIndexPointerOES` `0x082cc17c`, `glWeightPointerOES` `0x082cc3f0` |
| Draw texture | `glDrawTexsOES` `0x082cc078`, `glDrawTexiOES` `0x082cc026`, `glDrawTexfOES` `0x082cbfd4`, `glDrawTexxOES` `0x082cc0ca`, `glDrawTexsvOES` `0x082cc0aa`, `glDrawTexivOES` `0x082cc058`, `glDrawTexfvOES` `0x082cc006`, `glDrawTexxvOES` `0x082cc0fc` |
| Point size | `glPointSizePointerOES` `0x08324094` |

The program-string dispatch was followed through its vtable to a compiled-binary loader accepting format `0x8c0b` (5.5;
G-99). No compiler for text vertex programs and no complete metadata binding is established.

### 10.15.3 Candidate extension strings

The region `osos mem:0x0853c519..0x0853c730` holds names for texture environment DOT3 and combine, BGRA8888, PVRTC,
paletted textures, draw texture, point sprites, matrix palettes, texture streams, vertex programs, single precision,
enhanced fixed function, user clip planes, byte coordinates, multi-draw arrays, read formats, matrix queries, fixed
point and point-size arrays (observed; G-126). They are candidate strings only: the query uses a per-context assembled
string, so the inventory does not show which extensions a context advertises or which paths work. The
`EGL_IMG_power_management` string at `osos mem:0x0800f768` also needs call-path evidence before an EGL capability is
claimed (open).

### 10.15.4 GL codes against the device results

The device results that map the state-word fields, the primitive headers, the viewport block, the texture formats and
the wrap codes to their GL meanings are in [chapter 9](09-renderer.md) (G-49, G-51, G-78, G-79, G-80, G-82, G-86,
G-87, G-90, G-127). Blend-factor and logic-op codes against a destination are not established (G-83).

## 10.16 Built-in programs and compiled containers

The OS never loads a vertex program from storage: it carries the 54 built-in programs (468 instructions) whose
descriptor and range-word tables are at `osos mem:0x0843ec94` and `0x0843eb54`, with the program data from
`0x0843f068` (G-92, observed, all 75 table entries). Their encoding, stages, selection and constant map are in
[chapter 5](05-instruction-encoding.md) (G-93, G-95, G-96, G-98, G-100); selection and upload are 10.5 above.
Compiled containers (magic `VGP `) are reachable only through `glProgramStringARB` (`osos mem:0x082cc328`,
`0x08335ffc`); no compiled program exists in any image of the unit (bounded search over all images and the resource
volume; G-99).

### 10.16.1 Compiled container format

Compiled programs reach the loader through `glProgramStringARB`: the resolver target `osos mem:0x082cc328` dispatches
through the object table installed by the constructor at `0x08333418` (table `0x08534ec0`, entry `0x08535164` = Thumb
pointer `0x08335ffd`); the implementation at `0x08335ffc` accepts target `0x8620` and format `0x8c0b` and parses a
compiled binary, not an assembly string (observed, G-99). The current program is at context `+0x14a4`; allocation
(`0x08244f3a`) creates a zeroed `0x288`-byte program object and binding (`0x0824a5f8`) updates that pointer. The
loader's program-object fields: `+008` success flag, `+040`/`+044` allocated instruction bytes and count, `+1e4..+220`
sixteen words later uploaded with a slot mask, `+228` flags copied from the post-instruction descriptor, `+234`/`+238`
first output-table indices carrying identifiers 1 and 2, `+23c`, `+240`, `+244` identifiers 3, 4, 5 when flag bit 6 is
set, `+248` identifier 6 when flag bit 9 is set, `+270` metadata-record count (observed, G-99). The full names of the
identifiers are unproven; the output-selection routine `0x08209f38` consumes the indices (G-98).

Offsets below refer to the normalised binary. N is the instruction count and T = `0x50 + 8*N`.

| Offset | Size | Content |
|---|---:|---|
| `00` | 4 | bytes `VGP ` |
| `04`, `05` | 1 each | both must equal 1 (version `0x0101`; interpretation inferred) |
| `06..07`, `0c..0f` | 2, 4 | not interpreted by this path |
| `08` | 4 | instruction count; at most 256 accepted |
| `10` | 64 | sixteen range words, one per stage |
| `50` | 8*N | instruction pairs, copied without decoding |
| T+00 | 4 | flags: low nibble must be nonzero; upper 16 bits must not equal 1 |
| T+04 | 4 | not interpreted in the decoded header path |
| T+08 | 64 | sixteen output identifiers, indexed by stage |
| T+48 | 4 | metadata-record count R |
| T+4c | 28*R | seven-word metadata records |

All rows are observed (G-99). The first four bytes specify a byte-lane permutation: the loader locates `V`, `G`, `P`
and space and applies the same rearrangement to every four-byte group. All 24 permutations reproduce the same
instruction and slot payloads (executed); the original rewrites the caller's buffer for a non-native order (G-99). The
original does not check the supplied length before its reads, and accepts N = 0, after which its upload constructs
`0xffffffff` as the instruction header (observed, G-99).

The output identifiers per stage: 1 the 2-D pass-through, 2 the 3-D draw, 3, 4, 5 fog (linear, exp, exp2, chosen by
GL context `+0x32c`), 6 point size. The records are typed by the first byte: 2..7 bind the position, normal, colour,
texture coordinate n and generic attribute n inputs; 10..60 bind GL state to constant registers; 61, 62 and 63 are
environment parameters, local parameters and literal vectors (observed). Inputs `v0`..`v7` are free for compiled
programs; the input layout word is built from the position, colour and texture-coordinate records. Open: the GL
meaning of record types 20..31 and the full record semantics. No compiled program exists in any image or in the
resource volume, searched for the magic in any byte order and for instruction tables (bounded), so the 54 built-in
built-in programs are all the VGP code there is (observed, G-99). Neither header acceptance nor an upload alone configures the
vertex input/output path or shows that the instruction words execute; the container loader and the packet builders were
not run on the unit.

## 10.17 Routine map

All entries are `osos mem:` execution addresses (even; Thumb entry needs bit 0 set; the main interrupt handler is ARM
code).

| Address | Recovered role | Evidence |
|---|---|---|
| `0801894c` | context-aware string query | observed |
| `082bab98` | first extension function resolver | observed |
| `082859b8` | graphics services initialisation | observed |
| `0828ac00` | device callback registration | observed |
| `082900fc` | hardware device initialisation | observed |
| `082904c8`, `082905e4` | device destruction callback, additional device callback | entry identified, not fully interpreted |
| `08299ff4` | identity probe | observed, executed |
| `082085b4` | all graphics clocks on | observed |
| `0824d862` | graphics clock power state | observed |
| `082561ec` | engine clock selection | observed |
| `08250890` | bus clock control | observed |
| `220002f4` | shared clock gate setter | observed |
| `08242064` | reset helper | observed, executed |
| `0823ab0e`, `0823ab2c` | event enable and disable | observed, executed |
| `082482e2` | ordered register-pair writer | observed, executed |
| `082d843c` | parameter-memory allocation and reference count | observed, partial |
| `082df920` | parameter page set-up | observed, executed |
| `082d7f18` | render-target creation (size limits, anti-aliasing doubling) | observed |
| `082e072c`, `082ea7a2` | render-target tile grid and macro-tile size | observed, executed |
| `082e0898` | parameter seed | observed, executed |
| `081ccfb8` | acquire one of two hardware slots | observed |
| `081c78e4`, `082f0744` | paired context transfers | observed, executed writes (synchronisation stubbed); direction naming inferred |
| `081cd060` | new-context path | observed |
| `08299b10` | window B submission callback and room check | observed |
| `082a2044` | fixed-destination FIFO writer | observed, executed |
| `082a19ac` | install IRQ 53 | observed |
| `082a8070` | device IRQ trampoline | observed |
| `083ac144` | main IRQ handler (ARM) | observed |
| `08299d58` | render submission and dependency callback | observed, partial |
| `082c1a88` | prepare state and start the render path (colour layout and six-pair interpretation partly known, G-55) | observed, partial |
| `082a1f04` | patch render descriptor | observed, partial |
| `0829a280`, `0829a3c8` | before and after power transition callbacks | observed, partial |
| `082a2ce0`, `082aed8e` | flush-thread constructor and worker | observed; worker switch incomplete |
| `082a4334`, `082b0d3e` | flip-thread constructor and worker | observed |
| `2200241e`, `220023c6` | counter delay and elapsed comparison | observed, executed against a synthetic counter |

| Address | Data anchor |
|---|---|
| `08431d14` | vendor, renderer and version pointer table |
| `0853c4d2`, `0853c4e3`, `0853c500` | version, renderer and vendor strings |
| `0853c519..0853c730` | candidate GL extension strings |
| `082bad84..082bb0c0` | thirty extension names and adjacent target literals |
| `08551d20..08551d67` | clock records for OS ids `0x3c`, `0x3d`, `0x3e` |
| `084526cc` | seven-word window B tail |
| `082e08e4..082e08ef` | three seed literal words |
| `0829049c..082904c7` | initialisation literal pool (window B base, event mask, callback entries) |
| `083ac338` | pointer to the interrupt-polled word `0x39400004` |

The routines above were analysed; no absence claim is made outside this set. The GPU address translation helper `0x081ed230` is not
fully reconstructed (G-38). Complete EGL public dispatch, all core GL calls, advertised extensions and feature limits
are not established (GPU-Q questions in [chapter 16](16-open-questions.md)).
