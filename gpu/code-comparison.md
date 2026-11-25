# Compiled code and GPU transaction comparison

The reconstructed helpers produce the same tested GPU write streams as OSOS
when **both sides execute actual ARM/Thumb instructions**. The generated machine
code is not byte-identical. Register operations agree, while function structure,
calling conventions, validation and loop organization differ.

This is a comparison of selected driver helpers under a scripted peripheral
model. It does not boot all of OSOS or emulate the GPU's rendering engines.

## Execution method

The reference executes the unmodified image identified in [evidence](evidence.md),
using its SRAM/SDRAM scatter mappings. The replacement is a freestanding linked
ELF built with GCC 12.2.1, optimization level `-O2`, targeting ARM1176. One build
uses ARM instructions throughout. The other uses Thumb for the driver and ARM
for physical I/O, with interworking calls. Neither links a runtime library.

Each side runs in a separate ARM1176 Unicorn instance. The replacement executes
its production volatile MMIO callbacks, timer polling loop and CP15 write-buffer
drain instruction. It cannot call original firmware code: entering a firmware
instruction range from the replacement fails the test.

Every observed GPU write must be 32 bits. The complete ordered sequences of
addresses and values are compared, together with reset delay requests. Selected
output structures and the 104-byte parameter seed are compared separately.
Identity reads are compared by address, width, value and multiplicity, allowing
different read order. This caught and corrected a duplicate revision-register
read in the replacement.

## Results

| Suite | Test methods passed | Ordered trace comparisons | GPU writes compared |
|---|---:|---:|---:|
| Native C versus original instructions | 16 | Earlier baseline | Earlier baseline |
| Linked ARM versus original instructions | 15 | 79 | 701 |
| Linked Thumb/ARM versus original instructions | 15 | 79 | 701 |

The 79 comparisons per linked build include 66 nonempty streams and 13 empty
streams from identity probes, zero-length FIFO transport and the rejected core
type of the cold initializer. Seed bytes,
identity results/read transactions and timeout checks add assertions outside
the write count. All comparisons pass for both linked builds.

Coverage includes forty varied event-mask operations; representative register
batches; reset masks and 1/2/16 cycles; parameter page counts and biases; immediate
and four-read-delayed parameter completion; both context slots in both transfer
directions; FIFO lengths 0/1/7/31/32/33/64/86; and the seven-word FIFO trailer.
The trailer test invokes the original transport helper for payload and trailer;
it does not execute the complete OS queue/submission callback.

The reset comparison executes original delay routines at `osos mem:0x08251a60`,
`0x2200241e` and `0x220023c6`. Both sides survive synthetic timer wraparound and
perform at least 16,000 timer reads in the sixteen-cycle case. These checks
establish loop behavior, not equal instruction counts or physical elapsed time.

## What the GPU receives

For page-table address `0x0a800000`, parameter base `0x0a100000`, one page, bias
one and initial event-enable word `0x8775`, both binaries and OSOS issue exactly
these writes, in this order:

| Step | Physical address | 32-bit value | Role |
|---:|---|---|---|
| 1 | `0x3b000134` | `0x00000040` | Clear prior completion |
| 2 | `0x3b000130` | `0x00008735` | Mask completion event |
| 3 | `0x3b000824` | `0x0a800000` | Page table |
| 4 | `0x3b000828` | `0x0000a101` | First page |
| 5 | `0x3b00082c` | `0x0000a101` | Last page |
| 6 | `0x3b000838` | `0x00000001` | Page control |
| 7 | `0x3b00083c` | `0x0a100000` | Parameter base |
| 8 | `0x3b0006d8` | `0x09000000` | Parameter trigger |
| 9 | `0x3b000134` | `0x00000040` | Acknowledge modeled completion |
| 10 | `0x3b000130` | `0x00008775` | Restore enable bits |

The reference is `osos mem:0x082df920`. FIFO comparisons similarly verify that
every payload and trailer word goes to the same address, `0x3ba00000`; the
destination does not advance like an ordinary memory copy.

## How similar is the assembly?

Ghidra inspection of representative compiled routines confirms the expected
operations. Captured instruction bytes are checked against each current ELF,
and imported program names include the ELF hash to prevent stale comparisons.

| Operation | Original | Compiled result |
|---|---|---|
| Enable event bits | `ORRS`, then register store; `osos mem:0x0823ab0e` | ARM `ORR` / Thumb `ORRS`, followed by physical-write callback |
| Disable event bits | `BICS`, then register store; `osos mem:0x0823ab2c` | ARM `BIC` / Thumb `BICS`, followed by physical-write callback |
| Physical write | Direct word store in original helpers | Adapter executes `STR r2,[r1]` |
| FIFO transport | Thumb switch and 32-word unrolled loop; `osos mem:0x082a2044` | Counted loop calling the physical writer with a constant destination |
| Write-buffer barrier | Not used as an instruction-equivalence criterion | Adapter executes `MCR p15,0,r3,c7,c10,4` |

For scale, the replacement enable helper occupies 68 bytes in ARM and 40 bytes
in Thumb, including its literal data; the original dual-polarity helper occupies
30 bytes. These functions have different interfaces and are not size-equivalent
units. There is no whole-driver assembly similarity score or performance claim.

## Boundaries of the result

The model implements register storage, write-one-to-clear status, synthetic
parameter completion and a timer advancing one tick per read. It does not model
VGPLite instructions, tile lists, rasterization, caches, bus contention, interrupt
delivery or display output. Executing a barrier instruction does not validate
physical memory ordering or cache visibility.

The OS synchronization service at `osos mem:0x0821ca4c` is stubbed only for the
context-transfer tests, after the register writes. Their agreement proves the
load/store batches, not completion or object lifetime handling. Clock sequencing
has native contract tests, but is outside the linked original-versus-replacement
comparison. The full initializer, IRQ path and GLES frontend are also outside it.

The replacement deliberately rejects invalid inputs and has bounded parameter
polling. Missing-completion behavior is tested only on the replacement because
the corresponding original helper polls indefinitely. These are intentional
behavior differences. Agreement applies to the tested compatible inputs.

The next stronger evidence would be a captured complete OSOS render job,
including referenced memory, followed by an independently generated job and a
pixel comparison on the device. The present traces do not establish that step.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| ARM and Thumb builds match selected OSOS GPU write streams | 79 comparisons and 701 writes per build; routines in [evidence](evidence.md) | emulated | Listed inputs and scripted peripheral responses | Untested paths and physical effects |
| Generated instructions implement corresponding mask/store operations | Ghidra listings for compiled symbols and `osos mem:0x0823ab0e`, `0x0823ab2c`, `0x082a2044` | observed | Representative functions; current ELF bytes checked | Whole-program similarity and performance |
| Timer loops execute through wraparound | `osos mem:0x08251a60`, `0x2200241e`, `0x220023c6`; compiled adapter | emulated | Synthetic counter, sixteen reset cycles | Hardware timing and stalled-timer behavior |
| Context-transfer batches match | `osos mem:0x081c78e4`, `0x082f0744` | emulated | Two slots, both directions; synchronization stubbed | Real completion and lifetime protocol |
| Full GPU emulation and rendering remain unproven | Explicit model and coverage boundaries above | scope statement | Helper-level execution | GPU execution, pixels and device integration |
