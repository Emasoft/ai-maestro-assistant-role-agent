---
name: maintenance-cadence-and-pipeline-state
description: "maintenance pass cadence for this plugin / when is the next CC alignment pass due / why did the publish pipeline lag canon / pipeline drift was revert survivors not deliberate divergence / publish.py looked at-or-ahead but was behind canon / how do I check pipeline drift before an alignment pass / persona word budget exhausted 4998 of 5000 / adding words to the persona needs an equal trim / plugin must stay out of PREDEFINED_ROLE_PLUGIN_NAMES / why is this plugin not one of the 8 role plugins / do not bump the role plugin count to 9 / local commits ride the next release / why is my commit unpushed / only publish.py may push / what shipped in 0.6.0 / CPV pin version for this repo / 17 stage publish pipeline / 3 job release workflow"
ocd: 2026-09-29
lmd: 2026-09-29
publish-globally: true
metadata:
  node_type: memory
  type: reference
  tier: component
---

# maintenance-cadence-and-pipeline-state


^ATOM-J9LQ-HM2K [desc: "0.6.0 shipped 2026-09-29 via TRDD-QU8CIEB2 / pipeline fold c68eebc to canon CPV 5.21.1 / tag live / workflows green / pipeline state after the maintenance pass", keywords: 0.6.0_release_state what_did_the_last_maintenance_pass_ship pipeline_fold_commit CPV_5.21.1_pin 17_stages 3_job_release.yml TRDD-QU8CIEB2_outcome current_pipeline_state publish.py_secret_scan_stage fork_parity_probe verify_ci_green install_smoke_test why_does_publish_run_trufflehog CPV#217_lesson revert_survivor_pipeline at-or-ahead_misread deep_diff_before_pipeline_verdict persona_word_budget_exhausted equal_trim_rule PREDEFINED_ROLE_PLUGIN_NAMES_omission role_plugin_count_8 only_publish.py_pushes unpushed_local_commits_policy next_alignment_pass_checklist, ocd: 2026-09-29, lmd: 2026-09-29]
As of 2026-09-29 (TRDD-QU8CIEB2, published): 0.6.0 shipped — tag live at 25281ce; commit c68eebc folded canon CPV 5.21.1 into the pipeline: release.yml is the 3-job shape (validate / 2-way test-shard / needs-gated release), publish.py carried 17 stages at that date including the canon hardening (trufflehog secret scan CPV#217, fork-parity probe, post-release verify-ci-green, install smoke), CPV pin v5.21.1 consistent across publish.py/ci.yml/release.yml. Adversarial review PUBLISH-CLEAR. The prior lag was revert survivors (v5.3.0 migration reverted for a validator-pin bug, CPV#198/#201, never re-adopted — provenance: cpv-agent deep-diff transcript 2026-09-29 + TRDD-LZLDSQVY history; verify against git 9292475/6be9eaf before relying on it) — prior sessions had misread publish.py as at-or-ahead; a deep-diff proved canon carried missing stages (5 per the diff, 7 items folded). Next pass: run the pipeline-drift probe against current canon before judging at-or-ahead; never decide from stage counts; re-check the stage count and word budget below against current reality — they rotate. Persona word budget was EXHAUSTED at 4998/5000 (frontmatter-stripped, measured 2026-09-29): net-positive persona edits need an equal trim or a deliberate bound-move. This plugin stays OUT of PREDEFINED_ROLE_PLUGIN_NAMES (ai-maestro#86 F2, consumers assume exactly 8 — durable). Local-only commits (memory, card archives) ride the next release — only publish.py pushes (durable).


## See also

- [[role-plugin-count-excludes-this-plugin]]

## Notes and lessons learned
