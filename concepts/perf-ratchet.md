---
type: Concept
category: concept
title: "Performance Ratchet"
description: "How let-go catches regressions without same-machine benchmarking: the anchor-normalized bench-ratchet, its one-way baseline, the deterministic allocation bars, the lowering-coverage and lowering-shape ratchets, and where each one gates."
tags: [tooling, vm, compiler, runtime]
resource: "https://github.com/nooga/let-go/blob/main/docs/perf/ratchet.md"
sources:
  - "doc: nooga/let-go docs/perf/ratchet.md (last-verified 2026-08-04), scripts/ir-stress.md @ 0911118, 2026-09-05"
  - "repo: nooga/let-go cmd/bench-ratchet, docs/perf/{baseline.json,ir-stress-baseline.edn}, .pre-commit-config.yaml, Makefile, .github/workflows/perf-timeline.yml @ 0911118, 2026-09-05"
  - "pr: nooga/let-go#561/#564 (median sampling), #740 (per-release baseline), #780 (deterministic rebaseline, Go 1.26.5 baseline, pre-push gate), #579 (lowering-shape ratchet), #795 (bench-baton, merged 2026-09-19), #794 (PrepareCall allocation-free, merged 2026-09-06 as 3ae0a08); issue #791 (the regression the gate caught, still open), 2026-09-05"
  - "pr: nooga/let-go#900 (deterministic metrics judged by newest provenance, not the global minimum) merged 2026-09-19 @ 827ef18ba, 2026-09-20"
  - "repo: nooga/let-go docs/perf/ratchet.md (-force, When the pre-push gate runs, Usage), cmd/bench-ratchet/main.go (allocBudget, forced-update global bar), cmd/ratchet-scope, scripts/bench-ratchet-if-affected.sh, .pre-commit-config.yaml:154-175, Makefile:284-290 (BENCH_WRAP), docs/perf/ir-stress-baseline.edn, docs/perf/ir-stress-bytecode-baseline.edn, docs/perf/historical/ @ b82588292b, 2026-10-19"
  - "pr: nooga/let-go#952 (pre-push bench-ratchet scoped to changes that can move it, 436b407d8), #930 (forced update gated on the global deterministic bar, 39b189efc), #911 (BENCH_WRAP, caffeinate by default on macOS, 680c1328a), #974 (ir-stress baseline at zero failures, ed1258f10), #927 (v1.13.0 release baseline frozen, f4497d032), #780 (forced rebaseline reset the deterministic bars, 87579506d), 2026-10-19"
  - "repo: nooga/let-go cmd/ratchet-scope/main.go (generated.manifest in the scope list; generated.sums removed by #1162) @ 1b7a2ccd, 2026-12-14"
  - "repo: nooga/let-go docs/perf/{ir-stress-baseline,ir-stress-bytecode-baseline}.edn (totals and capture dates only) @ 1b7a2ccd, 2026-12-14"
created: "2026-09-05"
updated: "2026-12-14"
status: stable
---

# Performance Ratchet

let-go has three ratchets, and they share one rule: the bar only moves one way. A benchmark that gets faster tightens the baseline; a benchmark that gets slower fails the gate until someone explains it. The word covers a timing ratchet (`bench-ratchet`), a lowering-coverage ratchet (`ir-stress-gate`), and a lowering-shape ratchet (a test that pins instruction counts). The first two are gated by pre-push hooks: the timing gate runs only when the pushed range can change what it measures, and the lowering-coverage gate is not in CI (see [Where it runs](#where-it-runs)). The `bench-ratchet` tool itself also runs in CI workflows (`perf-pr.yml`, `perf-wasm.yml`, `perf-timeline.yml`, `perf-release-baseline.yml`). The shape ratchet is a test in `test/`.

## bench-ratchet: anchor-relative timing

The problem it solves is that CI does not run on the hardware developers benchmark on. `cmd/bench-ratchet` therefore reports every benchmark as a multiple of a frozen calibration loop, `BenchmarkRatchetAnchor` in `pkg/vm`, which has no allocations and no project code. That ratio is roughly stable within a CPU family, so a baseline captured on one machine still flags a regression on another, and `benchstat`'s two-runs-on-one-machine model is not needed for the gate (it still composes for same-machine investigation).

Two phases, separately invokable:

1. **capture** runs `go test -bench` per package and streams each result as one JSON line to a `.jsonl` file, fsynced as it goes, so a later benchmark that hangs cannot lose the earlier results.
2. **aggregate** normalizes against the anchor and writes `docs/perf/baseline.json`. `check`, `update`, and `show` are wrappers over capture then aggregate; `snapshot` writes an immutable timeline file instead.

The check is, per benchmark, `delta = current.ratio_to_anchor / baseline.ratio_to_anchor - 1`, with a default budget of 5%: over budget is a regression and a non-zero exit, under is improvement, a benchmark in the baseline but not the run is `MISSING`, and one in the run but not the baseline is `NEW`. Sampling discards warmup and takes the median (#561, #564), and the report warns when the anchor itself drifted.

The default scope is narrow on purpose: the anchor; the Clojure test-suite exec and total benchmarks under three variants (bytecode, IR-compiled bytecode, and `gogen_ir`); `BenchmarkIRCompile` under two; and `BenchmarkInitFromLGB`, the one `pkg/compiler` benchmark gated, for core-bundle decode and replay. The broad `pkg/compiler` and `pkg/bytecode` fleets are excluded so a slow compile change does not trip a runtime gate. `-full` adds the whole `pkg/vm` fleet for a manual deep dive.

### Deterministic bars

Allocations and bytes per operation do not depend on the machine, so they are gated as absolute bars at a fixed 2% (`allocBudget` in `cmd/bench-ratchet/main.go`), the bar #791 reports `IRCompile` bytes/op crossing. Since #900 the reference per benchmark is the entry with the newest provenance among the profiles that carry it (its `best_since` stamp, else the profile's `captured_at`), ties broken by the minimum so the bar still ratchets within one commit, and the regression line names the commit its reference came from. It was the global minimum across every profile before that, which compared today's code against whichever tier happened to allocate least, however old: a stale `amd64` row held 7,041 allocs/op for `InitFromLGB` while every newer row held 13,995 to 26,428, so main measuring 11,900 was reported as +69%. #780 made a forced rebaseline reset these bars too. #900 (`827ef18ba`) reversed that: a forced update keeps any stored deterministic value it measured worse, and #930 (`39b189efc`) also checks each metric against the global newest-provenance bar, so a forced timing recapture cannot raise the bar every profile is measured against. The rejection prints `NOT ACCEPTED` with the kept value and the commit it is from (`docs/perf/ratchet.md`, `-force`); the printed line does not say which of the two bars tripped.

### The baseline and the ratchet

`baseline.json` (version 2) holds one profile per machine key: the anchor's sampled `ns_per_op`, and per benchmark the raw numbers for same-machine eyeballing plus `ratio_to_anchor`, which is what `check` compares. `make bench-ratchet-update` merges rather than overwrites: each `(benchmark, metric)` becomes the minimum of baseline and current, so a faster run is adopted, a slower one is pinned at the baseline and reported, a new benchmark is adopted as is, and a benchmark missing from the run is kept so a rename cannot release its bar. `-force` writes current timing as it is, regressions included, but it does not bypass the deterministic bars: allocs/op and bytes/op keep their stored value when the forced measurement is worse (see [Deterministic bars](#deterministic-bars)). Recording a worse allocs/op or bytes/op takes the explicit `-accept-deterministic` flag, meant for a justified regression, and the default never sets it. The doc's rule is that a forced rebaseline needs a paper trail and must not ride along with the change being measured (`docs/perf/ratchet.md`, `-force`).

The active baseline is seeded from CI (`seed-baseline`). Since #684 (merged 2026-09-07, `a6763e77`) it reduces a window of the five most recent amd64 snapshots per explicit machine key (`-seed-window`) to a median in ratio space, rather than trusting the newest one: one snapshot is one CI run, and seeding from it set a fifth of the floors from a single observation. A key with fewer than three snapshots is skipped (`-seed-min-window`); a snapshot whose ratios sit off the rest of its window is rejected as a mixed capture, but one whose anchor merely drifted is kept, because the anchor exists to divide host speed back out. `captured_at_sha` names the newest surviving snapshot. The result is merged with the existing Apple M3 profile so local gating stays free of runner noise. Apple M1 virtual runners are excluded on purpose after #651 found 27% of their benchmark entries moving more than 10% between reps of identical code (4 to 5% on the amd64 runners); they fall back to deterministic-only gating. `docs/perf/historical/` holds two frozen files, `v1.8.0.json` and `v1.13.0.json`; #740 added `perf-release-baseline.yml`, which freezes `historical/<tag>.json` on every `v*` tag through an auto-opened PR, and #927 (`f4497d032`) froze the `v1.13.0` release baseline. Tags between them, and v2.0.0 to v2.0.2 after v1.13.0, have not been frozen. `-baseline docs/perf/historical/v1.8.0.json check` answers "how far have we drifted since that release" with no ratchet logic involved.

### Where it runs

| Where | What |
|---|---|
| pre-push (`.pre-commit-config.yaml:154-161`, `always_run`) | `scripts/bench-ratchet-if-affected.sh`, which asks `cmd/ratchet-scope` whether the pushed range touches the IR or the VM and their transitive Go dependency closure, `pkg/rt/generated.manifest` (and `generated.sums` until #1162 retired it), `go.mod`, `go.sum`, `mise.toml`, or `test/compat` and the clojure-test-suite submodule. If so it runs `make bench-ratchet`; if not, it skips the run. An undeterminable range, a scope-tool failure, or any ambiguity runs the ratchet. The reason is that a runtime, generated-bundle, or policy change can regress a metric with no benchmark file in the diff (#780, narrowed by #952 `436b407d8`; `docs/perf/ratchet.md`, "When the pre-push gate runs") |
| PR CI, opt-in | `perf-pr.yml` runs the A/B only when the PR carries the `perf` label and touches `pkg/**` or `cmd/**` |
| `main` | `perf-timeline.yml` snapshots every non-docs push to the `perf-data` branch; `pages.yml` fetches that branch on deploy and renders the "are we fast yet" page with `cmd/perf-page` from the committed baseline, the historical files, and the timeline |

A run needs a quiet machine. `cmd/bench-baton` (#795, merged 2026-09-19) is a per-machine lease with an exclusive `bench` lane and a concurrent `build` lane, so a test suite running beside the ratchet cannot produce a number the gate mistakes for a regression.

Separately, every `make` target that runs `bench-ratchet` prefixes the command with `$(BENCH_WRAP)` (`Makefile:284-290`). It defaults to `caffeinate -is` where `caffeinate` exists, so the machine cannot idle-sleep mid-capture and move the anchor (#911, `680c1328a`). `BENCH_WRAP= make bench-ratchet` runs bare. `systemd-inhibit` is deliberately not the Linux default, because CI runners and headless servers do not idle-sleep and the inhibitor lock can be refused over SSH or in a container (`docs/perf/ratchet.md`, Usage).

### What it caught

#791 is the worked example. After #780 recaptured the baseline on 2026-09-02, the pre-push gate went red on `main` itself. Bisecting on an M3 attributed it: #727's `PrepareCall` allocates an argument slice, a frame, and a struct on every `reduce`, about 1,900 extra allocations per `BenchmarkIRCompile` iteration (+2.4% bytes/op, over the deterministic bar), and #723 and #730 each added several percent of time to both compiler benchmarks. #794 (merged 2026-09-06, 3ae0a08) removed the `PrepareCall` allocations for native fold loops. The same report recorded two false positives worth knowing: macOS Low Power Mode moved the anchor 74%, so `pmset -g | grep lowpowermode` is the first check when the anchor shifts on the same machine class; and the bytes/op bar is not architecture-dependent, since an amd64 build under Rosetta allocated the same as arm64.

## ir-stress-gate: lowering coverage

The second ratchet measures what the IR pipeline can lower, not how fast it runs. `scripts/ir-stress.lg` drives every shipped, test, and example `.lg` through a backend and buckets each `defn`; `docs/perf/ir-stress-baseline.edn` records the failure count (0 of 5336 function bodies for the Go path at 1b7a2ccd, captured 2026-11-29 under strict-structured mode; it was 0 of 2,596 on 2026-09-27, after #974 `ed1258f10` brought it to zero failures and made the gate accept a zero-failure baseline. The totals are not comparable, since #1152 changed the census to count per arity) and `make ir-stress-gate` fails when failures grow or the corpus total drifts. The bytecode path has its own baseline, `docs/perf/ir-stress-bytecode-baseline.edn`, and gate (`ir-stress-bytecode-gate`), which records 0 of 2680 failing at 1b7a2ccd, captured 2026-11-28 after #1149 closed the path. Its note keeps the first capture, 496 of 2,468 failing on 2026-08-04. That baseline was added in `9290bcb23` (`feat(ir): *ir-compile-strict* + a bytecode-path coverage census`). An earlier revision cited #580 for it, but no commit at b82588292b carries that number. Rebaselining is tool-maintained (`make ir-stress-rebaseline`, never hand-edited) and only tightens; the file's own note says a loosening is always a real regression. It runs pre-push, and deliberately not in CI, because it takes about a minute. See [compile paths](compile-paths.md) for the modes and buckets.

## The lowering-shape ratchet

The third pins the shape of what the bytecode backend emits. `test/ir_lower_stack_discipline_test.lg` (#579) asserts upper bounds on instruction count and `DUP_NTH` count for two fixtures (`fib` at most 23 instructions and 4 `DUP_NTH`; a `loop`/`recur` sum at most 18 and 8; the direct compiler's 18 and 16 with no shuffle are the targets), and that ordinary var loads are re-emitted per use. Upper bounds rather than equalities, following the other two: an improvement passes with room, then the numbers tighten in the same commit.

## Citations

**Resource:** [docs/perf/ratchet.md](https://github.com/nooga/let-go/blob/main/docs/perf/ratchet.md): architecture, baseline format, check semantics, seeding, `-force` policy  
**Related:**
- [cmd/bench-ratchet](https://github.com/nooga/let-go/tree/main/cmd/bench-ratchet): the tool
- [docs/perf/baseline.json](https://github.com/nooga/let-go/blob/main/docs/perf/baseline.json), [docs/perf/ir-stress-baseline.edn](https://github.com/nooga/let-go/blob/main/docs/perf/ir-stress-baseline.edn), and [docs/perf/ir-stress-bytecode-baseline.edn](https://github.com/nooga/let-go/blob/main/docs/perf/ir-stress-bytecode-baseline.edn): the committed baselines
- [scripts/bench-ratchet-if-affected.sh](https://github.com/nooga/let-go/blob/main/scripts/bench-ratchet-if-affected.sh) and [cmd/ratchet-scope](https://github.com/nooga/let-go/tree/main/cmd/ratchet-scope): the pre-push scope check
- [.pre-commit-config.yaml](https://github.com/nooga/let-go/blob/main/.pre-commit-config.yaml): the `bench-ratchet` and `ir-stress-gate` pre-push stages
- [.github/workflows/perf-timeline.yml](https://github.com/nooga/let-go/blob/main/.github/workflows/perf-timeline.yml): timeline snapshots on `main`
- [scripts/ir-stress.md](https://github.com/nooga/let-go/blob/main/scripts/ir-stress.md): the coverage harness
- PRs and issues: [#561](https://github.com/nooga/let-go/pull/561), [#564](https://github.com/nooga/let-go/pull/564) sampling; [#740](https://github.com/nooga/let-go/pull/740) per-release baseline; [#780](https://github.com/nooga/let-go/pull/780) deterministic rebaseline and pre-push gate; [#952](https://github.com/nooga/let-go/pull/952) pre-push scope; [#900](https://github.com/nooga/let-go/pull/900) keep-worse rule for forced updates and the newest-provenance bar; [#930](https://github.com/nooga/let-go/pull/930) forced-update global bar; [#911](https://github.com/nooga/let-go/pull/911) `$(BENCH_WRAP)`; [#927](https://github.com/nooga/let-go/pull/927) v1.13.0 release baseline; [#974](https://github.com/nooga/let-go/pull/974) ir-stress baseline at zero failures; [#579](https://github.com/nooga/let-go/pull/579) shape ratchet; [#795](https://github.com/nooga/let-go/pull/795) bench-baton; [#791](https://github.com/nooga/let-go/issues/791) the caught regression; [#651](https://github.com/nooga/let-go/issues/651) CI noise measurement

See also: [Compile Paths](compile-paths.md), [Stack VM](stack-vm.md), [IR Optimizations](ir-optimizations.md), [let-go](../entities/let-go.md)
