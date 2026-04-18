# Volunteer Allocation Matrix — Apogee 2027
## 800 Volunteers | 200 Events | Day 0–4

> Built using real Apogee'26 daily schedule data (248 events across 5 days).
> Event density, venue zones, and shift loads are derived from the actual schedule.

---

## REAL EVENT LOAD (from Apogee'26 schedule)

| Day | Events | Peak Hours | Notes |
|-----|--------|-----------|-------|
| Day 0 | 6 | 23:00–06:00 | Inauguration + overnight specials (NIGHTS WATCH, Murder Mystery, Rotunda Rave) |
| Day 1 | 71 | 10:00–22:00 | Full fest begins. MunSoc Parliament (5 parallel rooms), Hackathons, Sufi Nite |
| Day 2 | 80 | 10:00–23:00 | Busiest day. Youth Parliament, Fusion Nite (South Park), multiple outdoor zones |
| Day 3 | 60 | 14:00–23:00 | ROBOWARS overnight, Bollywood Nite (South Park), talks + competitions |
| Day 4 | 31 | 15:00–23:00 | Closing day. N2O concert (Main Audi), Afterparty (SAC Hall) |

---

## VENUE ZONES (from real schedule venues)

| Zone | Venues | Risk Level | Notes |
|------|--------|-----------|-------|
| Zone A | Main Audi, SAC Hall | HIGH | Large-capacity events, concerts. AV-heavy. |
| Zone B | NAB Audi, Rooms 6100–6164 | MEDIUM | Academic competitions, panels, workshops |
| Zone C | Krishna Parking, VK Lawns, Rotunda | HIGH | Outdoor. Multiple simultaneous stalls. Crowd control critical. |
| Zone D | IPC Rooms (6114–6116), 1201, 1233 | LOW-MEDIUM | Labs, tech comps, contained events |
| Zone E | FD-2/FD-3, Backstage QT | MEDIUM | Overnight events, overnight comps |

---

## SKILL TAGS (mapped to real Apogee departments)

| Tag | Department Owner | Headcount | Responsibilities |
|-----|-----------------|-----------|-----------------|
| LOGISTICS | Controls | 80 | Room allocation, cab booking, travel POC, daily schedule enforcement |
| REGISTRATION | DVM + JOCO | 120 | Signings portal check-in, ticket scanning, event registration desks |
| SECURITY | Firewallz | 60 | Gate entry, vehicle checks, zone perimeter (min 2 per outdoor zone) |
| CROWD_MGMT | Ops Lead + Controls | 100 | Concert zones (South Park/Main Audi), Krishna Parking density events |
| TECH_CREW | ADP + Backstage | 80 | AV for Main Audi, NAB Audi, lighting, sound checks |
| MEDIA | Photog + DVM | 40 | Documentation, BOKEH support, live coverage |
| FIRST_AID | Health Center Liaison | 30 | One per zone during peak hours, always paired |
| HOSPITALITY | Ops Volunteers | 50 | Judge escort, guest speaker support, sponsor reception |
| FLOAT | Reserve Pool | 240 | Unassigned buffer. 30% reserve (college fest standard — unplanned events, replacements) |
| **TOTAL** | | **800** | |

---

## SHIFT BLOCKS (based on actual event timing patterns)

Three shifts per day, 5 days = 15 shift blocks total.

| Shift | Hours | Notes |
|-------|-------|-------|
| Night | 22:00 – 06:00 | Overnight comps (NIGHTS WATCH, Murder Mystery, Boiler Room, RoboWars). Reduced headcount. |
| Morning | 06:00 – 14:00 | Setup, MunSoc Parliament, hackathon check-ins. Ramp-up period. |
| Evening | 14:00 – 22:00 | Peak load. 60%+ of events run in this window. Maximum deployment. |

### Shift Headcount by Day

| Day | Night (22–06) | Morning (06–14) | Evening (14–22) |
|-----|--------------|----------------|----------------|
| Day 0 | 60 | 20 | 80 (inauguration) |
| Day 1 | 80 | 120 | 240 |
| Day 2 | 100 | 140 | **280** (peak) |
| Day 3 | 100 | 100 | 220 |
| Day 4 | 60 | 60 | 180 (closing) |

> Headcounts reflect concurrent volunteers needed, not cumulative. Float pool covers gaps.

---

## ZONE DEPLOYMENT BY SHIFT

### Day 2 Evening (Peak — 80 events, 280 volunteers)

| Zone | Volunteers | Skill Tags Deployed |
|------|-----------|-------------------|
| Zone A (Main Audi, SAC) | 50 | TECH_CREW (20), CROWD_MGMT (20), HOSPITALITY (10) |
| Zone B (6100-series rooms) | 80 | REGISTRATION (40), LOGISTICS (20), MEDIA (10), FIRST_AID (10) |
| Zone C (Krishna Parking, VK Lawns, Rotunda) | 80 | CROWD_MGMT (40), SECURITY (25), FIRST_AID (10), REGISTRATION (5) |
| Zone D (IPC, Labs) | 30 | TECH_CREW (15), REGISTRATION (15) |
| Zone E (FD-2/3, Backstage) | 20 | SECURITY (10), LOGISTICS (10) |
| Float (on-call) | 20 | FLOAT |
| **Total** | **280** | |

---

## CONFLICT RULES

### Hard Rules (non-negotiable)

1. **No consecutive Night + Morning shifts** without 6-hour rest between.
   - Night ends 06:00 → earliest next shift: 12:00
   - Prevents fatigue-related failures in crowd management

2. **No solo assignment to high-risk zones** (Zone A concerts, Zone C outdoor).
   - Minimum 2 volunteers per stall/post in Zone C
   - Zone A concert posts: minimum 3

3. **First Aid volunteers cannot double as Crowd Management.**
   - FIRST_AID tag is exclusive during their shift

4. **Tech Crew max: 2 simultaneous events per volunteer.**
   - AV setup + breakdown takes 45+ mins per event
   - Overloading causes sound/light failures

5. **South Park (Zone A) events always get 1 Hospitality + 1 Security dedicated POC.**
   - Based on real RACI gap insight: concert mismanagement = blacklisting risk

### Soft Rules (guidelines with override)

6. Same volunteer shouldn't be assigned Zone A (indoor, AV-heavy) and Zone C (outdoor, physical) on same day — skill mismatch.
7. Volunteer with 3+ consecutive days on Night shift → reassign to Morning for recovery.
8. No volunteer assigned as solo POC for sponsor interactions — always 2 named owners.
   *(Real lesson: single POR going rogue on sponsor comms is how you get blacklisted.)*

---

## ESCALATION PROTOCOL

### Volunteer Goes Silent Mid-Event

```
Volunteer silent > 5 mins
  → Buddy Check (zone partner contacts directly)
      → Response within 3 mins: resume
      → No response:
          → Zone Coordinator dispatches to last known post
              → Found safe: log incident, reassign
              → Not found:
                  → Ops Lead notified immediately
                  → Float volunteer dispatched to cover post
                  → Ops Lead + Zone Coordinator initiate search protocol
```

### Escalation Ladder

| Level | Role | Contact Method | Response Time |
|-------|------|---------------|--------------|
| L1 | Buddy (zone partner) | WhatsApp DM | 3 mins |
| L2 | Zone Coordinator | Zone WhatsApp group (`OPS-ZONE-X`) | 5 mins |
| L3 | Ops Lead | `OPS-LEADS` + direct call | 5 mins |
| L4 | Core Team | `OPS-CORE` + direct call | Immediate |

> Full escalation protocol and Ops Lead Deputy activation rules in `communication_protocol.md` Section 2.

### Zone-Specific Escalation Owners (Day 2 example)

| Zone | Zone Coordinator | Backup Coordinator |
|------|-----------------|-------------------|
| Zone A | Pushkar Controls | Avinash SR |
| Zone B | Designated Coord | Float Lead |
| Zone C | Firewallz POC (Sriman: 94929 71942) | CROWD_MGMT Lead |
| Zone D | Tech Lead | REGISTRATION Lead |
| Zone E | Night Shift Lead | Buddy pair only |

---

## SAMPLE ASSIGNMENT — Day 1 Evening Slice (14:00–22:00)

25 simultaneous events in this window (representative sample):

| Event | Venue | Volunteers Assigned | Tags |
|-------|-------|-------------------|------|
| Case Hackathon (BPCC) | 6105 | V001, V002 | REGISTRATION, LOGISTICS |
| BOKEH (Photog) | 2204 | V003 | MEDIA |
| Sky High (RC Club) | Gym Grounds | V004, V005 | SECURITY, LOGISTICS |
| Claw&Shield AI Hackathon | 6103, 6104 | V006, V007 | REGISTRATION, TECH_CREW |
| ROBO POP BRAWL | Krishna Parking | V008, V009, V010 | CROWD_MGMT, SECURITY, FIRST_AID |
| Kart Expo (IKRG) | VK Lawns | V011, V012 | SECURITY, CROWD_MGMT |
| Founder Panel (PIEDS) | NAB Audi | V013, V014 | HOSPITALITY, TECH_CREW |
| Sufi Nite | Rotunda | V015, V016, V017 | CROWD_MGMT (x2), TECH_CREW |
| MunSoc Youth Parliament (x5 rooms) | 6107, 6152, 6157, 6159, 5105 | V018–V022 | REGISTRATION (1 per room) |
| Slime Making Workshop (AiChE) | VK Lawns | V023 | REGISTRATION |
| Green Tag (Enactus) | 6164 | V024 | REGISTRATION |
| Reserve on-call | Float | V025–V030 | FLOAT |

---

## SCALING LOGIC (50 → 800 volunteers)

Built sample for 30 volunteers across 12 events. Scaling rules:

1. **Events × 3 = minimum volunteers** (1 coordinator + 1 runner + 1 float per event)
2. **Zone C events × 4** (outdoor = higher crowd risk, extra security)
3. **Zone A concerts × 5** (AV crew + crowd control + hospitality + security + float)
4. **Night shift runs at 40% of evening headcount** (fewer events, more static posts)
5. **Float always = 30% of active deployment** (non-negotiable at college fest scale)

> 200 events × 3 base = 600 + 30% float = 780 ≈ 800 ✓
> Note: Apogee'26 ran 248 events. Apogee 2027 targets 200 — a deliberate rationalisation to improve per-event volunteer quality rather than spread 800 people thin across 248 simultaneous commitments.

---

## PROMPT LOG ENTRY (for submission)

**Prompt used:** "Build a volunteer allocation matrix for 800 volunteers, 200 events at Apogee 2027. 
Use the real Apogee'26 daily schedule (Day 0-4) scraped from the actual Google Sheet. 
Include: skill tags, shift blocks with actual timing, conflict rules, escalation ladder. 
Scale from a working 30-volunteer sample, not from 800 directly."

**Output:** This document.

**Decision:** Modified across three specific dimensions.

**Rejected — skill tag framing:** First output used generic tags (Registration, AV, Logistics). These don't map to how Apogee actually works. Rebuilt using real Apogee dept structure: LOGISTICS = Controls, REGISTRATION = DVM + JOCO (Signings Portal), SECURITY = Firewallz, TECH_CREW = ADP + Backstage. A volunteer reading the generic version would have no idea which department they report to.

**Rejected — event density distribution:** First output distributed 200 events evenly across 5 days (40 per day). Real Apogee'26 data shows Day 2 = 80 events, Day 0 = 6. Flat distribution produces wrong headcounts for every single shift block. Rebuilt using real scraped event counts per day.

**Rejected — scaling approach:** First output attempted to build the full 800×200 matrix directly. This produces a matrix that looks right but doesn't function — the logic wasn't tested at small scale first. Rebuilt by validating a 30-volunteer sample across 12 real events, verifying the conflict rules worked, then scaling with explicit multipliers (Zone C ×4, Zone A concerts ×5, Float = 30% of active deployment).
