# Chapter 12 — Experiments: what was done and why

<a id="experiments"></a>

The device experiments that produced the `D` findings of [chapter 17](17-finding-list.md): how they are run, the
families that measured the first-order behaviour, one row per open question GPU-Q01 to GPU-Q40 and its follow-ups, the
sub-cases that were not run and the status counts. Outcomes are in [chapter 13](13-evidence.md).

## 12.1 How the experiments are run

Each experiment is a test script: a small program that the unit runs from memory while a host reads the result over
USB; nothing survives a reset, so a result is read before
the next risky step.

- **One script per case.** A case is one frame (or a short fixed sequence of frames) with its own checkpoint
  marks. A case that stalls costs only itself: the poll for a status bit times out, the test script resets the core
  with the 16 reset cycles and reopens the clock gates (G-65), and the next case runs on a recovered core.
- **Hazardous cases one per command.** A case that writes a register the unit has not taken before, or that may
  exhaust the parameter memory, runs alone. After a hang of the unit the last checkpoint mark names the step; the
  unit is restarted and the next case runs.
- **Results as colour bytes and status values.** A vertex-program case writes its result into the colour output
  `o1` and the frame buffer is read back; a register case reads status, enable, occupancy and the words listed.
  Outputs are scaled so that 0.5 means 0 and the clamped range keeps distinct values per lane (G-118).
- **Controls first.** A calibration case (`o1 = c0`) fixes the byte order before any opcode is judged; a control
  frame precedes a variant frame wherever the question compares two forms.
- **Verdict per outcome.** Each case states what each outcome would mean (for example "0.25 = reads 0, a colour =
  stale content") so that the result is read in the terms of the question.
- **Three-D draws use a state-packet form.** The first round used form a (mask `0xb3` plus one stray zero word),
  the follow-ups use form b (mask `0xb3`, ten words) unless stated; form c is mask `0xf3` with eleven words
  (G-51, G-52).

Three questions are not device tests (rows in section 12.3): Q35 and Q36 are behaviours of OS code that a test script
cannot cause, and Q39 is answered by tracing code.

## 12.2 First-order families

These runs answered the questions that have no GPU-Q number; their outcomes are in
[chapter 13](13-evidence.md).

| family | purpose | status | findings | chapter |
|---|---|---|---|---|
| identity read | read the identity words through both encodings with the clock gates open and no reset | answered | G-06, G-07 | [3](03-cpu-memory-map.md) |
| reset cycles | run the 16 reset cycles of `0x111` and 0 with 500 us waits, `+0x85c` = `0x80`, and read the state before and after | answered | G-10, G-11 | [2](02-architecture.md) |
| register walk | read `+0x000..+0x8fc`, `+0xf00..+0xffc`, `+0x1000..+0x102c` (652 words) before and after the reset | answered | G-12 | [8](08-control-registers.md) |
| write-mask walk | write all ones and zero to 80 words of `+0x600..+0x6fc` and `+0x820..+0x864` and restore | answered | G-13 | [8](08-control-registers.md) |
| status ladder | the status after each step of one frame: new context, geometry done, render done | answered | G-18, G-56 | [7](07-events-and-waits.md) |
| MMU runs | enable the MMU, flush with four ranges (`5..5`, `0..0x1fff`, `0x100/0x1ff`, `0x100..0x100`), read control after each | answered (bits 16, 24 open) | G-31..G-33 | [8](08-control-registers.md) |
| parameter set-up | the six register pairs and the wait for `0x40` with a seed page and 31 pages | answered | G-34, G-35 | [4](04-fifos-and-memory-maps.md) |
| frame ladder | 13 frames of empty scene, 2-D fill and quads at 32 x 16 and 64 x 32 in three frame-buffer codes | answered | G-55, G-56, G-71..G-76 | [9](09-renderer.md) |
| first vertex programs | 99 programs (a pass-through position and a result in `o1`): 21 of 22 first programs matched the model; 29 further programs (`arl` forms, constant and register limits, 17 absent opcodes); 48 more (absent opcodes, `arl` lane and rounding, the constant file, temporaries, bank 3, encoding bits, precision) | answered; 96 of 99 completed, 3 stopped the vertex processor | G-102, G-103, G-56 | [6](06-opcode-reference.md) |
| single-case programs | 257 further programs, one case each: number format, the 8-bit colour rule, special values, bank 3, constants, unsent inputs, the `a0` range, the `arl` distances | answered | G-104..G-121 | [6](06-opcode-reference.md) |
| register stores | store eight values into `+0x12c` with three enable words; write `+0x804`, `+0x808`, `+0x80c`, `+0x834` alone and in sequence | answered | G-19..G-21, G-62 | [7](07-events-and-waits.md) |
| bus-word reads | read `0x39400000..`, `0x3d500400..` at nine points of a frame and store 0 and 1 | answered | G-24, G-25 | [3](03-cpu-memory-map.md) |

## 12.3 Questions GPU-Q01 to GPU-Q40

Status words are those of the sources: **answered**, **partly answered** (a residual open part is named and is in
[chapter 16](16-open-questions.md)), **open** (the test was run and did not decide), **not testable** (a test script
cannot ask it). The risk column is the hazard class of the case set: **vp** = a vertex-program frame, a stall costs
the case; risk 0, 1, 2 as in [chapter 15](15-device-findings.md), section 15.1 (0 no consequence, 1 frame completed but drew nothing or wrongly, 2 frame or render stalled, or unit froze).

| ID | question and what the case does | risk | status | findings | chapter |
|---|---|---|---|---|---|
| GPU-Q01 | effect of opcodes `0x00` and `0x15..0x1f`: programs of 12 codes with operands `s0 < s1` and `s0 > s1`; observe a lane pattern other than (1 1 1 1), a changed `a0` or `o0`, a constant, a neighbouring register and 101 GPU registers | vp | answered (an effect that depends on other operand values or write masks open) | G-103 | [6](06-opcode-reference.md) |
| GPU-Q02 | flow control and the range-word loop field: loop field 0, 1, 3 on an accumulating add (0.1, 0.2, 0.4 mean the stage body re-runs with temporaries kept) | vp | answered (whether `a0` is kept between passes and the largest field value open) | G-104 | [6](06-opcode-reference.md) |
| GPU-Q03 | the stop when `a0` is read one or two instructions after `arl`: distances 1 to 5, source temporary and constant, stage 2 and 9, unrelated instructions between, `a0` = 100 to 256, -100, -129 (a gray 0.3 = usable, 0.35 = wraps modulo 128, 0.15 = clamps, nothing = out of range or stalled) | 2 | partly answered (cause open; the limit lies in 191..195) | G-106..G-108, G-134 | [6](06-opcode-reference.md) |
| GPU-Q04 | `c[a0]` with `a0` = -1 (0.25 = reads 0, 0.45 = wraps to `c127`, no draw = the primitive is lost) | vp | answered | G-108 | [6](06-opcode-reference.md) |
| GPU-Q05 | registers `r14` and `r15` after a write (0.251 through the bias = reads 0) | vp | answered | G-110 | [6](06-opcode-reference.md) |
| GPU-Q06 | word 1 bit 13 as bit 5 of the constant index; a constant never written; a written constant across frames | vp | answered | G-109, G-112 | [5](05-instruction-encoding.md) |
| GPU-Q07 | what source bank 3 names, with constant base, `c0` and stage varied | vp | answered | G-111 | [5](05-instruction-encoding.md) |
| GPU-Q08 | range-word bits 31:24: eight values, constants `c53` and `c100` with values 0, 3, 6 | vp | partly answered (no effect found; function unknown) | G-112 | [5](05-instruction-encoding.md) |
| GPU-Q09 | an input the CPU did not send, a three-word input, outputs `o2..o5` written with fog bits set and clear | vp | partly answered (fog factors other than 1, `o4` with unit 1 and clip distances in `o5` not exercised) | G-113, G-91 | [5](05-instruction-encoding.md) |
| GPU-Q10 | special values per opcode: `rcp`, `rsq`, `lg2`, `exp`, `ex2`, `log`, `frc`, `lit`, `slt`, `sge`, `min`, `max`, `mul`, `add` with zero, negative, infinite and nan operands | vp | partly answered (`0 x inf` gives a nan; `inf - inf` open) | G-115, G-116, G-135 | [6](06-opcode-reference.md) |
| GPU-Q11 | mantissa width of the sum, fused multiply-add, exponent range, rounding of the add, denormals | vp | partly answered (denormal operands of `add` and `mul` read as 0 in cases that contradict the first reading; which operand forms open) | G-114, G-136 | [5](05-instruction-encoding.md) |
| GPU-Q12 | colour output to 8 bits: 256 x 2 values k/255 and (k+0.5)/255 | vp | answered | G-118 | [5](05-instruction-encoding.md) |
| GPU-Q13 | instruction timing and capacity: N dependent or independent adds (8 to 250), one to 24 quads per frame, slot limit | vp | partly answered (multi-quad stall and most instructions in a stage open; the long-chain colour is a constant factor of about 3, cause open) | G-68, G-109, G-121, G-137 | [6](06-opcode-reference.md) |
| GPU-Q14 | clip-to-pixel mapping: three half-sizes, off-centre quads, viewport scales on 32 x 16 and 64 x 32 with both tile plans, three state-packet forms | 1 | answered | G-51..G-53 | [9](09-renderer.md) |
| GPU-Q15 | texture blue channel: 2-D quad, 5 textures x 4 sweeps of 64 texels | 1 | answered for blue (texel alpha and the environment nibbles open) | G-87..G-89 | [9](09-renderer.md) |
| GPU-Q16 | depth buffer: registers `+0x674`, `+0x6dc`, `+0x610` and `+0x85c` bit 19, depth functions in both draw orders, depth words read back | 2 | partly answered (the test works inside one frame with `+0x6dc`; format, other functions and any memory buffer open) | G-84, G-138, G-139 | [9](09-renderer.md) |
| GPU-Q17 | blending, alpha test, logic op, colour write: blend factor codes 0..7 x 0..7 at alpha 0.25 and 0.75, alpha function x alpha, logic ops 0..15, colour write off | 1 | partly answered (alpha test answered; blend, logic op, partial mask open; the three-quad frames stalled) | G-82, G-83, G-141 | [9](09-renderer.md) |
| GPU-Q18 | target sizes and tile counts: 16 x 16 to 200 x 120 with both tile plans | 1 | answered (larger targets not run) | G-73, G-74 | [9](09-renderer.md) |
| GPU-Q19 | texture formats, filters, mipmaps, wrap, two units | 1 | partly answered (trilinear, PVRTC decode, combiner open) | G-90 | [9](09-renderer.md) |
| GPU-Q20 | 16-bit frame-buffer formats `0x01` and `0x13`: fills and a quad | 1 | answered | G-72 | [9](09-renderer.md) |
| GPU-Q21 | anti-aliasing: four register variants (off, doubled size words with AA bits, a 2x target, AA control only) | 2 | open | G-85 | [9](09-renderer.md) |
| GPU-Q22 | status bits: which events appear, with enable `0x8775`, `0xffff`, 0, after each stage, context store and load | 2 | answered (no hardware source found for `0x1`, `0x2`, `0x200`, `0x8000`; `0x20` has one, GPU-Q25) | G-18..G-21 | [7](07-events-and-waits.md) |
| GPU-Q23 | the blocks at `0x39400000` and `0x3d500400`: reads at idle, after reset, mid-frame, after a store; writes of 0 and 1 | 2 | answered as to behaviour (identities not named) | G-24, G-25 | [3](03-cpu-memory-map.md) |
| GPU-Q24 | MMU control: bit 24 after each flush form and a remap test (entry changed, with and without each flush form, MMU off and on) | 2 | partly answered (bits 16 and 24 and entry flags open) | G-31..G-33 | [4](04-fifos-and-memory-maps.md) |
| GPU-Q25 | parameter-memory exhaustion: 7 and 3 pages with 160 quads, growth to 31 pages and `+0x804` = 1 | 2 | partly answered (`0x20` raised by paced scenes at 3 and 5 pages and the core stops taking the stream; no completing scene exhausted the memory; the acknowledge and restart not run) | G-66, G-142 | [4](04-fifos-and-memory-maps.md) |
| GPU-Q26 | the 3.25 ms geometry-done wait: 102 repeated frames of one program | 0 | answered (did not repeat; the cause is not explained) | G-68 | [7](07-events-and-waits.md) |
| GPU-Q27 | which program residency a 2-D draw needs: nothing, slots 101..104, 0..3, 2..5, 120..123, stage 2 only, erased, empty scene | 1 | answered | G-76 | [9](09-renderer.md) |
| GPU-Q28 | interrupt 53: the VIC raw bit around a frame with enable `0x8775` and 0 (the line only; no handler is installed) | 2 | partly answered (the line with enable words `0x8775` and 0; the role of enable bit 15 and the handler path open) | G-16, G-143 | [7](07-events-and-waits.md) |
| GPU-Q29 | context store and load with two slots: render in slot 0, store, render in slot 1, load, render slot 0 | 2 | partly answered (vertex-state restore not shown) | G-28, G-29 | [4](04-fifos-and-memory-maps.md) |
| GPU-Q30 | perspective divide and clipping: w = 1, 2, 0.5, -1, 0, z beyond near and far, vertices outside +-1, `o5` with each of the six plane-enable bits | 1 | partly answered (`o4`, `o6`, `o7` are not read by any plane bit; which source bits 21..25 read open) | G-80, G-81, G-140 | [9](09-renderer.md) |
| GPU-Q31 | primitive types: headers 4, 5, 7 with 3, 4, 6 vertices, lines (6) and points (`e`) | 1 | answered | G-79 | [9](09-renderer.md) |
| GPU-Q32 | state word 0, state word 1 and header payload: every bit flipped alone, only changes listed | 1 | answered (what bits 3 and 5 of word 0 do open) | G-78 | [9](09-renderer.md) |
| GPU-Q33 | recovery after a stalled vertex processor: none, acknowledge, `+0x85c` = `0x80`, one reset pulse, 16 cycles, full replay | 2 | answered (the smallest count between 2 and 15 not run) | G-65 | [2](02-architecture.md) |
| GPU-Q34 | the three clock gates closed for 0, 1 ms, 10 ms, 1 s then reopened, with and without a replay of reset, MMU and set-up | 2 | answered | G-05 | [2](02-architecture.md) |
| GPU-Q35 | the power states other than 0, 1 and 3 and any idle timer: set by the OS display manager through its own state machine | - | not testable (a test script can only open and close the gates, which Q34 does) | G-59 | [10](10-os-driver.md) |
| GPU-Q36 | what an OS wait without a limit does when the core never answers: OS code (the 0.5 s waits and the panic); the hardware side is measured by Q03 and Q33 | - | not testable | G-60 | [10](10-os-driver.md) |
| GPU-Q37 | window B: the seven-word tail instead of or after the end word, and six `0x70000000` words alone | 2 | answered as to effect (`0x400`, the scene does not end); the OS producer is open | G-42, G-43 | [4](04-fifos-and-memory-maps.md) |
| GPU-Q38 | a CPU store to the status register: values 1, 2, `0x20`, `0x80`, `0x200`, `0x400`, `0x8000`, `0xffff` with enable 1, 0, `0x8775` | 2 | answered | G-20, G-21 | [7](07-events-and-waits.md) |
| GPU-Q39 | the producers of flush-thread types 4, 5, 6 and 9 and of `state+0x8c` and `+0x154`: code tracing | - | not testable (open) | G-58 | [10](10-os-driver.md) |
| GPU-Q40 | registers `+0x804`, `+0x808`, `+0x80c`, `+0x834`: one per script, then all four, snapshot of `+0x800..+0x864` and a frame afterwards | 2 | partly answered (visible effects known; internal effect open) | G-19, G-62 | [8](08-control-registers.md) |

## 12.4 Follow-up cases (letter-suffixed)

A follow-up repeats or refines a question after the first outcomes were analysed. Every new 3-D draw uses
state-packet form b; the control frame comes first in each script.

| ID | what it does | risk | status | findings | chapter |
|---|---|---|---|---|---|
| Q03b | `a0` = 129, 140, 160, 180, 199 with `o1 = c[a0]` (0.35 = wraps, 0.15 = clamps; the first value that reads nothing brackets the limit); `arl` distance 2 in stage 9 with a temporary and then a constant source, distance 1 in stage 9 for both sources (one command each) | 2 | partly answered (stall confirmed in stage 9 at distance 1 and 2; limit narrowed by Q03c) | G-107, G-108 | [6](06-opcode-reference.md) |
| Q10b | `slt` of 1e30 against inf, -inf, nan, -nan and swapped (0.625 = true, 0.5 = false); `lit` with x <= 0 (z lane 0.5 = y^w not evaluated) | vp | answered (nan from arithmetic: Q10c) | G-115, G-116 | [6](06-opcode-reference.md) |
| Q11b | denormals through `lg2`, `frc`, `add`; add rounding of (1 + m 2^-23) + e (pattern of four lanes tells nearest-even, truncation or round-half-up) | vp | answered for `lg2` and the add result; the reading of a denormal add operand is contradicted by Q11c | G-114 | [5](05-instruction-encoding.md) |
| Q13b | 8 adds with 1, 2, 3, 4, 6, 8, 12 quads per frame, then 64-frame repeats with 1, 125 and 250 adds (time per instruction = slope of the geometry-done sums) | vp | partly answered | G-68, G-121 | [6](06-opcode-reference.md) |
| Q15b | an ARGB8888 texture, texture word 0 bits 8:5 = 0..15 and the environment word with each nibble 0 and f, seed word `0xd6887610`, 0 and `0xffffffff`; which texel component each result byte follows | 1 | partly answered | G-88, G-89 | [9](09-renderer.md) |
| Q16b | one depth register per script (`+0x6dc` = `0x3f800001`, `+0x674`, `+0x85c` bit 19, `+0x610` in three value forms), depth off then LESS in both draw orders (one command each) | 2 | open (the two-quad frames stalled; Q16c repeats it with one primitive per frame) | G-84 | [9](09-renderer.md) |
| Q17b | Q17 again on a 64 x 32 target with the two quads overlapping over about 13 x 10 pixels: blend factor pairs, alpha function x alpha, logic ops 0..15, colour write off | 1 | partly answered | G-82, G-83 | [9](09-renderer.md) |
| Q21b | anti-aliasing variants on 32 x 16 and 64 x 32 (aa0 off, aa3 control word only, aa1 doubled size words with AA bits, aa2 2x target with AA bits; one command each); more distinct values on an edge than aa0 = coverage blending | 2 | open | G-85 | [9](09-renderer.md) |
| Q25b | graded exhaustion: 160 quads at 31 pages (control), 8, 16, 32 quads at 3 pages, 160 quads at 7 pages with FIFO writes paced by the occupancy field, 160 quads at 5 and 6 pages (one command each) | 2 | partly answered (6 pages unpaced and paced 3 and 5 pages are Q25d; 16 and 32 quads not run) | G-66, G-26 | [4](04-fifos-and-memory-maps.md) |
| Q30b | `o5` = -1 with no enable bit and one negative lane at a time; per plane k = 0..5 (enable bit 20 + k) a positive control, each lane negative alone, all negative | 1 | partly answered | G-81 | [9](09-renderer.md) |
| Q31b | control quad, headers 4, 5, 7 with 3 and 4 vertices, lines with 2 and 4, points with 1 and 4 vertices, all inside the target | 1 | answered | G-79 | [9](09-renderer.md) |
| Q32b | state word 0 bits 19..23, one bit per script after a baseline frame | 1 | answered | G-78 | [9](09-renderer.md) |
| Q03c | `a0` = 185, 190 and 195 with `o1 = c[a0]`, one script each (0.35 = wraps to `c57`, `c62`, `c67`; 0.15 = clamps; all zero = nothing read) | vp | partly answered (limit in 191..195) | G-134 | [6](06-opcode-reference.md) |
| Q10c | `mul` of (0, -0, 0, inf) by (inf, inf, -inf, 0), the product compared by `slt` with +inf, with the product and with -inf (three scripts, 0.625 = true, 0.5 = false; per lane: 0 gives true, false, true, a positive nan false, true, true, a negative nan or -inf true, false, false, +inf false, false, true) | vp | partly answered (`inf - inf` and the sign of the negative cases open) | G-135 | [6](06-opcode-reference.md) |
| Q11c | a denormal constant (1e-40 to 1.1e-38) times 2^100, then `lg2`; two denormal operands (6e-39 to 1.1754942e-38) added with a normal sum, then `lg2` (`lg2 / 512 + 0.5` per lane; 0.436 and 0.255 expected if operands are used as themselves; 0 = the result was 0) | vp | partly answered (the operand form that reads as 0 not separated) | G-136 | [5](05-instruction-encoding.md) |
| Q13c | 16, 32, 63, 64, 100 and 125 dependent adds of 0.002 into a temporary no instruction had written, then `o1 = r4 x scale + 0.125` with scale 0.25 and 1.0, one quad per frame (the output excess over the bias against the exact chain: 1 = exact, 2 = every add counted twice) | vp | partly answered (constant factor about 3; cause open) | G-137 | [5](05-instruction-encoding.md) |
| Q16c | one primitive per frame (A at z 0.3, B at z 0.7, depth write on, function LESS = 1 and GREATER = 4) with `+0x674`, `+0x6dc` = `0x3f800001`, `+0x85c` bit 19 and `+0x610` in three forms written alone, depth words read back, both draw orders; then two quads per frame with a mask-1 packet and marker 0 between them (7 single-primitive scripts of 6 frames, the control 10, and 7 two-quad scripts of 4 frames) | 2 | partly answered | G-138, G-139 | [9](09-renderer.md) |
| Q17c | three quads in a 64 x 32 frame, a mask-1 or full packet before the middle quad changing the blend factors 0..7 x 0..7, the logic op or colour write; a reference frame of three quads with no change first (20 scripts) | 1 | open (the reference frame did not complete) | G-141 | [9](09-renderer.md) |
| Q25c | two to eight quads in one frame at 31 pages with nothing, marker 0, a mask-1 packet or a full packet between the quads; only the form with nothing between two quads was run (twice) | 2 | open (the frame did not complete) | G-141 | [4](04-fifos-and-memory-maps.md) |
| Q25d | 160 quads at 5 and 3 pages with the FIFO occupancy polled to 0 before each quad, and at 6 pages unpaced (marker 0 between the quads; the forms with a mask-1 packet between were not run) | 2 | partly answered (`0x20` at 67 and 134 quads; acknowledge and restart not run) | G-142 | [4](04-fifos-and-memory-maps.md) |
| Q30c | outputs `o4`..`o8` written with +1 in all lanes, one lane -1 at a time and all lanes -1, each with enable bit 20..25 and with none (the control script has no per-lane frames) | 1 | partly answered | G-140 | [9](09-renderer.md) |

## 12.5 Sub-cases that were built and not run, and limits of the sets

| sub-case or limit | reason it stands out | related question |
|---|---|---|
| 16 and 32 quads at 3 pages; 160 quads with a mask-1 packet between the quads at 3, 5 and 6 pages; the acknowledge of `0x20`, a growth buffer and the restart | the freeze is explained by the capacity of 33.5 quads per page (Q25d); what releases the core after `0x20` was not run | GPU-Q25 |
| reset cycle counts 2 to 15 | only 1 and 16 were run | GPU-Q33 |
| targets above 200 x 120 | the tile list is the first suspect for a limit | GPU-Q18 |
| closures of the clock gates longer than 1 s | only closures up to 1 s were run | GPU-Q34 |
| a textured primitive on the 3-D path; fog, lighting, polygon offset | not run | GPU-Q19, GPU-Q15 |
| an installed interrupt handler for each enable word; the line read with enable `0x8775`, `0x0775`, `0x8054` and `0x0054` (Q28b) | the line was read at the interrupt controller only with `0x8775` and 0; a driver's handler ran with `0x8775` (G-143); whether bit 15 gates the line is not separated | GPU-Q28 |

## 12.6 Status counts

| status | questions (Q01..Q40) | follow-up rows |
|---|---:|---:|
| answered (including those answered as to behaviour or effect with the producer or identity open: Q23, Q37) | 21 | 4 |
| partly answered | 15 | 13 |
| open | 1 | 4 |
| not testable from a test script | 3 | 0 |
| total | 40 | 21 |
