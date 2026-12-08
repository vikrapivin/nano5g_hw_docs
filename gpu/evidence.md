# Evidence and routine map

## Image identity and addressing

The analyzed decrypted OSOS image has length **7,286,720 bytes** and SHA-256
`3269d9eda2e7e7c406d7bfd6895bd83f27603f03a2c9f52c6cf415924e41af81`.
It has a `0x600`-byte IMG1 header. For SDRAM code/data in these pages:

`file offset = execution address - 0x08000000 + 0x2e87c`

The first SRAM body segment maps to `0x22000000`; the next `0x20000` bytes,
starting at body offset `0xe27c`, map to `0x22030000`. The
Other segments are not used by the routines cited here.
Image addresses are not pointers into an arbitrary firmware revision.

Instruction decoding and decompilation use the Ghidra `osos_main` analysis.
Literal pools, strings and fixed tables are checked against image bytes.
Several routines were missing function boundaries until their Thumb entries
were explicitly established. The FIFO and flush workers use a compact switch
helper at `osos mem:0x0818f268`; missing switch edges can produce misleadingly
short decompiled bodies. Instruction execution tests bypass that decompiler
limitation by running the actual bytes.

## Routine map

All entries below are `osos mem:` execution addresses. Addresses are even;
Thumb invocation requires bit 0 set. The main interrupt handler is ARM code.

| Address | Recovered role | Evidence scope |
|---|---|---|
| `0801894c` | context-aware string query | observed |
| `082bab98` | first extension function resolver | observed |
| `082859b8` | graphics services initialization | observed |
| `0828ac00` | device callback registration | observed |
| `082900fc` | hardware device initialization | observed |
| `082904c8` | device destruction callback | entry identified; not fully interpreted |
| `082905e4` | additional device callback | entry identified; not fully interpreted |
| `08299ff4` | identity probe | observed, executed |
| `082085b4` | all graphics clocks on | observed |
| `0824d862` | graphics clock power state | observed |
| `082561ec` | engine clock selection | observed |
| `08250890` | bus clock control | observed |
| `220002f4` | shared clock gate setter | observed |
| `08242064` | reset helper | observed, executed |
| `0823ab0e`, `0823ab2c` | event enable/disable | observed, executed |
| `082482e2` | ordered register-pair writer | observed, executed |
| `082d843c` | parameter-memory allocation/refcount path | observed, partial |
| `082df920` | parameter page setup | observed, executed |
| `082d7f18` | render-target creation (size limits, anti-aliasing doubling) | observed |
| `082e072c`, `082ea7a2` | render-target tile grid and macro-tile size | observed, executed |
| `082e0898` | parameter seed | observed, executed |
| `081ccfb8` | acquire one of two hardware slots | observed |
| `081c78e4`, `082f0744` | paired context transfers | observed, executed writes with synchronization stubbed; direction naming inferred |
| `081cd060` | new-context path | observed |
| `08299b10` | FIFO-B submission callback and room check | observed |
| `082a2044` | fixed-destination FIFO writer | observed, executed |
| `082a19ac` | install IRQ53 | observed |
| `082a8070` | device IRQ trampoline | observed |
| `083ac144` | main IRQ handler, ARM | observed |
| `08299d58` | render submission/dependency callback | observed, partial |
| `082c1a88` | prepare state and start rendering path | observed, partial |
| `082a1f04` | patch render descriptor | observed, partial |
| `0829a280`, `0829a3c8` | before/after power transition callbacks | observed, partial |
| `082a2ce0`, `082aed8e` | flush-thread constructor/worker | observed; worker switch incomplete at high level |
| `082a4334`, `082b0d3e` | flip-thread constructor/worker | observed |
| `2200241e`, `220023c6` | counter delay/elapsed comparison | observed, executed against a synthetic counter |

## Data anchors

| Address | Data |
|---|---|
| `08431d14` | vendor/renderer/version pointer table |
| `0853c4d2`, `0853c4e3`, `0853c500` | version, renderer, vendor strings |
| `0853c519..0853c730` | candidate GL extension strings |
| `082bad84..082bb0c0` | thirty extension names and adjacent target literals |
| `08551d20..08551d67` | clock records for OS IDs 3c, 3d, 3e |
| `084526cc` | seven-word FIFO-B terminator/padding |
| `082e08e4..082e08ef` | three seed literal words |
| `0829049c..082904c7` | initialization literal pool, including FIFO-B base, event mask and callback entries |
| `083ac338` | pointer to the ISR-polled word at `39400004` |

## Open questions, bounded precisely

- The nano 5G OSOS routines above were analyzed. This is not an exhaustive
  search of all functions, other firmware versions, compressed diagnostics or
  the nano 4G. No absence claim is made for functionality outside this set.
- GPU address translation and allocation helper `0x081ed230` need a full
  reconstruction. Context masks alone do not prove a translation formula.
- The parameter seed, FIFO-B terminator and render-descriptor patch locations
  are known. [VGPLite container and upload framing](vgp-lite.md) are recovered;
  a complete packet grammar, VGPLite instruction set (cause of the `arl` stall, the factor of 3 in long chains, stage size) and tile-list specification
  are not recovered; the number format, special values, add rounding, denormal handling, loop field, no-result opcodes, `r14`, constant-index bit 5, instruction time and colour conversion of the vertex processor, the viewport rectangle of 3-D quads, the 16-bit frame-buffer formats and the texture colour lanes were measured on a device ([MBX Lite](mbx.md) section 17).
- The main ISR is mapped, but helper behavior, controller trigger mode,
  `0x39400004` (it reads 0 at every point of a frame job; it read 1 once at the end of a register walk), and the shared bus words remain unresolved; event `0x80` is raised by a write to `+0x834`, and `0x8000` is an enable-gated summary bit.
- The GLES query wrapper and first extension resolver are identified; complete
  EGL/public dispatch, all core GLES calls, advertised extensions and feature
  limits are not established.
- Pixel output was observed on a device for 2-D and 3-D test frames ([MBX Lite](mbx.md)); cache visibility, repeated-frame stability, display handoff and
  physical performance remain untested for this GPU implementation.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Findings refer to one exact image and explicit scatter map | Image length/hash above | observed | Decrypted OSOS image | Other revisions |
| Listed helpers executed with controlled inputs for selected cases | Identity/reset/mask/pairs/seed/parameter/context/FIFO routine entries above | executed | Cases in [validation](bringup-and-validation.md) | Untested branches and physical effects |
| Extension pointers and clock records are byte-checkable | Listed data anchors | observed | Exact ranges above | Runtime configuration |
| Packet semantics and full driver remain incomplete | Positive findings and explicit open questions above | scope statement | This routine set | Independent complete render job |
