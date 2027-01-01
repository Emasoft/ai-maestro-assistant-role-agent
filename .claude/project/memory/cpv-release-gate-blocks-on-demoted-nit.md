---
name: cpv-release-gate-blocks-on-demoted-nit
description: "CPV release gate exits non-zero on a demoted NIT even at CRITICAL=0 MAJOR=0 MINOR=0 / the canonical R22 rule row trips A2A_AGENT_IMPERSONATION and made the plugin unreleasable / fix was .cpv-audit-consent.json (CPV v5.5.0 to before v5.33.0, ignored since), now report it to CPV, never editing the rule text / why does the publish gate fail when every validator severity is zero / release pipeline blocks on a consented false positive / publish.py exits 4 with no CRITICAL MAJOR or MINOR findings / validator flags a rule that only describes impersonation / skillaudit cannot tell a rule about spoofing from an attempt at it / consent registry reviewed false positive / how to demote a NIT that is really documentation prose / CI disagrees with the local audit gate after a CPV version pin change"
ocd: 2026-08-16
lmd: 2027-01-01
metadata:
  node_type: memory
  type: project
  tier: component
publish-globally: false
---

# cpv-release-gate-blocks-on-demoted-nit


^ATOM-PA08-TP4R [desc: "A demoted NIT still exits 4 and blocks the release gate; the consent file works only on CPV before v5.33.0, newer versions ignore it, so report the false positive to CPV and never edit the rule text", keywords: demoted_NIT_blocks_release validator_exit_4_with_zero_critical A2A_AGENT_IMPERSONATION_on_a_rule_table_row cpv-audit-consent.json canonical_rule_text_trips_the_impersonation_detector release_gate_fails_at_CRITICAL=0, type: project, ocd: 2026-08-16, lmd: 2027-01-01]
CPV's canonical release gate fails on ANY validator exit 1-4, so a single DEMOTED NIT blocks a
tree at `CRITICAL=0 MAJOR=0 MINOR=0`. This repo hits it because the vendored canonical R22 rule
row DESCRIBES the impersonation it forbids, and `skillaudit`'s `A2A_AGENT_IMPERSONATION`
detector cannot tell a rule about spoofing from an attempt at it.

CPV **v5.33.0 and later ignore** the consent file: report the wrong detection to CPV instead.
From v5.5.0 to v5.32.1 (issues #194/#201) the supported fix was a consent registry at the plugin
root, `.cpv-audit-consent.json`:

    {"version": 1, "consents": [
      {"file": "<plugin-relative posix path>", "ruleId": "A2A_AGENT_IMPERSONATION",
       "lineSha256": "<sha256 of the FULL flagged line, stripped, read from disk>",
       "reason": "<why this is a reviewed false positive>"}]}

Measured 2026-08-16 on this repo: v5.5.0 exits **4** without it, **0** with it, and the finding
stays visible as `(demoted, consented)`. It is informed review, not suppression — only an
ALREADY-DEMOTED finding is consentable, the "prose IS the attack" family (prompt-inject, exfil,
secrets, decode-threats) can never be consented, and the sha256 is over the full line re-read
from disk, so any edit to that line invalidates the consent and the finding blocks again. [^1]


^ATOM-F17L-9T8U [desc: "The two pin/line gotchas of the R22 consent workflow: bump every CPV version pin site together and verify which rule row the detector actually flags before trusting the card", keywords: pinned_CPV_version_not_issue_closed_state CI_disagrees_with_local_audit_gate bump_every_pin_site_together publish.py_version_pin ci.yml_release.yml_pins stale_version_pin_v3.1.0 verify_which_line_is_flagged R22.2_vs_R22.4_detector_row closed_issue_does_not_mean_feature_available consent_registry_unknown_to_old_pin, type: project, ocd: 2026-09-29, lmd: 2026-09-29]

Two things that cost time and are easy to get wrong:
- The pinned CPV version is what matters, not the issue's CLOSED state. #201 was closed while
  this repo still pinned v3.1.0, which does not know what a consent registry is. Bump EVERY pin
  site together (here: `scripts/publish.py` x5, `.github/workflows/ci.yml`, `release.yml`) or CI
  disagrees with the local gate for a reason nobody finds.
- Verify WHICH line is flagged. The card asserted R22.2 for eight days; the detector actually
  fires on R22.4.

## Notes and lessons learned

[^1]: [id: ATOM-I9I6-OWSY, status: valid, desc: "CPV v5.33.0+ ignores .cpv-audit-consent.json", keywords: "consent_file_ignored cpv-audit-consent.json_no_longer_read CPV_v5.33.0_consent_removed strict_blocks_again_after_CPV_upgrade A2A_AGENT_IMPERSONATION_false_positive CPV_issue_415 cannot_bump_CPV_pin NIT_exit_4_after_pin_bump delete_consent_file_when anti-impersonation_flagged", ocd: 2027-01-01, lmd: 2027-01-01] DO NOT rely on .cpv-audit-consent.json with CPV v5.33.0 or later, BECAUSE CPV stopped reading it by owner decision and every finding it covered blocks --strict again (measured 2027-01-01 with v5.39.8: exit 4, 3 NITs). DO report a wrong detection on Emasoft/claude-plugins-validation (this one is #415), and keep the consent file and a pin below v5.33.0 (v5.21.1 and v5.32.1 both exit 0 with it, measured 2027-01-01) until a fixed release exists, then bump every pin and delete the file in one change.
