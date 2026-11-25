# VGPLite program loading and command transport

The nano 5G firmware contains a compiled VGP program loader and emits instruction,
slot-table and vector-constant packets through **FIFO A, `0x3b800000`**. The
container structure and these packet encodings have been recovered and compared
against execution of the original ARM/Thumb routines. This establishes a program
loading layer, not the VGP instruction set, a vertex-program compiler, or a
hardware-tested rendering driver.

## From API entry to the loader

`osos mem:0x082cc328`, the `glProgramStringARB` resolver target, dispatches through
object vtable offset `+0x2a4`. The constructor at `0x08333418` installs table
`0x08534ec0`; its entry at `0x08535164` is Thumb pointer `0x08335ffd`.
The implementation at `0x08335ffc` accepts target `0x8620` and format `0x8c0b`.
It parses a compiled binary, rather than compiling an assembly-language string.

The current program is at context `+0x14a4`. Allocation at `0x08244f3a` creates
a zeroed `0x288`-byte program object; binding at `0x0824a5f8` updates that pointer.
Program-object fields recovered from the loader include:

| Offset | Observed use |
|---|---|
| `008` | loader success flag |
| `040`, `044` | allocated instruction bytes and their byte count |
| `1e4..220` | sixteen words later uploaded with a slot mask |
| `228` | flags copied from the post-instruction descriptor |
| `234`, `238` | first output-table indices carrying identifiers 1 and 2 |
| `23c`, `240`, `244` | indices carrying identifiers 3, 4, 5 when flag bit 6 is set |
| `248` | first index carrying identifier 6 when flag bit 9 is set |
| `270` | metadata-record count |

Identifiers' full semantic names remain unproven. The output-selection helper
at `0x08209f38` consumes these indices. An upload alone does not configure the
complete vertex-input/output path.

## Compiled container

All offsets below refer to the normalized binary, not execution addresses.
Let `N` be the instruction count and `T = 0x50 + 8*N`.

| Offset | Size | Observed content |
|---|---:|---|
| `00` | 4 | bytes `VGP ` |
| `04`, `05` | 1 each | both must equal 1; version interpretation inferred |
| `06..07`, `0c..0f` | 2, 4 | not interpreted by this path |
| `08` | 4 | instruction count; original accepts at most 256 |
| `10` | 64 | sixteen slot-table words |
| `50` | `8*N` | instruction pairs, copied without ISA decoding |
| `T+00` | 4 | flags: low nibble must be nonzero; upper 16 bits must not equal 1 |
| `T+04` | 4 | not interpreted in the decoded header path |
| `T+08` | 64 | sixteen output identifiers |
| `T+48` | 4 | metadata-record count `R` |
| `T+4c` | `28*R` | seven-word metadata records |

The first four bytes specify a byte-lane permutation: the loader locates `V`,
`G`, `P`, and space, then applies that same rearrangement to every four-byte
group. All 24 permutations reproduce the same instruction and slot payloads in
emulation. The original rewrites the caller's buffer for nonnative order; the
replacement reads through a lane map and preserves it.

The loader's switches classify records by their first byte and build bindings
and constants. Their complete semantics have **not** been implemented in the
replacement. Its record API returns normalized raw words; it does not silently
pretend that a program's bindings have been resolved. Header acceptance also
does not establish that its instruction words are executable.

The original does not adequately validate the supplied byte length before its
reads. It also accepts `N=0`, after which its upload path constructs
`0xffffffff` as the instruction header. The replacement rejects zero, truncated
containers, non-word lengths and overflowing record counts before exposing a
view. These are deliberate stricter checks, not claims of identical malformed
input behavior.

## Upload packets

The following are CPU-written 32-bit words. An instruction is transported as
two words; the meanings of its internal bits remain unresolved.

| Operation | Header | Following words | Evidence |
|---|---|---|---|
| Instruction range | `0x90000000 \| (first << 16) \| (first+count-1)` | `2*count` | `osos mem:0x082d5fe4` |
| Slot update | `0x80000000 \| mask` | one per selected slot | `osos mem:0x082d5fe4`, `0x081eab44` |
| Vector constants | `0xa0000000 \| (first << 16) \| (first+count-1)` | `4*count` | `osos mem:0x081f744c` |

The programmable branch at `osos mem:0x081eab44` emits an instruction range
starting at zero, then `0x8000ffff` and all sixteen slot words. A 256-instruction
upload therefore occupies 530 words. It sets context `+0x15d0` to zero; the
alternative branch uploads selected built-in programs and sets that word to one.

Built-in instruction descriptors at `osos mem:0x0843ec94` are triples of CPU
pointer, first instruction and count. The bounded inventory of indices 0..74
contains 54 nonempty entries, all with instruction ranges within 0..255.
Their payloads remain firmware inputs, not replacement source. The selector
uses 100 as a skip sentinel; that fact does not establish that the descriptor
table has 100 entries. A separate slot-word table is at `0x0843eb54`.

The constant encoder bounds its start/end indices to 12 bits so they cannot
overlap the packet opcode. That is an encoding check, **not a measured memory
capacity**. Known fixed-function calls use vectors `0x10..0x11`, `0x53..0x54`
and `0x66`. Larger test indices establish software encoding equivalence only.

## FIFO A and bounded streaming

`osos mem:0x0825280a` constructs a client handle:

| Handle offset | Hardware-state source | Physical window |
|---|---|---|
| `004` | `104` | registers, `0x3b000000` |
| `010` | `114` | FIFO A, `0x3b800000` |
| `020` | `124` | FIFO B, `0x3ba00000` |
| `030` | `134` | FIFO C, `0x3bc00000` |

Its address mapper at `0x0824e884` returns its second argument unchanged in
this image. `0x08228222` uses handle `+0x10` through the fixed-destination
copy helper `0x081ed870`, proving the VGP upload route uses A.

The reservation helper `0x081eedfc` computes:

`available = min(0x174, 4*(0x7b - ((status_12c >> 16) & 0xff)) - reserved_B)`

It reserves up to 93 words, refills exhausted credit, and coordinates with
FIFO-B reservations, locks and clock services. The replacement requires
exclusive ownership of both submission paths and an already selected hardware
context. It polls with a total read budget, applies barriers around each burst,
and reports how many words were issued on timeout. A timeout can leave a partial
packet; only its remaining suffix may be resumed under the same ownership.
Reset/recovery is required before unrelated submissions if continuity is lost.

No FIFO-B terminator is appended to a VGP upload. This path neither submits a
complete scene nor waits for geometry/render completion. Its success means
only that the requested words were written.

## Validation and remaining work

Native C, linked ARM and linked Thumb implementations are tested against the
original firmware instructions. Tests cover lane permutations, instruction and
slot payloads, built-in instruction ranges, constants, client-handle mapping,
FIFO burst boundaries, temporary fullness, stable reservations, malformed
containers, short output buffers, timeout progress and suffix resumption.
Each of the three builds passes ten test methods and matches 187 packet/transport
traces containing 18,838 words. Original MBX regression tests also pass.

The parser oracle replaces TLS lookup, allocation/free and error reporting.
Packet tests intercept the stream sink to record emitted words. Transport
tests execute the original reservation arithmetic and fixed-destination copy;
locks, clock service and scheduler yield are stubbed, and FIFO occupancy is
scripted. None simulates VGP instructions or rendering. A real-device result
is still required before treating this as working graphics acceleration.

[Target memory and submission](submission-driver.md) now covers allocation
layouts, new contexts, selected vertex fields, FIFO-C delimiters, render plans,
fences and recovery. Still unresolved are instruction semantics and independent
program generation, full metadata/state binding, complete vertex dispatch,
platform memory/cache integration and offscreen pixel verification.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Program-string dispatch reaches compiled-binary loader | `osos mem:0x082cc328`, `0x08333418`, `0x08535164`, `0x08335ffc` | observed | One vtable and implementation | Other backends |
| Header, lane normalization, instruction and record framing | `osos mem:0x08335ffc` | observed, emulated | Listed header checks; selected record paths; 24 byte orders | Full record semantics, ISA |
| Programmable upload is instructions followed by 16 slot words | `osos mem:0x081eab44` | observed, emulated | Programmable branch | Device execution |
| Instruction/constant packet encodings | `osos mem:0x082d5fe4`, `0x081f744c` | observed, emulated | 54 nonempty builtin descriptors; listed constant tests | Constant memory capacity |
| VGP writes use FIFO A | `osos mem:0x0825280a`, `0x0824e884`, `0x08228222`, `0x081ed870` | observed, emulated | Handle mapping and transport path | Physical bus behavior |
| FIFO reservation shares occupancy with B | `osos mem:0x081eedfc`, `0x08299b10` | observed; selected cases emulated | Exclusive caller, scripted occupancy | Concurrent OS scheduling, recovery |
