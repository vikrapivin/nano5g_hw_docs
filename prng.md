# Random-number block

**MMIO base `0x3c100000`**. The entropy source (true random, deterministic
or mixed) is unknown; the statistics of two 4,096-word runs are given below.

## Operations

| Register | Access | Behavior |
|---|---|---|
| `+00` | 32-bit write/read | restore init writes 0 (`disk mem:0x0807206c`); bootloader seeding writes `0x60` (`Prng.pe+0x328`); acquisition waits until `(value & 7) != 0` |
| `+04` | 32-bit read | next word once that status condition holds |
| `+08` | 32-bit write | seed word written by the bootloader (`Prng.pe+0x32c`); the restore OS never touches it |

- `disk mem:0x0807206c` reads the previous state of gate ID51 (`0x33`),
  enables the gate, writes 0 to base+00 and returns the prior gate state. It
  does not read random data, despite its old `prng_read` symbol name.
- `mem:0x080720a0` is the status poll and data read.
- `mem:0x08072090` restores a supplied gate state.

Lifecycle: prepare, acquire, restore. Status bits 0..2 are tested as a group;
whether they mean ready, count, overflow or fault is unknown. The acquisition
routine has no timeout. Output is 32 bits wide.

## Device statistics

Two runs of 4,096 words each, every word read after `(+00 & 7) != 0` (no timeouts; the longest wait for one word was 154 µs and 237 µs):

| | Run 1 (`+00 = 0` written first) | Run 2 (`+00 = 0x60` and `+08 = 0x600d5eed` written first) |
|---|---|---|
| Time for 4,096 words | 45.3 ms (90,400 words/s) | 43.1 ms (94,900 words/s) |
| Fraction of one bits | 0.4983 (65,317 of 131,072; z = -1.21) | 0.4997 (65,495; z = -0.23) |
| Bit transitions | 0.4983 of bit pairs | 0.4997 |
| Equal consecutive words | 0 | 0 |
| Distinct words among the first 1,024 | 1,024 | 1,024 |
| Ones per bit position | 0.4805..0.5181 | 0.4858..0.5125 |
| `+00` before / after | `0x5` / `0x4` | `0x4` / `0x4` |

The status bits `+00[2:0]` took every combination at the reads (OR `7`, AND `0`); the first read saw `5`. The first five words are the same in the two runs
(`dd400490 49bec3ef 358731c8 6e2fc429 ff0bdd33`) and the streams differ from the sixth word on; whether the start is deterministic across
boots was not tested. Throughput is a read-loop figure (one status read, one data read and a timer read per word), not a limit of the block. No
statistical battery beyond these counts was run (device test).

## Finding ledger

| Finding | Evidence | Type |
|---|---|---|
| Initialization and prior gate state | `disk mem:0x0807206c` | observed |
| Ready poll and result | `disk mem:0x080720a0` | observed |
| Gate restoration | `disk mem:0x08072090` | observed |
| 4,096-word runs: ones fraction 0.4983 and 0.4997, no repeated word, 90,000..95,000 words/s, status bits `+00[2:0]` all seen | device test (two runs) | device; no deeper statistical test |
| Words 0..4 are equal in a run with `+00 = 0` and a run with `+00 = 0x60` plus seed `0x600d5eed`; word 5 onward differ | device test (two runs) | device; effect of the seed not established |
