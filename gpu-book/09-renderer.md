# Chapter 9 — Renderer: rasterisation, primitives, clipping, texturing, blending, frame-buffer formats, tile plans

<a id="renderer"></a>

What the renderer does with the geometry the vertex processor produces, as the iPod OS uses it and as measured on the
unit. The word formats that carry the state to the core are in [chapter 4](04-fifos-and-memory-maps.md); the programs
that produce positions and colours are in [chapter 5](05-instruction-encoding.md) and
[chapter 6](06-opcode-reference.md). Unless stated, device frames used 3-D quads or 2-D fills through pass-through
programs in format `0x14`.

## 9.1 Pipeline as the OS uses it

The OS never bypasses the vertex processor: clears, blits and stripes are quads of screen-space positions drawn through the pass-through
built-in program of stage 11, and no register or bit the OS writes selects another path (G-77, observed; bounded to the state flush, output selection and every
2-D draw path). Whether the hardware has a bypass is not established (open). The renderer receives the vertex processor's clip-space positions and outputs and does the divide by w and the viewport mapping itself
(G-49 inferred from the viewport words, G-80 device). The per-draw words are the primitive header, vertex words, state packet and the
viewport block (chapter 4); the render pairs (the twenty pairs written after geometry done) set the frame buffer address, format, size and
background (G-55, observed `osos mem:0x081e35e0`, `0x08299d58`). The render-register list is in [chapter 8](08-control-registers.md).

## 9.2 Render targets, tile plans and formats

### 9.2.1 Tile grid and the two plans

The tile is 8 x 16 pixels (G-08, G-74); a target is at most 2048 x 1024 pixels in the OS (G-40, observed `osos mem:0x082d7f18`). Anti-aliasing flags double the
width (bit 0) and height (bit 1) before the grid is formed. Tiles across are `rx * ceil(w / (rx * 8))` and tiles down `ry * ceil(h / (ry * 16))`, with rx the core
type and ry 1 (G-74, observed and executed `osos mem:0x082e072c`). Two plans exist:

| Plan | Tiles per macro tile | Macro tiles | Example 200 x 120 |
|---|---|---|---|
| core type 1 | 4, 8 or 16 per axis for up to 32, 64 or 128 tiles (`osos mem:0x082ea7a2`) | tiles / macro size | 25 x 8 tiles |
| core type 2 | the whole grid | 1 | 26 x 8 tiles (tiles across rounded up to an even count) |

The unit reports core type 2 (G-07) and ran both plans with the same register values otherwise (G-73). Targets of 16 x 16, 32 x 16, 64 x 32, 128 x 64 and 200 x 120 pixels drew
exactly with both plans: a 2-D fill inset by 5 and 3 pixels wrote 60 of 60 (16 x 16), 220 of 220 (32 x 16), 6,844 of 6,844 (128 x 64) and 21,660 of 21,660 (200 x 120) pixels, and the
written pixels were the fill rectangle, not whole tiles (G-73, device). 3-D quads at the four sizes of this fill series (16 x 16, 32 x 16, 128 x 64, 200 x 120) matched the same rectangle on both plans: for the shifted viewport block (section 9.4) 72
pixels at 16 x 16 (x 0..5, y 2..13) and 4,875 at 200 x 120 (x 0..74, y 55..119). So neither the tile count nor the plan changes the picture at these sizes (G-73, device). Larger
targets were not run (open, GPU-Q18). The tile-list and context memory of the grid is in chapter 4.

### 9.2.2 Frame-buffer formats

The surface format code selects register `+0x650` and the bytes per pixel (G-70, observed `osos mem:0x0819a25c`, `0x0824b464`, `0x081e35e0`):

| Format code | `+0x650` | Bytes per pixel | Layout, measured | Evidence |
|---:|---:|---:|---|---|
| `0x01` | 1 | 2 | 5-6-5: R bits 4:0, G 10:5, B 15:11; no alpha; R fill `0x001f`, G `0x07e0`, B `0xf800`, white `0xffff`; quad colour (0.2, 0.4, 0.6, 0.8) gave `0x9b26` (B 19, G 25, R 6) | G-72, device |
| `0x13` | 2 | 2 | 4-4-4-4: R bits 3:0, G 7:4, B 11:8, A 15:12; R fill `0xf00f`, G `0xf0f0`, B `0xff00`, white `0xffff`; the same quad gave `0xc963` (A 12, B 9, G 6, R 3); a fill of alpha 0.5 gave alpha nibble 8 | G-72, device |
| `0x14` | 6 | 4 | A in bits 31:24, B 23:16, G 15:8, R 7:0 (bytes R, G, B, A in memory); vertex word `0xff3366cc` gives buffer word `0xffcc6633` | G-71, device |

Code `0x13` is never produced for a window by the OS (G-70, observed). Window format comes from the frame's pixel enum: 8 gives code 1 (the display default), 9 or 10 gives code `0x14`
(observed `osos mem:0x081e35e0`). The 16-bit formats draw both 2-D fills and 3-D quads (288 pixels on 64 x 32 in the shifted block), with the same channel order as the 32-bit format, starting
at the low bits (G-72, device). The 3-D pass-through quad of colour `0xcb986633` shows the same lanes (G-71). The OS GL views with their own frames use CLCD layer 1 in
RGB565 at 376 x 240, and the display scans out the same buffer the core renders into, with no copy (G-122, G-124, observed `osos mem:0x0827c700`).

The colour output byte of the vertex processor is v = floor(256 c) up to 128 and v - 1 above, and a nan stores as 255 (G-118, device, 512 ramp values exact): a program output of 0.8 gives `0xcb`.
Whether the renderer's own colour interpolation or format conversion adds a step to this mapping is open (the measurements are of the whole path).

## 9.3 What a draw needs: stage 11, the empty scene, 2-D fills

A 2-D solid quad drew no pixel while no vertex program was uploaded; the same scene (state word 0 `0x22200f80`, `0x22200e80` or `0x22200e00`, vertex colour `0xff3366cc`,
rectangle (8, 4)-(40, 28)) drew exactly the 768 pixels of the rectangle, none outside, each `0xffcc6633`, once the four stage-11 pass-through instructions were resident (slots 101..104, constant base `0x50`,
`c84 = (7, 256/255, 7, 7)`) (G-76, device). The fill drew exactly (768 of 768) at every slot position tried (slots 0..3, 2..5, 101..104, 120..123, the constant base following the slots) and drew nothing with
only a stage-2 pass-through resident, with nothing loaded after reset, or after the stage-11 range word had been loaded and then erased (range word `0xffffff00`); the erase persists across later frames until stage 11 is
loaded again (G-76, device; 3 frames without, 1 with, 8 residency frames). The pass-through forwards `v2` (colour) and `v3` (texture coordinates) correctly (G-120, device).

An empty scene (no primitive) leaves the frame buffer unchanged, with stage 11 resident or not, in formats `0x14`, `0x01` and `0x13`, with clear colour `0x80c04020` in the background register `+0x63c`;
that register never reached the frame buffer (G-75, device; three clears). A clear is therefore a full-target quad through stage 11, as the OS draws it (G-77, observed; GPU-Q27).

## 9.4 Viewport mapping and the exact-rectangle rule

The OS builds the viewport block (six words: x offset, x scale, y offset, y scale, depth offset, depth scale) as `x + w/2`, `w/2`, `H - (y + h/2)`, `-h/2`, 0.5 and 0.5 for the normal orientation
(G-49, observed, executed). With exactly the words the state mask selects in the packet (mask `0xb3`: ten words; mask `0xf3` with the `+0xe0` word 0: eleven), a 3-D pass-through quad covered exactly the
rectangle that the viewport formulas give, on 32 x 16 and 64 x 32 targets and on both tile plans, for clip-space boxes of +-0.25, +-0.5 and +-0.75, off-centre boxes, and viewport scales halved and doubled
(the doubled one larger than the target, clipped to it) (G-51, device). There is no half-pixel bias (G-51, G-49). Example rectangles from the first measurements: x 12..19, y 6..9 (32 pixels) for +-0.25 on 32 x 16;
x 4..27, y 2..13 (288 pixels) for +-0.75 on 32 x 16; x 8..55, y 4..27 (1,152 pixels) for +-0.75 on 64 x 32; the pass-through colour was `0xcb986633` for a colour output of (0.2, 0.4, 0.6, 0.8) (G-51, G-118, device). The edges of the quads sat on whole
pixels: the coverage rule for fractional edges was not measured (open).

One extra zero word before the viewport block shifts the six words by one and quarters the quad (x offset read as 0, x scale as `w/2`, y offset as `w/2`, y scale as `h/2`, depth offset as `-h/2`), against the lower left corner (72 of 288 and 288 of 1,152 pixels); the shifted
block reproduces every rectangle of the earlier frames: a halved-scale quad drew twice that, one that would overflow drew nothing, quads off to the upper right were invisible (G-52, device; eight scenes per size and plan). With mask bit 6 the `+0xe0` word, streamed as 0, is read by the unit: an oversized quad on 64 x 32 lost
rows 24 to 31 (1,536 of 2,048 pixels) where the mask without bit 6 covered the whole target (G-53, device). Most of the frames of section 9.8 and 9.9 used the shifted block and are therefore stated against the plain
state of the same packet.

## 9.5 Primitive headers

The OS emits header opcodes 4, 5, 6, 7 and `e` (G-46, observed `osos mem:0x0821a3e0`, `0x081cf94c`, `0x081d919e`, `0x0820afae`, `0x081c66a0`); each carries an output-control word, headers 6 and `e` also a line or point size word, and the low 28 bits come from the header payload
(chapter 4, G-47). Device results (G-79):

| Header | Primitive | Evidence |
|---:|---|---|
| 4 | triangle strip: 6 vertices drew 190 pixels, as a rasteriser with pixel-centre sampling predicts for a strip | device |
| 5 | triangle fan: 6 vertices drew 120 pixels (strip 190, list 145 predicted) | device |
| 7 | triangle list: 6 vertices drew 145 pixels | device |
| 6 | line strip; the width word is the half width | device |
| `e` | independent squares; the size word is the half extent | device |

Probe with four vertices at the corners of a 32 x 16 rectangle inside a 64 x 32 target (positions (16, 8), (16, 24), (48, 8), (48, 24), upper left, lower left, upper right, lower right) and the exact-word packet:

| Header | Vertices | Pixels | Covered area |
|---:|---:|---:|---|
| 4 | 4 | 512 | the whole rectangle, x 16..47, y 8..23 |
| 4 | 3 | 256 | triangle of vertices 0, 1, 2 |
| 5 | 4 | 384 | triangles (0, 1, 2) and (0, 2, 3): three quarters of the rectangle, a fan around vertex 0 |
| 5 | 3 | 256 | one triangle |
| 7 | 4 | 256 | one triangle: the fourth vertex does not complete a triangle and is not drawn |
| 7 | 3 | 256 | one triangle |
| 6, width word 2.0 | 2 | 64 | one segment 4 pixels wide (x 14..17) and 16 long (y 8..23) |
| 6, width word 2.0 | 4 | 246 | connected segments 0-1, 1-2, 2-3, bounding box x 14..49, y 6..25 |
| `e`, size word 4.0 | 1 | 64 | an 8 x 8 square centred on the vertex (x 12..19, y 4..11) |
| `e`, size word 4.0 | 4 | 256 | four separate 8 x 8 squares, bounding box x 12..51, y 4..27 |

(G-79, device; 13 + 11 frames.) Header 6 with four vertices is a line strip: three width-4 segments cover about 244 pixels (246 seen) while two independent segments would cover 128 and a closed loop about 344. The earlier line frame
with four vertices outside the target (20 pixels at x 0..1, y 22..31) fits a list and a strip and did not separate them. Header `e` with size word 4.0 drew nothing for one outside vertex and, for four vertices, 32 visible pixels, the right half of
a square centred at x = 0. None of the headers stalled the core (G-79, device). In the first set (the six clip-space vertices (-.6, .6), (-.6, -.6), (0, .6), (0, -.6), (.6, .6), (.6, -.6) sent with the shifted-block packet of
section 9.4), the frames with only 3 or 4 of these vertices placed them at x <= 0, outside the target after the one-word shift, and drew nothing; the
3- and 4-vertex results in the table above come from the second set, with the exact-word packet. The cull and front-face selection of header payload bits 18 and 19, polygon offset and
point-sprite corner selection are not established on the unit: a payload bit 18 flip drew nothing and bit 27 stopped geometry (section 9.8.2); polygon offset is open.

### 9.5.1 Primitives per frame

Frames with one primitive completed in every test. Frames with two or more primitives and no state packet between them did not complete (identical full-target quads 2, 3, 4, 6, 8 and 12; 8 and 160 small quads of 14 words; the two-quad depth frames of the first round; three quads; two quads with no marker): status 0, no
geometry done for 200 ms, FIFO occupancy 0 at the end, so the core had taken the stream; the number of quads, the parameter-memory size (3, 7, 31 pages) and pacing made no difference (G-54, G-141, device; 19 stalled scripts, 22 further stalled frames). With a state packet (mask 1, state word 0 only) before the second primitive, two-primitive frames
completed (145 frames of the blend, logic-op and colour-write series and 28 two-quad depth frames with the packet and marker 0 between the quads, G-138). The common factor of stalling frames is two or more primitives with no state packet between them; which part of that packet matters was not separated (G-54; open, the multi-primitive-stall part of GPU-Q13). A hardware reset recovers a stalled core and the next frame starts clean
(G-65).

## 9.6 Clipping, divide by w and the o5 plane outputs

The hardware divides x and y by w: a box of +-0.5 with w = 2 drew a quarter of the pixels of the w = 1 box (32 against 128), with w = 0.5 four times as many (512, clipped at the target edge). w = -1 and w = 0 drew nothing, so a w that is not positive rejects the primitive
(a box symmetric about the origin would show a sign flip as a picture). z = +5 and -5 with w = 1 drew the same area as z = 0.5, and z = 3 with w = 2 the same as the w = 2 box: no pixel was rejected by comparing z with w. Vertices outside +-1 (boxes of +-2 in x, and in x and y) drew up to the target edge and no
further (G-80, device; 10 divide frames). The z comparison against the depth range is not established (open).

Output `o5` (output word `0xf0020004`, 32 x 16 quad, with and without a plane-enable bit `1 << (20 + k)`, the other lanes +1 and one lane -1) (G-81, device):

| `o5` lane negative | no enable bit | bit 20 (k = 0) | bits 21..25 (k = 1..5) |
|---|---|---|---|
| x (lane 0) | nothing drawn | nothing drawn | nothing drawn |
| y (lane 1) | nothing drawn | nothing drawn | nothing drawn |
| z (lane 2) | drawn (512 px) | nothing drawn | drawn |
| w (lane 3) | drawn | drawn | drawn |
| all four | nothing drawn | nothing drawn | nothing drawn |
| none (all +1) | drawn | drawn | drawn |

A negative x or y lane of `o5` removes the primitive without any enable bit; the z lane does so only with bit 20; the w lane never does alone; enable bits 21..25 changed no result. The earlier all-lanes-negative result is therefore caused by the x and y lanes and does not show that each of bits 25:20 enables a plane
fed by `o5` (G-81, device; 12 + 42 plane frames). Which output or lane each plane reads and what consumes the x and y lanes of `o5` is open (GPU-Q30).

The other outputs (64 x 32 target, quad of +-0.5, output word `0xf0020004` with each bit 20..25 or none, G-140, device): a write of -1 in all four lanes to `o4`, `o6` or `o7` never removed the primitive (512 pixels in every setting, one lane at a time with each bit also 512); `o5` with all lanes negative removed it with no bit; with bit 20 a negative lane 0, 1 or 2 removed it alone and lane 3 did not; with bits 21..25 lanes 0 and 1 removed it and lanes 2 and 3 did not. A write to `o8` made the frame complete with no pixels for every value tried (+1 in all lanes, one lane -1, all -1, with and without a bit). Enable bits 21..25 are therefore not read from `o4`..`o8`, and what they read is open (GPU-Q30). The OS uses the plane-enable bits 25:20 as the six user clip-plane enables of the output word (G-98, observed
`osos mem:0x08209f38`). The `o2`, `o4` and `o5` written with constants do not alter the colour; `o3` carries the unit-0 texture coordinate (G-91, device).

## 9.7 Texturing

### 9.7.1 Units, layout and formats (observed)

The OS has two texture units (G-86, observed `osos mem:0x08334de0`, `0x082c1648`, `0x082cf230`, `0x082e0c2e`, `0x081d8e76`). The device image (in the "Texture Memory" arena, 128-byte aligned) is built from a linear CPU copy on first use ([chapter 10](10-os-driver.md), section 10.10). It is in Morton order with y as the lowest bit: y on even bits, x on odd bits, the extra bits of the longer dimension appended (`osos mem:0x082e0c2e` for 32 bpp, `0x082e0b7c` 16 bpp, `0x082e0a02` 8 bpp); mip levels follow largest first and textures smaller than 8 texels are replicated up to 8 (G-86; the Morton order itself executed). PVRTC, non-power-of-two
and client-storage textures are linear with a stride field. Non-power-of-two textures are accepted below 16 texels as powers of two and from 16 as multiples of 16; the rectangle-texture target is level 0 only, nearest or linear, clamp only; point-sprite coordinate replacement is per-unit state outside these words (observed).
The management of texture memory (LRU, deferral of in-flight textures, reclaim on failure) is in [chapter 10](10-os-driver.md), section 10.10 (G-63).

Format codes (texture word 0 bits 17:14; G-86, observed): 0 ARGB1555; 1 RGB565; 2 ARGB4444; 4 LA88; 5 A8 or L8; 6 ARGB8888; 8 PVRTC 2 bpp; `0xe` PVRTC 4 bpp; `0xc` and `0xf` the two YCbCr byte orders. GL RGB and RGBA unsigned-byte images are stored as xRGB8888 or ARGB8888, or as RGB565 or ARGB4444, depending on the draw surface
(`osos mem:0x082e0ce0`); paletted formats are expanded to 16 or 32 bits (observed).

### 9.7.2 Texture unit block

State words at GL context `+0xec` (unit 0) and `+0xf8` (unit 1), state mask bits 2 and 3, three words each (G-44, G-47, observed):

| Word | Bits | Content |
|---|---|---|
| 0 | 31:30, 29:28 | wrap S, wrap T: 0 repeat, 2 clamp |
| 0 | 27:24, 23:20 | log2(width) - 3, log2(height) - 3 |
| 0 | 17:14 | format code |
| 0 | 12:9 | mip-level field (`0xb` by default; not varied on the unit) |
| 0 | 8:5 | colour mask (section 9.7.4) |
| 1 | 24:0 | device address >> 7; in stride mode `(width >> 4) << 18` |
| 1 | 28:25 | level-of-detail bias |
| 1 | 29, 30, 31 | mip-filter bits: 29 nearest mip, 30 trilinear; 31 linear (minification and magnification share bit 31) |
| 2 | 31:0 | texture-environment descriptor from the table at `osos mem:0x0843e8b4`, indexed by unit, format class and environment mode; bit fields not decoded (open) |

### 9.7.3 Sampling and lanes on the device

An 8 x 8 texture (texel (x, y) = R `32x+16`, G `32y+16`, B `0x80 + 8((x+y) & 7)`, A `0xff`) in Morton order, nearest filtering, clamp, sampled by the 2-D textured quad (white vertex colour, stage 11 resident, state word 0 `0x22224e80`) over (8, 4)-(40, 28) drew 64 distinct texels in ARGB8888 (6), RGB565 (1), ARGB1555 (0) and ARGB4444 (2)
(G-87, device; five sweeps of 64 texels). Texel (7, 0) gave `0xfff01000` (R lane 0, G lane `0x10`, B lane `0xf0`), (0, 7) gave `0xff10f000` and (5, 3) gave `0xffb07000` in ARGB8888; ARGB1555 gave `0xfff71000`, `0xff10f700`, `0xffb57300` and ARGB4444 `0xffff1100`, `0xff11ff00`, `0xffbb7700`; the smaller formats give the expanded 5- or 4-bit values (G-87, device).
Sweeping one texel component over 0..255 with the others fixed: the texel's red value reaches the B lane exactly (256 of 256), its green value the G lane exactly; blue and alpha change no lane under the OS texture and environment words (R lane 0 for every blue and alpha, alpha lane `0xff` for texel alpha 0..255) (G-87, device). LA88 puts the luminance in both the B and G lanes (texel (7, 0) gave `0xfff0f000`, 8 distinct values, R lane 0); A8 gave one value
(`0xffffff00`) for every texel (G-87, device). State word 0 `0x22224f80` (the quad's `0x22224e80` with bit 8, colour write off, set) drew nothing (G-89, device; this is state word 0, not the environment word). Texel alpha arriving at the alpha lane was not separated because the test texture had alpha `0xff` everywhere (open, GPU-Q15).

### 9.7.4 Colour-mask field

With texture word 0 bits 8:5 set to every value 0..15 and the environment word at the OS value `0x86086610`, each of the four texel bytes arrives in the same byte of the frame-buffer word (texel byte 0, blue, in the R lane; byte 1, green, in the G lane; byte 2, red, in the B lane; byte 3, alpha, in the alpha lane; 64 of 64 texels exact for the colour bytes),
and bit n of the mask zeroes byte n (G-88, device; 16 mask frames):

| Colour mask | R lane (texel blue) | G lane (green) | B lane (red) | alpha lane |
|---:|---|---|---|---|
| 0 | delivered | delivered | delivered | `0xff` |
| 1 (the OS value) | 0 | delivered | delivered | `0xff` |
| 2 | delivered | 0 | delivered | `0xff` |
| 4 | delivered | delivered | 0 | `0xff` |
| 8 | delivered | delivered | delivered | 0 |
| 3, 5, 6, 7, 9..14 | each lane whose bit is set reads 0, the others as in the rows above | | | |
| 15 | nothing drawn (completed, 0 pixels) | | | |

The blue byte missing from all earlier textured frames is the byte the OS value 1 masks (G-88). The target was zero before each frame, so whether a masked byte is written as 0 or left unchanged was not separated (open).

### 9.7.5 Environment word

Texture word 2 with colour mask 1, varied one nibble at a time (nibble 0 is bits 3:0) to 0 or `f` from the OS value `0x86086610` (G-89, device; 17 frames; the R lane is 0 throughout because of mask 1):

| Change | Result against the OS word |
|---|---|
| nibble 0 = `f` | alpha lane `0x80`; colour lanes unchanged |
| nibble 1 = `f` or nibble 2 = `f` | alpha lane 0; colour lanes unchanged |
| nibble 1, 2, 3 or 6 = 0 | same as the OS word |
| nibble 3 = `f` | G and B lanes: 5 distinct values (half of the pixels `0xff`), no longer the texel values |
| nibble 4 = 0 | G and B lanes `0xff` in every pixel |
| nibble 4 = `f` | G and B lanes: 4 distinct values |
| nibble 5 = `f`, nibble 6 = `f`, nibble 7 = 0 | G and B lanes 0 |
| nibble 7 = `f` | G and B lanes `0xff` |
| whole word 0, or `0xffffffff` | G and B lanes `0xff`, alpha `0xff` |
| seed word `0xd6887610` of the 3-D path | as the OS word |

The environment word selects how the colour lanes are formed from the texel (nibbles 3..7) and the alpha lane from constants (nibbles 0..2, texel alpha never varied); the meaning of individual nibble values beyond these single-nibble results is open (G-89).

### 9.7.6 Wrap, filter, mip, formats 8 and `e`, two units

| Probe | Result | Evidence |
|---|---|---|
| wrap code 0 (repeat), coordinates 0..2 on an 8 x 8 texture | repeats exactly (16 x 16 sampled points equal modulo 8) | G-90, device |
| wrap code `0xa` (clamp) | default of the other runs | G-90 |
| linear bit (word 1 bit 31) | texel (0, 7) gave `0xff14f000` instead of `0xff10f000`; 768 pixels still drawn | G-90, device |
| mip: 16 x 16 ARGB8888 with levels 16, 8, 4, 2, 1 each one colour, 8 x 8 pixel quad (2 : 1 minification), mip-filter bits off (word 1 bits 30:29 = 0) | level 0 on all 64 pixels | G-90, device |
| word 1 bit 29 (nearest mip) | level 1, the level the 2 : 1 minification names, on all 64 pixels | G-90, device |
| word 1 bit 30 alone (trilinear) | render stalled: geometry done `0x10`, render done never within 200 ms | G-90, device |
| word 1 bits 30 and 29 | completed, level 0 | G-90, device |
| formats 8 and `0xe` (PVRTC), 16 words of pseudo-random data, 32 x 24 quad | completed, 768 pixels in blocks of equal value (48 and 24 pixel groups); decode not compared with a reference | G-90, device |
| two units (state word 0 bit 16 and bits 19:17, second block, two coordinate pairs) | completed, 768 pixels following the product of the two images' components (G lane 0 where the second image's G is 0); combiner not decoded | G-90, device |

One value per frame occurred in every completed mip case, so blending between levels was not seen. Stride-mode textures and the YCbCr formats `0xc` and `0xf` were not run, and a textured primitive through the 3-D path was not run (open; GPU-Q19). The unit-0 texture coordinate arrives in output `o3` (G-91, device).

## 9.8 State words: one bit at a time

### 9.8.1 State word 0

Method: from the base `0x22200e80` (depth function ALWAYS, blend on with source ONE and destination ZERO), each bit flipped alone, one 3-D quad of constant colour `0xcb986633` on a 32 x 16 target (G-78, device; all 32 bits). Bits that changed the picture:

| Bit | Result |
|---:|---|
| 3 | nothing drawn |
| 5 | pixels `0xc0000000` (colour lanes 0, alpha `0xc0`) |
| 8 | nothing drawn (colour write off) |
| 10 | nothing drawn (depth function field 7 to 5, NOTEQUAL, against an absent buffer) |
| 16 | nothing drawn (the "two texture units" bit with no second texture block sent) |
| 17 | pixels `0xff5a280a` (texture stage count 1 with no texture block sent) |
| 18 | render stalled: geometry done `0x10`, then status `0x8` pending, render done never |
| 19 | same as bit 18: status `0x8` for 200 ms, render done never raised |
| 25 | nothing drawn (blend off) |
| 29 | nothing drawn (source factor field 1 to 0, ZERO) |
| 31 | pixels `0x2a1f150a`: every lane multiplied by about 0.2, the factor 1 minus source alpha for alpha 0.8 (source factor field 1 to 5) |

Bits 0..2, 4, 6, 7, 9, 11..15, 20..24, 26..28 and 30 left the picture identical. Bits 9 and 11 make the depth function field 6 and 3 (GEQUAL, LEQUAL) which still draw; only field 5 from bit 10 did not. Bits 17, 18 and 19 are the texture stage count (bits 19:17): count 1 drew the quad with `0xff5a280a`, counts 2 and 4 stopped the render with status `0x8` pending, with no
texture block sent in any of the three frames (G-78, device; GPU-Q32). Bits 20 to 23 were flipped one per frame, each after a fresh reset (bit 21 is set in the base word; bits 22 and 23 clear it: smooth shading and fog with no fog parameters sent), and each drew the same 128 pixels as the plain frame pixel for pixel (G-78, device): they change nothing in a flat frame. A stalled frame did not affect the next frame, which started from a reset (G-65). The field meanings of state word 0 (observed, from the OS state builder `osos mem:0x082c107c`) are in the
table of chapter 4, section 4.4.3: this table shows which of them the flips confirm (colour write off, depth function field, source factor, blend on, texture count) and which are not confirmed by a flat single-quad frame (depth write, smooth shading, fog, frame-buffer-read bit 13 and partial-mask bit 14).

### 9.8.2 State word 1 and the header payload

State word 1 from `0xe0000000` (alpha function ALWAYS, reference 0): only bit 31 changed the picture, nothing drawn, the alpha function field 7 to 3 (LEQUAL) with reference 0 against quad alpha 0.8. Bits 30 and 29 (fields 5 NOTEQUAL and 6 GEQUAL, true for these values) and all reference and combiner bits drew the same picture (G-78, device).
The alpha-function and depth-function fields follow the GL comparison order NEVER, LESS, EQUAL, LEQUAL, GREATER, NOTEQUAL, GEQUAL, ALWAYS (G-127, inferred from these three results and the alpha sweep of section 9.9.1; of the other depth codes LESS (1) and GREATER (4) behave so in section 9.9.2).

Header payload from `0x20000`: bits 0..16 and 19..26 left the picture unchanged (bit 17 cleared as well). Bit 18 flipped drew nothing (it belongs to the cull and front-face selection, bits 18 and 19, of chapter 4); bit 27 flipped stalled the frame (status `0x100` seen, `0x10` never, 200 ms)
(G-78, device). The OS's 2-D draws keep only bit 27 of the payload (G-47, observed), which is the bit that stopped geometry in the 3-D pass-through frame; this difference between the 2-D and 3-D forms is not explained (open).

## 9.9 Blending, alpha test, logic op, depth test, anti-aliasing: established and open

### 9.9.1 Established

| Item | Result | Evidence |
|---|---|---|
| Blend on with source ONE and destination ZERO | reproduces the quad colour | G-78, device |
| Source factor ZERO | draws nothing | G-78, device |
| Source factor code 5 | multiplies by about 1 minus quad alpha | G-78, device |
| Colour write off (state word 0 bit 8) in a one-primitive frame | draws nothing | G-78, device |
| Alpha function LEQUAL with reference 0 against alpha 0.8 | rejects the quad | G-78, device |
| Alpha test functions 0..7 against reference `0x80` (state word 1 bits 31:29 and reference in 28:21; state word 0 `0x22200e80 \| 1 << 14`; source quad alone, alpha `0x40` or `0xc0`) | 0 drew nothing; 1 (LESS) and 3 (LEQUAL) drew only alpha `0x40`; 2 (EQUAL) nothing; 4 (GREATER) and 6 (GEQUAL) only `0xc0`; 5 (NOTEQUAL) and 7 (ALWAYS) both | G-82, device; 16 frames |
| Alpha-test ordering | LESS against LEQUAL and GREATER against GEQUAL are not separated because the alphas never equalled the reference | G-82, open part |
| The alpha test took effect when carried by a packet with words 0 and 1 before a single primitive | yes | G-83, device |
| Depth test inside one frame (`+0x6dc` = `0x3f800001`, function LESS, depth write on) | the nearer of two overlapping quads wins in both draw orders; nothing is kept between frames | G-138, device (section 9.9.2) |

### 9.9.2 Blend against a destination, logic op and the depth test

Two overlapping quads (64 x 32 target, destination quad `0xff3366cb` first, source quad `0xffbf8040` second, 120 overlap pixels; the packet before the second quad had mask 1, state word 0 only) (G-83, device; 145 two-primitive frames):

| Variation | Result |
|---|---|
| source field (bits 31:29) 1, 3, 5, 7 against destination field (bits 28:26) 0..7, at source alpha `0x40` and `0xc0` (128 combinations) | the overlap equals the source colour with source alpha in the alpha lane (`0x40bf8040`, `0xbfbf8040`; the colour byte `0xc0` is stored as `0xbf`), that is the base state ONE / ZERO; no factor field changed the overlap |
| logic op (bit 30, operation in bits 29:26 for 0..15, bit 13 set), 16 values | overlap equal to the source colour (COPY) for all |
| colour write off (bit 8) in the same packet | source quad still drawn |

Blend factors, logic op and colour write off showed no effect when carried by a mask-1 packet before the second of two primitives although each changes the picture when set in the first packet of a one-primitive frame. Whether a state packet between primitives is applied, and from which primitive on, was not separated; so the factor codes against a
non-empty destination, the logic-op field and the partial colour mask are open (G-83, GPU-Q17). The depth test works inside one frame (G-138, G-139, device). Frames of one primitive each (32 x 16 target, quad A at z 0.3 covering 128 pixels, quad B at z 0.7 covering 128 pixels, overlap 72; state word 0 with the function field replaced and bit 7 clear, so depth write on; 46 single frames, all completed; the reference frames used function 7 with depth write off):

| `+0x6dc` | function | outcome |
|---|---|---|
| unwritten | LESS (1) | nothing drawn in all four frames of both orders |
| unwritten | GREATER (4) | the whole primitive drawn in all four frames of both orders (128 pixels each) |
| `0x3f800001` | LESS | the whole primitive drawn in all four frames of both orders |

The words read back at the depth-buffer address (arena offset 0, or the `+0x674` address) stayed 0 in all frames, so no depth value reached that memory, and the second frame of a pair behaved as the first: nothing is kept between frames. Two-quad frames (a mask-1 packet and marker 0 between the quads; 28 frames, all completed): with depth off the later quad wins the overlap (A then B shows B, B then A shows A); LESS without `+0x6dc` draws nothing; LESS with `+0x6dc` = `0x3f800001` shows the nearer quad A (z 0.3) in the overlap in both orders, 184 pixels drawn (128 + 128 - 72). Inferred: the test runs inside a frame against an on-chip buffer that starts at the `+0x6dc` value and is not written to memory, and a smaller z is nearer; the start value only needs to be above both z values (1.0 with bit 0 set was the only value run, so the roles of the value and of bit 0 are not separated). `+0x674` (a depth-buffer address), `+0x85c` bit 19 and `+0x610` = `0x30003` or `(X - 1) << 7 | 2` each written alone changed none of this; `+0x610` = `(X - 1) << 7 | 3` made all frames complete with no pixels, the depth-off reference frames included. Not run: the other functions, depth write off with the test on, `+0x6dc` with other values, the format of any buffer. The earlier two-quad frames with these registers stalled because no state packet separated the quads (G-84, G-54). A driving program with `+0x6dc` = `0x3f800001` drew the overlap of a lit textured scene correctly inside one frame (G-145). Polygon offset is open.

### 9.9.3 Anti-aliasing

The OS's anti-aliasing register set (size words doubled, `+0x654` and `+0x658` doubled less one, `+0x644` = `0xc`, `+0x61c` = `0x2000f`, `+0x85c` bits 1 and 2) on 32 x 16 and 64 x 32 targets, the mode registers on a target of twice the size, and `+0x644` = `0xc` alone on the plain target all produced frames that completed and drew nothing
(the control frames of this series without the anti-aliasing registers, drawn with the shifted-block packet of section 9.4, drew 43 and 175
pixels on the two targets, each in one colour with no intermediate values); no coverage blending was seen and `+0x644` = `0xc` alone already blanks the picture (G-85, device; 8 frames; GPU-Q21). A separate frame without the anti-aliasing registers, with the exact-word packet, drew a slanted quad (corners (-.6, .5), (-.6, -.7), (.7, .6), (.5, -.6)) on 32 x 16: 185 pixels of one colour and 327 untouched pixels: binary edges, no partial coverage (G-85, device).
The OS doubles the target in each axis when its anti-aliasing flags are set (G-74, observed).
