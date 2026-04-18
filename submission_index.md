# CBC Mission 04 — Submission Index
## Apogee 2027 Ops Plan | Himnish

---

## Reading Order

Read in this sequence. Each document builds on the previous.

| # | File | What It Contains | Rubric Item |
|---|------|-----------------|-------------|
| 1 | `48hr_action_plan.md` | Crisis dependency maps (T+0/T+24/T+72) for all 3 crises + 48-hour decision tree with parallel tracks, branching decision points, convergence gate | Crisis maps + 48-hr triage plan |
| 2 | `volunteer_matrix.md` | 800-volunteer allocation matrix. Skill tags, shift blocks, conflict rules, escalation ladder. Built on real Apogee'26 schedule data (248 events). | Volunteer allocation matrix |
| 3 | `communication_protocol.md` | 9-channel WhatsApp architecture (one per zone), escalation ladder, 2am Day 3 overnight protocol, sponsor comms RACI with named POC per sponsor | Real-time communication protocol |
| 4 | `contingency_budget.md` | ₹2Cr → ₹1.6Cr. Fixed / variable / deferrable / reserve categories. ₹18L + ₹22L = ₹40L found without cancelling a single event. Morale vs. experience analysis. | Contingency budget |
| 5 | `risk_register.md` | 25 risks across 10 categories. H/M/L probability, impact 1–5, mitigation, named owner. Exclusivity conflict rated H probability (from personal experience). R24 personal note on how competing brands enter through club stalls, not sponsor stalls. | Risk register (20+ risks) |
| 6 | `ops_playbook.md` | 90-day milestone timeline (Week 13 → Week 1), binary pass/fail checks per milestone. RACI matrix. Vendor negotiation tactics (5 categories). Sponsor category matrix with ground enforcement protocol. Plan C contingency for double-backup artist failure. | Ops playbook |
| 7 | `adversarial_stress_test.md` | Red-team / Murphy's Law simulation. 3 crisis injections, each stress-tested step by step. All three verdict: BENT (not BROKE). 7 protocol fixes written into `communication_protocol.md` and `ops_playbook.md`. Meta-analysis: all failures are human-layer, not structural. | Red-team report |
| 8 | `failure_log.md` | Consolidated log of every failure mode surfaced across the project — 34 entries across 5 categories: cascade failures (F1–F9), rejected AI frames (F10–F13), stress-test breaks + fixes (F14–F21), top-priority risks (F22–F30), and honestly acknowledged residual vulnerabilities (F31–F34). Evaluator-facing single-page view of the entire failure surface. | Failure log (supporting) |
| 9 | `ai_reproducibility_defense.md` | Direct defense against CBC's "AI Reproduces Your Work?" axis. 28 irreproducible elements across 4 layers: scraped data (D1–D6), lived BITS fest experience (E1–E6), structural insights that AI first-drafts missed (S1–S10), and experience-derived calibration (C1–C6). Head-to-head comparison: what AI produces from the CBC prompt vs. what this submission contains. Falsifiable — every claim cross-referenced to file + section. | Adversarial-testing defense (supporting) |
| 10 | `prompt_log.md` | Consolidated AI fluency evidence (25% of score). All 7 primary prompts with explicit Kept/Modified/Rejected decisions. 16 documented rejections. Cross-entry pattern analysis. Zero entries accepted as-is. | Prompt log (supporting) |
| 11 | `live_injection_framework.md` | **For me, not the evaluator.** Speaking protocol for handling the 2 live crisis injections during evaluation. 5-step response (Classify → Owner → T+0/24/72 → Analog → Verdict). 4 worked examples (fire, harassment allegation, food poisoning, sponsor scope creep). Anti-patterns list. Drill before eval. | Live-eval prep (personal) |

---

## Supporting Intel

| File | What It Contains |
|------|-----------------|
| `controls_intel.md` | Scraped field intel from Apogee'26 WhatsApp group (Controls dept). Real contacts, process details, vendor relationships. Used to ground all documents above in actual Apogee structure. |

---

## Prompt Log Location

Every primary deliverable file ends with a `## PROMPT LOG ENTRY` section containing:
- The exact prompt used
- The output received
- Decision: Kept / Modified / Rejected — with specific reasons

**Consolidated view:** `prompt_log.md` — all 7 entries compiled with 16 explicit rejections, cross-entry pattern analysis, and totals. This is the single-file AI-fluency evidence (25% of score).

---

## Real Experience Integration

The following insights come from direct personal experience at BITS fests — not from AI output:

- **Exclusivity conflict** (Monster + Campa + Red Bull scenario): Two competing brands in the same category signed without a category matrix check. Visible in `risk_register.md` R22 and `ops_playbook.md` Section 4.
- **Rogue POR blacklisting**: A single POR sent unauthorized sponsor communication. The club was blacklisted the following year. Visible in `communication_protocol.md` Section 4 and `risk_register.md` R23.
- **MOU non-binding reality**: MOUs are starting points for renegotiation, not contracts. Visible in `48hr_action_plan.md` Track A framing.
- **On-campus brand enforcement**: Competing brands enter through club stalls, not sponsor stalls — because clubs aren't briefed on the exclusivity map. Visible in `adversarial_stress_test.md` Injection 3 root cause analysis.

---

*All files in: `C:\Claude Projects\CBC Task\`*
