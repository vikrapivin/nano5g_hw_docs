# Registers, clocks and interrupts

All offsets below are byte offsets. The driver uses 32-bit accesses. Values are
observed in OSOS unless explicitly marked inferred; meaningful names describe
software use and are not a recovered vendor register specification.

## Physical apertures

| Address | Size or extent | Observed use | Evidence |
|---|---:|---|---|
| `0x3b000000` | `0x4000` | register aperture | `osos mem:0x082900fc` |
| `0x3b800000` | `0x200000` mapped | FIFO/window A; state `+0x114` | same |
| `0x3ba00000` | `0x200000` mapped | FIFO/window B; state `+0x124` | same; `0x08299b10`, `0x082a2044` |
| `0x3bc00000` | `0x200000` mapped | FIFO/window C; state `+0x134` | same |
| `0x3c7000b4` | 4 bytes | timer4 counter | same; `0x2200241e`, `0x220023c6` |
| `0x3c500068` | 4 bytes | clock gates, active low | gate table `0x08551780`, setter `0x220002f4` |
| `0x39400004` | 4 bytes | ISR polls until value differs from 1 | `0x083ac144`, literal `0x083ac338` |
| `0x3d500400`, `0x3d500404` | 4 bytes each | initializer writes 7, then 0 | `0x082900fc`, literal `0x082904c4` |

The initializer adds a state field at `+0x1c` to the aperture addresses; this
field remains zero in the analyzed initialization path. Nonzero address-bias
configurations are not established. Mapping an extent does not establish that
every address in it is a distinct register or supports arbitrary access.
The roles of `0x39400004` and the two `0x3d5004xx` words remain unresolved. Values read on the device (device test): `0x39400004` reads 0
in every read of a drawn-frame job (idle, after the 16 reset cycles, after the MMU and parameter-memory set-up, at geometry done, at render done, after the
acknowledge, after a context store, after a second reset sequence) and read 1 once, at the end of a job that had walked the register ranges below (status
`0xc0` pending, the walk having written `+0x834`); `0x39400000` reads 5, `0x39400008` 8, `0x39400400` 5, `0x39400404` 1, `0x39400408` 8, and the other words of
`0x39400000..0x3940003c` and `0x39400410..0x3940041c` read 0; none of them changed in any of the steps above. `0x3d500400` reads 7 and `0x3d500404` reads 0,
`0x3d500408` and `0x3d50040c` read `0x200`, `0x3d500410..0x3d50041c` and `0x3d500000..0x3d50003c` read 0. `0x3d500400` and `0x3d500404` are
plain read/write words: a store of 0 or 1 to either reads back and stays (it survives the end of the job and the next job's reset cycles; a
word set to 0 in one job reads 0 at the start of the next), and a drawn frame afterwards is identical (72 px, status `0x4c`, no new status bit) with either word at 0
or at 1. Nothing in these blocks moves with the core's activity; the `0x39400004` value 1 coincided with a pending `+0x834` result and was not
reproduced by a reset, a frame, a context store or the status stores of the tests below.

## Clocks

| OS clock ID | Table record | Mask at `0x3c500068` | Firmware name |
|---|---|---:|---|
| `0x3c` | `osos mem:0x08551d20` | `0x80` | MBX bus |
| `0x3d` | `osos mem:0x08551d38` | `0x40` | MBX 3D |
| `0x3e` | `osos mem:0x08551d50` | `0x20` | MBX core |

The masks and polarity are independently read from the nano 5G table and
setter. Name records at `osos mem:0x08444f58`, `0x08444f68`, and `0x08444f78`
pair those IDs with `MBX-bus`, `MBX-3D`, and `MBX-core`.
`osos mem:0x082561ec` maps logical engine 1 to ID `0x3d`, engine 2 to
`0x3e`; `0x08250890` controls `0x3c`. The all-on helper `0x082085b4` uses the
order 3D, core, bus. `0x0824d862` enables all three when its state argument is
zero and disables them for a nonzero state; its enable path also performs a
short CPU loop. OS IDs differ from boot-ROM numbering. Neighboring bits belong
to other peripherals, so whole-register constant writes are inappropriate.

## Identity

`osos mem:0x08299ff4` recognizes two encodings:

1. Assemble the four identification bytes at `+0xffc`, `+0xff8`, `+0xff4`,
   `+0xff0` into a word. If it equals `0xb105f00d`, form a part number from
   `(+0xfe0 & 0xff) | ((+0xfe4 & 0xf) << 8)`. Part `0x910` selects core type 1;
   `0x930` selects type 2; other parts fail. Revision comes from `+0xfec`, while
   major/minor fields are set to 1/2.
2. Otherwise read `+0xf00`. Its top byte must be 1; bits 23:16 must be 1 or 2
   (core type); bits 15:0 become the core revision. Major and minor are obtained
   from bits 23:16 and 15:8 of `+0xf10` in separate reads.

The function sets state feature bit 0 for type 2, or type 1 with nonzero major
and minor at least 3. Its architectural meaning is unknown. Both paths and
rejection cases were executed under controlled execution. On the device (device test, read with the three clock gates open, before any reset)
`+0xf00` reads `0x01020003` and `+0xf10` reads `0x01010504`; `+0xfe0`, `+0xfe4`, `+0xfec` and `+0xff0..+0xffc` read 0. The unit
therefore uses the second encoding: top byte 1, core type 2 (bits 23:16), revision 3 (bits 15:0), major 1 (`+0xf10` bits 23:16) and minor 5
(bits 15:8; the low byte is 4). The component bytes at `+0xff0..+0xffc` are 0, so the `0xb105f00d` form is not present; type 2 sets the
feature bit 0 described above.

## Register inventory

| Offset | Software use | Evidence / caution |
|---|---|---|
| `080` | reset control, mask `0x111` | `0x08242064`; individual reset domains unresolved |
| `12c` | event/status; FIFO occupancy in bits 23:16 (read `0x80` after a stalled core had been fed a frame, device test) | ISR `0x083ac144`; capacity calculation `0x08299b10`; the CPU can store bits `0x7ff` into it (see [Status bits](#status-bits-and-their-sources)) |
| `130` | event enable mask, polarity 1 in this configuration; only bits `0x87ff` hold (device test: `0xffff` reads back `0x87ff`; `0x8775` reads back as written) | `0x0823ab0e`, `0x0823ab2c`, initializer |
| `134` | acknowledge/clear event mask | writes in ISR, reset, parameter setup |
| `608` | render state pair using a context-dependent address | `0x082c1a88`; format unresolved |
| `63c` | packed color pair | `0x082c1a88`, literal `0x082c1d60 - 0x20`; full color semantics unresolved |
| `65c` | render pair, surface/descriptor field `+0x18` | `0x082c1a88` |
| `6d8` | parameter-memory setup trigger, value `0x09000000` | `0x082df920` |
| `6dc` | render state pair, context field OR 1 | `0x082c1a88`; interpretation unresolved |
| `6ec` | context slot value in submit callback | `0x08299d58`, literal `0x08299fc4` |
| `800` | start/continue write of 1 | multiple paths, including `0x082c1a88`; not sufficient for a job |
| `804` | write 1 on a submit-resume path | `0x08299d58`; device test: on an idle core a write of 1 changes no readable register and raises no status; it reads back 0 (write-only trigger); a following `+0x808 = 1` raised `0x10` |
| `808`, `80c` | partial-render restart writes (`+0x80c = 0`, `+0x808 = 1`) | `0x082a2124`; device test: on an idle core `+0x808 = 1` alone and `+0x80c = 0` alone raise nothing and read back 0; after `+0x804 = 1`, `+0x808 = 1` raised `0x10` (geometry-done event) with no scene sent |
| `810` | selected context slot | `0x081cd060`, `0x081c78e4`, `0x082f0744` |
| `814` | context store trigger | `0x082f0744`; device test: a write of 1 (slot 0, context address in `+0x820`, auxiliary address in `+0x864`) raises status `0x100` within 3 ms |
| `818` | context load trigger | `0x081c78e4`; device test: a write of 1 raises status `0x100` within 3 ms |
| `81c` | new context trigger | `0x081cd060` |
| `820` | context backing address, masked with `0x01ffff00` | `0x081c78e4`, `0x082f0744` |
| `824` | parameter page-table address | `0x082df920` |
| `828`, `82c` | inclusive first/last page indices | `0x082df920` |
| `838` | parameter setup control, value 1 | `0x082df920`; field semantics unresolved |
| `83c` | parameter allocation base | `0x082df920` |
| `844` | render pair using a context-dependent address | `0x082c1a88` |
| `84c`, `850` | dimension-derived render pairs | `0x082c1a88`; scaling/AA branches require further work |
| `834` | written 1 in the surface-destroy path | `osos mem:0x082d5a40`; device test: a write of 1 raises status `0xc0` (events `0x80` and `0x40`) on an idle core and on a core with `0x10` pending (`0xd0`); it reads back 0 and the next frame is normal |
| `85c` | reset writes `0x80`; rendering preserves bits `0x388` | `0x08242064`, `0x082c1a88` |
| `864` | auxiliary context address, masked with `0x01ffc000` | context transfer helpers |
| `f00`, `f10`, `fe0..ffc` | identity fields | `0x08299ff4` |
| `1020`, `1024`, `1028` | MMU control, flush page numbers | [MBX Lite](mbx.md); device test: bit 0 enable, bit 8 flush trigger (reads back 0), bit 16 set from the first enable-and-flush on, bit 24 set after the flush `0x1024 = 0`, `0x1028 = 0x2000` and cleared by the next flush of any range (it is not a busy flag: still set 100 ms later) |

### Register read-back and write masks (device test)

Before the reset cycles (clock gates open, nothing written): `+0x85c` reads `0x00008000`; `+0x12c`, `+0x130`, `+0x80` and the MMU
control `+0x1020` read 0.

After the sixteen reset cycles and `+0x85c = 0x80`, a read of every word `+0x000..+0x8fc`, `+0xf00..+0xffc` and `+0x1000..+0x102c` (652 words,
before the write walk below) found nonzero values only at `+0x100` (`0x0000ffff`), `+0x104` (`0x000000ff`), `+0x140` (`2`), `+0x61c` (`4`),
`+0x640` (`0x80`), `+0x85c` (`0x80`) and the identity words `+0xf00`, `+0xf10`. `+0x80`, `+0x12c` and `+0x130` read 0. The status `+0x12c`
read `0xc0` after the walk below.

Write walk: for each word of `+0x600..+0x6fc` and `+0x820..+0x864`, except `+0x680` and `+0x6d8`, which start actions, the old value was saved, `0xffffffff` written and read back, `0` written and read back, and the old value
restored (every register read back its old value after the restore). Writing zero read back 0 in every case except `+0x640`, which read `0x80`
after either value. The bits that held `0xffffffff`:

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

The address registers keep bits 24:2 (`01fffffc`), 24:12 (`01fff000`) or 24:8 (`01ffff00`) of the 25-bit device address; `+0x864` keeps
bits 24:8 where the OS's own mask keeps `0x01ffc000`.

## Reset and initial setup

The reset helper at `osos mem:0x08242064`, with the initializer's polarity fields
both equal to 1, saves and disables event bits `0xffff`. Each cycle writes the
requested subset of `0x111` to `+0x80`, waits 500 counter ticks, writes zero,
waits 500 ticks, and clears events with `+0x134 = 0xffff`. It then writes
`+0x85c = 0x80` and restores previously enabled events. Executed with controlled inputs,
the original routine issues these writes and delay arguments.

The cold initializer at `0x082900fc` runs 16 reset cycles, disabling events
between the first phase and the second phase of each cycle. It clears events,
writes `+0x85c = 0x80`, installs IRQ handling, enables mask `0x8775`, initializes
buffer-management services and power callbacks, then writes the two shared
bus words listed above. This is more than the standalone reset helper: the
event disable sits between the two reset writes of every cycle, and the old
enable mask is not restored; `0x8775` replaces it after the IRQ install.

Before the reset cycles the initializer fills its device state (`0x19c` bytes,
zeroed): event polarity `+0x00 = 1`, reset polarity `+0x04 = 1`, `+0x08 = 2`
(replaced by the core type from the identity probe), `+0x2c`, `+0x30`, `+0x34`
`= 1`, and `+0x0c`, `+0x4c`, `+0x198` `= 0`. After the probe it stores
`+0xdc = 8`, `+0xe0 = 0x10`, `+0xe4` = core type (1 or 2) and `+0xe8 = 1`; any
other core type ends initialization with error 10. These four words are the
tile geometry: `osos mem:0x082e072c` reads them when a render target is
created (see [memory and commands](memory-and-commands.md#render-target-tile-grid)). The window-mapping calls
`osos mem:0x08249214` and `0x08249216` are both `bx lr`: addresses pass
through unchanged and the mapping flags (`9` for the registers and window C,
`0xc` for windows A and B) have no effect in this image.

Run on the device with the same writes (16 cycles of `0x111`, 500 us, `0`, 500 us, acknowledge `0xffff`, then `+0x85c = 0x80`, `+0x130`
held at 0), the sequence completed and `+0x85c` read `0x80`, `+0x80` read 0 (device test).

The delay call reaches `osos mem:0x2200241e`, which polls elapsed time using
`0x220023c6` and the counter at `0x3c7000b4`. Timer4's documented configuration
is a 1 MHz time source; see [timers](../timers-watchdog.md). An unconfigured
or stopped counter invalidates that timing and may make the busy wait hang.

## Interrupt 53 and events

`osos mem:0x082a19ac` creates and installs an interrupt object for `0x35` (53).
Its first incoming argument `0x13` is not the IRQ number. The trampoline
`0x082a8070` walks device records and invokes their callback; registration selects
ARM routine `0x083ac144`.

The handler masks events, polls `0x39400004` while it reads 1, and ANDs status
with the saved enable mask. It processes these bits:

| Event | Observed action | Interpretation limit |
|---|---|---|
| `0x20` | calls `0x0829a21c` | helper not fully analyzed |
| `0x400` | clears bit, calls `0x0829a0b4` | lifecycle role unresolved |
| `0x10` | clears bit, updates queue/context state or calls `0x0829a1b8` | several branches; not a universal frame-done signal |
| `0x4` | clears `0xc`, sets state `+0x80` | coupled with `0x40` |
| `0x40` | clears bit, sets state `+0x84` | also polled by parameter setup |
| `0x100` | clears bit, sets state `+0x44` | awaited by context-transfer paths |
| `0x200` | clears bit, sets state `+0x48` | remaining operation mapping unresolved |
| `0x1` | clears bit, invokes service work | scheduling/lifetime effects need analysis |

On the device (device test), the status `+0x12c` read exactly `0x100` after a new-context write (`+0x81c = 1`), exactly `0x10` after the
end-of-scene word `0xf0000000` of a drawn scene (geometry done), and `0x4c` (bits `0x40`, `0x08`, `0x04`) after the render registers were written
and the render completed; the acknowledges used were the same masks. After the parameter-memory set-up (the six register pairs) status bit `0x40` appeared.
The walk above left `0xc0` (bits `0x80` and `0x40`) in the status: the write to `+0x834` raises them (see below).

When both state `+0x80` and `+0x84` are set, both are cleared and helper
`0x0829a0c0` runs. Thus an ISR that merely clears every status bit is incomplete.
The initial mask also includes `0x8000`, whose handling is not established by
this function (the device behaviour of bit 15 is described below). FIFO occupancy
bits are not completion events.

### Status bits and their sources

Device tests with the status register read raw (the enable word `+0x130` does not hide any bit: each of `0x0`, `0x8775` and `0xffff`, which reads
back `0x87ff`, showed the same bits `0x10`, `0x4c` and `0x100` for the same frame):

| Bit | Raised by (device test) | Notes |
|---|---|---|
| `0x100` | new context (`+0x81c = 1`), context store (`+0x814 = 1`), context load (`+0x818 = 1`); within 1 us to 3 ms of the write | the three transfers are not told apart by the status; each is cleared with `+0x134 = 0x100` |
| `0x10` | the end-of-scene word `0xf0000000` through window A; also `+0x808 = 1` after `+0x804 = 1` with no scene sent | geometry done |
| `0x4`, `0x8`, `0x40` | the render registers written and the render completed (`0x4c`) | `0x40` is also raised by the parameter-memory set-up trigger (`+0x6d8`) and by a write to `+0x834` |
| `0x80` | a write of 1 to `+0x834` (together with `0x40`, reading `0xc0`) | the register walk of the previous section wrote `+0x834`, which is the source of its leftover `0xc0` |
| `0x400` | the seven-word tail `0xf0000000, 6 x 0x70000000` written through window B (`0x3ba00000`) | the tail did not end the scene (no `0x10`, nothing rendered when it replaced the window-A end word); the same six `0x70000000` words alone raised nothing; the pending bit stayed until acknowledged |
| `0x1`, `0x2`, `0x20`, `0x80`, `0x200`, `0x400` | a CPU store of that value to `+0x12c` | the bit reads back set at once and is cleared by `+0x134`; this holds with enable words `1`, `0` and `0x8775`; the stores are the only source of `0x1`, `0x2`, `0x200` and `0x20` seen on the unit |
| `0x8000` | not stored (a store of `0x8000` reads 0); appears together with a pending bit that is enabled when the enable word has bit 15 set | with `0x8775`: stores of `0x1`, `0x20`, `0x200`, `0x400` read `0x8001`, `0x8020`, `0x8200`, `0x8400`; stores of `0x2` and `0x80` (not in the mask) read `0x2`, `0x80`; with enable word `0x1` a stored `0x1` reads `0x1` without bit 15; frame events read `0x8010`, `0x804c`, `0x8100`; with enable 0 never |
| `0x7ff` | a store of `0xffff` | bits 0 to 10 hold; bits 11 to 14 are not storable; the same store with enable `0x8775` reads `0x87ff` |

The event `0x20` was not raised by anything on the unit. Two scenes of 160 small quads with parameter memory limited to 7 and to 3 pages
did not raise it, did not raise `0x10` and did not raise any render event (see the driver walk-through, section 9).

### The interrupt line

With the status raw bit 15 and the VIC1 raw register (`0x38e01008`; source 53 is bit 21, `0x00200000`) read around a frame, with the enable word `0x8775`:
bit 21 was 0 at idle, was 1 at geometry done (status `0x8010`) and stayed 1 at render done (`0x804c`), and was 0 again after the acknowledge. With the
enable word 0 the same frame (status `0x10`, `0x4c`) left bit 21 at 0. The line therefore follows the status ANDed with the enable word and is level
sensitive. The VIC1 masked status (`0x38e01000`) stayed 0 because the interrupt was not enabled in the controller, and the VIC0 raw word
(`0x38e00008`, `0x20`) did not change.

The MMU control word `+0x1020` and its page-flush registers are described in [MBX Lite](mbx.md); the bits seen on the unit are listed in the register inventory above.

## Unknown or unclear

| Item | Tested | Open |
|---|---|---|
| Source of event `0x20` | 160-quad scenes with 31, 7 (paced and unpaced) and 3 pages of parameter memory, and an 8-quad scene with 3 pages: the status stayed 0 throughout and the FIFO occupancy field read 0 afterwards; the unit stopped answering on USB with 160 quads at 3 pages (twice) and at 5 pages unpaced. With the FIFO occupancy polled to 0 before each quad, `0x20` was read after 67 quads at 3 pages and 134 at 5 pages and the occupancy field then read 7 for 200 ms; 160 unpaced quads at 6 pages left the status 0 | what releases the core after `0x20` (acknowledge, growth buffer, restart); whether the frame then completes |
| Sources of `0x1`, `0x2`, `0x200`, `0x8000` other than a CPU store | scenes, context transfers, resets, the window-B tail, the registers `+0x804`, `+0x808`, `+0x80c`, `+0x834` | whether any hardware condition raises them |
| Role of `+0x1020` bits 16 and 24 | enable, the flush forms listed above, delays up to 100 ms | which condition sets bit 24 (a flush range ending at `0x2000`, or the first flush after enabling) and what bit 16 records |
| Effect of the flush page numbers `+0x1024`, `+0x1028` | a changed page-table entry was ignored until a flush with both registers `0x100`, after which the original page received no pixels and the new page read zero | where the pixels went after that flush |
| Meaning of `0x39400004` = 1 | one read at the end of a register walk | what sets it |
| `+0x674`, `+0x6dc`, `+0x610`, `+0x85c` bit 19 | set together, and each alone, before a depth-off frame of two quads: geometry done never raised (status `0x100` then 0 after 200 ms) in every case; the two-quad form also stalls with these registers at their normal values in other frames. With one primitive per frame and with a mask-1 packet and marker between two quads: `+0x6dc` = `0x3f800001` makes the test work inside the frame (LESS shows the nearer quad in both orders; unwritten, LESS draws nothing and GREATER draws everything); `+0x674`, `+0x85c` bit 19, `+0x610` = `0x30003` and `(tiles across - 1) << 7 \| 2` change nothing; `+0x610` = `(tiles across - 1) << 7 \| 3` blanks every frame; no depth word reached memory | any memory buffer and its format; other depth functions; the role of the `+0x6dc` value and bit 0 |
| `+0x644` = `0xc` | alone: the frame completes and nothing is drawn | what the register changes |
| State and texture bits that change completion | state word 0 bit 18 set: geometry done `0x10`, then the render wait ends with status `0x8` pending; header payload bit 27: no geometry done; texture word 1 bit 30 alone: geometry done, render done never | why each stops the stage it does |

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Physical register/FIFO addresses and extents | `osos mem:0x082900fc` | observed | Initializer and mapping stubs | All subwindow semantics |
| Three active-low clock masks | `osos mem:0x08551d20..0x08551d67`, `0x220002f4`, `0x082561ec` | observed | Nano 5G clock table and helpers | Actual operating frequency and power domain |
| Two ID encodings accepted | `osos mem:0x08299ff4` | observed, executed | Synthetic accepted/rejected IDs | Physical silicon readout |
| Cold initializer's hardware sequence: identity, 16 reset cycles, `+0x85c`, IRQ install point, `0x8775`, shared words | `osos mem:0x082900fc` | observed, executed (OS services stubbed) | Core types 1, 2 and a rejected 3 | Behaviour of the stubbed services' own MMIO, if any |
| Identity-derived state `+0xdc..+0xe8` = 8, `0x10`, core type, 1 is the tile geometry | `osos mem:0x082900fc`, reader `0x082e072c` | observed, executed | Render-target creation path | Other readers |
| Reset trace and 500-tick delays | `osos mem:0x08242064`, `0x2200241e` | observed, executed | Polarity 1; 1/2/16 cycles and masks | Reset domains and hardware timing |
| IRQ line is 53 | `osos mem:0x082a19ac` | observed | Interrupt setup | Device IRQ behavior, controller trigger mode |
| Event processing has coupled state | `osos mem:0x083ac144` | observed | Main handler | Full helper behavior and bit15 |
| Shared bus words are touched | `osos mem:0x082900fc`, `0x083ac144` | observed | Two initialization writes and one ISR polling site | Register definitions and effects on other masters |
| Identity: `+0xf00` `0x01020003`, `+0xf10` `0x01010504`, `+0xfe0..+0xffc` 0: second encoding, core type 2, revision 3, major 1, minor 5 | device test (identity read, three runs) | device | One unit | Meaning of the `+0xf10` low byte and the revision |
| Register state before reset: `+0x85c` `0x8000`, `+0x12c`, `+0x130`, `+0x80` 0; after the 16-cycle reset: `+0x85c` `0x80`, nonzero `+0x100` `0xffff`, `+0x104` `0xff`, `+0x140` 2, `+0x61c` 4, `+0x640` `0x80` | device test (652 words read) | device | `+0x000..+0x8fc`, `+0xf00..+0xffc`, `+0x1000..+0x102c` | Meaning of the nonzero words |
| Write masks of `+0x600..+0x6fc` and `+0x820..+0x864` (table above) | device test (all ones and zero written to 80 words, old value restored) | device | Trigger registers not written | Field meanings |
| Status `+0x12c` after new context `0x100`, geometry done `0x10`, render done `0x4c`; parameter set-up raises `0x40`; walk leaves `0xc0` (event `0x80`), raised by the write to `+0x834` | device test (every drawn frame; one register walk; a write of 1 to `+0x834` on an idle core) | device | One unit | Meaning of the `+0x834` action |
| `0x39400004` 0 in every frame job (idle, after the reset cycles, mid-frame, after acknowledge, after a context store), 1 once at the end of a register walk; `0x39400000` 5, `0x39400008` 8, none changing; `0x3d500400` 7, `0x3d500404` 0, `0x3d500408/0c` `0x200` | device test (reads at nine points of one job) | device | Words listed | Block identities; what sets `0x39400004` to 1 |
| `0x3d500400` and `0x3d500404` hold a stored 0 or 1, across the reset cycles and across jobs, with no change to a drawn frame or the status | device test (stores of 0 and 1, a frame after each) | device | Two words, values 0 and 1 | Their consumer |
| The CPU can store bits `0x7ff` into the status; `0x8000` reads set with a pending enabled bit when the enable word has bit 15 set; `+0x130` holds `0x87ff` | device test (stores of eight values with three enable words; three enable words around a frame) | device | One unit | Any hardware source of `0x1`, `0x2`, `0x200` |
| Store, load and new context all raise `0x100`; `+0x834 = 1` raises `0xc0`; the window-B tail raises `0x400` and does not end the scene; `+0x808 = 1` after `+0x804 = 1` raises `0x10` | device test (one write or frame each) | device | Idle core, one unit | Meaning of the four registers |
| Interrupt line 53 (VIC1 raw bit 21) follows status AND enable, level sensitive; a driver with enable `0x8775` received three interrupts per frame, one with single-event enables and no bit 15 none at its first wait | device test (raw VIC read around a frame, enable `0x8775` and 0; three driver programs) | device | Enable words `0x8775` and 0 only at the controller; the drivers differed in more than bit 15 | Whether enable bit 15 gates the line (follow-up: raw bit 21 with enable `0x8775`, `0x0775`, `0x8054`, `0x0054`) |
| Frames of two or more primitives without a state packet between them (2 to 12 identical quads, 8 and 160 small quads, two depth quads, three quads, two quads with no marker) leave the status at 0 (no `0x10`) for 200 ms or more with the FIFO occupancy field 0, at 3, 7 and 31 pages of parameter memory, FIFO writes paced or not | 6 + 5 + 8 stalled scripts | device test | one vertex layout (position only) for the 8 and 160 quad scenes | what lets a second primitive complete; Q25 exhaustion unseen |
| 160 unpaced quads (2,240 words) at 3 pages and at 5 pages: the unit stopped answering on USB after the checkpoint before the frame; at 7 and 31 pages the same scene ran to its end; 8 quads at 3 pages ran to the end; 160 quads at 7 pages with each burst of 6 quads preceded by an empty-FIFO wait ran to the end (27 waits, each satisfied within 1 us) | 2 runs at 3 pages and 1 at 5 (froze); 2 at 7 unpaced, 2 at 31, 1 of 8 quads at 3, 2 paced at 7 (completed) | device test | the quad counts 16, 32 and the page count 6 not run | the page count and quad count of the freeze threshold |
