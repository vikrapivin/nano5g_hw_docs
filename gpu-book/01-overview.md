# Chapter 1 — Overview and terms

<a id="overview"></a>

The nano 5G contains an Imagination PowerVR **MBX Lite** 3-D core with a **VGP Lite** vertex processor in front of
it. The iPod OS identifies its graphics stack as OpenGL ES-CM 1.1 with the renderer string "PowerVR MBXLite with
VGPLite"; the string is the name of a software target, not a value read from the hardware (G-01). The core has no
processor of its own and loads no firmware or microcode: the ARM CPU drives it through one register window and three
write-only FIFO windows (G-02, G-03). All of it sits at `0x3b000000`.

## 1.1 Evidence classes

The statements in the chapters rest on three sources:

- static analysis of the original firmware, the OS image `osos` (the iPod OS): code, data tables and strings read at
  run-time addresses;
- original routines executed with controlled inputs: the original instructions run with their operating-system
  services replaced by recording stubs, so that the register traffic and the return values can be observed (the
  unit is not involved);
- device tests: small programs run on one nano 5G unit ([chapter 12](12-experiments.md), outcomes in
  [chapter 13](13-evidence.md)).

Four further images of the unit are consulted only for searches and comparisons of constants: the boot ROM, the
bootloader, the DFU loader and the restore OS (`disk`). A statement that names one of them is the result of a search
over that image (for example "no other image contains a `0x3940xxxx` constant"); where an address is given it has the
form `<image> mem:0xADDR`. Their code is not described in this book.

Each statement carries one of the following evidence classes. They are defined here only; the chapters use them
without repeating the definitions.

- **observed** (source-observed): seen in the original firmware, with the image and the execution address
  (`osos mem:0xADDR`). A static finding; it is not a physical measurement.
- **executed**: an original routine run with controlled inputs, its register traffic and return values observed.
- **device** (device-observed): measured on the unit, with the execution and the initial state qualified for the
  case. Nothing else is a device statement.
- **inferred**: an interpretation of observed use or of device results.
- **open**: not settled by the available evidence. Open points keep the word "open" in the text and are collected in
  [chapter 16](16-open-questions.md); they carry the question numbers `GPU-Qnn` where one exists.

The finding list ([chapter 17](17-finding-list.md)) abbreviates the classes as **D** (device), **S** (seen in the
original firmware), **X** (original routine executed) and **I** (interpretation); a finding with two letters rests
on both sources (for example `S,X`).

These caveats hold for the whole book and are not repeated in the chapters:

- A finding is limited to the evidence, forms and states described in it, not to all possible encodings.
- Every device result comes from one unit of core type 2 (G-07) running one firmware image (section 1.6); other
  units, other core types and other firmware revisions are not covered.
- A bounded search of the firmware covers the routines or images it names; it makes no absence claim outside them.
- A driving rule derived from the device runs (chapters 7 and 11) is what the sequences that ran on the unit did,
  not a tested minimum.
- A string in the firmware names the software's target and says nothing about hardware identity; hardware identity
  is read from the identity registers (G-06, G-07).

## 1.2 Numbering, names and notation

- **Chapters and sections.** `N.M` is a section of chapter N, `N.M.K` a subsection. Links name the chapter file only;
  a reference to a heading of another chapter gives the chapter and the section number.
- **Findings.** Findings are cited by their stable `G-nn` IDs from [chapter 17](17-finding-list.md); open questions by
  `GPU-Qnn`. Both are names only; a number carries no ranking.
- **Addresses in the original firmware** have the form `osos mem:0xADDR` and are run-time (execution) addresses,
  not file offsets. The image is scatter-loaded: the body is copied at start-up to three places (SRAM at
  `0x22000000` and `0x22030000`, SDRAM at `0x08000000`), so a `mem:` address is what the CPU executes or reads.
  Routines at `0x08xxxxxx` are Thumb code unless stated; a few routines at `0x22xxxxxx` and `0x083ac144` are ARM.
- **Names of routines** (`MBX_DeviceInit` and similar) are descriptive labels for unnamed code. The image has no
  symbols; the address is the identity.
- **Registers** are written by their offset relative to `0x3b000000`: `+0x800` is the word at `0x3b000800`. Every
  register is a 32-bit word at a 4-byte aligned offset. Full addresses outside the window (`0x3c500068`,
  `0x39400004`, `0x3d500400`) are written in full. Register names describe the OS's use of a register; they are not
  a recovered vendor register specification.
- **Numbers.** Hexadecimal values carry `0x` in text and tables; bit ranges are written `23:16` (high:low); a bit
  mask is the value with the bit set, for example `0x40`. Pixel sizes are `width x height`. Times are in us and ms;
  "about" marks a measured approximation. The reset waits are 500 us, timed by 500 ticks of a 1 MHz counter.
- **Floating point.** Vertex-processor registers are IEEE single precision (G-114); `c3` is constant register 3,
  `r1` a temporary, `v2` an input, `o5` an output, `a0` the address register.
- **Outcome of a device frame.** Every device result names one of these outcomes:
  - **frame completed**: geometry done `0x10` and then render done `0x4c` were raised;
  - **frame completed, nothing drawn** (or drawn wrongly): both events were raised, the frame buffer shows no or a
    wrong picture; the core continues without a reset;
  - **render stalled**: geometry done was raised, render done never (within 200 ms);
  - **frame stalled**: geometry done was never raised (within 200 ms); the status stays 0 (or `0x100` from the
    context step). The test script still ends (**script ended, frame stalled**): the host reads its records and the
    next case runs after the 16 reset cycles. The vertex-processor stop after an `arl` (G-107) and the two-primitive
    stall (G-54) are frame stalls;
  - **unit froze**: the unit stopped answering on USB; nothing of that script was returned and a reboot was needed
    (G-66).
  A script that ended is not a completed frame: "script ended" says only that the host got the records back.
  A **stall** is one of the two stall outcomes; a stalled core raises no event and nothing signals the failure.
- **Core type.** The unit reports core type 2 (G-07). Statements about the original firmware that depend on the
  core type (the tile plans, the macro tiles) are marked with the type they apply to (G-74).

## 1.3 Terms

Each object has one name in this book; the names below are used throughout.

| term | meaning | source of the name |
|---|---|---|
| **MBX Lite** | the 3-D core: a tile-based deferred renderer. It consists of the tile accelerator (geometry phase) and the tile renderer (render phase). The OS names it "MBXLite" | firmware strings (G-01) |
| **VGP Lite** | the vertex processor in front of the tile accelerator: it runs programs of two-word instructions per vertex ([chapter 5](05-instruction-encoding.md)). The OS names it "VGPLite" | firmware strings (G-01) |
| **tile accelerator** | the geometry half of the MBX: it takes primitive headers and vertex words from window A, works out which screen tiles each primitive touches and appends it to a list per tile in parameter memory | name used in these documents |
| **tile renderer** | the render half: it walks the tiles one at a time, draws only the primitives on the tile's list into an on-chip buffer and writes the finished tile to the frame buffer in SDRAM | name used in these documents |
| **tile** | the render unit, 8 x 16 pixels (G-08, G-74). The clip-rectangle word counts in units of 16 pixels on both axes ([chapter 4](04-fifos-and-memory-maps.md), section 4.4.1); that unit is not the 8 x 16 render tile, and how the two relate in the hardware is open | OS tile-grid routine |
| **macro tile** | a group of tiles in the tile list. On core type 1 it holds 4, 8 or 16 tiles per axis (for up to 32, 64 or 128 tiles on that axis); core type 2 uses one macro tile for the whole grid (G-74) | OS macro-tile routine |
| **slot** | one position of the vertex processor's instruction memory, addressed by an 8-bit number; one slot holds one instruction of two words. 256 slots exist (G-109) | name used in these documents |
| **stage** | one stage of the vertex-processor pipeline: a range of instruction slots with its own constant base and loop count. There are 16 stages (0 to 15, one range word each, one bit each in the stage-enable mask); the OS uses stages 2 to 14 and leaves 0, 1 and 15 empty. The stages that run are chosen by the stage-enable mask of the output word (G-92, G-98) | name used in these documents |
| **range word** | the word that describes a stage: first slot, last slot, loop count and constant base (G-93). The OS keeps a table of them; it is the only name used for this word | name used in these documents |
| **built-in program** | one of the 54 vertex programs the OS carries for fixed slots, numbered by its index in the OS descriptor table (for example built-in program 48) (G-92). The 468 two-word instructions are the sum over all built-in programs; the built-in programs that are alternatives for one stage are loaded into the same slots, so the ones resident at one time occupy at most slots 0 to 118 | name used in these documents |
| **windows A, B, C** | three write-only FIFO windows: A `0x3b800000` (scene stream), B `0x3ba00000` (command stream), C `0x3bc00000` (batch markers); every word of a block goes to the same address, which is not memory (G-02, G-41) | OS hardware-state record |
| **parameter memory** | the area of ordinary SDRAM in which the tile accelerator stores the per-tile lists and scene parameters; it is set up with six register pairs and a seed (G-34, G-37) | firmware strings |
| **seed** | the 26-word block (104 bytes, three literal words) written at the start of parameter memory when it is set up (G-36) | name used in these documents |
| **MMU, MMU level-2 table** | the core's own memory-management unit: eight directory words at `+0x1000..+0x101c`, each pointing to one MMU level-2 table of 1,024 four-byte entries, one entry per 4 KiB page, so each directory word covers 4 MiB; a control register `+0x1020` and flush registers `+0x1024`, `+0x1028`; the core addresses a 32 MiB device space through it (G-30, G-31, G-38) | OS names |
| **parameter page table** | a separate 16 KiB table allocated with parameter memory, whose device address the parameter set-up writes to `+0x824`; its entry format is not established (G-34, G-37, G-40) | name used in these documents |
| **context, context slot** | the core's saved geometry state; there are two hardware slots, selected by `+0x810`, and a context can be stored to SDRAM and loaded back (G-27, G-28) | OS names |
| **state packet** | a packet in window A that updates GL state words in the core; its first word is the **state mask word**, whose bits select the words that follow, exactly those and in bit order (G-44, G-51, G-52) | name used in these documents |
| **viewport block** | the six state words selected by state mask bit 7: x offset, x scale, y offset, y scale, depth offset, depth scale (G-49) | name used in these documents |
| **primitive header** | the window-A word that starts a primitive and selects its kind: opcodes 4, 5, 6, 7 and `e` (strip, fan, connected lines, list, independent squares) (G-46, G-79); it is followed by the **output word**, whose low 16 bits are the stage-enable mask | name used in these documents |
| **frame** | one geometry phase and one render phase for one render target: new context, geometry start, scene, geometry done, render pairs, render done ([chapter 2](02-architecture.md)) | name used in these documents |
| **scene** | the words sent to window A in one frame, between the geometry start (`+0x800` = 1) and the end word: headers, state packets, vertex words (G-55) | name used in these documents |
| **end word** | `0xf0000000`, the last word of a scene in window A (G-55) | firmware constant |
| **geometry pairs, render pairs** | the six register and value pairs written before a geometry start, and the twenty written after geometry done to start the render ([chapter 8](08-control-registers.md), sections 8.7 and 8.8) (G-55) | name used in these documents |
| **render job** | the OS ring command that writes the render pairs from the interrupt handler ([chapter 10](10-os-driver.md)); a software object, not a hardware one (G-57) | name used in these documents |
| **geometry done** | status event `0x10`: the tile accelerator has finished the scene (G-18) | name used in these documents |
| **render done** | status value `0x4c` (events `0x40`, `0x08`, `0x04`): the renderer has written the last tile (G-18) | name used in these documents |
| **status register** | `+0x12c`; the **enable** register is `+0x130`, the **acknowledge** register `+0x134` (G-17) | OS names |
| **core type** | the number in bits 23:16 of the identity word at `+0xf00`; the unit reads 2 (G-06, G-07) | OS identity probe |
| **hardware-state record** | the `0x19c`-byte record the OS driver keeps for the core (`state+0x..` offsets); a software record, not core registers (G-39) | name used in these documents |
| **device record** | the OS's per-device object in the interrupt dispatch list, whose callback is the core's interrupt handler (G-15) | name used in these documents |
| **test script** | one device case: a small program the unit runs while the host reads its records over USB ([chapter 12](12-experiments.md)) | name used in these documents |
| **OSOS** | the iPod OS image (`osos`) in which every observed statement is read; scatter-loaded (section 1.2) | image name |
| **CLCD** | the display controller whose layer address register points at the frame the core renders; it is a separate block (G-122) | OS names |
| **VIC1** | the CPU's second vectored interrupt controller at `0x38e01000`; source 53 is its bit 21 (G-15) | SoC register names |

Status values, events, enable bits and the physical interrupt line are different objects: the status register holds
the events, the enable register masks them, and the line follows their AND with the enable words tried (G-16, G-143; the role of enable bit 15 is open, [chapter 7](07-events-and-waits.md)).

## 1.4 The blocks

The graphics hardware is one device with several parts that share the register window and the FIFO windows
([chapter 3](03-cpu-memory-map.md)):

| block | interface | what it does | who drives it |
|---|---|---|---|
| **tile accelerator** (geometry) | window A; the start `+0x800`, the six geometry pairs `+0x840..+0x858`, the parameter set-up `+0x824..+0x83c` and `+0x6d8` | turns the scene into per-tile lists in parameter memory; raises geometry done | the CPU writes the scene words into window A (G-55) |
| **tile renderer** | the 20 render pairs (`+0x608..+0x6dc`, `+0x860`, after the slot `+0x6ec`; listed in [chapter 8](08-control-registers.md)) | draws every tile from its list into the frame buffer and raises render done | the CPU writes the render pairs after geometry done (G-55, G-57) |
| **VGP Lite vertex processor** | window A packets (instruction, range-word and constant uploads), the stage-enable mask of the output word | runs the vertex program of each stage for each vertex; the OS uses no path that bypasses it (G-77); a hardware bypass is not established | uploads from the CPU through window A (G-97) |
| **MMU** | `+0x1000..+0x1028` | maps device pages to SDRAM pages for everything the core reads and writes | the CPU, one page at a time (G-30) |
| **context logic** | `+0x810..+0x820`, `+0x864` | two context slots, store and load of a context | the CPU (G-27) |
| **event and interrupt logic** | `+0x12c`, `+0x130`, `+0x134`; VIC1 bit 21 | records phase completion; raises interrupt 53 as status AND enable (enable words `0x8775` and 0 tried; bit 15 untested) | the CPU or the interrupt handler (G-15, G-16) |

The VGP Lite is fed through the same window A as the tile accelerator. The OS draws 2-D fills and clears as quads
through stage 11 (G-77, G-76); whether window A can carry already-transformed vertices that bypass the VGP Lite is not
established (open).

## 1.5 The data path and the original driver

An application calls the OpenGL ES entry points; GL state is tracked in dirty words and turned at each draw into
primitive headers, state packets and vertex words, which go straight to windows A and C with no in-memory display
list (G-47, G-58). A flush thread does the work while the caller blocks; the core runs the vertex programs, the tile
accelerator and the tile renderer on parameter memory and a render target in SDRAM reached through its MMU (G-30,
G-37); interrupt 53 drives completion (G-15, G-22, G-57); and a flip thread hands the finished frame to the CLCD,
which scans out the buffer the core rendered into without a copy (G-122, G-123). The layers, threads and every step
with its routine are in [chapter 10](10-os-driver.md), sections 10.1 to 10.14.

The best-recovered layer of the driver is the register and FIFO layer (observed, executed): it programs clocks and
reset, manages the event masks, emits ordered register pairs, initialises parameter pages and streams FIFO words,
precisely enough for trace comparison against the original (G-09, G-10, G-34, G-41).

The GPU is a separate block from the LCD compositor, the video decoder and the video encoder: a working display or
video path is not evidence that a frame completed correctly. The family-level description of MBX as a
tile-based deferred renderer for OpenGL ES 1.x is architectural context only; it does not define this SoC's register
layout or packet format, and the correspondence of every stage is inferred (I).

## 1.6 Scope of the device evidence

- **One unit, one OS.** Every device finding comes from one nano 5G unit, graphics core type 2 (G-07). The OS that
  is analysed is iPod OS 1.0.2 (build 34A20020).
- **What was measured.** Identity, clocks, reset, parameter-memory set-up, the MMU, context creation and transfer,
  2-D fills, textured 2-D quads, 3-D quads through vertex programs, the vertex instruction set (all 32 opcode values
  executed, G-103) and the status and interrupt line.
- **Targets.** Render targets from 16 x 16 to 200 x 120 pixels, with both tile plans; targets drew exactly in this
  range (G-73). Larger targets are not established.
- **Frame-buffer formats.** The 2-byte formats `0x01` (5-6-5) and `0x13` (4-4-4-4), and the 4-byte format `0x14`
  (G-71, G-72).
- **What is not established.** A correct 3-D image with blend (the blend-factor and anti-aliasing
  results are open; G-83, G-85; the depth test is seen working inside one frame, G-138), trilinear and compressed textures, targets above 200 x 120, any OpenGL ES
  result, and the interrupt path beyond the OS enable word (the line was read with no handler installed, G-16; a driver with its own handler received interrupt 53 with enable `0x8775`, G-143). The
  stall causes are open: the `arl` stall is part of `GPU-Q03`, the multi-primitive stall part of `GPU-Q13` (whose
  other open parts are the long-chain colour and the stage capacity) ([chapter 16](16-open-questions.md)).
- **Hazards.** The conditions that stall the core or freeze the unit (the `arl` stall G-107, the two-primitive stall
  G-54, the freeze with 160 unpaced quads G-66, G-142 and others) are listed in [chapter 15](15-device-findings.md).

## 1.7 How the core draws a frame

The core renders a frame in two separate passes over the same scene, with parameter memory between them. It does
not draw a primitive when the primitive arrives; it first collects the whole scene, sorted by screen tile, and then
draws the screen one tile at a time. The general scheme (a tile-based deferred renderer) is the family design; the
steps below give the part each step plays on this unit and the finding that supports it.

```
 CPU ──words──► VGP Lite ──► tile accelerator ──writes──► parameter memory (SDRAM)
                vertex        which tiles does                   │
                programs      the primitive cover?               │ read back, one tile at a time
                                                                 ▼
                                      frame buffer (SDRAM) ◄── tile renderer
                                                               draws one 8 x 16 tile in on-chip
                                                               memory, writes it out once
```

**Pass 1, geometry.** The CPU streams the scene into window A: vertex-program uploads, state packets, primitive
headers and vertex words (G-55). The VGP Lite runs the vertex program of each enabled stage on every vertex and
hands screen positions and colours to the tile accelerator (G-92, G-98). The tile accelerator determines which
tiles each primitive covers (the render target is cut into 8 x 16-pixel tiles, G-08, G-74), stores the transformed
primitive with its state once in parameter memory, and appends a reference to it to the list of every tile it
touches (G-34, G-37). Nothing is drawn in this pass. After the end word `0xf0000000` the scene is complete and the
core raises geometry done, status `0x10` (G-18). A 240 x 376 target, for example, is 30 x 24 = 720 tiles, and
every one of them has a list.

**Pass 2, render.** The render pairs describe the target (frame-buffer address, format, size, tile plan); the last
pair starts the renderer (G-55). The OS writes them from the interrupt handler as soon as geometry done arrives
(G-57). For each tile the renderer reads that tile's list from parameter memory, draws only those primitives into
an on-chip tile buffer (rasterisation, texturing, alpha test, blending; [chapter 9](09-renderer.md)) and writes the
finished tile to the frame buffer in SDRAM once. A tile that no primitive touches is not written: it keeps the
earlier content of the frame buffer, which is why a clear is drawn as a full-target quad (G-73, G-77). After the
last tile the core raises render done, status `0x4c`, reported in the halves `0x04` and `0x40` (G-18, G-22).

**What the scheme implies.**

- Each frame-buffer pixel is written once per frame however many primitives overlap it; overlapping primitives
  cost on-chip work, not memory traffic (family design; inferred for this unit).
- The whole scene must fit in parameter memory before the render can begin. The OS allocates 512 KiB by default and,
  when the space runs out (event `0x20`), renders what it holds and continues the scene as a partial render
  (G-37, G-61).
- The two completion events are the two passes. A stream the tile accelerator does not accept leaves the frame
  without geometry done; the vertex-processor stop after `arl` and the two-primitive stall end that way (G-54,
  G-107). A frame whose primitives fall outside every tile, or whose state disables the colour write, completes
  both passes and draws nothing (section 1.2).
- In the family design the renderer resolves, per pixel, which primitive is in front before it textures and
  shades, so hidden pixels are never shaded ("deferred"). Whether the depth path of this unit works that way is
  open (GPU-Q16, [chapter 16](16-open-questions.md)).
- The core runs one pass while the CPU does other work: after the end word the CPU is free until it needs the
  finished frame, and the render is started from interrupt context (G-57, [chapter 10](10-os-driver.md),
  section 10.8).
