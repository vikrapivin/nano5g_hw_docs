# Chapter 3 — The register window as the CPU sees it

<a id="cpu-memory-map"></a>

This chapter gives the apertures of the graphics hardware, its clocks, the identity decode, the wiring of interrupt
53, the two bus-word blocks the driver touches and an index of the register offsets. Every register value, write
mask, read-back value and the MMU registers are in [chapter 8](08-control-registers.md); the index in section 3.4
points there. All offsets are byte offsets from `0x3b000000` and every access is a 32-bit access (observed). A mapped
extent does not establish that every address in it is a distinct register or supports arbitrary access (G-02).

## 3.1 Physical apertures

| address | size or extent | use | evidence |
|---|---|---|---|
| `0x3b000000` | `0x4000` bytes | register aperture | `osos mem:0x082900fc`; G-02 |
| `0x3b800000` | `0x200000` mapped | window A (scene stream); hardware-state record `+0x114` | same; G-02, G-39 |
| `0x3ba00000` | `0x200000` mapped | window B (command stream); state `+0x124` | same, `0x08299b10`, `0x082a2044`; G-02, G-42 |
| `0x3bc00000` | `0x200000` mapped | window C (batch markers); state `+0x134` | same; G-02, G-47 |
| `0x3c7000b4` | 4 bytes | free-running 1 MHz counter, read by the reset delay | `osos mem:0x2200241e`, `0x220023c6`; G-10 |
| `0x3c500068` | 4 bytes | clock gates, active low (section 3.2) | gate table `osos mem:0x08551780`, setter `0x220002f4`; G-04 |
| `0x39400004` | 4 bytes | the interrupt handler polls it until it differs from 1 (section 3.6) | `osos mem:0x083ac144`, literal `0x083ac338`; G-23 |
| `0x3d500400`, `0x3d500404` | 4 bytes each | the initialiser writes 7, then 0 (section 3.6) | `osos mem:0x082900fc`, literal `0x082904c4`; G-23 |
| `0x38e01000` | `0x1000` | VIC1, interrupt source 53 is bit 21 (section 3.5) | `osos mem:0x082a19ac`; G-15 |

- A FIFO window is not memory. Every word for a window is written to the same address, its base; the core takes the
  words in order (observed, `osos mem:0x082a2044`; G-41). The window addresses are the constants plus a state field at
  `+0x1c` that is zero on the analysed path, and the two mapping calls are both `bx lr`, so the physical addresses are
  used unchanged; nonzero bias configurations are not established (observed; G-132). The windows are described in
  [chapter 4](04-fifos-and-memory-maps.md).
- No program or microcode image is written into any of these apertures by the bring-up, parameter set-up or submit
  paths (observed; G-03). The register aperture holds the control, status, render, context and MMU registers
  (section 3.4); the identity words sit at `+0xf00..+0xffc` and the MMU at `+0x1000..+0x102c`.
- The CPU reaches buffers the core shares through the uncached alias (`ptr` with bit 31 set); the physical address is
  the pointer without bit 31 (observed; G-38). The core's own addresses are 25-bit device addresses in a 32 MiB space
  ([chapter 4](04-fifos-and-memory-maps.md), section 4.1).

## 3.2 Clocks

Three clocks gate the core, bits 7, 6 and 5 of `0x3c500068`. A bit value of 0 lets the clock run (observed; G-04).

| OS clock ID | clock record | mask at `0x3c500068` | firmware name | name string |
|---|---|---|---|---|
| `0x3c` | `osos mem:0x08551d20` | `0x80` (bit 7) | MBX bus | `mem:0x08444f58` |
| `0x3d` | `osos mem:0x08551d38` | `0x40` (bit 6) | MBX 3D | `mem:0x08444f68` |
| `0x3e` | `osos mem:0x08551d50` | `0x20` (bit 5) | MBX core | `mem:0x08444f78` |

- The gate setter is `osos mem:0x220002f4`. The all-on helper `0x082085b4` opens the gates in the order 3D, core,
  bus; `0x0824d862` opens all three when its state argument is zero and closes them for any other value, and its enable
  path also performs a short CPU loop. `0x082561ec` maps logical engine 1 to id `0x3d` and engine 2 to `0x3e`;
  `0x08250890` controls `0x3c` (observed; G-04). When the OS opens and closes the gates is in
  [chapter 10](10-os-driver.md), sections 10.2 and 10.11 (G-59, G-64).
- The masks and the polarity were read independently from the nano 5G clock table and the setter. The OS clock ids
  differ from the boot-ROM numbering (observed; G-133).
- Neighbouring bits of `0x3c500068` gate other peripherals; among them the OS clock table names `AXI-video` (id
  `0x36`, bit 14), `AXI-spine` (`0x37`, bit 13) and `XMC` (`0x38`, bit 12) (observed; G-133). Only bits 7, 6 and 5 may
  be changed for the core; a whole-register constant write is not appropriate.
- The operating frequency and the power domain of the three clocks are not established (open).
- With the three gates closed for up to 1 s (five closures, no register access while closed) and then reopened the
  identity, the MMU control, `+0x85c` and the next frame were unchanged (device; G-05). Closures longer than 1 s and
  register access with the gates closed were not run.
- The reset delay counter at `0x3c7000b4` is a free-running time source; an unconfigured or stopped counter would make
  the busy-wait of the reset helper hang (inferred; the delay reaches `osos mem:0x2200241e`; G-10).

## 3.3 Identity decode

The identity probe (`osos mem:0x08299ff4`, observed and executed with synthetic accepted and rejected values; G-06)
recognises two encodings:

1. **Component form.** The four bytes at `+0xffc`, `+0xff8`, `+0xff4`, `+0xff0` form a word; if it equals
   `0xb105f00d`, the part number is `(+0xfe0 & 0xff)` combined with `(+0xfe4 & 0xf) << 8`. Part `0x910` selects core
   type 1, part `0x930` core type 2; any other part fails bring-up. The revision comes from `+0xfec`; major and minor
   are set to 1 and 2.
2. **Word form.** Otherwise `+0xf00` is read: its top byte must be 1, bits 23:16 must be 1 or 2 (the core type), bits
   15:0 become the revision. Major and minor are the bits 23:16 and 15:8 of `+0xf10`, read separately.

Any other core type returns error 10 from device initialisation. The probe sets a feature bit 0 for type 2, or for
type 1 with nonzero major and a minor of at least 3; its architectural meaning is unknown (open). The identity words
also set the tile geometry: `+0xdc` = 8, `+0xe0` = `0x10`, `+0xe4` = the core type and `+0xe8` = 1 in the
hardware-state record, which the render-target routine reads (observed, executed; G-08).

The unit uses the word form: core type 2, revision 3, major 1, minor 5 (device; G-07). The values read are in
[chapter 8](08-control-registers.md), section 8.12.

## 3.4 Register offset index

Every register the driver or a device test uses, by offset, with the section of [chapter 8](08-control-registers.md)
that holds its values, write mask and device behaviour.

| offset | name | chapter 8 section |
|---|---|---|
| `+0x080` | reset control | 8.2.1 |
| `+0x100`, `+0x104`, `+0x140` | nonzero after reset, meaning open | 8.10 |
| `+0x12c`, `+0x130`, `+0x134` | status, enable, acknowledge | 8.3 |
| `+0x600..+0x6fc` (write-mask walk) | | 8.9 |
| `+0x608`, `+0x60c`, `+0x610`, `+0x614`, `+0x618`, `+0x61c`, `+0x63c`, `+0x644`, `+0x648`, `+0x64c`, `+0x650`, `+0x654`, `+0x658`, `+0x65c`, `+0x660`, `+0x674`, `+0x680`, `+0x6d0`, `+0x6dc`, `+0x860` | render pairs | 8.8 |
| `+0x640` | constant `0x80` | 8.8, 8.10 |
| `+0x6d8`, `+0x824`, `+0x828`, `+0x82c`, `+0x838`, `+0x83c` | parameter-memory set-up | 8.6 |
| `+0x6ec`, `+0x810`, `+0x814`, `+0x818`, `+0x81c`, `+0x820`, `+0x864` | context slots and transfer | 8.5 |
| `+0x800`, `+0x804`, `+0x808`, `+0x80c`, `+0x834` | start, continue, resume, restart | 8.4 |
| `+0x840`, `+0x844`, `+0x84c`, `+0x850`, `+0x854`, `+0x858` | geometry pairs | 8.7 |
| `+0x848` | holds bits, not written by the OS | 8.7, 8.9 |
| `+0x85c` | mode and tile counts | 8.2.2 |
| `+0xf00`, `+0xf10`, `+0xfe0..+0xffc` | identity (section 3.3) | 8.12 |
| `+0x1000..+0x101c`, `+0x1020`, `+0x1024`, `+0x1028` | MMU directory, control, flush | 8.11 |
| write-only triggers | | 8.13 |

## 3.5 Interrupt 53

The core has one interrupt output. It is wired to input 53 of the chip's two vectored interrupt controllers (inputs 0
to 31 go to VIC0 at `0x38e00000`, inputs 32 to 63 to VIC1 at `0x38e01000`), so it is **VIC1 bit 21**, mask
`0x00200000` (53 - 32; observed; G-15).

| purpose | register | for source 53 |
|---|---|---|
| pending status (masked) | `0x38e01000` | bit 21 |
| raw pending | `0x38e01008` | bit 21 |
| enable (write 1 enables) | `0x38e01010` | write `0x00200000` |
| disable (write 1 disables) | `0x38e01014` | write `0x00200000` |
| vector slot | `0x38e01154` (`+0x100 + 4 * 21`) | holds the number 53 |
| source-side clear | `0x38e0200c` | write `0x00200000` |
| vector read and end of interrupt | `0x38e01f00` | the read selects, the write completes |

The line is level sensitive and follows the AND of the status and enable registers with the enable words `0x8775` and 0 (device; G-16); whether it
depends on enable bit 15 is open (GPU-Q28, G-143); its behaviour on the unit is in [chapter 7](07-events-and-waits.md), section 7.5. How the OS installs and dispatches the handler is in
[chapter 10](10-os-driver.md), section 10.8.

## 3.6 The bus-word blocks

Two blocks outside the register aperture are touched by the original driver. Neither is identified (open; GPU-Q23).

| block | what the OS does | device reads |
|---|---|---|
| `0x39400000` | the interrupt handler polls `0x39400004` until it differs from 1 before it reads the status; no other user of the address in the image and no other image contains a `0x3940xxxx` constant | `0x39400004` reads 0 at every point of a frame (idle, after the 16 reset cycles, after the MMU and parameter-memory set-up, at geometry done, at render done, after the acknowledge, after a context store, after a second reset sequence) and read 1 once, at the end of a register walk that had left status `0xc0` pending; `0x39400000` reads 5, `0x39400008` 8, `0x39400400` 5, `0x39400404` 1, `0x39400408` 8, the other words of `0x39400000..0x3940003c` and `0x39400410..0x3940041c` 0 (G-23, G-24, G-130) |
| `0x3d500400` | the initialiser writes 7 to `0x3d500400` and 0 to `0x3d500404` as its last stores; searches over the other images of the unit ([chapter 1](01-overview.md), section 1.1) find the SDRAM set-up of the bootloader and of the DFU loader also writing `0x3d500400` = 7, and no use in the boot ROM or the restore OS; nothing reads either word | `0x3d500400` reads 7, `0x3d500404` 0, `0x3d500408` and `0x3d50040c` `0x200`, `0x3d500410..0x3d50041c` and `0x3d500000..0x3d50003c` 0 (G-23, G-24, G-130) |

- The loop at `0x39400004` waits for a busy value to clear before the handler trusts the status register (inferred,
  not tested; G-23). The value 1 coincided with a pending `+0x834` result and was not reproduced by a reset, a frame,
  a context store or the status stores (device; G-24). In the frame sequence the poll therefore falls through at once.
- `0x3d500400` and `0x3d500404` are plain read/write words: a stored 0 or 1 survives the end of the test script and
  the next script's reset cycles, and a drawn frame afterwards is identical (72 pixels, status `0x4c`, no new status
  bit) with either word at 0 or 1 (device; G-25). That the SDRAM set-up and the core bring-up both write `0x3d500400`
  suggests a bus or memory-port setting (inferred; G-23).
- Nothing in these blocks moves with the core's activity (device; G-24, G-130). The consumer and the meaning of the
  words are open.
