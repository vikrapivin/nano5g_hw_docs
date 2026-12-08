# Accelerometer: diagnostic driver and register interface

The diagnostics name a `DxeLIS331DLF` driver and expect identity byte `0x12`,
so the sensor is LIS331-family; the retail suffix is unknown. The driver covers
bus selection, axis transformation, range selection, power modes and self-test.
Slave address: this driver initializes its slave parameter to **0x09**; a
separate diagnostic recovery path writes to **0x19**.

Evidence: the `diag DxeLIS331DLF.pe` driver (including its four additional
protocol methods), the `bootloader DxeSmbus.pe` SMBus driver, the
`diag TestAccelerometer.pe` test application.
Addresses such as `+0x0508` below are **module-relative firmware addresses**,
not sensor registers or physical memory.

A byte comparison against the original images reproduces the table and constant
checks. It checks transcription, not hardware behavior.

## Bus, addressing and framing

`diag DxeLIS331DLF.pe+0x444` enumerates SMBus handles and selects the one whose
metadata byte is 0. Its protocol GUIDs match the N33 SMBus driver's bus 0/bus 1
metadata methods (`bootloader DxeSmbus.pe+0x468/+0x47c`):

| Purpose | Diagnostic offset | Bootloader offset | GUID bytes, in file order |
|---|---|---|---|
| SMBus transfer protocol | `0xb48` | `0x674` | `ed339de43d513446b6986f55aa751c1b` |
| Controller metadata | `0xb68` | `0x694` | `938e7e4897ef774ea428163e70715f62` |

Bus 0 therefore resolves to controller `0x3c600000`. The driver copies word
`0xaf0` into runtime slave word `0xae0`. The three consecutive words at
`0xaf0/af4/af8` are `9,0x18,0x19` (read from the `diag DxeLIS331DLF.pe`
module); the captured entry uses the first. No automatic scan is evidenced.

SMBus Execute (`bootloader DxeSmbus.pe+0x534`) shifts `(slave&0x7f)<<1` and adds
1 for read, with no logical-device table: the initial parameter is 7-bit `0x09`
(wire `0x12/0x13`). The test module's recovery begins with one write to 7-bit
`0x19` (wire `0x32/0x33`), then returns to `0x09` (sequence below). Device
responses are described under "Device read-back" below.

Register write helper `+0x3f4` prefixes the register byte to up to 8 payload
bytes and performs SMBus operation 9. Read helper `+0x3c4` first writes a
one-byte subaddress with that helper, then operation 8 receives the requested
bytes: two transactions, no auto-increment. The driver reads axis high bytes
individually.

## Register map

Offsets are **8-bit sensor subaddresses** on I2C, not SoC MMIO.

| Register | Access | Meaning |
|---|---|---|
| `0x08` | Recovery writes 0 | Unknown recovery/test configuration. |
| `0x0b` | Recovery writes 0 | Unknown recovery/test configuration. |
| `0x0f` | Diagnostic identity check against `0x12` | WHO_AM_I. |
| `0x20` | Init `0x27`; mode-dependent RMW of upper 3 bits; mode 2 literal `0xc7`; self-test `0x2f` | Power/rate/axis control. Nonzero bits 7:5 means active to the status method. ODR per encoding not recovered. |
| `0x21` | Mode 1 OR `0x80`, then poll that bit clear; mode 2 `0x15`; self-test 0 | Bit 7 is reboot/reinit (inferred from self-clear and the following data-ready wait). Other bits unknown. |
| `0x22` | Mode 2 `0x80`; another control method 2/0; self-test 0 | Interrupt/control selection; pin routing and polarity not fully recovered. |
| `0x23` | Range bits 5:4; self-test 2 then 0; mode 2 = 0 | Range codes 0,1,2 map to firmware limits ±2,±4,±8. Bit 1 enables the diagnostic stimulus. |
| `0x24` | Mode 2 writes 0 | Unknown control. |
| `0x25` | Mode 2 reads and discards | Unknown status/source; read-to-clear not shown. |
| `0x27` | Poll bit 3 before axis reads | All-axis data-ready used by diagnostics. Other bits unknown. |
| `0x29`, `0x2b`, `0x2d` | Separate one-byte reads, signed | X, Y, Z high bytes. Low-byte addresses exist but this driver does not use them. |
| `0x30` | Mode 2 writes `0x2a` | Event/interrupt configuration (inferred); axes/edge mapping unknown. |
| `0x32` | Mode 2 writes `0x10` | Event threshold by family convention; unit not shown by firmware. |
| `0x33` | Mode 2 writes 0 | Event duration by family convention; unit not shown. |

## Power and sampling sequences

Entry calls init `+0x630`, which writes `0x20=0x27`. Power query `+0x612`
returns true if `(reg20>>5)!=0`. Mode setter `+0x958` reads `0x20` and `0x21`,
then modifies `0x20`:

| Mode argument | First write to 0x20 | Remaining operation |
|---:|---|---|
| 0 | `old&0x1f` | Clears upper 3 bits (power-down, per the query method). |
| 1 | `(old&0x1f)\|0x27` | Write `reg21 old\|0x80`; poll bit 7 clear; poll reg27 bit 3 or stop on read error. |
| 2 | `(old&0x1f)\|0xc0` | Then the sequence below. Product-level name unknown. |
| Other | none | Returns EFI-style invalid-parameter status. |

Mode 2's following sequence:

```text
W20=c7, W21=15, W22=80, W23=00, W24=00,
W32=10, W33=00, R25 (discard), W30=2a
```

Method `+0xa80` writes `0x22=2`, drains X/Y/Z high bytes, and (when its
argument is nonzero) waits until reg27 bit 3; zero writes `0x22=0`. Its GPIO test
is below. Several polls have no firmware timeout.

Read-vector method `+0x508` reads signed 8-bit values from `0x29/2b/2d`. Its
matrix at module `0xafc` is:

```text
 1  0  0
 0 -1  0
 0  0  1
```

It asks the range method for scale and multiplies the transformed value by
`0x400` for range 2, `0x800` for range 4, otherwise `0x1000`.
`diag TestAccelerometer.pe+0xb7c` multiplies each output by 1000, shifts
arithmetically right 16, and prints the result in G: **signed Q16.16 g**,
`0x10000` = 1 g. The driver negates Y. Axis orientation relative to the case is
not confirmed on the device.

## Address recovery and interrupt signal test

`diag TestAccelerometer.pe+0xb7c` reads register `0x0f` at slave `0x09` and
requires `0x12`. If the transfer fails or the byte differs, it runs:

| Order | Slave (7-bit) | Operation |
|---:|---|---|
| 1 | `0x19` | Write `0x20=0x27`. |
| 2 | — | EFI Stall `40000` µs. |
| 3 | `0x09` | Write `0x21=0x80`. |
| 4 | — | EFI Stall `40000` µs. |
| 5 | `0x09` | Write `0x08=0`. |
| 6 | — | EFI Stall `40000` µs. |
| 7 | `0x09` | Write `0x0b=0`. |

It then retries the identity read at `0x09`; failure or any byte other than
`0x12` returns an error. Disassembly at `+0xc40/+0xc5c/+0xc78/+0xc92` shows **only
the first recovery write uses `0x19`**. Why the first write goes to `0x19`, and
the roles of `0x08/0x0b`, are unknown.

The interrupt test (`+0xe30..+0xe84`) powers the sensor on, calls control method
`+0x18` with argument 1 (driver method `+0xa80`, `reg22=2`), samples GPIO
protocol selector **`0x000e0005`**, waits 2000 µs, calls the same method with
argument 0 (`reg22=0`), and samples again. It reports PASS if the two levels
differ, then powers down; no fixed polarity is tested. The GPIO getter,
`bootloader Gpio.pe+0x240`, uses the selector's upper 16 bits as port and lower
16 bits as the shift argument, then reads `0x3cf00000 + port*0x20 + 4`: this
selector is **port 14 pin 5**, an input in the PreEfi table. The physical ball
and board trace are not verified. `TestGpio` names this selector `ACCEL_INT1_C`
(`diag TestGpio.pe+0x137c..0x15f0`, cfg 0 input, then read). The PMU also latches an
accelerometer interrupt: reg `04` bit 2 = `ACCEL_INT_P`, read after `0c &= f5`
(`diag TestGpio.pe+0x1c04..0x1cce`). `TestI2CStress` checks the sensor on bus 0,
7-bit `0x09`, reg `0x0f` must read `0x12` (`diag TestI2CStress.pe+0xe24..0xe3c`).

## Range selection and self-test

Range query `+0x5a4` extracts `(reg23>>4)&3`: codes 0/1/2 report limits
±2/±4/±8 on all three axes; code 3 is not decoded. Setter `+0x8bc` finds the
largest requested magnitude, rejects bounds outside ±8, preserves reg23 with
mask `0xcf`, and selects 0 for magnitudes ≤2, `0x10` for ≤4, `0x20` for ≤8.

Self-test `+0x642` powers down via the protocol; writes 21=0,22=0,23=0,20=0x2f;
waits for and discards 4 ready samples; averages 5 signed samples per axis;
writes 23=2; discards 4 more; averages 5; writes 23=0 and powers down. Accepted
raw differences: X:+5..+55, Y:−55..−5, Z:+5..+55 (firmware pass criteria in raw
signed-byte units).

## Device read-back

Slave `0x09` on bus 0 acknowledges and register `0x0f` reads `0x12`, the identity the diagnostics require. Slave `0x19` NACKs a read of register
`0x0f`, and the address scan of both buses finds no `0x19`. Registers `0x08..0x33` read at rest (register `0x08` was lost to the controller's
first-transaction NACK, see [I2C](i2c.md)):

| Registers | Read |
|---|---|
| `0x09..0x0e` | 0 |
| `0x0f` | `0x12` |
| `0x10..0x1b` | `81 93 05 03 42 c1 24 43 07 41 10 a0` |
| `0x1c..0x1f` | 0 |
| `0x20` | `0x07` |
| `0x21..0x33` | 0, including `0x25`, `0x27` and the three axis high bytes `0x29`, `0x2b`, `0x2d` |

Bits 7:5 of `0x20` are clear, which the power query above reads as powered down, and the data-ready bit and axis bytes read 0 accordingly. The
bytes `0x10..0x1b` are nonzero and are not touched by the driver (device test; their meaning is not decoded).

## Device test: powered operation

Slave `0x09` on bus 0; every sequence below was run after the resting read-back above and ended with registers `0x20..0x24`,
`0x30`, `0x32`, `0x33` written back to their resting values (`07 00 00 00 00 00 00 00`). The first transaction after bus
initialisation is NACKed (see [I2C](i2c.md)); the warm-up read absorbs it.

**OS power-on sequence** (`0x20` = `0x2f`, `0x24` = 0, `0x21` = 0, `0x23` = `0x10`): read-back of `0x20..0x23` = `2f 00 00 10`
and `0x24` = 0, so every write holds and the range field (bits 5:4 of `0x23`) reads 1 (±4 g). For 12 s the sensor was read every
20 ms by the OS's single auto-increment read (register `0xa9`, 5 bytes: high bytes of X, Y, Z at offsets 0, 2, 4) and by three
single-register reads (`0x29`, `0x2b`, `0x2d`): 593 samples, largest gap between samples 24 ms, no failed transfer of either kind;
the two reads agree within 3 raw steps in 586 of 593 samples (the sensor updated between the two reads in the others), and 368
distinct raw triples occur, so the part converts continuously. The auto-increment form therefore works on this sensor.

Operator posture test (unit screen up and flat, then right edge down, then top edge down, 4 s each; means of the equal
thirds of the run, in the OS frame (−rawY, rawX, −rawZ) with 31.25 mg per raw step):

| Phase | Samples | Mean X, Y, Z (mg) | Magnitude (mg) |
|---|---:|---|---:|
| flat, screen up | 198 | −284, +1, −712 | 767 |
| right edge down | 197 | +355, +347, −296 | 578 |
| top edge down | 198 | −57, −373, −343 | 510 |

The frame's Z carries the largest component while flat and is negative (raw Z positive); X moves by about +640 mg from the flat
to the right-edge-down phase (positive); Y moves by about −370 mg from the flat to the top-edge-down phase (negative). The phase
vectors are 510..767 mg long, not 1000 mg: the means include the turns between postures and a hand-held posture is not
static, and no per-sample record was kept, so neither the 31.25 mg step nor the exact end positions is confirmed by this test.
In the OS frame (−rawY, rawX, −rawZ) the unit therefore reports: screen up as negative Z, right edge down as positive X, top
edge down as negative Y; the frame's axis order shows no swap between X and Y.

**Power field and output rate** (`0x20` = `0x07 | field<<5 | rate<<3` for fields 2..5, rate field 0..3, each held 300 ms,
status `0x27` bit 3 polled): fields 2, 3 and 4 (0.5, 1, 2 Hz in the usual encoding of this family) produced at most one
data-ready event in the window whatever the rate field; field 5 (`0xa7..0xbf`) produced two events 155..188 ms apart for
every rate field, so the data rate in field 5 is about 5..6 Hz and the rate field does not change it. With `0x20` = `0xc7`
(field 6, the OS's mode 2 and 3 value) the axis registers took a new value every 99.4 ms on average over 24 changes (10.06 Hz)
in two runs. Field 1 with rate field 3 (`0x2f`) is the 20 ms-sampled mode of the previous paragraph; its output rate was not
measured separately.

**Interrupt output** (OS mode-3 setup: `0x20` = `0xc7`, `0x21` = `0x15`, `0x22` = `0x80`, `0x23` = 0, `0x24` = 0, `0x32` = `0x10`,
`0x33` = 0, read `0x25`, `0x30` = `0x2a`; unit shaken for 8 s; port 14 pin 5, PMU register 04, register `0x25` and the X high
byte logged every ~12 ms, the first 2.3 s of two runs kept): the pin reads 1 for the first 63 and 66 ms, falls to 0 at the
moment the first new data arrives (63 and 66 ms) and stays 0 for the rest of the logged 2.3 s while X swings between −128
and +127 (full scale of the ±2 g range at `0x23` = 0); register `0x25` reads 0 throughout and PMU register 04 stays `0x48`
(bit 2, the accelerometer interrupt latch, clear) although the pin is low. Over the full 8 s of both runs the pin shows both
levels. The pin is therefore active low with `0x22` = `0x80`, and the PMU latch does not follow it in this configuration.
Which condition holds the pin low for the whole logged window (the first data after the filter starts, or the movement) and
the later levels were not separated.

## iPod OS driver

The retail OS drives the same sensor on bus 0, 7-bit slave `0x09`, through two helpers: a register write that sends
the register byte and up to n data bytes in one transaction (`osos mem:0x081a4624`), and a register read that writes
the register byte, then reads `len` bytes in a second transaction (`osos mem:0x081a45d4`). A thread named
"Accelerometer" (created at `osos mem:0x08022140`, body `0x08025b90`) samples every 20 ms.

| Step | osos address | What it does |
|---|---|---|
| Probe and power-on | `0x0801c8a8` | read `0x0f`; anything but `0x12` aborts; write `0x20` = `0x2f` |
| Initialisation | `0x081ad420` | probe, mode 0, range from the requested-range word, then three GPIO/interrupt hooks (`0x0801c948`, `0x0801c8e8`, `0x0801c8d4`; not decoded) |
| Mode setter | `0x081a5128` | mode 0: `0x20`=`0x2f`, `0x24`=0, `0x21`=0; mode 1: `0x20`=`0x27`, then `0x24`=0, `0x21`=0; mode 2: `0x20`=`0xc7`, then `0x24`=0, `0x21`=0; mode 3 (motion wake): `0x20`=`0xc7`, `0x21`=`0x15`, `0x22`=`0x80`, `0x23`=0, `0x24`=0, `0x32`=`0x10`, `0x33`=0, read `0x25`, `0x30`=`0x2a`; mode 4 and others: `0x20`=0 (power off). Mode byte at `0x08551748` |
| Range | `0x081a51f0` | read `0x23`, clear bits 5:4, set 0 (±2 g), `0x10` (±4 g) or `0x20` (±8 g); stores 2, 4 or 8 in the scale word at `0x0855174c` (also read by `0x08132d7c`, which reports the limits ±scale on all axes) |
| Start-up range | `0x085509b0` | requested-range word, initial value 4 (±4 g); rewritten by application requests of 2 or 8 (`0x0819667c`) |
| Sample | `0x08049bf8` | one read of register `0xa9` (`0x29` with bit 7, the auto-increment form), 5 bytes; the signed bytes (sign-extended loads) at offsets 0, 2 and 4 are the X, Y and Z high bytes; each output = Σ raw × matrix, then shifted left by 10, 11 or 12 when the scale word at `0x0855174c` is 2, 4 or 8 (any other value leaves the plain matrix sum), giving signed 16.16 g |
| Axis matrix | `0x08551750` | rows (0,−1,0), (1,0,0), (0,0,−1): output = (−rawY, rawX, −rawZ) |
| Publish | `0x081ad524`, `0x080351d0` | stores the sample (`0x086c77a8..b0`); converts to float g and calls up to 8 registered consumers |

The OS therefore powers the sensor with `0x2f`, not the diagnostics' `0x27`, reads all three axes in one auto-increment
transaction (the diagnostics read one register per transaction), and uses the matrix (−y, x, −z) where the diagnostic
driver uses (x, −y, z). Which screen direction the OS frame's axes correspond to is decided by the consumers inside the
application code and is not recovered (the string "HandleOrientationChange" appears only in a table, `0x080520b4`).

### Scale conversion

The conversion has no gain, offset or temperature term (observed, `osos mem:0x08049c34..0x08049c6a`). With the scale
word R = 2, 4 or 8 the shift is 256·R·2 = 512·R, so the 16.16 value is raw × matrix × 512·R and

    g = raw × R / 128        (±4 g: raw × 1/32 g = 31.25 mg per step of the high byte)

that is, the OS treats the signed high byte as an 8-bit left-justified reading whose ±128 steps span the selected range
(16 mg at ±2 g, 31.25 mg at ±4 g, 62.5 mg at ±8 g). The float conversion (`0x080351d0`) multiplies the stored 16.16
word by 2^-16 and hands g to the registered consumers; the stored sample (`0x086c77a8..b0`, copied by `0x08196750`)
is the 16.16 value. The start-up request word `0x085509b0` is 4, and the initialiser (`0x081ad420`) builds ±R bounds
from it and passes them to the range setter, so the OS runs at ±4 g unless an application requests 2 or 8.
Matrix words at `0x08551750` read (0,−1,0, 1,0,0, 0,0,−1) (observed from the image bytes).

Calibration: no per-axis offset, gain table or stored calibration value is read anywhere on this path, and the only
cross-reference to the scale word outside the setter and the limits reporter is the sample function (observed). Any
calibration would have to be applied by the registered consumers, which were not traced. The range and
register layout (`0x20` power/rate and axis enables, `0x21`/`0x22`/`0x24` controls, `0x23` with the range in bits 5:4
and the self-test bit in bit 1, `0x25` reference, `0x27` status, `0x29/0x2b/0x2d` high bytes, `0x30/0x32/0x33` event
configuration) matches the layout of the LIS3DH family (inferred); the identity byte `0x12` was not matched to a
published part.

The device measurement of about 24.5 steps (about 767 mg at 31.25 mg per step) at rest is not explained by the OS
arithmetic: with this formula a sensor of nominal sensitivity reports 32 steps per g at ±4 g. Either the true sensitivity
of this part at range code `0x10` is about 1000/24.5 = 41 mg per high-byte step (inferred from the device data only; the
OS formula would then read about 25 % low) or the measured sample was not a pure 1 g (tilt, offset). Static analysis
cannot separate these.

## Unknown

Retail part suffix, reason for the initial `0x19`
recovery write (the unit does not answer there), the sample-rate encodings of power fields 0..4 and of rate field 0..3
below field 1 (field 1 with `0x2f` was only observed as sampled every 20 ms by the reader, field 5 about 5..6 Hz, field 6
10 Hz), the screen orientation of the OS axis frame beyond the posture test above (static per-posture means and the step
size were not isolated: phase magnitudes 510..767 mg), interrupt wiring and what holds the pin low after the first data (the
event configuration was not read back by `0x31`), the meaning of `0x10..0x1b`, low-byte resolution, calibration applied by the OS consumers (none in the driver path), the true sensitivity per high-byte step
at each range code (the OS assumes range/128 g, the device data suggest about 41 mg at ±4 g), temperature dependence, power requirements.

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| Controller 0 selection | Entry `+0x444`, matching metadata GUIDs and SMBus `+0x468/+0x47c` | observed (bytes read); external wiring not measured |
| Initial 7-bit slave 0x09 | Entry loads `0xaf0=9`; SMBus `+0x534` shifts address directly | observed; differs from recovery 0x19 and the provisional port default |
| Register/literal/mode map | Full module and four additional methods | observed; unknown fields listed above |
| Axis transformation and Q16.16 g scale | Driver `+0x508`, matrix `0xafc`, range method `+0x5a4`; test application `+0xb7c` displays G | observed; case orientation unknown |
| Recovery address sequence | Test application `+0xc40..+0xcae` | observed; first write to `0x19`, rest to `0x09`; reason unknown |
| Interrupt signal check | Test application `+0xe30..+0xe84` | observed; GPIO selector `0x000e0005`; compares change, not polarity |
| Interrupt pad name `ACCEL_INT1_C`; PMU `ACCEL_INT_P` = reg 04 bit 2 | `diag TestGpio.pe+0x137c..0x15f0,+0x1c04..0x1cce` | observed |
| Stress-test identity check, bus 0, `0x09`, reg `0x0f` = `0x12` | `diag TestI2CStress.pe+0xe24..0xe3c` | observed; device read agrees (`0x09` answers with `0x12`, `0x19` does not answer) |
| Self-test sequence and bounds | `+0x642` | observed algorithm; no device results |
| OS probe: identity `0x12`, then `0x20` = `0x2f` | `osos mem:0x0801c8a8` | observed |
| OS mode sequences (modes 0–4), power-off `0x20` = 0 | `osos mem:0x081a5128` | observed |
| OS range codes and start-up ±4 g | `osos mem:0x081a51f0`, `0x085509b0` | observed |
| OS sample: one `0xa9` read of 5 bytes, high bytes at 0/2/4, matrix (−y, x, −z), 16.16 g | `osos mem:0x08049bf8`, `0x08551750` | observed |
| OS conversion g = raw × R / 128 (shift 10/11/12 for R = 2/4/8, then 2^-16 to float), 31.25 mg per step at ±4 g; no offset, gain or calibration term in the driver path | `osos mem:0x08049c34..0x08049c6a`, `0x080351d0`, `0x0855174c` | observed |
| OS sampling thread, 20 ms period | `osos mem:0x08022140`, `0x08025b90` | observed |
| OS power-on (`0x20` = `0x2f`, `0x21` = 0, `0x24` = 0, `0x23` = `0x10`) holds; `0xa9` 5-byte read works; 593 samples in 12 s, no failure, block and single reads agree within 3 steps in 586 of 593 | device test | device |
| Posture test: flat screen up reads Z about −712 mg (X −284), right edge down moves X by +640 mg, top edge down moves Y by −370 mg in the OS frame; phase magnitudes 510..767 mg (means include turns) | device test | device; scale not confirmed |
| Power fields 2..4 give at most one data-ready event in 300 ms, field 5 about 5..6 Hz for every rate field, field 6 (`0xc7`) 10.06 Hz | device test | device |
| With the mode-3 setup the interrupt pad (port 14 pin 5) falls with the first new data and stays low while shaken; `0x25` reads 0, PMU 04 stays `0x48` | device test | device |
