# Live Injection Response Framework
## For Use DURING the CBC Live Evaluation — Not a Deliverable, a Speaking Protocol

> The evaluator will inject 2 new crises live and ask how the system absorbs them. The failure mode they're testing for: a candidate who panics and rebuilds the plan verbally from scratch. That candidate has submitted a document, not a system.
>
> This framework is the speaking protocol you walk through **out loud**, in order, so the evaluator sees the plan absorbing — not you improvising.

---

## THE 5-STEP RESPONSE PROTOCOL

Walk these 5 steps in sequence, every time, regardless of the injection. Say the step names out loud. Evaluators grade structure, not speed.

### Step 1 — Classify (5 seconds)
Name the category. One of:
- **Safety** (crowd, fire, medical, structural)
- **People** (no-show, injury, rogue actor, key resignation)
- **Sponsor** (brand violation, payment, exclusivity)
- **Weather** (rain, dust, extreme heat, power loss from weather)
- **Tech** (registration, livestream, social media, payment gateway)
- **Vendor** (AV, catering, transport, security, printing)
- **Reputation** (media, social virality, on-stage incident)

Saying the category out loud shows the evaluator you're mapping to a known taxonomy, not inventing.

### Step 2 — Map to RACI Owner (10 seconds)
Name the owner from `ops_playbook.md` Section 2 RACI. Do NOT invent a new role.

Common owners:
- Ops Lead (multi-zone, sponsor disputes, mid-fest negotiations)
- Zone Coordinator + Firewallz POC (crowd, physical safety in a zone)
- First Aid POC + Ops Lead (medical escalation)
- DVM POC — Priyanshu (registration, portal issues)
- Sponsorships COSTAA + Ops Lead (sponsor anything)
- Core Team (reputational, existential, financial>₹5L impact)

If no owner maps: say that. "This doesn't have a pre-assigned owner — I'd escalate to Core Team immediately and Ops Lead would take operational command."

### Step 3 — Walk T+0 / T+24 / T+72 Dependency (30 seconds)
Same grid as the three original crises. What breaks now? What breaks in 24 hours if unresolved? What breaks in 72?

This is the move that proves the plan is a system. The evaluator injected a new crisis; you're applying the **same dependency-mapping method** you used in `48hr_action_plan.md`. You're not rebuilding — you're running the method.

### Step 4 — Apply Nearest Analog From the Failure Log (15 seconds)
Cite a specific F-number from `failure_log.md` that this injection resembles. Examples:
- Sponsor threatens to pull money → "Closest analog is F20 — mid-fest payment dispute. We have a pre-scripted Ops Lead 4-step response in `communication_protocol.md` Section 4. It transfers."
- Volunteer goes silent mid-event → "F16 / F17 — Ops Lead Deputy + Float pre-authorization. Protocol activates."
- Outdoor crowd overflow → "R2 + F23 in the risk register. Zone C already has 40 CROWD_MGMT pre-deployed on ROBOWARS nights."

No exact analog? Say: "This doesn't map cleanly to any existing entry. The closest is [F#], but the gap is [X]. I'd handle [X] by [concrete action]."

### Step 5 — Verdict: Absorb / Bend / Rebuild (5 seconds)
End on a binary rating. Honest ones:

- **Absorb** → "Existing protocol handles this. Owner activates, ladder runs, no new decisions needed."
- **Bend** → "Plan holds but requires one addition — a script / named role / policy — that I can articulate now."
- **Rebuild** → "This breaks the architecture. I'd need to rebuild [specific section]. I'm flagging that honestly rather than pretending the plan absorbs it."

**A real "Rebuild" admission will score higher than a fake "Absorb."** The evaluator knows when you're bluffing. Calibrated honesty is a system signal.

---

## FOUR WORKED EXAMPLES — PRACTICE THESE OUT LOUD BEFORE THE EVAL

### Example A — "Fire breaks out in Zone B at 11pm on Day 2. What do you do?"

1. **Classify:** Safety — specifically fire, R13 in the register.
2. **Owner:** Firewallz POC + Venue Coordinator. First call is Firewallz to evacuate. Second call is Ops Lead in OPS-LEADS channel. Core Team auto-activated by L4 escalation rule.
3. **T+0/24/72:** T+0 — Zone B evacuation, adjacent zones locked down, crowd redirect to Zone A lawn (pre-designated overflow). T+24 — Day 3 events in Zone B rescheduled or relocated, press statement issued. T+72 — insurance, incident report, possible civic investigation.
4. **Analog:** R13 in the register. Plus Injection 2's multi-zone escalation pattern — Ops Lead Deputy activates because crowd management is simultaneously happening in adjacent zones.
5. **Verdict: Absorb.** Fire drill + Firewallz protocol + escalation ladder all pre-exist. Only real decision is whether to cancel Day 3 Zone B events, which Core Team makes within 6 hours.

### Example B — "Major news outlet breaks a story alleging sexual harassment at Day 1's concert. Trending on Twitter by 9am Day 2. What do you do?"

1. **Classify:** Reputation. Adjacent to R20 (social media crisis) but more severe.
2. **Owner:** Core Team IMMEDIATELY. Publications & Correspondence COSTAA drafts response. General Secretary is the public face. Ops Lead does NOT comment.
3. **T+0/24/72:** T+0 — acknowledgment statement within 2 hours, dedicated hotline for complainants, ICC (Internal Complaints Committee) activated per BITS policy. T+24 — independent investigation announced, named committee. T+72 — transparency update regardless of findings status.
4. **Analog:** Doesn't map cleanly. Closest is R20 social media crisis, but the legal/ethical weight is heavier. The plan does not have a pre-written harassment response playbook.
5. **Verdict: Bend, leaning Rebuild.** I'd honestly flag this: a harassment allegation is not primarily an ops problem — it's an institutional integrity problem. The plan gets the ops mechanics right (comms lockdown, single-voice messaging) but a proper response requires the BITS administration's ICC process, not a fest ops playbook. The fest continues, the investigation runs in parallel, and any attempt to frame this as "absorbed by the plan" would be disrespectful to the complainant.

### Example C — "Food poisoning hits 50 attendees on Day 3 morning. Local news is already at the gate."

1. **Classify:** Safety + Vendor (R5 catering failure) + Reputation cascading.
2. **Owner:** First Aid POC (immediate), Ops Lead (coordination), Catering vendor (source), Publications COSTAA (statement).
3. **T+0/24/72:** T+0 — all food service halted fest-wide, hospital transport activated, affected attendees logged. T+24 — FSSAI notification, vendor contract invoked (liquidated damages), alternate catering sourced for remaining 2 days. T+72 — medical follow-up, refund policy for ticketed events if attendance dropped.
4. **Analog:** R5 (catering failure) + R12 (medical) + R20 (reputation). Three existing risks compound. Each has an owner; the integration is what's new.
5. **Verdict: Bend.** Individual risks are pre-mitigated. The multi-risk compounding requires Ops Lead to act as integrator — which is exactly the role the RACI names them for. One addition needed live: a single named person to coordinate the three tracks (suggest: Ops Lead Deputy from F16, since this is a ≥2-track simultaneous escalation).

### Example D — "Title sponsor insists on speaking on the main stage before N2O's performance, with 2 hours' notice. Their rep is at the venue now."

1. **Classify:** Sponsor — specifically scope creep, adjacent to R22/R23 but novel.
2. **Owner:** Ops Lead directly (per RACI, any sponsor dispute → Ops Lead takes over). Sponsorships COSTAA in support for contract reference.
3. **T+0/24/72:** T+0 — Ops Lead meets the rep, reviews the original sponsor agreement for stage-time clauses, consults with artist management (N2O contract likely prohibits unannounced stage additions). T+24 — formal written response on sponsor agreement boundaries. T+72 — relationship recovery plan if the rep is dissatisfied.
4. **Analog:** Closest is F20 (mid-fest payment dispute) — same negotiation frame. Use the 4-step script: acknowledge, show what's possible, compensatory offer, defer to Core Team for anything outside scope. Specifically: "We can't modify the artist's stage slot on 2 hours' notice — their contract prohibits it. What we *can* offer is a 10-second sponsor mention from the MC before N2O takes the stage, plus an expanded social post. We'd like to add that now."
5. **Verdict: Absorb.** This is exactly what the sponsor RACI is designed for. Ops Lead has the authority and the script. No new decisions.

---

## ANTI-PATTERNS — WHAT NOT TO DO

| Don't | Because |
|-------|---------|
| Invent new roles on the spot ("I'd put someone in charge of...") | Signals the RACI is aspirational. Use named roles only. |
| Say "we'd figure it out" or "the team would handle it" | Non-answer. Evaluator grades specificity. |
| Verbally rebuild the plan from scratch | This is exactly the collapse signal. Walk the framework instead. |
| Fake-absorb a crisis the plan doesn't handle | Evaluators probe. A fake absorb gets caught in follow-up. Bend honestly. |
| Skip Step 4 (nearest analog) | This is the step that proves you know your own failure log. It's the highest-signal move. |
| Forget to name documents by filename | Citing `communication_protocol.md` Section 4 or `R13` shows you built the system and remember it. |

---

## PRE-EVAL DRILL

Before the live evaluation, have someone throw 3 injections at you and time yourself running the 5 steps. Target: 60 seconds per injection. The 5-step structure is the muscle memory — practice it until it's automatic.

Good injection categories to rehearse:
- A compound crisis (two things break at once)
- A novel crisis with no direct analog (test Step 4 honesty)
- A crisis where the honest verdict is Rebuild (test that you can admit limits)

If you can handle all three cleanly, the live eval's 2 injections will feel like the 4th and 5th rep, not the 1st and 2nd.

---

## ONE-LINE SUMMARY TO REMEMBER UNDER PRESSURE

> **Classify → Owner → T+0/24/72 → Analog → Verdict.**

If you freeze, recite that line out loud. The answer falls out of the structure.
