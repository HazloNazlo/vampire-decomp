# Independent tier0 reconstruction

This branch records a separate matching-reconstruction effort for the game version 1.2. It is a work in progress, **not** a replacement DLL or a runnable port.

## Status — 2026-12-24

- Upstream: the original project's matched server and client work is credited to its author. We are not repeating that work.
- Our local independent checks have confirmed **58 distinct executable named tier0 export bodies** against the original, out of 133 named executable exports. A fresh fifteen-batch audit confirmed 58 matches, three differences and five unsupported candidates across 66 distinct tested function bodies; the two additional batches are alternative coherent sources, not additional unique functions. All 342 regression tests and the live 14-tool MCP smoke test passed. The newest confirmed body is a profiling-node destructor; this is not proof of the full class lifetime or ABI. A separate coherent profiling translation unit has now matched all 37 tested bodies and 20 relocation sites, including a verified destructor and the canonical clock symbol. Fourteen allocator CRT helper identities plus a separate ordinary stdio leaf have independently verified dependency evidence, not new game export counts.
- Five named data exports have independent logical storage checks; this does not prove their final linked locations or runtime initialization.
- An isolated data-only link pilot has produced a no-entry-point, non-executable-code DLL-shaped artifact. All ten logical initializers from six selected data objects, symbol ownership and the absence of real relocations were independently verified. Seven zero-fill inputs became raw-backed output data, so original physical storage and original linked layout are not claimed. This is not a runnable tier0.dll.
- No complete reconstructed tier0.dll has been linked or shown to be byte-identical. The executable exports are only a subset of the module.
- Full client linking still depends on the original compatible S3TC library; we have not substituted an incompatible implementation.

## Priorities

1. Complete ordinary logging bodies, the shared formatting helper, and compatible data declarations.
2. Resolve profiling tree and counter-table dependencies; verify each connected component.
3. Resolve allocator interfaces and their runtime dependencies. The MSVC x86 overload-slot hypothesis has an independent synthetic compiler check; this is not proof of the original source.
4. Resolve timing initialization and linked data layout, then build and verify the whole module.

## Acceptance

- Independently derived, semantically meaningful C++ rather than inline machine-code substitutions.
- Pinned compiler, source, reference identity and verified instruction boundaries.
- Exact relocation-aware comparison; unresolved referents, unknown relocations, changed byte ranges, and failed negative controls are not counted as matches.
- Distinguish function-body matches, independently verified data storage, dependency closure, and a final linked-image match.
- Keep the original game files, external binaries, compiler archives, local paths, access tokens and raw private evidence out of Git history. Only reviewed portable contributions go on this public branch.

The local reconstruction artifacts and experimental candidates remain local until reviewed for a public contribution. This branch does not claim ownership of the original game or its upstream reconstruction.
