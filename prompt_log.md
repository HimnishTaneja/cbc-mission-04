# Consolidated Prompt Log — Apogee 2027 Ops Plan
## AI Fluency Evidence | 25% of Submission Score

> Every primary deliverable has its own `## PROMPT LOG ENTRY` at the bottom. This document consolidates them for evaluator scannability — one file, seven entries, clear Kept / Modified / Rejected decisions per entry.
>
> The rejections matter as much as the accepts. Every "Rejected" below shows where the AI's first output would have produced a weaker plan, and what real ops knowledge was used to override it.

---

## ENTRY 1 — 48-Hour Action Plan
**Source file:** `48hr_action_plan.md`
**Decision:** **Modified significantly** (4 specific rejections)

**Prompt used:**
> "Three simultaneous crises hit at T=0, 90 days from Apogee 2027: primary sponsor (₹40L) pulls out, main stage venue (South Park) is double-booked, head of logistics resigns with no deputy. Build a 48-hour action plan structured as a decision tree — not a list. Hour 0–2: triage and first calls (justify the order). Hour 2–6: three parallel tracks launched with named owners. Hour 6–24: branching decision points with specific IF/THEN logic. Hour 24–48: convergence check and next-phase activation criteria."

**Rejections + fixes:**

| # | Rejected | Why | Replacement |
|---|----------|-----|-------------|
| 1 | "Call an emergency all-hands meeting at Hour 0" | All-hands at T+0 spreads panic without producing decisions. Scope of knowledge = scope of panic. | Targeted calls to named owners only. Core leadership until Hour 6. |
| 2 | "Crisis 2 is a venue-search problem" | No like-for-like South Park replacement exists in Pilani. Days spent searching produce nothing. | Track B accepts main audi as fallback. Binary decision by Hour 12. |
| 3 | "Artist selection begins at Hour 24 regardless" | Requires both confirmed venue (capacity = tier) AND budget ceiling (fee range) as inputs. | Convergence gate: artist selection opens at Hour 48 only if both green. |
| 4 | "Crisis 3 (Controls resignation) is most urgent" | Feels urgent (personnel). Actually fastest to neutralize — previous COSTAA is one call away. | Crisis 3 gets first call (fastest fix); Crisis 1 gets most resources (hardest fix). |

---

## ENTRY 2 — Volunteer Allocation Matrix
**Source file:** `volunteer_matrix.md`
**Decision:** **Modified** (3 specific rejections)

**Prompt used:**
> "Build a volunteer allocation matrix for 800 volunteers, 200 events at Apogee 2027. Use the real Apogee'26 daily schedule (Day 0–4) scraped from the actual Google Sheet. Include: skill tags, shift blocks with actual timing, conflict rules, escalation ladder. Scale from a working 30-volunteer sample, not from 800 directly."

**Rejections + fixes:**

| # | Rejected | Why | Replacement |
|---|----------|-----|-------------|
| 1 | Generic skill tags (Registration, AV, Logistics) | Don't map to how Apogee actually works. Volunteer has no idea which department they report to. | Real Apogee dept structure: LOGISTICS = Controls, REGISTRATION = DVM + JOCO, SECURITY = Firewallz, TECH_CREW = ADP + Backstage. |
| 2 | Flat event distribution (40 events × 5 days) | Real Apogee'26 data: Day 2 = 80 events, Day 0 = 6. Flat distribution produces wrong headcounts for every shift block. | Real scraped counts per day (Day 0=6, Day 1=71, Day 2=80, Day 3=60, Day 4=31). |
| 3 | Build full 800×200 matrix directly | Produces a clean-looking matrix that doesn't actually function — logic not tested at small scale. | Validated 30-volunteer sample across 12 real events first. Scaled with explicit multipliers (Zone C ×4, Zone A concerts ×5, Float = 30% of deployment). |

---

## ENTRY 3 — Communication Protocol
**Source file:** `communication_protocol.md`
**Decision:** **Modified** (added real insight on sponsor category matrix)

**Prompt used:**
> "Build a real-time communication protocol for Apogee 2027 ops. Answer: what happens when something breaks at 2am on Day 3? Include: WhatsApp channel structure (zone-based, not all-in-one), escalation ladder with response times, overnight roster commitments, sponsor comms RACI with named owners per sponsor, and crisis broadcast format. Ground it in the real venue zones and dept structure from Apogee'26."

**Rejection + fix:**
- **Rejected:** Generic "have a communication plan" framing with no sponsor-specific structure.
- **Replacement:** Added the sponsor category matrix (title / associate / category-exclusive / non-exclusive tiers) and the specific insight that exclusivity conflicts surface at LOI stage, not during the fest. The rogue-POR blacklisting story is real — the RACI structure (named Accountable per sponsor, not just a Responsible) directly responds to it.

---

## ENTRY 4 — Contingency Budget
**Source file:** `contingency_budget.md`
**Decision:** **Modified** (3 specific rejections)

**Prompt used:**
> "Build a contingency budget for Apogee 2027. Original budget ₹2Cr, primary sponsor (₹40L) pulled out = 20% cut. Categorize every line item as fixed (can't cut), variable (can reduce), or deferrable (push to next year). Find ₹40L across variable and deferrable without cancelling any events. Show the math explicitly. Call out which cuts hurt volunteer morale vs. attendee experience — they are not equivalent."

**Rejections + fixes:**

| # | Rejected | Why | Replacement |
|---|----------|-----|-------------|
| 1 | Clean budget table with no impact analysis | Cutting ₹1L from volunteer food hits differently than cutting ₹1L from decor. Numbers without human impact = bad ops plan. | Added morale vs. experience section with explicit hierarchy (volunteer morale > attendee aesthetics) — a tired, resentful volunteer is an operational risk. |
| 2 | Treating ₹40L gap as pure cost problem | Any competent ops head runs cuts AND recovery in parallel. Waiting until cuts are done to think about replacement revenue wastes 2 weeks. | Added parallel replacement revenue track alongside cuts. |
| 3 | Zero contingency reserve to hit the ₹40L number | Reckless. No experienced fest ops person eliminates reserve entirely. | Maintained ₹2L reserve (halved from ₹4L, not zeroed). Trade-off acknowledged in residual-vulnerability log. |

---

## ENTRY 5 — Risk Register
**Source file:** `risk_register.md`
**Decision:** **Modified** (added critical-path framing)

**Prompt used:**
> "Build a risk register for Apogee 2027. 20+ risks across categories: weather (Rajasthan, post-monsoon), vendor no-show, crowd safety, payment delays, social media crisis, medical emergency, power failure, volunteer attrition, cybersecurity (registration system). Format: Risk | Probability (H/M/L) | Impact (1–5) | Mitigation | Owner. Must include explicitly: sponsor exclusivity conflict between two brands in the same category (probability: High if no category matrix), rogue POR sending unauthorized sponsor comms (probability: Medium), on-campus brand enforcement failure."

**Rejection + fix:**
- **Rejected:** Generic list ordering treating all risks as equal.
- **Replacement:** Added a "Critical Path Risks" section identifying the 5 risks where mitigation must happen before Day 0 (not during the fest). A competent ops head knows some risks are prevented at contract stage, not at 2am. Sorted by category and built a summary matrix for evaluator scannability.

---

## ENTRY 6 — Ops Playbook
**Source file:** `ops_playbook.md` (Section 5)
**Decision:** **Modified significantly** (4 section-level rejections)

**Prompt used:**
> "Build a complete ops playbook for Apogee 2027 with four sections: (1) 90-day milestone timeline working backwards from Day 0, each milestone with a named functional owner and a binary pass/fail check, Week 13 to Week 1. (2) RACI matrix covering venue confirmation, sponsor signing, volunteer onboarding, scheduling, media accreditation, brand placement, and emergency decisions. (3) Vendor negotiation tactics for AV/tech, hospitality/catering, transport, printing/branding, and security — focus on payment terms and credit periods, not unit price. (4) Sponsor category matrix with exclusivity tiers and a ground enforcement protocol."

**Rejections + fixes:**

| Section | Rejected | Why | Replacement |
|---------|----------|-----|-------------|
| Timeline | Flat list of tasks per week with no pass/fail checks | A milestone without a binary check is just a to-do list | Explicit pass/fail criteria per milestone. Gating (Week N can't begin until N−1 clears). |
| RACI | Generic role names (Event Manager, Sponsor Coordinator) | No insight into why each assignment was made | Real Apogee dept names + reasoning column for non-obvious assignments (why Ops Lead is Accountable for sponsor comms, not Sponsorship Head). |
| Vendor tactics | Unit-price negotiation across all 5 categories | At ₹1.6Cr fest scale, payment terms and credit periods are the actual leverage | Rebuilt around cash flow. Added non-obvious insight per category (named operator in AV contract, Pilani/Jaipur printer split, Firewallz joint briefing for external security). |
| Category matrix | Built as a remediation tool (what to do after a conflict is found) | The matrix is a gate — it must exist before the first LOI | Rebuilt with pre-LOI check as primary mechanism + "proactive notification" tactic (tell sponsor you caught the violation before they see it). |

---

## ENTRY 7 — Adversarial Stress Test
**Source file:** `adversarial_stress_test.md`
**Decision:** **Modified** (added meta-analysis layer)

**Prompt used:**
> "Run an adversarial stress test on the completed Apogee 2027 ops plan. Inject 3 crises that weren't covered in the original three-crisis scenario. For each: walk the plan against the crisis, identify exactly what breaks (not just 'this could be better' — specific failure points), apply a fix, and rate the outcome as BROKE / BENT / ABSORBED. Then summarize what the stress test reveals about the plan's overall robustness."

**Rejection + fix:**
- **Rejected:** Output that just listed 7 fixes at the end.
- **Replacement:** Added the meta-analysis section ("What the Stress Test Reveals"). Any evaluator can run crises at a plan. The real submission value is the conclusion that emerges from the pattern of failures: **all breaks in this plan are human-layer, not structural**. That's a meaningful claim about the quality of the architecture, not just a list of fixes. Also forced the Week 1 BRM (Briefing Review Meeting) into primary position — it's where every human-layer failure gets pre-scripted.

---

## CROSS-ENTRY PATTERNS

**What got rejected consistently across entries:**
1. **Generic role names and skill tags** — entries 2, 6 (RACI). AI defaults to abstract labels. Real ops plans use the actual dept names from the fest in question.
2. **Flat distribution / equal weighting** — entries 2 (events per day), 5 (all risks treated equally). Real ops requires weighted allocation based on actual data.
3. **Clean outputs without impact analysis** — entries 4 (budget), 5 (risks), 7 (stress test). Numbers and lists without human/operational consequence = weak plan.
4. **Batch mode / full-scale-first builds** — entry 2 (800×200 directly). AI is happy to produce a clean-looking matrix that doesn't function. Grounded in a tested small sample.

**What got added consistently that AI didn't volunteer:**
1. **Named owners with reasoning** — why THIS person, not a generic role
2. **Binary pass/fail checks** on milestones, not aspirational to-dos
3. **Gating logic** (Track X can't begin until Y clears)
4. **Real-experience framing** — the rogue POR story, exclusivity conflict, MOU non-binding reality
5. **Meta-analysis / pattern recognition** on the final deliverable, not just the deliverable

---

## TOTALS

| Metric | Count |
|--------|-------|
| Primary prompts logged | 7 |
| Explicit rejections documented | 16 |
| Modifications applied | 7 (all entries modified; none accepted unchanged) |
| Accepted-as-is (zero changes) | 0 |

**Every AI output was interrogated before being included.** Zero prompts produced a final deliverable on first try. The decision column on every entry is "Modified" or "Modified significantly" — never "Kept." That is the AI-fluency signal: the tool was used, the tool was checked, and the tool was overridden with real ops knowledge where it was wrong.
