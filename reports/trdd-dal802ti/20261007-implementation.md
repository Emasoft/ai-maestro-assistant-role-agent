# TRDD-DAL802TI — merge/split verbs refuse downward cross-scope pairs

Date: 2026-10-07 · Repo: `/Volumes/[REDACTED]/Code/AI-MAESTRO-JANITOR/ai-maestro-janitor` · Scope: `scripts/memgrep/src/` only

## CONCURRENCY FINDING (read first)

While this worker was dispatching, a concurrent agent implemented the same TRDD in the same repo
and committed it mid-flight:

- `b5e8ae5c` (11:21:07) `fix(memgrep): merge/split verbs refuse downward cross-scope pairs (TRDD-DAL802TI)`
- `2a600afb` (11:31:22) `fix(memgrep): cross-scope guard classifies canonical-then-raw (TRDD-DAL802TI)`

My early reads caught the pre-commit tree; by the time I could act, all substantive items below
were landed. This worker's contribution was verification plus one defect fix (§ defect fixed).
The concurrent agent was still iterating (a transient `// TEMP-DISABLED canonical fallback`
experiment broke the alias test at 11:38, reverted by 11:43); both source files were 4+ minutes
idle at final verification, and the final run is on the settled tree.

## Files changed (spec items → state)

1. **Guard relocation** — `guard_downward_cross_scope` moved from `mem_reference.rs` into
   `memory.rs` as `pub(crate) fn`, next to `scope_layer`/`downward_reason` it is built on.
   `mem_reference.rs` now calls `crate::memory::guard_downward_cross_scope` at both verb call
   sites (lines 173, 289). One shared guard, no per-file duplication. Note: the moved guard
   classifies canonical-then-raw (`canonicalize` when it exists, raw spelling fallback for
   split's not-yet-existing `--into`) — a deliberate improvement over the literal move the
   dispatch sketched, since a verbatim move would have failed open on every split (canonicalize
   always errors on a nonexistent destination).
2. **merge-mem-topic** — guard called in `cmd_merge_topic_cli` right after the same-page check,
   before `write_gate::acquire_two` (mem_merge.rs ~line 367), with a TRDD-DAL802TI comment.
3. **split-mem-topic** — same placement in the CLI path (mem_split.rs ~line 338), before
   `acquire_two`, with a TRDD-DAL802TI comment explaining the raw-path requirement.
4. **merge-mem-atom verdict: single-page, correctly needs nothing.** `MergeAtomArgs` (`--page`
   carries BOTH atoms, `--into` is an atom ID, not a path) — no second page is ever written, so
   no cross-scope pair is possible. Untouched.

## Regression tests (all `#[test]`-registered and green)

In `mem_merge.rs` tests: `merge_topic_refuses_a_downward_cross_scope_merge_and_writes_nothing`
(USER→LOCAL), `merge_topic_refuses_the_upward_merge_whose_reciprocal_lands_down` (LOCAL→USER
demote direction). In `mem_split.rs`: `split_topic_refuses_a_downward_cross_scope_split_and_
writes_nothing` (USER→LOCAL, destination does not exist), `split_topic_refuses_the_upward_split_
whose_reciprocal_lands_down` (LOCAL→USER), plus `split_topic_refuses_through_a_symlink_alias_of_
the_scope_dir` (pins the canonical-then-raw fix-up). All assert refusal containing "link DOWN",
untouched source, and (split) a never-created destination. Fixtures classify via scope-shape
substrings (`/.claude/plugins/data/` → USER, `/.claude/projects/` + `/memory` → LOCAL), so no env
wiring needed. Existing same-scope tests pass unchanged (guard fails open on unmapped paths).

Falsifiability: commit b5e8ae5c's message records that with the guard disabled all new tests fail
and pass with it; independently observed here — the transient TEMP-DISABLED experiment made the
alias test fail in this worker's 11:37 run, and re-enabling restored green.

## DEFECT FIXED by this worker (one line)

`split_topic_refuses_a_downward_cross_scope_split_and_writes_nothing` was committed WITHOUT its
`#[test]` attribute (lost when the concurrent agent inserted the alias test above it): cargo
warned `function ... is never used`, the test never ran, and the suite covered only one split
direction. Fixed with a single `#[test]` insertion (fastedit, byte-exact diff verified) —
`mem_split.rs` only. Leftover note: the alias test now carries a duplicated `#[test]` attribute
(lines ~1285+1287, the concurrent agent's edit). Harmless (compiles, registers once — suite count
rose by exactly 1, clippy clean); not removed to avoid colliding with the other agent's in-flight
work.

## Final verification (this worker's own run, 11:47, settled tree)

```
cargo test      → test result: ok. 445 passed; 0 failed; 1 ignored   (unit)
                  test result: ok. 244 passed; 0 failed; 0 ignored   (integration)
cargo clippy    → no errors, no warnings
```

(Uncommitted at report time: `mem_split.rs` — this worker's `#[test]` fix — and `memory.rs`/`
mem_split.rs` doc+test refinements from the concurrent agent. No git actions taken by this worker;
`scripts/detectors/hook-timeout-scan.py` and the two test files were never touched.)
