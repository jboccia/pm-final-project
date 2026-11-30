# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Future direction, key milestones, and phased execution over time._

**Initiative:** RouteLogic Velocity. **Persona:** the Real-Time Dispatcher (often on night shift) who reassigns stops and steers drivers through late or failed deliveries as they happen.
**Primary metric (M3):** dispatchers act on delivery problems before customers feel them, because they have trustworthy live visibility into every driver and a dependable channel to get changes to them. North-star: reporting coordinator CSAT +30% from 1.3. Leading indicator: daily time lost to workarounds, 31 min/day baseline, down 10 min by the week-2 checkpoint.
**Guardrail:** Scheduling CSAT for coordinators must not drop.
**Team and window:** 2 engineers, 1 designer, 1 CS lead; 4-week pilot with 3 accounts (including the largest enterprise account).

**How I scored:** Value = how directly the item removes the moment of misery (8 to 15 minute reassignments with no push, a board nobody trusts, drivers on paper manifests). Effort = share of a 2-engineer, 4-week cycle. Value 4 or 5 is high value; Effort 1 or 2 is low effort. Quick Win = high value, low effort; Major Project = high value, high effort; Fill-In = low value, low effort; Time Sinker = low value, high effort.

> **Note on the "cut compliance friction" goal.** The team constraints name compliance friction as the goal, but the M1 to M3 anchors (persona, primary metric, hypothesis) are about live visibility and getting route changes to drivers. I scored against the anchors, so compliance items (B1, B9) land in Later. If compliance is the real goal for this cycle, the persona and primary metric need to change first.

### Scoring

| ID | Feature | Value (1 to 5) | Effort (1 to 5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B6a | Driver Alert Notifications, v1: push on reassignment | 5 | 3 | Major Project | 70 Core | Now | Directly attacks the 8 to 15 minute reassignment delay with no push, the core of the moment of misery and the "dependable channel" half of the primary metric. |
| B6 | Driver Alert Notifications, full rollout | 5 | 4 | Major Project | 70 Core | Next | Extends v1 to all accounts and adds compliance-flag alerts once delivery reliability is proven in the pilot. |
| B7a | Contextual AI ETA Display, v1: inline on the board | 4 | 2 | Quick Win | 70 Core | Now | The ETA already exists (11% adoption); putting it on each stop on the board lets dispatchers spot late stops before customers call. |
| B7b | Contextual AI ETA Display, all accounts | 4 | 2 | Quick Win | 70 Core | Next | Rolls the inline ETA to every account once pilot dispatchers confirm it is trustworthy. |
| B7 | Predictive at-risk alerts (ETA model flags stops before they go late) | 4 | 4 | Major Project | 10 Explore | Later | Unproven bet: depends on the ETA model being accurate, which it can't be while driver status lags 20 to 60 minutes. |
| B4a | Mobile-First Coordinator Dashboard, v1: dispatch only | 4 | 3 | Major Project | 20 Adjacent | Next | Reassign a stop in 2 taps from a phone, so night-shift dispatchers can act away from the desk instead of falling back to WhatsApp. |
| B4 | Mobile-First Coordinator Dashboard, full (dispatch, compliance, handoff) | 4 | 5 | Major Project | 20 Adjacent | Later | Too big for the next two cycles; the compliance and handoff parts don't touch the dispatcher's misery, so build them only after the dispatch-only v1 proves mobile use. |
| B1 | One-Click Compliance Checklist | 3 | 2 | Fill-In | 70 Core | Later | Saves time on the 14.6-minute compliance step, but compliance isn't the dispatcher's moment of misery and won't move the primary metric. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cheap, but signposting a long workflow doesn't make it shorter or the board more trustworthy. |
| B9 | Compliance Audit Trail Export | 2 | 2 | Fill-In | 70 Core | Later | Enterprise capability to keep available but out of the dispatcher's way; no link to live coordination. |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Cut | Adds a guided multi-step flow to a product already too cluttered; handoffs hurt because the board can't be trusted, which Now fixes at the root. |
| B2 | Smart Daily Report Auto-Fill | 2 | 3 | Time Sinker | 10 Explore | Cut | Back-office reporting, not real-time coordination; an AI layer on admin work is the kind of scope Velocity exists to strip. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves executives, who already get financial reporting; deepens the admin layer at the cost of the 95% daily users. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 20 Adjacent | Cut | Teaches users around complexity instead of removing it; all seven focus-group drivers said speed of core actions matters more than any new feature. |

### Now

_This cycle: one major project (first shippable version) plus one quick win that moves the primary metric. Sized to 2 engineers, 1 designer, 1 CS lead for the 4-week pilot._

| ID | What ships | When it is done |
|---|---|---|
| B6a | Push notification to the driver app the moment a dispatcher reassigns a stop, with a "received" acknowledgment from the driver shown on the dispatcher board. Android and iOS, 3 pilot accounts. (2 engineers, designer for the acknowledgment state.) | Live for all 3 pilot accounts by the end of week 2, in time for the week-2 checkpoint. Done when reassignments reach drivers in under [target seconds] for [target %] of changes, and pilot dispatchers stop re-sending changes in WhatsApp (tracked by the CS lead in pilot interviews). |
| B7a | The existing predictive ETA shown inline on every stop on the dispatcher board, with stops at risk of missing their window highlighted. Pilot accounts only. (Designer plus about 1 engineer-week.) | Live in the pilot by the end of week 1. Done when every pilot stop shows an ETA on the board and ETA use is measured against the 11% baseline. |

> **Dependency outside the backlog:** the Android crash on routes over about 40 stops (Critical in M2 research) isn't a backlog item, but a push alert is worthless if the driver's app has crashed. It should be fixed alongside B6a, or B6a's pilot results will be muddied by drivers still on paper manifests.

### Next

_The next one to two cycles. One line of scope each._

- **B6 Driver Alert Notifications, full rollout (Major Project):** all accounts, plus alerts for compliance flags, once v1 hits its delivery targets in the pilot.
- **B4a Mobile-First Coordinator Dashboard, dispatch only (Major Project):** view the live board and reassign a stop in 2 taps from a phone; compliance and handoff stay out of v1.
- **B7b Inline ETA for all accounts (Quick Win, scoping started):** roll out the board ETA beyond the pilot if pilot dispatchers rate it trustworthy.

### Later

_The biggest lane: the 10% explore bets and the rest of the backlog. Fill-Ins are distractions this quarter._

- **B7 Predictive at-risk alerts (10 Explore):** dispatchers get warned about stops likely to go late before they do. Source: product team's AI ETA work (current ETA adoption 11%).
- **B4 Full mobile coordinator dashboard (20 Adjacent):** coordinators handle compliance and handoff on mobile, not just dispatch. Source: backlog request for core dispatch, compliance, and handoff in 2 taps.
- **B1 One-Click Compliance Checklist:** coordinators clear the 14.6-minute compliance step with a pre-filled form. Source: coordinator workflow time data and the team's compliance-friction goal.
- **B5 Step Progress Indicator:** dispatchers always know where they are in the dispatch workflow. Source: UX request from the dispatch workflow backlog.
- **B9 Compliance Audit Trail Export:** compliance admins produce a regulatory audit PDF in one click. Source: enterprise compliance and audit requirements.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B3 | Shift Handoff Wizard | A guided multi-step flow adds layers to a product users already find cluttered. Handoffs are painful because nobody trusts the board, and Now fixes that directly. |
| B2 | Smart Daily Report Auto-Fill | Back-office reporting with an unproven AI layer. It doesn't help a dispatcher during a late delivery, and it adds the admin scope Velocity is meant to strip. |
| B8 | Fleet Analytics Manager View | Built for executives, who already have financial reporting. It spends scarce engineering on the admin layer the largest account calls a burden. |
| B10 | In-App Coordinator Training | Training papers over complexity instead of removing it. All seven focus-group drivers said speed of core actions matters more than any new feature. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0** (B6a Core, B7a Core), against a 70 / 20 / 10 target.

This is deliberate. The pilot has to restore trust in the core coordination loop before anything is extended, and the team can only carry two items in four weeks. The 20 Adjacent share arrives in Next with B4a (mobile dispatch), and the 10 Explore share sits in Later with B7 (predictive alerts). The only other Explore candidate, B2, was cut as a Time Sinker.

Across all 14 scored rows: 70 Core 8, 20 Adjacent 4, 10 Explore 2.

_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
