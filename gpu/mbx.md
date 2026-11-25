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
14. [Command queue and worker threads](#14-command-queue-and-worker-threads)
15. [Unknowns](#15-unknowns)
16. [Finding ledger](#16-finding-ledger)

Evidence words: **observed** = read from the image (code or data);
**emulated** = the original instructions executed under a CPU emulator with
controlled inputs; **inferred** = an interpretation of observed facts. No
statement on this page is a device measurement: no MBX register has been read
on hardware.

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

The words at `0x3d500400`/`0x3d500404` are also written by the boot ROM at the
end of its SDRAM set-up (`0x3d500400 = 7`). Their block is not identified; the
fact that both the SDRAM set-up and the MBX bring-up write them suggests a bus
or memory-arbiter setting (inferred).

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
| `0x3b000fe0`, `fe4` | part number: `(fe0 & 0xff) | (fe4 & 0xf) << 8` | same |
| `0x3b000fec` | revision (form 1) | same |
| `0x3b000ff0`–`ffc` | component ID bytes; together `0xb105f00d` selects form 1 | same |

Identity form 1 accepts part `0x910` (core type 1) and `0x930` (core type 2);
any other part fails bring-up. Form 1 sets major/minor to 1/2.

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
| `0x3b001020` | control: bit 0 enable; bit 8 starts a page flush; bit 24 set while the flush runs |
| `0x3b001024`, `0x3b001028` | first and last device page (address >> 12) of a flush |

Each page table has 1024 entries, one per 4 KiB page; an entry is the physical
address of the page (inferred: no flag bits seen). `mem:0x082ace28` writes the
eight directory words (literal table `mem:0x084526e8`) and switches bit 0 off
and on; `mem:0x082acd74` flushes after each mapping (first and last page, bit 8,
then polls until bit 24 clears, retrying up to 100 times). The OS hands out
device pages from a running counter starting at 0 (`mem:0x08294b34`) and
rejects an allocation ending above `0x2000000`. CPU buffers are used through the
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
**AA** = the super-sampling switch at GL context `+0x15cc` (its writer is not
found); "list" = the current tile list (`target+0x30 + 4 · buffer index`).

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
| `0x20` | `0x20`, written first by the helper | `MBX_EventParamExhausted` (`mem:0x0829a21c`): pumps the command rings, marks the current job's slot state 2 | parameter memory full, job continued as a partial render (inferred) |
| `0x400` | `0x400` | `MBX_Event400` (`mem:0x0829a0b4`): calls method 0 of a listener object held by a lazily created singleton (`mem:0x0825bd90`, object at `+0x74`) | notification to a listener; which event is not established |
| `0x10` | `0x10` | `mem:0x0829a1b8`, or queue/context bookkeeping | geometry done: tile lists ready |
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
2. Turn the clocks on (section 5).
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
`0x40` is set, acknowledges it and restores the mask.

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
bit; bits 15:0 = the output mask (which vertex-program outputs the tile
accelerator takes).

**Header payload** (GL context `+0x110`): bits 15:0 = polygon offset units
(`min(|units|, 0xffff)`) and bit 16 their sign, set only with
GL_POLYGON_OFFSET_FILL (`mem:0x082c1624`); bits 18/19 = cull and front-face
selection from GL cull mode, front face and the display orientation
(`mem:0x082c23a4`); bit 19 also picks the point-sprite corner table; the OS's
2-D draws keep only bit 27. Bits 17, 20–26 and 28–31 have no writer.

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
word. **Block at `+0x394`** (six words): `+0x3a4`/`+0x3a8` are the depth-range
offset and scale; the first four are inferred to be the x and y viewport offset
and scale (vertex-program constant 101 holds 1/`+0x398` and 1/`+0x3a0`).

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
draws send screen-space positions and rely on the vertex program already
loaded; piece 58 is a complete pass-through program (described with the VGP
Lite instruction set).

## 14. Command queue and worker threads

**Window B queue.** `MBX_FifoSubmitCallback` (`mem:0x08299b10`, `file+0x2c838c`) computes free
space from the status register:
`free bytes = 4 · (0x7b − ((status >> 16) & 0xff)) − reserved`. A submission
needs room for its payload plus `0x1c` bytes; published free space is capped
at `0x174`. The payload is copied with `MBX_FifoWrite` (`mem:0x082a2044`, `file+0x2d08c0`) and
followed by a seven-word tail from `mem:0x084526cc`: `f0000000` then six
`70000000`. A separate power path writes `1` to window C and then `f0000000`
to window A.

**Power wrappers.** `MBX_PowerBefore` (`mem:0x0829a280`, `file+0x2c8afc`) and `MBX_PowerAfter` (`mem:0x0829a3c8`, `file+0x2c8c44`)
(`mem:0x0829a3c8`) surround work with the clock and power state.

**MBXFlushThread.** Created by `mem:0x082a2ce0`; the worker
`mem:0x082aed8e` keeps queue indices, locks and wake-ups, submits the next
queued job when the core is free and releases finished resources. Its work
cases are dispatched through a byte-table switch.

**MBXFlipHandlerThread.** Created by `mem:0x082a4334`; the worker
`mem:0x082b0d3e` consumes an eight-entry ring of two-word records. For a
nonempty record it calls the object's method at vtable `+0x28`, clears the
record and advances modulo 8. The records come from command handler 2,
`mem:0x08299c24`, registered at bring-up with the submit callbacks through
`mem:0x082a7c08` (literals `mem:0x082904a4`–`0x082904ac`): a command
`{tag, state, object, flag}` pushes `{object, flag}` into the ring
(`mem:0x082a4314`) and calls the completion callback `mem:0x082bb49d`. The
object comes from the client's command data, so its class is not determined
statically; the LCD driver's vtable (`mem:0x085073c0`) does not match (its
`+0x28` method takes three arguments).

## 15. Unknowns

- **Header payload** (`+0x110`) bits other than 19 and 27, the render-control
  word (`+0xe4`), the state blocks at `+0xe8`–`+0x100`, `+0x394`, and the seed
  control words (`+0x128`, `+0x12c`): their writers are in the GL state code.
- **Render register constants** (`0x614`, `0x618`, `0x61c`, `0x854`, `0x858`)
  and the AA switch writer (`+0x15cc`).
- **Pixel formats**: channel order of the 2-byte and 4-byte formats; what
  produces pixel kind 1 (code `0x13`).
- **Events** `0x200`, `0x400` (which condition), `0x8000`; the blocks at
  `0x39400000` and `0x3d500000`.
- **Flip receiver**: the class of the object handed the finished frame.
- **Device behaviour**: identity values, timing, and every result above on real
  hardware.

## 16. Finding ledger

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
| Identity forms, parts `0x910`/`0x930`, tile geometry 8 × 16 | `osos mem:0x08299ff4`, `0x082900fc`, `0x082e072c` | observed, emulated | identity probe, initialiser, tile grid | the unit's real identity |
| 16 reset cycles, `0x85c = 0x80`, mask `0x8775`, bus words last | `osos mem:0x082900fc` | observed, emulated (services stubbed) | initialiser | effect of the bus words |
| Parameter set-up registers and order | `osos mem:0x082df920` | observed, emulated | set-up routine | physical acceptance |
| Seed words | `osos mem:0x082e0898` | observed, emulated | seed routine | meaning of each word |
| Context registers and masks | `osos mem:0x081cd060`, `0x081c78e4`, `0x082f0744` | observed | three transfer paths | load/store naming |
| Handler event cases and acknowledgements | `osos mem:0x083ac144` | observed | main handler | helpers' internals; bit `0x8000` |
| Window B free-space formula and tail | `osos mem:0x08299b10`, data `0x084526cc` | observed, emulated | submit callback | full packet meaning |
| Twenty render pairs and order | `osos mem:0x081e35e0` via `0x082c1a88`, `0x08299d58` | observed, emulated | no-AA, no-depth branch | field meanings |
| Header opcodes 4/5/6/7/`e`, clip `0x10000010` | `osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`, `0x081c66a0`, `0x081daef2` | observed, emulated | header builders | header and vertex field meanings |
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
