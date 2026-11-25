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
The roles of `0x39400004` and the two `0x3d5004xx` words remain unresolved.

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
rejection cases were executed in emulation. Neither tells us the actual
physical unit's ID until a device probe is performed.

## Register inventory

| Offset | Software use | Evidence / caution |
|---|---|---|
| `080` | reset control, mask `0x111` | `0x08242064`; individual reset domains unresolved |
| `12c` | event/status; FIFO-B occupancy in bits 23:16 | ISR `0x083ac144`; capacity calculation `0x08299b10` |
| `130` | event enable mask, polarity 1 in this configuration | `0x0823ab0e`, `0x0823ab2c`, initializer |
| `134` | acknowledge/clear event mask | writes in ISR, reset, parameter setup |
| `608` | render state pair using a context-dependent address | `0x082c1a88`; format unresolved |
| `63c` | packed color pair | `0x082c1a88`, literal `0x082c1d60 - 0x20`; full color semantics unresolved |
| `65c` | render pair, surface/descriptor field `+0x18` | `0x082c1a88` |
| `6d8` | parameter-memory setup trigger, value `0x09000000` | `0x082df920` |
| `6dc` | render state pair, context field OR 1 | `0x082c1a88`; interpretation unresolved |
| `6ec` | context slot value in submit callback | `0x08299d58`, literal `0x08299fc4` |
| `800` | start/continue write of 1 | multiple paths, including `0x082c1a88`; not sufficient for a job |
| `804` | write 1 on a submit-resume path | `0x08299d58`; exact action unresolved |
| `810` | selected context slot | `0x081cd060`, `0x081c78e4`, `0x082f0744` |
| `814` | context store trigger | `0x082f0744` |
| `818` | context load trigger | `0x081c78e4`; opcode name inferred from paired transfer paths |
| `81c` | new context trigger | `0x081cd060` |
| `820` | context backing address, masked with `0x01ffff00` | `0x081c78e4`, `0x082f0744` |
| `824` | parameter page-table address | `0x082df920` |
| `828`, `82c` | inclusive first/last page indices | `0x082df920` |
| `838` | parameter setup control, value 1 | `0x082df920`; field semantics unresolved |
| `83c` | parameter allocation base | `0x082df920` |
| `844` | render pair using a context-dependent address | `0x082c1a88` |
| `84c`, `850` | dimension-derived render pairs | `0x082c1a88`; scaling/AA branches require further work |
| `85c` | reset writes `0x80`; rendering preserves bits `0x388` | `0x08242064`, `0x082c1a88` |
| `864` | auxiliary context address, masked with `0x01ffc000` | context transfer helpers |
| `f00`, `f10`, `fe0..ffc` | identity fields | `0x08299ff4` |

## Reset and initial setup

The reset helper at `osos mem:0x08242064`, with the initializer's polarity fields
both equal to 1, saves and disables event bits `0xffff`. Each cycle writes the
requested subset of `0x111` to `+0x80`, waits 500 counter ticks, writes zero,
waits 500 ticks, and clears events with `+0x134 = 0xffff`. It then writes
`+0x85c = 0x80` and restores previously enabled events. The reconstructed helper
matches the original writes and delay arguments in emulation.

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

The delay call reaches `osos mem:0x2200241e`, which polls elapsed time using
`0x220023c6` and the counter at `0x3c7000b4`. Timer4's documented configuration
is a 1 MHz time source; see [timers](../hardware/timers-watchdog.md). An unconfigured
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

When both state `+0x80` and `+0x84` are set, both are cleared and helper
`0x0829a0c0` runs. Thus an ISR that merely clears every status bit is incomplete.
The initial mask also includes `0x8000`, whose handling is not established by
this function. FIFO occupancy bits are not completion events.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Physical register/FIFO addresses and extents | `osos mem:0x082900fc` | observed | Initializer and mapping stubs | All subwindow semantics |
| Three active-low clock masks | `osos mem:0x08551d20..0x08551d67`, `0x220002f4`, `0x082561ec` | observed | Nano 5G clock table and helpers | Actual operating frequency and power domain |
| Two ID encodings accepted | `osos mem:0x08299ff4` | observed, emulated | Synthetic accepted/rejected IDs | Physical silicon readout |
| Cold initializer's hardware sequence: identity, 16 reset cycles, `+0x85c`, IRQ install point, `0x8775`, shared words | `osos mem:0x082900fc` | observed, emulated (OS services stubbed) | Core types 1, 2 and a rejected 3 | Behaviour of the stubbed services' own MMIO, if any |
| Identity-derived state `+0xdc..+0xe8` = 8, `0x10`, core type, 1 is the tile geometry | `osos mem:0x082900fc`, reader `0x082e072c` | observed, emulated | Render-target creation path | Other readers |
| Reset trace and 500-tick delays | `osos mem:0x08242064`, `0x2200241e` | observed, emulated | Polarity 1; 1/2/16 cycles and masks | Reset domains and hardware timing |
| IRQ line is 53 | `osos mem:0x082a19ac` | observed | Interrupt setup | Device IRQ behavior, controller trigger mode |
| Event processing has coupled state | `osos mem:0x083ac144` | observed | Main handler | Full helper behavior and bit15 |
| Shared bus words are touched | `osos mem:0x082900fc`, `0x083ac144` | observed | Two initialization writes and one ISR polling site | Register definitions and effects on other masters |
