# Byte order

The application CPU and the bus masters listed here move 32-bit words without changing their value, except that a PL080
master reverses the bytes of every word it carries when its endian bit is set and the other end of the transfer does not (second
row). Byte order
matters only where a block, or the processor inside a block, takes bytes or bit fields out of a word. This page
collects those places; each block's page has the details and the evidence.

## Rules per block

| Block | Byte order | Evidence |
|---|---|---|
| [CPU](cpu-memory.md) (ARM1176) | little-endian: none of the SCTLR writes on the CPU page sets the B bit (bit 7); byte `a` of a word is bits `[8(a&3)+7 : 8(a&3)]` | observed (SCTLR writes) |
| [PL080 DMA](dma.md) | per-master endianness bit (`DMACCONFIG` bits 1, 2). Of 48 settings tried (source width 8, 16 or 32 bit into a 32-bit destination; source and destination each on AHB master 1 or 2 through Control bits 24 and 25; each endian bit 0 or 1), 36 left every word unchanged and 12 reversed the bytes of every word (`0x12345678` to `0x78563412`); no halfword swap and no other rearrangement appeared. The 12 are exactly the settings where the source and the destination use different masters and exactly one of the two endian bits is set; with both ends on one master, or with both endian bits equal, the words stay unchanged. The result is the same for 8-, 16- and 32-bit source widths | observed (register layout); device (48 transfers of 1 KiB, `DMACCONFIG` written before each) |
| [Video encoder](video-encoder.md#byte-order-between-the-host-and-the-core) core | word accesses and ARM fetch: the word's value; byte and halfword **loads** and Thumb fetch: the big-endian lane (BE-32, byte `a` is bits `[31-8(a&3) : 24-8(a&3)]`); byte and halfword **stores**: the little-endian lane. A byte stored at `a` is loaded back at `a ^ 3` | device, as first measured; corrected: later tests (calibration word, eight-way path test) show every sub-word access of the core is plain little-endian and that the results had been read through a path that reverses each word (see the page) |
| Video encoder, host-core paths (host DMA in, mode-5 copy out, `c0c`, matrix words, `a00..a10`) | 32-bit values kept for host DMA in and the registers; a word the core stores into table RAM and sends with mode 5 arrives with its four bytes reversed (corrected from "no swap") | device |
| Video encoder, table RAM (`0x600000` window) | a byte store writes the byte into all four lanes of the word, a halfword store into both halves | device |
| Video encoder, bitstream ring | H.264 bytes in stream order at ascending addresses, each byte most significant bit first | device |
| Video encoder, statistics table | the iPod OS reads its words as big-endian | observed (`osos` result reader) |
| [AVC decoder](video-decoder.md) input | NAL bytes in stream order at ascending addresses, as read from the file (the iPod OS converts only the big-endian NAL length prefix); the frontend removes emulation-prevention bytes itself and `1400+4*n` returns the next `n` bits most significant first | observed (driver); device (streams supplied that way decode bit-exact) |
| AVC decoder pictures | 8-bit samples, one byte per sample at ascending addresses (luma plane, interleaved Cb/Cr plane) | device |
| [MPEG-4/H.263/JPEG decoder](video-decoder.md#mpeg-4-part-2-h263-and-jpeg-decoder-0x39600000) input | access-unit bytes in stream order | inferred (the driver passes the file's bytes) |
| [SHA](sha.md) | message byte `n` is bits `[8(n&3)+7 : 8(n&3)]` of word `n & ~3`: memory order of the little-endian CPU, as DMA reads it; the length field is big-endian in the padding (standard SHA); the digest words are stored little-endian without a swap | observed |
| [Public-key accelerator](pka.md) | operands are little-endian word arrays, word 0 least significant; the ROM's read-out takes the top word first and byte-swaps each word, giving a big-endian byte string | observed |
| [AES](aes.md) | key and IV are written as consecutive CPU words from the byte arrays; the cipher's internal byte order is not established | observed (write order) |
| [FMSS](nand-fmss-isa.md) | each instruction is two little-endian words; READ packs four sector-status bytes into a word with the first sector in the most significant byte (reverse order in memory) | observed |
| [Compositor](display-compositor.md) | the eleven-byte table at `b8+12*index` is packed into three words in big-endian order | observed |
| iPod OS MP4 reader | container fields are big-endian in the file; the stream's read mode 1 swaps 2-, 4- and 8-byte fields (`osos mem:0x0812c210`), helpers read 32/16-bit big-endian values (`mem:0x08215302`, `mem:0x08205204`) | observed |
| [ADC](adc.md) thresholds | little-endian 16-bit values in the iPod OS table | observed |
| External devices: [camera sensor](camera-sensors.md) OV7739, [FM radio](fm-radio.md) | 16-bit register indices (OV7739) and 16-bit values (FM radio) go over I2C most significant byte first | observed |

## The encoder core in one example

The example is the first measurement. Later tests corrected its reading: the core's byte accesses are little-endian and the mode-5 copy delivers every word byte-reversed, so the host-visible swap below belongs to the copy path.

The host fills a word at host address `h` with the bytes `00 00 00 01` (H.264 start code; word value
`0x01000000`) and sends it to the core's RAM at `a`:

| Read by the core | Result |
|---|---|
| `ldr` at `a` | `0x01000000` |
| `ldrb` at `a`, `a+1`, `a+2`, `a+3` | `01 00 00 00`: the bytes in reverse order |
| `ldrb` after the host byte-swapped the word before sending | `00 00 00 01` |

The core then writes the bytes `00 00 00 01` with `strb` at `a ^ 3, (a+1) ^ 3, (a+2) ^ 3, (a+3) ^ 3`, so its own
byte loads read them in order. The word now holds `0x00000001`. A mode-5 copy sends that value; the host reads
`01 00 00 00` unless the core byte-swaps the word before the copy, after which the host reads `00 00 00 01`.

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| CPU runs little-endian | SCTLR writes in the boot ROM, bootloader and iPod OS start-up ([CPU](cpu-memory.md)) | observed |
| Encoder core: all byte and halfword accesses little-endian; words kept for host DMA in and registers; table RAM then mode-5 copy delivers each word byte-reversed (corrects the earlier BE-32 loads and "words kept on every path") | 843 single-instruction tests, byte/halfword/word read-back of one word, word patterns and byte records each way ([video encoder](video-encoder.md)) | device |
| AVC decoder reads NAL bytes in memory order, most significant bit first | input set-up `osos mem:0x081f0a24`; only the NAL length prefix is converted; bit-exact decodes of byte streams in memory order | observed, device |
| MPEG-4 engine input in stream order | driver passes file bytes | inferred |
| PL080 byte reversal: 12 of 48 master-select/endian settings reverse the bytes of each word, the other 36 keep words | 1 KiB transfers, DMAC0, all four master-select pairs x four endian-bit pairs x three source widths; each result compared with the source word by word | device |
| SHA, PKA, AES, FMSS, compositor, ADC, I2C devices | per-block pages | observed |
