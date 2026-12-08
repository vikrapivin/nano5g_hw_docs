# Chapter 8 — Control registers

<a id="control-registers"></a>

This chapter is the only place with the register values, write masks, read-back values and MMU registers; the
offset index of [chapter 3](03-cpu-memory-map.md), section 3.4, points here. The registers are grouped by function.
The names describe how the iPod OS uses a register; where a field meaning is unresolved the text says so. A register
is a *pair* when the OS writes it as part of an ordered list of offset and value pairs (`MBX_WriteRegisterPairs`,
`osos mem:0x082482e2`); the order of such a list is part of the evidence. The status bits behind `+0x12c`, `+0x130`
and `+0x134` are in [chapter 7](07-events-and-waits.md); the use of the pairs in a frame is in
[chapter 2](02-architecture.md).

## 8.1 Register map by group

| Group | Offsets | Section |
|---|---|---|
| reset and mode | `+0x80`, `+0x85c` | 8.2 |
| event registers | `+0x12c`, `+0x130`, `+0x134` | 8.3 |
| start, continue, resume, restart | `+0x800`, `+0x804`, `+0x808`, `+0x80c`, `+0x834` | 8.4 |
| context transfer | `+0x810`, `+0x814`, `+0x818`, `+0x81c`, `+0x820`, `+0x864`, `+0x6ec` | 8.5 |
| parameter-memory set-up | `+0x6d8`, `+0x824`, `+0x828`, `+0x82c`, `+0x838`, `+0x83c` | 8.6 |
| geometry pairs | `+0x840`, `+0x844`, `+0x84c`, `+0x850`, `+0x854`, `+0x858` | 8.7 |
| render pairs | twenty, `+0x608` to `+0x860` | 8.8 |
| write masks of `+0x600..+0x6fc`, `+0x820..+0x864` | measured | 8.9 |
| read-back values | measured | 8.10 |
| MMU | `+0x1000..+0x102c` | 8.11 |
| identity | `+0xf00`, `+0xf10`, `+0xfe0..+0xffc` | 8.12 |
| write-only triggers | list | 8.13 |

## 8.2 Reset and mode

### 8.2.1 `+0x80` reset control

The mask is `0x111`; the individual reset domains of its three bits are unresolved (observed `osos mem:0x08242064`, G-10). A reset
cycle writes `0x111`, waits 500 us (500 ticks of the free-running 1 MHz counter at `0x3c7000b4`), writes 0 and waits 500 us again. Two code paths run it. The
cold initialiser (`osos mem:0x082900fc`) has its own inline loop and does not call the helper: 16 cycles, events disabled between the
two writes of each cycle, an acknowledge `+0x134 = 0xffff` after each, then `+0x85c = 0x80`; it restores no event mask, and `0x8775` is
written to `+0x130` after the interrupt install (observed, G-09). The standalone helper `osos mem:0x08242064` saves the event enable mask
`+0x130` and disables the events, runs the requested number of cycles (the cycle count and the mask subset are parameters), writes
`+0x85c = 0x80` and restores the saved event enable mask (observed and executed, G-10). The helper is called only from power resume
(1 cycle, resume from power state 3) and target destroy (16 cycles of mask 1, when a list is complete but not rendered); with the initialiser's loop these are the only places that reset the core (observed,
G-14).

On the unit the 16 cycles of `0x111` and 0 with 500 us waits and `+0x85c = 0x80` complete; `+0x80` reads 0 afterwards (device, G-11).
The MMU and the parameter set-up survive the reset (device, G-65). The 16 cycles plus `+0x85c = 0x80` recover a stalled vertex
processor; the recovery trials are in [chapter 15](15-device-findings.md), section 15.1.2 (G-65, GPU-Q33).

### 8.2.2 `+0x85c` mode and tile counts

| Item | Value | Evidence |
|---|---|---|
| before the first reset | reads `0x00008000` | device, G-11 |
| after the reset helper | reads `0x80` | device, G-11 |
| after frames, with the clock gates cycled | `0x001400e1` | device, G-05 |
| writable bits | `0xfffdffff` (bit 17 does not hold) | device, G-13 |
| geometry-start value | `(plan & 0xfffffc77) \| (old & 0x388) \| 0x80` | observed `osos mem:0x082c1a88`, G-55 |
| plan | `((X-1) & 0xfe) << 19 \| (Y-1) << 10 \| 0x400e1`, then bit 1 = anti-aliasing, bit 2 = anti-aliasing double height, bit 19 = depth buffer, bit 18 cleared for one scissor case | observed `osos mem:0x081e35e0`, G-55 |

Bits `0x388` (bits 3, 7, 8, 9) are preserved from the register at every geometry start; the OS never sets them in the plan (observed,
G-55). X and Y are the padded tile counts across and down of the render target (G-74, G-40). The geometry-start write is a
read-modify-write in the OS: the value is taken from the plan and from the register's current content. The effect of bit 19 of this register on the depth path was tried together with
`+0x674`, `+0x6dc` and `+0x610` and each alone, first always followed by a two-quad frame that never completed; the same two-primitive form
stalls with normal values (device, G-84). With one primitive per frame, and with a mask-1 packet between two quads, `+0x6dc` = `0x3f800001`
makes the depth test work, `+0x674` and `+0x85c` bit 19 change nothing, and `+0x610` = `(X - 1) << 7 | 3` blanks every frame (device, G-138, G-139).

## 8.3 Event registers

| Register | Value and behaviour | Evidence |
|---|---|---|
| `+0x12c` status | event bits `0x7ff` storable by the CPU; `0x8000` summary bit not storable; bits 23:16 FIFO occupancy (window B and the window-A reserve); reads 0 before the reset cycles and after them; the occupancy field read `0x80` after a stalled core was fed a frame | observed ISR `osos mem:0x083ac144`, capacity calculation `0x08299b10`; device, G-12, G-20, G-26 |
| `+0x130` enable | event enable mask, polarity 1 in this configuration; holds `0x87ff` (a write of `0xffff` reads back `0x87ff`, `0x8775` reads back as written); the OS writes `0x8775`; the reset helper saves and clears `0xffff` and restores the old value | observed `osos mem:0x0823ab0e`, `0x0823ab2c`, the initialiser; device, G-17, G-10 |
| `+0x134` acknowledge | writing a mask clears those bits; the OS writes `0xc`, `0x10`, `0x40`, `0x100`, `0x20`, `0x400`, `0x200`, `0x1` and `0xffff` | observed, G-17, G-22 |

The full bit table, the sources of every bit and the handler's actions are in [chapter 7](07-events-and-waits.md).

## 8.4 Start, continue, resume and restart

| Register | OS use | Behaviour on the unit | Evidence |
|---|---|---|---|
| `+0x800` | write 1: start geometry after the six geometry pairs; also continue after a restart and in the dummy flush | not enough alone for a frame; a frame needs the pairs, the scene words and the end word | observed `osos mem:0x082c1a88`, G-55; device, G-56 |
| `+0x804` | write 1 on the submit-resume path and after a render when geometry restarts | on an idle core a write changes no readable register and raises no status; reads back 0 | observed `osos mem:0x08299d58`, G-61; device, G-62 |
| `+0x808` | write 1 in the partial-render restart | alone raises nothing and reads back 0; after `+0x804 = 1` it raised `0x10` with no scene sent | observed `osos mem:0x082a2124`, G-61; device, G-62 |
| `+0x80c` | write 0 in the partial-render restart, before `+0x808` | alone raises nothing and reads back 0 | observed, G-61; device, G-62 |
| `+0x834` | write 1 in the surface-destroy path | raises status `0xc0` (events `0x80` and `0x40`) on an idle core, `0xd0` with `0x10` pending; reads back 0; the next frame is normal | observed `osos mem:0x082d5a40`; device, G-19 |

`+0x804`, `+0x808` and `+0x80c` alone change nothing readable and the pair `+0x804` then `+0x808` raises
geometry done (G-62); that is device behaviour of the writes, not an explanation of the OS use (the purpose as a partial-render
restart is inferred, G-61). The role of the write to `+0x834` in the OS (destroy a surface after a dummy flush) and what its result
means for the core are open; the register walk of the write-mask test wrote `+0x834` and so left the status at `0xc0`, which is the
source of that status in the walk (device, G-19, G-12).

## 8.5 Context transfer

The core has two hardware context slots (observed, G-27). The paths at `osos mem:0x081ccfb8`, `0x081cd060`, `0x081c78e4` and
`0x082f0744` write, in this order for a store or load: `+0x864`, `+0x820`, then `+0x810` for the explicit-slot path, then the
trigger (observed, G-27).

| Register | Use | Mask or value | Evidence |
|---|---|---|---|
| `+0x810` | select the context slot (0 or 1); `0` for the new-context path of the first frame | selector; its write mask and read-back were not measured (the walk covered `+0x820..+0x864` and `+0x600..+0x6fc` only) | observed, G-27, G-28 |
| `+0x814` | write 1: store the selected context to memory (direction naming inferred) | write trigger; raises `0x100` within 3 ms | observed; device, G-27, G-28 |
| `+0x818` | write 1: load the selected context from memory (direction naming inferred) | write trigger; raises `0x100` within 3 ms | observed; device, G-27, G-28 |
| `+0x81c` | write 1: start a new context in the selected slot | write trigger; raises `0x100` within 1 us | observed; device, G-27, G-28 |
| `+0x820` | context backing address | mask `0x01ffff00` | observed (OS mask), device (held bits), G-27, G-13 |
| `+0x864` | auxiliary context address | OS mask `0x01ffc000`; held bits on the unit `0x01ffff00` | observed, device, G-27, G-13 |
| `+0x6ec` | context slot used for the render; set before the render pairs | holds bit 0 only (mask `0x1`) | observed `osos mem:0x08299d58`, literal `0x08299fc4`; device, G-28, G-13 |

A second slot (`+0x810 = 1`, `+0x81c = 1`, `+0x6ec = 1`) rendered a second scene on the unit. After render in slot 0, store, render in
slot 1, load and render in slot 0 the picture was the second scene, because both scenes shared one tile list; a restore of vertex
state by a context load is not shown (device, G-28, G-29, GPU-Q29). The two address registers hold bits 24:8 on the unit (25-bit device
addresses, 32 MiB); the OS's own mask for `+0x864` is narrower than what the register holds (device, G-13, G-38).

## 8.6 Parameter-memory set-up

Six ordered register pairs, written by the routine at `osos mem:0x082df920`; the last write starts the set-up and the completion is
status bit `0x40` (observed and executed, G-34).

| Order | Register | Value | Held bits (device) | Evidence |
|---|---|---|---|---|
| 1 | `+0x824` | device address of the 16 KiB parameter page table (not an MMU level-2 table) | `0x01ffff00` | G-34, G-13 |
| 2 | `+0x828` | first page index: `(P >> 12) + bias` | `0x00001fff` | G-34, G-13 |
| 3 | `+0x82c` | last page index, inclusive: `(P >> 12) + bias + pages - 1` | `0x00001fff` | G-34, G-13 |
| 4 | `+0x838` | 1; field semantics unresolved | none (reads 0) | G-34, G-13 |
| 5 | `+0x83c` | parameter-memory base P | `0x01fff000` | G-34, G-13 |
| 6 | `+0x6d8` | `0x09000000`; starts the set-up | not walked (start action) | G-34, G-13 |

P is the device address of the parameter memory; the OS caller uses bias 1 (observed, G-34). The set-up with a seed page and 31 pages
(128 KiB) was accepted and event `0x40` appeared (device, G-35). The MMU and the parameter set-up survive a reset (device, G-65).
The OS parameter memory has 4 KiB granularity plus one extra page, an 8 MiB cap and a default of 512 KiB (observed, G-37). A grown
set-up (`+0x82c` and `+0x6d8` again) after a failed 7-page scene did not raise the `0x40` that the first set-up raises (device,
G-66). The seed is 26 words with three literal words, patched per render (observed, G-36).

## 8.7 Geometry register pairs

Six pairs written in this order at geometry start, followed by `+0x800 = 1` (observed `osos mem:0x082c1a88`, `0x081e35e0`, G-55).
`MBX_BuildTargetRegisterPlan` builds all geometry and render values in one plan with one code path; anti-aliasing (AA) and the depth
buffer change individual fields. W and H are the surface width and height in pixels, X and Y the padded tile counts.

| Register | Value | Held bits (device) | Evidence |
|---|---|---|---|
| `+0x840` | device address of the context buffer (target field `+0x3c`) | `0x01ffff00` | observed, G-40, G-13 |
| `+0x844` | tile-list base (same value as `+0x608`) | `0x01fffffc` | observed, G-13 |
| `+0x84c` | `W << 16` (`0x07ff0000` at W = 2048); doubled with AA; width in bits 26:16 | `0x07ff07ff` | observed, G-13, G-40 |
| `+0x850` | `H << 16` (`0x03ff0000` at H = 1024); doubled with AA; height in bits 25:16 | `0x03ff03ff` | observed, G-13, G-40 |
| `+0x854` | constant `0x3727c5ac` (1.0e-5 as a float) | `0x7ffffff0` | observed, G-13 |
| `+0x858` | constant `0x3727c5ac` | `0x7fffffff` | observed, G-13 |

`+0x848` holds `0x00ff7fff` in the write walk and is not written by the OS in this list (device, G-13). A 3-D pass-through quad covers
exactly the rectangle the viewport formulas give on both tile plans (G-51); the tile plans differ by the core-type input of the tile
grid (G-74), not by these registers.

## 8.8 Render pairs

Twenty pairs, written by the submit callback from interrupt context after geometry done, after the seed patch and after `+0x6ec`
(observed `osos mem:0x08299d58`, `0x081e35e0`, G-55, G-57). Order, for the no-anti-aliasing, no-depth-buffer case:
`608, 610, 614, 618, 61c, 63c, 644, 648, 64c, 650, 654, 658, 65c, 660, 674, 6d0, 6dc, 860, 60c, 680`. The register `+0x680` is last and
starts the render (observed, G-55). The values below are those of the OS plan for the case without anti-aliasing or a depth buffer;
they are observed in the routine and not separately measured on the unit (G-55). The third column is the bits that held on the unit
when all ones were written (device, G-13).

| Order | Register | OS value | Held bits | Notes |
|---|---|---|---|---|
| 1 | `+0x608` | tile-list address, a context-dependent address (`osos mem:0x082c1a88`); its format is unresolved | `0x01fffffc` | same as `+0x844` |
| 2 | `+0x610` | `0x00030001`; with depth buffer `(macro-padded X - 1) * 0x80`; bit 1 = depth buffer used; bit 0 cleared in one scissor case; on the unit `(X - 1) * 0x80 \| 3` drew nothing in any frame and `(X - 1) * 0x80 \| 2` and `0x30003` changed nothing (G-139) | `0x000b7f83` | depth tile pitch and flags (G-84) |
| 3 | `+0x614` | `0x1e3ce508` | `0x7ffffff0` | constant |
| 4 | `+0x618` | `0x1e3ce508` | `0x7ffffff0` | constant |
| 5 | `+0x61c` | `0x00020007`; bit 3 cleared without AA | `0x0003000f` | constant with one mode bit; reads 4 after the reset |
| 6 | `+0x63c` | clear colour with the R and B bytes swapped, A and G kept (`osos mem:0x082c1a88`, literal `0x082c1d60 - 0x20`) | `0x00ffffff` | background colour; never reached the frame buffer (G-75) |
| 7 | `+0x644` | `0xc` with AA, else 0; bit 1 = AA, bit 0 = AA double height | `0x0000000f` | AA control (G-85) |
| 8 | `+0x648` | 1 | `0x00010001` | constant |
| 9 | `+0x64c` | 0 | `0x00000001` | constant |
| 10 | `+0x650` | format code 1 gives 1, `0x13` gives 2, `0x14` gives 6, other 0; bit 3 = GL flag at context `+0x148` bit 0 (dithering, inferred) | `0x0fffffff` | pixel format (G-70) |
| 11 | `+0x654` | `(W - 1) << 16` (bits 26:16); `(2W - 1) << 16` with AA | `0x07ff07ff` | width minus 1 |
| 12 | `+0x658` | `(H - 1) << 16` (bits 25:16); `(2H - 1) << 16` with AA | `0x03ff03ff` | height minus 1 |
| 13 | `+0x65c` | surface descriptor `+0x18`: frame-buffer address | `0x01fffffc` | |
| 14 | `+0x660` | stride in bytes divided by 4 (32-bit words) | `0x00000fff` | |
| 15 | `+0x674` | depth buffer address, or 0 | `0x01fffffc` | G-84 |
| 16 | `+0x6d0` | 1 | `0x00000001` | constant |
| 17 | `+0x6dc` | GL context `+0xcfc` OR 1: depth clear value; bit 0 = enable (inferred); on the unit `0x3f800001` makes LESS pass against the start of the in-frame depth test, unwritten the start fails LESS and passes GREATER (G-138) | `0x7ffffff1` | G-84 |
| 18 | `+0x860` | `(Y - 1) << 16 \| (X - 1)` | `0x00700070` | tile counts minus 1 |
| 19 | `+0x60c` | parameter-memory device address (target `+0x24`, from the parameter manager `+0x5c`; inferred) | `0x01fff000` | |
| 20 | `+0x680` | 1 | not walked (start action) | starts the render |

`+0x640` is not in the list: it reads `0x80` after reset and after any write (constant, device, G-12, G-13). The pair list is the OS's: "pair" values are rewritten per frame; `+0x608` is replaced in the partial-render restart (G-61).
Formats 1, `0x13`, `0x14` map to `+0x650` values 1, 2, 6 and to 2, 2, 4 bytes per pixel (G-70). With macro tiles on core type 1 the OS
plan was used on the unit although it reports type 2, and a plan with one macro tile also rendered (device, G-74, G-73).

## 8.9 Write-mask table

For every word of `+0x600..+0x6fc` and `+0x820..+0x864`, except `+0x680` and `+0x6d8` (which start actions), the old value was saved,
`0xffffffff` written and read back, 0 written and read back, and the old value restored; every register read back its old value
after the restore. Writing zero read back 0 everywhere except `+0x640`, which read `0x80` after either value (device, G-13).

| Registers | Bits that held |
|---|---|
| `+0x608`, `+0x65c`, `+0x674`, `+0x844` | `0x01fffffc` |
| `+0x60c`, `+0x83c` | `0x01fff000` |
| `+0x820`, `+0x824`, `+0x840`, `+0x864` | `0x01ffff00` |
| `+0x610` | `0x000b7f83` |
| `+0x614`, `+0x618`, `+0x854` | `0x7ffffff0` |
| `+0x61c` (old value 4) | `0x0003000f` |
| `+0x624`, `+0x628`, `+0x638`, `+0x63c` | `0x00ffffff` |
| `+0x62c` | `0x0000ffff` |
| `+0x630` | `0x00000007` |
| `+0x640` | `0x00000080` (constant) |
| `+0x644`, `+0x664` | `0x0000000f` |
| `+0x648` | `0x00010001` |
| `+0x64c`, `+0x6d0`, `+0x6e8`, `+0x6ec` | `0x00000001` |
| `+0x650` | `0x0fffffff` |
| `+0x654`, `+0x84c` | `0x07ff07ff` |
| `+0x658`, `+0x850` | `0x03ff03ff` |
| `+0x660` | `0x00000fff` |
| `+0x66c`, `+0x670`, `+0x678` | `0x07ffffff` |
| `+0x6dc` | `0x7ffffff1` |
| `+0x6e0`, `+0x6e4` | `0xffffffff` |
| `+0x6f0` | `0x00010007` |
| `+0x828`, `+0x82c` | `0x00001fff` |
| `+0x848` | `0x00ff7fff` |
| `+0x858` | `0x7fffffff` |
| `+0x85c` (old value `0x80`) | `0xfffdffff` |
| `+0x860` | `0x00700070` |
| `+0x600`, `+0x604`, `+0x620`, `+0x634`, `+0x668`, `+0x67c`, `+0x684..+0x6cc`, `+0x6d4`, `+0x6f4..+0x6fc`, `+0x830`, `+0x834`, `+0x838` | none (read 0) |

The address registers keep bits 24:2 (`0x01fffffc`), 24:12 (`0x01fff000`) or 24:8 (`0x01ffff00`) of the 25-bit device address, so
the core's device space is 32 MiB (device, G-13, G-38). `+0x864` keeps bits 24:8 where the OS's own mask keeps `0x01ffc000`. The
write-mask measurement says which bits are storable, not what a stored bit does: registers `+0x624`, `+0x628`, `+0x62c`, `+0x630`,
`+0x638`, `+0x66c`, `+0x670`, `+0x678`, `+0x6e0`, `+0x6e4`, `+0x6e8`, `+0x6f0`, `+0x664`, `+0x848` hold bits and are not written by the OS
in the lists above (field meanings unresolved, device, G-13).

## 8.10 Read-back values

| State | Registers read | Evidence |
|---|---|---|
| before any reset, nothing written | `+0x85c` = `0x00008000`; `+0x12c`, `+0x130`, `+0x80`, `+0x1020` = 0 | device, G-12 |
| after the 16 cycles and `+0x85c = 0x80` (652 words read, before the write walk) | nonzero only `+0x100` = `0x0000ffff`, `+0x104` = `0x000000ff`, `+0x140` = 2, `+0x61c` = 4, `+0x640` = `0x80`, `+0x85c` = `0x80` and the identity words `+0xf00`, `+0xf10`; `+0x80`, `+0x12c` and `+0x130` read 0 | device, G-12 |
| after the write-mask walk | `+0x12c` = `0xc0` (the walk wrote `+0x834`) | device, G-19, G-12 |
| trigger registers | `+0x804`, `+0x808`, `+0x80c`, `+0x834`, `+0x1020` bit 8 read 0 after a write | device, G-62, G-19, G-32 |

The 652 words are `+0x000..+0x8fc`, `+0xf00..+0xffc` and `+0x1000..+0x102c` (device, G-12). The meaning of the nonzero words `+0x100`,
`+0x104`, `+0x140`, `+0x61c` and `+0x640` is open; `+0x640` is a constant `0x80` after either written value (G-13) and `+0x61c` holds
`0x0003000f` when written (G-13). The register contents across a closure of the three clock gates for up to 1 s (identity, MMU
control, `+0x85c`) did not change (device, G-05).

## 8.11 MMU registers

The core has its own MMU; every address in the register and command words is a device address in a 32 MiB space (observed, G-30,
G-38).

| Register | Use | Evidence |
|---|---|---|
| `+0x1000..+0x101c` | eight directory words: physical address of the MMU level-2 table for each 4 MiB of device space; the OS writes them from a literal table (`osos mem:0x084526e8`) | observed `osos mem:0x082ace28`, G-30 |
| `+0x1020` | MMU control; bit 0 enable, bit 8 starts a page flush (reads back 0), bit 16 and bit 24 as below | observed, device, G-30, G-31, G-32 |
| `+0x1024`, `+0x1028` | two page numbers (address >> 12) written before each flush | observed, G-30; hardware meaning open (GPU-Q24) |

| Control bit | Behaviour on the unit | Evidence |
|---|---|---|
| 0 | enable; the MMU works with all eight directory words at one MMU level-2 table (1,024 four-byte entries, one per 4 KiB page) | device, G-31 |
| 8 | flush trigger; reads back 0 | device, G-31, G-32 |
| 16 | set from the first enable-and-flush on; what it records is open | device, G-32 |
| 24 | set after the flush with `+0x1024` = 0, `+0x1028` = `0x2000` and still set 100 ms later: not a busy flag; cleared by the next flush of any range | device, G-32 |

Control read 0 before and `0x01010001` after enable and a flush with `+0x1024` = 0 and `+0x1028` = `0x2000`, in three runs
(device, G-31). The OS flushes after each mapped page, writing the
device page to `+0x1024` and the physical page to `+0x1028`, and polls bit 24 for clearing with up to 100 retries (observed, G-30). The
device tests wrote the first and last device page of a range instead: the forms `5/5`, `0/0x1fff`, `0x100/0x1ff` and `0x100/0x100` were
accepted and each left `0x00010001` (device, G-32). A changed MMU level-2 entry is ignored until a flush: the next frame wrote the old page (72 pixels); after a flush `0x100/0x100`
the old page received nothing and the new page read zero, so the pixels did not appear in either page (device, G-33, one run).
Whether `+0x1028` takes a physical page number as in the OS routine was not separated, since the test wrote `0x100` and not the real
page; where the pixels went after that flush is open (GPU-Q24). The MMU state survives the 16-cycle reset recovery and closed clock
gates (device, G-65, G-05).

## 8.12 Identity registers

| Register | Content | Evidence |
|---|---|---|
| `+0xf00` | top byte 1; bits 23:16 core type (1 or 2); bits 15:0 revision; on the unit `0x01020003`: core type 2, revision 3 | observed `osos mem:0x08299ff4`; device, G-06, G-07 |
| `+0xf10` | major in bits 23:16, minor in bits 15:8; on the unit `0x01010504`: major 1, minor 5, low byte 4 (meaning of the low byte and of the revision open) | observed, device, G-06, G-07 |
| `+0xfe0`, `+0xfe4` | part number `(fe0 & 0xff) \| (fe4 & 0xf) << 8`; 0 on the unit | observed, device, G-06, G-07 |
| `+0xfec` | revision, first encoding; 0 on the unit | observed, device, G-06, G-07 |
| `+0xff0..+0xffc` | component bytes; together `0xb105f00d` selects the first encoding; 0 on the unit, so the `0xb105f00d` form is not present | observed, device, G-06, G-07 |

The unit's identity words were read with the three clock gates open, before any reset, in three runs (device, G-07). The decode
procedure is in [chapter 3](03-cpu-memory-map.md), section 3.3.

The first encoding accepts part `0x910` (type 1) and `0x930` (type 2), sets major and minor to 1 and 2 and fails for any other part;
the second encoding is the one the unit uses (core type 2, revision 3, major 1, minor 5; device, G-06, G-07). The identity words
and the state they feed (`+0xdc..+0xe8` = 8, `0x10`, core type, 1 and the 8 x 16 tile) are in G-08.

## 8.13 Write-only triggers

A trigger is a register whose write starts an action and that reads 0 (or was not read back as a stored value).

| Register | Write | Effect on the unit | Reads back | Evidence |
|---|---|---|---|---|
| `+0x680` | 1 | starts the render (last pair) | not walked | observed, G-55 |
| `+0x6d8` | `0x09000000` | starts the parameter set-up; status `0x40` | not walked | observed, device, G-34, G-35 |
| `+0x800` | 1 | starts or continues geometry | not read | observed, G-55 |
| `+0x804` | 1 | nothing readable; with `+0x808 = 1` after it raises `0x10` | 0 | device, G-62 |
| `+0x808` | 1 | nothing readable alone | 0 | device, G-62 |
| `+0x80c` | 0 | nothing readable alone | 0 | device, G-62 |
| `+0x814` | 1 | context store; status `0x100` | not read | device, G-28 |
| `+0x818` | 1 | context load; status `0x100` | not read | device, G-28 |
| `+0x81c` | 1 | new context; status `0x100` | not read | device, G-28 |
| `+0x834` | 1 | status `0xc0` | 0 | device, G-19 |
| `+0x134` | mask | clears those status bits | not a stored value | observed, device, G-17 |
| `+0x1020` bit 8 | 1 | page flush | 0 | device, G-31 |
