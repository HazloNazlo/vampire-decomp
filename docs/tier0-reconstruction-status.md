# Independent tier0 reconstruction

This branch records a separate matching-reconstruction effort for the game version 1.2. It is a work in progress, **not** a replacement DLL or a runnable port.

## Status — 2026-12-24

- Upstream: the original project's matched server and client work is credited to its author. We are not repeating that work.
- Our local independent checks have confirmed **58 distinct executable named tier0 export bodies** against the original, out of 133 named executable exports. A fresh sixteen-batch audit confirmed 58 matches, three differences and five unsupported candidates across 66 distinct tested function bodies; alternative coherent sources do not count as additional unique functions. All 401 regression tests and the live 14-tool MCP smoke test passed. The newest confirmed body is a profiling-node destructor; this is not proof of the full class lifetime or ABI. A separate coherent profiling translation unit has now matched all 37 tested bodies and 20 relocation sites, including a verified destructor and the canonical clock symbol. Separately, ordinary CRT helper and storage identities have been independently checked; these are dependency evidence, not new game export counts or proof of transitive runtime closure.
- Five named data exports have independent logical storage checks; this does not prove their final linked locations or runtime initialization.
- An isolated data-only link pilot has produced a no-entry-point, non-executable-code DLL-shaped artifact. All ten logical initializers from six selected data objects, symbol ownership and the absence of real relocations were independently verified. Seven zero-fill inputs became raw-backed output data, so original physical storage and original linked layout are not claimed. This is not a runnable tier0.dll.
- A second isolated static-link pilot has now combined 21 previously verified profiling function bodies and ten data definitions in one PE DLL artifact. All 21 distinct function bodies and complete code contributions matched exactly after linking; the ten logical initializers and symbol owners also matched. Both independent gates passed; there are no active relocations, imports, entry point or runtime execution. The same seven physical storage differences remain. This is a verified partial static link, not a complete or runnable library and not 21 additional recovered exports.
- The third isolated static-link pilot expanded the coherent unit to 22 already verified functions with the same ten data definitions. Its single HIGHLOW relocation resolved to the exact intended linked scalar, with the original operand identity and the rest of the full compiled contribution independently verified. All 22 code bodies and ten initializers passed; no DLL execution, imports, entry point, complete original layout or runtime initialization is claimed. The unique named export count is unchanged.
- Two additional distinct named executable export bodies have now independently matched their originals, with verified relocation targets and deliberately incorrect controls rejected. This brings separately confirmed body proofs to **60/133**; consolidation in the canonical registry and its full audit is in progress. This is body-level evidence, not proof of all the called implementations or their runtime dependencies.
- A fourth isolated static-link pilot produced a PE DLL artifact with 23 previously verified named bodies, one independently verified ordinary CRT leaf, ten data definitions, and nine resolved relocation sites (seven HIGHLOW and two REL32). The original unchanged linked artifact passed an exact observed-layout validator and a separate independent audit. A ten-byte all-zero trailer outside the declared relocation directory was verified separately rather than treated as part of the relocation table. All code contributions and logical initializers matched; the same seven physical storage differences remain. No entry point, imports, execution, complete original layout, or full module reconstruction is claimed. This is not a runnable tier0.dll.
- The canonical local registry now reports 60 distinct verified bodies, three differences and five unsupported across 68 distinct tested bodies, with zero stale evidence and 18 groups. Its read-only MCP status was independently checked; 609 regression tests passed and nine live tests were intentionally skipped in the no-live suite.
- A fifth static-link pilot combines 24 previously verified named bodies, one ordinary CRT helper, and twelve logical data definitions (seven named data exports). Its 37 unique definitions have no unresolved symbols; seven absolute and two relative relocation locations passed two artifact-specific independent checks on the unchanged linked bytes. The additional scalar data items are not referenced by the selected code and have verified logical zero initializers, not proven original allocation extent or runtime values. The relocation directory's ten zero trailer bytes were checked separately; nine virtual-to-raw backing differences remain. No complete module, entry point, imports, or runtime execution is claimed.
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
