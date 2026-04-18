# Communication Protocol — Apogee 2027
## Real-Time Ops | 800 Volunteers | 200 Events | Day 0–4

> Built on real Apogee'26 department structure (Controls/DVM/Firewallz/CRC) and venue zones (A–E).
> Answers the real question: *What happens when something breaks at 2am on Day 3?*

---

## SECTION 1 — WHATSAPP CHANNEL ARCHITECTURE

### Design Principle
**One channel per zone. Not one channel for everything.**

A single "Apogee Ops" group with 800 volunteers is noise, not signal. By Day 2, it's unreadable. Zone-specific channels mean every message is relevant to every reader.

### Channel Structure (9 channels total)

| Channel | Members | Purpose |
|---------|---------|---------|
| `OPS-ZONE-A` | Zone A Coord + assigned volunteers (50–80) | Main Audi, SAC Hall — concerts, large events |
| `OPS-ZONE-B` | Zone B Coord + assigned volunteers (80–120) | 6100-series rooms — competitions, panels, workshops |
| `OPS-ZONE-C` | Zone C Coord + assigned volunteers (80–100) | Krishna Parking, VK Lawns, Rotunda — outdoor events |
| `OPS-ZONE-D` | Zone D Coord + assigned volunteers (30–40) | IPC rooms, labs — tech competitions |
| `OPS-ZONE-E` | Zone E Coord + assigned volunteers (20–30) | FD-2/FD-3, Backstage — overnight events |
| `OPS-CORE` | Core Team only (6–8 people) | Ops Lead + 5 dept heads. Strategic decisions only. |
| `OPS-LEADS` | All Zone Coordinators + Ops Lead (7–8 people) | Cross-zone coordination. Escalations from zones land here. |
| `SPONSOR-COMMS` | Named sponsor POCs only (see RACI Section 4) | Sponsor communication. Strictly access-controlled. |
| `FLOAT-DISPATCH` | Float pool (240 volunteers) + Ops Lead | Deployment requests for unassigned reserves. |

### Channel Rules (non-negotiable)
1. **Zone channels = ops only.** No casual chat, no forwards, no reactions to non-critical messages.
2. **Message format** (mandatory for all zone updates):
   ```
   [ZONE-X] [SEVERITY: INFO/WARN/CRIT] [HH:MM] — One line description.
   ```
   Example: `[ZONE-C] [CRIT] [02:14] — ROBOWARS crowd overflow at Krishna Parking Gate 2. Need 3 CROWD_MGMT immediately.`
3. **No volunteer is in more than 2 channels** (own zone + float if applicable).
4. **Core Team is not in zone channels** — they read `OPS-LEADS` only. They should not be flooded with granular ops.
5. **Float requests go through `FLOAT-DISPATCH` only** — not directly to individual float volunteers.

---

## SECTION 2 — ESCALATION LADDER

### Standard Path (all non-emergency issues)

```
Volunteer notices issue
    ↓
Posts in zone WhatsApp channel [OPS-ZONE-X]
    ↓ (no response in 5 mins)
Direct message to Zone Coordinator
    ↓ (Zone Coord cannot resolve in 10 mins OR issue is cross-zone)
Zone Coord posts in OPS-LEADS with [ESCALATE] tag
    ↓ (Ops Lead triages)
Ops Lead resolves directly OR pulls Core Team via OPS-CORE
```

### Escalation Levels

| Level | Role | Contact Method | Max Response Time | Owns |
|-------|------|---------------|------------------|------|
| L1 | Buddy (zone partner) | WhatsApp DM | 3 mins | Micro-issues: volunteer missing from post, equipment question |
| L2 | Zone Coordinator | Zone channel | 5 mins | Zone-level issues: venue problem, crowd spike, volunteer conflict |
| L3 | Ops Lead | `OPS-LEADS` + direct call | 5 mins | Cross-zone issues, resource reallocation, safety concerns |
| L4 | Core Team | `OPS-CORE` + direct call | Immediate | Crises: venue failure, medical emergency, sponsor conflict, blacklist-risk situation |

### Who Calls Whom (named owners, Apogee'27 framework)

| Situation | First Call | If Unreachable |
|-----------|-----------|----------------|
| Venue access issue | Controls head (Ops Lead equivalent in '27) | Avinash SR / Pushkar Controls |
| Gate / vehicle entry | Firewallz POC | +91 94929 71942 (real '26 number — replace for '27) |
| Sponsor comms crisis | Named sponsor POC (see Section 4) | Ops Lead direct |
| Medical emergency | First Aid lead → Campus health center | Ops Lead |
| AV failure (Zone A) | Tech Crew lead | Backup AV vendor (pre-agreed in vendor plan) |
| Volunteer no-show | Zone Coordinator → Float-Dispatch | Ops Lead if Float depleted |

### Ops Lead Deputy (multi-zone crisis protocol)

**Activated when:** ≥2 zone escalations hit `OPS-LEADS` within 10 minutes of each other.

- Ops Lead handles the higher-risk zone (Zone A if concert active; Zone C if outdoor crowd active)
- Deputy handles the other escalating zone with full Ops Lead authority for that zone during the crisis
- No activation call needed — Deputy monitors `OPS-LEADS` and auto-activates on trigger
- Deputy must be on-campus and phone-on-loud for the duration of the fest

**Float pre-authorization rule:** Float Lead is pre-authorized to dispatch up to 10 float volunteers to any zone without Ops Lead approval. They post notification in `OPS-LEADS` simultaneously. This removes the approval bottleneck when Ops Lead is managing a parallel crisis.

---

## SECTION 3 — 2AM DAY 3 CRISIS PROTOCOL

### Why Day 3 2am Specifically

Day 3 runs ROBOWARS overnight + Bollywood Nite (South Park). Both are simultaneously active at 2am. This is the highest-risk overnight window:
- Fatigue: Coordinators and volunteers are on Day 3 of a 5-day fest
- Crowd density: ROBOWARS attracts overnight walk-ins
- Skeleton crew: Night shift runs at 40% of evening headcount (100 volunteers total)
- Core Team is asleep or off-duty

### The Protocol (what actually happens step by step)

**TRIGGER:** Any message in a zone channel tagged `[CRIT]` between 22:00 and 06:00.

```
Step 1 — Zone Coordinator assesses (0–3 mins)
  → Can I resolve with current zone resources?
      YES → Resolve, log in zone channel, no escalation
      NO  → Proceed to Step 2

Step 2 — Zone Coordinator posts in OPS-LEADS [ESCALATE] (3–5 mins)
  Format: [ZONE-X] [ESCALATE] [02:xx] — Brief description. Resources needed: X. Lives at risk: Y/N
  → Ops Lead is ALWAYS on-call during overnight windows (non-negotiable roster commitment)

Step 3 — Ops Lead triages (5–10 mins)
  → Dispatches float volunteers via FLOAT-DISPATCH
  → Calls vendor/external support if needed
  → If lives at risk: calls campus security + health center IMMEDIATELY (no delay for internal comms)
  → If issue requires Core Team: calls (not messages) Core Team head

Step 4 — Resolution log (within 30 mins of resolution)
  → Zone Coord posts resolution in OPS-LEADS
  → Format: [ZONE-X] [RESOLVED] [HH:MM] — What happened. What was done. Residual risk: Y/N
```

### Overnight Roster Commitment

| Role | Night Shift Requirement |
|------|------------------------|
| Ops Lead | On-call mandatory 22:00–06:00 all 5 nights. Phone on loud. |
| Zone Coord (A, C) | Physically present for Zone A concerts and Zone C outdoor overnight. |
| Zone Coord (B, D, E) | On-call via phone. Not required to be physically present. |
| Float Lead | On-call. Must be able to dispatch within 15 mins of message. |
| Core Team | Reachable by direct call only. No WhatsApp expected. |

### The One Rule That Prevents Everything

> **Never have a single point of failure on overnight ops.**

Every overnight post has a minimum of 2 volunteers. Every Zone Coord has a named backup. Ops Lead has a designated deputy for the 2am–5am window (lowest-traffic hours) when fatigue-induced errors peak.

---

## SECTION 4 — SPONSOR COMMS RACI

### The Problem This Section Solves

In my experience at a BITS fest, a single POR sent an unauthorized communication to a sponsor that contradicted the official position. The sponsor escalated. The club was blacklisted for the following year.

This is not hypothetical. I watched it happen.

### RACI Structure (Sponsor Communication)

| Activity | Responsible | Accountable | Consulted | Informed |
|----------|-------------|-------------|-----------|---------|
| Initial sponsor outreach | Sponsorship Head | Ops Lead | Core Team | — |
| LOI / MOU drafting | Sponsorship Head + Ops Lead | Core Team | Legal/Admin | — |
| Day-of sponsor reception | Named Hospitality POC (1 per sponsor) | Ops Lead | Zone A Coord | Sponsorship Head |
| On-campus brand placement enforcement | Firewallz POC + Controls Coord | Ops Lead | — | Sponsorship Head |
| Sponsor complaint handling | Ops Lead | Core Team | Sponsorship Head | — |
| Post-fest sponsor debrief | Sponsorship Head | Ops Lead | — | Core Team |

### Named Owner Per Sponsor (Mandatory)

Every sponsor gets exactly:
- **1 Named POC** (Responsible — single point of contact for day-of logistics)
- **1 Named Backup POC** (consulted if primary is unreachable)
- **0 other people authorized to communicate directly with that sponsor**

This is enforced via `SPONSOR-COMMS` channel access control — only named POCs are members.

### Universal Volunteer Intercept (briefed at BRM to ALL 800 volunteers)

If any sponsor representative approaches any volunteer — about brand, complaints, logistics, or anything else — the volunteer has exactly one line:

> **"Let me connect you directly with [Ops Lead name] right now."**

Then call Ops Lead immediately. Do not engage further. Do not apologize, explain, or promise anything.

This is not about distrust. It's about protecting volunteers from being put in an impossible position by a sponsor rep who wants answers on the spot.

### What "Going Rogue" Looks Like (and how to catch it)

| Rogue Action | Early Warning Signal | Response |
|-------------|---------------------|---------|
| Unauthorized WhatsApp to sponsor | Sponsor mentions something that wasn't in the official script | Immediate POC replacement + formal apology from Ops Lead |
| Brand placement outside agreed zone | Sponsor stall/banner appears in wrong zone | Firewallz physically enforces boundary within 15 mins |
| Discount/upgrade promise not in MOU | Sponsor requests something "as discussed" that nobody authorized | Ops Lead takes over comms, review all recent messages from that POC |
| Over-promising on deliverables | Sponsor has expectations we can't meet | Emergency Core Team call, honest downgrade conversation |

### Sponsor Category Matrix (Exclusivity Enforcement)

| Category | Exclusivity Tier | Enforcement |
|---------|-----------------|-------------|
| Title Sponsor (₹40L+) | Full exclusivity — no competing brand on campus during fest | Firewallz gate check on all incoming materials. Controls enforces schedule (no competing brand at any event). |
| Associate Sponsor (₹10–40L) | Category exclusive — no other brand in same product category | Zone-level enforcement. Coord checks stall placement before Day 0. |
| Category Sponsor (₹5–10L) | Category exclusive within assigned zone only | Zone Coord responsible. Check before each day begins. |
| Non-exclusive Sponsor (<₹5L) | No exclusivity rights. Must accept competing brands may be present. | Communicate clearly at MOU stage. No day-of enforcement needed. |

> **Non-obvious insight:** The exclusivity conflict doesn't blow up during the fest — it blows up 3 weeks before when LOIs have been sent without checking the category matrix. Build the matrix before sending the first LOI, not after.

### Mid-Fest Sponsor Payment Dispute (Ops Lead script)

If a title or associate sponsor threatens to withhold payment mid-fest due to a perceived breach:

```
Step 1 — Acknowledge without admitting liability:
"I understand your concern. We take your exclusivity guarantee seriously.
Let me show you what we're doing right now."

Step 2 — Immediate physical action (do this before anything else):
Show Firewallz confirmation that competing brand has been removed.
"The competing material has been removed. Here's confirmation from our security team."

Step 3 — Compensatory offer (pre-approved by Core Team at Week 1 BRM):
"We'd like to add [additional social post / extended logo placement /
dedicated MC mention] to make this right."

Step 4 — On the payment question specifically:
"Any conversation about contract terms needs our Core Team on the call.
I can have them available within 30 minutes. I want to resolve this
properly, not quickly."
```

**Do not:** commit to a refund, admit liability, or make any promise not pre-approved by Core Team.
**Do:** act on the physical enforcement immediately, before the conversation goes further.

---

### Headliner Cancellation — Title Sponsor Script

When the headliner cancels, the title sponsor's brand is on every piece of promotional material for that concert. They need to hear from Ops Lead within 2 hours of the cancellation — before they find out through social media.

```
"Our headliner has had a medical emergency. We're activating our backup act,
which we pre-confirmed for exactly this scenario.

Your brand remains in first position on all materials — we're adding a
dedicated social announcement tag for the replacement act that will reach
[X] followers.

We'll have a full briefing for you by tomorrow morning."
```

No apology, no panic — clarity and a compensatory offer. The title sponsor needs to know they're protected, not that you're scrambling.

**Plan C (if both backup artists fail):** Convert closing night to an 'Apogee All-Stars' multi-performance finale — all secondary concert performers (Bollywood Nite / Fusion Nite artists, already contracted) perform a combined set on the main stage, MC-hosted. Cost = ₹0 additional. MC is briefed on this possibility from Day −14.

---

## SECTION 5 — CRISIS BROADCAST FORMAT

When something large breaks (venue failure, medical emergency, major crowd issue), the broadcast format prevents information overload:

### Broadcast Template

```
🔴 [CRISIS BROADCAST] [HH:MM Day X]
ZONE: [A/B/C/D/E / ALL]
SITUATION: [One line. No context, no explanation.]
IMMEDIATE ACTION REQUIRED FROM: [Role/Channel]
STATUS: ACTIVE / CONTAINED / RESOLVED
```

**Example:**
```
🔴 [CRISIS BROADCAST] [02:14 Day 3]
ZONE: C
SITUATION: ROBOWARS overflow at Krishna Parking Gate 2. ~200 people, 3 volunteers on post.
IMMEDIATE ACTION REQUIRED FROM: FLOAT-DISPATCH — send 5 CROWD_MGMT now
STATUS: ACTIVE
```

**What the broadcast is NOT:**
- Not a paragraph explaining background
- Not a question asking what to do
- Not a blame message
- Not a forward from another group

One message. Actionable. Resolved or escalated within 15 minutes.

---

## PROMPT LOG ENTRY (for submission)

**Prompt used:** "Build a real-time communication protocol for Apogee 2027 ops. Answer: what happens when something breaks at 2am on Day 3? Include: WhatsApp channel structure (zone-based, not all-in-one), escalation ladder with response times, overnight roster commitments, sponsor comms RACI with named owners per sponsor, and crisis broadcast format. Ground it in the real venue zones and dept structure from Apogee'26."

**Output:** This document.

**Decision:** Modified — added the sponsor category matrix (title/associate/category/non-exclusive tiers) and the specific insight that exclusivity conflicts surface at LOI stage, not during the fest. Rejected generic "have a communication plan" framing. The rogue POR story is real and the RACI structure directly responds to it.
