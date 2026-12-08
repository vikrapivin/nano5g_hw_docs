# Chapter 15 — Device findings: risks and what only the device settled

<a id="device-findings"></a>

This chapter holds the hazards found on the unit (section 15.1), with the recovery of a stalled core and the unit
freeze (section 15.1.2), and the results that contradicted a first reading or are not yet settled (section 15.2).
The measured values of all other device results are in [chapter 13](13-evidence.md).

## 15.1 Risks

Risk levels use the outcome names of [chapter 1](01-overview.md), section 1.2: **0** = frame completed as intended,
no consequence; **1** = frame completed but drew nothing or drew wrongly, and the core continues without a reset;
**2** = frame stalled or render stalled (the script ends; the core needs the 16 reset cycles), or the unit froze (a
reboot is needed). The recovery of a stalled core is the 16 reset cycles plus `+0x85c` = `0x80` (G-65); an
acknowledge, `+0x85c` alone or one reset cycle are not enough (section 15.1.2).

### 15.1.1 Risk table

| # | trigger | observed effect | risk | recovery | finding |
|---|---|---|---|---|---|
| 1 | read of `a0` one or two instructions after `arl` (distance 3 and more works); the programs are in the hazard table of [chapter 6](06-opcode-reference.md), section 6.4 | frame stalled: the vertex processor stops; no event; status stays 0 | 2 | 16 reset cycles plus `+0x85c` = `0x80` | G-107, G-65 |
| 2 | two or more primitives in a frame with no state packet between them (2 to 160 quads, 3, 7 and 31 pages, paced or not) | frame stalled: geometry done never raised; status 0 for 200 ms or more; FIFO drained | 2 | 16 reset cycles (used between cases) | G-54, G-65 |
| 3 | 8 to 250 dependent adds in frames of two or more quads | frame stalled, the same stall as row 2; the colour of 125- and 250-add chains read 255 where 0.5 is exact | 2 | reset as row 2 | G-121 |
| 4 | 160 unpaced quads (2,240 words) with 3 pages of parameter memory (twice) or 5 pages (once) | unit froze: it stopped answering on USB after the checkpoint that precedes the frame; no status was read; a reboot was needed | 2 | none found; not run again; at 7 and 31 pages the script ended (frame stalled, row 2) | G-66 |
| 5 | 8 quads at 3 pages, or 160 paced quads at 7 pages | script ended, frame stalled (the row 2 stall); no freeze, no `0x20` | 2 | 16 reset cycles, as row 2 | G-66, G-54 |
| 6 | texture word 1 bit 30 alone (trilinear) | render stalled: geometry done `0x10`, render done never within 200 ms | 2 | reset | G-90 |
| 7 | state word 0 bit 18 or bit 19 set | render stalled: geometry done `0x10`, then the render wait ends with status `0x8` pending | 2 | reset | G-78 |
| 8 | header payload bit 27 flipped in the 3-D pass-through frame | frame stalled: geometry done never raised (status `0x100` seen, `0x10` never, 200 ms) | 2 | reset | G-78 |
| 9 | header payload bit 18 flipped | the frame draws nothing | 1 | none needed | G-78 |
| 10 | depth registers `+0x674`, `+0x6dc`, `+0x610`, `+0x85c` bit 19, together or each alone, before a two-quad frame | frame stalled (status `0x100`, then 0 after 200 ms); the same two-primitive form also stalls with normal registers, so these are not shown to be the cause | 2 | reset | G-84, G-54 |
| 11 | anti-aliasing registers, `+0x644` = `0xc` alone included | frames complete and draw nothing | 1 | none needed | G-85 |
| 12 | one extra zero word before the viewport block in the state packet | the six viewport words shift by one; the quad is quartered | 1 | send exactly the words the mask selects | G-52 |
| 13 | state-packet mask bit 6 (`+0xe0` word read) with an oversized quad on a 64 x 32 target | rows 24..31 lost | 1 | none needed | G-53 |
| 14 | changed MMU level-2 entry without an MMU flush | the entry is ignored; the next frame writes the old page | 1 | flush the page range, then the old page receives nothing | G-33 |
| 15 | texture colour-mask field (texture word 0 bits 8:5) with the value 15 | draws nothing; the value 1 zeroes blue, 8 zeroes alpha | 1 | none needed | G-88 |
| 16 | state word 0 `0x22224f80` in the textured quad (bit 8, colour write off, set) | draws nothing | 1 | none needed | G-89 |
| 17 | 2-D fill without the stage-11 program resident (stage-2 program, erased range word, nothing) | draws nothing | 1 | load stage 11 | G-76 |
| 18 | window-B tail in place of or after the end word | event `0x400`; the scene does not end | 1 | not recorded | G-43 |
| 19 | one reset cycle, acknowledge or `+0x85c` alone after a stall | no pixels, or events (`0x4c`) without pixels; status `0x00800000` with `+0x85c` alone | 1 | the full 16 cycles | G-65, G-26 |
| 20 | clock gates closed for up to 1 s | none: identity, MMU control, `+0x85c` and the next frame unchanged; no register access while closed | 0 | none needed | G-05 |
| 21 | CPU stores into the status register, `+0x804`, `+0x808`, `+0x80c`, `+0x834` on an idle core | visible effects only (`0x1`, `0xc0`, `0x10`); later frames normal | 0 | none needed | G-19..G-21, G-62 |
| 22 | bus words `0x3d500400`, `0x3d500404` stored with 0 or 1 | plain words: survive resets and later test scripts, no effect on a frame | 0 | none needed | G-25 |

### 15.1.2 Recovery and the unit freeze

**Recovery of a stalled vertex processor** (device, one run each; G-65). The stall was produced by a vertex program
that read `a0` in the instruction after the `arl` (no event, status 0; G-107). A good frame after each
attempt:

| attempt after the stall | result of the next frame | finding |
|---|---|---|
| nothing | no pixels | G-65 |
| acknowledge `0xffff` | no pixels | G-65 |
| `+0x85c` = `0x80` alone | no pixels; status `0x00800000`, FIFO occupancy field `0x80` (more than the 123 entries the OS reserve calculation allows), CPU writes of the next frame completed without blocking | G-65, G-26 |
| one reset cycle (`0x111`, 500 us, 0, 500 us, acknowledge `0xffff`) | the frame ran and raised `0x4c` but drew no pixels | G-65 |
| 16 reset cycles plus `+0x85c` = `0x80` | the frame drew exactly as before the stall, with no MMU or parameter-memory re-set-up: the MMU and the parameter set-up survive | G-65, G-31, G-35 |
| 16 cycles followed by the MMU and parameter set-up | also drew | G-65 |

The working recovery is the OS's own initial reset sequence (G-10). Counts between 2 and 15 cycles were not run
(open, GPU-Q33); whether the MMU registers also survive a reset with fewer cycles was not separated.

**Unit froze at 3 and 5 pages.** The parameter-memory runs drew on a 32 x 16 target after the reset, the MMU and a
set-up of N pages, with a pass-through program: 160 quads of 14 words each (header, output word, four vertices of
three words) and one window-C marker per quad, 2,240 words and 8,960 bytes of vertex words (G-66). Results:

- 160 unpaced quads at 3 pages (twice) and 5 pages (once): the unit froze; it stopped answering on USB after the
  checkpoint that precedes the frame, at the same step each time; no status was read and a reboot was needed.
- 160 unpaced quads at 31 pages and at 7 pages (two runs), 160 paced quads at 7 pages (27 waits, each satisfied
  within 1 us) and 8 quads at 3 pages: script ended, frame stalled; status 0, no `0x10`, `0x4c` or `0x20`, the frame
  buffer untouched and the occupancy field 0. Growing the set-up afterwards to 31 pages (`+0x82c` and `+0x6d8` again)
  did not raise the `0x40` that the first set-up raises.
- Not run: 6 pages, 16 and 32 quads at 3 pages, paced writes at 3 and 5 pages.

The silent scenes occur at 31 pages and with 8 quads, so they are the row 2 stall (G-54), not a parameter-memory
effect, and no run was a valid exhaustion test. The freeze depends on the page count and appears only with 160
unpaced quads at 3 and 5 pages; the vertex words alone exceed the 8,192 bytes of the two pages after the seed page of
the 3-page set-up. The cause is open (GPU-Q25): a CPU write into window A that blocks once parameter memory is full
would fit the page dependence, but in the stalled-core recovery CPU writes into a stream window the core no longer
drained did not hang the unit (G-26, G-65).

**Two-primitive stall.** Every frame of two or more primitives without a state packet between them stopped before
geometry done: 19 scripts, against 145 frames that completed with a state packet before the second primitive (G-54).
Which part of that packet matters was not separated. The stall confounds the exhaustion tests (G-66) and the depth
tests (G-84).

## 15.2 Results that contradicted the static reading

Each row names the first reading, what the device showed, and why the first reading was wrong where that is known.

| # | first reading | device result | explanation | finding |
|---|---|---|---|---|
| 1 | a 3-D pass-through quad covered a quarter of the expected area | the quad covers exactly the rectangle of the viewport formulas | the state packet carried one extra zero word before the viewport block; the six words were shifted by one. This was a packet word-count effect, not a property of the rasteriser; the shifted block reproduces every earlier rectangle | G-51, G-52 |
| 2 | the texture blue channel is missing from the OS blit texture, taken as a lane or format limit | blue arrives when the colour-mask field (texture word 0 bits 8:5) is 0 | the OS value 1 is a mask that zeroes byte 0 of the result; bit n zeroes byte n | G-87, G-88 |
| 3 | exhausting parameter memory raises event `0x20`, which the handler turns into a partial render | not tested, so neither confirmed nor contradicted: the runs whose script ended stalled in the two-primitive case (row 2 of section 15.1.1) and raised no `0x20`; the frozen runs returned no status | no run was a valid exhaustion test; whether any scene on this unit raises `0x20` is open (GPU-Q25) | G-22, G-66, G-54 |
| 2 | the freeze of the unit with 160 quads at 3 and 5 pages is the CPU blocked on a full stream window | in the stalled-core test CPU writes into a stream window the core no longer drained did not hang the unit | a blocked CPU is not shown; the cause is open (GPU-Q25) | G-66, G-65 |
| 3 | the depth registers stop the geometry of a two-quad frame | the two-quad form also stalls with every depth register at its normal value | the stall is the two-primitive case; the depth registers are not shown to be the cause | G-84, G-54 |
| 4 | the render descriptor holds a background that clears the frame buffer | an empty scene leaves the frame buffer unchanged; `+0x63c` never reached it | the OS draws clears as quads through stage 11 and uses no bypass | G-75, G-77 |
| 5 | MMU control bit 24 is a busy flag | it stays set for 100 ms and the next flush of any range clears it | not a busy flag; the condition that sets it is open | G-32 |
| 6 | a window-B tail ends a scene | `0x400` is raised and the scene does not end | the tail is not an end word | G-42, G-43 |
| 7 | events `0x1`, `0x2`, `0x200`, `0x20`, `0x8000` have hardware sources | only a CPU store set them in any run | no source found; `0x8000` is an enable-gated summary bit | G-21, G-22 |
| 8 | a 3.25 ms geometry-done wait is a property of a program | not seen again in 102 repeated one-quad frames | not explained | G-68 |
| 9 | a restore of vertex state follows a context load | the picture after the load came from the tile list in memory | not shown; the second scene was drawn because both slots shared one list | G-29 |
| 10 | the 125- and 250-add chains give a colour of 0.5 | read 255 | not explained (open) | G-121 |
