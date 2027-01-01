# T-VOUGSM61 — MEMCORP-001: page-description-too-few-phrases (PROJECT scope)

## What the ticket claimed

`memory-librarian` finding, severity medium: the wikimem corpus has structural damage —
`page-description-too-few-phrases` at
`.claude/project/memory/cpv-release-gate-blocks-on-demoted-nit.md:0`. The ticket's fix
prescription: run the memory curator's repair pass under the edit transaction, proving no
knowledge was lost before commit.

## What I actually observed (reproduced before repairing)

`memgrep lint` on the page reproduced the ticket exactly:

- `ERROR [page-description-too-few-phrases]` — the page `description:` carried 2
  `/`-separated phrases, below the 4-phrase minimum. It is the recall surface for every
  fact on the page, so recall could not rank it for the symptom phrasings a future session
  arrives with.
- One pre-existing `INFO [atom-oversized]` (atom body 1676 chars > 1500) at line 16 —
  present in the baseline, not enrich-class, not named by the ticket. Left intact, noted
  here for the next editorial pass.

Preconditions checked: `edit_project_scope` is ON; page passes `memgrep validate`; the
page is git-tracked and committed (RULE 0 satisfied before editing).

## What I changed

Metadata-only enrich through the crash-safe transaction core
(`memory_txn_cli.py begin … repair` → staged-copy edit → `commit --op repair`, txn
`ddf5485dfdbb49ae9273864d528fff23`, `verify_repair` passed: 1 write, 0 deletes):

- `description:` widened from 2 to 11 distinct `/`-separated symptom phrases — the words a
  future session would search with ("why does the publish gate fail when every validator
  severity is zero", "release pipeline blocks on a consented false positive", "publish.py
  exits 4 with no CRITICAL MAJOR or MINOR findings", "validator flags a rule that only
  describes impersonation", "skillaudit cannot tell a rule about spoofing from an attempt
  at it", "consent registry reviewed false positive", "how to demote a NIT that is really
  documentation prose", "CI disagrees with the local audit gate after a CPV version pin
  change"). Every phrase describes a fact the page actually contains (infer, never invent).
- `lmd:` bumped to 2026-09-29; `ocd` untouched (immutable).
- Body, atoms, lessons: byte-identical, untouched. A PostToolUse hook suggested a
  correction lesson; not applicable — no fact was rewritten, the edit is additive recall
  metadata (the enrich pass's whole job).
- Committed the page by name: `e992086` ("memory: widen recall surface … (T-VOUGSM61)").

## What I verified

- Post-commit `memgrep lint`: the ERROR finding is GONE; zero findings at or above ERROR;
  only the pre-existing `atom-oversized` INFO remains (unchanged from baseline — no new
  finding of any class).
- `memgrep reindex` over the PROJECT scope, then re-recall with a future session's symptom
  words ("why does the publish gate fail when every validator severity is zero") — the page
  now ranks as the top hit.
- Repo test suite: `uv run pytest tests/ -q` → 113 passed, 1 failed. The failure
  (`test_cpv_ref_is_pinned_and_consistent`: CPV ref disagrees across the pipeline:
  `['v5.21.1', 'v5.5.0']`) is PRE-EXISTING and unrelated: the test reads only the CPV pin
  sites (`scripts/publish.py`, `.github/workflows/ci.yml`, `release.yml`), never memory
  files, and the session-start git status already showed the two workflow files locally
  modified before this session touched anything. That in-flight work belongs to its own
  TRDD (the page's own lesson warns exactly this drift class — bump every pin site
  together); flagged, NOT fixed here — editing the user's uncommitted workflow edits would
  be out-of-ticket scope.

## What I deliberately did NOT do

- Did not decompose the oversized atom (`atom-oversized` INFO) — outside this ticket's
  named defect; a split-pass candidate for the next heartbeat.
- Did not touch `.github/workflows/ci.yml` / `release.yml` (uncommitted user work, CPV pin
  drift `v5.5.0` vs `v5.21.1`) — a separate, already-known issue surfaced by the repo's own
  regression test; flagging only.
- Did not push anything.

## Ticket status

CLOSED `resolved` — defect repaired and verified through the verify gate.
