# Failure Log — Apogee 2027 Ops Plan
## Every Predicted Break, Rejected Frame, and Stress-Test Crack — In One Document

> This document consolidates every failure mode identified across the project: cascade failures in the crisis dependency maps, AI-suggested frames that were rejected during planning, specific breaks found under adversarial stress testing, and the top-priority risks carried in the risk register.
>
> Organized so an evaluator can see the full failure surface at a glance. Nothing here is new — every entry is cross-referenced to the document where it was originally identified and (where applicable) the document where the fix was written.

---

## 1 — CASCADE FAILURES (Predicted in Crisis Dependency Maps)

9 predicted failure points from the three simultaneous crises, across T+0 / T+24 / T+72.
Source: `48hr_action_plan.md` — Crisis Dependency Maps.

| # | Crisis | Time | What Breaks | Resolution Path |
|---|--------|------|------------|-----------------|
| F1 | Sponsor ₹40L pull | T+0 | Cash flow projection invalid. Vendor deposit schedule unachievable. Advances already disbursed are unrecoverable. | Track A: Cash Flow Stabilization (Sponsorships COSTAA owns) |
| F2 | Sponsor ₹40L pull | T+24 | Most payment-urgent vendor defaults if deferral not secured. Artist shortlisting blocked — budget ceiling unknown. | Decision Point 1 at Hour 8: vendor deferral calls |
| F3 | Sponsor ₹40L pull | T+72 | No replacement sponsor + no deferrals → BITS admin escalation. Artist selection blocked indefinitely. | Convergence check at Hour 24 escalates to admin if not stable |
| F4 | Venue double-book | T+0 | Concert capacity unknown. ADP design work paused. Production vendor cannot spec. | Track B: Venue Resolution (Controls COSTAA owns) |
| F5 | Venue double-book | T+24 | If South Park confirmed unavailable → main audi formally adopted. Artist tier expectations need revision. | Decision Point 3 by Hour 12: binary answer, no ambiguity |
| F6 | Venue double-book | T+72 | ADP falls behind. Production loses setup window. Ticketing needs revision. Artist selection remains blocked. | Venue decision locked by Hour 12 prevents this |
| F7 | Controls COSTAA resigns | T+0 | Vendor relationships leaderless. Cabs, rooms, production, prize money all unowned. | First call at Hour 0: previous Controls COSTAA |
| F8 | Controls COSTAA resigns | T+24 | If previous COSTAA unreachable: sub-team runs without institutional memory. Vendor calls become risky. | Acting head named by Hour 6 |
| F9 | Controls COSTAA resigns | T+72 | No advisor + no deputy → sub-team makes autonomous decisions without escalation path. Vendor commitments without visibility. | Deputy formally named at Hour 24. Standing rule: no functional head without a deputy. |

**Sequencing insight (embedded across F1–F6):** Artist selection requires both budget ceiling (Crisis 1) AND venue capacity (Crisis 2) as inputs. Tracks A and B must both resolve before artist selection can open. This is the convergence gate at Hour 24.

---

## 2 — AI-SUGGESTED FAILURES (Rejected During Planning)

Four AI framings that would have broken the plan if accepted. Rejected and replaced with grounded alternatives.
Source: `48hr_action_plan.md` — Prompt Log Entry.

| # | What AI Suggested | Why It Would Break | What Replaced It |
|---|-------------------|---------------------|-------------------|
| F10 | "Call an emergency all-hands meeting at Hour 0" | All-hands meetings at T+0 spread panic without producing decisions. Scope of knowledge = scope of panic. | Hour 0–2: targeted calls to named owners only. Core leadership only until Hour 6. |
| F11 | "Crisis 2 is a 'find an alternative venue' problem — launch a venue search" | No like-for-like South Park replacement exists in Pilani. Days spent searching produce nothing and delay the real decision. | Track B accepts main audi as fallback. Binary decision by Hour 12. Move on. |
| F12 | "Artist selection begins at Hour 24 regardless of venue/budget status" | Artist selection requires confirmed venue (capacity = tier) AND confirmed budget ceiling (fee range). Opening selection with partial info commits the fest to an unpayable or unhousable artist. | Convergence gate: artist selection opens at Hour 48 only if both venue and budget are green. |
| F13 | "Crisis 3 (Controls COSTAA resignation) is the most urgent — it's a leadership crisis" | Feels urgent (personnel). Actually the fastest to neutralize — previous COSTAA is one call away. Crisis 1 has the hard cash deadline. | Crisis 3 gets the first call (fastest neutralization). Crisis 1 gets the most resources (slowest to resolve, highest stakes). |

---

## 3 — STRESS TEST BREAKS (Adversarial Injections)

Seven specific break points identified by stress-testing the completed plan against three injected crises beyond the original three.
Source: `adversarial_stress_test.md` — all verdicts were BENT (not BROKE).

### Injection 1 — Headliner cancels 48 hours before Day 0

| # | Break Point | Fix Written Into |
|---|------------|------------------|
| F14 | No Plan C for double-backup artist failure. Both backups unavailable = headliner slot empty. | `ops_playbook.md` — Week 10 milestone: Plan C multi-act finale (all secondary concert performers combined, MC-hosted, ₹0 incremental cost) |
| F15 | No pre-scripted title sponsor response when their branding is on the cancelled headliner's materials. | `communication_protocol.md` — Section 4: title sponsor script for headliner cancellation ("medical emergency, backup activated, brand remains first position, social tag added") |

### Injection 2 — Both Zone A and Zone C coordinators go silent simultaneously at Day 2 peak

| # | Break Point | Fix Written Into |
|---|------------|------------------|
| F16 | Ops Lead becomes single point of failure when ≥2 zones escalate simultaneously. Managing two crisis calls + Float dispatch + search protocol = something gets dropped. | `communication_protocol.md` — Section 2: Ops Lead Deputy role (activated on ≥2 simultaneous zone escalations, same authority for the secondary zone) |
| F17 | Float dispatch has an implicit approval bottleneck at Ops Lead. When Ops Lead is in a crisis, dispatch stalls. | `communication_protocol.md` — Section 2: Float Lead pre-authorized to dispatch ≤10 volunteers without Ops Lead approval, notifies OPS-LEADS simultaneously |
| F18 | No trigger for multi-zone crisis activation — escalation ladder jumps from L3 (Ops Lead) to L4 (Core Team) with no intermediate step. | `communication_protocol.md` — Section 2: auto-activation rule — 2 zone escalations hitting OPS-LEADS within 10 minutes = Deputy picks up the lower-priority zone, no call needed |

### Injection 3 — Title sponsor threatens ₹20L mid-fest over brand enforcement failure

| # | Break Point | Fix Written Into |
|---|------------|------------------|
| F19 | No universal intercept line for volunteers approached by sponsor reps. Panicked volunteer ad-libs, admits liability, escalates the dispute. | `communication_protocol.md` — Section 4: single-line intercept briefed to every volunteer at BRM ("Let me connect you directly with [Ops Lead name] right now") |
| F20 | No pre-scripted Ops Lead response for mid-fest payment-withhold negotiation. Structural elements exist (Firewallz, RACI) but the negotiation moment isn't scripted. | `communication_protocol.md` — Section 4: 4-step script — acknowledge without admitting liability → show immediate physical action → compensatory offer → defer contract conversation to Core Team |
| F21 | Clubs operating stalls weren't briefed on the brand exclusivity map. Competing brands enter Zone A through unaffiliated club stalls, not sponsor stalls. | `ops_playbook.md` — Week 3 ORM agenda addition: club brand exclusivity briefing, any non-sponsor brand in a zone must be cleared by Zone Coordinator, non-compliance = stall shutdown |

---

## 4 — TOP-PRIORITY RISKS (High Probability OR Critical Impact)

Nine risks flagged as top priority in the risk register. Each carries a named owner, mitigation, and contingency.
Source: `risk_register.md` — Top Priority (High probability OR Critical impact).

| # | Risk ID | Risk | Probability | Impact | Owner |
|---|---------|------|-------------|--------|-------|
| F22 | R1 | Concert crowd surge at Zone A (Main Audi) | M | 5 | Zone A Coordinator + Firewallz POC |
| F23 | R2 | Zone C outdoor overflow (ROBOWARS / Krishna Parking) | H | 3 | Zone C Coordinator + Firewallz POC (Sriman) |
| F24 | R4 | AV/Stage vendor no-show or late setup (Day 0) | L | 5 | Ops Lead |
| F25 | R12 | Medical emergency requiring hospital transfer | M | 5 | First Aid POC + Ops Lead |
| F26 | R13 | Fire / power failure in a venue | M | 5 | Firewallz POC + Venue Coordinator |
| F27 | R14 | Registration system compromised (cybersecurity) | L | 5 | DVM POC (Priyanshu) |
| F28 | R22 | Exclusivity conflict between sponsors in same category | H | 4 | Sponsorships COSTAA |
| F29 | R23 | Sponsor relationship mismanaged by a POR (rogue comms) | M | 4 | Sponsorships COSTAA + Ops Lead |
| F30 | R25 | Weather forces outdoor event relocation (post-monsoon) | L/M | 4/5 | Ops Lead + ADP |

**Personal-experience-grounded entries:** F28 (R22) and F29 (R23) are rated from direct BITS fest experience, not generic templates. F28 is High probability because the category matrix failure has happened before. F29 is the rogue-POR blacklisting scenario.

---

## 5 — META-PATTERN: ALL BREAKS ARE HUMAN-LAYER

The single most important finding from running the stress test and consolidating this log:

> **No injection required rebuilding a section from scratch. Every failure was at the human/protocol layer, not the structural layer.** The underlying architecture (volunteer matrix, escalation ladder, RACI, vendor contracts, category matrix) held in all three adversarial scenarios. What failed was: what does a panicked volunteer say? What does the Ops Lead say under pressure? What happens when two things break at once and the Ops Lead is the only person with authority?

**Implication for the 90-day plan:** The Week 1 BRM (Briefing Review Meeting) is the most critical event in the entire timeline — not the ORM, not the ARM. The BRM is where every human-layer failure gets pre-scripted:

- Volunteer sponsor-intercept line (F19)
- Ops Lead Deputy activation trigger (F16)
- Plan C announcement script (F14)
- Float pre-authorization rules (F17)
- Mid-fest payment dispute script (F20)

**Fix-cost pattern:** Of the 7 stress-test fixes, all are protocol-level. Zero required budget. Zero required structural redesign. Zero required rebuilding an existing document. This is the signature of a plan that bends without breaking — the architecture was right; the human interfaces needed scripting.

---

## 6 — KNOWN RESIDUAL VULNERABILITIES

Failures acknowledged but not fully mitigated. Documented honestly rather than hidden.

| # | Vulnerability | Where Acknowledged | Why Not Fully Mitigated |
|---|--------------|---------------------|--------------------------|
| F31 | Contingency reserve (₹2L) covers only 10% of a ₹20L sponsor withhold | `contingency_budget.md` Step 7, reinforced in `adversarial_stress_test.md` Injection 3 meta-note | The 20% budget cut (₹40L gap) was absorbed by halving the reserve from ₹4L to ₹2L. Further reserve increases require cutting events. Accepted trade-off: budget recovery depends on negotiation, not reserve absorption. |
| F32 | No like-for-like South Park replacement exists in Pilani | `48hr_action_plan.md` Track B | Main audi is a smaller venue with different production spec. The plan does not pretend otherwise. This is a real capacity reduction if South Park falls through, not a lateral swap. |
| F33 | Previous Controls COSTAA being unreachable would significantly weaken Crisis 3 recovery | `48hr_action_plan.md` Hour 0–2 Decision A "NO" branch | No perfect substitute for institutional memory. Fallback is most senior sub-head, which is operationally functional but vendor-relationship-weaker. |
| F34 | RACI assumes compliance — no protocol for panic-driven lane breaks beyond the volunteer intercept script | `adversarial_stress_test.md` Injection 3 Break Point 1 | F19 covers the volunteer-layer. Mid-level panic (zone coordinator goes rogue under pressure) still depends on the Ops Lead catching it fast. Accepted: some failures are only caught after the fact. |

---

## FAILURE LOG SUMMARY

| Category | Count |
|----------|-------|
| Cascade failures in dependency maps | 9 (F1–F9) |
| AI-suggested frames rejected | 4 (F10–F13) |
| Stress test breaks identified and fixed | 8 (F14–F21) |
| Top-priority risks in register | 9 (F22–F30) |
| Known residual vulnerabilities | 4 (F31–F34) |
| **Total distinct failure modes surfaced** | **34** |

Every entry above is either (a) mapped in the dependency maps, (b) rejected during planning, (c) fixed after stress testing, (d) carrying a named owner and mitigation in the risk register, or (d) honestly acknowledged as a residual trade-off. No failure mode has been glossed over.

The pattern across all 34 entries: the plan's structure is correct. The failures live at the human-layer, the negotiation-layer, and the budget-trade-off-layer — which is exactly where a real fest ops plan gets tested, not in the org chart.

---

*Cross-reference:*
- `48hr_action_plan.md` — F1–F13
- `risk_register.md` — F22–F30
- `communication_protocol.md` — fixes for F15, F16, F17, F18, F19, F20
- `ops_playbook.md` — fixes for F14, F21
- `adversarial_stress_test.md` — F14–F21 original stress-test analysis
- `contingency_budget.md` — F31
