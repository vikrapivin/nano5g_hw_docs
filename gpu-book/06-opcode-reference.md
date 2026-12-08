# Chapter 6 — VGP Lite opcode reference

<a id="opcode-reference"></a>

One entry for each of the 32 values of the opcode field `w0[4:0]`, in opcode order; the encoding, the summary table, the
number format and the register files are in [chapter 5](05-instruction-encoding.md).

## 6.1 Conventions

- `d` is the destination (`o<n>` or `r<n>`, optional write mask); `s0`, `s1`, `s2` are the sources, each with bank,
  index, swizzle and negate bit ([chapter 5](05-instruction-encoding.md)); `.k` is a lane.
- The operation is computed per lane after each source's swizzle and negation. The result is stored in the lanes of the
  write mask; unselected lanes keep their value.
- **Scalar rule.** `rcp`, `rsq`, `ex2`, `lg2`, `exp` and `log` read the **w** lane of the swizzled source: a source
  written `c3.x` (swizzle `xxxx`) supplies x; an identity swizzle supplies w (device, G-105). `rcp`, `rsq`, `ex2` and
  `lg2` write the one result to all four lanes; `exp` and `log` write a four-component result; `dp3` and `dp4` write
  their one result to all four lanes. `arl` reads lane x of the swizzled source, not w.
- The negate bits 5, 6 and 7 of word 0 apply to sources 0, 1 and 2 after the swizzle.
- The names `slt`, `exp`, `log`, `frc` and `lg2` are names for measured behaviour, since those codes do not occur in the
  built-in programs. Values without a measured behaviour are written `(no write)`; they have no known mnemonic.
- Example encodings are `w0 w1`, both hexadecimal.
- A device program is `mov o0, v0` followed by the listed instructions, drawn as one quad (clip-space corners +-0.75,
  z 0.5) on a 32 x 16 target; the colour read back from the frame buffer is compared with the model. Colours are the
  stored 8-bit values over 255 (0.6 stores as 0.596, 0.8 as 0.796; the rule is in chapter 5 section 5.8). A zero is
  made visible by the bias form `0.5 x + 0.25`: a drawn zero reads 0.251, a lost primitive 0 (G-110, G-118).
- Standard constants of the device programs: `c0` = (0.2, 0.4, 0.6, 0.8), `c1` = (0.5, 0.25, 0.75, 1.0), `c2` = (0.1, 0.3,
  0.05, 0.6), `c3` = (4, 0.25, 1, 2), `c4` = (-0.5, -1, -2, -3), `c6` = (0.5, 0.5, 0.5, 0.5), `c8` = (0.75, 0.5, 0, 2),
  `c9` = (1.5, 3, 0.25, 0.125), `c10` = (1.25, 2.5, -0.25, 3.75), `c11` = 0.25, `c12` = 0.125, `c7` = (3, 0, 0, 0).
- **Status** is **confirmed** (used by the built-in programs and measured on the unit in the forms listed), **tested** (measured
  on the unit only, in the listed forms and operand sets; others are open) or **open** (no effect observed; an effect
  that depends on other operand values or masks is not excluded).
- **OS use** gives the count among the 468 built-in instructions of the 54 built-in programs (observed, G-96).

## 6.2 Opcodes

### 0x00 (no write)

- Syntax: `op00 d, s0, s1, s2` (no mnemonic is known).
- Sources read: encoded with three sources in every test; no operand value changed any result, so which fields the
  instruction reads cannot be observed.
- Operation: no result. With a destination in the output bank (`o1`, preset 0.502) and with a destination in the
  temporary bank (`r4`, preset 0.502) the destination kept its preset in all four lanes. The vertex was drawn at the
  same place with the same colour as without the instruction (device, G-103).
- Write mask: nothing is written; only the mask `xyzw` was tried.
- Special cases: no effect besides the missing write was found (GPU-Q01), with `s0` = (0.2, 0.4, 0.6, 0.8), `s1` = (0.5,
  0.25, 0.75, 1), `s2` = (0.1, 0.3, 0.05, 0.6) unless stated. (1) Flow: `o1` = c6, the opcode, then `o1` = c0 gave c0, so
  it neither ended the program nor skipped instructions. (2) Destination `o0`: the quad was drawn at the same place with
  the same colour. (3) Address register: with `a0` = 1, sources (5, 5, 5, 5) and a read `c[a0+20]` three instructions
  later, `a0` was unchanged (`c21` read, not `c25`). (4) Skip and condition: `o1` preset 0.25, the opcode with `s0 < s1`
  true and with `s0 > s1`, then four instructions that each set one lane of `o1` to 1: all four lanes were 1 both times,
  so nothing was skipped or gated. (5) Constant store: destination `r13`, then `c13` read: unchanged (0.3, 0.3, 0.3, 1).
  (6) Multi-register write: `r4`..`r7` preset 0.5, the opcode with destination `r4`, then `r5` read: unchanged. A
  snapshot of 101 GPU registers (status, event, control, state, test) after every frame had the same values in all 101
  programs, so no counter, trace or other register changed either. Each test used one operand set; an effect that
  depends on other operand values, on write masks other than `xyzw` or on an earlier instruction's state is not excluded
  (device, G-103).
- Precision: not applicable.
- Device results: the first run of the 17 absent opcodes (`mov o1, c6`; `mov r2, c1`; `mov r3, c2`; `op o1, c0, r2, r3`)
  left `o1` at 0.502 in every lane; 2 programs completed with the destination unchanged (G-103).
- OS use: 0.
- Example: `op00 o1, c0, r2, r3` = `e4e4e400 07e90320`.
- Status: open (no effect found).
- Evidence: G-96, G-103; GPU-Q01.

### 0x01 mov

- Syntax: `mov d, s0`.
- Sources read: `s0` only. The built-in programs encode the `s1` and `s2` fields as swizzle `0xe4`, index 0, bank 0 and never read
  them (observed, G-94).
- Operation: `d.k = s0.k` for each lane k after the swizzle and negation of `s0`.
- Write mask: per lane; only lanes in the mask are stored (`mov o1.xz, c0` left y and w at the preset).
- Special cases: none. Values above 1 and below 0 are kept in temporaries; an output colour is clamped to [0, 1] when it
  is stored (device, G-118).
- Precision: exact copy.
- Device results: `mov o1, c0` = 0.200 0.400 0.596 0.796; `.wzyx` = 0.796 0.596 0.400 0.200; `c0.y` = 0.400 in every lane;
  `mov o1, c1` then `mov o1.xz, c0` = 0.200 0.251 0.596 1.000; through `r7` the same as direct; `r13` holds a value
  (0.200 0.400 0.596 0.796); constant `c127` = 0.451 0.545 0.647 0.749; constant base `0x10` read `c16`; a program in
  slots 200 and 201 gave `c2` (0.098 0.298 0.051 0.596); with word 0 bit 7 set a `mov` is unchanged (G-102, G-109,
  G-110, G-112).
- OS use: 62 (37 to an output, 25 to a temporary, 12 with a write mask, 31 with a swizzle, 4 `a0`-relative).
- Example: `mov o1, c0` = `e4e4e401 07c10000`.
- Status: confirmed.
- Evidence: G-94, G-96, G-102, G-109, G-110, G-112.

### 0x02 add

- Syntax: `add d, s0, s1`.
- Sources read: `s0`, `s1`.
- Operation: `d.k = s0.k + s1.k`. A subtraction is an `add` with bit 5 or bit 6 of word 0 set (`-s0` or `-s1`).
- Write mask: per lane.
- Special cases: overflow gives infinity; `inf + (-inf)` gives a value whose colour is 255 (nan or infinity); `inf + 1`
  and `1e38 + 1e38` also give colour 255; `-0 + 0` gives zero (0.5 in the scaled read); results below 2^-126 are zero,
  also when one operand is a denormal.
- Precision: the sum is rounded to nearest, ties to even; a denormal result
  reads 0; two denormal operands with a normal sum also gave 0 (chapter 5 section 5.8; device, G-114, G-115, G-136).
- Device results: plain `add o1, c0, r2` (`r2` = `c2`) = 0.298 0.698 0.647 1.000; `add o1, c1, -r2` and `add o1, -r2, c1`
  = 0.400 0.000 0.698 0.400; both negation bits work (G-102). A dependent chain of `add r4, r4, c` was timed at about
  0.108 us per instruction ([chapter 5](05-instruction-encoding.md), section 5.9; G-68). The colour of the 125- and
  250-add chains was 255 where the exact sum is 0.5; chains of 16 to 125 adds into an unwritten temporary gave a constant 3 times the exact excess (open, GPU-Q13; G-121, G-137).
- OS use: 54 (27 with a negated source: 18 with `-s0`, 9 with `-s1`; 16 to an output, 38 to a temporary, 6
  `a0`-relative): fog `end - z`, point-sprite offsets.
- Example: `add o1, c0, r2` = `e4e4e402 07c90020`.
- Status: confirmed.
- Evidence: G-68, G-96, G-102, G-114, G-115, G-121.

### 0x03 mad

- Syntax: `mad d, s0, s1, s2`.
- Sources read: `s0`, `s1`, `s2` (the only three-source opcode in the built-in programs).
- Operation: `d.k = s0.k * s1.k + s2.k`. Bit 7 of word 0 negates `s2` (`c0 * c1 + c2` became `c0 * c1 - c2`).
- Write mask: per lane.
- Special cases: none beyond the single-precision rules.
- Precision: not fused. The product is rounded to a single, to nearest, before `s2` is added: `(1 + e)(1 - e) - 1` with
  e = 2^-13..2^-23 read 0 (device, G-114).
- Device results: `mad o1, c0, r2, r1` (`r2` = `c1`, `r1` = `c2`) = 0.200 0.400 0.502 1.000; with bit 7 set 0.000 0.000
  0.400 0.200 (`c0 * c1 - c2`; without it 0.2 0.4 0.5 1.0) (G-102, G-112).
- OS use: 25 (all to temporaries, 11 `a0`-relative, 8 with a swizzle; bit 7 clear in all): light accumulation
  `r2 += factor * colour`.
- Example: `mad o1, c0, r2, r3` = `e4e4e403 07e90320`.
- Status: confirmed.
- Evidence: G-96, G-102, G-112, G-114.

### 0x04 mul

- Syntax: `mul d, s0, s1`.
- Sources read: `s0`, `s1`.
- Operation: `d.k = s0.k * s1.k`.
- Write mask: per lane.
- Special cases: `0 x inf` and `inf x 0` give a positive nan and `-0 x inf` and `0 x -inf` a negative nan or -inf (device, G-135; colour 255), not 0; `nan x 1` and `1e30 x 1e30` also
  give colour 255; overflow gives infinity (`2^100 x 2^100`, `2^70 x 2^70`); `2^-100 x 2^-100` gives 0 and `2^100 x
  2^-100` gives 1.
- Precision: single, rounded to nearest (G-114); a denormal constant times 2^100 gave 0 (G-136).
- Device results: `mul o1, c0, r2` (`r2` = `c1`) = 0.098 0.098 0.451 0.796; one constant read with two swizzles in one
  instruction, `mul o1, c0, c0.wzyx` = 0.161 0.239 0.239 0.161 (G-102, G-94).
- OS use: 102 (11 to an output, 91 to a temporary, 15 `a0`-relative, 48 with a swizzle, 2 with a write mask): colour
  scale `c84.y`, light products.
- Example: `mul o1, c0, r2` = `e4e4e404 07c90020`.
- Status: confirmed.
- Evidence: G-94, G-96, G-102, G-114, G-115.

### 0x05 rcp

- Syntax: `rcp d, s0`.
- Sources read: `s0`; only its **w** lane after the swizzle (scalar rule).
- Operation: `t = 1 / s0.w`; every lane of the result is `t`. `rcp r5, v3.w` is the projective texture divide in the
  built-in programs.
- Write mask: per lane on the replicated result (the mask selects which lanes receive `t`).
- Special cases: `rcp(+0)` = +inf and `rcp(-0)` = -inf (the sign of a zero is kept); `rcp(inf)` = `rcp(-inf)` = 0;
  `rcp` of a negative value is 1/w (`rcp(-1)` = -1); `rcp(1e30)` is about 0; `rcp(1e-30)` = 1e30 (4 or more in the
  scaled read); `rcp(-1e-30)` is -4 or less; `rcp(0.5)` = 2; a nan input gives colour 255; a denormal input (1e-40)
  gave 4 or more (infinity or a large value; a flush of the input was not separated; device, G-115).
- Precision: within one output step at `rcp(3) * 3 - 1` (G-119).
- Device results: `rcp` of `c3.x` (swizzle `xxxx`, value 4) = 0.251 in every lane; `rcp r, c3` with the identity swizzle
  read w = 2 and gave 0.502 in every lane (the model had predicted the x lane, 0.25); `rcp` of w = 2 scaled by 0.25 =
  0.125 (G-102, G-105).
- OS use: 12 (all to temporaries; 4 with a swizzle).
- Example: `rcp r1, c3.x` = `e4e40005 47c10003`.
- Status: confirmed.
- Evidence: G-96, G-102, G-105, G-115, G-119.

### 0x06 rsq

- Syntax: `rsq d, s0`.
- Sources read: `s0`; only its **w** lane after the swizzle.
- Operation: `t = 1 / sqrt(s0.w)`; every lane receives `t`. The built-in programs apply it to `dp3 r, n, n` (a non-negative
  value) before a normalising `mul`.
- Write mask: per lane on the replicated result.
- Special cases: the absolute value is used: `rsq(-1)` = 1 and `rsq(-1e-30)` = 1e15 (4 or more in the scaled read);
  `rsq(+0)` and `rsq(-0)` = +inf; `rsq(inf)` and `rsq(-inf)` = 0; `rsq(1e30)` is about 0; `rsq(1e-30)` and
  `rsq(1e-40)` are 4 or more; `rsq(0.5)` = 1.414; a nan input gives colour 255 (device, G-115).
- Precision: `rsq(2)^2 * 2 - 1` within one output step (G-119).
- Device results: `rsq(4)` through `rsq r1, c3.x` = 0.502 (0.5) in every lane (G-102).
- OS use: 18 (all to temporaries).
- Example: `rsq r1, c3.x` = `e4e40006 47c10003`.
- Status: confirmed.
- Evidence: G-96, G-102, G-115, G-119.

### 0x07 dp3

- Syntax: `dp3 d, s0, s1`.
- Sources read: `s0`, `s1`; lanes x, y, z after the swizzle (w is not read).
- Operation: `t = s0.x*s1.x + s0.y*s1.y + s0.z*s1.z`; every lane receives `t`.
- Write mask: per lane on the replicated result (`dp3 r6.x, r1, c[a0+0x1c]` writes one lane).
- Special cases: none known.
- Precision: single; the products are rounded as in `mul`.
- Device results: (0.1, 0.2, 0.3, 0.4) . (0.1, 0.3, 0.05, 0.6) = 0.086 in every lane (0.085 without the w product; with
  it 0.325, which is the `dp4` result) (G-102).
- OS use: 46 (4 with `-s0`, 13 `a0`-relative, 14 with a write mask; all to temporaries): normal matrix rows, N.L, N.H.
- Example: `dp3 o1, r1, c2` = `e4e4e407 07c60021`.
- Status: confirmed.
- Evidence: G-96, G-102.

### 0x08 dp4

- Syntax: `dp4 d, s0, s1`.
- Sources read: `s0`, `s1`; all four lanes.
- Operation: `t = s0.x*s1.x + s0.y*s1.y + s0.z*s1.z + s0.w*s1.w`; every lane receives `t`.
- Write mask: per lane; every built-in `dp4` writes one lane (`dp4 r3.x, v0, c0`); four of them make a matrix transform.
- Special cases: none known.
- Precision: single.
- Device results: 0.325 in every lane for the operands of `dp3` (G-102).
- OS use: 87 (all with a write mask; 29 to an output, 58 to a temporary): position transforms, clip distances.
- Example: `dp4 o1, r1, c2` = `e4e4e408 07c60021`.
- Status: confirmed.
- Evidence: G-94, G-96, G-102.

### 0x09 min

- Syntax: `min d, s0, s1`.
- Sources read: `s0`, `s1`.
- Operation: `d.k = min(s0.k, s1.k)`.
- Write mask: per lane.
- Special cases: operands are ordered as sign-magnitude numbers (chapter 5 section 5.8): `min(nan, 1)` = `min(1, nan)` =
  1, `min(inf, 1)` = 1, `min(-inf, -inf)` = -inf; with (inf, -inf, 0, -0) against (inf, inf, -0, 0) the result is inf,
  -inf, zero, zero (device, G-116).
- Precision: exact selection of one operand.
- Device results: `min o1, c0, r2` (`r2` = `c1`) = 0.200 0.251 0.596 0.796 (G-102).
- OS use: 8 (point size upper clamp; all to temporaries, 8 with a swizzle).
- Example: `min o1, c0, r2` = `e4e4e409 07c90020`.
- Status: confirmed.
- Evidence: G-96, G-102, G-116.

### 0x0a max

- Syntax: `max d, s0, s1`.
- Sources read: `s0`, `s1`.
- Operation: `d.k = max(s0.k, s1.k)`. `max r9, r0.z, -r0.z` is the absolute value.
- Write mask: per lane.
- Special cases: `max(nan, 1)` = `max(1, nan)` = nan (colour 255), `max(inf, 1)` = inf, `max(-inf, -inf)` = -inf; with
  (inf, -inf, 0, -0) against (inf, inf, -0, 0) the result is inf, inf, zero, zero (device, G-116).
- Precision: exact selection of one operand.
- Device results: `max o1, c0, r2` = 0.502 0.400 0.749 1.000 (G-102).
- OS use: 20 (2 with `-s1`; all to temporaries): minimum point size, absolute z for fog.
- Example: `max o1, c0, r2` = `e4e4e40a 07c90020`.
- Status: confirmed.
- Evidence: G-96, G-102, G-116.

### 0x0b slt

- Syntax: `slt d, s0, s1`.
- Sources read: `s0`, `s1`.
- Operation: `d.k = 1.0` if `s0.k < s1.k`, else `0.0`. Equal lanes give 0, so swapping the operands does not complement
  the result on equal lanes: lanes that differ invert, equal lanes stay 0 (device, G-117).
- Write mask: per lane.
- Special cases: the order is that of `min` and `max`: `nan < 1` is 0, `1 < nan` is 1, `inf < inf` is 0, `-inf < inf`
  is 1, `0 < -0` is 0, `-0 < 0` is 1. Further sets: (nan, 1, inf, -inf) < (1, nan, 1, -inf) = 0, 1, 0, 0; (inf, -inf, 0,
  -0) < (inf, inf, -0, 0) = 0, 1, 0, 1; `1e30` < (inf, -inf, nan, -nan) = 1, 0, 1, 0; (inf, -inf, nan, -nan) < `1e30` =
  0, 1, 0, 1; (inf, nan, nan, -nan) < (nan, inf, nan, nan) = 1, 0, 0, 1. A nan is told apart from an infinity of the
  same sign; `sge` is the exact complement of `slt` (device, G-116).
- Precision: exact comparison.
- Device results: (0.2, 0.2, 0.6, 0.6) < (0.2, 0.4, 0.6, 0.8) = 0 1 0 1; (0.5, 0.25, 0.75, 1) < (0.2, 0.4, 0.6, 0.8) =
  0 1 0 0; (0.2, 0.4, 0.6, 0.8) < (0.5, 0.25, 0.75, 1) = 1 0 1 1. The first run used the form in which the
  absent opcodes were first executed, `slt o1, c0, r2, r3` with three source operands encoded (`slt` reads only `s0` =
  (0.2, 0.4, 0.6, 0.8) and `s1` = (0.5, 0.25, 0.75, 1)); its result 1.000 0.000 1.000 1.000 is the last result above
  (G-117).
- OS use: 0.
- Example: `slt o1, c0.xxzz, c0` = `e4e4a00b 07c50000`.
- Status: tested.
- Evidence: G-116, G-117.

### 0x0c sge

- Syntax: `sge d, s0, s1`.
- Sources read: `s0`, `s1`.
- Operation: `d.k = 1.0` if `s0.k >= s1.k`, else `0.0`. The built-in programs use it as an on/off factor for the spot cut-off
  test.
- Write mask: per lane.
- Special cases: equal lanes give 1 (`inf >= inf`, `0 >= -0`); `nan >= 1` is 1, `1 >= nan` is 0, `-inf >= inf` is 0,
  `-0 >= 0` is 0; (nan, 1, inf, -inf) >= (1, nan, 1, -inf) = 1, 0, 1, 1; (inf, -inf, 0, -0) >= (inf, inf, -0, 0) = 1, 0,
  1, 0: the exact complement of `slt` (device, G-116).
- Precision: exact comparison.
- Device results: (0.2, 0.4, 0.6, 0.8) >= (0.5, 0.25, 0.75, 1) = 0 1 0 0 (G-102).
- OS use: 4 (all `a0`-relative, to temporaries).
- Example: `sge o1, c0, r2` = `e4e4e40c 07c90020`.
- Status: confirmed.
- Evidence: G-96, G-102, G-116.

### 0x0d exp

- Syntax: `exp d, s0`.
- Sources read: `s0`; only its **w** lane after the swizzle.
- Operation: with `x = s0.w`: `d = (2^floor(x), x - floor(x), 2^x, 1)` (device, G-117).
- Write mask: per lane on the four-component result (x, y, z, w of the result as listed).
- Special cases: `x` is floor-split for any magnitude: for x = -50 and 50 the first and third lanes are exactly 2^-50 and
  2^50 and the second lane is 0; x = 88 is exact; x = 130 and 200 give infinity in lanes 1 and 3 (the single-precision
  limit is 2^127); x = -200 gives 0 in lanes 1 and 3 (device, G-115).
- Precision: `exp(0.5)` z lane squared minus 2 within one output step (G-119).
- Device results: x = 1.5 gave (2, 0.5, 2.83, 1) (after a scale by 0.25: 0.502 0.125 0.706 0.251); identity swizzle with
  w = 0.125 gave (1, 0.125, 1.09, 1) (0.251 0.031 0.271 0.251). The first run on w = 0.8 gave 1.000 0.796 1.000 1.000
  (clamped) (G-117).
- OS use: 0.
- Example: `exp r4, c9.x` = `e4e4000d 53c10009`.
- Status: tested.
- Evidence: G-115, G-117, G-119.

### 0x0e log

- Syntax: `log d, s0`.
- Sources read: `s0`; only its **w** lane after the swizzle.
- Operation: with `x = |s0.w|`: `d = (floor(log2 x), x / 2^floor(log2 x), log2 x, 1)`. The sign of the input is dropped
  (device, G-117).
- Write mask: per lane on the four-component result.
- Special cases: `log(+0)` and `log(-0)`: exponent and log2 are -infinity; the second lane (read minus 1) is 0 or less.
  `log(1e30)` = (99, 1.578, 99.66, 1) and `log(1e-30)` = (-100, 1.268, -99.66, 1); `log(0.5)` = (-1, 1, -1, 1);
  `log(-1)` = (0, 1, 0, 1). `log(inf)`: first and third lanes infinity, second lane 1. `log(nan)`: first and third lanes
  colour 255, second lane 1.5, which is the mantissa field of the nan `0x7fc00000`: the second lane is `1 + mantissa field /
  2^23`, taken from the bits. The handling of denormals was not separated (open) (device, G-115).
- Precision: `log(3)` z lane minus `log2 3` showed no error at the output step (G-119).
- Device results: x = 3 gave (1, 1.5, 1.585, 1) (0.251 0.376 0.396 0.251 after a scale by 0.25); x = -0.25 gave (-2, 1, -2,
  1) (0.000 0.749 0.000 0.749 after `0.25 x + 0.5`; the absolute value). The first run on w = 0.8 gave 0.000 1.000 0.000
  1.000 (clamped) (G-117).
- OS use: 0.
- Example: `log r4, c9.y` = `e4e4550e 53c10009`.
- Status: tested.
- Evidence: G-115, G-117, G-119.

### 0x0f lit

- Syntax: `lit d, s0`.
- Sources read: `s0`: x = N.L, y = N.H, w = exponent (lane z not read).
- Operation: `d = (1, max(x, 0), (x > 0) ? max(y, 0)^w : 0, 1)` (device: x = 0.5 and 0.75 as listed; for x <= 0 the third
  lane is 0).
- Write mask: per lane on the four-component result (`lit r6, r6`).
- Special cases: for x = 0.5, y = 0 gives z = 0 for w = 0 and for w = 2 (0^0 is 0 here, not 1); the result (1, 0.5, 0,
  1) holds for w = 0 or 2. For x = 0.5, y = 0.5: z = 1 for w = 0, 2 for w = -1, 0.707 for w = 0.5, and 0 for w = 128 and
  200 (the results 0.5^128 and 0.5^200 are below the single-precision normal range); a clamp of w to 128 is therefore not
  visible. For x = -1, 0 and -0 (with y = 0.5 and 0, w = 2) the result was (1, 0, 0, 1) (read 0.625, 0.5, 0.5, 0.625
  through `0.125 r + 0.5`): z is 0, the power is not evaluated, and `max(x, 0)` is 0 for a negative zero (device,
  G-115).
- Precision: single; `0^0` = 0.
- Device results: `lit o1, c8` with (0.75, 0.5, 0, 2) gave (1, 0.75, 0.25, 1), stored 1.000 0.749 0.251 1.000 (G-102).
- OS use: 8 (all to temporaries): `r6 = (N.L, N.H, -, shininess)`; `.y` scales diffuse, `.z` specular.
- Example: `lit o1, c8` = `e4e4e40f 07c10008`.
- Status: confirmed.
- Evidence: G-96, G-102, G-115.

### 0x10 dst

- Syntax: `dst d, s0, s1`.
- Sources read: `s0`, `s1`.
- Operation: `d = (1, s0.y * s1.y, s0.z, s1.w)`. With `s0 = (-, d^2, d^2, -)` and `s1 = (-, 1/d, -, 1/d)` it gives the
  distance vector (1, d, d^2, 1/d) that the attenuation `dp3` uses.
- Write mask: per lane on the four-component result.
- Special cases: none known.
- Precision: single (one product).
- Device results: `s0` = (0.5, 0.5, 0.5, 0.5), `s1` = (0.5, 0.25, 0.75, 1) gave (1, 0.125, 0.5, 1), stored 1.000 0.125
  0.502 1.000 (G-102).
- OS use: 10 (all to temporaries): attenuation.
- Example: `dst o1, c6, r2` = `e4e4e410 07c90026`.
- Status: confirmed.
- Evidence: G-96, G-102.

### 0x11 frc

- Syntax: `frc d, s0`.
- Sources read: `s0`.
- Operation: `d.k = s0.k - floor(s0.k)`: the result is in [0, 1) also for negative inputs (-0.25 gives 0.75).
- Write mask: per lane.
- Special cases: computed as `x - floor(x)` in single precision: 1e7, 1e30, -1e7 and -0 give 0; 8388607.5 gives 0.5; 1e-30
  gives 1e-30 (reads 0); -1e-30 gives 1.0 (the result rounds up to 1); `frc(inf)` gives colour 255; `frc` of a denormal
  reads 0 in a following `lg2` (which `lg2`'s own input rule explains) (device, G-115, G-117).
- Precision: single.
- Device results: (1.25, 2.5, -0.25, 3.75) gave (0.25, 0.5, 0.75, 0.75), stored 0.251 0.502 0.749 0.749; with the negated
  source (0.75, 0.5, 0.25, 0.25), stored 0.749 0.502 0.251 0.251; on values already in [0, 1) (the first run) the
  result equalled `s0` (G-117).
- OS use: 0.
- Example: `frc o1, c10` = `e4e4e411 07c1000a`.
- Status: tested.
- Evidence: G-115, G-117.

### 0x12 arl

- Syntax: `arl a0, s0` (the built-in programs encode the destination field as `r1.xyzw`).
- Sources read: `s0`; the lane is lane x of the swizzled source (identity swizzle: x; swizzle `.y`: y).
- Operation: `a0 = floor(s0.x)` after the swizzle (2.7 gives 2; -0.6 gives -1; (1, 5, 2, 3) gives 1, `.y` of it 5).
  Truncation and rounding are excluded. It writes no output or temporary register: in the light loops the normal in `r1`
  is read again after the `arl` (the destination field `r1` is not stored; inferred from that reuse, G-101, not run on
  the unit). `a0` is then added to the constant index of every source with word 1 bit 15 set, after the constant base.
- Write mask: not applicable (the mask field is `xyzw` in all built-in programs; the effect of other masks is open).
- Special cases: of two `arl` in a row the second wins. Hazard: see section 6.4. A constant index sum from 0 to 190
  reads the constant at the index modulo 128; a sum of 195 or more gave an all-zero frame (read zero or vertex lost, not
  separated), and `a0` = -1 reads zero with the vertex drawn (chapter 5 section 5.1.3; device, G-108, G-134).
- Precision: floor of a single-precision lane; values other than the three tried (2.7, -0.6, 1) and other magnitudes were
  not run.
- Device results: see section 6.4 and chapter 5 section 5.1.3: the floor of 2.7, -0.6, lane x of (1, 5, 2, 3), lane y with
  swizzle `.y`, two in a row, reads 3, 4 and 5 instructions later work, the wrap at 128 (G-106, G-108); reads 1 and 2
  instructions later stop the vertex processor (G-107).
- OS use: 10 (8 in the light-loop built-in programs 47 to 54, 2 in the normal-transform built-in programs 40 and 41 whose `a0` is read by a
  later stage). In built-in programs 47 and 49 to 54 the first relative read comes exactly 3 instructions after the `arl`, counting
  the wrap to the first instruction of the stage (built-in program 48: 4) (observed, G-100).
- Example: `arl a0, r12` = `e4e4e412 47c2000c`.
- Status: confirmed, with the hazard of section 6.4.
- Evidence: G-96, G-100, G-101, G-106, G-107, G-108; GPU-Q03, GPU-Q04.

### 0x13 ex2

- Syntax: `ex2 d, s0`.
- Sources read: `s0`; only its **w** lane after the swizzle.
- Operation: `t = 2^s0.w`; every lane receives `t`. Fog: `ex2(-(density * log2 e) * z)` = e^(-density z).
- Write mask: per lane on the replicated result (`ex2 o2.w, -r..` writes one lane).
- Special cases: exact at the integer inputs tried, -126, -50, 50 and 127 (`lg2` of the result returned the input);
  `ex2(128)` and above (200, 1e30) = infinity; `ex2(-127)`, `ex2(-150)`, `ex2(-200)` and `ex2(-1e30)` read as 0 (no
  denormal results); `ex2(+0)` and `ex2(-0)` = 1; `ex2(-50)` and `ex2(-200)` about 0, `ex2(50)` and `ex2(200)` 4 or more in
  the scaled read (device, G-115).
- Precision: `ex2(0.5)^2 - 2` within one output step (G-119).
- Device results: `ex2` of `c4.x` (-0.5) = 0.706 in every lane; `ex2 r1, -c3.w` (2^-2) = 0.251 in every lane (G-102).
- OS use: 2 (both with `-s0`; both to an output with a write mask).
- Example: `ex2 r1, c4.x` = `e4e40013 47c10004`.
- Status: confirmed.
- Evidence: G-96, G-102, G-115, G-119.

### 0x14 lg2

- Syntax: `lg2 d, s0`.
- Sources read: `s0`; only its **w** lane after the swizzle.
- Operation: `t = log2(s0.w)`; every lane receives `t`. Not a floor: 3.75 gave about 1.9 and 1.25 about 0.3 (device,
  G-117).
- Write mask: per lane on the replicated result.
- Special cases: the absolute value is used (as in `log`): `lg2(-1)` = 0 and `lg2(-1e-30)` = -99.7; `lg2(+0)`, `lg2(-0)`
  and a denormal input (1e-40) read -infinity or less than -4; `lg2(inf)` and `lg2(-inf)` = +inf; `lg2(1e30)` = 99.7
  (above 4), `lg2(0.5)` = -1 exactly; a nan input gives colour 255. `lg2` of 1e-40, 1e-39 and 5e-39 returns the value of
  `lg2(0)` (-infinity) and 1.5e-38 gives -125.5: `lg2` reads a denormal operand as 0 (device, G-114, G-115).
- Precision: exact at the powers of two tried (0.5, 2^-126, 2^-50, 2^50, 2^88, 2^127).
- Device results: w = 3.75 gave 0.737 after `* 0.125 + 0.5` (1.9, exact 1.907); w = 1.25 gave 0.537 (0.3, exact 0.322); w
  = 0.8 gave a clamped 0 (the first run, 0 0 0 0, since log2 0.8 = -0.32 is negative) (G-117).
- OS use: 0.
- Example: `lg2 r4, c10` = `e4e4e414 53c1000a`.
- Status: tested.
- Evidence: G-105, G-114, G-115, G-117.

### 0x15..0x1f (no write)

<a id="0x15-no-write"></a><a id="0x16-no-write"></a><a id="0x17-no-write"></a><a id="0x18-no-write"></a><a id="0x19-no-write"></a><a id="0x1a-no-write"></a><a id="0x1b-no-write"></a><a id="0x1c-no-write"></a><a id="0x1d-no-write"></a><a id="0x1e-no-write"></a><a id="0x1f-no-write"></a>

- Syntax: `op15 d, s0, s1, s2` .. `op1f d, s0, s1, s2`, eleven values (no mnemonic is known).
- Each of the eleven values was tested exactly as entry 0x00 was, with the same programs and operands, and gave the
  same results: no result (`o1` and `r4`, preset 0.502, kept the preset in all four lanes), no effect in the seven
  further programs (flow, destination `o0`, `a0`, skip, condition, constant store, multi-register write), and no
  change in the 101 GPU registers read after each frame. Per value: 2 programs completed with the destination
  unchanged, and the first run of the 17 absent opcodes left `o1` at 0.502 in every lane. Only the mask `xyzw` was
  tried (device, G-103; GPU-Q01).
- Precision: not applicable.
- OS use: 0.
- Example: `op15 o1, c0, r2, r3` = `e4e4e415 07e90320`; the other values differ only in the low byte of `w0`
  (`e4e4e416` .. `e4e4e41f`).
- Status: open (no effect found).
- Evidence: G-96, G-103; GPU-Q01.

## 6.3 Special values and precision summary

### 6.3.1 Operand-domain results

Four lanes per program, `[x, y, z, w]` of the listed input. The result is read through `0.125 r + 0.5` ("scaled": 0.5
means 0, 1.0 means 4 or more or +inf, 0.0 means -4 or less or -inf, a nan reads as 1.0), through `r / 512 + 0.5` after
`lg2` (exponent test), or directly. "Colour 255" means the output byte read 255, which a nan and an infinity both
produce (device, G-114, G-115, G-116).

| Instruction | Inputs | Result |
|---|---|---|
| `rcp` | 0, -0, -1, 1e30 | +inf, -inf, -1, about 0 |
| `rcp` | 1e-30, inf, -inf, nan | 4 or more, 0, 0, colour 255 |
| `rcp` | 1e-40, 1e38, -1e-30, 0.5 | 4 or more, about 0, -4 or less, 2 |
| `rsq` | 0, -0, -1, 1e30 | +inf, +inf, 1, about 0 |
| `rsq` | 1e-30, inf, -inf, nan | 4 or more, 0, 0, colour 255 |
| `rsq` | 1e-40, 1e38, -1e-30, 0.5 | 4 or more, about 0, 4 or more, 1.414 |
| `lg2` | 0, -0, -1, 1e30 | -4 or less, -4 or less, 0, 4 or more |
| `lg2` | 1e-30, inf, -inf, nan | -4 or less, 4 or more, 4 or more, colour 255 |
| `lg2` | 1e-40, 1e38, -1e-30, 0.5 | -4 or less, 4 or more, -4 or less, -1 |
| `ex2` | -50, 50, -200, 200 | about 0, 4 or more, about 0, 4 or more |
| `ex2` | 0, -0, 1e30, -1e30 | 1, 1, 4 or more, about 0 |
| `ex2` then `lg2`, then `r / 512 + 0.5` | -50, 50, -200, 200 | exact (-50, 50), then -inf and +inf |
| `ex2` then `lg2`, then `r / 512 + 0.5` | -126, -127, -150, 127 | exact for -126 and 127; -inf for -127 and -150 |
| `exp`, lanes 1 and 3 through `lg2` | 50, -50, 88 | exactly 2^x in both lanes; lane 2 is 0 |
| `exp`, lanes 1 and 3 through `lg2` | 130, 200, -200 | +inf, +inf, -inf (0) |
| `log` | 0, -0 | lanes 1 and 3 -inf; lane 2 (minus 1) 0 or less |
| `log` | -1, 0.5, 1e30, 1e-30 | (0, 1, 0), (-1, 1, -1), (99, 1.578, 99.66), (-100, 1.268, -99.66) |
| `log` | inf, nan | (inf, 1, inf); (255, 1.5, 255) |
| `frc` | 1e7, 1e30, -1e7, -0 | 0 in all lanes |
| `frc` | 8388607.5, 1e-30, -1e-30, inf | 0.5, about 0, 1.0, colour 255 |
| `lit` x = 0.5 | y = 0, w = 0 or 2 | (1, 0.5, 0, 1) |
| `lit` x = 0.5, y = 0.5 | w = 0, -1, 200, 0.5, 128 | z = 1, 2, 0, 0.707, 0 |
| `lit` | x = -1, 0, -0 with y = 0.5 or 0, w = 2 | (1, 0, 0, 1) |
| `slt` | (nan, 1, inf, -inf) < (1, nan, 1, -inf) | 0, 1, 0, 0 |
| `slt` | (inf, -inf, 0, -0) < (inf, inf, -0, 0) | 0, 1, 0, 1 |
| `sge` | (nan, 1, inf, -inf) >= (1, nan, 1, -inf) | 1, 0, 1, 1 |
| `sge` | (inf, -inf, 0, -0) >= (inf, inf, -0, 0) | 1, 0, 1, 0 |
| `min` | (nan, 1, inf, -inf), (1, nan, 1, -inf) | 1, 1, 1, -inf |
| `max` | the same operands | nan (255), nan (255), inf, -inf |
| `min`, `max` | (inf, -inf, 0, -0), (inf, inf, -0, 0) | `min` inf, -inf, zero, zero; `max` inf, inf, zero, zero |
| `mul` | (0, inf, nan, 1e30) x (inf, inf, 1, 1e30) | colour 255 in all lanes |
| `add` | (inf, inf, 1e38, -0) + (-inf, 1, 1e38, 0) | colour 255, 255, 255, 0.5 (zero) |
| `slt` | 1e30 < (inf, -inf, nan, -nan) | 1, 0, 1, 0 |
| `slt` | (inf, -inf, nan, -nan) < 1e30 | 0, 1, 0, 1 |
| `slt` | (inf, nan, nan, -nan) < (nan, inf, nan, nan) | 1, 0, 0, 1 |
| `lg2` | 1e-40, 1e-39, 5e-39, 1.5e-38 (through `lg2 / 512 + 0.5`) | -infinity, -infinity, -infinity, -125.6 |
| `frc` then `lg2` | the same four values | 0, 0, 0 (stored), and the normal 1.5e-38 kept (frc of a denormal reads 0 or `lg2` reads it as 0) |
| `add` then `lg2` | (1e-40 + 1e-40, 1.1754944e-38 + -1e-38, 1e-40 + 0, 1.5e-38 + -1.4e-38) | 0 in all four lanes (stored 0) |
| `add` then `lg2` | (1.1e-38, 1.17e-38, 6e-39, 1.1754942e-38) added to the same four values (sums normal) | 0 in all four lanes (G-136) |
| `mul` then `lg2` | (1e-40, 1e-39, 5e-39, 1.1e-38) x 2^100 (products normal) | 0 in all four lanes (G-136) |
| `mul`, compared with +inf and -inf | (0, -0, 0, inf) x (inf, inf, -inf, 0) | compare as (+nan, -nan or -inf, -nan or -inf, +nan) (G-135) |
| `add`, `mul` | (1 + m 2^-23) + e, minus 1, times 2^23 | (2, 2, 2, 1): round to nearest, ties to even |

Number-format programs (device, G-114): `(1 + 2^-k) - 1` scaled by 2^k, k = 8..23: 1 in all lanes (0.749 through the
bias form); k = 24..27: 0 (the constants round at upload). `(2^k + 1) - 2^k`, the `+ 1` added on the unit: 1 for
k = 20..23, 0 for k = 24..31. `(1 + e)(1 - e) - 1` times `-2^2k`, e = 2^-k: 0 for k = 13..23, and the k = 24 lane 2^24
(clipped to 1.0). `2^100 x 2^100` gives infinity, `2^-100 x 2^-100` gives 0, `2^100 x 2^-100` gives 1, `2^70 x 2^70`
gives infinity.

### 6.3.2 Summary by opcode

| Opcode | Special values | Precision |
|---|---|---|
| `add`, `mul`, `mad`, `dp3`, `dp4` | `0 x inf` gives a nan (G-135), `inf - inf`: colour 255; overflow to infinity from 2^128; results below 2^-126 read 0 | single; add to nearest, ties to even; `mad` not fused, product to nearest; denormal result 0; a denormal operand gave 0 in `mul` (constant) and in `add` (two denormals) (G-136) |
| `rcp` | `rcp(+-0)` = +-inf; `rcp(+-inf)` = 0; nan: colour 255 | within one output step (3.8e-6 after a gain of 1024) |
| `rsq` | absolute value; `rsq(+-0)` = +inf; `rsq(+-inf)` = 0 | within one output step |
| `lg2` | absolute value; `lg2(0)` = -inf; denormal operand read as 0 | exact at powers of two tried |
| `ex2` | exact -126..127; 128 and above infinity; -127 and below 0 | within one output step; exact at integers tried |
| `exp` | floor split for any magnitude; 130 gives infinity | within one output step (z lane) |
| `log` | absolute value; second lane from the mantissa bits (nan 1.5) | z lane no error visible |
| `lit` | `0^0` = 0; third lane 0 for x <= 0 | single |
| `frc` | `x - floor x` in single precision | single |
| `slt`, `sge`, `min`, `max` | sign-magnitude order: -0 < +0, nan above +inf, negative nan below -inf | exact |
| colour output `o1` | clamp to [0, 1]; nan stores as 255, -inf and negative store as 0 | byte = `v` up to 128 and `v - 1` above, `v = floor(256 c)` (G-118) |

Accuracy of the transcendental functions: `rcp(3) * 3 - 1` 0.498, `rsq(2)^2 * 2 - 1` 0.498, `ex2(0.5)^2 - 2` 0.498,
`exp(0.5).z^2 - 2` 0.498, `log(3).z - log2 3` 0.502, after a gain of 1024 and a bias of 0.5; every result is within one
step of 1/255, so each function is accurate to better than about 4e-6 relative (about 18 bits; G-119).

## 6.4 The `arl` hazard

The hazard is a stop of the vertex processor, not a
wrong value: a relative read of `a0` by the instruction directly after the `arl` (distance 1), or by the one after it
(distance 2), gives a frame stall ([chapter 1](01-overview.md), section 1.2): the new-context bit was seen, geometry
done never appeared in 200 ms and `+0x12c` read 0. The stall occurred with the temporary source (the OS form
`arl a0, r12`) and with the constant source (`arl a0, c7`), in stage 2 and in stage 9. Reads 3, 4 and 5 instructions
later return the new value, for both sources (stage 2: 3, 4 and 5; stage 9: 3 and 5). An `arl` with no later read of
`a0` completes. The stall is tied to the read of `a0` shortly after `arl`, not to `arl` itself (device, G-107).

| Program | Stage | Distance | Result |
|---|---|---|---|
| `mov r12, c7`; `arl a0, r12`; `mov o1, c0` (`a0` not used) | 2 | none | frame completed, 0.200 0.400 0.596 0.796 |
| `arl a0, r12`; `mov o1, c[a0+0]` | 2 | 1 | frame stalled |
| `arl a0, r12`; one `mov`; `mov o1, c[a0+0]` | 2 | 2 | frame stalled |
| `arl a0, c7`; `mov o1, c[a0+0]` (constant source) | 2 | 1 | frame stalled, reproduced |
| `arl a0, r12`; three `mov` to temporaries; `mov o1, c[a0+0]` | 2 | 3 | frame completed, 0.898 0.698 0.502 0.298 (`c3`) |
| `arl a0, r12`; four `mov`; `c[a0+0]` | 2 | 4 | frame completed, `c3` |
| `arl a0, r12`, `mov r2, c0`, `mov o1, c[a0+20]`, and the same with the constant source | 9 | 2 | both frames stalled |
| `arl` with an input-register source, constant offsets indexing a matrix array per vertex, in a driving program | user program | not tabulated | drew correctly (G-145; the distance and stage were not recorded) |
| `arl a0, r12` and `arl a0, c7`, read by the next instruction | 9 | 1 | both frames stalled |
| reads 3 and 5 instructions later | 9 | 3, 5 | frame completed |

The table's sources are the temporary `r12` and the constant `c7`; an input-register source was used in a driving program that drew correctly (G-145). Counts: 8 stalled and 10 completed single-case frames (G-107). Unrelated instructions between the `arl` and the read,
including writes to the `arl` source register and to `o1`, change nothing. The OS built-in programs keep their first relative
read 3 instructions after the `arl` in seven built-in programs and 4 in one (built-in program 48), counting the wrap to the first instruction
of the stage, so they stay outside the stalled distances (observed, G-100). The other `a0` rules (floor, two `arl` in a
row, the index wrap and its limit, `a0` = -1) are in chapter 5 section 5.1.3 (G-106, G-108). Open (GPU-Q03): the cause
of the stall and the register state after a stall. Recovery after a stall is separate: the 16 reset cycles plus
`+0x85c` = `0x80` recover it ([chapter 15](15-device-findings.md); G-65, GPU-Q33).
