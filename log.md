# let-go-wiki Log

## [2026-07-05] expand | concept: Stack VM
Fleshed out concepts/stack-vm from stub to full internals page, authored from pkg/vm/vm.go
(opcode table, CodeChunk bytecode encoding, Frame, Frame.Run dispatch loop, specialized
arithmetic fast-paths, frame pooling, recur/tail-call/exception handling, debug info). All
four examples verified with `lg -e` (3, 7, 10, 15). Promoted to stable.

## [2026-07-01] init | scaffold
Created repo structure, taxonomy, schema docs (AGENTS.md/CLAUDE.md), and seed pages.

## [2026-07-01] build | tooling foundation
Added validator, restyled OKF viewer, MkDocs house-style site, lgx tasks, Pages CI.
Built viz.html and site/ from the two seed pages.

## [2026-07-02] ingest | stdlib batch 1 (5 concepts)
Authored references/clojure.core/{apply,fn,let,when,defn} with real `lg -e` examples;
accuracy-reviewed (all examples verified) and macro signatures corrected to usage form. Promoted to stable.

## [2026-07-02] ingest | concept: Indexed-RPN IR
Authored concepts/indexed-rpn-ir (developing-let-go internals) from pkg/ir/op_generated.go + ir_ops.lg.
Documents the indexed-RPN (SSA-equivalent, NOT SSA) encoding + block-parameter control flow; external refs
(Burak Emir, Carbon sem_ir, Swift SIL/Cranelift/MLIR). All 9 ops verified real. Promoted to stable.

## [2026-07-02] ingest | project: xsofy
Authored projects/xsofy (using-let-go case study) from the xsofy README — browser+terminal roguelike whose
magic system is a Lisp; persistent data structures, WASM, no deps, ~6ms startup. Promoted to stable.

## [2026-07-02] ingest | stdlib batch 2 (6 concepts)
Authored references/clojure.core/{map,filter,comp,inc,mapv,partial} with real lg -e examples;
accuracy-reviewed (all 18 examples verified), promoted to stable. Published stdlib coverage: 11.

## [2026-07-02] ingest | breadth batch (4 projects + 3 internals)
Authored projects/{lgcr,lgx,legmacs,let-go-lab} (README-grounded) and
concepts/{bytecode-compiler,wasm-compilation,go-interop} (from let-go source).
Accuracy-reviewed (6/7 clean; legmacs line-count corrected to ~4,000). Promoted to stable.

## [2026-07-02] ingest | internals deep-dive (lginterop / lg-compile / IR pipeline)
Authored concepts/{lginterop,lg-compile,ir-pipeline} — usage-first (let-go primary, Go reference):
lginterop (wrapping Go pkgs to call Go FROM let-go), lg-compile (AOT to Go packages), the IR framework
(written in let-go). Cited .lg/README sources. Promoted to stable.

## [2026-07-02] ingest | ideas (roadmap)
Authored ideas/{nrepl-in-browser,bytecode-to-go-translation,clojure-at-your-go-dayjob} from let-go's
README Goals (unchecked roadmap). Speculative by nature (unbuilt); cross-linked to existing concepts.

## [2026-07-02] ingest | design-doc capture (9 pages)
From ~/development/let-go/docs: concepts value-representation, exec-context, io-host-decoupling,
runtime-image, type-inference, pods; references/clojure-compat; ideas malli-on-let-go, self-hosting-aot.
Grounded in docs/design + docs/guide + shareable superpowers analyses. Concepts/ref → stable; ideas speculative.

## [2026-07-02] ingest | Tier-1 design capture via multi-agent workflow (7 concepts)
Authored + adversarially source-verified: concurrency-model, deftype-and-protocols, lgb-bytecode-format,
debug-info, go-structs, ir-passes, ir-optimizations. Workflow verify pass caught faithfulness/framing
defects in 4/6 auto-verified pages; fix pass repaired them. ir-passes verified separately (schema retry).
Sources: docs/superpowers/specs/* (gitignored — cited by local path) + public pkg/rt/core/ir/passes/*.lg impls.

## [2026-07-03] ingest | Tier-2 roadmap capture via workflow (5 pages) + nrepl backlink
Authored + Opus-4.8-adversarially-verified from PUBLIC docs: references/testing-conformance,
ideas/{clojurelike-refactor, jvm-compat, master-plan-roadmap}, concepts/nrepl-server (cites pkg/nrepl/server.go).
Opus verifier flagged framing/faithfulness issues on all 5; fix pass repaired all (remaining []).
Repointed ideas/nrepl-in-browser's "nREPL Server" link to the new concepts/nrepl-server page (was stale → stack-vm).

## [2026-07-03] lint | fix non-public citations + harden check_wiki
Repaired 8 dead let-go GitHub URLs across 4 pages (exec-context, type-inference, bytecode-to-go-translation,
nrepl-in-browser): gitignored docs/superpowers/* and guessed/nonexistent paths → real public sources
(pkg/vm/exec_context.go, pkg/vm/binding_stack.go, pkg/rt/core/ir/lower_go.lg + passes/typeinfer.lg,
pkg/compiler, pkg/nrepl/server.go, wasm/main.go). Added check_wiki rule: flag github.com/nooga/let-go URLs
under gitignored prefixes (docs/superpowers/, CI-safe) + optional missing/ignored-path check vs a local
let-go checkout. +5 tests (50 total).

## [2026-07-03] update | viz upgrade, top-bar nav, mermaid diagrams
Bumped cytoscape 3.28.1->3.34.0 + added fcose force layout (declutters the graph); fixed marked 12->18
UMD path. Put Graph + sections on a sticky top bar (navigation.tabs). Enabled mermaid diagrams via
pymdownx superfences custom fence (sentinel-swapped python/name tag in build_site); added a pipeline
flowchart to concepts/bytecode-compiler. Browser-verified: labels legible, fcose spread, tabs, diagram render.

## [2026-07-03] fix | render mermaid in the viz detail panel
The graph detail panel renders page markdown via marked, which left ```mermaid as raw code.
Added mermaid@11.16.0 to viz.html + a renderMermaid() pass (theme-matched, securityLevel loose) that
converts code.language-mermaid blocks to rendered SVG after each panel populate. Browser-verified.

## [2026-07-03] ingest | sources/ provenance layer (21 pages) + curated overview
Populated sources/ (one page per ingested source: README, codebase map, 8 design docs, 4 guides,
4 roadmap docs, 3 external IR refs), each with a Derived-pages backlink section, authored + adversarially
verified (external refs Opus-verified — caught 2 bad resource URLs + fabrication, fixed). Rewrote index.md:
curated altitude-grouped Map of Content on top (human path) + full flat catalog below (LLM retrieval path),
now including the Sources section. Graph: 49 -> 70 nodes. Sources tab now on the top bar.

## [2026-07-05] lint | well-formedness audit + check_wiki hardening
Audited all 70 pages (frontmatter validity, balanced fences, dup keys, date formats, placeholders):
only issue was 5 pages with unquoted dates (parsed as YAML date objects) — quoted them. Hardened
check_wiki with well-formedness gates: status/category controlled vocab, created/updated must be
quoted YYYY-MM-DD strings, no duplicate frontmatter keys, single-line title/description, balanced
code fences. +7 tests (59 total).

## [2026-07-05] ingest | focused lgx import (usage + compilation, 4 pages)
From a clone of abogoyavlensky/lgx (README + docs/ARCHITECTURE, branch master): expanded projects/lgx
(hub; noted lgx is itself written in let-go), added references/lgx-commands (new/run/repl/build/test),
references/lgx-edn (lgx.edn config: paths/main/lg-version/deps/tasks/contexts), and concepts/lgx-build-model
(git dep resolution + how build/run drive let-go compilation). Adversarially verified — caught invented flags
+ overstated compilation claims, fixed. Surfaced lgx in the MOC Build & run line. Graph 70 -> 73 nodes.

## [2026-07-06] tooling | add `enrich enhance` (existing-page improvement driver)
Built tools/enrich/enhance.py (+ lgx enhance task): scores existing pages on structural deficits
(thin body, no outbound/inbound links, no citations, still speculative) and writes briefs splitting
mechanical fixes from a "Needs review (LLM)" worklist (promotion/staleness/grounding/contradiction).
Includes a no-regression guard (regressed(): a re-authored page must not lose citations/sections),
mirroring the Google OKF driver's completeness guardrail + llm_wiki's Lint suggestions. +6 tests (65 total).
On the current wiki it flags 36/73 pages (thin stdlib refs, an uncited source page, speculative nrepl-server).

## [2026-09-05] update | re-verify .lgb format and debug-info against let-go main @ 0911118
concepts/lgb-bytecode-format re-checked against pkg/bytecode: format 3 (opt-in DEFLATE body, #501; embedded
core #502), FlagCompressed + FlagDebugSplit with per-version flag admission, CapOpcodeSet signature reject
(#443, #608, #622), func-chunk identity (#745), split debug companion (#624); "(v2)" dropped from the title.
concepts/debug-info: shipped `.debug` companion (digest-bound Tier 0 data), Tier 0 cost re-measured with
lgbstat (47 KB source maps + 7.7 KB locals, ~18% of 308 KB), local names still stored not rendered, the
.lgsym design marked design-only; speculative -> active. Adversarially reviewed (7 findings fixed).
Sources: pr-lgb-format-evolution.

## [2026-09-06] update | lgb-bytecode-format: #781 landed the first version-1 tag

Re-verified against nooga/let-go main @ ee55803. `TagDefMetaPairs = TagIDMap | TagVer1` (#781, b0397f6)
replaces the "all current tags are version 0" claim; pre-#781 v2 decoders reject it by design.
## [2026-09-07] update | wasm-compilation: `*compiling-aot*` is true for -c and -b as well as -w
The page said the var is true only during `-w`; `pkg/cli/cli.go` sets it when any of `-c`, `-b`, `-w` is
given, and `docs/guide/usage.md` (already in the page's sources) says the same. Verified at let-go
## [2026-09-07] update | lginterop pages: the generator moved to cmd/lginterop (#773)
lginterop.md rewritten for the post-#773 tool: `cmd/lginterop` scans with go/types and runs the embedded
`lginterop.lg` emitter in-process, so no checkout or `lg` binary is needed; in-tree vs `-out-pkg` output
differ in how the installer is invoked (RegisterInstaller queue vs a direct init() call); `-smart` is opt-in.
go-structs.md re-pointed at the new path. Both cited the deleted `scripts/lginterop.lg`. Verified at let-go
`638b4a6a`.
## [2026-09-05] update | graph viewer legibility pass
Node colour now encodes page kind (Entity/Concept/Reference/Project/Idea/Source; Concept and Source were
both the same grey), size tracks how often a page is cited instead of body length, Source pages are squares,
speculative pages get a dashed outline. Clicking a node lights its neighbourhood and dims the rest; a legend
with counts doubles as the kind filter; minor components (stdlib reference clusters) are packed in a grid
beside the main graph so the fitted view stays large. Detail panel: tag chips, legible type chip, forward
links, wide mermaid with sideways scroll, stacks under the graph below 900px. Browser-verified light + dark.
## [2026-09-05] ingest | architecture spine (7 concepts, 5 sources) against let-go main @ 0911118
Authored with lg -e transcripts: reader, namespaces-and-vars, native-primitives, compile-paths (the direct
compiler, the *ir-compile* path with its hybrid fallback and the #580 census, Go lowering + gogen_ir
overrides, ir-stress gates), generated-artifacts, perf-ratchet, go-backend. Each batch adversarially reviewed
by a second agent re-reading the cited code (7 + 14 + 9 findings, all fixed) and promoted to stable. Findings
that are facts about let-go, not just the drafts: core_go_lowered/ is gitignored; `lg` has no --target flag
(lgbgen's, core-only); //lg:private is parsed but unread; check-generated regenerates in place; emitted
direct-call sites never consult vm.GuardedRootsIntact (only rt/native-prims-intact? reads it); #649's
TAIL_CALL fusion has no lower_go twin; BenchmarkInitFromLGB is in the default ratchet gate; historical/
holds only v1.8.0. Sources: design-ir-dynamic-vars, docs-perf-ratchet, docs-regenerating-generated-artifacts,
pr-native-hoist-stack, pr-native-entry-gate. MOC: Reader at the head of the path, "Compile Paths · Go
Backend", "Build and measure", Namespaces and Vars under runtime internals. Plan D recorded in
docs/superpowers/plans/ with the landing plan by confidence.

## [2026-09-05] update | fold in nnunley's corrections on our PRs
generated-artifacts: the auxiliary embed is gogen-only and transitional; lg.compiler enrolls in the standard
embedded/generated set immediately (decision on #735, 2026-09-02). go-backend: lg_no_http is a stopgap, the
set direction is an AOT-driven tree-shaker over runtime subpackages (#652 comment, 2026-07-31); lg-compile is
the shim over orchestration moving behind lg.compiler (#735). native-primitives: the hoist gap #686 found is
tracked under #531.

## [2026-09-06] update | re-verify spine pages against let-go main ee55803

namespaces-and-vars: #734 and #781 merged (928c217, b0397f6), shadow-warning section rewritten for the
fixed code. reader: the discard skip does not cover a discard between a map key and its value (#801,
filed by nnunley 2026-09-06); metadata divergence cites #801. perf-ratchet: #794 (3ae0a08) closed the
PrepareCall allocation #791 found.

## [2026-09-08] update | spine: spot check against let-go main dc310b6f before landing
Eight let-go merges since ee55803 (#787, #776, #778, #799, #800, #764, #684, #825). perf-ratchet and its
source page now describe #684's window seeding (five snapshots per key, median in ratio space, min window
three, mixed-capture rejection). reader re-pinned at a6763e77 with all six divergences re-probed; notes
#787's `#_` comment-skip. namespaces-and-vars, generated-artifacts (seven outputs), native-primitives,
compile-paths, go-backend: no claim moved.

## [2026-09-07] ingest | docs/known-divergences.md (#771, renamed by #825) as a source page
New sources/docs-known-divergences.md: the two intentional divergence groups (intrinsic map order, rune
character model), the temporary entries, the shared-suite `:lg` overrides, and what moved after the ledger
was written (#764 merged 2026-09-07 making maps of up to eight entries insertion-ordered; #812 closed as the
accepted rune-count divergence). clojure-compat.md gains a "Maps and characters" subsection pointing at it.
Verified at let-go `638b4a6a`.

## [2026-09-09] update | known-divergences: #826 merged, the ledger now carries the residual

nooga/let-go#826 (ebd9a7bd) narrowed the ledger's array-map entry to construction past eight pairs and
pointed it at #827, so the source page no longer says the ledger describes the pre-#764 state. Re-pinned
at ebd9a7bd; claims re-probed on an lg built at a9c183f9 (nine-pair array-map in hash order, eight ordered,
ninth assoc promotes, dissoc never demotes, rune count, char range).
## [2026-09-09] update | ir-pipeline: the bundle-skip mechanism behind the data.lg note

§Loading Order now separates the two exclusions (data.lg's `lgbgen:skip` directive; `isIRBundleSkipped` for
the rest of `ir.*`), says why the skip must precede pool population, and records the leak: the phase-0
bootstrap puts ir.data's chunks in the shared pool, so `lgbstat` finds 111 of 937 bundle chunks under
`<embedded:ir.data:lgbgen-bootstrap>` at a9c183f9. The first draft cited `isBundleSkippedTool` and
`compileToolsForLowering`, which exist only on #735's branch; corrected to main's names.
## [2026-09-05] ingest | compiler architecture (nnunley's 2026 refactors): 4 concepts, 2 ideas, 5 sources
op-catalog (#612/#666/#667/#712, epic #268), structurize (#574/#674/#675), block-interface-and-liveness
(#575, liveness.lg + blockarg.lg), bytecode-lowering (#579/#647/#648/#649/#580); ideas/compiler-namespace-
architecture (#786) and ideas/ir-representation-roadmap (#574/#575). Adversarially reviewed at 0911118: 2
findings fixed (only lower_go.lg requires ir.structurize on main; check-cross-block! exempts cheap loads
except :load-var, contrary to its docstring). Concepts marked stable, ideas active; per the landing plan this
slice is for discussion with Norman before it lands, since it restates his PRs and open proposals.

## [2026-09-06] update | structurize + bytecode-lowering: #675 and #779 merged

structurize: keyword-cond chains now absorb into :switch (b7e04d6). bytecode-lowering: fn-template consts
are exempt from cheap-load re-emission (a32767d, closure identity).

## [2026-09-09] update | compiler-architecture slice re-verified against let-go main a9c183f9

structurize: the Go emission for a folded chain is a type switch on vm.Keyword guarding a string switch on
the keyword's full name (not vm.KeywordName); the gate also needs three arms, false-edge ownership of each
absorbed block, and no loop headers or targets among them; absorbed blocks and instructions are reported
back and liveness's reachable-nids skips them. block-interface-and-liveness: reachable-nids and the
pipeline.lg load-time injection into lower_go recorded. compiler-namespace-architecture and its source:
#735 approved 2026-09-08 (head ab699061, re-verified there); the bundle-membership question answered
2026-09-09 (Norman is fine with gogen and the compiler in the bundle); the 23 ms boot figure withdrawn,
replaced by the interleaved measurement; the 2026-09-08 #786 comment (step 5 surface, step 3 prefix trap).
op-catalog and bytecode-lowering: no claim moved. log: one duplicated 2026-09-06 entry dropped.

## [2026-09-10] update | ir-pipeline: #838 closed the ir.data bootstrap leak

nooga/let-go#838 (83931029) moved lgbgen's ir.data bootstrap into compileIRForLowering, after the bundle
is written; core_compiled.lgb 311,302 -> 273,748 bytes. §Loading Order's fourth bullet now records the
leak as closed and re-pins at 83931029.

## [2026-09-16] update | int width: :int lowers to int64, and vm.Int already is one

nooga/let-go#859 (merged) made `vm.Int` an `int64` on every host; #862 (merged 2026-09-16 as a044ead1) follows it
through the Go backend so a let-go `:int` lowers to `int64` rather than host-width `int`. go-backend:
the proven-type list, the direct-call example signature and the override-eligible boxing list
re-spelled — #862 moved that list to `int64` as well, mirroring `box-as-value`. native-primitives:
the `Subs` example and the scanner sentence take `int64`, plus why a scalar int parameter is
declared that way (a host-width parameter costs the direct call). value-representation:
`type Int int` corrected to `int64`, and `Int.Unbox()` marked as still narrowing, which is
issue #867.

## [2026-09-17] edit | value-representation: boxing an Int allocates above 255

The page said storing an `Int` in an interface never allocates, on the reasoning
that the value sits in the interface data word. Measured instead: Go's
`runtime.staticuint64s` covers 0-255, so a small `Int` boxes free and anything
larger heap-allocates eight bytes (2.0 ns/0 allocs vs 8.2 ns/1 alloc, go1.26.5
darwin/arm64). Matters because it splits a hot collection loop — masks and small
elements box free, indices past 255 do not.

## [2026-09-20] new | typed-arrays, and #796 closed on the go-backend defect list

typed-arrays: vm.TypedArray is a kind tag plus a real Go slice, but the AOT
lowering has no way to say "array of double" — kind-bit enumerates eight scalars
— so aget lowers to the same rt.CoreAgetf trampoline a vector access gets, and
every iteration re-runs a loop-invariant kind switch and type assertion. Written
because nothing in the wiki covered arrays or the array half of #358.

go-backend: the open-defect list carried #783 and #607. #796 belongs beside
them as the third of the set: the main-chunk replay that fixed the
empty-namespace-table defect also made a program using the documented
*compiling-aot* guard run twice, once interpreted and once native. It closed
before this landed, so it is recorded as resolved by #902, which added
lg -c -entry-frame-entry and left *compiling-aot* false at runtime. #783 and
#607 were re-checked at 36b13f79 and are still open.

## [2026-09-20] update | compiling-aot: -entry-frame-entry keeps a guarded entry from running once too often

`*compiling-aot*` is documented as true during `-c`/`-b`/`-w` and false at
runtime, which is what `pkg/cli/cli.go` does, but no page recorded how that
holds in an AOT native-entry binary, which is where a reader of
`docs/guide/usage.md` most needs it. The frame replays the program's top-level
forms before it calls the entry, with the var false, so the guard the guide
recommends for exactly this case used to fire and the program ran twice, once
interpreted and once native (#796). #902 closed that in v1.13.0 by building the
frame's bytecode with `lg -c -entry-frame-entry ns/-main`, which omits only the
selected entry call and leaves every other top-level form, including guarded
initialization in required namespaces, running with the var false. Both bundle
shapes re-read at `36b13f79`: `lg -c` emits an empty namespace table only for a
single-file program, so once a program requires another namespace the top level
runs inside `LoadProgramNamespaces` and the main-chunk replay returns early.
wasm-compilation gains the mechanism, guide-usage a corrected takeaway,
pr-native-entry-gate a follow-up bullet beside #783.

## [2026-09-20] update | status drift: four pages called merged PRs open

v1.13.0 shipped 179 PRs and the wiki's dominant staleness was not code drift but
pages describing PRs as open that had merged. Four, all re-checked against
origin/main at 36b13f79:

go-backend and compiler-namespace-architecture called #735 open and in revision.
It merged 2026-09-10; lg.compiler lives at pkg/rt/core/lg/compiler.lg and is
embedded, so lowering needs no checkout on disk. It merged without acting on the
eager-bundling answer, so the skip stands: isBundleSkippedTool covers ir.* and
lg.compiler.* by prefix. #786 is still open and its references are unchanged.

perf-ratchet described deterministic bars as gated against the global minimum
across every profile. #900 (merged 2026-09-19) replaced that with the newest
provenance per benchmark, ties broken by the minimum, which is what had been
producing phantom regressions: a stale amd64 row held 7,041 allocs/op for
InitFromLGB while newer rows held 13,995 to 26,428. It also called bench-baton
open; #795 merged the same day.

reader said there is no *data-readers*. #770 merged 2026-09-12. Probed on lg
1.13.0: the var defaults to {}, a bound reader is applied, and with no entry a
tag still returns its form unchanged, because *default-data-reader-fn* is still
absent. That second half of the old sentence was right and is kept.

Deliberately not in this pass: perf-ratchet still omits the timeline explorer
(#880), which is added content rather than a status correction. Tracked on #28.

## [2026-09-20] update | VM and format: opcode counts, the frame, and -strip with -w

Second batch off the v1.13.0 sweep, all re-counted against origin/main at
36b13f79 rather than taken from the release notes.

stack-vm said "~37 opcodes". It is 47: opcodeNames has 47 entries and init()
panics unless that equals OP_COUNT, which is a sentinel and not an opcode, and
lg -v on 1.13.0 prints "opcodes: 47 (signature 7cf8f862cf5ba1e5)". The roles
list gained the unchecked trio (#811) and a bitwise bullet it had always
omitted. The Frame listing was seven fields out of date, missing parent, which
is the field the rest of the correction hangs on: since #645 a contiguous span
of direct bytecode calls runs as child frames inside one dispatch loop, and
releaseFailedFrames walks the parent chain offering the error to each suspended
handler, so "cross-frame propagation does unwind Go frames" is only true once
the call leaves bytecode for ec.Invoke. The overflow paragraph gained the
*unchecked-math* caveat (#839).

op-catalog's "39 at 0911118" was CORRECT and is kept as the prior value. A grep
for op rows misses the Invalid row, which is written on a '[[ line rather than
a [" line; counting it gives 39 then and 42 now. Recording that here because
the miscount has now been made twice.

debug-info and lgb-bytecode-format both said the -w/WASI paths are not stripped.
#800 made -strip compose with -w. lgb also carried an illustrative "runtime has
44" tied to 0911118, now the real 47 and signature, and its capability section
now names #811 as the second deliberate opcode-set break after OP_DIV.

let-go-source-code said /pkg holds thirteen packages. It holds 18; the five
newer ones are named, with #773's CLI move called out because it is the one that
changes an import for anyone building their own lg.

## [2026-09-20] update | clojure-compat: v1.13.0 closed two "not implemented" rows

Third batch off the v1.13.0 sweep. Every behaviour below was re-probed on lg
1.13.0 (369e2a69) rather than read off the release notes.

Two rows in the Not implemented table were wrong. Custom tagged literals: #770
landed *data-readers*, so the row is now about *default-data-reader-fn* alone,
which really is still absent, and that is why a tag with no entry returns its
form unchanged instead of erroring. Java-style method bodies: #762 added the
Object overrides toString, hashCode and equals, so the row is narrowed to other
host methods.

The namespace table gained clojure.data (#711) and clojure.repl (#668), and
notes on clojure.test's real port (#863) and edn reading data rather than code
(#854).

A new JVM-shaped interop surface section collects what libraries actually reach
for, each with a probed value: Math/round -2.5 is -2 rather than Go's -3 (#840),
(. "abc" toUpperCase) compiles (#841), Thread/currentThread and %n (#901),
symbols invoke as lookups (#758), and the StringBuilder shim (#787) with the
caveat that str on one gives #<java.lang.StringBuilder> and .toString is what
returns the contents.

Numerics gained *unchecked-math* (#839) with the nuance the release notes do not
state: it is a COMPILE-TIME flag, as on the JVM. A runtime binding around
already-compiled code changes nothing. Probed both ways — via eval inside the
binding it wraps to -2, compiled outside it still throws integer overflow. The
first probe of this was written wrong for exactly that reason, so it is recorded
here.

Also: split follows Pattern.split (#843), line-seq surfaces read errors (#855),
json string keys write as text (#820). The 5621/5621 suite figure is kept but
dated, since it predates #863 and wants re-measuring.

## [2026-09-20] update | bindings: the "process-global" caveat was right

Fourth batch off the v1.13.0 sweep, and the finding is that there was nothing to
fix. The sweep listed go-interop and nrepl-server as asserting a falsehood,
because both say the binding stack is process-global while concurrency-model
says dynamic bindings are thread-local. Reading the code at 36b13f79, both are
correct and describing different APIs.

Var.PushBinding and PopBinding delegate to RootExecContext, which holds the one
globalBindingStack. LetGo.Run uses exactly those to install *out*, *err* and
*emit*, and pkg/nrepl/server.go uses outVar.PushBinding for its eval capture. So
concurrent Run calls and concurrent evals really do interleave on one stack. A
(binding ...) inside let-go code is a different path and is per-ExecContext.
concurrency-model already recorded this at its "No global registry" bullet: each
ExecContext is stack-local, the root context is process-global.

So both caveats are kept and the mechanism is named on each, which is what makes
the two pages readable side by side. Anyone comparing them without the API
distinction reasonably concludes one is wrong; that is the actual defect here.

nrepl-server also had its sources as absolute /Users/ndn paths into a gitignored
docs/superpowers directory, which cite nothing a reader can follow. Replaced
with the public code they can be re-grounded in, and the page picks up the three
v1.13.0 host changes it was missing: CompilerContext (#803), eval in the
caller's context (#853), and the completion crash fix (#710, #713).

## [2026-09-20] update | testing-conformance: the plan mostly shipped

Last content page off the v1.13.0 sweep. The page was written in 2026-07 as a
summary of a design document and was future tense throughout — "let-go will
provide a clojure.test-compatible API", "the planned test runner". Checked
against 36b13f79, nearly all of it exists.

Shipped: the clojure.test layer (#863, with #754/#671/#798), the conformance
runner test/zz_compat_test.go with its portability.lg shims, and the
test.check-style layer in check.lg, which turns out to be the second-largest
namespace under pkg/rt/core after clojure.core. knownFailing exists and is an
EMPTY map, which is the machine-readable form of the 5621/5621 figure.

Not shipped, and now said so plainly: there is no lg test command, and no TAP or
JUnit encoders anywhere in pkg/ or test/. The perf guardrails exist but not as
the benchstat-per-branch scheme described; the page now points at perf-ratchet
as the real reference.

Added the #929 trap, which belongs on this page more than anywhere: since #863 a
bare (run-tests) runs only the current namespace, reports zero tests and exits
0, so a green run can mean nothing ran. run-all-tests is the one that walks
every loaded namespace.

Its sources were two /Users/ndn absolute paths into a gitignored directory,
replaced with the public code. Section headings were kept verbatim so
enhance.regressed stays empty; it flagged both the renames and the citation drop
on the first attempt.

Also, from checking namespace names while fixing the enrich config: the
clojure-compat namespace table listed clojure.core.async, which does not
resolve. The namespace is async — let-go's own examples/async.lg requires it
that way. Row corrected.

## [2026-09-20] new | three pages for subsystems that had none

The v1.13.0 sweep found three subsystems with zero coverage anywhere in the
wiki. These are deliberately minimal first passes rather than finished pages:
each says what it was written from, and each ends with an explicit list of what
is missing. Something beats nothing, and an empty subject is harder for the next
person than a provisional page with its gaps named.

glplat-graphics (speculative): two backends behind build tags, the font tag as a
third and independent one, and the untagged build where the namespace loads but
every native reports "no backend registered" — probed, not inferred. Natives are
Go-cased because they come through lginterop from the Go API. Kept speculative
deliberately: docs/design/glplat-backend-contract.md is status planning and
carries a decision requested from nnunley on §2 and §3, and adopting §2 may
rename natives and change Init's signature.

http-and-net (active): the owned-listener split of http/serve into start, wait
and stop, streaming bodies, the three named client timeout scopes, scope
cancellation reaching in-flight requests, and net/listen, accept and
local-address. Every name resolves on lg 1.13.0; checked rather than copied from
the release notes, because an earlier pass in this sweep found a namespace label
that did not resolve.

quality-tooling (active): lint.lg with R1-R6, including why R5 is segregated and
never gated and why R1 covers .lg only; quality.lg and its cost catalog; and
spec-evidence, with the LG_SOURCE_PATHS=scripts prefix its helper namespaces
need.

io-host-decoupling's "peer capabilities follow the same shape" line now links
glplat as the shipped instance of exactly that.

## [2026-10-17] update | typed arrays lower natively (#1057, #1058, #1060)
typed-arrays (active -> stable): rewritten for the merged array stack. The
struct now keeps one typed slice per kind, so the AtFloat64-style accessors
inline; the lattice has [:array K], declared by constructors and ^doubles-style
hints, never inferred; a hinted sum-arr lowers to arg0.AtFloat64(i) on a
*vm.TypedArray with a native float64 accumulator, checked against lg-compile
output at 8673d88a. The old "what the lowering does: nothing" and "why it stops
there" sections described the pre-#1057 state and are replaced by the shipped
behaviour and what it still does not cover (boxed index, nested aget,
*ir-compile* bytecode, the vector half of #358).

go-backend: *vm.TypedArray joins the proven Go types; registry entries carry
lattice :param-types so an array param's kind is checked at the call site; and
qualified core heads (clojure.core/+, core/<) build as builtin ops since #1060.

stack-vm: 49 opcodes (lg -v at 8673d88a), the AGET/ASET family, and the
fast-opcode gate's core-var identity check from #1058.

## [2026-10-20] update | reader, pods, clojure-compat: data reading and tag policy at b82588292b
reader: unregistered tags now throw "No reader function for tag" (#985);
set literals read as sets (#736); read-string and read-all-string read data,
so metadata attaches to the value (#819); clojure.edn takes :readers,
:default and :eof (#986); a #! first line is skipped (#967); #go moved to
pkg/gofragments (#768). The lg -e transcripts were re-run at b82588292b.

pods: the protocol is bencode over stdio, not EDN lines; only load-pod and
invoke exist; EDN replies decode with the pod's readers (#987); no timeout,
allowlist or resource limits are implemented.

clojure-compat: *default-data-reader-fn* and the no-handler throw, the edn
options, exact JSON integers (#995), fn-literal sharing (#1009) and
reflection warnings (#964).

## [2026-10-20] update | perf-ratchet, docs-perf-ratchet, quality-tooling at b82588292b
perf-ratchet and its source page: the pre-push bench-ratchet gate runs only
when the pushed range touches the IR/VM closure (#952); a forced update keeps
worse allocs/bytes and is gated on the global bar unless -accept-deterministic
is passed (#930); BENCH_WRAP wraps ratchet runs in caffeinate on macOS (#911);
the bench-ratchet tool itself still runs in opt-in PR CI and on main.

quality-tooling: quality.lg needs LG_SOURCE_PATHS=scripts when run by hand
(the Makefile sets it), --generated needs the lowered tree to exist, lint
--gate takes kinds, and make lint runs the comment linter (#917). Checked by
running the scripts at b82588292b.

## [2026-10-20] update | build and compile pages: lg compile, lgb format, entry frame at b82588292b
lg-compile, go-backend, compile-paths, guide-usage: `lg compile` is the
shipped native build (#977, with -module/-import from #1016 and #1037);
scripts/lg-compile is a shim over lg.compiler; ^:dynamic and ^:redef defns
are not direct-linked (#1017); Go overrides keep the existing Var (#1006);
the entry frame carries the compiler (#1008). lg-compile and lg compile runs
at b82588292b confirmed the output lines.

compile-paths: the ir-stress census was re-measured at b82588292b (lower 87%,
335/2658 failing; lower-go 0/2658) alongside the dated 2026-07-24 figures,
and the :try fallback transcript now shows the #error map it prints.

lgb-bytecode-format: typed constants (#1061), NS ranges and lazy namespace
decode (#984), new tag IDs. op-catalog: #994 removed the load-time prints.
lgx-build-model: os/exec* gives the child a tty only on main (#956, observed);
lgx 0.1.0-rc2 has no `repl` subcommand. pr-native-entry-gate: the make target
delegates to make test (#959). wasm-compilation and guide-usage: lg -w writes
index.html (8.4 MB for a small app) plus coi-serviceworker.js, and the default
shell loads xterm.js from a CDN, so the page is not self-contained.

## [2026-10-20] update | concurrency-model, namespaces-and-vars, value-representation at b82588292b
concurrency-model: cancellation is the Cancelled condition (#924): sleep, <!
and >! raise it, alts! returns nil, and go* absorbs it; conveyance goes
through ec.Child() and the scope.

namespaces-and-vars: Intern keeps the existing Var (#1020); host-class
namespaces refer clojure.core (#974); var metadata carries :ns (#863); the
core-shadow warning fires (re-run at b82588292b).

value-representation: NativeFn boxes the fast call shapes in one allocation
(#1001); numeric ops no longer read operands through Unbox.

## [2026-10-20] update | testing-conformance at b82588292b
The TAP reporter exists (pkg/rt/core/test/tap.lg, #863); JUnit output and an
`lg test` command are still absent (lg -h at b82588292b lists none). Added the
experimental go test adapter (#936) and the conformance spec (#793).

## [2026-10-20] update | freshness: 21 stable pages re-checked against let-go b82588292b
Twenty pages that check_wiki flagged as possibly stale (stable, and either
updated before v1.13.0 or carrying no commit pin) were audited claim by claim
against nooga/let-go main at b82588292b, corrected where the source differs,
and pinned to that commit. Each edit was checked twice by a separate reader.
Corrections include: exec-context's native-fn call-site counts (121 lines in 17
files, not 196 in 57); bytecode-lowering's tail-call fusion attributed to
b3f68d62d, the merge commit of #649 (extracted from #625, which closed
unmerged), and the single-use fn-literal rule to #975;
block-interface-and-liveness's ceilings cited to
test/ir_lower_stack_discipline_test.lg instead of the ir-stress baseline file.

wasm-compilation and xsofy (#20): the go command and wasm_exec.js come from the
same GOROOT (#837); a cached or relocated lg falls back to the active go on
PATH; inline and external (-w-wasm external) output; the LetGoHost API;
xsofy's external-WASM deployment links back to the page.

## [2026-11-14] update | lgb-bytecode-format: the opcode-set check at c0a93f0d
#1058's OP_AGET/OP_ASET change the opcode-set signature (47 to 49), so main
and v1.13.0 reject each other's bundles; checked both ways with lg -c and
lg -z -c. The CapTypedConstants bullet no longer says bit-clear bundles load
on older runtimes. Added the migration registry (#407), which has one entry.

## [2026-12-14] update | stale facts: generated.sums, async helper scope, toolchain at 1b7a2ccd
generated-artifacts, perf-ratchet and the regenerating-generated-artifacts
source page still described pkg/rt/generated.sums and the merge.sums driver;
nooga/let-go#1162 retired both and #1168 deleted the file, so freshness reads
generated.manifest alone. concurrency-model said the async helpers spawn into
the root scope; since #1141 they spawn through the caller's scope, with
timeout's timer daemon the one exception. entities/let-go cites go.mod at
1b7a2ccd, toolchain go1.27.5 (#1165).
## [2026-12-14] update | build and IR pages at let-go main 1b7a2ccd
Twelve pages were brought up to nooga/let-go main at 1b7a2ccd (2026-12-13),
which no release carries yet, so each addition says "on main" and names its
commit. Everything was read at that commit; the two ir-stress censuses were
not re-run, and their counts are quoted from the committed baseline files.

lg-compile, wasm-compilation, bytecode-compiler, go-backend: lg compile lowers
only the named files by default, and -whole-program follows requires within
the program's source roots (#1130); lg compile -w links the lowered program
into a web build through a child lg -w -entry-frame-entry (#1134, #1129); the
entry-frame compile also omits (apply -main ...) (#1132); a no-ns entry file
is stamped with the namespace it runs in, so -main runs once (#1159).

runtime-image, lgb-bytecode-format: load-bundle and the bundle table of
deferred namespaces (#1146); DecodeBundle decodes a deferred main namespace.

bytecode-lowering, compile-paths, block-interface-and-liveness: ir.lower
legalizes a private copy of the IR with legalize-for-stack!, lowers :try and
:div, and retries a junk-below mismatch with the join normalized to OP_RECUR
(#1149); the bytecode baseline is 0 of 2680 (captured 2026-11-28) and the
lower-go baseline 0 of 5336 fn bodies under strict-structured mode (captured
2026-11-29). A single-use value is emitted at its use (#1153). The var-load
effect rule lost its callee-only exemption and gained :try and :dot. The
fallback transcript in compile-paths now has a 1b7a2ccd run: the try form
lowers, and a raw (. p px) is what still falls back.

structurize: loops whose exit arms rejoin take the join as their exit, capped
by *max-exit-copy-insts* (#1152).

ir-passes, type-inference, go-backend: infer-arg-types types a param :int from
bit ops (#1138) and [:dtype T] from a single-owner field read, which lowers as
a native *T param with guarded callers (#1157); legalize has one threading
driver (#1150); constfold identities need proven numbers and the (* x 0) fold
is gone (#1076); DCE and LICM leave an op that may raise in place and CSE
removes the duplicate it merges (#1149).

## [2026-12-28] update | pages checked against let-go main at e69be8ff
ir-passes: the default pass list has three branch-folding entries (#1087),
which do not trust an inferred type that rests on an argument's, and the
pipeline's line references are re-pinned. type-inference: a declared return
type on a self-call is a guess the body confirms; *infer-self-returns* is off
by default. go-backend, lg-compile, compile-paths: a single-arity direct-callable
function with typed params gets a guarded override on its var when every param
can be guarded (no integer params) and its result can be returned as a
vm.Value; multi-arity ones stay on bytecode through the var (#1184).
io-host-decoupling: the audio seam is on main (#1089, #1107, #1115, #1127),
with an oto backend natively and an AudioWorklet backend under lg -w -w-audio.
structurize: #574 re-checked, open.
