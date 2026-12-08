# PMU real-time clock and alarm

The RTC is a set of [PMU](pmu.md) byte registers on I2C0/address 0x73.
Functions: `disk mem:0x080712ee` (read) and `mem:0x080713f0` (write).

## Register and structure mapping

Read mode 0 reads 6 bytes from 50, clears bit 6 in the first byte, and copies
the bytes to structure offsets 0,1,2,4,5,6 (offset 3 is not filled). Nonzero
mode reads 5 bytes from 56 into offsets 1,2,4,5,6 and sets structure byte 0 to zero.

| PMU time reg | PMU alarm reg | Caller structure byte | Treatment |
|---|---|---|---|
| `50` | — | `+0` | Bit 6 masked out on read; OR 40 on write |
| `51` | `56` | `+1` | Byte copied |
| `52` | `57` | `+2` | Byte copied |
| — | — | `+3` | Not transferred |
| `53` | `58` | `+4` | Byte copied |
| `54` | `59` | `+5` | Byte copied |
| `55` | `5a` | `+6` | Alarm write ORs 40 into this byte |

The time write is **six separate one-byte writes**, 50 through 55 in order; the
alarm write is **five**, 56 through 5a. The alarm transfer ends at 5a. The
record uses six calendar fields. The bootloader GetTime mapping below
establishes binary values and the 2000 epoch; neither path transfers a weekday.
The hardware year range is not established.

## Bootloader RTC protocol

GUID `e9a6aa07`, provider `bootloader DxeD1759.pe` (`+0x148c..0x14c8`, `+0x15cc..0x1614`, `+0x1418`).
Its caller structure differs from the disk helper, but both use the same six
calendar registers. GetTime copies the bytes directly without BCD conversion.

| Operation | Behavior |
|---|---|
| GetTime | One 12-byte read of regs `50..5b`: second = `50 & bf`, minute `51`, hour `52`, day `53`, month `54`, year = `55` + 2000 |
| SetTime | Reads the 12 bytes, replaces `50..55` (year - 2000), ORs `40` into reg **`56`**, writes all 12 back in 8-byte chunks (`+0x15f6..0x160c`) |

So the bootloader masks bit 6 of `50` on read only and ORs `40` into `56`; the disk
write above ORs `40` into the first byte (reg `50`, `mem:0x080713f0`) for the time and into reg `5a` for the alarm.

## Device read-back

The block `50..5b` was read on one unit in three reads. Register `50` read `0x6a`, then `0x6b` 1.04 s later, then `0x6d` about 2 s after that: bit 6
is set in every read and the low six bits count 42, 43, 45, so the seconds are a binary count that advances once per second, not BCD. The
other registers read `51` = `0x0d` (minute 13), `52` = 4 (hour), `53` = `0x17` (day 23), `54` = 2 (month), `55` = `0x16` (year 22, 2000 offset);
`56..5a` read `00 00 01 01 00` and `5b` reads `0xe4`. Register `5c` read `0xa0` and `0xa1` in the first two reads, advancing with `50`. About half an hour later two complete reads of the block 1.1 s apart gave
`59 2c 04 17 02 16 00 00 01 01 00 e4` and `5a 2c 04 17 02 16 00 00 01 01 00 e4`: seconds 25 then 26 (the 1.1 s read interval advanced the count by one), minute 44, the other fields unchanged
(a PMU dump in the same round read `56`/`57` for register `50`, 22 and 23 s). Registers `5d:5c` form a 16-bit counter that advanced by 1839 while the clock advanced by 1839 s between the rounds
(see [PMU](pmu.md)), so they count seconds (inferred; the counter's origin and reset are not known). The block `56..5b` did not change between the rounds (device test).

## Unknown

Retention across rail loss, oscillator source and frequency, read atomicity
across a rollover, the alarm IRQ bit, the meaning of the two bit 6 uses (bit 6 of `50` reads set), and where the seconds counter `5d:5c` starts.
Suspend/wakeup integration is not traced.

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| Byte offsets, read spans, write order | Disk functions above | observed (decompilation); no device RTC test |
| Binary calendar with year offset 2000 | `bootloader DxeD1759.pe+0x148c` | observed; device read-back agrees (binary fields, seconds advance by 1 per second, bit 6 of `50` set); no device retention test |
| Two bit 6 placements | `mem:0x080713f0` | observed; meaning unknown |
| Two complete block reads 1.1 s apart: seconds 25 then 26, other fields equal; `5d:5c` advances at one count per second | device test (second round; 1839 s between rounds) | device; counter role inferred |
| Structure offset 3 unused | `mem:0x080712ee` | observed (this helper only) |
| Bootloader GetTime/SetTime: 12-byte block `50..5b`, `40` OR-ed into `56` | `bootloader DxeD1759.pe+0x1488..0x1614` | observed |
