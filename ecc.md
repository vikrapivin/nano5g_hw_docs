# NAND BCH encoder/decoder

The BCH block works on the FMC's local sector/parity buffers; it has no
memory-to-memory interface. The firmware feeds parity and data through the
[NAND controller](nand-fmss.md), selects a local slot, starts ECC, then drains
corrected data or generated parity. No ECC interrupt is used: ROM polls the
status, and FMSS waits on the ECC event. A device test found no ECC interrupt
line either: none of 751 candidate enable words raises a VIC line or a
sequencer interrupt bit for an encode or decode completion.

Base is `0x38a00800`; FMC is `0x38a00000`. Clock gate is bit 9 of
`0x3c500048`, enabled by clearing it. All observed accesses are 32-bit words.

## Registers and associated FMC routing

| ECC offset | Absolute address | Observed interface |
|---|---|---|
| `+04` | `0x38a00804` | Write starts encode/decode. Values: `1` BCH8 decode, `2` BCH8 encode, `5` BCH16 decode, `6` BCH16 encode (bit 2 selects BCH16). Bits 13:8 are the length in bytes of the metadata fed into the codeword (6 bits): `0xa00` = 10 bytes on normal-page sector zero. Reads back only bits 13:8 and bit 2; bits 3..7 and 16..31 change nothing (device test). |
| `+08` | `0x38a00808` | Boot-format programs write `0x80`. Stores mask `0x1f81`; idles `0x700`. Bits 12:8 are a corrected-count threshold for `+10` bit 5: default 7; a value with a single bit outside 12:8 (threshold 0) makes a decode report bit 5 even when clean and an encode report `0x33` instead of `0x13` (inferred from 27 single-bit writes; the boot-format value `0x80` gives threshold 0, and every clean boot-page sector reads `0x35`). |
| `+0c` | `0x38a0080c` | Decode result: bit 0 uncorrectable; bits `[20:16]` corrected-bit count. After a decode started by the CPU it reads `count << 16` (`0x10000`, `0x20000`, `0x80000`, `0xf0000`, `0x100000`) and 1 for an uncorrectable sector (device test). Reads by a sequencer program lag: the first seven reads of a program give 0 and from the eighth 1, whatever the data (all 2,080 over-strength programs), the behaviour of a result ring, not of a register holding the last decode (inferred). |
| `+10` | `0x38a00810` | W1C status. ROM polls bit 2 for decode completion and clears `0x7f`; sequencer initializes with `0x1ff` and acknowledges its ECC event with `1`. Bit 6 is treated as erased/all-FF. ROM (bit 2 poll) and the sequencer (event acknowledge) use different completion mechanisms. Device test values: idle `0x10` (bit 4 constant, not clearable); encode `0x13` (bits 0, 1, 4), `0x12` after the bit-0 acknowledge; decode `0x15` clean or fewer than 7 corrected, `0x35` seven or more corrected, `0x1d` uncorrectable (bit 3), `0x55` erased sector (bit 6); after the acknowledge `0x14`, `0x34`, `0x1c`. |
| `+14` | `0x38a00814` | Stores the written value (`0x2f` read back); no effect on BCH16 encode or decode (device test). |
| `+18` | `0x38a00818` | After a decode `(corrected << 11) \| 1` (`0x801`, `0x4001`, `0x8001` for 1, 8, 16 errors; `0x1` clean or uncorrectable); an encode leaves 0 (device test). |
| `+1c` | `0x38a0081c` | FMSS reset path writes `1`. A write with bit 0 set clears `+10` to `0x10`; other values change nothing (device test). Reset completion semantics unknown. |
| `+40..+58` | `0x38a00840..58` | Parity window: after an encode it holds the parity bytes (below); `0x900..0x9fc` read 0; writes to `0x940..0x950` change nothing (device test). |

FMC `+0x1c` selects ECC slot 0/1; only bit 0 is kept (`3`, `7`, `0xff` read back 1 and use slot 1; `2`, `4`, `0x100`, `0x80000000` read 0 and use slot 0, device test). FMC `+0x14` and `+0x58` route the data and
parity buffers. FMC `+0x40=0xc1` loads CPU-written metadata from FIFO words
`+0x60/64/68`; `0xc2` latches corrected metadata for CPU reads. The third host
metadata word has its high half forced to `ffff` when returned. A destination
DMA must finish reading a slot before a new ECC operation overwrites it.

Evidence: bootROM `mem:0x200091e8`; `bootloader NandReadOnly.pe+0x4f4c` mode setter,
`0x48dc` result decoder, `0x53d4` physical-layout descriptor; the original READ, WRITE,
BLREAD and BLWRITE FMSS programs (see the FMSS ISA page).

Register definitions, from the NAND reference library's controller header
(offsets relative to `FMC_BASE` = `0x38a00000`):

```c
#define FMC_ECC_CTRL        0x804   /* ECC engine command: writing it starts an encode/decode */
#define FMC_ECC_808         0x808   /* boot-page microcode: 0x80 before each ECC operation (inf) */
#define FMC_ECC_RESULT      0x80c   /* ECC result of the last decode: b0 uncorrectable, b[20:16] corrected bit count */
#define FMC_ECC_STATUS      0x810   /* ECC status, w1c: b2 done, b6 sector was all 0xFF (erased) */
#define FMC_ECC_RESET       0x81c   /* _resetFMSS writes 1 (obs) */

#define FMC_ECC_CTRL_DECODE     5u          /* ROM: BCH16 (4) | decode (1) = start a BCH16 decode */
#define FMC_ECC_ST_DONE         (1u << 2)   /* decode finished (ROM spins on it without a bound) */
#define FMC_ECC_ST_ERASED       (1u << 6)   /* sector is all 0xFF */
#define FMC_ECC_ST_CLEAR        0x7fu       /* w1c value clearing bits 0..6 (ROM) */
#define FMC_ECC_RES_UNCORR      1u          /* uncorrectable; bits[20:16] = corrected count */

/* ECC engine as used by the FMSS microcode */
#define FMC_ECC_CTRL_BCH8_DEC   1u              /* decode, BCH8 (13 B parity per sector) */
#define FMC_ECC_CTRL_ENC        2u              /* encode (write path) */
#define FMC_ECC_CTRL_BCH16      4u              /* strength select: BCH16 (26 B parity per sector) */
#define FMC_ECC_CTRL_META10     0xa00u          /* codeword carries 10 meta bytes (sector 0) */
#define FMC_ECC_RES_NBITS(v)    (((v) >> 16) & 0x1fu)   /* corrected bit count of the last decode (0..16) */
```

## Supported codewords and parameter values

The normal payload unit is 512 bytes. The firmware supports strengths 8 and
16 with parity lengths 13 and 26 bytes respectively. The normal first sector
also protects ten metadata bytes. That is 104/208 parity bits, consistent
with a 13-bit-symbol BCH construction. Device tests of the encoder against a
host implementation (parity vectors) fix the code: a binary BCH over GF(2^13)
with field polynomial `x^13 + x^4 + x^3 + x + 1` and generators of degree 104
(t = 8) and 208 (t = 16); the message is the 512 data bytes followed by the first
`L` metadata bytes (`L` = bits 13:8 of `+04`), shortened, with the parity
most-significant byte first. The hardware parity equals this code in every
checked case (see the next section); the erased-codeword transform is not
needed, an erased sector reads as all `0xff` with status bit 6.

| Mode | Strength | Parity bytes | Ordinary-sector control | First-sector control | First transfer count minus one | Later parity count minus one |
|---|---:|---:|---:|---:|---:|---:|
| Decode | 8 | 13 | `1` | `0xa01` | `22` | `12` |
| Encode | 8 | 13 | `2` | `0xa02` | `22` | `12` |
| Decode | 16 | 26 | `5` | `0xa05` | `35` | `25` |
| Encode | 16 | 26 | `6` | `0xa06` | `35` | `25` |

Those four parameters are stored at FMC offsets `+0xd2c`, `+0xd30`, `+0xd34`,
`+0xd38` (the shared parameter words at `0x38a00d2c..`, not the FMSS block
at `0x38a00c00`) by the original mode setter. Only the first sector's transfer
count includes the ten metadata bytes; counts are not data-sector lengths.
The data-sector byte count stays 511 in FMC `+0x30`.

Strength selection follows geometry: compute
`available = floor((physical_spare_bytes - 10) / sectors_per_page)`; choose
BCH16 if `available >= 26`, otherwise BCH8 if `available >= 13`, otherwise
assert unsupported. The lookup table is at flat-PE
`bootloader NandReadOnly.pe+0x6728`: pairs `{26,16}`, `{13,8}`, then zero terminator.
Refresh thresholds are 12 for BCH16 and 6 for BCH8 (software policy).

## Device measurements: parity, metadata length, correction

- **Parity window.** After an encode the parity is read from `0x840..0x858`:
  BCH8 = 13 bytes in `0x840`, `0x844`, `0x848` and the low byte of `0x84c`;
  BCH16 = 26 bytes in `0x840..0x854` and the low 16 bits of `0x858`; each
  word holds four consecutive stream bytes, first byte most significant.
  The parity equals the host BCH code over (512 data bytes, first `L`
  metadata bytes) in every checked case: 24 of 24 data patterns, 66 of 66
  single-bit encodes (both strengths), 18 of 18 zero/ones/ramp encodes, 5 of 5
  driver-path encodes, every hardware-built main (eight sectors) and boot
  (three sectors) page of the CPU-driven tests, and 40 of 42 stored pages read
  raw from the chips (the other two are erased). The encoding is affine over
  GF(2): `p(3)^p(0) = (p(1)^p(0)) ^ (p(2)^p(0))` for both strengths.
- **Metadata length.** With `L` = 0, 3, 5, 10, 12, 13, 16, 20, 31, 32 the
  codeword covers that many bytes of (the ten metadata bytes, then `0xff`
  fill) and matches the host exactly. `L` = 33..63, and 64 or 128 (the 6-bit
  field wraps to 0), give the no-metadata parity.
- **Correction limit.** BCH8 corrects 0..8 errors and BCH16 0..16, both
  slots, every metadata length; with 9..12 respectively 17..20 injected errors
  the status is `0x1c` and the output equals the damaged input. In 24,960
  decodes with 9..64 (BCH8) and 17..64 (BCH16) random errors none was
  miscorrected or restored: every one reported uncorrectable with the data
  unchanged. Errors in the parity bytes are corrected as well (locations
  4098, 4164, 4242 of a sector); hardware and software correction locations
  agree.
- **Stored format.** The raw page of the nano 5G is 10 metadata bytes followed
  by eight `[26 parity][512 data]` sectors (4,314 bytes), sector 0 data
  starting at raw offset 36; 40 of 42 raw pages from four chip enables and
  seven blocks match the host code in all eight sectors.
- **Timing.** A hardware decode of an eight-sector main page takes 663..677 us
  and of a three-sector boot page 343 us; hardware build 228 us (main) and
  107 us (boot).

## Physical stream layout

A page read from column 0 without ECC (device test: Samsung `ec d5 94 29`,
BCH16, 180 pages written by the iPod OS and four written through the WRITE
program) has this order:

```text
sector 0:     [metadata 10][parity P][data 512]
sector 1…N:   [parity P][data 512]
P = 13 or 26
```

The metadata occupies bytes 0..9; data sector `k` starts at
`P + 10 + k*(P+512)` (36, 574, 1112 … 3802 for BCH16). The layout-descriptor
routine, `bootloader NandReadOnly.pe+0x53d4`, gives the same data offsets but
reports the metadata at offset `P`; the device places it at 0. In the same
test the raw data differed from the corrected data in 4 bits of 1,554
chunks (at most 1 per chunk), and erased pages read all 1s. Normal 4-KiB pages have eight sectors; 8-KiB pages
have sixteen. Thus a 4096+218 device can consume all 218 spare bytes as
`10 + 8*26`, while an 8192+376 BCH8 device consumes `10 + 16*13 = 218`
bytes of its physical spare budget. Unused physical spare is not logical
payload.


Boot-region pages are separate: three sectors, each `[parity 26][data 512]`,
1,536 payload bytes total, BCH16 and no normal metadata. BootROM and the
BLREAD/BLWRITE programs implement that format even on parts whose ordinary
pages use BCH8.

## Decode, encode and result interpretation

For a decode, NAND input fills the selected parity/header and data buffers.
The program selects ECC slot, clears prior status, writes the mode and waits
for completion. It classifies the result before reusing the slot, gets
corrected metadata if this is sector zero, and transfers corrected payload
to memory with FMC DMA. The multi-sector programs overlap stages on
opposite slots.

For encode, memory DMA fills a data buffer, the first sector loads metadata,
and ECC produces parity for that slot. The program writes parity/header and
data to NAND in the format above, then issues the chip program-confirm/status
sequence. ECC completion does not mean the NAND page was programmed.

Per-sector software result bytes are `0…16` corrected-bit counts, `fe` erased,
`ff` uncorrectable. READ builds an aggregate in FMSS R6: bit 30 if any
uncorrectable sector, bit 29 if erased sectors occurred, and a low-16-bit
correction-count mask. The sequencer generates these aggregate bits; they are not hardware ECC status bits.

`_m2EvalReadResult` behavior: a single page containing only
`fe/ff` sectors, with fewer than three `ff` sectors, is treated as noisy erased
media; an erased summary with no correction mask is also clean. The returned
`maxcorr` is the bit-length of the summary mask rather than a direct copy of
`ECC_RESULT[20:16]`. Corrected count 16 falls outside the low-16-bit mask.

## Recovery and open fields

The FMSS reset procedure resets ECC with `+0x1c=1`; the driver has no ECC-only
recovery protocol. BootROM's ECC completion poll has no timeout.

The reset-state map and
all-zero/all-one fault matrix are not measured on the device.

## Finding ledger

| Finding | Evidence | Type / limit |
|---|---|---|
| Decode/encode values and parity sizes | `bootloader NandReadOnly.pe+0x4f4c/0x6728`; mode setter; ECC register definitions above | observed |
| Metadata at bytes 0..9, then parity, then data | raw page reads without ECC vs. corrected reads, Samsung `ec d5 94 29` | device; the descriptor `bootloader NandReadOnly.pe+0x53d4` lists the metadata at offset P |
| Raw bits corrected: 4 in 1,554 chunks, at most 1 per chunk; erased pages read all 1s | same device test | device; one unit |
| ROM poll and sequencer acknowledgement differ | BootROM reader and original programs linked above | observed; status-bit meanings incomplete |
| Software erased/error aggregation | `bootloader NandReadOnly.pe+0x48dc`; reference decoder | observed; driver policy |
| Physical BCH code: field `x^13+x^4+x^3+x+1`, generator degree 104 / 208, message data then `L` metadata bytes, parity MSB first | hardware parity equals the host code in 24 + 66 + 18 + 5 encodes, built main and boot pages, 40 of 42 stored pages | device test; replaces the earlier "not decoded" |
| `+04` bits 13:8 = metadata length; `0xa00` = 10 bytes | `L` = 0..32 match the host, 33..63 and 64/128 give no-metadata parity; readback mask `0x3f04` | device test; replaces the earlier mode-flag reading |
| `+08` bits 12:8 = corrected-count threshold for `+10` bit 5 (default 7) | 27 single-bit writes change the status; `0x80` gives threshold 0 | inferred from device observations |
| `+10` / `+18` values; correction limit 8 / 16; no miscorrection in 24,960 over-strength decodes | status table above; 0..8 and 0..16 restored; 9..64 / 17..64 report `0x1c` with data unchanged | device test |
| `+0c` is count << 16 for CPU-started decodes; sequencer reads lag by seven reads | CPU-kicked records; 2,080 over-strength programs read 0 seven times then 1 | device test; ring interpretation inferred |
| No ECC interrupt line | 751 candidate enable words, 14 further cases: no VIC line, `CS_IRQ` unchanged | device test |
