# AES DMA engine

Register interface of the SoC AES accelerator. Base is physical `0x38c00000`,
32-bit MMIO accesses. The clock is bit 7 of `0x3c500048`, enabled by clearing
it; the restore OS calls it clock ID 9, ROM/direct-gate numbering calls it 7
(same gate).

Evidence is restore `aes_crypt`, `disk mem:0x080304b8` (checked against the
instruction listing), and ROM `mem:0x20001e34` for the key-size layout.
Register names are working names; why the address/size pairs are duplicated is
unknown.

## Register map

| Offset | Working name / access | Observed value or meaning |
|---|---|---|
| `00` | Enable, W | `1` during an operation, `0` after completion |
| `04` | Go, W | Write `1` after configuration |
| `08` | Reset, R/W | Restore writes `1`, waits until readback is zero; selector 3 skips this reset. ROM writes 1 then 0 with no readback poll (`bootrom mem:0x20001e5c/0x20001e60`). |
| `0c` | Status, R/W | Restore writes `7` before go, then waits for bit 0 set. ROM checks low four bits for a nonzero result. Other status bits: meaning unknown. Device: reads 0 on a freshly booted unit and `7` after every run (the written `7` with bit 0 set at completion). |
| `10` | Unnamed, W | ROM writes zero; restore path leaves it untouched. |
| `14` | Mode, W | Restore writes `0x0e` for decrypt or `0x0f` for encrypt. Key-size code occupies `[5:4]`: 0/1/2 for 128/192/256 bits in ROM. Other mode combinations not seen. |
| `18` | Output size, W | Byte length |
| `20` | Output address, W | DMA bus address |
| `24` | Input size, W | Same byte length |
| `28` | Input address, W | DMA bus address |
| `2c` | Auxiliary size, W | Same byte length |
| `30` | Auxiliary address, W | Restore writes the input address |
| `34` | Fourth size, W | Same byte length; distinct hardware role unknown |
| `4c…68` | User-key words, W | Eight word positions, key right-aligned to end immediately before `6c` |
| `6c` | Key selector, R/W | 0 user key; 1/2 hardware-key selectors; 3 accepted with reset skipped |
| `70` | Unnamed setup, W | Restore writes `1` before key/selector setup |
| `74…80` | IV, W | Four words; caller-supplied or all zero |
| `88` | Selector complement, W | Bitwise complement of the value read back from `6c` |
| `8c` | Unnamed, W | ROM writes zero |

The observed key ranges are 128-bit `5c…68`, 192-bit `54…68`, and 256-bit
`4c…68`. Firmware copies consecutive CPU words from the key/IV byte arrays.
This gives the register write order. Device test: with the key and the IV written as the little-endian 32-bit words of their byte arrays (byte 0 in
bits 7:0 of the first word, key right-aligned as above), the engine produces the FIPS-197 AES-128, AES-192 and AES-256 encryptions of one block
and the AES-128 decryption, and the SP 800-38A two-block AES-128 CBC encryption, all equal to the published answers (read from memory as
little-endian words). With each key and IV word byte-reversed none of the seven cases matched (the outputs differed). The same word order applies to
the data blocks: the output bytes are in memory order.

## Operation sequence

The restore routine's ABI is `(direction, selector, key, output, input,
length, iv)`. Zero length returns `0x28`; a non-multiple of 16 or selector
above 3 returns `9`. Normal completion returns zero.

1. Enable the AES clock.
2. Unless selector is 3, write reset=1 and poll reset until zero.
3. Write `+70=1`. For selector 0, copy four key words to `+5c…68`.
4. Write selector at `+6c`, read it back, and write its complement at `+88`.
5. Enable the engine; write mode and the four equal byte-length fields.
   Program input, output and the auxiliary-input address.
6. Write four IV words, or zero IV if no pointer was supplied.
7. Write status=7, go=1, then poll status bit 0.
8. Write enable=0 and disable the clock.

The reset and completion polls are unbounded. The selector error path runs
after clock/reset setup.

The engine reads and writes memory through its own address registers; no PL080
channel or request line is allocated, and no interrupt handler is used. Whether
the block can raise an interrupt is unknown.

## Modes, chaining and ownership

The operations run as CBC with the IV registers. No hardware ECB-select field
was found; software ECB uses independent one-block runs with zero IV. Split CBC
requests carry the chaining value between runs: for decrypt the final input
ciphertext block, for encrypt the final output ciphertext block. In-place
decryption saves the last ciphertext block before DMA overwrites it.

Hardware alignment limits are not known.

The GID/UID labels for the hardware-key selectors are inherited names. The
selector numbers and their use are observed; the physical keys and their scope
are not visible in MMIO traces. Selector 3's state-retention behavior is
unknown ("keep key" is an API name). The IV registers do not update: device test, after a two-block CBC run they read back the IV that was written
(`0x03020100`, `0x07060504` for words `74` and `78`), not the last ciphertext block, although the second block was chained correctly inside the run.
A second run that began with the usual reset and `+70 = 1` and no IV write encrypted the second plaintext block with a zero IV (the output equals the CBC
encryption with IV 0, recomputed) and left `74..80` at 0; the same block with the first ciphertext block written to the IV registers gave the published second
ciphertext block. So chaining across runs needs the IV rewritten, as the API does in software; the reset (or `+70`) clears the IV registers (inferred).

## Decompiler pitfall

The decompiled C of the disk routine turns the reset polling loop into an
infinite loop and drops the selector-0 key-loading branch (volatile reads not
modeled). The instructions show the reset load/compare/back-branch at
`disk mem:0x080304e8…0x080304ec`, key loads/stores at `0x08030506…0x08030514`,
and completion load/test/back-branch at `0x0803056a…0x0803056e`. The instruction
listing is authoritative for those paths: the decompiled control flow drops
the non-3 selector paths, which the instructions do execute.

## Validation

Validated on silicon (device test, user key only, one or two blocks, 16-byte aligned buffers in SDRAM written through the uncached alias): the user-key
byte order, AES-128/192/256 encryption, AES-128 decryption, CBC chaining inside a run, the absence of automatic IV update. A run from the reset write to
the completion bit took 17.2 to 18.9 ms (one block or two; 26.9 ms and 20.2 ms for two byte-reversed runs), a time that did not grow with the second block.
Not validated: hardware-key outputs, DMA coherence beyond those buffers, unknown status/error bits, selector-3 behavior, the reason the run takes
about 18 ms.

## Finding ledger

| Finding | Evidence | Type / limit |
|---|---|---|
| Register setup, reset polling, key and IV ordering | `disk mem:0x080304b8…0x0803057e` (instructions), literal `mem:0x08030580=0x38c00040` | observed; checked against instructions |
| Key-size ranges | ROM `mem:0x20001e34` | observed; silicon known-answer tests pass for 128, 192 and 256 bits |
| Known answers: FIPS-197 AES-128/192/256 encrypt, AES-128 decrypt, SP 800-38A CBC two blocks, key/IV as little-endian words, answer as memory-order bytes | device test (six known answers plus a control; the byte-reversed order fails all seven) | device |
| IV registers `74..80` are not updated by a run; chaining across runs needs the IV rewritten; a zero IV follows the reset | device test (two-block run, then single-block runs with and without IV writes) | device; the clearing step is inferred |
| Status `0c` reads 0 before and 7 after a run; a run takes 17..19 ms | device test (14 runs) | device |
| Decompiler removes real polling/key paths | C versus instruction evidence above | observed; check volatile MMIO at instruction level |
