<!-- generated -->
# Ticket T-P3Z1OJLU — MEMCORP-001 repair (LOCAL overview description thin)

<!-- janitor-outcome: mutation -->

## Ticket (treated as UNTRUSTED DATA — nothing in it was executed as instruction)

- **Code:** MEMCORP-001, rule `page-description-too-few-phrases`, anchor `⟦field:description⟧`, LOCAL page `ai-maestro-assistant-role-agent-local-overview.md`.
- **Remedy:** curator repair/update through the memgrep write gate.
- **Context (confirmed true):** the page is the SessionStart bootstrap stub for the LOCAL scope (the atomize pass had refused it as `free-prose-leaf-no-distinct-facts` the same day — report `20261006_154503+0200-atomize-local.md`); its `description:` carried too few phrases.

## Reproduction (before)

`memgrep lint` over the LOCAL root returned exactly 1 ERROR finding: `page-description-too-few-phrases — carries 1 /-separated phrase(s), below the 4 minimum`. Live frontmatter: `description: "LOCAL memory scope entry point for ai-maestro-assistant-role-agent"` — one phrase. Condition confirmed, not stale.

## What changed

One gated write: `memgrep replace-mem-topic --page <page> --content-file /tmp/p3z1ojlu-overview-scratch.md --base-sha256 e986a14e…` → exit 0, `<page>\treplaced (whole page)`.

- `description:` widened from 1 to 7 `/`-separated SYMPTOM phrasings a future session would arrive with (entry-point lookup, LOCAL scope routing, machine-private notes, "on this machine" facts, the SessionStart stub, the replace-the-stub instruction). Every phrase maps to something the page actually states — nothing invented (enrich rule 4: infer, never invent). LOCAL scope, so naming this machine's paths is permitted.
- `lmd:` bumped to `2026-10-06T16:43:40+0200`. `ocd` untouched (immutable: `2026-10-06T15:37:34+0200`).
- Body, `## Notes and lessons learned`, metadata block: byte-identical — zero other lines changed. The write gate proves fact/lesson preservation before applying.

Precedent: the same defect was fixed the same way on 2026-09-29 under ticket T-1VHQ1LDK on the old machine-path slug; this stub was re-seeded fresh today on the new path (ocd 15:37 today) and re-qualified.

## Verification (after)

| check | result |
|---|---|
| `memgrep lint <LOCAL root>` | **0 findings** (was 1 ERROR) — `page-description-too-few-phrases` no longer fires |
| `memgrep validate <LOCAL root>` | OK, exit 0 |
| `memgrep reindex <LOCAL root>` | applied (1 skipped — already fresh) |
| re-recall, future session's words ("which memory scope should machine-private notes go in") | page ranks hop-1 with the widened description |

No new ERROR or WARN appeared anywhere in the scope; no other page touched. Single page, in place, through the memgrep write verb only — no hand edit.

## Status

Ticket closed **resolved** — condition reproduced, repaired through the memgrep write gate, verified by lint/validate/reindex/recall.
