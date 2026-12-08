# Chapter 14 — Evidence interpretation

<a id="evidence-interpretation"></a>

What the outcomes of [chapter 13](13-evidence.md) are taken to show, by topic, and which shortcuts they do not
support.

## 14.1 Required distinctions

| Evidence | Valid conclusion | Invalid shortcut |
|---|---|---|
| An original routine executed with controlled inputs writes registers in a given order (G-09, G-10, G-34) | the firmware's sequence is that order | the hardware requires that order, or that every write is needed |
| A frame completes with status `0x4c` (G-18, G-56) | the sequence completed for that scene and state | the picture is correct, or the state packet is right |
| A frame completes and draws nothing (G-75, G-76, G-85) | the geometry and render events can occur without a visible write | the core accepted the setting; the effect of the registers is understood |
| Status stays 0 for 200 ms and the occupancy field reads 0 (G-54, G-66) | the core did not raise geometry done for that scene within the observation | an exhausted parameter memory, a depth fault or an unsupported primitive |
| The status reads `0x20` and the occupancy field stays 7 for 200 ms (G-142) | the core flagged the scene as not fitting and stopped taking the stream | that the OS recovery (growth buffer, restart) resumes it; that unpaced writes are blocked by it (inferred only) |
| A scene with two or more primitives and no state packet stalls (G-54) | that frame form does not complete on this unit | the registers that were also set in a given script caused the stall (G-84) |
| Two-primitive frames complete with a state packet before the second (G-54) | a state packet is sufficient in the forms tried | the packet is the necessary condition; the number of primitives per frame is bounded |
| A state-word bit flip changes a flat-colour picture (G-78) | that bit changes the output of that scene | the bit's mechanism or its field meaning |
| A state-word bit flip changes nothing in a flat frame (G-78) | no effect on a flat colour with no other state | the bit is unused |
| A CPU store sets a status bit (G-20, G-21) | the register accepts the bit | a hardware condition raises it |
| A status bit appears after a register write (G-19, G-62) | that write raises the bit on an idle core | the write's internal effect on the core |
| The interrupt line follows status AND enable (G-16) | the line level, read at the interrupt controller with enable words `0x8775` and 0 | that enable bit 15 gates it (no run changed only that bit; G-143), or the controller's trigger mode |
| A driver with enable `0x8775` receives 3 interrupts per frame; one with single-event enables and no bit 15 receives none (G-143) | the first driver's setting did not deliver the interrupt | that bit 15 is the cause: the two drivers differed in more than that bit |
| The renderer string names the stack (G-01) | the software's target name | a hardware identification; the ID registers give that (G-07) |
| A quad covers the viewport-formula rectangle (G-51) | the mapping for whole-pixel edges on the measured sizes | fractional coverage, sub-pixel position or larger targets |
| A poll interval measures a wait (G-67, G-68) | the latency of that status step seen from the CPU | a throughput of the core: the frames hold one or two primitives |
| A read of a register after a write reads back (G-25) | the word stores the value | the word has a consumer; it changes any behaviour |
| A plain register walk reads values (G-12) | the values at that point of the test script | the registers are constants: values change with the state |
| One unit, core type 2 (G-07) | the behaviour of that unit | another unit, another revision, core type 1 |

The outcome names of [chapter 1](01-overview.md), section 1.2, keep these apart: in a **frame stall** (and a
render stall) the script ends, the CPU and USB keep running and the reset cycles recover the core (G-65); when the
**unit froze** (the 160-quad scenes at 3 and 5 pages, G-66) nothing of the script was returned and a reboot was
needed.

## 14.2 Order and state contamination

A device result depends on the state that earlier cases of the same test script left:

- A stalled vertex processor keeps its state until the reset cycles run; the 16 cycles plus `+0x85c` = `0x80`
  recover it and leave the MMU and the parameter set-up intact (G-65). A recovery by acknowledge, by `+0x85c`
  alone or by one reset cycle is not enough, so a later case that follows a stall without the full recovery
  does not measure its own question.
- Program residency persists across frames: a stage-11 program that was uploaded stays until it is erased, and
  an erased range word persists (G-76). A fill measured after a stage-2 program therefore depends on what was
  uploaded before.
- Constants persist across frames and a constant that was never written reads 0 (G-109). A constant read in one
  case may be the value uploaded by an earlier case; the controls reset the constants they read.
- A second context slot holds its own tile list; the picture after a context load comes from the tile list in
  memory (G-29).
- The enable word and the status bits left by an earlier register walk (`0xc0` after the write to `+0x834`,
  G-19) are carried into the next case unless they are acknowledged.
- The MMU keeps a stale entry until a flush (G-33): a test that remaps a page needs the flush as a variable.

A case set that is run in fresh state for each case cannot show these dependencies; the long scripts that run
many frames in sequence do.

## 14.3 Reading the vertex-processor results

- A colour byte is the only output of a vertex-program case. The result is `floor(256 c)` with a one-step
  reduction above 128 (G-118); every comparison with a model value uses that rule, so an expected value is
  stated in the output scale.
- An instruction that does not write a register leaves the register at its preset; the observation that a
  register stays 0.5 shows no effect of the instruction, not an effect of the preset (G-103).
- A nan lane is told apart from an infinity only by an ordering instruction (G-116); a product of zero and infinity was identified this way (G-135), but a negative nan and -inf compare alike; a nan stored as colour is
  255 and an infinity is also 255, so an arithmetic result cannot be identified from the colour (G-115).
- Timing per instruction comes from the slope of the geometry-done wait against the chain length (G-68); the
  colour of the long chains is a constant factor of about 3 over the sum when the accumulator was never written (G-121, G-137), so the slope does not
  extend to correctness of a long chain; a program that reads a temporary before writing it depends on what ran before.
- A stall at `arl` distance 1 and 2 is a measured hazard of the instruction pair (G-107); the cause is open.

## 14.4 Reading the renderer results

- The quartered area of the first 3-D frames was an effect of one extra zero word in the state packet (G-52),
  not a viewport formula; when a packet has exactly the words its mask selects the rectangle is the formula
  rectangle (G-51).
- The missing blue of the OS blit texture was the colour-mask value 1 of the texture word, not a missing
  channel (G-88).
- The unproven features (blending against a destination, logic op, anti-aliasing, trilinear, PVRTC) are
  unproven for these reasons: a state packet between two primitives changed no blend setting (G-83), the three-quad blend frames did not complete (G-141) and the
  anti-aliasing registers blanked the frame (G-85). The depth test is seen working inside one frame (G-138); the first depth scene had stalled because no packet separated its quads (G-84). None
  of these is a result of the form "the feature is absent".
- The bounded searches of the firmware (G-03, G-22, G-23, G-99) carry the limit of [chapter 1](01-overview.md),
  section 1.1.
