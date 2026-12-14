---
type: Concept
category: concept
title: "Bytecode Lowering"
description: "How ir.lower turns an optimized IR function into stack bytecode: source-order emission with stable slots and DUP_NTH for reuse, cheap-load re-emission, junk-below accounting and the agreement rule, RPO emission order, tail-call fusion, the def+name* seam, and the shape ratchet that pins what it emits."
tags: [compiler, bytecode, vm]
resource: "https://github.com/nooga/let-go/blob/main/pkg/rt/core/ir/lower.lg"
sources:
  - "repo: nooga/let-go pkg/rt/core/ir/lower.lg, pkg/rt/core/core.lg (defn), test/ir_lower_stack_discipline_test.lg @ 0911118, 2026-09-05"
  - "pr: nooga/let-go#579 (var-load re-emission + shape ratchet), #648 (block-junk agreement, RPO, deferrable-branch guards), #649 (tail-call fusion, merged 2026-08-18 as b3f68d62d, extracted from #625, which closed unmerged), #647 (def+name* seam), #580 (*ir-compile-strict* + bytecode census), #779 (fn-template consts are not rematerialised, merged 2026-09-06 as a32767d), #975 (single-use fn literals, reemittable-at-use?, b18b1fde3, 2026-10-06), 2026-09-05"
  - "repo: nooga/let-go pkg/rt/core/ir/lower.lg, pkg/rt/core/ir/data.lg, pkg/rt/core/ir/ops.lg, pkg/rt/core/ir/passes/pipeline.lg, pkg/rt/core/ir/lower_go.lg, pkg/rt/core/core.lg (defn), pkg/ir/ir_ops.lg, test/ir_lower_stack_discipline_test.lg, test/ir_tailcall_fusion.lg, test/ir_def_namestar_seam_test.lg @ b82588292b, 2026-10-20"
  - "repo: nooga/let-go pkg/rt/core/ir/lower.lg, pkg/rt/core/ir/passes/legalize.lg, pkg/rt/core/ir/data.lg, docs/perf/ir-stress-bytecode-baseline.edn, docs/perf/microbench/README.md, pkg/ir/lisp_bytecode_size_test.go, test/ir_lower_stack_discipline_test.lg @ 1b7a2ccd, 2026-12-14"
  - "pr: nooga/let-go#1149 (every corpus form lowers to bytecode: :try, :div, legalize-for-stack!, join normalization, 8e4105d0), #1150 (one far-operand scanner and threading driver, b15c2c7e), #1153 (single-use values emitted at their use, da4e1b01), 2026-12-14"
  - "run: lg dev (1b7a2cc) at nooga/let-go 1b7a2ccd, 2026-12-14 (:dot fallback transcript)"
created: "2026-09-05"
updated: "2026-12-14"
status: stable
---

# Bytecode Lowering

`ir.lower` (`pkg/rt/core/ir/lower.lg`) is the bytecode backend of the [IR path](compile-paths.md). `pkg/rt/core/ir/passes/pipeline.lg` calls `(lower/lower (optimize-fn spec-ir))` and the result is a `vm.CodeChunk` for the [stack VM](stack-vm.md). The file header describes the lowerer as a Lisp port of the Go `pkg/ir/lower.go`, structured function-for-function so a parity test can drive iteration to byte-identical output with Go `ir.Lower`. At b82588292b `pkg/ir/lower.go` is not in the tree; the non-test files in `pkg/ir` are `defop_spec.lg`, `ir_bridge.lg`, `ir_data.lg`, `ir_ops.lg`, `op_exports.go`, `op_generated.go` and `op_lookup.go`. The header cites `docs/superpowers/specs/2026-05-22-retire-pkg-ir.md`, which is not in the tree at this commit.

Three changes landed on `main` after b82588292b and are described below as of 1b7a2ccd (no release carries them yet): `lower` legalizes a private copy of the IR before lowering it and lowers `:try` and `:div` (#1149), the legalize pass runs one threading driver for both of its entry points (#1150), and a single-use value is emitted at its use (#1153). With #1149, `docs/perf/ir-stress-bytecode-baseline.edn` records 0 failures of 2680 forms (captured 2026-11-28); [compile paths](compile-paths.md) has the earlier counts.

## Strategy

The header of the file states the strategy:

- Body-emit every node in source order and record a stable stack slot at each definition site. `emit-inst!` sets the slot for any op with stack-out 1.
- A multi-use value lands at its slot and later uses `DUP_NTH` from there (`materialize!`, the tracked-slot path). A single-use value that is already on top of the stack at its last use is consumed in place (`refs-at-top-last-use?`, `consume-refs-in-place!`).
- Since #1153, some single-use values are not emitted where they sit. They are emitted at their one use, operands first; see [Sinking single-use values](#sinking-single-use-values).

Cheap loads are `Const`, `LoadArg`, `LoadVar` and `LoadClosed`, the rows with `cheap?` set in the op catalog (`pkg/ir/ir_ops.lg`). The body walk skips a cheap load unless it is a set!-target var, a var load that crosses an effect (see [Cross-block references](#cross-block-references)), or `should-body-emit-cheap?` returns true. That function decides as follows:

- A function literal (a `:const` whose aux is a `:fn-template` or `:multi-fn-template`) with more than one use is body-emitted once, and each reuse is a `DUP_NTH`. It is not re-run per use, because `template-value` would produce a distinct `*vm.Func` for each reference (source comment). Since #1149 the literal's constant index is also interned once per lowering (`fn-literal-const-index!`): the use count counts users, not uses, so `(f g g)` has one user and can re-emit the literal twice, and each emission must load the same `*vm.Func`. The multi-use rule dates from #779 (merged 2026-09-06 as a32767d). A single-use function literal is also body-emitted, unless its block ends in `:branch-if`; that single-use rule comes from #975 (b18b1fde3, 2026-10-06), because a pinned value under the test would reach the two successors at different depths.
- Any other cheap load with more than one use is not body-emitted; `materialize!` re-emits it at each use.
- A single-use cheap load is body-emitted when its one user's first reference is that value, or when the value is used only as a branch argument. Otherwise it is re-emitted at its use.

Operand materialization (`materialize!`) has four paths at 1b7a2ccd: the value is already on top at its last use (nothing emitted); the value is tracked on the stack (`DUP_NTH` from its slot); the value was sunk, in which case it is emitted here through `emit-inst!`; or the value is untracked, in which case a cheap load is re-emitted and any other op throws `not on stack for materialize`. The sunk path was added by #1153.

Branch terminators have one fast path, in `materialize-branch-args!`: when the branch args already occupy the top `argc` slots in order, they are consumed in place. Otherwise every arg is materialized to the top in order, and the values left below are junk that the branch lowering drops. A `:branch` emits `OP_RECUR` when its drop count is positive, or when the current block has junk and the target either was recorded with junk 0 or is in the lowering's `:normalize` set (see the agreement rule below). Otherwise it emits `OP_JUMP` when the target is not next in emission order, and emits nothing when the target is next (`emit-jump!`). A `:branch-if` emits `BRANCH_F` to its false target and falls through to the true target when that target is next in emission order (`emit-jump!`).

For a `:branch-if`, the condition is emitted after the branch args (its emission is deferred past the body walk) when all of these hold: it is not a `:block-arg`, its only user is the terminator, and it is not itself one of the terminator's branch args (`deferrable-branch-if-cond?`). `BRANCH_F` then pops the condition from the top.

A `:pop` is a marker that decrements its operand's use count. Since #1153, when that leaves the operand dead on top of the stack, the body walk emits a `POP` and frees the slot.

The lowerer's state is one atom holding a map; every mutation is a `swap!`.

## Sinking single-use values

Before #1153 (commit da4e1b01) the body walk emitted every instruction where it sat in its block. A value used once took its own slot and its user copied it back up with `DUP_NTH`. A loop's recur arguments were computed first, so each was copied to the top and the originals were dropped. The commit message gives `sum-squares` as 15 instructions per iteration against the default compiler's 12.

`sink-set` now decides, in one pass over a block, which instructions to emit at their use. The body walk skips a sunk instruction, and `materialize!` emits it when its user asks for it, operands first, which is the tree shape the default compiler emits.

- **Which ops.** `sinkable-ops` holds the arithmetic and bit ops, the unchecked arithmetic ops, `:quot`, `:div`, the comparisons, `:eq`, `:inc`, `:dec`, `:bit-not` and `:call`. A single-use cheap load can also be part of a sunk tree unless it is a pinned var load (a set!-target load or one live across an effect).
- **The condition.** Each instruction emitted in place covers a contiguous run of emission events. It sinks into its user only when it has one use and that run ends where the user's later operands begin (`sink-step`). A multi-use operand has to precede the sunk suffix.
- **The invariant.** The section comment states it: every instruction that emits code, sunk or not, runs in the same relative order as in the block, so no effect and no throw moves past another. Replayable loads count as events, so a callee var load stays ahead of an argument that redefines the var (commit message; `TestBytecodeSinkPreservesCalleeEvaluationOrder` in `pkg/ir/lisp_bytecode_size_test.go`).
- **Terminators.** The operands of a `:branch` (its branch-target args) and of a `:return` that is not a fused tail call can sink into the terminator.

`docs/perf/microbench/README.md` records the effect on its five kernels: before sinking, IR-lowered loops ran about 6% slower than the default compiler's, and with sinking they run about level; `try` regions, which are built as closures, stay about 30% slower. Those are the README's figures and were not re-run for this page.

## Junk below and the agreement rule

Each block carries a "junk-below" count: the values still on the runtime stack beneath its parameters at entry. A `:branch-if` records, for both of its targets, junk equal to the lowerer's stack pointer plus the current block's junk, minus one for the popped condition, minus the target's parameter count. A clean `:branch` records the current block's junk. A `RECUR` edge records zero, because `OP_RECUR` rebuilds the stack from scratch. `bump-max-stack!` adds the junk to the lowerer's stack pointer to raise the chunk's `max-stack`. A final guard in `lower` adds the largest block-parameter count to `max-stack`.

`record-block-junk!` requires every predecessor edge that reports junk for a block to report the same value. These edges are a clean `:branch` (the current block's junk), both targets of a `:branch-if`, and a RECUR edge (zero). The junk is baked into the target's `OP_RECUR` drop counts (`ignore = drop-count - argc + cur-junk`), so a path entering with a different count over- or under-drops the stack, observed as `slice bounds out of range` underflows. The docstring states that the older rule took the maximum, which was harmless only while mismatching shapes could not lower at all. #648 introduced the agreement rule together with the RPO and deferral changes. A disagreement now throws `ir/lower: junk-below mismatch for block ...`, which aborts the function's lowering; the `defn` macro in `pkg/rt/core/core.lg` catches the exception and falls back to the direct compiler unless `*ir-compile-strict*` is set.

Since #1149 that throw is caught once more inside `lower` before it reaches the macro. Whether a `:branch` carries its junk (`JUMP`) or drops it (`RECUR`) is decided in emission order, so two predecessors of one join can disagree. On a mismatch in the function being lowered, `retry-block` names the join and `lower` lowers the function again with that block in the `:normalize` set, which makes every `:branch` into it that has junk use `OP_RECUR`. The retry repeats with a growing set. A mismatch on a block that is already normalized, or one raised while lowering an inner function's template, is rethrown. A function that lowers on the first attempt is emitted as before (source comment in `lower`).

Block emission follows reverse post-order from the entry block (`rpo-block-order`), so that every non-back edge points forward. Back-edge predecessors are exempt, and unreachable blocks are appended in id order. Successors are visited highest-id-first, so the order matches id order whenever id order was already valid. #648 rebaselined the coverage ratchet with 223 newly lowering forms and 79 more in the block-arg bucket (PR body), which trades coverage for soundness.

`check-branch-if-symmetric-args!` runs before lowering. It throws if a `:branch-if`'s true and false targets carry different branch args, because the lowerer places one arg shape under the condition.

## Legalizing for the stack

Since #1149, `lower` does not lower the IR it is given. It calls `legalize-for-stack!` (`pkg/rt/core/ir/passes/legalize.lg`) on `(atom @f)`, a copy, because the same IR may still go to the Go backend. The copy shares the `:types` and `:source-info` side tables and the constant pool with the original (source comment in `lower`).

The section comment in `legalize.lg` gives the reason. The stack lowerer addresses a value by its position on the current block's stack, and a block starts with nothing but its own params. Every value a block reads that is not re-emittable in place must therefore arrive as one of its params. That is stricter than the validator's rule, which lets a block-arg be read from any block it dominates and never inspects branch-target args. The Go backend binds values to Go variables and needs neither.

`legalize-for-stack!` does three things:

1. It drops block params nothing reads, with their in-edge args, and runs `dce` after each round until nothing changes (`prune-dead-params!`). A block entered from a `:branch-if` is skipped, because dropping an arg on one edge would break the symmetric-args precondition.
2. It threads every remaining far operand through fresh block args. An operand is far when it is defined in another block and `ir/reemittable-at-use?` is false for it (`stack-far?`). Both direct refs and branch-target args are scanned.
3. It throws if the entry block ended up with params. A use that its definition does not dominate walks the threading back to the entry block, which would give it a param no caller passes; the function falls back instead.

#1150 (commit b15c2c7e) made this pass and `legalize-fn!`, the one `optimize-fn` runs, share one driver, `thread-far-uses!`. The two differ only in the `far?` predicate and in whether branch-target args are scanned. The driver threads in one pass and then checks that no far operand remains, throwing if one does. Its docstring gives the argument that one round suffices: `compute-needs` gives a param to every predecessor of a block it threads into, except the definition's block, so each new edge arg is local to its block. The commit message says the change does not alter behaviour and that the lowered Go tree differs only in gensym numbering.

## try and div

Before #1149 `ir.lower` had no case for `:try`, and a function containing one fell back. `lower-try!` now lowers a `:try` whose closures (body, then optional handler, then optional finally) sit on top of the stack. It emits the direct compiler's `tryCompiler` layout, with the closures invoked instead of inline code: `TRY_PUSH`, the body invoked with no arguments, `TRY_POP` and a jump, a catch arm that invokes the handler with the error, a finally arm ending in `FINALLY_END`, and a `POP_N` that drops the closures and keeps the result (docstring of `lower-try!`). A `:try` with neither handler nor finally is a plain call of the body closure. `:div` lowers to `OP_DIV` (commit message).

The baseline's note records one gap outside the corpus: `:dot`, a raw `.` member form, has no bytecode lowering. At 1b7a2ccd:

```
$ lg -e "(do (require 'ir.passes.pipeline) (set! *ir-compile* true) (set! *ir-compile-verbose* true)
         (deftype P [px]) (eval '(defn g [p] (. p px)))
         (deref *ir-compile-fallback-log*))"
ir-compile: defn g fell back to direct compile: #error {:message "ir/lower: unsupported op for lowering: :dot", :data {:fn :lower :type let-go.lang.Keyword :value :dot}}
[[g "#error {:message \"ir/lower: unsupported op for lowering: :dot\", :data {:fn :lower :type let-go.lang.Keyword :value :dot}}"]]
```

## Cross-block references

`check-cross-block!` still runs in `lower-once`, after legalization. It rejects a use in a different block unless either the use is a terminator's branch-target argument (`is-terminator-branch-arg-use?`), or the definition is `reemittable-at-use?` in `pkg/rt/core/ir/data.lg`. That predicate accepts a cheap-load op except `:load-var` (the root is mutable) and except a function literal (it has identity; that exclusion is from #975). The function's own docstring still lists `:load-var` among the exempt ops; its body does not. A rejected use throws `ir/lower: cross-block use of value %N via direct Refs ... only branch-target args may cross blocks`. [Block interface and liveness](block-interface-and-liveness.md) covers why this rule exists and what would retire it.

Before #579 (merged 2026-07-22, "re-emit ordinary var loads instead of copying them"), `lower.lg` excluded every `:load-var` from cheap-load re-emission, so a var used twice was materialized once and copied per extra use. The PR body reports that the `:validate/cross-block-ref` bucket (8) retired, that ir-stress native-lowering failures went from 20 to 11, and that runtime was unchanged. Var loads are now handled by two rules in `lower.lg`:

- **Set!-target vars** (`load-var-snapshot?`) are materialized once, so two loads cannot straddle a `set!` and read different roots. The set! target is recognized both as a `:load-var` and as the Var-valued `:const` that `build-set!` emits (`var-key-of-ref`). `lower_go.lg` has the same `load-var-snapshot?` rule.
- **Loads live across an effect** (`load-var-crosses-effect?`) are materialized once. The effectful ops are `:call`, `:tail-call`, `:set-var` and `:def`, and since #1149 also `:try` and `:dot` (`ir-effectful-ops`): a `:try` runs its body and handler closures, and `:dot` can call back into let-go, so either can rebind a var. A cross-block use always counts as crossing. A same-block use counts only when an effectful instruction lies strictly between the load and the use. At b82588292b a load that was only the callee of a call (`callee-only-use?`) was exempt. #1149 removed that exemption: the default compiler loads the callee before evaluating the arguments, so a load re-emitted at a call after an effect would read a var the effect may have redefined (docstring of `load-var-crosses-effect?`).

Every other var load is re-emitted at each use, as the plain bytecode compiler does (`test/ir_lower_stack_discipline_test.lg`, `ir-lowering-var-loads-match-plain-compiler`). The test file's own comments give the failure cases for these rules: a load before a `set!` of the same var must read the pre-`set!` value, and a load before a call that `set!`s the var must read the pre-call root.

## Tail-call fusion

#649 (commit b3f68d62d, extracted from #625 [3/4], stacked on the RPO and block-junk fixes in #648) lowers a `:return` of a single-use `:call` as `TAIL_CALL`, so the frame is reused, instead of `INVOKE` followed by `RETURN`. The fusion applies only when the call is the last live instruction of its block (every later instruction in the block is `:invalid`), so skipping it in the body walk reorders nothing. The fused call's function and arguments are materialized, then `TAIL_CALL argc` is emitted, followed by a `RETURN` that is dead but kept for parity with the plain compiler. The IR models `try` bodies as inner closures, so a fusable call is never inside a guarded region of the frame that performs it.

`test/ir_tailcall_fusion.lg` covers bytecode/IR parity for tail calls, a shape check that a let-bound tail call emits `TAIL_CALL` and no `INVOKE`, and try-frame isolation (the try body is an inner function whose tail call is `TAIL_CALL`).
## The def+name* seam

`def` is a special form, so a grammar-style rule definition of the shape `(def NAME (name* ... (fn ...) ...))` never reaches the `defn` macro's IR hook (`test/ir_def_namestar_seam_test.lg`). #647 adds a def-side seam in the Go compiler (`maybeIRCompileDefFnArg`, per that test's header). For a top-level def whose value is a `name*`-wrapped single-arity fn, the seam calls `compile-def-fn-value` in `pkg/rt/core/ir/passes/pipeline.lg` and substitutes the compiled fn value for the fn form. `compile-def-fn-value` throws on a multi-arity fn form (`compile-def-fn-value: multi-arity fn form unsupported`), and the seam then falls back to the plain bytecode compile of the original form.

The seam is parity-preserving, so a test that only checks the result cannot show that it ran. The strict-mode test does: under `*ir-compile-strict*`, defining a `name*`-wrapped multi-arity fn throws, and the message names both `ir-compile-strict` and `multi-arity`. Without the seam, the same def would compile silently. #647 also unwraps return-hinted arity vectors (`^long [args]`) before testing for a single arity, aligned with #661.

## The shape ratchet

`test/ir_lower_stack_discipline_test.lg` pins what the backend emits, not only what it computes. It asserts upper bounds: `fib` at most 23 instructions and 4 `DUP_NTH`, and a `loop`/`recur` sum at most 18 instructions and 8 `DUP_NTH`. The file's comment records the plain compiler's figures as the targets, 18 instructions and 0 `DUP_NTH` for `fib` and 16 and 0 for the sum, measured 2026-07-19. A separate test, `ir-lowering-var-loads-match-plain-compiler`, checks that the IR path emits the same number of `LOAD_VAR` instructions as the plain compiler for `fib`. The file's comment says an improvement passes the bounds with room to spare and the numbers are then tightened in the same commit, following the discipline of the `ir-stress-gate` and `bench-ratchet` gates. See also the [perf ratchet](perf-ratchet.md).

The residual shuffle is emission order, per the test's comment: a call argument is computed before the callee is loaded, so the argument is copied above the callee and its original stays below as junk, which the trailing `RECUR` drops. The comment says closing the gap means scheduling operand materialization in consumer order (callee first, then arguments left to right), and tracks it as EPIC-018 (issue #575). #1153 did not change this test file; its bounds and its comment are the same at 1b7a2ccd as at b82588292b. #1153 added its own cases to `pkg/ir/lisp_bytecode_size_test.go` (`loop-tree` and `in-place-sibling`). `lower.lg` does not require `ir.structurize`; the [structured control tree](structurize.md) is consumed by the Go-source emitter in `lower_go.lg`.

## Citations

**Resource:** [pkg/rt/core/ir/lower.lg](https://github.com/nooga/let-go/blob/main/pkg/rt/core/ir/lower.lg): strategy header, `record-block-junk!`, `check-cross-block!`, `should-body-emit-cheap?`, `load-var-crosses-effect?`, `rpo-block-order`, `sink-set`, `lower-try!`, `retry-block`

**Related:**
- [pkg/rt/core/ir/data.lg](https://github.com/nooga/let-go/blob/main/pkg/rt/core/ir/data.lg): `reemittable-at-use?`, `fn-literal-const?`
- [pkg/rt/core/ir/passes/legalize.lg](https://github.com/nooga/let-go/blob/main/pkg/rt/core/ir/passes/legalize.lg): `legalize-for-stack!`, `thread-far-uses!`, `prune-dead-params!`
- [docs/perf/ir-stress-bytecode-baseline.edn](https://github.com/nooga/let-go/blob/main/docs/perf/ir-stress-bytecode-baseline.edn): the bytecode-path coverage baseline and its note
- [docs/perf/microbench/README.md](https://github.com/nooga/let-go/blob/main/docs/perf/microbench/README.md): the IR-path kernel timings before and after sinking
- [pkg/rt/core/ir/passes/pipeline.lg](https://github.com/nooga/let-go/blob/main/pkg/rt/core/ir/passes/pipeline.lg): the `lower/lower` call site and `compile-def-fn-value`
- [pkg/rt/core/ir/lower_go.lg](https://github.com/nooga/let-go/blob/main/pkg/rt/core/ir/lower_go.lg): the Go-source backend, which has the same `load-var-snapshot?` rule
- [pkg/ir/ir_ops.lg](https://github.com/nooga/let-go/blob/main/pkg/ir/ir_ops.lg): the op catalog with the `cheap?` column
- [test/ir_lower_stack_discipline_test.lg](https://github.com/nooga/let-go/blob/main/test/ir_lower_stack_discipline_test.lg): the shape ratchet and the var-load snapshot tests
- [test/ir_tailcall_fusion.lg](https://github.com/nooga/let-go/blob/main/test/ir_tailcall_fusion.lg): tail-call fusion parity and shape
- [test/ir_def_namestar_seam_test.lg](https://github.com/nooga/let-go/blob/main/test/ir_def_namestar_seam_test.lg): the def+name* seam and its strict-mode throw
- [pkg/rt/core/core.lg](https://github.com/nooga/let-go/blob/main/pkg/rt/core/core.lg): the `defn` hybrid fallback that catches an aborted lowering
- PRs: [#579](https://github.com/nooga/let-go/pull/579), [#648](https://github.com/nooga/let-go/pull/648), [#649](https://github.com/nooga/let-go/pull/649) (tail-call fusion, commit b3f68d62d), [#647](https://github.com/nooga/let-go/pull/647), [#580](https://github.com/nooga/let-go/pull/580), [#661](https://github.com/nooga/let-go/pull/661), [#779](https://github.com/nooga/let-go/pull/779), [#975](https://github.com/nooga/let-go/pull/975), [#1149](https://github.com/nooga/let-go/pull/1149), [#1150](https://github.com/nooga/let-go/pull/1150), [#1153](https://github.com/nooga/let-go/pull/1153)

See also: [Compile Paths](compile-paths.md), [IR Pipeline](ir-pipeline.md), [Stack VM](stack-vm.md), [let-go](../entities/let-go.md)
