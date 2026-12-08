# Chapter 7 — Events, status bits and waits

<a id="events-and-waits"></a>

What the iPod OS does with a status bit (the handler action) is observed in the firmware; what raises a bit is device: the
status register was polled around frames and single register writes. The tables keep the two apart, because the OS handler
contains cases for bits that nothing on the unit was seen to raise. The registers named here are in
[chapter 8](08-control-registers.md); the OS driver around the handler is in [chapter 10](10-os-driver.md).

## 7.1 The three event registers

| Register | Address | Role | Evidence |
|---|---|---|---|
| status | `0x3b00012c` | event bits in bits 10:0 and bit 15; bits 23:16 carry the FIFO occupancy (section 7.7) | G-17, G-26; observed `osos mem:0x083ac144`, `0x08299b10` |
| enable | `0x3b000130` | event enable mask; only bits `0x87ff` hold; the OS writes `0x8775` after bring-up | G-17; observed `osos mem:0x0823ab0e`, `0x0823ab2c`; device (a write of `0xffff` read back `0x87ff`, `0x8775` read back as written) |
| acknowledge | `0x3b000134` | writing a mask clears those status bits | G-17; observed handler, reset and parameter set-up writes |

The status register shows raw events: with the enable word 0, `0x8775` and `0xffff` (reads `0x87ff`) the same frame showed the same
bits `0x10`, `0x4c` and `0x100`; the enable word does not hide any of them from a read of `+0x12c` (device, G-18, G-16). The enable
word has two effects only: it gates the interrupt line (section 7.5), and it decides whether the summary bit `0x8000` appears
(section 7.3). Before the reset cycles `+0x12c`, `+0x130` and `+0x80` read 0 (device, G-12).

The OS enable word `0x8775` is made of bits `0x1`, `0x4`, `0x10`, `0x20`, `0x40`, `0x100`, `0x200`, `0x400` and `0x8000`; bits
`0x2` and `0x8` are not enabled (observed, G-17; the mask value is read at `osos mem:0x082900fc`). Bit `0x80` is also not in the
mask. The handler never needs the unenabled bits: `0x8` is cleared together with `0x4` (section 7.3) and `0x2` and `0x80` have no
case in the handler (observed, G-22).

## 7.2 The status bits

Each row gives the bit, what raises it on the unit and what the iPod OS interrupt handler does with it. "Store only" means the bit was
seen only after a CPU store of that value into `+0x12c` (section 7.4).

| Bit | Raised on the unit (device) | iPod OS handler action (observed) | Evidence |
|---|---|---|---|
| `0x1` | store only | acknowledge `0x1`, then pump the command rings (`MBX_CmdRingPump`, `osos mem:0x0822d99c`); the OS itself stores 1 to the status register to kick this pump after a flip command and in several waits | G-21, G-22, G-201 |
| `0x2` | store only | no case in the handler | G-21, G-22 |
| `0x4` | render pairs written, render completed (part of `0x4c`) | acknowledge `0xc`, set state flag `+0x80` | G-18, G-22, G-200 |
| `0x8` | part of `0x4c`; cleared by the acknowledge `0xc` that belongs to bit `0x4` | cleared with `0x4`, never tested alone | G-18, G-200 |
| `0x10` | end-of-scene word `0xf0000000` through window A (geometry done); also `+0x808 = 1` after `+0x804 = 1` with no scene sent | acknowledge `0x10`; mark the tile lists ready, pump the rings and thereby write the render job from interrupt context (`osos mem:0x0829a1b8`); with a dummy flush pending only set the geometry-done flag | G-18, G-57, G-62 |
| `0x20` | parameter memory full: read 0 until 66 quads (3 pages) and 133 quads (5 pages) were written and `0x20` after the next one, with the FIFO occupancy then stuck at 7; also a CPU store | acknowledge `0x20` first; `MBX_EventParamExhausted` (`osos mem:0x0829a21c`): pump the rings, continue the frame as a partial render ([chapter 10](10-os-driver.md), sections 10.7 and 10.8) | G-21, G-22, G-142 |
| `0x40` | parameter-memory set-up (`+0x6d8`); render pairs (part of `0x4c`); write of 1 to `+0x834` | acknowledge `0x40`, set state flag `+0x84` | G-18, G-19, G-34, G-200 |
| `0x80` | write of 1 to `+0x834` (with `0x40`: `0xc0`) | no case in the handler | G-19 |
| `0x100` | new context (`+0x81c`), context store (`+0x814`), context load (`+0x818`); 1 us to 3 ms after the write | acknowledge `0x100`, set state flag `+0x44` | G-18, G-28 |
| `0x200` | store only | acknowledge `0x200`, set state flag `+0x48`; nothing reads that flag | G-21, G-22 |
| `0x400` | the seven-word tail `0xf0000000`, six `0x70000000` words through window B | acknowledge `0x400`, call method 0 of a listener object (`osos mem:0x0829a0b4`) | G-22, G-43 |
| `0x8000` | not a source: reads set together with a pending enabled bit when the enable word has bit 15 set | no code tests it | G-20, G-22 |

Observations behind the "store only" rows: scenes, context transfers, resets, the window-B tail and the registers `+0x804`, `+0x808`,
`+0x80c` and `+0x834` were all run and none raised `0x1`, `0x2` or `0x200`; no hardware source was found for them or for
`0x8000` (device, G-21). Event `0x20` has a hardware source, a scene that fills parameter memory (device, G-142; the scene is in
[chapter 4](04-fifos-and-memory-maps.md), section 4.5.4). That a hardware condition for them exists on some other path is not excluded (open).

## 7.3 Completion rules

A completion is a status bit seen, then acknowledged. The rules below are those of the frame sequence of
[chapter 2](02-architecture.md); each was seen at a poll on the unit.

| Step | Complete when | Status read on the unit | Acknowledge | Evidence |
|---|---|---|---|---|
| new context, context store, context load | bit `0x100` | exactly `0x100` | `0x100` | G-18, G-28 |
| parameter-memory set-up (six pairs, `+0x6d8` last) | bit `0x40` | `0x40` | `0x40` | G-34, G-35, G-18 |
| geometry | bit `0x10` after the end-of-scene word `0xf0000000` | exactly `0x10` | `0x10` | G-18, G-55 |
| render | bits `0x4` and `0x40` both seen | `0x4c` (`0x40`, `0x08`, `0x04`) | `0xc` for the first half, `0x40` for the second | G-18, G-55, G-200 |

**Geometry done is `0x10` alone.** After the end word the status read exactly `0x10` in every completed frame (13 ladder frames and 96 of
99 program frames reached it, G-56). It is not a render event: the render job is written after it (G-57).

**Render done is two events.** The OS sets one flag for `0x4` (acknowledge `0xc`, which also clears `0x8`) and one for `0x40`
(acknowledge `0x40`); only when both flags are set does it clear them and run the render-done routine (`osos mem:0x0829a0c0`). The two
events may arrive in separate interrupts, so a polling driver must wait for both bits, and the value `0x4c` on the unit shows them
together with `0x8` (observed `osos mem:0x083ac144`; device, G-200, G-18). The acknowledge the OS writes for the first half, and the one used on the unit, is `0xc`.

**A context transfer is told apart only by what was written.** New context, store and load all end in `0x100`; the status does not say
which of the three finished. Each is cleared with `+0x134 = 0x100` (device, G-28), and the OS sets the one flag `+0x44` for all three
(observed, G-22).

**The parameter set-up shares its bit with render.** Bit `0x40` is raised by the set-up trigger and by a write to `+0x834`; the OS
treats it as a render half. A driver that polls for `0x40` after the set-up and acknowledges it before the first render avoids
carrying the set-up's bit into the render wait (device, G-18, G-19, G-34; this is a consequence of the shared bit, not a separately
tested rule).

**Bit `0x8000` is a summary bit.** It is not storable and not acknowledged. With enable bit 15 set it reads together with any pending
enabled bit: with enable `0x8775` frame events read `0x8010`, `0x804c`, `0x8100`, and stores of `0x1`, `0x20`, `0x200`, `0x400` read
`0x8001`, `0x8020`, `0x8200`, `0x8400`, while the stored `0x2` and `0x80` (not enabled) read `0x2` and `0x80`; with enable word `0x1`
a stored `0x1` reads `0x1` with no bit 15; with enable 0 it never appears (device, G-20). A poll of `0x10` must therefore mask the
value rather than compare for equality when the enable word has bit 15 set.

## 7.4 What a CPU store sets

The CPU can store bits `0x7ff` into the status register; bits 11 to 14 and bit 15 are not storable. The stored bit reads back set at
once and is cleared by `+0x134`. This holds with the enable words `1`, `0` and `0x8775`. A store of `0xffff` reads `0x7ff` (with
enable `0x8775`: `0x87ff`); a store of `0x8000` reads 0 (device, G-20).

This is the only source of `0x1`, `0x2` and `0x200` seen on the unit, and one of two for `0x20` (device, G-21, G-142). The OS uses the same mechanism on its own
account: it stores 1 to the status register after a flip command and in several of its waits, to make the interrupt handler's `0x1`
case pump the command rings (observed, G-201; the effect of the store on the unit, bit `0x1` at once with any enable word, is
device-confirmed). Because the line follows status AND enable (section 7.5), a CPU store of an enabled bit also raises the
interrupt line (inferred from G-16 and G-20).

## 7.5 The interrupt 53 line

The core has one interrupt output. It is source 53 of the chip's interrupt controllers, which is VIC1 input 21 (53 minus 32), mask
`0x00200000` (G-15; observed `osos mem:0x082a19ac`). The OS installs a trampoline (`osos mem:0x082a8070`) in the handler table
entry `osos mem:0x2200e9f0` = `0x082a8071`, walks the device records from `osos mem:0x085514d0` and calls the record's callback
`osos mem:0x083ac144` (G-15, observed).

**Level.** Reading the VIC1 raw register (`0x38e01008`) around a frame with enable word `0x8775`: bit 21 was 0 at
idle, 1 from geometry done (`0x8010`), still 1 at render done (`0x804c`), and 0 again after the acknowledge. With enable 0 the same
frame (`0x10`, `0x4c`) left bit 21 at 0. The line is therefore level sensitive and, with these two enable words, follows "any status bit enabled and set"
(device, G-16). The VIC1 masked status (`0x38e01000`) stayed 0 because the source was not enabled in the controller, and the VIC0
raw word did not change (device, G-16). Source 53 was not enabled in the controller during these runs (device, G-131). No handler ran in these line reads.

**Enable bit 15.** Only the enable words `0x8775` and 0 were used in the line reads, so whether the line depends on enable bit 15 (`0x8000`)
was not tested at the controller. A driver program that enabled only the event it was about to wait for (`+0x130` = `0x40`, `0x100` or
`0x10 | 0x4 | 0x40`, bit 15 clear) received no interrupt 53 at its first wait within the time limit, at every start of three programs;
the same driver with `+0x130` = `0x8775` written once after the reset cycles, its handler saving, clearing and restoring the word as the
OS does, received the interrupt three times per frame (geometry done `0x10`, render events `0x4` and `0x40`): 1,746 handler entries for 582
frames, 207 for 69 frames and 813 in a third run, with no expired wait (device, G-143). This is consistent with bit 15 gating the line
(inferred), but the first driver differed in more than that bit, so it is not established. Open (GPU-Q28 follow-up Q28b): the VIC1 raw
bit 21 read around one frame with enable `0x8775`, `0x0775`, `0x8054` and `0x0054` settles it; the behaviour of other handlers is open.

**Baseline raw bits.** Raw pending bits of VIC0 (5, 8, 19) and VIC1 bit 22 appear in the baseline of tests that use none of those
sources, so a single raw read cannot attribute them; the bit 21 reads above were taken around a frame with the enable word as the only
change (device, G-16).

A consequence for any handler: the OS handler's first action is to clear the core's event enables, which drops the line before the
status is read (observed `osos mem:0x0829a54c`, `0x083ac144`; the dropping is inferred from G-16). The status is then read and ANDed
with the saved enable mask, each bit is handled and acknowledged, and the enable mask is restored on exit (observed, G-22).
The source-side clear `0x00200000` to `0x38e0200c` belongs to the interrupt controller dispatch, not to the core
(observed `osos mem:0x22006638`, G-15).

### 7.5.1 The poll of `0x39400004`

After clearing the enables and before reading the status, the OS handler polls the word `0x39400004` until it no longer reads 1,
with no time limit (observed `osos mem:0x083ac144`, literal `osos mem:0x083ac338`, G-23). On the unit the word read 0 at every point
of a frame and 1 once, at the end of a register walk whose status held `0xc0` (device, G-24), so in the frame sequence the poll falls
through at once. The bus-word blocks, their device reads and the open points are in [chapter 3](03-cpu-memory-map.md), section 3.6
(G-23, G-24, G-25, GPU-Q23).

## 7.6 The OS handler as a sequence

The OS handler `osos mem:0x083ac144` (ARM) clears the core's event enables, polls `0x39400004` (section 7.5.1), reads
`+0x12c` ANDed with the saved mask, handles and acknowledges each set bit in the order `0x20`, `0x400`, `0x10`, `0x4`,
`0x40`, `0x100`, `0x200`, `0x1` (section 7.2) and restores the mask (observed, G-22, G-23); the steps with their
routines are in [chapter 10](10-os-driver.md), section 10.8. The geometry-done to render-start path runs entirely
inside this handler: the `0x10` case pumps the command rings, whose dispatch writes the render pairs (G-57). A handler
that merely acknowledges every status bit is therefore incomplete: the flag pairs `+0x80`/`+0x84` carry the render
completion and the render job itself is started from the `0x10` case.

## 7.7 FIFO occupancy as a wait source

Bits 23:16 of `+0x12c` are not an event. They carry the fill level of the command FIFO as the OS counts it. The window-B reserve
computes free bytes as `4 * (0x7b - ((status >> 16) & 0xff)) - reserved` and requires payload plus `0x1c` bytes (observed
`osos mem:0x08299b10`, G-42; the capacity `0x7b` = 123 entries). Reservation shares this occupancy with window A (G-48).

On the unit, with a pass-through program, 14-word quads and 7 pages of parameter memory, the field read 0 within 1 us after each burst
of 84 window-A words plus markers (27 bursts, 160 quads) and 0 after complete scenes
that raised no event, so the core consumes the stream even when it raises no event; the value `0x80` was read after a stalled vertex
processor had been fed a frame, which is more than the 123 entries the reserve calculation allows, and the CPU writes of that frame
did not block (device, G-26, G-65). A paced writer that waited for field 23:16 to read 0 after each burst of six quads ran 27 waits
to the end, each satisfied within 1 us (device, G-66).

The OS wait on this field has no time limit: the window-A reserve spins until room appears, and a failed reserve drops the words
silently (observed `osos mem:0x08228222`, `0x081eedfc`, G-48, G-60). The field is not a completion signal; completion is always an
event bit from section 7.2.

## 7.8 The waits measured

The first rows are polls of `+0x12c` from the CPU on 32 x 16 and 64 x 32 frames (72 and 288 drawn pixels); they bound the latency of the
event, not the throughput of the core. The two rows for the 240 x 376 target are means over many frames of a driver that waits for the
interrupt (582 and 69 frames for the first two scenes; the terrain strips as two passes of one run), with no expired wait and no reset.

| Wait | Typical | Range | Evidence |
|---|---|---|---|
| write `+0x81c` (new context) to `0x100` | under 1 us | 0 to 1 us; 256 us in one early run; store and load within 3 ms | G-67, G-28 |
| end word `0xf0000000` to geometry done `0x10` | 0 or 1 us | 0 to 3 us in stage 2 (0 or 1 us in 352 of 354 frames, the other two 38 and 115 us); a stage-9 program 118 to 121 us | G-67 |
| render pairs to `0x4c` | 16 us | 1 to 85 us | G-67 |
| geometry done, one dependent `add` | 0 to 1 us | adds about 0.108 us each: 125 adds 13 to 14 us, 250 adds 27 to 29 us (occasional 41 to 460 us) | G-68 |
| draw-complete wait after the long chain | 17 to 18 us | unchanged by the chain length | G-68 |
| stream start to geometry done, driver using the interrupt, 240 x 376 target | 1.58 ms for 19 primitives and 3,010 words; 2.38 ms for 298 primitives and 7,181 words | 2.80 ms for a lit terrain strip of 348 triangles, 4.86 ms for 851 triangles | G-144 |
| render start to both render events, same driver and target | 2.07 to 2.18 ms | 2.39 ms (348 triangles) and 2.69 ms (851 triangles) | G-144 |
| geometry done, 3.25 ms once | a single early observation | not seen again in 102 repeated frames (GPU-Q26, answered as to repetition); the cause is not explained | G-68 |
| one full test script (16 reset cycles of 500 us on and off, set-up, two frames, read-back) | 23 ms | 16 ms of it reset delay | G-69 |

The 0.108 us per add shows that the geometry-done wait grows with the vertex program length (device, G-68); that the vertex program
runs before `0x10` is raised is inferred. Instruction timing in general and the stage size remain open (GPU-Q13).

## 7.9 A wait that never ends

- **What the hardware does.** In a frame stall the core never raises `0x10` and the status stays 0: frames of two or more
  primitives without a state packet between them (19 scripts; status 0 for 200 ms or more with the occupancy field 0; G-54) and a
  vertex program that reads `a0` one or two instructions after `arl` (G-107). The core does not recover by itself; the recovery that
  worked is the initial reset sequence (G-65; [chapter 15](15-device-findings.md), section 15.1.2).
- **What the OS does.** Almost every OS wait takes 0.5 s in 50 us steps and a failure at frame start is a panic. The unlimited waits are
  the window-A reserve, the two waits in the buffer-manager register set-up, the spin on status bit `0x40` in the parameter set-up and the
  `0x39400004` poll. There is no GPU hang detector and no reset on a timeout; the reset is called only from device initialisation,
  power resume and target destroy (observed, G-60, G-14). What the hardware does if an unlimited wait never ends beyond the stall
  described is open (GPU-Q36).
- **Unit froze.** 160 unpaced quads at 3 and 5 pages of parameter memory froze the unit and no status of those runs was read (device,
  G-66; [chapter 15](15-device-findings.md), section 15.1.2). With the writes paced the core stopped taking the stream at about 67 and 134
  quads after raising `0x20` (device, G-142); a CPU write that blocks on a FIFO the core no longer takes would fit (inferred, GPU-Q25).

A driver written for the unit therefore needs its own limit on every poll of `+0x12c`: neither the status nor the interrupt line
reports a stalled core.

## 7.10 Polling order and acknowledge rules for a driver

1. Poll `+0x12c` for the bit of the step (table 7.3) with a time limit of the order of 0.5 s (the OS value, G-60). With enable bit 15
   set, test the bit with a mask, because `0x8000` is added to the read.
2. Acknowledge exactly the bits seen: `0x100` for a context step, `0x10` for geometry, `0xc` and `0x40` for render (G-18). Writing
   `0xffff` is accepted and was used by the reset and by the recovery trials (G-10, G-65).
3. Do not start the render-pair writes before `0x10` has been seen: the OS writes the render job from the `0x10` case (G-57).
4. After the render pairs, wait for both `0x4` and `0x40`; the value `0x4c` is the complete state (G-18, G-200).
5. After the parameter-memory set-up, the bit `0x40` is the completion (G-34); acknowledge it before the render wait so that the
   render wait sees only the render's bits (section 7.3; G-18).
6. A pending bit stays until acknowledged; the window-B tail's `0x400` stayed pending (device, G-43), so a stale bit from an earlier
   test is carried into the next wait unless the status is cleared with `+0x134` first (the OS and the reset clear with `0xffff`, G-10).
7. When the enable word is 0 the status can still be polled (G-18); an interrupt-driven driver sets enable `0x8775` and must clear the
   enables first thing in the handler (section 7.5).
