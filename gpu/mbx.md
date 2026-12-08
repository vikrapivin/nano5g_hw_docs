# MBX Lite: the complete hardware path

The nano 5G (S5L8730) contains an Imagination Technologies PowerVR **MBX Lite**
3-D core. The iPod OS identifies its graphics stack as "OpenGL ES-CM 1.1",
renderer "PowerVR MBXLite with VGPLite", vendor "Imagination Technologies".
This page describes the MBX side completely in one place: physical addresses,
clocks, the interrupt and how it is installed, every register the iPod OS
touches, the memory the core needs, the bring-up sequence, one frame as
register traffic, the queue and worker threads, and the address of every
routine and data item in the image. It does not describe the vertex processor
(VGP Lite) except where the two share a channel.

## Contents

1. [How the MBX works](#1-how-the-mbx-works)
2. [Image, addresses and file offsets](#2-image-addresses-and-file-offsets)
3. [Where every name is](#3-where-every-name-is)
4. [Physical address map](#4-physical-address-map)
5. [Clocks](#5-clocks)
6. [The interrupt: what is installed and how](#6-the-interrupt-what-is-installed-and-how)
7. [Device registration](#7-device-registration)
8. [Register map](#8-register-map)
9. [Event bits and the interrupt handler](#9-event-bits-and-the-interrupt-handler)
10. [Bring-up sequence](#10-bring-up-sequence)
11. [Memory the core needs](#11-memory-the-core-needs)
12. [One frame as register traffic](#12-one-frame-as-register-traffic)
13. [Scene words in window A](#13-scene-words-in-window-a)
13a. [Textures](#13a-textures)
13b. [Drawing state on the device](#13b-drawing-state-on-the-device)
14. [Command queue and worker threads](#14-command-queue-and-worker-threads)
15. [Presentation: from the swap to the panel](#15-presentation-from-the-swap-to-the-panel)
16. [Unknowns](#16-unknowns)
17. [Finding ledger](#17-finding-ledger)

Evidence words: **observed** = read from the image (code or data);
**executed** = the original instructions executed with
controlled inputs (dynamic analysis); **inferred** = an interpretation of observed facts; **device test** =
a measurement on one unit (core type 2). A statement is a device measurement only where it says so.

## 1. How the MBX works

The MBX is a fixed-function, tile-based deferred renderer. It contains no
processor of its own and loads no firmware or microcode; the CPU drives it
entirely through registers and three write-only FIFO windows. A frame is made
in two phases:

1. **Geometry (tile accelerator).** The CPU streams primitive headers and
   vertex words into FIFO window A. The tile accelerator works out which screen
   tiles (8 × 16 pixels) every triangle touches and appends the triangle to a
   list per tile. These lists live in ordinary SDRAM, in an area called
   *parameter memory*. When the scene is finished it raises a "geometry done"
   event.
2. **Render.** The CPU writes about twenty render registers (list address,
   background colour, pixel format, frame-buffer address, depth clear) and the
   renderer walks the tiles one at a time. For each tile it draws only the
   triangles on that tile's list into a small on-chip buffer, then writes the
   finished tile to the frame buffer in SDRAM. When all tiles are written it
   raises the two "render done" events.

The core keeps its geometry state in a *context*. It has two hardware context
slots, and can save a context to SDRAM and load it back, so two scenes can take
turns.

The CPU learns that a phase finished from status bits in a register. It can
poll that register, or let the core raise an interrupt; the iPod OS uses the
interrupt (section 6).

On this chip the vertex processor (VGP Lite) sits in front of the tile
accelerator and is fed through the same window A. Whether window A can carry
already-transformed vertices that bypass the VGP Lite is not established.

## 2. Image, addresses and file offsets

All addresses are from iPod OS 1.0.2, build 34A20020, called OSOS on this page.
File offsets are offsets in the decrypted OSOS image (IMG1 "8730": a 0x600-byte
header, the body at file offset 0x600). At start-up the iPod OS copies its body to three places:

| Body range | Runs at |
|---|---|
| body `0x0`–`0xe27b` | `0x22000000` (SRAM) |
| body `0xe27c`–`0x2e27b` | `0x22030000` (SRAM) |
| body `0x2e27c`– end | `0x08000000` (SDRAM) |

So a run-time address converts to a file offset like this:

- `mem 0x08xxxxxx`: `file = mem − 0x08000000 + 0x2e87c`
- `mem 0x22000000`–`0x2200e27b`: `file = mem − 0x22000000 + 0x600`

Example: `MBX_DeviceInit` runs at `mem:0x082900fc`, which is
`file+0x2be978`; the bytes there are `f0 b5 06 46 8d b0 e5 48`
(`push {r4-r7,lr}`). The names on this page (`MBX_DeviceInit` and so on) are
descriptive labels for unnamed routines, not symbols from the image. Code is
Thumb unless marked ARM.

## 3. Where every name is

Every routine and data name used on this page. `mem` is the run-time address, `file` the offset in the decrypted OSOS image (section 2). Names were given during analysis; the image has no symbols.

### Set-up, clocks and identity

| Ghidra name | mem | file | What it does |
|---|---|---|---|
| `MBX_ServicesInit` | `0x082859b8` | `0x2b4234` | graphics services, parameter/texture pools |
| `MBX_RegisterDevice` | `0x0828ac00` | `0x2b947c` | fills the device record (section 7) |
| `MBX_DeviceInit` | `0x082900fc` | `0x2be978` | whole bring-up (section 10) |
| `MBX_DeviceDestroy` | `0x082904c8` | `0x2bed44` | device teardown callback |
| `MBX_DeviceCallback` | `0x082905e4` | `0x2bee60` | device callback |
| `MBX_ReadIdentity` | `0x08299ff4` | `0x2c8870` | identity forms, core type |
| `MBX_ClocksOn` | `0x082085b4` | `0x236e30` | clocks on: 3D, core, bus |
| `MBX_PowerClocks` | `0x0824d862` | `0x27c0de` | all three clocks on/off |
| `MBX_SetEngineClock` | `0x082561ec` | `0x284a68` | engine 1/2 to clock id 0x3d/0x3e |
| `MBX_SetBusClock` | `0x08250890` | `0x27f10c` | clock id 0x3c |
| `clock_gate_set` | `0x220002f4` | `0x0008f4` | writes 0x3c500068 |
| `MBX_Reset` | `0x08242064` | `0x2708e0` | 0x111/0 reset cycles |
| `MBX_EnableEvents` | `0x0823ab0e` | `0x26938a` | set bits in 0x3b000130 |
| `MBX_DisableEvents` | `0x0823ab2c` | `0x2693a8` | clear bits in 0x3b000130 |
| `DelayCounterTicks` | `0x2200241e` | `0x002a1e` | busy wait on timer 4 |
| `CounterElapsed` | `0x220023c6` | `0x0029c6` | elapsed ticks |

### Interrupt

| Ghidra name | mem | file | What it does |
|---|---|---|---|
| `MBX_InstallIrqWrapper` | `0x08299ae4` | `0x2c8360` | calls MBX_InstallIrq |
| `MBX_InstallIrq` | `0x082a19ac` | `0x2d0228` | installs source 53 (section 6) |
| `irq_object_init` | `0x0818e6c2` | `0x1bcf3e` | {source, handler 0} |
| `irq_object_set_handler` | `0x0818e6ca` | `0x1bcf46` | store handler, enable |
| `irq_object_store_handler` | `0x0826857c` | `0x296df8` | store handler |
| `irq_object_disable` | `0x081934a4` | `0x1c1d20` | disable source, clear entry |
| `irq_object_enable` | `0x081934b8` | `0x1c1d34` | enable source |
| `irq_table_get` | `0x22006600` | `0x006c00` | create table on first use |
| `irq_table_init` | `0x22006694` | `0x006c94` | mask all, slot n = n |
| `irq_table_disable_source` | `0x220065a4` | `0x006ba4` | VIC INTENCLEAR |
| `irq_table_store_handler` | `0x220065c8` | `0x006bc8` | table entry = handler |
| `irq_table_clear_handler` | `0x220065e2` | `0x006be2` | table entry = 0 |
| `irq_table_enable_source` | `0x2200661c` | `0x006c1c` | VIC INTENABLE |
| `MBX_IrqTrampoline` | `0x082a8070` | `0x2d68ec` | table entry 53; walks device records |
| `MBX_IrqHandler` | `0x083ac144` | `0x3da9c0` | event handler, ARM (section 9) |
| `MBX_GeometryDone` | `0x0829a1b8` | `0x2c8a34` | event 0x10 |
| `MBX_RenderDone` | `0x0829a0c0` | `0x2c893c` | events 0x4 + 0x40 |
| `MBX_EventParamExhausted` | `0x0829a21c` | `0x2c8a98` | event 0x20 |
| `MBX_Event400` | `0x0829a0b4` | `0x2c8930` | event 0x400 |
| `os_irq_entry` | `0x22004888` | `0x004e88` | IRQ exception entry, ARM |
| `irq_c_entry` | `0x2200239c` | `0x00299c` | gets the table, calls the dispatcher |
| `irq_dispatch_vic` | `0x22006638` | `0x006c38` | VIC status, vector, handler, side clear, end of interrupt |
| `os_irq_exit_sched` | `0x220021ec` | `0x0027ec` | scheduler hook after an interrupt |
| `MBX_CmdRingPump` | `0x0822d99c` | `0x25c218` | event 0x1: dispatch pending commands |
| `MBX_CmdRingPumpRetry` | `0x0822d970` | `0x25c1ec` | retry when the lock was busy |
| `MBX_CmdDispatch` | `0x082c22c8` | `0x2f0b44` | runs one command from a ring |

### Memory and contexts

| Ghidra name | mem | file | What it does |
|---|---|---|---|
| `MBX_AllocateGpuMemory` | `0x081ed230` | `0x21baac` | CPU, GPU and handle outputs |
| `MBX_AllocateParameterMemory` | `0x082d843c` | `0x306cb8` | parameter memory, page table, aux |
| `MBX_BuildParameterSeed` | `0x082e0898` | `0x30f114` | 26 seed words |
| `MBX_ProgramParameterMemory` | `0x082df920` | `0x30e19c` | 824..83c, 6d8, waits 0x40 |
| `MBX_RenderTargetCreate` | `0x082d7f18` | `0x306794` | target <= 2048x1024 |
| `MBX_TargetTileGrid` | `0x082e072c` | `0x30efa8` | tile counts |
| `MBX_MacroTileSize` | `0x082ea7a2` | `0x31901e` | 4/8/16 macro tiles |
| `MBX_AllocateTargetMemory` | `0x082df608` | `0x30de84` | context, slot, aux, two lists |
| `MBX_MortonIndex` | `0x082e9b44` | `0x3183c0` | bit interleave |
| `MBX_TargetSeedScale` | `0x082e9898` | `0x318114` | four dimension floats |
| `MBX_PatchParameterSeed` | `0x082a1f04` | `0x2d0780` | patches seed before render |
| `MBX_AcquireContextSlot` | `0x081ccfb8` | `0x1fb834` | pick free slot |
| `MBX_NewHardwareContext` | `0x081cd060` | `0x1fb8dc` | 810, 81c = 1 |
| `MBX_ContextLoad` | `0x081c78e4` | `0x1f6160` | 818 = 1 |
| `MBX_ContextStore` | `0x082f0744` | `0x31efc0` | 814 = 1 |

### Scene, render and queue

| Ghidra name | mem | file | What it does |
|---|---|---|---|
| `VGP_Header4` | `0x0821a3e0` | `0x248c5c` | primitive header opcode 4 |
| `VGP_Header5` | `0x081cf94c` | `0x1fe1c8` | opcode 5 |
| `VGP_Header6` | `0x081d919e` | `0x207a1a` | opcode 6, size word |
| `VGP_Header7` | `0x0820afae` | `0x23982a` | opcode 7 |
| `VGP_HeaderE` | `0x081c66a0` | `0x1f4f1c` | opcode e, size word |
| `VGP_TileClip` | `0x081daef2` | `0x20976e` | clip rectangle after 0x10000010 |
| `VGP_StreamControlC` | `0x081e2706` | `0x210f82` | window C marker 0/1 |
| `VGP_FlushGeometry` | `0x082bb186` | `0x2e9a02` | 0xf0000000 to window A |
| `MBX_BeginTargetGeometry` | `0x082c1a88` | `0x2f0304` | geometry pairs, 800 = 1 |
| `MBX_BuildTargetRegisterPlan` | `0x081e35e0` | `0x211e5c` | 20 render pairs |
| `MBX_SubmitCallback` | `0x08299d58` | `0x2c85d4` | render submit, 6ec |
| `MBX_WriteRegisterPairs` | `0x082482e2` | `0x276b5e` | ordered offset/value writes |
| `MBX_FifoSubmitCallback` | `0x08299b10` | `0x2c838c` | window B room and tail |
| `MBX_FifoWrite` | `0x082a2044` | `0x2d08c0` | words to one FIFO address |
| `MBX_PowerBefore` | `0x0829a280` | `0x2c8afc` | power state before work |
| `MBX_PowerAfter` | `0x0829a3c8` | `0x2c8c44` | power state after work |
| `MBX_FlushThreadCreate` | `0x082a2ce0` | `0x2d155c` | creates MBXFlushThread |
| `MBX_FlushThread` | `0x082aed8e` | `0x2dd60a` | submits queued jobs |
| `MBX_FlipThreadCreate` | `0x082a4334` | `0x2d2bb0` | creates MBXFlipHandlerThread |
| `MBX_FlipThread` | `0x082b0d3e` | `0x2df5ba` | hands finished frames on |
| `GLES_GetString` | `0x0801894c` | `0x0471c8` | vendor/renderer/version strings |
| `VGP_StreamWords` | `0x08228222` | `0x256a9e` | window A copy loop |
| `VGP_StreamWordsB` | `0x0822190c` | `0x250188` | second window A copy loop |
| `VGP_FlushStateWords` | `0x081dbeb4` | `0x20a730` | state-update packets (section 13) |
| `VGP_StreamVertices` | `0x0821a40c` | `0x248c88` | 2-D vertex words |
| `VGP_BuildSurfaceParamBlock` | `0x081ff9b0` | `0x22e22c` | 3-word surface block |
| `MBX_RegisterCmdHandlers` | `0x082a7c08` | `0x2d6484` | command handlers at bring-up |
| `MBX_FlipCallback` | `0x08299c24` | `0x2c84a0` | command handler 2: queues a finished frame |
| `MBX_FlipRingPush` | `0x082a4314` | `0x2d2b90` | pushes into the flip ring |
| `EGL_QuerySurfaceDescriptor` | `0x0819a25c` | `0x1c8ad8` | surface size, format code, stride |
| `EGL_PixelEnumToKind` | `0x0824b464` | `0x279ce0` | OS pixel enum to pixel kind |
| `VGP_OutputSelection` | `0x08209f38` | `0x2387b4` | builds the output word (section 13) |
| `EGL_SwapBuffers` | `0x08332768` | `0x360fe4` | swap: flush request, then post the frame |
| `GLES_SwapFlush` | `0x0831a7fc` | `0x349078` | GL side of the swap |
| `GL_QueueFlushRequest` | `0x081a12f0` | `0x1cfb6c` | queues the swap to the flush thread |
| `MBXFlushQueue_PushSwap` | `0x082eb8d4` | `0x31a150` | flush-thread queue entry, waits |
| `EGLWindow_PostFrame` | `0x082ebb7c` | `0x31a3f8` | window vtable +0x18: flip command |
| `MBX_SubmitFlipCommand` | `0x0823b02a` | `0x2698a6` | command {0x10, state, window, frame} |
| `EGLWindow_DeliverFrame` | `0x082d92c6` | `0x307b42` | window vtable +0x28: frame to the display sink |
| `DispNative_PresentFrame` | `0x0833a098` | `0x368914` | native display sink |
| `DispMgr_PresentFrame` | `0x08258908` | `0x287184` | display manager |
| `DispClcd_PresentFrame` | `0x082917a4` | `0x2c0020` | CLCD driver: pending frame |
| `DispClcd_ProgramRegs` | `0x081f0e40` | `0x21f6bc` | CLCD layer registers (frame address) |
| `DispClcd_IrqBody` | `0x0829cd02` | `0x2cb57e` | CLCD interrupt: panel update |
| `LcdPanel_BeginGram` | `0x082ae27c` | `0x2dcaf8` | 0x38300080 bracket, panel window |
| `DispClcd_ReleaseTask` | `0x08291960` | `0x2c01dc` | shown frame, release the old one |
| `EGL_CreateDisplayBufferPool` | `0x083344c0` | `0x362d3c` | window frames at eglInitialize |
| `DispMgr_CreateFramePool` | `0x08212e0e` | `0x24168a` | frame pool, two frames |
| `FrameBuf_Ctor` | `0x0832e900` | `0x35d17c` | frame object over the GKPrivate heap |
| `MBX_AddrToDevice` | `0x082cb9a0` | `0x2fa21c` | CPU address to device address (page table) |

### Data

| Item | mem | file |
|---|---|---|
| `MBX_DeviceRecordCallbacks`: device-record callback literals | `0x0828ac1c` | `0x2b9498` |
| `MBX_FifoBTail`: window B tail (`f0000000`, 6 × `70000000`) | `0x084526cc` | `0x480f48` |
| `mbx_irq_record`: device record walked by the trampoline | `0x085514d0` | in zero-initialised data |
| `mbx_clock_records` | `0x08551d20` | `0x58059c` |
| `mbx_clock_names` | `0x08444f58` | `0x4737d4` |
| `MBX_BusWordLiteral`: address `0x3d500400` | `0x082904c4` | `0x2bed40` |
| `irq_table`: OS interrupt table (SRAM) | `0x2200e914` | built at run time |
| `irq_table_mbx_handler`: entry for source 53 | `0x2200e9f0` | built at run time |

## 4. Physical address map

| Block | Address | Size mapped | Use |
|---|---|---:|---|
| MBX registers | `0x3b000000` | `0x4000` | control, status, render and context registers (section 8) |
| Window A | `0x3b800000` | `0x200000` | scene stream into the core: headers, vertex words, end word `0xf0000000` |
| Window B | `0x3ba00000` | `0x200000` | command FIFO used by the submission queue (section 14) |
| Window C | `0x3bc00000` | `0x200000` | batch markers: `0` = batch continues, `1` = batch ends |
| Clock gates | `0x3c500068` | 4 | bits 7, 6, 5 (section 5) |
| Delay timer | `0x3c7000b4` | 4 | timer 4 counter, read by the delay routine |
| Bus-side words | `0x3d500400`, `0x3d500404` | 4 each | written `7` and `0` at the end of bring-up |
| Status word | `0x39400004` | 4 | polled by the interrupt handler while it reads 1 |
| Interrupt controller 1 (VIC1) | `0x38e01000` | `0x1000` | source 53 = the MBX (section 6) |

A FIFO window is not memory. Every word for a window is written to the same
address (its base); the core takes the words in order. The copy routine
`osos mem:0x082a2044` writes all words of a block to one unchanging address.

The window addresses are computed in `MBX_DeviceInit` (`mem:0x082900fc`, `file+0x2be978`) as constant + a bias
field at state `+0x1c`, which is zero on the analysed path. The mapping calls
`osos mem:0x08249214` and `0x08249216` are both `bx lr`, so the physical
addresses are used directly.

The word `0x3d500400` is also written (= 7) as the last store of the SDRAM
set-up in the bootloader's PreEfi stage (`bootloader mem:0x2200b5be`) and in
the DFU loader's restore variant; the boot ROM and the restore OS never touch
it, and `0x3d500404 = 0` is written only by the MBX bring-up. Nothing reads
either word. The block is not identified; that the SDRAM set-up and the MBX
bring-up both write it suggests a bus or memory-port setting (inferred). The
clock table names three bus clocks next to the MBX ones: `AXI-video` (id
`0x36`, `0x3c500068` bit 14), `AXI-spine` (`0x37`, bit 13) and `XMC` (`0x38`,
bit 12) (`mem:0x08444efc`).

## 5. Clocks

The three MBX clocks are gated by bits in `0x3c500068`. A bit value of 0 lets
the clock run (active-low gate).

| Clock | Bit | Mask | OS clock id | Clock record | Name string |
|---|---:|---:|---:|---|---|
| MBX bus | 7 | `0x80` | `0x3c` | `mem:0x08551d20` (`file+0x58059c`) | `mem:0x08444f58` "MBX-bus" |
| MBX 3D | 6 | `0x40` | `0x3d` | `mem:0x08551d38` (`file+0x5805b4`) | `mem:0x08444f68` "MBX-3D" |
| MBX core | 5 | `0x20` | `0x3e` | `mem:0x08551d50` (`file+0x5805cc`) | `mem:0x08444f78` "MBX-core" |

The gate setter is `mem:0x220002f4` (`file+0x8f4`). `MBX_ClocksOn` (`mem:0x082085b4`, `file+0x236e30`)
(`mem:0x082085b4`) turns the clocks on in the order 3D, core, bus.
`MBX_SetEngineClock` (`mem:0x082561ec`, `file+0x284a68`) maps logical engine 1 to id `0x3d` and
engine 2 to `0x3e`; `MBX_SetBusClock` (`mem:0x08250890`, `file+0x27f10c`) controls id `0x3c`.
`MBX_PowerClocks` (`mem:0x0824d862`, `file+0x27c0de`) turns all three on for argument 0 and off
for any other value. Neighbouring bits of `0x3c500068` gate other blocks, so
only the three bits may be changed.

## 6. The interrupt: what is installed and how

### What the interrupt is

The MBX has one interrupt output. It is wired to input **53** of the chip's
interrupt controllers. Two PL192-style vectored interrupt controllers (VICs)
take 64 inputs: inputs 0–31 go to VIC0 at `0x38e00000`, inputs 32–63 to VIC1
at `0x38e01000`. Input 53 is therefore **VIC1, bit 21** (53 − 32), mask
`0x00200000`.

| Purpose | Register | For source 53 |
|---|---|---|
| Pending status | VIC1 `+0x000` = `0x38e01000` | bit 21 |
| Enable (write 1 = enable) | VIC1 `+0x010` = `0x38e01010` | write `0x00200000` |
| Disable (write 1 = disable) | VIC1 `+0x014` = `0x38e01014` | write `0x00200000` |
| Vector slot | VIC1 `+0x100 + 4·21` = `0x38e01154` | holds the number 53 |
| Source-side clear | `0x38e0200c` | write `0x00200000` |
| Vector read / end of interrupt | VIC1 `+0xf00` = `0x38e01f00` | read selects, write completes |

The core raises its output while any event bit that is both set in its status
register (`0x3b00012c`) and enabled in its mask (`0x3b000130`) is pending.

### What gets installed

Three things are installed for source 53:

1. **A handler pointer in the OS interrupt table.** The OS keeps one table in
   SRAM at `mem:0x2200e914`:

   | Offset | Content |
   |---|---|
   | `+0x0` | `0x38e00010` (VIC0 enable register) |
   | `+0x4` | `0x38e01010` (VIC1 enable register) |
   | `+0x8 + 4·n` | handler for source `n`, `n` = 0..63 |

   The handler entry for source 53 is at `mem:0x2200e914 + 8 + 4·53` =
   **`mem:0x2200e9f0`**. The MBX installs the address `0x082a8071`
   (`MBX_IrqTrampoline`, `mem:0x082a8070`, `file+0x2d68ec`; the low bit marks Thumb code).
2. **A device-record pointer** at `mem:0x085514d0`, read by the trampoline.
   It points to the MBX device record whose `+0x1c` field is the MBX handler
   `0x083ac144` (section 7).
3. **The enable bit**: `0x00200000` written to `0x38e01010`.

### How it is installed

The table itself is built once, the first time any driver asks for it
(`mem:0x22006600`, which calls the initialiser `mem:0x22006694` and keeps the
table pointer at `mem:0x220071e0`). The initialiser:

- stores the two enable-register addresses at table `+0x0`/`+0x4`;
- disables every source: `0xffffffff` to `0x38e00014` and `0x38e01014`;
- clears all 64 handler entries;
- writes each source's own number into its vector slot: `0x38e00100 + 4·n` for
  n < 32 and `0x38e01100 + 4·(n − 32)` for n ≥ 32, so slot `0x38e01154` holds 53.

The MBX install happens inside bring-up. `MBX_DeviceInit` (`mem:0x082900fc`, `file+0x2be978`) calls
`mem:0x08299ae4`, which calls `MBX_InstallIrq` (`mem:0x082a19ac`, `file+0x2d0228`,
`file+0x2d0228`) with the device record. `MBX_InstallIrq`:

1. stores the device record at `mem:0x085514d0` (literal `mem:0x082a19d8`);
2. fills a two-word interrupt object: `{source = 0x35, handler = 0}`
   (`mem:0x0818e6c2`);
3. **disables source 53 and clears its table entry** (`mem:0x081934a4` →
   `mem:0x220065e2`: `0x00200000` to `0x38e01014`, `0` to `mem:0x2200e9f0`);
4. **sets the handler** (`mem:0x0818e6ca` → `mem:0x0826857c` →
   `mem:0x220065c8`): disables the source again, then stores `0x082a8071`
   (literal `mem:0x082a19dc`) into `mem:0x2200e9f0`;
5. **enables source 53** (`mem:0x081934b8` → `mem:0x2200661c`): writes
   `0x00200000` to `0x38e01010`. Step 4's helper and `MBX_InstallIrq` itself
   both call the enable routine; the second write repeats the first.

`MBX_DeviceInit` then stores the hardware state pointer into the device record
at `+0x20` and `+0x24`, and enables the core's own event mask
(`0x3b000130 = 0x8775`).

### How it is dispatched

When the MBX raises its output:

1. The CPU takes the IRQ exception at `mem:0x22000018`, a branch to the OS IRQ
   entry `os_irq_entry` (`mem:0x22004888`, `file+0x4e88`, ARM). It calls
   `irq_c_entry` (`mem:0x2200239c`), which gets the table (`irq_table_get`) and calls the
   dispatcher `irq_dispatch_vic` (`mem:0x22006638`, `file+0x6c38`), then the
   scheduler hook `os_irq_exit_sched` (`mem:0x220021ec`).
2. `irq_dispatch_vic`:
   1. reads VIC0 status `0x38e00000`; only if it is zero, reads VIC1 status
      `0x38e01000`;
   2. reads the vector register of that VIC (`0x38e00f00` or `0x38e01f00`),
      which returns the source number n (each slot was initialised to its own
      number), here 53;
   3. calls `irq_table[2 + n]` if it is nonzero (for 53, the entry at
      `0x2200e9f0`);
   4. writes `1 << n` (VIC0) or `1 << (n − 32)` (VIC1) to the source-side clear
      word `0x38e02008` or `0x38e0200c`, here `0x00200000` to `0x38e0200c`;
   5. writes the end-of-interrupt value (literal `mem:0x22006690`) to the same
      vector register.
3. Table entry 53 is `MBX_IrqTrampoline` (`mem:0x082a8070`, `file+0x2d68ec`). It loads the
   record pointer from `mem:0x085514d0` and walks a linked list of records: for
   each record with a nonzero `+0x1c` it calls `(+0x1c)(+0x20)`, then follows
   `+0x30` to the next record until it is zero.
4. For the MBX record, `+0x1c` = `0x083ac144` (`MBX_IrqHandler` (`mem:0x083ac144`, `file+0x3da9c0`), ARM) and
   `+0x20` = the hardware state record. The handler is described in section 9.

## 7. Device registration

The graphics services start in `MBX_ServicesInit` (`mem:0x082859b8`, `file+0x2b4234`), which
sets up the global services record and named parameter-memory and
texture-memory pools. `MBX_RegisterDevice` (`mem:0x0828ac00`, `file+0x2b947c`) fills the device
record that the services layer later uses:

| Record offset | Value | Meaning |
|---|---|---|
| `+0x00` | `2` | record type/version |
| `+0x04` | `0` | |
| `+0x10` | `0x082900fd` | init callback: `MBX_DeviceInit` |
| `+0x14` | `0x082904c9` | destroy callback: `MBX_DeviceDestroy` |
| `+0x18` | `0x082905e5` | device callback: `MBX_DeviceCallback` |
| `+0x1c` | `0x083ac144` | interrupt callback: `MBX_IrqHandler` (ARM) |
| `+0x20`, `+0x24` | hardware state | set by `MBX_DeviceInit` after a successful bring-up |
| `+0x30` | next record | used by the trampoline's list walk |

The four callback words are the literals at `mem:0x0828ac1c`–`0x0828ac2b`.

## 8. Register map

Absolute addresses (base `0x3b000000`). "Pair" means the value is written as
part of an ordered list of offset/value pairs by `MBX_WriteRegisterPairs` (`mem:0x082482e2`, `file+0x276b5e`)
(`mem:0x082482e2`).

### Control, status and identity

| Address | Use | Written / read by |
|---|---|---|
| `0x3b000080` | reset; mask `0x111` | `MBX_Reset` `mem:0x08242064`, `MBX_DeviceInit` |
| `0x3b00012c` | status: event bits (section 9); bits 23:16 = window B fill level in words | handler, `mem:0x08299b10` |
| `0x3b000130` | event enable mask; `0x8775` after bring-up | `mem:0x0823ab0e` (enable), `0x0823ab2c` (disable) |
| `0x3b000134` | event acknowledge: write 1 to clear that bit | handler, reset, parameter set-up |
| `0x3b00085c` | `0x80` after reset; geometry start keeps bits `0x388` | reset, `MBX_BeginTargetGeometry` |
| `0x3b000f00` | identity, form 2: top byte 1, bits 23:16 core type, bits 15:0 revision | `MBX_ReadIdentity` `mem:0x08299ff4` |
| `0x3b000f10` | identity form 2: major (23:16) and minor (15:8) | same |
| `0x3b000fe0`, `fe4` | part number: `(fe0 & 0xff) \| (fe4 & 0xf) << 8` | same |
| `0x3b000fec` | revision (form 1) | same |
| `0x3b000ff0`–`ffc` | component ID bytes; together `0xb105f00d` selects form 1 | same |

Identity form 1 accepts part `0x910` (core type 1) and `0x930` (core type 2);
any other part fails bring-up. Form 1 sets major/minor to 1/2.

On the device `+0xf00` reads `0x01020003` and `+0xf10` reads `0x01010504`: form 2, core type 2, revision 3, major 1, minor 5; `+0xfe0..+0xffc` read 0 (device test; [registers](registers.md#identity)).

### Parameter memory

| Address | Value |
|---|---|
| `0x3b000824` | page-table address |
| `0x3b000828` | first page: `(P >> 12) + bias` |
| `0x3b00082c` | last page: `(P >> 12) + bias + pages − 1` |
| `0x3b000838` | `1` |
| `0x3b00083c` | parameter memory base `P` |
| `0x3b0006d8` | `0x09000000`: start the set-up |

Written in this order by `MBX_ProgramParameterMemory` (`mem:0x082df920`, `file+0x30e19c`); the
caller uses bias 1.

### GPU MMU

The core reaches memory through its own page-table MMU; every address in the
registers and command words above is a **device address** in a 32 MiB space
(25 bits), not a CPU or physical address.

| Address | Use |
|---|---|
| `0x3b001000`–`0x3b00101c` | directory: physical address of the page table for each 4 MiB of device space (8 entries) |
| `0x3b001020` | control: bit 0 enable; bit 8 starts a page flush (reads back 0); bit 16 reads set after the first enable and flush; bit 24 read set after the flush `0x1024 = 0`, `0x1028 = 0x2000` and stayed set for 100 ms (not a busy flag), and was cleared by the next flush with any page numbers (device test) |
| `0x3b001024`, `0x3b001028` | two page numbers (address >> 12) written before each flush. The OS routine `mem:0x082acd74` writes the device page to `0x1024` and the physical page to `0x1028`, once per mapped 4 KiB page. **Unclear** (GPU-Q24): the device test below wrote the first and last device page of a range instead; the hardware meaning of the two registers is not established. Device test: the forms `5/5`, `0/0x1fff`, `0x100/0x1ff` and `0x100/0x100` were all accepted and each left `0x00010001`; a page-table entry changed without a flush was not seen by the next frame; after the flush `0x100/0x100` the original page stopped receiving pixels and the new page read zero ([capabilities](capabilities.md#7-parameter-memory-page-table-and-address-space)). |

Each page table has 1024 entries, one per 4 KiB page; an entry is the physical
address of the page (inferred: no flag bits seen). `mem:0x082ace28` writes the
eight directory words (literal table `mem:0x084526e8`) and switches bit 0 off
and on; `mem:0x082acd74` flushes after each mapped page (two page numbers, bit 8,
then polls until bit 24 clears, retrying up to 100 times). On the device (device test) the control word read 0 before; after
all eight directory words were set to one page table, bit 0 switched off and on, pages 0 to `0x1fff` flushed with bit 8 and 1 ms waited,
it read `0x01010001`: bit 8 had cleared, bits 16 and 24 read 1, and bit 24 had not cleared within the 1 ms; GPU accesses through the
table then worked (frames below). The OS hands out
device pages from a running counter starting at 0 (`mem:0x08294b34`) and
panics when it passes `0xbfffff` (12 MiB). The allocator separately rejects a chunk whose device range ends above `0x2000000` (`mem:0x082cf768`), and the address translation `mem:0x082cb9a0` handles only CPU addresses `0x08000000`..`0x0bffffff`. CPU buffers are used through the
uncached alias (`ptr | 0x80000000`); the physical address is the pointer
without bit 31.

### Contexts

| Address | Use |
|---|---|
| `0x3b000810` | select context slot (0 or 1) |
| `0x3b000814` | write 1: store the selected context to SDRAM |
| `0x3b000818` | write 1: load the selected context from SDRAM |
| `0x3b00081c` | write 1: start a new context in the selected slot |
| `0x3b000820` | context buffer address, masked `0x01ffff00` |
| `0x3b000864` | context auxiliary address, masked `0x01ffc000` |

Load and store are named from their paired use (inferred); the writes and masks
are observed.

### Geometry and render

| Address | Use |
|---|---|
| `0x3b000800` | write 1: start / continue geometry |
| `0x3b000804` | write 1: resume path in the submit callback |
| `0x3b0006ec` | context slot used for the render |

All geometry and render values are built in one plan by
`MBX_BuildTargetRegisterPlan` (`mem:0x081e35e0`, `file+0x211e5c`); there is one
code path, and anti-aliasing and the depth buffer change individual fields.
`MBX_BeginTargetGeometry` (`mem:0x082c1a88`) then edits some fields per draw.
Symbols: **X**, **Y** = padded tile counts across and down (render target
`+0x0c`, `+0x10`); **W**, **H** = surface width and height in pixels;
**AA** = the super-sampling switch at GL context `+0x15cc` (copied from byte `+0x1c` of a global attribute record at `mem:0x086d135c` by `mem:0x082ceba6` when a GL context is created; the record's default is 0, no other writer found); "list" = the current tile list (`target+0x30 + 4 · buffer index`).

**Geometry registers** (the first six are written as pairs, `0x85c` directly):

| Address | Value | Fields |
|---|---|---|
| `0x3b000840` | target `+0x3c` | device address of the context buffer (`MBX_AllocateTargetMemory` stores it there) |
| `0x3b000844` | list | tile-list base (same value as `0x608`) |
| `0x3b00084c` | `W << 16`, `0x07ff0000` at W = 2048; doubled with AA | width in bits 26:16 |
| `0x3b000850` | `H << 16`, `0x03ff0000` at H = 1024; doubled with AA | height in bits 25:16 |
| `0x3b000854`, `858` | `0x3727c5ac` (1.0e-5 as a float) | constant |
| `0x3b00085c` | `((X−1) & 0xfe) << 19 \| (Y−1) << 10 \| 0x400e1`, then: bit 1 = AA, bit 2 = AA double height, bit 19 = depth buffer, bit 18 cleared for one scissor case; written as `(plan & 0xfffffc77) \| (old & 0x388) \| 0x80` | tile counts and mode bits; bits 3, 7, 8, 9 kept from the register |

**Render registers**, in submission order:

| Address | Value | Fields |
|---|---|---|
| `0x3b000608` | list | tile-list address |
| `0x3b000610` | `0x00030001`; with depth buffer `(macro-padded X − 1) · 0x80`; bit 1 = depth buffer used, bit 0 cleared in one scissor case | depth tile pitch and flags |
| `0x3b000614`, `618` | `0x1e3ce508` | constant |
| `0x3b00061c` | `0x00020007`; bit 3 cleared without AA | constant with one mode bit |
| `0x3b00063c` | clear colour with the R and B bytes swapped, A and G kept | background colour |
| `0x3b000644` | `0xc` with AA, else 0; bit 1 = AA, bit 0 = AA double height | AA control |
| `0x3b000648` | `1` | constant |
| `0x3b00064c` | `0` | constant |
| `0x3b000650` | format code 1 → 1, `0x13` → 2, `0x14` → 6, other → 0; bit 3 = GL flag at GL context `+0x148` bit 0 (inferred: dithering) | pixel format |
| `0x3b000654` | `(W − 1) << 16`, `(2W − 1) << 16` with AA | width − 1 |
| `0x3b000658` | `(H − 1) << 16`, `(2H − 1) << 16` with AA | height − 1 |
| `0x3b00065c` | surface descriptor `+0x18` | frame-buffer address |
| `0x3b000660` | stride in bytes / 4 | stride in 32-bit words |
| `0x3b000674` | depth buffer address, or 0 | depth buffer |
| `0x3b0006d0` | `1` | constant |
| `0x3b0006dc` | GL context `+0xcfc` \| 1 | depth clear value; bit 0 = enable (inferred) |
| `0x3b000860` | `(Y − 1) << 16 \| (X − 1)` | tile counts − 1 |
| `0x3b00060c` | target `+0x24`, copied from the parameter manager's `+0x5c` | parameter memory device address (inferred) |
| `0x3b000680` | `1` | constant |

### Pixel formats

The surface descriptor at GL context `+0x1534` is filled by the surface-info
query `mem:0x0819a25c` (`file+0x1c8ad8`) from the EGL surface's pixel kind:

| Pixel kind | Format code (descriptor `+0x0c`) | Register `0x650` | Bytes per pixel | Stride |
|---:|---:|---:|---:|---|
| 0 | `0x01` | 1 | 2 | pitch in pixels · 2 |
| 1 | `0x13` | 2 | 2 | pitch in pixels · 2 |
| 2 | `0x14` | 6 | 4 | pitch in pixels · 4 |

`mem:0x0824b464` maps the OS's internal pixel enum to the kind: 8 → 0, 9 or
10 → 2, anything else → 0. Code 1 being RGB565 and `0x14` a 32-bit format is
inferred from the sizes; no colour masks or names were found. The background
colour is not converted per format.

## 9. Event bits and the interrupt handler

`MBX_IrqHandler` (`mem:0x083ac144`, `file+0x3da9c0`, ARM) receives the
hardware state record. In order, it:

1. disables the core's events (helper `mem:0x0829a54c`, which returns the old
   mask);
2. polls `0x39400004` until it no longer reads 1;
3. reads status `0x3b00012c` and ANDs it with the saved mask;
4. handles each set bit:

| Bit | Acknowledge written to `0x3b000134` | Action | Meaning |
|---|---|---|---|
| `0x20` | `0x20`, written first by the helper | `MBX_EventParamExhausted` (`mem:0x0829a21c`): pumps the command rings, if no render is running, requests a growth buffer and marks the target's list state 2; during a render it sets a flag that restarts geometry after the render | parameter memory full, job continued as a partial render (inferred) |
| `0x400` | `0x400` | `MBX_Event400` (`mem:0x0829a0b4`): calls method 0 of a listener object held by a lazily created singleton (`mem:0x0825bd90`, object at `+0x74`) | notification to a listener; which event is not established |
| `0x10` | `0x10` | `mem:0x0829a1b8`; with a dummy flush pending, only sets the geometry-done flag | geometry done: tile lists ready |
| `0x4` | `0xc` | state `+0x80 = 1` | first half of render done |
| `0x40` | `0x40` | state `+0x84 = 1` | second half of render done; also the parameter set-up completion |
| (both above) | | clears both flags, calls `mem:0x0829a0c0` | render done |
| `0x100` | `0x100` | state `+0x44 = 1` | context new/load/store done |
| `0x200` | `0x200` | state `+0x48 = 1` | no reader of `+0x48` found (bounded: the eight callers of the generic waiter `mem:0x0821ca4c` wait on `+0x2c`, `+0x30`, `+0x44`, `+0x84`) |
| `0x1` | `0x1` | `MBX_CmdRingPump` (`mem:0x0822d99c`): try-locks the service lock, walks the command rings and dispatches each pending command (`MBX_CmdDispatch`); if the lock is busy it sets a retry flag that `mem:0x0822d970` services | command FIFO has room / a command finished (inferred) |

5. restores the event mask (`mem:0x0829a3a8`).

The render is complete only when both `0x4` and `0x40` have been seen, possibly
in separate interrupts. Bit `0x8000` is enabled by the `0x8775` mask, but no
code tests it (bounded: the handler and every `MBX_` routine).

`0x39400004` is read nowhere else in OSOS (its literal at `mem:0x083ac338` is
the only one; no other image contains a `0x3940xxxx` constant). The block at
`0x39400000` is not identified; the loop waits for a busy value to clear before
the handler trusts the status register (inferred). The bus words at
`0x3d500400`/`0x3d500404` likewise have no other writer in OSOS.

## 10. Bring-up sequence

`MBX_DeviceInit` (`mem:0x082900fc`, `file+0x2be978`) does the complete
bring-up. It returns 0 on success; every failure returns early and skips the
final bus-word writes.

1. Allocate and zero the `0x19c`-byte hardware state record. Set event
   polarity `+0x00 = 1`, reset polarity `+0x04 = 1`, `+0x08 = 2`, `+0x2c`,
   `+0x30`, `+0x34 = 1`; allocate two bookkeeping blocks (`0x1c` and `0x20`
   bytes) and five locks.
2. The three clocks are already on: the caller (`DispMgr_InitMbxServices`, `mem:0x081af724`) opens the gates with `MBX_PowerClocks(0)` (`mem:0x0824d862`, section 5) before bringing up the services and closes them afterwards; the device-initialisation routine itself makes no clock call.
3. Store the addresses: registers `0x3b000000` size `0x4000`, windows A, B, C
   size `0x200000` each, memory base `0x0a000000` at state `+0x110`.
4. Read the identity (section 8). Core type 1 or 2 sets the tile geometry at
   state `+0xdc = 8` (tile width), `+0xe0 = 0x10` (tile height), `+0xe4` = core
   type (horizontal rounding), `+0xe8 = 1` (vertical rounding). Any other core
   type returns error 10.
5. Reset 16 times. Each cycle: write `0x111` to `0x3b000080`, wait 500 µs,
   write the reset value through `mem:0x0823ab2c`, write `0`, wait 500 µs,
   write `0xffff` to `0x3b000134`. The delay is `mem:0x2200241e`, which
   counts timer-4 ticks at `0x3c7000b4`.
6. Write `0x80` to `0x3b00085c`.
7. Install the interrupt (section 6) and enable events: `0x3b000130 = 0x8775`.
8. Start the services and power callbacks (`mem:0x08299c58`, `0x08299a64`,
   `0x08299a60`).
9. Write `0x3d500400 = 7`, then `0x3d500404 = 0`, and return 0.

The standalone reset helper `MBX_Reset` (`mem:0x08242064`, `file+0x2708e0`) used later saves
and disables events `0xffff`, runs the requested number of `0x111`/`0` cycles
with the same 500-tick waits and acknowledgements, writes `0x80` to
`0x3b00085c`, and restores the events.

## 11. Memory the core needs

The GPU uses its own address fields (the context masks above keep 25 bits).
The allocator `mem:0x081ed230` returns a CPU address, a GPU address and a
handle separately; a CPU pointer is not a GPU address.

### Parameter memory

`MBX_AllocateParameterMemory` (`mem:0x082d843c`, `file+0x306cb8`) rejects requests below
4 KiB, rounds to 4 KiB, adds one page, and caps the area at 8 MiB. It also
allocates a 16 KiB page table (256-byte aligned) and a 520-byte auxiliary
buffer (16 KiB aligned).

`MBX_BuildParameterSeed` (`mem:0x082e0898`, `file+0x30f114`) writes the first 26 words:

| Words | Values |
|---|---|
| 0–4 | `e0000000`, `a8800000`, `0e000000`, `d6887610`, `22220e80` |
| 5–10 | `0` |
| 11–16 | `3f800000` |
| 17–25 | `0` |

`MBX_ProgramParameterMemory` (`mem:0x082df920`, `file+0x30e19c`) clears event `0x40`, masks
its interrupt, writes the six registers in section 8, spins until status bit
`0x40` is set, acknowledges it and restores the mask. On the device (device test) status bit `0x40` appeared after the six register writes in both runs that did the set-up (a seed page and 31 further pages, a 16 KiB page table of 1,024 entries).

### Render target

Created by `mem:0x082d7f18`, at most 2048 × 1024 pixels; anti-aliasing flags
double the width (bit 0) and height (bit 1). The tile grid (`mem:0x082e072c`)
uses the state's tile geometry:

- tiles across = `rx · ⌈w / (rx · 8)⌉`, tiles down = `ry · ⌈h / (ry · 16)⌉`
  (rx = core type, ry = 1);
- core type 1 groups tiles in macro tiles of 4, 8 or 16 per axis for up to 32,
  64 or 128 tiles (`mem:0x082ea7a2`); core type 2 uses one macro tile.

The target allocation (`mem:0x082df608`):

| Buffer | Size | Alignment |
|---|---|---:|
| Context | `align32(4 · max(Morton(X,Y), Morton(Y,X)))` | 256 |
| Slot word | 4 | 256 |
| Context auxiliary | 520 | 16384 |
| Tile list, two of them | `8 · X · Y` | 4 |

X and Y are the padded tile counts; Morton interleaves the bits of its two
arguments (`mem:0x082e9b44`). Each list entry starts as
`{0x22000000 | macro_x · macro_w | (macro_y · macro_h) << 8, 0}`.

Before each render, `MBX_PatchParameterSeed` (`mem:0x082a1f04`, `file+0x2d0780`) patches seed
words 4 and 8 with two control values from the client context (`+0x128`,
`+0x12c`) and words `0x1c`, `0x28`, `0x54`, `0x64` with four float values
computed from the padded dimensions (`mem:0x082e9898`).

## 12. One frame as register traffic

1. **New context** (`MBX_NewHardwareContext` (`mem:0x081cd060`, `file+0x1fb8dc`), `mem:0x081cd060`): `0x3b000810 = 0`,
   `0x3b00081c = 1`, wait for event `0x100`, acknowledge it.
2. **Start geometry** (`MBX_BeginTargetGeometry` (`mem:0x082c1a88`, `file+0x2f0304`), `mem:0x082c1a88`): set
   `0x3b00085c` keeping bits `0x388`; write `840, 844, 84c, 850, 854, 858`;
   write `0x3b000800 = 1`.
3. **Scene**: primitive headers and vertex words to window A
   `0x3b800000`. Headers are built for opcodes 4, 5, 6, 7 and `e`
   (`mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`,
   `0x081c66a0`); each carries an output-control word, and 6 and `e` also a
   point/line size word. A clip rectangle is written as `0x10000010` followed
   by the rectangle (`mem:0x081daef2`, up to 2048 × 2048, 16-pixel tiles).
   Batch markers go to window C `0x3bc00000` (`mem:0x081e2706`). The scene
   ends with `0xf0000000` to window A (`mem:0x082bb186`). The words are
   described in section 13.
4. **Geometry done**: event `0x10`; the handler calls `mem:0x0829a1b8`, which
   marks the tile list ready.
5. **Render** (`MBX_SubmitCallback`, `mem:0x08299d58`, `file+0x2c85d4`): patch the seed
   (section 11), write the slot to `0x3b0006ec`, then the twenty render pairs
   built by `mem:0x081e35e0`, in this order:
   `608, 610, 614, 618, 61c, 63c, 644, 648, 64c, 650, 654, 658, 65c, 660,
   674, 6d0, 6dc, 860, 60c, 680` (the no-anti-aliasing, no-depth-buffer case).
6. **Render done**: events `0x4` and `0x40` (acknowledge masks `0xc` and
   `0x40`); the handler then calls `mem:0x0829a0c0`. The finished image is in
   the frame buffer whose address went into `0x3b00065c`.

**Frames on the device (device test).** Frames of 32 x 16 and 64 x 32 pixels in format `0x14` were run with the register order above
(new context, geometry registers, scene words, `0xf0000000`, render pairs, tile plan and parameter memory built as for core type 1 although
the unit reports type 2). The status values are also listed in [registers](registers.md); in every completed frame
the new-context wait ended with status `0x100`, the geometry wait with `0x10` and the render waits with `0x4c`. Results:

- An empty scene (no primitive) with clear colour `0x80c04020` left the frame buffer all zero in formats `0x14`, `1` and `0x13`.
- A 2-D solid quad (state word 0 `0x22200f80`, `0x22200e80` or `0x22200e00`, vertex colour `0xff3366cc`, rectangle (8, 4)-(40, 28)) drew no pixel.
  The same scene sent after the stage-11 pass-through program had been uploaded (four instructions in slots 101..104,
  constant base `0x50`, constants `c84 = (7, 256/255, 7, 7)`) filled the rectangle exactly: 768 pixels, none outside, each `0xffcc6633`.
  The 32-bit frame-buffer word holds A in bits 31:24, B in 23:16, G in 15:8 and R in 7:0 (bytes R, G, B, A in memory).
- A 3-D quad through a pass-through program (`mov o0, v0`, `mov o1, c0` with `c0 = (0.2, 0.4, 0.6, 0.8)`; clip-space corners at +-0.25, +-0.5
  and +-0.75, z 0.5; viewport block x offset `w/2`, x scale `w/2`, y offset `h/2`, y scale `-h/2`, depth 0.5 and 0.5) drew `0xcb986633` and
  covered exactly the rectangle the viewport formulas give (section 13) on 32 x 16 and 64 x 32 targets, for both tile plans (the
  core-type-1 plan with macro tiles and the core-type-2 plan with one macro tile): for example x 12..19, y 6..9 for +-0.25 on 32 x 16
  (32 pixels), x 4..27, y 2..13 for +-0.75 (288 pixels), x 8..55, y 4..27 for +-0.75 on 64 x 32 (1,152 pixels). Quads centred at (+-0.25, +-0.25),
  viewport scales halved and doubled (the doubled one larger than the target, clipped to it) all matched. This holds when the state packet
  carries exactly the words its mask selects (section 13). A packet with one extra zero word between the attribute layout and the
  viewport block is accepted and the frame completes, but the six viewport words are then read one word late and the quad covers
  a quarter of the area (half the width and half the height) against the lower left corner (72 of 288 and 288 of 1,152 pixels), with a
  scale-halved quad drawing twice that and a quad that would overflow the target drawing nothing.

## 13. Scene words in window A

Every word for window A passes through two identical copy loops,
`VGP_StreamWords` (`mem:0x08228222`) and `VGP_StreamWordsB` (`mem:0x0822190c`).
The top four bits of a packet's first word select its kind:

| Top bits | Packet | Emitter | Content |
|---|---|---|---|
| `0x1` | state update | `VGP_FlushStateWords` (`mem:0x081dbeb4`) | low bits = mask from GL context `+0xdc`; the words that follow, in bit order: bit 0 → 1 word (`+0xe4`, render control), bit 1 → 1 (`+0xe8`), bit 2 → 3 (`+0xec`), bit 3 → 3 (`+0xf8`), bit 4 → clip rectangle, bit 5 → 1 (`+0x118`, attribute layout), bit 6 → 1 (`+0xe0`), bit 7 → 6 (`+0x394`), bit 8 → `0x3727c5ac` |
| `0x2` | clip rectangle | `VGP_TileClip` (`mem:0x081daef2`) | `0x20000000 \| x0 << 21 \| (x1 − 1) << 14 \| y0 << 7 \| (y1 − 1)` in 16-pixel tiles |
| `0x2` | render control | 2-D blits | `0x22200e00` / `0x22220e00` plus mode bits (`+0xe4`) |
| `0xa`, `0xd`, `0x8`, … | 3-word surface block | blits, `mem:0x081ff9b0` | word 1 = address >> 7 (128-byte units) with top byte `0xae`/`0x0e`; size/format and sampler words not decoded |
| `0x4`, `0x5`, `0x6`, `0x7`, `0xe` | primitive header | `VGP_Header4`…`VGP_HeaderE` | opcode, 28-bit payload from GL context `+0x110`, size word (6: line width, `e`: point size), then the output word `+0x114` |
| `0x8`, `0x9`, `0xa` | vertex-program packets | VGP upload routines | stage descriptor, instructions, constants |
| `0xf` | end of scene | `VGP_FlushGeometry` (`mem:0x082bb186`) | `0xf0000000` |

**Output word** (GL context `+0x114`, built by `VGP_OutputSelection`,
`mem:0x08209f38`): bits 31:28 = `0xb` for 2-D draws, `0xf` for 3-D; bits 25:20 =
the six user clip-plane enables; bits 19:16 = index of the lowest set output
bit; bits 15:0 = the stage-enable mask of the vertex program (bit n runs stage
n: `0xf0020004` runs stage 2, the 2-D `0xb00b0800` runs stage 11, the
pass-through).

**Header payload** (GL context `+0x110`): bits 15:0 = polygon offset units
(`min(|units|, 0xffff)`) and bit 16 their sign, set only with
GL_POLYGON_OFFSET_FILL (`mem:0x082c1624`); bits 18/19 = cull and front-face
selection from GL cull mode, front face and the display orientation
(`mem:0x082c23a4`); bit 19 also picks the point-sprite corner table; the OS's
2-D draws keep only bit 27. Bit 17 is set by the first context bind (the word starts as `0x20000`,
`mem:0x082c0a86`), so 3-D draws normally carry `0x20000`; bits 20–26 and 28–31
have no writer.

**State word 0** (GL context `+0xe4`, `VGP_BuildStateWords` `mem:0x082c107c`):

| Bits | Content |
|---|---|
| 5 | source factor SRC_ALPHA_SATURATE |
| 7 | depth write off |
| 8 | colour write off (all channels masked, logic NOOP, blend ZERO/ONE, alpha test that never passes) |
| 11:9 | depth function NEVER … ALWAYS (7 with depth test off) |
| 13 | frame buffer is read (logic op or non-trivial blend) |
| 14 | partial colour mask or non-trivial alpha test |
| 16 | two texture units |
| 19:17 | texture stage count |
| 21, 22 | initialised `0x600000`; bit 22 = smooth shading |
| 23, 24 | fog |
| 25 | blend on |
| 28:26 | blend destination factor; with logic op: bits 29:26 = logic op, bit 30 = logic op on |
| 31:29 | blend source factor |

**State word 1** (`+0xe8`): bits 31:29 alpha function, 28:21 alpha reference;
bits 20:0 a per-texture-unit combiner constant. **Texture blocks** (`+0xec`,
`+0xf8`, three words each) carry size/format, address >> 7 and a combiner
word. **Viewport block** (`+0x394`, six words, state mask bit 7; built by
`mem:0x0825a8c4` from the box glViewport (`mem:0x08142b6c`) stores at
`+0x37c`–`+0x388`): x offset, x scale, y offset, y scale, depth offset, depth
scale. For the normal orientation (target kind 0, GL context byte `+0x1534`)
they are `x + w/2`, `w/2`, `H − (y + h/2)`, `−h/2` with H the target height:
`[120, 120, 188, −188]` for a 240 × 376 target (Apple's routine run with
controlled inputs). Kinds 1 and 2 negate the x scale, kind 4 drops the y flip, and kinds
1 and 3 swap x with y; there is no half-pixel bias. Vertex programs output clip
coordinates and none divides by w, so the divide and this mapping happen in the
hardware (inferred).

**State packet word count (device test).** The words that follow the mask word are exactly those its bits select, in bit order: with
mask `0xb3` (bits 0, 1, 4, 5, 7) they are state word 0, state word 1, clip rectangle, attribute layout and the six viewport words, ten in
all. The unit does not skip an unexpected word: one extra zero word before the viewport block shifts the block by one (x offset read as 0,
x scale as `w/2`, y offset as `w/2`, y scale as `h/2`, depth offset as `-h/2`), which reproduces every drawn rectangle of the shifted
case (quarter-size quads at the lower left corner, quads off to the upper right invisible, the halved-scale quad twice as large, the
doubled-scale quad invisible). With mask `0xf3` (bit 6 set) and the `+0xe0` word, streamed as 0, between the layout and the viewport
words, the quad is also exact, with one difference: a quad extending past every edge of a 64 x 32 target left rows 24..31 undrawn
(1,536 of 2,048 pixels) where the mask without bit 6 covered the whole target, so the `+0xe0` word is read by the unit. Pixel edges
of the quads sat on whole pixels; the coverage rule for fractional edges was not measured.

`+0xe0` (state mask bit 6) has no writer and is streamed as 0. State word 0 bit
21 is a constant 1 (set at initialisation and in every 2-D word).

**Seed control words** (`mem:0x082c0fc0`, once per target flush), patched into
the parameter-memory seed before each render:

- `+0x128` = format bits (code 1 → `0x4000`, `0x13` → `0x8000`, `0x14` →
  `0x18000`, i.e. bits 16:14 = 1/2/6 as in register `0x650`), plus bit 0 when
  the pitch in pixels is not a multiple of 16;
- `+0x12c` = frame-buffer device address >> 7 | (pitch in pixels >> 4) << 18.

So the renderer finds the frame buffer through the seed as well as through
register `0x65c`.

**Vertex words.** The CPU writes vertex data directly into window A; there is
no DMA or by-reference path. For GL draws the OS first converts each vertex into
a 0x9c-byte record (array fetch, palette matrix on the CPU, attribute
converters), then an emitter chosen from the table at `mem:0x0843e814`
(`file+0x46d090`, 32 entries) writes, per vertex and in this order: position
(4 words), a 3-word vector (normal), colour (1 packed word), texture coordinate
0 (2 words), texture coordinate 1 (2 words), point size (1 word); absent
attributes are left out, at most 13 words. The OS's 2-D draws (clear, blits,
stripes) send `{x, y, z, w}` and optionally `{u, v}` per vertex directly
(`VGP_StreamVertices`, `mem:0x0821a40c`). A clear is drawn as a full-target
quad.

**Vertex processor.** There is no register or bit that bypasses the VGP Lite
(bounded: the state flush, output selection and every 2-D draw path). The 2-D
draws send screen-space positions and enable only stage 11, whose resident
piece passes position, colour and texture coordinates through.

## 13a. Textures

GL entry points (GL function table `mem:0x08534ec0`, slot n at `+4n`):
glTexImage2D slot 134 (`mem:0x08334de0`), glTexSubImage2D 138
(`mem:0x0833593c`), glCompressedTexImage2D 24 (`mem:0x08336fe8`),
glBindTexture 6 (`mem:0x08335110`), glActiveTexture 2 (`mem:0x083356cc`),
glTexParameter 135–137 (core `mem:0x081a17c4`), glPixelStorei 104
(`mem:0x083353f8`, also the client-storage extension `0x85b2`).

**Storage.** Each level keeps a linear CPU copy; on first use the OS converts
it into the device image (`mem:0x082c1648` → `mem:0x082cf230`) in the
"Texture Memory" arena (128-byte aligned; device address = allocation
record `+8`). The device image is in **Morton order with y as the lowest bit**
(`mem:0x082e0c2e` 32 bpp, `0x082e0b7c` 16 bpp, `0x082e0a02` 8 bpp; index
`mem:0x081d8e76`: y on even bits, x on odd bits, the longer dimension's extra
bits appended); mip levels follow largest first; textures smaller than 8
texels are replicated up to 8. PVRTC, non-power-of-two and client-storage
textures are linear with a stride field instead.

**Formats** (texture word 0 bits 17:14):

| Code | Format | Code | Format |
|---:|---|---:|---|
| 0 | ARGB1555 | 6 | ARGB8888 |
| 1 | RGB565 | 8 | PVRTC 2 bpp |
| 2 | ARGB4444 | `0xe` | PVRTC 4 bpp |
| 4 | LA88 | `0xc`, `0xf` | YCbCr, two byte orders |
| 5 | A8 or L8 | | |

GL RGB/RGBA unsigned-byte images are stored as xRGB8888/ARGB8888 or
RGB565/ARGB4444 depending on the draw surface (`mem:0x082e0ce0`); paletted
formats are expanded to 16 or 32 bits.

**Texture unit block** (state words at GL context `+0xec` unit 0, `+0xf8`
unit 1; state mask bits 2 and 3):

| Word | Bits | Content |
|---|---|---|
| 0 | 31:30, 29:28 | wrap S, wrap T: 0 repeat, 2 clamp |
| 0 | 27:24, 23:20 | log2(width) − 3, log2(height) − 3 |
| 0 | 17:14 | format (table above) |
| 0 | 12:9 | mip field (`0xb` by default) |
| 0 | 8:5 | colour mask |
| 1 | 24:0 | device address >> 7; in stride mode `(width >> 4) << 18` |
| 1 | 28:25 | level-of-detail bias |
| 1 | 29, 30, 31 | nearest mip, trilinear, linear (minification and magnification share bit 31) |
| 2 | 31:0 | texture-environment descriptor from the table at `mem:0x0843e8b4`, indexed by unit, format class and environment mode; its bit fields are not decoded |

Non-power-of-two textures are accepted below 16 texels as powers of two and
from 16 as multiples of 16; the rectangle-texture target (`0x84f5`) is level 0
only, nearest or linear, clamp only. The point-sprite coordinate replacement is
per-unit state, not part of these words.

**Texture sampling on the device (device test).** An 8 x 8 texture (texel `(x, y)` = R `32x+16`, G `32y+16`, B `0x80 + 8((x+y) & 7)`, A `0xff`)
in Morton order, nearest filtering, clamp, sampled by the 2-D textured quad (vertex colour white, stage 11 resident, state word 0 `0x22224e80`)
drew the rectangle (8, 4)-(40, 28) with 64 distinct texels in ARGB8888 (format 6), RGB565 (1), ARGB1555 (0) and ARGB4444 (2); texel `(7, 0)`
gave the frame-buffer word `0xfff01000` (R lane 0, G lane `0x10`, B lane `0xf0`), texel `(0, 7)` gave `0xff10f000`, texel `(5, 3)` gave
`0xffb07000` in ARGB8888 (ARGB1555 `0xfff71000`, `0xff10f700`, `0xffb57300`; ARGB4444 `0xffff1100`, `0xff11ff00`, `0xffbb7700`; the
smaller formats give the expanded 5- or 4-bit values). Sweeping one texel component over 0..255 with the others fixed (ARGB8888, 4 sweeps
of 64 texels): the texel's red value is delivered exactly (256 of 256) to the B lane (bits 23:16), its green value exactly to the G lane
(bits 15:8), and neither its blue value nor its alpha value changes any lane: the R lane (bits 7:0) stays 0 for every blue and alpha
value (including blue 255) and the alpha lane stays `0xff` for texel alpha 0..255. The blue component is therefore not delivered by the
2-D textured path with the texture word and environment word of the OS blit (colour-mask field 1, environment word `0x86086610`); the
colour-mask field and the environment word, varied in the next paragraph, account for it. LA88 (L in the red position) fills B lane and G lane with the luminance
(texel `(7, 0)` gave `0xfff0f000`, 8 distinct values over the grid) and again leaves R lane 0; A8 gave one value, `0xffffff00`, for every
texel (the alpha value does not appear as a gradient). State word 0 `0x22224f80` drew nothing.

**Colour-mask field and environment word (device test).** The same ARGB8888 texture and quad with texture word 0 bits 8:5 (colour mask) set to every value 0..15 and the environment word
(texture word 2) at the OS value `0x86086610`, one frame per value: each of the four bytes of the texel arrives in the same byte of the frame-buffer word (texel byte 0 = blue in the R lane, byte 1 = green in the G lane,
byte 2 = red in the B lane, byte 3 = alpha in the alpha lane; 64 of 64 texels exact for the three colour bytes), and **bit n of the colour mask removes byte n**: the byte reads 0 when its bit is set.

| Colour mask | R lane, bits 7:0 (texel blue) | G lane (texel green) | B lane (texel red) | alpha lane |
|---:|---|---|---|---|
| 0 | delivered | delivered | delivered | `0xff` |
| 1 (the OS value) | 0 | delivered | delivered | `0xff` |
| 2 | delivered | 0 | delivered | `0xff` |
| 4 | delivered | delivered | 0 | `0xff` |
| 8 | delivered | delivered | delivered | 0 |
| 3, 5, 6, 7, 9..14 | each lane whose bit is set reads 0, the others as in the first rows | | | |
| 15 | nothing drawn (completed, 0 pixels) | | | |

The blue (R lane) byte that was missing in every earlier textured frame is therefore the byte the OS value 1 of the colour mask masks; with mask 0 it is delivered exactly. The target was zero before the frame, so
whether a masked byte is written as 0 or left unchanged was not separated.
The test texture has alpha `0xff` in every texel, so the alpha lane `0xff` with mask bit 3 clear does not show that the texel alpha arrives (the earlier sweep of texel alpha 0..255 under the OS environment word left the lane at `0xff`).
Environment word (texture word 2) with colour mask 1, one nibble at a time (nibble 0 is bits 3:0) set to 0 or `f`, the OS value being `0x86086610`:

| Change | Result against the OS word |
|---|---|
| nibble 0 = `f` | alpha lane `0x80`; colour lanes unchanged |
| nibble 1 = `f` or nibble 2 = `f` | alpha lane 0; colour lanes unchanged |
| nibble 1 = 0, nibble 2 = 0, nibble 3 = 0, nibble 6 = 0 | same as the OS word |
| nibble 3 = `f` | G and B lanes: 5 distinct values (half of the pixels `0xff`), no longer the texel values |
| nibble 4 = 0 | G and B lanes `0xff` in every pixel |
| nibble 4 = `f` | G and B lanes: 4 distinct values |
| nibble 5 = `f`, nibble 6 = `f`, nibble 7 = 0 | G and B lanes 0 |
| nibble 7 = `f` | G and B lanes `0xff` |
| whole word 0 | G and B lanes `0xff`, alpha `0xff` |
| whole word `0xffffffff` | G and B lanes `0xff`, alpha `0xff` |
| seed word `0xd6887610` of the 3-D path | as the OS word |

(R lane 0 in all of these because colour mask 1 was used.) The environment word therefore selects how the colour lanes are formed from the texel (nibbles 3..7) and the alpha lane from
constants (nibbles 0..2 with a texel alpha that never varied): decoding of the nibble values beyond these single-nibble results was not done.

Wrap: with wrap code 0 (repeat) and texture coordinates 0..2 the 8 x 8 texture repeated exactly over the quad (16 x 16 sampled points
equal modulo 8); code `0xa` (clamp) is the default of the other runs. Linear filtering (word 1 bit 31) changed the sampled values at the
three probe texels (texel `(0, 7)` gave `0xff14f000` instead of `0xff10f000`) while the quad still drew all 768 pixels.

Mip levels: a 16 x 16 ARGB8888 texture with levels 16, 8, 4, 2, 1 each filled with its own colour, drawn on an 8 x 8 pixel quad
(minified by 2): mip field off (word 1 bits 30:29 = 0) showed level 0 over all 64 pixels; bit 29 (nearest mip) showed level 1, the
level the 2 : 1 minification selects, over all 64 pixels; bit 30 alone (trilinear) did not complete (geometry finished with status
`0x10`, then the render-done status never appeared within 200 ms); bits 30 and 29 together completed and showed level 0 (no level change from bit 29). One value per frame in every
completed case, so no blending between levels was seen.

PVRTC: texture word 0 format codes 8 and `0xe` with 16 words of pseudo-random data on a 32 x 24 pixel quad completed and drew all 768
pixels in blocks of equal value (48 and 24 pixel groups); the decoded pixels were not compared with a reference decoder. Two texture
units (state word 0 bits 16 and 19:17, second texture block, vertex layout with two coordinate pairs): the frame completed and drew
768 pixels with values that follow the product of the two images' components (the G lane was 0 where the second image's G is 0); the
combiner was not decoded. Stride-mode (non-power-of-two) textures and the other formats (`0xc`, `0xf` YCbCr) were not run.

## 13b. Drawing state on the device

Device tests of the drawing state. Unless a line says otherwise they used 3-D quads or 2-D fills through pass-through programs,
target format `0x14`, and the state packet whose viewport block was read one word late (section 13); every result is therefore stated
against the same picture drawn with the plain state of the same packet. Rectangles quoted below are the shifted-block rectangles
(x offset 0, x scale `w/2`, y offset `w/2`, y scale `h/2`), which the arithmetic of each case reproduces to the pixel.

**Target sizes and tile counts.** A 2-D fill with the rectangle inset by 5 and 3 pixels drew exactly (no pixel missing or outside) on
16 x 16, 32 x 16, 128 x 64 and 200 x 120 targets with both tile plans: the plan with macro tiles for core type 1 (4, 8 or 16 tiles per
macro tile; 16 x 4 tiles at 128 x 64, 25 x 8 at 200 x 120) and the plan for core type 2 (one macro tile; 26 x 8 tiles at 200 x 120):
60 of 60 (16 x 16), 220 of 220 (32 x 16), 6,844 of 6,844 (128 x 64) and 21,660 of 21,660 (200 x 120) pixels. The pixels written were exactly the fill rectangle, not whole tiles. 3-D quads at all four sizes
matched the shifted-block rectangle (16 x 16: x 0..5, y 2..13, 72 pixels; 200 x 120: x 0..74, y 55..119, 4,875 pixels) with both plans,
so neither the tile count nor the plan changes the drawn picture for these sizes.

**Which program residency a draw needs.** A 2-D fill (768-pixel rectangle) drew exactly (768 of 768) when stage 11 held the four
pass-through instructions, at any slot position tested (slots 0..3, 2..5, 101..104 and 120..123 with the constant base following the
slots), and drew nothing when: nothing had been loaded (after reset), only a stage-2 pass-through program was resident, or the stage-11
descriptor had been loaded and then erased (the descriptor `0xffffff00`); the erase persists across later frames until stage 11 is loaded again.
An empty scene (no primitive) draws nothing, with stage 11 resident or not: the frame buffer stays untouched, so a clear is a
full-target quad through stage 11, as in the OS.

**State word 0 (one bit flipped at a time from `0x22200e80`, depth function ALWAYS, blend on with source ONE and destination ZERO, 3-D quad
of constant colour `0xcb986633` on a 32 x 16 target).** Bits that changed the picture:

| Bit | Result |
|---:|---|
| 3 | nothing drawn |
| 5 | pixels `0xc0000000` (colour lanes 0, alpha `0xc0`) |
| 8 | nothing drawn (colour write off) |
| 10 | nothing drawn (depth function field 7 → 5, NOTEQUAL) |
| 16 | nothing drawn (the "two texture units" bit, with no second texture block sent) |
| 17 | pixels `0xff5a280a` (texture stage count 1 with no texture block sent) |
| 18 | the frame did not complete: geometry finished (`0x10`) and the render wait then ended with status `0x8` pending |
| 19 | the same as bit 18: geometry done, then status `0x8` for 200 ms, render done never raised |
| 25 | nothing drawn (blend off) |
| 29 | nothing drawn (source factor field 1 → 0, ZERO) |
| 31 | pixels `0x2a1f150a`: every lane of the quad colour multiplied by about 0.2, the factor `1 − source alpha` for source alpha 0.8 (source factor field 1 → 5) |

Bits 0..2, 4, 6, 7, 9, 11..15, 20..24, 26..28 and 30 left the picture identical (bits 9 and 11 make the depth function field 6 and 3, GEQUAL and
LEQUAL, which still draw; only NOTEQUAL, field 5 from bit 10, did not). Bits 17, 18 and 19 are the texture-stage count (state word 0 bits 19:17): flipped
from 0, bit 17 (count 1) drew the quad with the colour `0xff5a280a`, and bits 18 and 19 (counts 2 and 4) stopped the render in the same way (status `0x8`
pending), with no texture block sent in any of the three frames. Bits 20 to 23 were flipped one per frame, each frame after a fresh reset
(bit 21 is set in the base word, bits 22 and 23 clear it: smooth shading and fog bits with no fog parameters sent); each drew the same 128 pixels as the plain frame,
pixel for pixel. A stalled frame did not affect the next frame, which started from a reset.

**State word 1 (from `0xe0000000`, alpha function ALWAYS, alpha reference 0).** Only bit 31 changed the picture: nothing drawn, the
alpha function field 7 → 3 (LEQUAL) with reference 0 and quad alpha 0.8. Bits 30 and 29 (field 5 NOTEQUAL and 6 GEQUAL, both true for these values)
and all of the reference and combiner bits drew the same picture. The alpha-function field uses the GL comparison order (NEVER, LESS, EQUAL, LEQUAL, GREATER,
NOTEQUAL, GEQUAL, ALWAYS), as does the depth-function field (inferred from these three results; the other codes were not tried).

**Header payload (from `0x20000`).** Bits 0..16 and 19..26 left the picture unchanged (bit 17 cleared as well). Bit 18 flipped drew nothing (the bit is part of the cull / front-face selection, bits 18 and 19, above); bit 27
flipped made the geometry never complete (status `0x100` seen, `0x10` never; 200 ms) and the frame was lost.

**Primitive types.** The same six clip-space vertices `(-.6, .6)`, `(-.6, -.6)`, `(0, .6)`, `(0, -.6)`, `(.6, .6)`, `(.6, -.6)` were sent under
each header; rasterising the six vertices as a triangle strip, fan and list with pixel-centre sampling in the shifted block gives 190, 120 and 145
pixels, and the unit drew **190 pixels with header 4, 120 with header 5 and 145 with header 7**: header 4 is a triangle strip,
header 5 a fan and header 7 a list. The 3- and 4-vertex primitives of that frame lay at x <= 0 (outside the target after the shift) and drew nothing.
A second set of frames used the packet with exactly the words its mask selects and four vertices at the corners of a 32 x 16 pixel rectangle inside a 64 x 32 target
(pixel positions (16, 8), (16, 24), (48, 8), (48, 24) in the order sent: upper left, lower left, upper right, lower right), varying the vertex count of one primitive:

| Header | Vertices | Pixels drawn | Covered area (end coordinates exclusive) |
|---:|---:|---:|---|
| 4 | 4 | 512 | the whole rectangle, x 16..47, y 8..23 |
| 4 | 3 | 256 | the triangle of vertices 0, 1, 2 (x 16..46, y 8..23) |
| 5 | 4 | 384 | triangles (0, 1, 2) and (0, 2, 3): three quarters of the rectangle, the fan around vertex 0 |
| 5 | 3 | 256 | one triangle |
| 7 | 4 | 256 | one triangle: the fourth vertex of a list does not complete a triangle and is not drawn |
| 7 | 3 | 256 | one triangle |
| 6, width word 2.0 | 2 | 64 | one segment from vertex 0 to vertex 1: 4 pixels wide (x 14..17), 16 long (y 8..23), so the width word is the half width |
| 6, width word 2.0 | 4 | 246 | connected segments 0-1, 1-2, 2-3, bounding box x 14..49, y 6..25 |
| `e`, size word 4.0 | 1 | 64 | an 8 x 8 square centred on the vertex (x 12..19, y 4..11), so the size word is the half extent |
| `e`, size word 4.0 | 4 | 256 | four separate 8 x 8 squares, bounding box x 12..51, y 4..27 |

Header 6 with four vertices is a line strip of three connected segments: three segments of width 4 cover about 244 pixels with a bounding box from y 7 to 24 (246 seen);
two independent segments (0-1 and 2-3) would cover 128 pixels with y 8..23, and a closed loop about 344. The earlier frame with a line header and four vertices outside the
target (20 pixels at x 0..1, y 22..31, the part of a vertical segment at x = 0 inside the target) fits both a list and a strip and does not separate them.
Header `e` with point-size word 4.0 drew nothing for one outside vertex and, for four vertices, 32 visible pixels (x 0..3, y 18..25), the right half of an 8 x 8 square centred on the point at x = 0.
None of the headers stalled the core.

**Primitives per frame.** Frames with one primitive completed in every test. Frames with two primitives completed when a state packet (mask 1, state word 0 alone) preceded the
second primitive (145 frames of the blend, logic-op and colour-write series). Frames of 2, 3, 4, 6, 8 and 12 identical full-target quads sent without a state packet between them, 8 and 160 small quads
(14 words each), the two-quad depth frames of the first round, three quads and two quads with no marker did not complete: status 0 and no geometry done for 200 ms or more, the FIFO occupancy field 0 at the end (the core had taken the stream).
In these scenes the number of quads, the size of the parameter memory (3, 7 and 31 pages) and pacing of the FIFO writes made no difference to the result. The common factor of the frames that stall is
two or more primitives with no state packet between them; the common factor of the frames that complete is one primitive, or a state packet before the second. Which part of that packet matters was not separated.

**Perspective divide and clipping.** A program output position `(x, y, z, w)` of the box +-0.5 with `w` = 2 drew a quarter of the pixels of the
`w` = 1 box (32 against 128), with `w` = 0.5 four times as many (512, clipped at the target edge): the hardware divides x and y by w. `w` = -1 and
`w` = 0 drew nothing (a box symmetric about the origin would show a sign flip as a picture, so negative w is rejected). `z` = +5 and -5
with `w` = 1 drew the same area as `z` = 0.5, and `z` = 3 with `w` = 2 the same as the `w` = 2 box: no pixel was rejected by comparing z with w. Vertices outside +-1 (boxes of +-2 in x, and +-2 in x and y)
drew up to the target edge and no further.

**Output `o5` and the plane-enable bits.** A program writing the position, a colour and the output `o5` (the other three lanes +1 and one lane set to -1,
or all four -1 or +1) was drawn as a 32 x 16 pixel quad with the output word `0xf0020004`, with and without a plane-enable bit `1 << (20 + k)`:

| `o5` lane negative | no enable bit | bit 20 (k = 0) | bits 21..25 (k = 1..5) |
|---|---|---|---|
| x (lane 0) | nothing drawn | nothing drawn | nothing drawn |
| y (lane 1) | nothing drawn | nothing drawn | nothing drawn |
| z (lane 2) | drawn (512 px) | nothing drawn | drawn |
| w (lane 3) | drawn | drawn | drawn |
| all four | nothing drawn | nothing drawn | nothing drawn |
| none (all +1) | drawn | drawn | drawn |

So a negative x or y lane of `o5` removes the primitive without any enable bit; the z lane does so only with bit 20 set; the w lane never does alone, and enable bits 21..25
did not change any lane's result against the frame without an enable bit. The earlier result (all four lanes -1 draws nothing for every k) is therefore caused by the x and y lanes
and does not show that each of bits 25:20 enables a plane fed by `o5`. Which output or lane each plane reads, and what consumes `o5` x and y, is not established
(only `o5` was written besides position and colour).

**Depth buffer.** The registers `0x674` (address of a depth buffer), `0x6dc` (`0x3f800001`), `0x610` (three values: `0x30003`; `(tiles across − 1) << 7 | 3`; the same with 2 in the low field)
and bit 19 of `0x85c` were set together for the first frame with the depth test off. In all three variants the frame did not complete:
the new-context wait ended (`0x100`), the geometry-done event never came, and the status was 0 after 200 ms. Each register was then written alone (normal values `0x6dc` = 1,
`0x674` = 0, `0x610` = `0x30001`, `0x85c` bit 19 clear): `0x6dc` = `0x3f800001`, `0x674` = an address in the memory arena, `0x85c` bit 19 set and `0x610` = `0x30003` (the first
of its three values), each on a freshly reset core in a frame of two 3-D quads at z 0.3 and 0.7 with the depth function field ALWAYS; each of the four (`0x6dc`, `0x674`, `0x85c` twice, `0x610` once) ended the same way: status `0x100`
at once, no geometry done, status 0 after 200 ms. The two quads of these frames follow each other with no state packet between them, the pattern that does not complete
in other frames with all depth registers at their normal values (see "Primitives per frame" above), and no frame of this scene with unchanged depth registers was run, so the series does not show that
the registers are the cause. The depth test itself (compare functions, writes, clear) has not been seen working.

**Anti-aliasing.** With the OS's anti-aliasing register set (size words doubled, `0x654`/`0x658` doubled less one, `0x644 = 0xc`, `0x61c = 0x2000f`,
`0x85c` bits 1 and 2) on a 32 x 16 and a 64 x 32 target, with the mode registers (`0x644`, `0x61c`, `0x85c` bits) on a target of twice the size, and with only `0x644 = 0xc` on the plain target,
the frames completed and drew nothing at all (the plain frame drew its 43 and 175 pixels in one colour with no intermediate values). No coverage blending was seen in any
variant; `0x644 = 0xc` alone already blanks the picture. A plain frame with the exact-word packet drew a quad with slanted edges (corners (-.6, .5), (-.6, -.7), (.7, .6), (.5, -.6)) on 32 x 16
as 185 pixels of one colour and 327 untouched pixels (two distinct values, no partial coverage at the edges).

**16-bit frame buffers (format codes `0x01` and `0x13`).** Both draw 2-D fills and 3-D quads (288 pixels on 64 x 32 in the shifted block), with the channel order of the 32-bit
format starting at the low bits: R in the lowest bits.

| Code | Layout | Red fill | Green fill | Blue fill | White | Evidence |
|---:|---|---|---|---|---|---|
| `0x01` | 5-6-5, R bits 4:0, G bits 10:5, B bits 15:11 | `0x001f` | `0x07e0` | `0xf800` | `0xffff` | quad colour (0.2, 0.4, 0.6, 0.8) gave `0x9b26` = B 19, G 25, R 6 |
| `0x13` | 4-4-4-4, R bits 3:0, G bits 7:4, B bits 11:8, A bits 15:12 | `0xf00f` | `0xf0f0` | `0xff00` | `0xffff` | same quad gave `0xc963` (A 12, B 9, G 6, R 3); a fill of alpha 0.5 gave alpha nibble 8 |

(2-D fills of vertex word `0xffff0000` etc. mean R, G, B of the vertex word as in format `0x14`.) Code `0x01` has no alpha bit.

**Blending, alpha test, logic op, colour write.** In the single-quad frames above, blend on (bit 25) with source ONE and destination ZERO reproduces the quad colour, source code 0 (ZERO) draws nothing,
source code 5 multiplies by about 1 minus the quad alpha, colour write off (bit 8) draws nothing and alpha function LEQUAL (field 3) with reference 0 rejects alpha 0.8. Frames with two overlapping quads
(a 64 x 32 target; the destination quad of colour `0xff3366cb` first, the source quad of colour `0xffbf8040` second, 120 pixels of overlap) measured the rest; the state packet before the second quad had mask 1 (state word 0 only):

- **Alpha test** (state word 1 = alpha function in bits 31:29 and reference `0x80` in bits 28:21; state word 0 `0x22200e80 | 1 << 14`; the source quad alone, alpha `0x40` or `0xc0`, 420 pixels when drawn): function 0 drew nothing for either alpha; 1 (LESS) and 3 (LEQUAL) drew only alpha `0x40`;
  2 (EQUAL) drew nothing; 4 (GREATER) and 6 (GEQUAL) drew only alpha `0xc0`; 5 (NOTEQUAL) and 7 (ALWAYS) drew both. This is the GL comparison order with an 8-bit reference compared against the vertex alpha. The alphas
  were never equal to the reference, so LESS against LEQUAL and GREATER against GEQUAL are not told apart.
- **Blend factors.** Source field (bits 31:29) values 1, 3, 5, 7 (bit 29 is set in the base word, so even values were not sent) against destination field (bits 28:26) 0..7, at source alpha `0x40` and `0xc0`: all 128 combinations
  left the overlap pixel equal to the source colour with the source alpha in the alpha lane (`0x40bf8040` and `0xbfbf8040`, the colour byte `0xc0` is stored as `0xbf`), that is the base state's source ONE and destination ZERO: no factor field in the
  second packet changed the overlap.
- **Logic op** (bit 30 with the operation in bits 29:26 for 0..15, bit 13 set): all 16 values left the overlap equal to the source colour (COPY). **Colour write** off (bit 8) in the same packet left the source quad drawn.

Blend factors, logic op and colour write off showed no effect when carried by a mask-1 packet before the second of two primitives, although each changes the picture when
set in the first packet of a one-primitive frame (the single-bit frames above); the alpha test did take effect when carried by a packet with words 0 and 1 before a single primitive.
Whether a state packet between primitives is applied, and from which primitive on, was not separated, so the factor codes against a non-empty destination, the logic-op field and the partial
colour mask are not measured.

## 14. Command queue and worker threads

**Window B queue.** `MBX_FifoSubmitCallback` (`mem:0x08299b10`, `file+0x2c838c`) computes free
space from the status register:
`free bytes = 4 · (0x7b − ((status >> 16) & 0xff)) − reserved`. A submission
needs room for its payload plus `0x1c` bytes; published free space is capped
at `0x174`. The payload is copied with `MBX_FifoWrite` (`mem:0x082a2044`, `file+0x2d08c0`) and
followed by a seven-word tail from `mem:0x084526cc`: `f0000000` then six
`70000000`. A separate power path writes `1` to window C and then `f0000000`
to window A.

**Power callbacks.** `MBX_PowerBefore` (`mem:0x0829a280`, `file+0x2c8afc`) and `MBX_PowerAfter` (`mem:0x0829a3c8`, `file+0x2c8c44`) are the before and after callbacks of the OS's power-state change list (registered at the end of device initialisation), not per-job wrappers; see the [driver walk-through](submission-driver.md#2-initialisation-and-power).

**MBXFlushThread.** Created by `mem:0x082a2ce0`; the worker
`mem:0x082aed8e` runs the GL requests (draw, clear flush, swap) that callers queue in a 16-entry ring and block on; its work cases are dispatched through a byte-table switch. The hardware render job is submitted by the command pump from the interrupt handler, not by this thread.

**MBXFlipHandlerThread.** Created by `mem:0x082a4334`; the worker
`mem:0x082b0d3e` consumes an eight-entry ring of two-word records
`{window, frame}` and calls the window object's method at vtable `+0x28` for
each, then clears the record and advances modulo 8. The records come from
command handler 2, `MBX_FlipCallback` (`mem:0x08299c24`). The whole path from
the swap call to the panel is section 15.

## 15. Presentation: from the swap to the panel

A GL frame is not copied. The GPU renders into one frame of a two-frame pool,
and the display controller (CLCD, `0x38900000`) is pointed at that same buffer.

1. `EGL_SwapBuffers` (`mem:0x08332768`, `file+0x360fe4`) calls
   `GLES_SwapFlush` (`mem:0x0831a7fc`) → `GL_QueueFlushRequest`
   (`mem:0x081a12f0`) → `MBXFlushQueue_PushSwap` (`mem:0x082eb8d4`): a swap
   request goes to the flush thread's queue and the call waits until the thread
   has run it. The thread ends the scene (`VGP_EndTargetGeometry`,
   `mem:0x082b46b8`); the render job was created when the frame's geometry was opened (`mem:0x082c1a88`) and its register pairs are written from the interrupt handler after geometry done.
2. `EGL_SwapBuffers` then calls the window object's vtable `+0x18`,
   `EGLWindow_PostFrame` (`mem:0x082ebb7c`), which calls
   `MBX_SubmitFlipCommand` (`mem:0x0823b02a`): command `{0x10, state, window,
   frame}`, handler index 2, in the **same command ring** as the render job and
   with the frame's resource as an input, so it runs only after the render has
   finished with that frame.
3. `MBX_CmdDispatch` runs `MBX_FlipCallback`, which pushes `{window, frame}`
   into the flip ring (`MBX_FlipRingPush`, `mem:0x082a4314`).
4. `MBXFlipHandlerThread` calls the window's vtable `+0x28` (vtable
   `mem:0x085019ac`, entry `+0x28` = `0x082d92c7`): `EGLWindow_DeliverFrame`
   (`mem:0x082d92c6`) hands the frame to the window's display sink and releases
   its own reference.
5. The sink: `DispNative_PresentFrame` (`mem:0x0833a098`) →
   `DispMgr_PresentFrame` (`mem:0x08258908`) → the CLCD driver's
   `DispClcd_PresentFrame` (`mem:0x082917a4`, vtable `+0x54`; the layer is
   switched on through `+0x24`). The frame becomes the layer's pending frame; a
   newer one before the next update replaces it and the older is released.
6. `DispClcd_ProgramRegs` (`mem:0x081f0e40`, `file+0x21f6bc`) is the first
   hardware write:

| Register | Value |
|---|---|
| `0x38900024` (layer 0) / `0x38900044` (layer 1) | frame address & `0x7fffffff` (the frame object's own buffer) |
| `0x38900004` | `\|= 0x10` (layer 0) / `0x20` (layer 1) to enable; cleared when the layer is hidden |
| `0x38900020` / `0x40` | layer control: format, rotation, direction (when the layer is dirty) |
| `0x38900028` / `0x48` | pitch |
| `0x38900030` / `0x50` | width << 16 \| height |
| `0x38900034` / `0x54` | x << 16 \| y |

7. The CLCD interrupt (VIC source 14) callback `DispClcd_IrqBody`
   (`mem:0x0829cd02`) starts at most one panel update per 10 ms, and none while
   `0x3830008c & 3` is non-zero: `LcdPanel_BeginGram` (`mem:0x082ae27c`)
   writes `0x38300080 = 1`, sends the panel window commands, then
   `0x38300080 = 0`.
8. `DispClcd_ReleaseTask` (`mem:0x08291960`) then makes the pending frame the
   shown frame and returns the previously shown frame to the pool.

**Buffers.** `EGL_CreateDisplayBufferPool` (`mem:0x083344c0`, at
`eglInitialize`) → `DispMgr_CreateFramePool` (`mem:0x08212e0e`) creates two
frames (three only for one configuration value), each a `FrameBuf_Ctor`
(`mem:0x0832e900`) object whose pixels come from the "GKPrivate" heap
(`0x320060` bytes, page aligned) and are registered with the GPU's page
table. The CPU address is stored with bit 31 set (the uncached alias); the CLCD
gets it without bit 31; the GPU gets the device address from
`MBX_AddrToDevice` (`mem:0x082cb9a0`), the page-table lookup of section 8.
Acquiring a frame blocks while both are in use; `EGL_SwapBuffers` has no
vertical-sync wait of its own. The window's format comes from the frame's
pixel enum: 8 → code 1 (2 bytes per pixel, the display default), 9 or 10 →
code `0x14`; code `0x13` is never produced for a window.

**Which layer.** Every GL view is created through one routine
(`mem:0x0827c700`, the only caller of `eglCreateWindowSurface`) from a
descriptor holding the pixel enum, size, position, display type (`+0x24`),
layer group (`+0x25`) and frame count (`+0x27` = 5 gives three frames). The
views that own a frame pool all use type 1, group 1, i.e. **CLCD layer 1**
(`0x38900040`–`0x54`, enable bit `0x20`), RGB565, 376 × 240 landscape: Cover
Flow (`mem:0x080b59b4`, three frames) and two 376 × 240 two-frame views
(`mem:0x0812e558`, reached from the Photos code, and `mem:0x08111574`). Views
with enum 9 (the 4-byte format), the camera's 640 × 480 view and the UI layer
renderer create no pool of their own. Layer 1's control word for these frames
is `0x00e00480` (computed from `DispClcd_ProgramRegs` with the GL pool's
settings: bits 23/22 rotation and direction, bits 15:8 = 4 for RGB565, low
byte `0x80`); the meaning of the low byte is not shown by the code.

So the MBX and the display meet at one buffer: the frame buffer address in
render register `0x65c` (device address) and in CLCD `0x38900024`/`44`
(physical address) are the same memory.

## 16. Unknowns

- **Header payload and state words** (GPU-Q32): measured one bit at a time (section 13b; state word 0 bits 20..23 change nothing in a flat-colour frame, bit 19 stops the render like bit 18).
  Open: what bits 3, 5 and 17 do (they change the picture, mechanism not separated), the fields of the texture environment word beyond the single-nibble results of section 13a, and the bits that
  only matter with other state (fog parameters, partial colour mask). The writers of the header and state fields are in the GL state code.
- **Render register constants** (`0x614`, `0x618`, `0x61c`, `0x854`, `0x858`),
  and the writer of the device-limits word whose low two bits select
  anti-aliasing together with GL_MULTISAMPLE (on by default; the EGL
  configuration table at `mem:0x08431790` lists 2- and 4-sample configurations).
- **Pixel formats**: code `0x13` is unreachable in this OS (both surface classes map their pixel enums to kind 0
  or 2 only); on the unit both 2-byte formats draw (section 13b).
- **Depth buffer** (GPU-Q16): the test works inside one frame with `0x6dc = 0x3f800001` (LESS shows the nearer of two quads in both draw orders; unwritten, LESS draws nothing and GREATER draws everything; no depth word reached memory; nothing carries to the next frame); `0x674`, `0x85c` bit 19 and `0x610` in two forms change nothing and `0x610 = (tiles across - 1) << 7 | 3` blanks every frame. Open: any memory buffer and its format, other functions, the role of the `0x6dc` value and bit 0. **Blending, logic op** (GPU-Q17): alpha-test
  functions 0..7 measured; blend factors against a non-empty destination, logic-op codes and partial colour mask not (a state packet between two primitives showed no effect). **Anti-aliasing** (GPU-Q21): `0x644 = 0xc` blanks the picture; no coverage blending seen.
- **Primitives per frame**: frames of two or more primitives without a state packet between them did not complete (section 13b); whether a state packet or another word is what lets the second primitive complete, and how many
  primitives a frame can hold, are open. The parameter-memory tests (GPU-Q25) are confounded by this, except the paced ones, which raise `0x20` after 67 quads at 3 pages and 134 at 5 pages.
- **Textures** (GPU-Q15, GPU-Q19): the colour-mask field (bits 8:5 of texture word 0) is a per-byte mask and accounts for the blue byte; open: whether the texel alpha arrives (the test texture had alpha `0xff` everywhere),
  how the environment word's nibbles combine, masked bytes written as 0 or left unchanged; trilinear
  (bit 30 alone) stops the core; PVRTC and two-unit output not compared with a reference; stride-mode textures and YCbCr not run.
- **Primitives and clipping** (GPU-Q30, GPU-Q31): fractional pixel coverage of triangle edges; line ends and joins; what the plane-enable bits 21..25 read (`o5` x and y clip with no enable bit, z with bit 20, w never alone; `o4`, `o6`, `o7` never clip; a write to `o8` draws nothing).
- **Events** `0x200`, `0x400` (which condition), `0x8000` (GPU-Q22); the blocks at
  `0x39400000` and `0x3d500000` (GPU-Q23).
- **Presentation**: CLCD layer z-order and blending against the UI layer; the low byte of the layer control word.
- **Device behaviour**: timing, and every result above that is not marked device test. The remaining renderer questions are listed in
  [capabilities](capabilities.md#12-open-questions).

## 17. Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Register block and windows at `0x3b000000`/`0x3b800000`/`0x3ba00000`/`0x3bc00000`, sizes `0x4000`/`0x200000` | `osos mem:0x082900fc` | observed | device initialiser and mapping stubs `0x08249214/6` | per-window semantics beyond those used |
| No MBX firmware or microcode upload | `osos mem:0x082900fc`, `0x082df920`, `0x08299d58` | observed (bounded) | bring-up, parameter set-up and submit paths | an image-wide search for bulk writes into `0x3b000000`–`0x3bdfffff` was not done |
| Clock bits 7/6/5 of `0x3c500068`, active low | `osos mem:0x08551d20..0x08551d67`, `0x220002f4`, `0x082561ec` | observed | clock table and setters | frequencies |
| MBX interrupt is source 53 = VIC1 bit 21 | `osos mem:0x082a19ac` passes `0x35`; enable routine `0x2200661c` uses table `+0x4` = `0x38e01010` | observed | install path | trigger mode |
| Handler table at `0x2200e914`, entry 53 at `0x2200e9f0` = `0x082a8071` | `osos mem:0x22006600`, `0x22006694`, `0x220065c8`, literal `0x082a19dc` | observed | install routines | — |
| VIC vector slots hold source numbers | `osos mem:0x22006694` | observed | table initialiser | — |
| Dispatch: VIC0 then VIC1 status → vector → `irq_table[2+n]` → side clear → end of interrupt | `osos mem:0x22004888`, `0x2200239c`, `0x22006638` | observed | IRQ entry and dispatcher | end-of-interrupt literal's meaning |
| Trampoline walks records at `0x085514d0`, calls `+0x1c(+0x20)`, next at `+0x30` | `osos mem:0x082a8070` | observed | trampoline | other records on the list |
| Device record callbacks at `+0x10..+0x1c` | `osos mem:0x0828ac00`, literals `0x0828ac1c` | observed | registration routine | destroy and device callback bodies |
| Identity forms, parts `0x910`/`0x930`, tile geometry 8 × 16 | `osos mem:0x08299ff4`, `0x082900fc`, `0x082e072c` | observed, executed | identity probe, initialiser, tile grid | the unit's real identity |
| 16 reset cycles, `0x85c = 0x80`, mask `0x8775`, bus words last | `osos mem:0x082900fc` | observed, executed (services stubbed) | initialiser | effect of the bus words |
| Parameter set-up registers and order | `osos mem:0x082df920` | observed, executed | set-up routine | physical acceptance |
| Seed words | `osos mem:0x082e0898` | observed, executed | seed routine | meaning of each word |
| Context registers and masks | `osos mem:0x081cd060`, `0x081c78e4`, `0x082f0744` | observed | three transfer paths | load/store naming |
| Handler event cases and acknowledgements | `osos mem:0x083ac144` | observed | main handler | helpers' internals; bit `0x8000` |
| Window B free-space formula and tail | `osos mem:0x08299b10`, data `0x084526cc` | observed, executed | submit callback | full packet meaning |
| Twenty render pairs and order | `osos mem:0x081e35e0` via `0x082c1a88`, `0x08299d58` | observed, executed | no-AA, no-depth branch | field meanings |
| Header opcodes 4/5/6/7/`e`, clip `0x10000010` | `osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`, `0x081c66a0`, `0x081daef2` | observed, executed | header builders | header and vertex field meanings |
| Flush and flip workers | `osos mem:0x082a2ce0`, `0x082aed8e`, `0x082a4334`, `0x082b0d3e` | observed | constructors and workers | all switch cases; flip receiver |
| Bus words `0x3d500400 = 7`, `0x3d500404 = 0` | `osos mem:0x082900fc`, literal `0x082904c4` | observed | initialiser | block identity |
| Geometry and render register values and fields | `osos mem:0x081e35e0`, `0x082c1a88` | observed; some field meanings inferred | plan builder and per-draw edits | constants `0x614`/`0x618`/`0x61c`/`0x854`/`0x858`; AA switch writer |
| Format codes 1/`0x13`/`0x14` are 2/2/4 bytes per pixel | `osos mem:0x0819a25c` (stride shifts), `0x0824b464` | observed | surface-info query | channel order |
| Event `0x1` pumps the command rings; `0x20` acks itself and continues the job; `0x400` notifies a listener | `osos mem:0x0822d99c`, `0x0829a21c`, `0x0829a0b4` | observed | handler helpers | conditions behind `0x400`, `0x200` |
| No reader of the `0x200` flag; nothing tests `0x8000` | `osos mem:0x0821ca4c` callers, MBX routines | observed (bounded) | generic waiter callers and MBX routines | code outside the MBX routines |
| `0x39400004` and `0x3d5004xx` have no other users | literal searches | observed (bounded) | whole OSOS image; other images for `0x3940xxxx` | block identities |
| Window A packet kinds, state-update mask and word counts | `osos mem:0x081dbeb4`, `0x08228222`, `0x0822190c` callers | observed | every caller of the two copy loops | meanings of most state words |
| Vertex words: CPU-written, fixed attribute order, ≤ 13 words | emitter table `osos mem:0x0843e814` | observed (20 of 32 emitters); inferred for the rest | emitters and record builders | — |
| No VGP Lite bypass bit | state flush, output selection, 2-D draw paths | observed (bounded) | listed paths | hardware behaviour without a program |
| Flip records come from command handler 2 | `osos mem:0x08299c24`, `0x082a7c08`, `0x082a4314` | observed | producer and registration | receiver class |
| The MBX has its own MMU: 8 directory words at `0x3b001000`, control `0x3b001020`, page flush `0x1024`/`0x1028` | `osos mem:0x082ace28`, `0x082acd74`, literals `0x084526e8` | observed | map and flush routines | page-table entry flag bits |
| Register `0x840` = context buffer device address | `osos mem:0x081e35e0`, `0x082df608` | observed | plan builder and target allocation | — |
| Header payload, state words 0/1, seed control words | `osos mem:0x082c1624`, `0x082c23a4`, `0x082c107c`, `0x082c0fc0` | observed | the GL state writers | header bits 17, 20–26, 28–31; viewport word order |
| Swap → flush request → flip command in the render job's ring → flip thread → window `+0x28` → display sink → CLCD layer address | `osos mem:0x08332768`, `0x082ebb7c`, `0x0823b02a`, `0x08299c24`, `0x082d92c6`, `0x082917a4`, `0x081f0e40` | observed | the call chain of section 15 | application layer overrides |
| No copy: the CLCD scans out the GPU's frame | `osos mem:0x081f0e40` (`0x38900024` = frame address) | observed | chain from the flip to the register write | — |
| Two-frame pool from the GKPrivate heap; CPU address with bit 31; GPU address through the page table | `osos mem:0x083344c0`, `0x08212e0e`, `0x0832e900`, `0x082cb9a0` | observed | pool, frame and address routines | third-frame configuration use |
| Panel update at most once per 10 ms from the CLCD interrupt | `osos mem:0x0829cd02`, `0x082ae27c` | observed | interrupt callback | — |
| GL views with their own frames use CLCD layer 1, RGB565, 376 × 240 | `osos mem:0x0827c700` and its callers, Cover Flow `0x080b59b4` | observed | the six callers of the view routine | layer blending |
| Texture formats, Morton order (y lowest), unit block words 0/1 | `osos mem:0x08334de0`, `0x082c1648`, `0x082cf230`, `0x082e0c2e`, `0x081d8e76` | observed; order executed | the texture paths listed in section 13a | word 2 bit fields; word 0 bit 13 |
| Viewport block order and formulas | `osos mem:0x0825a8c4`, glViewport `0x08142b6c` | observed, executed | builder and setter | hardware w divide (inferred) |
| Unit identity: form 2, core type 2, revision 3, major 1, minor 5 | `+0xf00` `0x01020003`, `+0xf10` `0x01010504` | device test | one unit | other units |
| Parameter set-up raises status `0x40`; new context `0x100`; geometry done `0x10`; render done `0x4c`; GPU MMU control reads `0x01010001` after enable and flush | status values at each wait; MMU word | device test | 2 set-up runs, 13 ladder frames, 22 program frames | the `0x80` event source; bit 24 meaning |
| Empty clear draws nothing; 2-D fill draws only after the stage-11 program is resident (768 of 768 pixels exact); frame-buffer word = A:B:G:R | 3 clears, 3 fills without and 1 fill with the stage-11 program | device test | 32 x 16 and 64 x 32 targets, format `0x14` for the fills | formats `1`/`0x13` fills |
| A 3-D pass-through quad covers exactly the rectangle the viewport formulas give (e.g. x 4..27, y 2..13 on 32 x 16; 1,152 pixels on 64 x 32), no half-pixel bias, both tile plans, when the state packet has exactly the words its mask selects | 3 half-sizes, 2 off-centre boxes, 3 viewport scales, 2 sizes, 2 plans, 2 packet forms (mask `0xb3` with 10 words; mask `0xf3` with 11) | device test | whole-pixel edges only | fractional-edge coverage |
| One extra zero word before the viewport block shifts it by one word and quarters the quad; the shifted block reproduces every drawn rectangle | 8 scenes per size and plan, all matched (the unmatched prediction was a negative area and nothing was drawn) | device test | packet with mask `0xb3` and 11 words | — |
| Mask bit 6 with the `+0xe0` word = 0 is read: an oversized quad on 64 x 32 lost rows 24..31 | 2 plans | device test | one scene | meaning of `+0xe0` |
| 2-D textured quad: texel red to B lane and green to G lane (256 of 256 exact), blue and alpha not delivered with the OS words (R lane 0, alpha lane `0xff`), in ARGB8888, RGB565, ARGB1555 and ARGB4444; LA88 puts L in both lanes; A8 gives one value; `0x22224f80` draws nothing | 5 sweeps of 64 texels, 4 format frames | device test | OS blit texture and environment words | texel alpha delivery |
| Repeat wrap works; the linear bit changes sampled values; mip bit 29 selects the level the 2 : 1 minification names; bit 30 alone stalls the core; bits 30 + 29 show level 0; formats 8 and `0xe` draw 768 pixels; two units draw | 9 frames | device test | one texture size, one quad size | trilinear blend, PVRTC decode, combiner |
| Both 2-byte frame-buffer formats draw: `0x01` = R 4:0, G 10:5, B 15:11; `0x13` = R 3:0, G 7:4, B 11:8, A 15:12 | 6 fills and 1 quad per format | device test | 64 x 32 | — |
| Tile plan and size: 2-D fills exact at 16 x 16 to 200 x 120 with both plans; 3-D picture the same for both | 8 size and plan frames | device test | up to 25 x 8 tiles | larger targets |
| 2-D fills need stage 11 resident (any slot position tested); a stage-2 program, an erased descriptor or nothing draws nothing; an empty scene draws nothing | 8 frames | device test | 64 x 32 | — |
| State word 0 bits 3, 5, 8, 10 (NOTEQUAL), 16, 17, 25, 29, 31 change the picture, bits 18 and 19 stop the render (status `0x8`); bits 20..23 change nothing in a flat frame; word 1 bit 31 (alpha function 3) rejects; payload bit 18 draws nothing, bit 27 stops the geometry | 32 of 32 bits of state word 0, 32 of state word 1, 28 of the payload | device test | one flat-colour scene; bits 21..23 (smooth shading, fog) with no other state | what bits 3, 5, 17 do |
| Header 4 = triangle strip (190 px), 5 = fan (120 px), 7 = list (145 px) with six vertices; with 3 and 4 vertices inside the target: header 4 draws 256 / 512 px, 5 draws 256 / 384, 7 draws 256 / 256 (a list ignores a leftover vertex); header 6 with four vertices draws connected segments (246 px), with two vertices one segment of width 2 x the width word; `e` points are independent squares of side 2 x the size word; none stalls | 13 + 11 frames, rasteriser comparison | device test | one rectangle of vertices | line joins and ends |
| The hardware divides x and y by w (w 2: 0.25, w 0.5: 4x); w <= 0 draws nothing; no z-versus-w rejection; negative `o5` lanes x and y remove the primitive with no enable bit, lane z only with enable bit 20, lane w never alone; enable bits 21..25 changed nothing; `o4`, `o6`, `o7` never clip with any bit; a write to `o8` draws nothing | 10 divide frames, 12 + 42 + 31 scripts of plane frames | device test | one program writing one output | what bits 21..25 read |
| Depth registers `0x674`, `0x6dc`, `0x610` and `0x85c` bit 19: set together (3 variants) and each alone (7 frames), a two-quad frame never completes (status `0x100` then 0); the same two-primitive form without a state packet stalls with normal depth registers; with one primitive per frame and with a mask-1 packet and marker between two quads (46 + 28 frames, all completed) `0x6dc = 0x3f800001` makes the depth test work inside the frame; AA registers: frames complete, nothing drawn; a plain slanted quad has no partial coverage | 3 + 7 + 8 + 1 + 74 frames | device test | no memory buffer seen | other depth functions, any buffer format |
| Texture colour-mask field (word 0 bits 8:5): bit n set zeroes byte n of the result (mask 0 delivers texel blue in the R lane, 8 zeroes alpha, 15 draws nothing); the OS value 1 is the missing blue; environment nibbles 0..2 change the alpha lane only, nibbles 3..7 the G and B lanes | 16 mask frames, 17 environment frames | device test | ARGB8888 texture with alpha `0xff` everywhere | texel alpha delivery, nibble decoding |
| Two-primitive frames: complete with a state packet before the second (145 frames, and 28 with a mask-1 packet and marker); 2 to 160 quads without one do not (status 0, FIFO drained) at 3, 7 and 31 pages, paced or not; three quads and two quads with no marker do not either | 173 completed frames; stalled frames in 19 scripts and 22 further frames | device test | quad counts 1, 2, 3, 4, 6, 8, 12, 160; one vertex layout for the stalls | whether the state packet or something else lets the second primitive complete |
| Alpha test: functions 0..7 in the GL order against reference `0x80` (word 1 bits 28:21) with alpha `0x40`, `0xc0`; a mask-1 packet before a second primitive changed no blend factor (128 combinations), logic op (16) or colour write | 16 + 128 + 17 frames | device test | alpha never equal to the reference | blend factors, logic op, partial mask against a destination |
| `+0xe0` never written; state bit 21 constant; header bit 17 = `0x20000` at bind | `osos mem:0x082c0a86` and the state writers | observed (bounded) | GL state code | — |
