## Scan Coverage — per-step status

| #  | Step                                  | Status         | Findings | Files / Details |
|----|---------------------------------------|----------------|---------:|-----------------|
|  1 | Dangerous file detection              | [OK] COMPLETED |        0 | .env / credentials.json / .ssh/ etc. |
|  2 | Script permission check               | [OK] COMPLETED |        0 | *.sh / *.py executables |
|  3 | Injection scan                        | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
|  4 | Path-traversal scan                   | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
|  5 | Secret scan                           | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
|  6 | User-path scan                        | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
|  7 | Prompt-injection scan                 | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
|  8 | Data-exfiltration scan                | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
|  9 | Supply-chain scan                     | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
| 10 | Credential-harvest scan               | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
| 11 | Sandbox-escape scan                   | [OK] COMPLETED |        0 | 54 scanned, 0 skipped; +0 IDE configs scanned |
| 12 | IDE-config scan                       | [OK] COMPLETED |        0 | 0 scanned, 0 skipped |
| 13 | Hook-abuse scan                       | [OK] COMPLETED |        0 | hooks/*.json + .json hook files |
| 14 | MCP-server-abuse scan                 | [OK] COMPLETED |        0 | .mcp.json + plugin.json mcpServers |
| 15 | Permission-escalation scan            | [OK] COMPLETED |        0 | settings.json + plugin.json permissions |
| 16 | Phase 1 — critical RC rules           | [OK] COMPLETED |        0 | RC-09/10/11/21/29/37/43/47/49/50/67 |
| 17 | Phase 2e — extras                     | [OK] COMPLETED |        0 | RC-39 persistence, RC-65 IMDS, RC-70 obfuscated-exec, RC-164 in-plugin-write |
| 18 | Phase 2f — dependency agent-context writers | [OK] COMPLETED |        0 | RC-165 dependency agent-context writers |
| 18 | Phase 3 — ~30 MAJOR RC rules          | [OK] COMPLETED |        0 | ~30 MAJOR rules |
| 19 | Phase 4 — minor + observability       | [OK] COMPLETED |        1 | RC-85/86/87/88/103/104 |
| 20 | Phase 9 — stemmed semantic injection  | [OK] COMPLETED |        0 | RC-76 |
| 21 | Phase 10 — Python taint engine        | [OK] COMPLETED |        0 | RC-73/74/75 source-sink |
| 22 | External: cc-audit (100+ AI rules)    | [OK] RAN       |        0 | cc-audit (persistent binary) |
| 23 | External: tirith (terminal-security)  | [OK] RAN       |        3 | PATH → docker → nix → auto-install |
| 24 | External: trufflehog (~700 secret rules) | [OK] RAN       |        0 | trufflehog (PATH binary) |
| 25 | External: semgrep (p/security-audit)  | [OK] RAN       |        0 | semgrep (PATH binary) |
| 26 | External: Cisco AI Defense (skill-scanner) | [--] SKIPPED   |        0 | Cisco scanner unavailable — see WARNING above |
| 28 | External: Snyk Agent Scan (skills-only, opt-in) | [OK] RAN       |        0 | uvx snyk-agent-scan (skills/) |
| 27 | SkillAudit native rules (50 rules / 490 patterns, MANDATORY) | [OK] RAN       |        0 | 60 files |
| 29 | External: AI triage of SkillAudit residuals (opt-in, advisory) | [--] SKIPPED   |        0 | CPV_AI_TRIAGE_BUDGET_USD not set (opt-in) |

## Security Validation Report

CRITICAL: 0
MAJOR:    3
MINOR:    1
NIT:      0
WARNING:  3
INFO:     5
PASSED:   23

Syntactic Score: 67/100

! Major issues found - should fix

## Security Gate A — Executable threat code must be devitalized

This plugin SHIPS code whose SHAPE can execute a threat (detection signatures, attack-test patterns, command/shell execution, reverse shells, eval/exec of a payload, obfuscated or runtime-decoded code, curl-pipe-to-shell installs). The security scan therefore reports it as **INVALID**.

You CANNOT pass this gate by muting a rule, adding an allow-list entry, or relaxing `--strict`. The ONLY honest fix is to make each threat **completely and irreversibly inert**:

- It becomes a scan / comparison-only pattern that CANNOT execute even if an attacker reassembled it, because an EXECUTION-CRITICAL PIECE has been REMOVED ENTIRELY from the plugin.
- NOT encrypted, NOT compiled to a binary, NOT regenerated or emitted programmatically at runtime, NOT hidden / concealed / obfuscated. The missing piece is ABSENT, not hidden. Truly non-reversible.
- Load-bearing code (a real installer, a genuine code-execution feature) is FLAGGED for your decision, not silently broken.

TO DO THIS, dispatch the **cpv-plugin-devitalizer-agent** agent (it is an agent, not a slash command):

```
Agent(subagent_type: "cpv-plugin-devitalizer-agent",
      prompt: "Devitalize the execution-class findings in ~/Code/ai-maestro-assistant-role-agent/reports/security/20260929_152137+0200-ai-maestro-assistant-role-agent.md —
               make each threat irreversibly inert; flag load-bearing
               code, never break it; re-scan to prove inert.")
```

Or pick it from the menu: `/cpv-main-menu` -> Fix -> Devitalize security threats.

This warning is informational. It does not change the scan's pass/fail result — the verdict is already INVALID until every execution-class finding is devitalized or flagged.

--- MAJOR ISSUES (3 across 1 rule)
  [tirith:analysis_incomplete] tirith analysis_incomplete: A `run:` step contains an execution wrapper, alias mutation, or nested shell body whose effective command cannot be prov (3 occurrences)
      - ~/Code/ai-maestro-assistant-role-agent/.github/workflows/ci.yml
      - ~/Code/ai-maestro-assistant-role-agent/.github/workflows/notify-marketplace.yml
      - ~/Code/ai-maestro-assistant-role-agent/.github/workflows/release.yml

--- MINOR ISSUES (1 across 1 rule)
  [RC-87] RC-87: hardcoded RFC-1918 private IP — review for environment leakage (line 81) (1 occurrence)
      - scripts/cpv_network_resilience.py:81

--- WARNING ISSUES (3 across 2 rules) [non-blocking]
  [tirith:(local)] tirith (local): parsed 252 finding(s) but the scan JSON self-reports total_findings=274 — the parser may not recognise this schema version; parsed count differs from the scanner's self-report (UNVERIFIED, not clean) (1 occurrence)
      - <no file>
  [OTHER] ⚠ [skillaudit:agent_manipulation A2A_AGENT_IMPERSONATION] (demoted, consented) A2A agent impersonation / card spoofing [consent: Canonical R22.4 rule row DESCRIBES the impersonation it forbids (ai-maestro#127 Ask 3/4, TRDD-NRQK4W2P). Text is sha256-pinned vendored canon; any edit invalidates this consent.] (2 occurrences)
      - agents/ai-maestro-assistant-role-agent-main-agent.md:415
      - .claude/project/memory/cpv-release-gate-blocks-on-demoted-nit.md:20
