# OpenGL ES interface

The software reports **OpenGL ES-CM 1.1**, **PowerVR MBXLite with VGPLite**, and
**Imagination Technologies**. These values are connected to code: the query
wrapper at `osos mem:0x0801894c` reads the pointer table at `0x08431d14`, whose
entries reference strings at `0x0853c500`, `0x0853c4e3`, and `0x0853c4d2`.
This identifies the firmware library's advertised target, not conformance or
the silicon's measured capabilities.

## Context and queries

The wrapper receives an explicit context argument before the selector. It uses
`osos mem:0x0819fb1c` to resolve that context. Its selectors include:

| Selector | Behavior |
|---|---|
| `0x1f00` | returns vendor string |
| `0x1f01` | returns renderer string |
| `0x1f02` | returns version string |
| `0x1f03` | returns context field `+0x1524` |
| other values except `-1` | records error `0x500` through `0x0819fddc`, returns null |
| `-1` | returns a separate literal pointer; private behavior not decoded |

An invalid/unresolved context returns null. The `-1` special case and explicit
handle are reasons not to assume this is a standard exported GL ABI. The
module-name strings `OpenGLES` and `OpenGLES_extras` occur at
`osos mem:0x086c3a90` and `0x086c3d7c`; their full module registration ABI remains
unresolved.

## Extension resolver

`osos mem:0x082bab98` compares function-name strings and returns adjacent
function-pointer literals. The following addresses are even execution addresses;
all pointer literals in this table select Thumb code. These are recovered
entry points, not declarations of a verified callable ABI.

| Name | `osos mem:` entry |
|---|---|
| `glVertexAttrib4fARB` | `0x082cc354` |
| `glProgramEnvParameter4fARB` | `0x082cc1a8` |
| `glProgramEnvParameter4fvARB` | `0x082cc1e0` |
| `glProgramLocalParameter4fARB` | `0x082cc268` |
| `glProgramLocalParameter4fvARB` | `0x082cc2a0` |
| `glVertexAttrib4xIMG` | `0x082cc386` |
| `glProgramLocalParameter4xIMG` | `0x082cc2c8` |
| `glProgramLocalParameter4xvIMG` | `0x082cc300` |
| `glProgramEnvParameter4xIMG` | `0x082cc208` |
| `glProgramEnvParameter4xvIMG` | `0x082cc240` |
| `glVertexAttribPointerARB` | `0x082cc3b8` |
| `glEnableVertexAttribArrayARB` | `0x082cc11c` |
| `glDisableVertexAttribArrayARB` | `0x082cbfb4` |
| `glProgramStringARB` | `0x082cc328` |
| `glBindProgramARB` | `0x082cbf4c` |
| `glDeleteProgramsARB` | `0x082cbf90` |
| `glGenProgramsARB` | `0x082cc13c` |
| `glCurrentPaletteMatrixOES` | `0x082cbf70` |
| `glLoadPaletteFromModelViewMatrixOES` | `0x082cc160` |
| `glMatrixIndexPointerOES` | `0x082cc17c` |
| `glWeightPointerOES` | `0x082cc3f0` |
| `glDrawTexsOES` | `0x082cc078` |
| `glDrawTexiOES` | `0x082cc026` |
| `glDrawTexfOES` | `0x082cbfd4` |
| `glDrawTexxOES` | `0x082cc0ca` |
| `glDrawTexsvOES` | `0x082cc0aa` |
| `glDrawTexivOES` | `0x082cc058` |
| `glDrawTexfvOES` | `0x082cc006` |
| `glDrawTexxvOES` | `0x082cc0fc` |
| `glPointSizePointerOES` | `0x08324094` |

Unmatched names are passed to `osos mem:0x082c343c`, so this table is not an
exhaustive export list. Presence of vertex-program entry points does not imply
an ES 2.0 programmable-fragment pipeline.

The program-string dispatch has now been followed through its vtable to a
compiled-binary loader accepting format `0x8c0b`; see
[VGPLite program loading](vgp-lite.md). This does not establish a compiler for
text vertex programs or complete metadata-binding support in the replacement.

## Candidate extension strings

The string region `osos mem:0x0853c519..0x0853c730` includes texture environment
DOT3/combine, BGRA8888, PVRTC, paletted textures, draw texture, point sprites,
matrix palettes, texture streams, vertex programs, single precision, enhanced
fixed function, user clip planes, byte coordinates, multi-draw arrays, read
formats, matrix queries, fixed point and point-size arrays.

These are **candidate strings in the image**. The query uses a per-context
assembled string, so this inventory does not establish which extensions are
advertised for a particular initialized context or which paths work. The
`EGL_IMG_power_management` string at `osos mem:0x0800f768` likewise requires
runtime/call-path verification before making an EGL capability claim.

## What a replacement GLES layer still needs

A register transport is below the API boundary. A usable GLES implementation
needs context ownership and errors; state tracking; fixed-point and floating
conversion; vertex arrays; transforms, lighting and clipping; texture upload,
layout and sampling state; geometry/parameter records; render surfaces; flush,
finish and synchronization; and presentation. The available extension resolver
is a useful entry map for tracing these paths, not a substitute implementation.
A first independent offscreen clear and triangle will test the lower layers
before adding a broad API surface.

## Finding ledger

| Claim | Evidence | Type | Search boundary | Remaining unknowns |
|---|---|---|---|---|
| Identity strings are returned by a query wrapper | `osos mem:0x0801894c`, table `0x08431d14` | observed | Wrapper and literals | Actual device context and conformance |
| Extension string is per context | `osos mem:0x0801894c`, context `+0x1524` | observed | Query path | Construction rules and advertised set |
| Thirty extension names resolve to listed entries | `osos mem:0x082bab98`, names/literals `0x082bad84..0x082bb0c0` | observed | First resolver only | Callee ABIs and behavior; fallback resolver |
| Additional GL/EGL candidate strings exist | `osos mem:0x0853c519..0x0853c730`, `0x0800f768` | observed | Bounded string regions | Runtime inclusion and supported paths |
| Standard public ABI is not established for the internal wrapper | `osos mem:0x0801894c` explicit context and private selector | inferred | This wrapper | Application-facing dispatch |
