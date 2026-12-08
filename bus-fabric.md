# Bus-fabric and memory-system control

A few 32-bit MMIO words outside the SDRAM controller are written during early
boot. Their values and order are known; what the blocks are (bus matrix,
arbiter, memory interface unit) is not, so they are listed as raw operations.
They are separate from the [SDRAM controller](sdram.md).

## Startup sequence (observed)

`bootloader mem:0x2200b46c` (PreEfi), in this order:

| Step | Address | Operation | Meaning |
|---|---|---|---|
| 1 | `3ff00104` | write `0c150000` | unknown |
| 2 | `3ff0077c` | write `000000ff` | command |
| 3 | `3ff0077c` | poll until the low 8 bits read 0 | completion |
| 4 | `3ff00220` | write `000001ff` | unknown enable mask |
| 5 | `3ff00100` | write 0 | command |
| 6 | `3ff00100` | poll until bit 0 reads 0 | completion |
| 7 | `3810008c` | write 1 | unknown |

The polls have no timeout.

The disk image repeats the same sequence at `disk mem:0x2200043c` before its
normal driver initialization.

Related single writes elsewhere in the boot chain:

| Address | Value | Where | Meaning |
|---|---|---|---|
| `38501000` | 2 | PreEfi clock setup | unknown; not a DDR timing value |
| `3e000008` | `1f` | SDRAM initialization ([sdram.md](sdram.md)) | unknown |
| `3d500400` | 7 | SDRAM initialization ([sdram.md](sdram.md)) | unknown |
| `3e00000c` | bits 1:0 = 3 (read-modify-write) | iPod OS start-up (`osos mem:0x220050d4` calls `mem:0x0801a7b0`, which calls `mem:0x081a2d6c` with 2) and a second initialisation routine that also restarts the microsecond timer (`osos mem:0x08126088`); the setter maps argument 0, 2, 4 to 0, 3, 1 and preserves bits 31:2. The bootloader never writes it; the disk image writes it at `disk mem:0x08052bba` | unknown |

### Values read back (device test)

Read at rest after the boot sequence:

| Address | Read | Written during boot |
|---|---|---|
| `3ff00100` | `0` | `0` |
| `3ff00104` | `02020fff` | `0c150000` (differs) |
| `3ff00220` | `0` | `000001ff` (differs) |
| `3ff0077c` | `0` | `000000ff`, poll until the low byte reads 0 (low byte reads 0) |
| `3810008c` | `1` | `1` |
| `38501000` | `2` | `2` |
| `3e000004` | `1` | not in the boot sequences above |
| `3e000008` | `1f` | `1f` |
| `3e00000c` | `0` | none; the iPod OS sets bits 1:0 = 3 |
| `3d500400` | `7` | `7` |

### The word `3e00000c` (device test)

Bits 1:0 were set to each of 0, 1, 2 and 3 in turn (the word read 0 before and was restored to 0) and every
value read back as written. After each value, copies of 32 KiB repeated four times (128 KiB per figure) were timed
and verified (zero mismatching words in every case):

| Copy | Rate, MB/s, for bits 1:0 = 0 / 1 / 2 / 3 |
|---|---|
| CPU `ldm`/`stm`, SDRAM to SDRAM, uncached | 173.8 / 173.8 / 173.8 / 173.8 |
| CPU `ldm`/`stm`, SDRAM to SDRAM, cached view | 178.3 / 178.6 / 178.1 / 178.8 |
| CPU `ldm`/`stm`, SDRAM to SRAM, uncached | 167.4 / 167.8 / 167.2 / 167.8 |
| PL080 (DMAC0, 32-bit, 4-beat bursts), SDRAM to SDRAM | 52.1 / 51.3 / 52.4 / 53.0 |
| PL080 (same), SDRAM to SRAM | 64.7 / 64.2 / 29.3 / 65.2 |

The one value outside the pattern (29.3 MB/s for bits 1:0 = 2, SDRAM to SRAM) is a single measurement; the same kind of
copy also varied between 19.9 and 64.8 MB/s across the PL080 configurations in [DMAC0/DMAC1](dma.md), so it is not
attributed to the word. The measured rates do not show what the word controls.

### Read cost per block (device test)

The ARM cycle counter, checked against the 1 MHz timer (274 counts per microsecond, [clocks](clocks-reset.md)), timed
2,048 back-to-back 32-bit reads of one register per block, with the cost of the empty loop (6,449 cycles) subtracted.
Blocks whose clock gate was closed, or whose gate is not known, were not read.

| Block (register read) | CPU cycles per read | ns at 274 MHz |
|---|---:|---:|
| SDRAM through the cache (hit) | 2.9 | 10 |
| mask ROM word 0 | 32.9 | 120 |
| SRAM `0x22040000` (mapped non-cacheable) | 30.9 | 113 |
| SDRAM through the uncached alias | 35.0 | 128 |
| DMAC0 `+0x1c`, DMAC1 `+0x1c`, VIC0 `+0x08`, VIC1 `+0x08` | 22.9 | 83 |
| LCD `+0x1c`, USB OTG `+0x08`, DMAC2 `+0x1c` | 24.9 | 91 |
| FMC `+0x48`, ECC `+0x810` | 26.9 | 98 |
| click wheel `+0x0c`, USB PHY `+0x00`, clock `+0x00`, timers `+0x84`, UART0 `+0x00`, GPIO `+0x00`, SDRAM controller `+0x100` | 26.9 | 98 |
| single-wire interface `+0x00` | 28.9 | 105 |
| I2C0 `+0x00`, I2C1 `+0x00` | 65.5 | 239 |

Reads of the data-engine region (`0x38000000..0x39ffffff`) cost 22.9 to 26.9 cycles and reads of the control-peripheral
region (`0x3c000000..0x3fffffff`) 26.9 cycles, except the single-wire interface (28.9) and I2C (65.5): the two regions
do not separate into two cost classes, the values differ by multiples of 2 CPU cycles, and the FMC and ECC reads cost as much as
the control-peripheral reads. The first read of the mask ROM returned `0xee110f10`, as in the ROM window test on the
[CPU page](cpu-memory.md).

## Unknown

Register layout of each block, arbitration priorities, memory protection,
cache interaction, idle acknowledgements and reset prerequisites. What bits 1:0 of `3e00000c` change
(no copy rate moves with them), and what `3ff00104` and `3ff00220` read back as after being written
`0c150000` and `000001ff`.

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| Seven-step startup sequence | `bootloader mem:0x2200b46c` | observed |
| Disk image repeats it | `disk mem:0x2200043c` | observed |
| `38501000` = 2, `3e000008` = `1f`, `3d500400` = 7 | PreEfi clock setup and SDRAM initialization | observed, meaning unknown |
| `3e00000c` bits 1:0 = 3 at iPod OS start-up and in a second initialisation routine, not written by the bootloader | `osos mem:0x081a2d6c` and its two callers; constant-tracking scan of all stores in the bootloader PreEfi/body and iPod OS images | observed, meaning unknown |
| Read back at rest: `3ff00100` 0, `3ff00104` `02020fff`, `3ff00220` 0, `3ff0077c` 0, `3810008c` 1, `38501000` 2, `3e000004` 1, `3e000008` `1f`, `3e00000c` 0, `3d500400` 7 | device test (read-only sweep of ten words; `3e000004` read `1` again, equal on a second read, in a later sweep of that word alone) | device |
| `3e00000c` bits 1:0 hold each of 0..3 when written; CPU copies 173.8 (uncached) / 178 (cached) / 167 (to SRAM) MB/s and PL080 copies 51..53 (SDRAM) / 64..65 (SRAM) MB/s do not change with the value, except one PL080 SDRAM-to-SRAM figure of 29.3 MB/s at value 2 | device test (four values, five copy kinds, 128 KiB each, 0 mismatching words) | device |
| One read costs 22.9 cycles (DMAC0/1, VIC), 24.9 (LCD, USB OTG, DMAC2), 26.9 (FMC, ECC and the control-peripheral blocks), 28.9 (single-wire), 65.5 (I2C); mask ROM 32.9, SRAM 30.9, uncached SDRAM 35.0, cached SDRAM 2.9 | device test (2,048 reads per block, loop cost subtracted, 274 cycles per microsecond) | device |
