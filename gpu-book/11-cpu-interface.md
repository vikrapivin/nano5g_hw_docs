# Chapter 11 — CPU interface: driving rules for an independent driver

<a id="cpu-interface"></a>

The rules a CPU program has to follow to drive the core without the iPod OS, each with its evidence; a numbered
checklist closes the chapter (section 11.11). The OS routines are in [chapter 10](10-os-driver.md), the registers in
[chapter 8](08-control-registers.md), the events in [chapter 7](07-events-and-waits.md) and the packets in
[chapter 4](04-fifos-and-memory-maps.md).

## 11.1 Bring-up order

The order below is the OS order (G-09) with the parts that were run on the unit marked.

| Step | Rule | Evidence |
|---|---|---|
| 1 | Open the three clock gates (bits 7, 6, 5 of `0x3c500068`, active low: MBX bus, MBX 3D, MBX core) before the first register access; neighbouring bits of that word belong to other peripherals and are changed by read-modify-write only | observed G-04; the gated core kept all state for up to 1 s with no access while closed, device G-05 |
| 2 | Read the identity and accept either encoding: `0xb105f00d` with part `0x910` or `0x930`, or a word at `+0xf00` with top byte 1 and core type 1 or 2 in bits 23:16. On the unit `+0xf00` = `0x01020003`, `+0xf10` = `0x01010504`, all other identity words 0 (core type 2, revision 3, major 1, minor 5). The physical id is not to be inferred from the renderer string | observed, executed G-06; device G-07; G-01 |
| 3 | Run 16 reset cycles: write `0x111` to `+0x80`, wait 500 us, write 0, wait 500 us, acknowledge `+0x134` with `0xffff`. The OS cold initialiser disables the events during the cycles and restores no event mask (step 5 writes `0x8775`); the later reset helper saves the event enable mask `+0x130` and restores it after the cycles. A free-running 1 MHz counter (`0x3c7000b4`) times the waits | observed, executed G-09, G-10; device G-11 |
| 4 | Write `+0x85c` = `0x80` after the cycles (it reads `0x8000` before and `0x80` after on the unit) | observed G-09; device G-11, G-12 |
| 5 | Enable events by writing `0x8775` to `+0x130` (only bits `0x87ff` are stored) | observed G-17; device G-17 |
| 6 | Program the MMU: eight directory words at `0x3b001000..0x3b00101c` (each 4 MiB), clear then set control bit 0 of `+0x1020`, then map pages and flush each changed entry with `+0x1024` = device page, `+0x1028` = physical page and a write of `+0x1020 \|= 0x100`. Control reads `0x01010001` after enable and flush | observed G-30; device G-31 |
| 7 | Run the six-pair parameter set-up in order (`+0x824`, `+0x828`, `+0x82c`, `+0x838`, `+0x83c`, `+0x6d8` = `0x09000000`) with a seed page and the parameter pages and wait for event `0x40`; acknowledge it | observed, executed G-34; device G-35 (seed page and 31 pages accepted) |
| 8 | Create a context: `+0x810` = slot, `+0x81c` = 1, wait for `0x100` (under 3 ms; under 1 us measured) | observed G-27; device G-18, G-28, G-67 |

The OS adds, around these steps, the identity-derived state `+0xdc..+0xe8` (8, `0x10`, core type, 1; tile 8 x 16;
G-08), interrupt installation and the bus words `0x3d500400` = 7, `0x3d500404` = 0 (G-23). On the unit those two words
are plain read/write words whose stored 0 or 1 changed neither a drawn frame nor the status (G-25); the other bus words
read constant values that did not move with the core (G-24, G-130). Open: what the bus words control (GPU-Q questions
in [chapter 16](16-open-questions.md)).

## 11.2 Memory and cache rules

- **Device addresses.** The core addresses a 32 MiB space through its own MMU; a range ending above `0x2000000` is
  rejected by the OS and device pages are handed out from a counter (observed G-38). A changed MMU level-2 entry is
  ignored until a flush: after a changed entry the next frame wrote the old page, after a flush of the one page the
  old page received nothing (device G-33). MMU control bit 24 is not a busy flag (it stayed set 100 ms and the next
  flush of any range cleared it) and bit 16 stays set from the first enable-and-flush (device G-32); a driver that
  waits on bit 24 as the OS does (fewer than `0x10` timer counts, retry) follows observed OS behaviour (G-30) that the
  unit does not contradict but does not confirm.
- **CPU view.** The OS reaches buffers through the uncached alias (CPU address with bit 31 set); the physical address
  is the CPU address with bit 31 cleared. The level-2 tables are cleaned after mapping and unmapping and the frame
  buffer after allocation (observed G-38, G-63; 10.10).
- **No invalidate after render.** The OS never invalidates the frame buffer in the data cache after the core writes
  it; an independent driver that reads the buffer through a cached mapping has to invalidate itself (observed G-63;
  the consequence is inferred, cache visibility was not separately tested).
- **Aperture.** The aperture and FIFO window addresses are constants on the analysed path, the two window-mapping
  calls being `bx lr` (observed G-132; non-zero bias configurations not established). Windows are `0x3b800000` (A),
  `0x3ba00000` (B) and `0x3bc00000` (C), `0x200000` mapped each (G-02).

## 11.3 Stage-11 residency

The OS uses no bypass of the vertex processor: its 2-D draws and clears are quads that pass through stage 11 (observed
G-77); whether the hardware has a bypass is not established (open).
A 2-D fill drew exactly (768 of 768 pixels) only with the stage-11 program resident, at every slot position tried; a
stage-2 program, an erased range word or nothing drew nothing (device G-76). The stage-11 pass-through forwards `v2`
(colour) and `v3` (texture coordinates) correctly (device G-120). An empty scene leaves the frame buffer unchanged and
the background register `+0x63c` did not reach it (device G-75), so a clear is a quad draw, as the OS does with its
deferred clear (10.4). A program upload is a header word followed by instructions and the 16 range words, then constants
(observed G-97; format in [chapter 5](05-instruction-encoding.md)).

## 11.4 State-packet word-count rule

The state packet must hold exactly the words its mask selects. For a 3-D pass-through quad the mask `0xb3` selects ten
words and `0xf3` with `+0xe0` = 0 eleven (device G-51). One extra zero word before the viewport block shifted the six
viewport words by one and quartered the quad (device G-52); with mask bit 6 the `+0xe0` word is read, and an oversized
quad on 64 x 32 lost rows 24..31 (device G-53). The OS sends the mask word first and the blocks selected by it
(observed G-44, G-47). The viewport block is six words: x offset, x scale, y offset, y scale, depth offset, depth
scale; for the normal orientation the OS values are `x + w/2`, `w/2`, `H - (y + h/2)`, `-h/2`, 0.5, 0.5 for a viewport
(x, y, w, h) on a target of height H (observed, executed G-49; chapter 4, section 4.4.4); the resulting rectangle is exact,
without half-pixel bias, on both tile plans (device G-51).

## 11.5 FIFO pacing and occupancy

- All words of one call go to one window; the OS writer switches on the count in blocks of 32 words (observed,
  executed G-41). Vertex words are CPU-written in a fixed attribute order, at most 13 words per vertex (G-45).
- Occupancy is `+0x12c` bits 23:16 (observed G-42; the OS grant is `4 * (0x7b - occupancy)` bytes, capped at `0x174`
  per grant; 10.6). On the unit the field read 0 within 1 us after each 84-word burst (27 bursts) and 0 after scenes
  that raised no event; it read `0x80` after a stalled core was fed a frame (device G-26).
- The OS drops words silently when its reserve fails and the reserve has no time limit (observed G-48). A driver that
  does not reserve must bound its own waits.
- Window B takes only the command tail `0xf0000000` plus six `0x70000000` words; it raises `0x400` and does not end a
  scene (device G-43). No producer of window-B commands was found in the OS (G-42, bounded).
- Unpaced bursts of 160 quads froze the unit at 3 and 5 parameter pages and not at 7 or 31; the cause is open (device
  G-66; GPU-Q25; [chapter 15](15-device-findings.md), section 15.1.2).

## 11.6 The end word

The scene ends with `0xf0000000` in window A (observed G-55). Geometry done `0x10` followed 0 to 3 us after the end word
on the unit (device G-67). The OS also sends `window C = 1; window A = 0xf0000000` as a dummy flush when it must close
open geometry, with `+0x88` = 1 so the handler only records completion (observed G-57, 10.2). The window-B tail in place
of the end word or after it raises `0x400` and does not end a scene; six `0x70000000` words alone raised nothing (device G-43).

## 11.7 Completion waits and acknowledge

| Event | Wait and acknowledge | Evidence |
|---|---|---|
| `0x100` (context) | Wait after `+0x81c`, a load or a store; acknowledge with the handler's `+0x134`. Under 1 us after a new context, within 3 ms for store and load | observed G-27; device G-18, G-28, G-67 |
| `0x40` (parameter set-up) | Spin until set after the six pairs; acknowledge `0x40` | observed G-34; device G-35 |
| `0x10` (geometry done) | Wait after the end word (0 to 3 us measured; about 0.108 us per dependent `add` of program length, 125 adds 13 to 14 us); acknowledge | device G-18, G-67, G-68 |
| `0x4c` (render done) | Write the 20 render pairs after geometry done (ending `+0x680` = 1); render done is `0x4` plus `0x40`: both bits have to be seen, possibly in separate interrupts, and are acknowledged with `0xc` (which also clears `0x8`) and `0x40`; 16 us typical, 1 to 85 us | observed G-200, G-57; device G-18, G-67 |

Further rules:

- The OS starts the render job from the interrupt context after geometry done (observed G-57); on the unit the render
  registers were written by the CPU after reading geometry done (device G-55, G-56). Both orders follow the same
  register sequence.
- A wait without a limit is a hang on a stalled core: the OS waits 0.5 s in 50 us steps in most places and treats
  failure as a panic (observed G-60). A driver should bound every wait and treat a timeout as a stall (rule 11.9).
- The interrupt line is VIC1 raw bit 21 (source 53) and follows status AND enable with the two enable words tried; it is 0 at idle, 1 from geometry
  done until the acknowledge with enable `0x8775`, and 0 with enable 0 (device G-16). A driver that enabled single events without bit 15
  received no interrupt at its first wait, and with `0x8775` received three interrupts per frame (device G-143); bit 15 is not established as the cause (GPU-Q28). Source 53 was not enabled in the
  controller during those runs (device G-131). A polling driver may keep enable 0 and read the status directly: the
  status register shows events with any enable word (device G-20).
- The OS handler polls `0x39400004` until it differs from 1 before reading status; on the unit it read 0 at every
  point of a frame (observed G-23; device G-24).
- A CPU store of 1 to the status register sets status bit `0x1` at once, with any enable word; the OS uses it to make
  its handler pump the command rings and it has no effect on the core's own state (observed, device G-201). Events
  `0x1`, `0x2` and `0x200` were seen only after a CPU store, `0x20` also from a full parameter memory (device G-21, G-142); the status bits `0x7ff` can be
  stored by the CPU, `0x8000` cannot (device G-20). A write of 1 to `+0x834` raises `0xc0` (device G-19).
- Reading status with a stale value is hazardous when a CPU store set a bit the core never raised; clear such bits by
  acknowledge before a frame (device G-20, G-21).

## 11.8 Several primitives per frame

Frames of two or more primitives without a state packet between them never raised geometry done (2 to 160 quads,
3, 7 and 31 parameter pages, paced or not); frames with a state packet before the second primitive completed
(device G-54; 19 stalled scripts, 145 completed frames; also three quads and two quads without a marker stall, G-141; 28 two-quad frames with a mask-1 packet and marker 0 completed, G-138). The constraint is observed on the unit only; its cause is
open. A state packet with mask 1 between two primitives changed no blend factor, logic op or colour write (device G-83).
The depth registers `+0x674`, `+0x6dc`, `+0x610` and `+0x85c` bit 19 were first followed by a two-quad frame that never
completed (device G-84); with one primitive per frame, and with a mask-1 packet between two quads, `+0x6dc` = `0x3f800001` makes the depth test work inside the frame (device G-138, G-139). The OS emits one state mask per validated draw (observed
G-44, G-58), which keeps a state packet between draws that change state; whether the OS also sends one between
primitives of the same draw is not established.

Related stalls: three program frames stopped the vertex processor (device G-56), among them a read of `a0` one or two
instructions after `arl` (G-107; hazard table in [chapter 6](06-opcode-reference.md), section 6.4); the OS light-loop
built-in programs keep a distance of 3 or more (observed G-100). Frames of 2 or more quads with 8 to 250 adds never completed (device G-121); a 115-instruction user program drew correctly in a driving program (device G-145). Bits 18 and 19 of
state word 0 stopped the render and mip bit 30 alone stopped the core (device G-78, G-90).

## 11.9 Recovery rule

A stalled vertex processor leaves status 0 with no event. Recover it with the 16 reset cycles plus `+0x85c` = `0x80`;
the MMU and the parameter set-up survive and need not be repeated (device G-65). The smaller measures that were tried and
failed are in [chapter 15](15-device-findings.md), section 15.1.2; 2 to 15 cycles were not tested (GPU-Q33). Reset is a write of `0x111` to `+0x80` then 0 with 500 us waits per cycle (observed
G-10); the OS resets the core only in device initialisation (its own loop), power resume and target destroy (the
helper) (observed G-14). A full test
script cost 23 ms, 16 ms of it the reset delay (device G-69).

## 11.10 What must not be assumed

| Do not assume | Why | Evidence |
|---|---|---|
| that a gated clock loses state | state survived up to 1 s with the gates closed | device G-05 |
| that the identity is the OS string | the string is a software name; the unit reads core type 2 | observed G-01; device G-07 |
| that a vertex-processor bypass is available for 2-D draws | the OS draws them as quads through stage 11 and uses no bypass; a hardware bypass is not established; without stage 11 a 2-D fill drew nothing | observed G-77; device G-76 |
| that an MMU level-2 entry change is seen at once | entries are used only after a flush | device G-33 |
| that status bit `0x8000` or `0x1` come from hardware | CPU stores set them; no hardware source found | device G-20, G-21, G-201 |
| that the OS recovery from `0x20` works on the unit | `0x20` is raised and the core stops taking the stream; the acknowledge and restart were not run | device G-142 |
| that blend against a destination, logic ops or the partial mask are established | not covered | device G-83 |
| that the OS's anti-aliasing path works | setting the anti-aliasing registers made frames draw nothing | device G-85 |
| that `0x39400004` or `0x3d500400` change core behaviour | they never moved with the core and a stored word changed nothing | device G-24, G-25 |
| that a CPU-written word-count may differ from the mask | an extra word quartered the quad | device G-52 |
| that the frame buffer is coherent in the CPU cache | no invalidate exists in the OS render-complete path | observed G-63 |
| that the 16-cycle recovery is the minimum | 2 to 15 cycles untested | device G-65 |

## 11.11 Checklist

| No. | Rule | Class | Findings |
|---|---|---|---|
| 1 | Open bus, 3D and core gates (bits 7, 6, 5 of `0x3c500068`) first | observed, device | G-04, G-05 |
| 2 | Read the identity through both layouts; core type 1 or 2 only | observed, executed, device | G-06, G-07 |
| 3 | Run 16 reset cycles of `0x111` / 0 with 500 us waits; event enable mask `+0x130` as in rule 5 | observed, executed, device | G-10, G-11 |
| 4 | Write `+0x85c` = `0x80` after the cycles | observed, device | G-09, G-11 |
| 5 | Write `0x8775` to `+0x130`; acknowledge through `+0x134` | observed, device | G-17 |
| 6 | Program eight MMU directory words, enable, flush every changed entry | observed, device | G-30, G-31, G-33 |
| 7 | Six-pair parameter set-up in order; wait for `0x40` and acknowledge | observed, executed, device | G-34, G-35, G-36 |
| 8 | Create a context (`+0x810`, `+0x81c`); wait for `0x100` | observed, device | G-27, G-28 |
| 9 | Make stage 11 resident before any draw, including clears and 2-D fills (the OS's path; a bypass is not established) | observed, device | G-76, G-77 |
| 10 | Send the state mask word and exactly the words it selects; viewport block of six words | observed, device | G-44, G-49, G-51, G-52, G-53 |
| 11 | Write all words of one packet to one window; vertex words in the fixed attribute order | observed, executed | G-41, G-45 |
| 12 | Pace on `+0x12c` bits 23:16; never rely on silent drop | observed, device | G-26, G-42, G-48 |
| 13 | End the scene with `0xf0000000` in window A | observed, device | G-55, G-67 |
| 14 | Put a state packet between primitives of one frame | device | G-54 |
| 15 | Wait for `0x10`, write the 20 render pairs, wait for `0x4` and `0x40`, acknowledge `0xc` and `0x40` | observed, device | G-55, G-200, G-18 |
| 16 | Bound every wait; on a timeout run the 16-cycle recovery plus `+0x85c` = `0x80` | observed, device | G-60, G-65 |
| 17 | Use the uncached alias or clean and invalidate around core-visible buffers; the OS never invalidates after render | observed, inferred | G-38, G-63 |
| 18 | Keep programs away from `a0` reads within two instructions of `arl` | device, observed | G-107, G-100 |
| 19 | Do not rely on the background register or the anti-aliasing registers; the depth test needs `+0x6dc` = `0x3f800001` and works inside one frame only | device | G-75, G-85, G-138 |
| 20 | Acknowledge before a frame bits that a CPU store may have set | device | G-20, G-21 |

## 11.12 Established device steps of the bring-up sequence

The sequence is the OS order (11.1) with a report from each step before the next one changes hardware state; the
unit's results, one unit, core type 2:

1. Clock gates: all three gates opened and closed, state kept for up to 1 s (G-05).
2. Identity: second encoding, core type 2, revision 3, major 1, minor 5, other identity words 0 (G-07).
3. Reset: 16 cycles of `0x111` / 0 with 500 us waits and `+0x85c` = `0x80`; `+0x85c` read `0x8000` before and `0x80`
   after; of 652 words read after reset only six besides the identity words are nonzero (G-11, G-12).
4. Events: status `0x100`, `0x10`, `0x4c` and `0x40` appeared where expected; the interrupt line was observed with enable
   `0x8775` and no handler installed; `0x39400004` read 0 before and after the reset (G-16, G-18, G-24).
5. Memory: the six-pair parameter set-up and the MMU were accepted and `0x40` appeared (G-31, G-35).
6. Clear and 2-D fill: an empty scene drew nothing; a 2-D fill drew the requested rectangle once stage 11 was resident
   (G-75, G-76).
7. 3-D quad through a pass-through program: drew the rectangle the viewport formulas give once the state packet held
   the words its mask selects (an extra zero word had quartered the area); an 8 x 8 texture was sampled (red and green
   seen, blue not); 21 of 22 programs matched the instruction-set model; 29 further programs executed, three of which
   stalled (the vertex processor stopped; the first of them is the 23rd program); 48 more completed (G-51, G-52, G-87, G-102, G-103, G-107).

Not run on the unit: the interrupt handler path with source 53 enabled in the controller, display hand-off of a core
frame, the OS-side ordering of rings, locks and clocks, and performance (open). Steps 1 to 5 of 11.1 do not allocate
memory or register an interrupt by themselves; those are separate steps.

## 11.13 Hazards

The hazards found on the unit, each with the test that exposed it, are in [chapter 15](15-device-findings.md). Pointers
from the rules above:

- a stalled vertex processor and its recovery: rules 16 and 18 (G-65, G-107);
- two or more primitives without a state packet: rule 14 (G-54, G-121);
- unpaced 160-quad scenes at 3 and 5 pages that froze the unit, and the `0x20` the paced runs raised (G-66, G-142);
- a word-count mismatch of the state packet: rule 10 (G-52, G-53);
- stale status after CPU stores of bits no hardware source sets: rule 20 (G-20, G-21);
- the frame-buffer cache rule: rule 17 (G-63).
