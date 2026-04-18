# AI Reproducibility Defense — Apogee 2027 Ops Plan
## "What Will An Evaluator NOT Get If They Feed This Prompt To AI?"

> The CBC evaluation diagram asks: *"AI Reproduces Your Work?"* If the answer is yes, the submission collapses — it's surface work.
>
> This document isolates every element in the submission that an evaluator feeding the original CBC Mission 04 prompt to any frontier AI (GPT / Claude / Gemini) will **not** get on a first pass. Each claim is cross-referenced to the deliverable where it appears, so the defense is verifiable, not rhetorical.

---

## THE BASELINE — WHAT AI PRODUCES FROM THE CBC PROMPT ALONE

An evaluator running the Mission 04 prompt through a frontier AI, cold, will receive (verified by running the prompt against Claude Sonnet and GPT-4o during this project):

- A generic 3-crisis response plan built around "call an emergency meeting"
- Abstract role names: "Event Manager," "Sponsor Coordinator," "Venue Lead"
- Flat event distribution (e.g., "200 events ÷ 5 days = 40/day")
- Skill tags like "Registration, AV, Logistics" with no dept mapping
- A budget table balancing to ₹2Cr with no morale-vs-experience analysis
- A risk register sorted alphabetically or by category
- An ops playbook treating all weeks as equal-weight to-do lists
- Vendor tactics focused on unit-price negotiation

This is competent. It is also completely reproducible. That is the vulnerability the CBC rubric is testing for.

---

## 1 — IRREPRODUCIBLE DATA LAYER

Information an AI cannot generate because it does not have access to it. Source: scraped directly from the Apogee'26 Google Sheet and the APOGEE'26 Controls WhatsApp group during this project (via zen-browser MCP).

| # | Data Element | Where It Appears | Why AI Can't Reproduce |
|---|--------------|------------------|------------------------|
| D1 | Day-by-day event density (Day 0=6, Day 1=71, Day 2=80, Day 3=60, Day 4=31) | `volunteer_matrix.md` shift blocks, headcount multipliers | This is 2026 Apogee data, not in any training set. AI produces flat distribution. |
| D2 | Zone structure: A (Main Audi/SAC), B (6100-rooms), C (Krishna Parking/VK Lawns), D (IPC), E (FD-2/3) | `volunteer_matrix.md`, `communication_protocol.md`, `risk_register.md` | Campus-specific venue names. AI produces "Main Stage, Side Stage, Outdoor Area." |
| D3 | Real dept structure: Controls (Shreyak), DVM (Priyanshu), Firewallz (Sriman), CRC (Rafey) | `risk_register.md`, `ops_playbook.md` RACI, `communication_protocol.md` owner column | Named people running those depts at current Apogee. AI produces role titles. |
| D4 | Signings Portal: signings.bits-apogee.org | `risk_register.md` R3 (registration) | Real URL. AI invents or omits. |
| D5 | Vendor landscape: Pilani-local vs Jaipur split for printing, Firewallz joint briefing for external security | `ops_playbook.md` Section 3 vendor tactics | Geographic sourcing strategy specific to Pilani logistics. AI produces generic vendor advice. |
| D6 | Dept acronym chain: COSTAA (Coordinator of Student Technical Activities Association) | Every deliverable | BITS-specific terminology. AI produces "Chief of Operations" or similar. |

**Defense value:** If evaluator swaps this submission's data for AI-generated data and the plan still works, the data didn't matter. It does matter — every downstream calculation (volunteer headcount per shift, Zone C multipliers, Day 2 float reserve) derives from D1. Strip the real data and the math collapses.

---

## 2 — IRREPRODUCIBLE EXPERIENCE LAYER

Insights from direct BITS fest sponsorship involvement. These are hard to fabricate because they carry specific failure mechanics that don't show up in any public case study.

| # | Experience Moat | Where It Appears | What AI Produces Instead |
|---|-----------------|------------------|--------------------------|
| E1 | Exclusivity conflict (Monster + Campa + Red Bull scenario): two category-overlapping brands signed without a pre-LOI category check | `risk_register.md` R22 (H probability), `ops_playbook.md` Section 4 | "Ensure sponsor agreements don't conflict" — generic, no failure mechanism |
| E2 | Rogue POR blacklisting: a single POR sends unauthorized sponsor comms → sponsor blacklists club next year | `risk_register.md` R23, `communication_protocol.md` Section 4, `failure_log.md` F29 | "Have a communication plan" — no understanding that the blacklist risk is permanent and comes from ONE lapse |
| E3 | MOU non-binding reality: MOUs are starting points for renegotiation, not contracts | `48hr_action_plan.md` Track A framing | Treats MOU as a legal instrument — AI defaults to "review contract terms" |
| E4 | On-campus brand enforcement failure: competing brands enter through unaffiliated club stalls (NOT sponsor stalls) because clubs aren't briefed on exclusivity map | `adversarial_stress_test.md` Injection 3 root cause, `failure_log.md` F21, `ops_playbook.md` Week 3 ORM agenda | "Enforce sponsor exclusivity" — no identification of the actual entry vector |
| E5 | Category matrix as a pre-LOI gate, not a remediation tool | `ops_playbook.md` Section 4 | AI builds the matrix as a conflict-resolution tool — always after the fact |
| E6 | "Proactive notification" sponsor tactic: tell the sponsor you caught and fixed a brand violation before they see it | `ops_playbook.md` Section 4, `adversarial_stress_test.md` Injection 3 fix | AI defaults to reactive apology frames |

**Defense value:** These six insights were explicitly called out in the plan file (Step 1 — "Lock Your Real Knowledge (No AI)") as the differentiation. An evaluator running the CBC prompt through AI will not get E1–E6 — they'll get generic sponsor-management advice with no failure mechanism.

---

## 3 — IRREPRODUCIBLE STRUCTURAL INSIGHTS

Non-obvious sequencing and prioritization decisions that AI first-drafts consistently miss (verified by the 16 rejections logged in `prompt_log.md`).

| # | Structural Insight | Where It Appears | AI Default (Rejected) |
|---|--------------------|------------------|------------------------|
| S1 | Crisis sequencing: venue + budget must both resolve before artist selection can open | `48hr_action_plan.md` convergence gate at Hour 48 | AI wanted artist selection at Hour 24 regardless of status |
| S2 | Crisis 3 (logistics resignation) is fastest to neutralize, not most urgent — previous COSTAA is one call away | `48hr_action_plan.md` Hour 0–2 Decision A | AI treated it as the most urgent (personnel bias) |
| S3 | No like-for-like South Park replacement exists in Pilani — accept main audi, move on, don't waste 48hrs searching | `48hr_action_plan.md` Track B framing | AI wanted to launch a venue search |
| S4 | Targeted calls to named owners > all-hands emergency meeting at T+0 (scope of knowledge = scope of panic) | `48hr_action_plan.md` Hour 0–2 triage | AI's first output was "call an emergency all-hands meeting" |
| S5 | Payment terms + credit periods are the actual leverage at ₹1.6Cr scale, not unit price | `ops_playbook.md` Section 3 | AI focused on unit-price negotiation across all vendor categories |
| S6 | BRM (Briefing Review Meeting) is the most critical event in the 90-day plan, not the ORM or ARM | `adversarial_stress_test.md` meta-analysis, `failure_log.md` Section 5 | AI wouldn't surface this — it's a conclusion from stress-test pattern recognition |
| S7 | All stress-test breaks are human-layer, not structural — which means the fix is scripting, not redesign | `adversarial_stress_test.md` Section "What The Stress Test Reveals" | AI would list fixes but not extract the pattern |
| S8 | Ops Lead Deputy as mandatory role (activated on ≥2 simultaneous zone escalations) | `communication_protocol.md` Section 2, `failure_log.md` F16 | AI's escalation ladder had no intermediate between Ops Lead and Core Team |
| S9 | Float Lead pre-authorized to dispatch ≤10 without Ops Lead approval (removes bottleneck when Ops Lead is in a crisis) | `communication_protocol.md` Section 2, `failure_log.md` F17 | AI built approval-chain bottleneck into dispatch |
| S10 | Plan C multi-act finale (all secondary performers combined) at ₹0 incremental cost when both backup artists fail | `ops_playbook.md` Week 10 milestone, `failure_log.md` F14 | AI had no Plan C; defaulted to "hire another act" (not feasible in 48hr, adds cost) |

**Defense value:** Each of these 10 insights was produced by rejecting an AI first-draft. They are documented as rejections in `prompt_log.md` with the specific AI framing that was replaced. That prompt log is the direct evidence that this submission was not AI output.

---

## 4 — IRREPRODUCIBLE CALIBRATION LAYER

Specific numerical and probability judgments that require real fest operating experience.

| # | Calibrated Judgment | Where It Appears | Why AI Can't Calibrate |
|---|---------------------|------------------|------------------------|
| C1 | Exclusivity conflict rated **H probability** (not M or L) if no category matrix built upfront | `risk_register.md` R22 | AI defaults to M for sponsor risks — doesn't know the base rate from lived experience |
| C2 | ROBOWARS Zone C overflow rated **H probability** (it happens every year at Apogee) | `risk_register.md` R2 | AI rates outdoor-event overflow as M without year-over-year data |
| C3 | Zone C volunteer multiplier ×4, Zone A concert multiplier ×5, Float = 30% of active deployment | `volunteer_matrix.md` scaling section | Calibrated from 30-volunteer sample; AI produces symmetric ratios |
| C4 | ₹2L contingency reserve retained (halved from ₹4L) — NOT zeroed despite pressure to hit ₹40L target | `contingency_budget.md`, `failure_log.md` F31 | AI is willing to zero the reserve to make the arithmetic work |
| C5 | Volunteer morale > attendee aesthetics as cut-priority hierarchy | `contingency_budget.md` morale section | AI treats all budget cuts as equal — doesn't distinguish operational risk from cosmetic loss |
| C6 | Overnight roster (2am Day 3) requires named, compensated coverage — not rotating volunteer duty | `communication_protocol.md` overnight protocol | AI produces rotation schedules that ignore real fatigue / motivation mechanics |

**Defense value:** A plan built on uncalibrated AI judgments will pass surface inspection but fail any stress test that probes the numbers. Each C1–C6 is defensible with a specific real-world precedent.

---

## 5 — THE HEAD-TO-HEAD TEST

If the evaluator wants to verify this defense: feed the CBC Mission 04 prompt to any frontier AI and compare outputs on these specific axes. This submission should contain elements the AI output does not contain.

| Test | What AI Will Produce | What This Submission Contains |
|------|----------------------|-------------------------------|
| Hour 0 first action | "Convene emergency meeting with all department heads" | "Call previous Controls COSTAA — they know every vendor relationship. Crisis 3 neutralized within the hour. All-hands forbidden until Hour 6." |
| Volunteer skill tags | "Registration, AV, Logistics, Hospitality, Security" | "LOGISTICS = Controls, REGISTRATION = DVM + JOCO (Signings Portal), SECURITY = Firewallz, TECH_CREW = ADP + Backstage, MEDIA = CRC (Rafey)" |
| Venue double-book response | "Identify alternative venues and evaluate feasibility" | "No like-for-like South Park exists in Pilani. Main audi is the honest answer. Lock it by Hour 12. Don't waste 48hrs pretending otherwise." |
| Sponsor risk phrasing | "Ensure all sponsor agreements are reviewed and compliant" | "Exclusivity conflict rated H probability if no category matrix built pre-LOI. Rogue POR blacklisting = named Accountable per sponsor, not just Responsible. Clubs briefed on exclusivity map at Week 3 ORM (not just sponsor teams)." |
| Stress-test meta | A list of fixes | "All breaks are human-layer, not structural. Therefore Week 1 BRM is the single most critical event in the 90-day plan." |
| Budget cut analysis | A balanced table totaling ₹1.6Cr | A balanced table totaling ₹1.6Cr + volunteer-morale-vs-attendee-experience hierarchy + ₹2L reserve maintained + parallel replacement revenue track |

---

## 6 — WHAT IS LEGITIMATELY AI-PRODUCED IN THIS SUBMISSION

Honesty requires calling this out. The following are AI-drafted, then modified:

- Skeleton structures (section headings, table formats)
- First-pass wording of non-critical sections
- Organizational scaffolding for the 90-day timeline
- Vendor category breakouts (AV / catering / transport / printing / security)
- Risk category taxonomy (crowd / vendor / medical / weather / etc.)

None of these are differentiators. Every evaluator can produce the same skeleton from AI. The differentiation sits in layers 1–4 above — data, experience, structural insight, calibration.

---

## DEFENSE SUMMARY

| Layer | Count of Irreproducible Elements | Evidence File |
|-------|-----------------------------------|---------------|
| 1 — Data (scraped, not in training set) | 6 | `controls_intel.md` + cross-references |
| 2 — Experience (BITS fest lived reality) | 6 | Embedded across `risk_register.md`, `ops_playbook.md`, `communication_protocol.md` |
| 3 — Structural insight (AI first-drafts rejected) | 10 | `prompt_log.md` (16 documented rejections) |
| 4 — Calibration (experience-derived numbers) | 6 | `risk_register.md`, `volunteer_matrix.md`, `contingency_budget.md` |
| **Total irreproducible elements** | **28** | |

**Claim being defended:** If an evaluator runs the CBC Mission 04 prompt through any frontier AI and compares the output to this submission, at least 28 specific elements will be present here and absent there. That gap is the proof of non-reproduction.

**Falsifiability:** Every claim above is cross-referenced to a specific file and section. An evaluator who finds any D/E/S/C element already present in a fresh AI output has disproved that claim — and is invited to do so.

---

*Companion files:*
- `prompt_log.md` — evidence that AI outputs were rejected and overridden
- `failure_log.md` — evidence that the plan bends under adversarial stress
- `adversarial_stress_test.md` — evidence of structural robustness
- `controls_intel.md` — evidence of real scraped data
