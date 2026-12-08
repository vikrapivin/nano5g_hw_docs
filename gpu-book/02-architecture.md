# Chapter 2 — Architecture: frame life cycle, start, stop, reset and fault handling

<a id="architecture"></a>

The core is a fixed-function device with no processor of its own and no loaded microcode (G-03). The ARM CPU supplies
everything: registers for the phase starts and the render description, and a word stream into window A for the
scene. The core reports each phase in the status register and, when enabled, through interrupt 53 (G-16). A frame is
two phases, geometry and render, joined by the CPU: the render pairs are written only after geometry done (G-55,
G-57). The registers named here are described in [chapter 8](08-control-registers.md), the status bits and waits in
[chapter 7](07-events-and-waits.md).

## 2.1 The frame in steps

The original driver's order of one frame, with the register traffic (observed and executed; G-55):

| step | what the CPU does | what the core reports | evidence |
|---|---|---|---|
| 1 new context | `+0x810` = slot, `+0x81c` = 1, wait for status `0x100`, acknowledge | `0x100`, typically within 1 us (256 us in one early run) (device) | `osos mem:0x081cd060`; G-28, G-67 |
| 2 geometry start | set `+0x85c` keeping bits `0x388`; write the six geometry pairs (`+0x840`, `+0x844`, `+0x84c`, `+0x850`, `+0x854`, `+0x858`); write `+0x800` = 1 | nothing | `osos mem:0x082c1a88`; G-55 |
| 3 scene | vertex-processor set-up (range words, instruction packets, constant packets), state packets, clip rectangle, primitive headers and vertex words to window A; batch markers to window C | the core takes the words in order; the occupancy field of `+0x12c` falls | G-41, G-47, G-97 |
| 4 end of scene | the end word `0xf0000000` to window A | geometry done: status `0x10`, 0 to 3 us after the end word on the unit | `osos mem:0x082bb186`; G-18, G-67 |
| 5 render | select the slot at `+0x6ec`, write the twenty render pairs built by the plan routine | render done: status `0x4c` (events `0x40`, `0x08`, `0x04`), 16 us typical (1 to 85) | `osos mem:0x08299d58`, `0x081e35e0`; G-18, G-67 |
| 6 picture | the frame buffer whose address went into `+0x65c` holds the image; the CLCD can scan it out | | G-122 |

Only the sequence through step 5 was confirmed on the unit: 13 ladder frames and 96 of the 99 program frames
completed; three program frames stalled because the vertex processor stopped (G-56). The render pairs and their
order are in [chapter 8](08-control-registers.md), section 8.8.

Phases other than a frame:

- **Parameter set-up** writes six ordered register pairs, the last `+0x6d8` = `0x09000000`, and waits for event
  `0x40` (G-34); on the unit a set-up with a seed page and 31 pages was accepted and `0x40` appeared (G-35). The pairs
  are in [chapter 8](08-control-registers.md), section 8.6.
- **Context transfers.** A store (`+0x814` = 1), a load (`+0x818` = 1) and a new context (`+0x81c` = 1) each raise
  `0x100` within 3 ms; the three are not told apart by the status (G-28).
- **Partial render.** On event `0x20` (parameter memory exhausted) the OS restarts through `+0x80c` = 0 and `+0x808` =
  1; the purpose is inferred; the unit raised `0x20` (G-142) but the restart was not run (G-61; the OS path is in [chapter 10](10-os-driver.md),
  section 10.7).

## 2.2 Start

There is no single start register for a frame; the phases are started by separate writes:

| start | write | note |
|---|---|---|
| new context | `+0x81c` = 1 after `+0x810` = slot | slot 0 or 1 (G-27) |
| geometry | `+0x800` = 1 after the geometry pairs | the write alone is not sufficient: the surrounding routine also updates memory, context and synchronisation records (G-55) |
| render | the twenty render pairs after geometry done; the last written pair is `+0x680` = 1 | the pair `+0x6ec` = slot precedes them (G-55) |
| parameter set-up | `+0x6d8` = `0x09000000` after the other five pairs | event `0x40` follows (G-34) |
| store, load | `+0x814` = 1, `+0x818` = 1 | direction naming is inferred from their paired use (G-27) |
| partial restart | `+0x80c` = 0, `+0x808` = 1 | OS use (G-61); the device behaviour of these writes alone is in [chapter 8](08-control-registers.md), section 8.4 (G-62) |

In the original driver the render pairs are written by the interrupt path after geometry done, not by the code that
sent the scene (G-57, [chapter 10](10-os-driver.md), section 10.8).

## 2.3 Stop and completion

- **Geometry** completes at status `0x10` after the end word (G-18). The window-B tail is not an end word: in place
  of the end word or after it, it raises `0x400` and nothing else (G-43).
- **Render** completes when both halves have been seen: `0x4` (acknowledged with mask `0xc`) and `0x40`, possibly in
  separate interrupts; the handler clears both flags and then calls the completion routine (observed,
  `osos mem:0x083ac144`, `0x0829a0c0`; G-22). On the unit the status read `0x4c` and was acknowledged with the same
  masks (G-18).
- **New context, store and load** complete at `0x100` (G-28).
- **Parameter set-up** completes at `0x40`; the driver spins on this bit with no time limit (G-34, G-60).
- **Acknowledge.** The write of the bit mask to `+0x134` clears the events (G-17). An interrupt handler that only
  clears every status bit is incomplete, because the original handler couples `0x4` and `0x40` through two state
  flags (observed; G-22).
- **Frame-buffer visibility.** The OS never invalidates the frame buffer in the CPU cache after the GPU writes it
  (observed; G-63); the OS uses the uncached alias for CPU buffers (G-38).
- **Waits.** The original driver waits at most 0.5 s on almost every event and a failure at frame start is a panic
  (G-60); the waits measured on the unit are in [chapter 7](07-events-and-waits.md), section 7.8 (G-67, G-68).

## 2.4 Reset

The core is reset by cycles of `0x111` and 0 written to `+0x80` with 500 us waits, an acknowledge `0xffff` per
cycle, and `+0x85c` = `0x80` at the end. The OS resets it in three places only: the cold initialiser (its own inline
loop of 16 cycles), power resume (the helper, 1 cycle) and target destroy (the helper, 16 cycles of mask 1)
(observed; G-09, G-10, G-14). The two code paths and their event-mask handling are in
[chapter 8](08-control-registers.md), section 8.2.1.

On the unit the 16 cycles complete (device; G-11). After them only six words of the register window besides the identity words are nonzero
(G-12; values in [chapter 8](08-control-registers.md), section 8.10), while the MMU registers and the
parameter-memory set-up survive: a frame after the reset drew as before with no MMU or parameter re-set-up (device;
G-65). The reset is also the recovery of a stalled core (section 2.6).

## 2.5 Clock gates and retention

The three clocks of the core (MBX bus, MBX 3D, MBX core) are gated by bits 7, 6 and 5 of `0x3c500068`, active low
(observed; G-04; [chapter 3](03-cpu-memory-map.md), section 3.2). The OS opens them around bring-up and closes the 3D
gate after every render completion while core and bus stay on as long as a display is connected (observed; G-59;
[chapter 10](10-os-driver.md), sections 10.2 and 10.11). On the unit the core kept its state with the three gates
closed for up to 1 s: the identity, the MMU control, `+0x85c` and the next frame were unchanged (device; G-05).

## 2.6 Faults and stalls

A stalled core raises no event: the status stays where it was (0 for a frame stall) and neither the status nor the
interrupt line reports the failure (G-54, G-107). The original driver has no GPU-specific recovery: no timer-based
hang detector and no reset on a timeout, and its waits without a limit can never end (observed; G-60; GPU-Q36;
[chapter 7](07-events-and-waits.md), section 7.9).

Every condition found on the unit that stalls the core or freezes the unit (the `arl` stall, the two-primitive stall,
the freeze with 160 unpaced quads, the render stalls of texture word 1 bit 30 and state word 0 bits 18 and 19, and
the effects that only lose a picture) is in the risk table of [chapter 15](15-device-findings.md), section 15.1.1. A
stalled core is recovered by the 16 reset cycles plus `+0x85c` = `0x80`, the OS's own initial reset sequence;
fewer measures are not enough. The recovery trials are in [chapter 15](15-device-findings.md), section 15.1.2 (G-65).
