# PMU analog-to-digital converter

The converter is inside the [PMU](pmu.md), reached over I2C0/slave 0x73. Its
registers are PMU bytes `40..42`, plus an early configuration write `44=72`.
These are PMU register numbers, not SoC MMIO addresses.

## Registers and handshake

| Register/field | Operation | Meaning |
|---|---|---|
| `40` | Conversion control write, then repeated reads | Low nibble = hardware channel code |
| `40 bit4` | Poll until clear (up to 4 reads) | Start / busy |
| `40 bit5` | Set with code 3 only | Extra source enable (ACC_ID path) |
| `40 bit6` | Set during init and idle, and in every diag conversion byte (all start from `40`) | Power-mode meaning unknown |
| `41 bits1:0` | Read after conversion | Low 2 bits of 10-bit sample |
| `42 bits7:0` | Read after conversion | High 8 bits of sample; 8-bit mode (flag 4) reads only `42` |
| `44` | PreEfi writes 72 | Unknown configuration bits |
| `b3` (write), `b9`, `ba` (read) | Second capture path for driver channel 0 with flag bit 8 (`0x100`) | No diag caller; calibration variables not identified |
| `bb` | Trim nibbles | Low nibble and high nibble used by the calibrated read below; flag-bit-8 channels 4/5 read `bb`, channel 7 reads `b9 & f` |

Register protocol: slot 2 raw read (`bootloader DxeD1759.pe+0xac8`, table `+0xb9a`),
slot 3 calibrated read (`+0xc98`); see [PMU](pmu.md). Diag reader: `diag TestADC.pe+0x15d0`.

### Driver channels

Driver channel index to control byte (start bit 4 OR-ed in at run time;
`bootloader DxeD1759.pe+0xb9a`, `+0xbb0..0xc0a`). Indexes 1, 7..13 and 19 and above are unsupported.
Hardware code = low nibble of the control byte.

| Index | Control | Code | Name (diag) | Conversion | Evidence |
|---:|---|---:|---|---|---|
| 0 | `40` | 0 | | | |
| 14 | `41` | 1 | Charge current | 8-bit reg `42` only; mA = raw8 * 390 / 1000 (prints "%d.%03d mA") | `diag TestADC.pe+0xe2c` |
| 6 | `42` | 2 | NTC | R = (raw10 * 625 >> 8) * 20 ohm ("The NTC Resistance is %6d R"); read with control `12`; 2.5 V full scale, 50 µA bias inferred from the x20 | `diag TestADC.pe+0x18da..0x18f6` |
| 3 | `63` | 3 + bit 5 | ACC_ID | 80 ms settle (`0x13880` µs; the diag waits 50 ms), bit 5 cleared afterwards; mV = raw10 * 2400 >> 10 | `bootloader DxeD1759.pe+0xbb0`; `diag TestADC.pe+0x15fa..0x1700`, `+0x17c0..0x1810` |
| 2 | `44` | 4 | VBAT | mV = (raw10 * 2000 >> 10) + 2500; battery protocol `ecca55d7` slot 0 uses this index | `bootloader DxeD1759.pe+0x470` |
| 17 | `45` | 5 | IBAT_OUT part | pair below | |
| 4 | `46` | 6 | DP / DM monitor | calibrated read; [USB PHY](usb-phy.md) `+0x48` selects the line: 2 = DP, 4 = DM | `diag TestPowerBrick.pe+0xb00..0xb5a` |
| 5 | `47` | 7 | DP / DM monitor (second channel) | calibrated read; the diag names codes 6 and 7 the DP/DM monitor channels | `diag TestADC.pe+0x1728..0x1a00` |
| 15 | `4d` | 0xd | IBAT_IN part | pair below | |
| 18 | `4e` | 0xe | IBAT_OUT part | pair below | |
| 16 | `4f` | 0xf | IBAT_IN part | pair below | |

Current pairs: mA = `(rawA - rawB) * 19531 / 10000` (about 1.953 mA per LSB, 2000/1024); negative differences print 0.
"Charging IBAT_IN" = code 0xd minus code 0xf; "Discharging IBAT_OUT" = code 5 minus code 0xe
(`diag TestADC.pe+0xc0c..0xd02`, `+0x1928..0x19f6`).

Calibrated read (slot 3, channels 4 and 5 only): `value = lo + (hi - lo) * raw / full`,
`lo = 115 + 5 * (reg bb & f)`, `hi = 4965 + 5 * (reg bb >> 4)`, `full = 0x3ff` (`0xff` in 8-bit mode)
(`bootloader DxeD1759.pe+0xc98..0xd4e`, `+0xac8..0xb92`, `+0x3bc`).

OSOS's battery service selects physical channel 4 (`mem:0x08198390`, battery
case at `mem:0x081983b8`); the control byte for that transaction is 54
(code 4, start bit, bit 6; the VBAT row above).
After completion, `raw = (reg42 << 2) | (reg41 & 3)`, then control 40 is restored.
The bus lock must cover the whole conversion, not each I2C transfer. Other
firmware ADC modes exist, including an 8-bit read path; their channel routing
and packed service arguments are not mapped.

Disk `mem:0x080711ba` shows a four-iteration control poll, result-byte reads
and idle restore. Its decompiled argument expression is unreliable (division
helper return convention), and its label `ch|41` does not explain OSOS's
channel 4 selection.

## Battery conversion and percentage

OSOS `mem:0x081219ec` converts a 10-bit sample to millivolts:

`millivolts = 2500 + floor(raw * 2000 / 1023)`.

The bootloader and the diag use `(raw * 2000 >> 10) + 2500` (see VBAT above).

PreEfi `mem:0x2200c77c` uses a 1024 denominator in its early battery check;
that is a separate routine. The 1023 expression matches all 1,024 OSOS inputs
in the original-instruction comparison.

OSOS's table at `mem:0x085521e2` is 15 little-endian 16-bit thresholds:

`542, 557, 581, 590, 600, 607, 620, 628, 643, 660, 685, 707, 733, 756, 790`.

The number of thresholds satisfied gives 0..15; the ordinary service scales
this to 0..256. The same table is used with and
without external power. It is a voltage lookup, not a coulomb count. OSOS's UI
smooths decreases of its 22-pixel bar; increases can jump on a new high sample.

## Device readings

One unit, USB connected (PMU reg `04` = `48`), battery near full, no accessory. Registers `04 05 06 33 34 35 40 44` read `48 01 32 12 7c e1 00 66` in every sample of every log (reg `40`
was `00` before and after and was restored by the logger; the logger wrote only `40`). Raw values are the 10-bit results:

| Channel (code) | Samples | Raw min / median / max | Distinct values | Converted by the formulas above |
|---|---:|---|---|---|
| VBAT (4) | 100 | 829 / 830 / 830 | 830 (61), 829 (39) | 4121 mV (4119 for 829) |
| NTC (2) | 100 | 201 / 203 / 206 | 203 (49), 204 (37), 205 (8), 206 (3), 202 (2), 201 (1) | 9,800..10,040 ohm, 9,900 at the median |
| charge current (1) | 100 | 1 / 2 / 2 | 2 (55), 1 (45) | 0 mA (the 8-bit result is 0) |
| IBAT_OUT part (5) | 100 | 78 / 79 / 81 | 79 (49), 80 (39), 81 (8), 78 (4) | |
| IBAT_OUT part 2 (0xe) | 100 | 74 / 75 / 81 | 75 (42), 76 (24), 74 (13), 77 (9), 79 (5), 80 (4), 78 (2), 81 (1) | discharging pair 0..13 mA, mean 7 mA |
| IBAT_IN part (0xd) | 100 | 74 / 76 / 80 | 75 (40), 76 (32), 77 (12), 74 (8), 79 (3), 80 (3), 78 (2) | |
| IBAT_IN part 2 (0xf) | 100 | 74 / 76 / 80 | 76 (47), 75 (27), 77 (7), 74 (7), 79 (6), 80 (5), 78 (1) | charging pair 0 mA in 71 samples, 1..9 mA in 29 |
| ACC_ID (3, bit 5) | 20 | 1023 / 1023 / 1023 | 1023 | 2397 mV (full scale) |
| DP/DM monitor (6) | 20 | 133 / 135 / 136 | 134 (6), 135 (7), 136 (6), 133 (1) | 786..800 by the calibrated formula with the trim byte `bb` = `0x88` read from the PMU (inferred; unit as in the formula) |
| DP/DM monitor 2 (7) | 20 | 0 / 0 / 0 | 0 | 155 by the same formula |

The 100-sample log ran 20 ms per sample (sample times 0.3 ms to 1980.1 ms): seven conversions plus eight register reads per sample took 1.99 s in all. The ACC_ID and DP/DM logs ran 100 ms per sample for 20 samples
(the ACC_ID log with the 80 ms settle before its conversion).

Conversion time as seen by the poll loop (control write to the result being ready), per conversion: 249 to 3303 µs. The minimum of 249..252 µs fits an initial wait of 250 µs; the medians are 268 to 304 µs; 1 poll was enough in 76..88 % of the
100 conversions of a channel, 2 polls in 11..24 %, 3 or 4 in at most 2 %. The slowest were 3303 µs (IBAT_OUT part 2), 2801 (NTC), 2753 (VBAT), 2695 (IBAT_IN part 2) and 0.65 to 0.70 ms for the other three channels, single outliers. Since one or two polls
usually suffice, the converter is probably faster than the software loop resolves (inferred).

## Unknown

ADC reference accuracy, impedance/loading, temperature calibration, the converter's own conversion
time (only the software poll time was measured), reg 44 bits (reads `0x66`), error-state behavior, the channel-0 flag-bit-8 capture
(`b3/b9/ba`), channel code 0 and the OSOS packed service arguments. The software
poll count is not the converter's conversion time.

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| Control/poll/result/idle | `disk mem:0x080711ba`; OSOS conversion routine | observed; packed disk argument not decoded |
| Physical battery channel and 1023 scaling | original-code software test | dynamic analysis (original routine executed for all 1,024 codes) |
| Different early denominator | PreEfi code | observed (PreEfi only) |
| Control byte layout, 11 driver channels, result registers | `bootloader DxeD1759.pe+0xac8/+0xb9a/+0xbb0..0xc0a`; `diag TestADC.pe+0x15d0` | observed |
| Channel names, current-pair and NTC/ACC_ID formulas | `diag TestADC.pe+0xc0c..0xf14`, `+0x1728..0x1a00` | observed (constants); NTC bias inferred |
| Calibrated read with trim reg `bb` | `bootloader DxeD1759.pe+0xc98..0xd4e` | observed |
| 700 conversions on seven channels, 20 ACC_ID and 40 DP/DM conversions, 1..4 polls each, 249..3303 µs by the software poll; VBAT raw 829/830, NTC 201..206, ACC_ID 1023, DP/DM 133..136 and 0 | device test (USB connected, battery near full) | device; the converter's own time not measured |
| Voltage jump allowed by original display code | original display code | dynamic analysis (original display code executed with controlled inputs); not an analog test |
