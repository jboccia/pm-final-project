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
| B6a | Push notification to the driver app the moment a dispatcher reassigns a stop, with a "received" acknowledgment from the driver shown on the dispatcher board. Android and iOS, 3 pilot accounts. (2 engineers, designer for the acknowledgment state.) | Live for all 3 pilot accounts by the end of week 2, in time for the week-2 checkpoint. Done when reassignments reach drivers in under 30 seconds for 95% of changes sent while the driver has signal, and pilot dispatchers stop re-sending changes in WhatsApp (tracked by the CS lead in pilot interviews). |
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

### B6a Driver Alert Notifications v1: Push on Reassignment

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

#### 1. The big picture

**Vision:** When a dispatcher reassigns a stop, the driver knows in seconds and the dispatcher can see that they know, so WhatsApp stops being the "real system."

**Press release:**

> *RouteLogic Velocity pilot: route changes now reach drivers in seconds, not 15 minutes.* Night-shift dispatchers at three pilot accounts no longer send every reassignment twice. Until now, a change saved in RouteLogic took 8 to 15 minutes to reach the driver, with no alert, so drivers kept driving their old route the wrong way while the dispatcher re-sent the change by WhatsApp or text. With Driver Alert Notifications, saving a reassignment sends a push alert straight to the driver's phone, and the updated route is already waiting when they tap it.
>
> Dispatchers also get what they've never had: proof. Each change on the board moves from Sent to Delivered to Acknowledged the moment the driver taps "Got it," so there's no roll call in the group chat. And because the update never wipes the driver's remaining stops, even on 40+ stop Android routes, drivers can leave the paper manifest at home: today 5 of 7 focus-group drivers carry one in case the app loses their route.

**Success metrics:**

| Type | Metric | Target |
|---|---|---|
| Primary | Dispatchers act on delivery problems before customers feel them. North star: reporting coordinator CSAT. Leading indicator: daily time a dispatcher loses to workarounds (WhatsApp roll calls, re-sending reassignments, reading stops aloud). | CSAT +30% from 1.3 by the end of the 4-week pilot. Workaround time down 10 minutes from 31 min/day by the week-2 checkpoint. |
| Guardrail | Scheduling CSAT for coordinators | Must not drop during the pilot. |

#### 2. The details

**User stories**

1. **As a** night-shift dispatcher, **I want** the driver's phone to alert them the moment I save a reassignment, **so that** they stop driving the old route.
   - *Acceptance:* saving a reassignment sends a push to every affected driver within 30 seconds; the board shows "Sent" with a timestamp immediately.
2. **As a** driver on a 46-stop Android route, **I want** the alert to open my updated route with the change highlighted and nothing else lost, **so that** I never need the office to read me stops again.
   - *Acceptance:* tapping the alert opens the route with added stops marked NEW, removed stops listed under "Removed," the new next stop at the top, and the remaining stop count correct; no stops disappear.
3. **As a** dispatcher, **I want** to see that the driver has seen the change, **so that** I don't have to re-send it in WhatsApp.
   - *Acceptance:* the reassignment row moves Sent → Delivered → Acknowledged, each with a timestamp and elapsed time since send; "Acknowledged" appears only after the driver taps "Got it."

**Screens to build**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: dispatcher board** | A **Needs a call** list at the top (driver, reason, time elapsed, phone number, **Mark as called** button; "All clear" when empty); driver list with van, stop count, and **No signal** / **Needs a call** badges; the selected driver's stops with an "At risk" tag on late stops; a **Reassign** button on each stop; a "Recent changes" panel. |
| 2 | **Feature core: reassign and alert** | Dispatcher side: reassign panel with stop details, target driver picker, "Insert as next stop" option, **Send change** button. Driver side (phone): push alert banner ("Route changed: 1 stop added"), updated route with NEW and Removed markers, new next stop pinned at top, stop count, one-tap **Got it** button. |
| 3 | **Success / confirmation: delivery status** | On the board: a status trail per affected driver (Sent → Delivered → Acknowledged) with timestamps, elapsed time since send, a "No WhatsApp follow-up needed" confirmation when everyone has acknowledged, and the driver added to the **Needs a call** list if they lose signal or don't confirm. |

**Functional requirements** (from Must Have)

1. Saving a reassignment sends a push alert to every affected driver (the one losing the stop and the one gaining it) within 30 seconds in 95% of sends made while the phone has signal.
2. The alert carries the route change, so the updated route is on the phone when the driver opens it; the driver never waits for the old 8 to 15 minute sync.
3. The updated route shows added stops marked NEW, removed stops under "Removed," and the new next stop first.
4. Applying a change never removes stops the dispatcher didn't change: remaining stop count after the update equals the count before, plus added stops, minus removed stops, including routes over 40 stops on Android.
5. The driver confirms with one tap from the alert or the route screen.
6. The board shows each driver's status as Sent (on its way), Sent · waiting for signal (queued because the phone is offline), Delivered or Acknowledged, each with a timestamp, and updates without a page refresh. "Sent" alone must never be shown for a change that is stuck in the queue.
7. "Acknowledged" is set only by the driver's tap; the system never infers it from delivery or app opens.
8. The board shows a **Needs a call** list so the dispatcher phones the right driver instead of messaging the whole group. A driver is added (a) immediately when their phone has no signal and a route change is waiting, (b) after 3 minutes with no signal even if nothing is waiting, or (c) when a delivered change has had no "Got it" for 3 minutes. Each entry shows the driver, the reason, how long, their phone number and a **Mark as called** action, and clears itself when the driver reconnects and receives the change or taps "Got it." (Promoted from Should Have.)

**Smart behaviors**

| Situation | Outcome |
|---|---|
| If the driver's phone has no signal when the change is sent | Then status stays "Sent · waiting for signal," the alert is queued, the driver goes straight onto the **Needs a call** list, and the alert is delivered automatically when signal returns. |
| If a driver has had no signal for 3 minutes with no change waiting | Then they appear on **Needs a call** as "No signal" (lower urgency), so the dispatcher knows they can't receive a change before sending one. |
| If a driver hasn't tapped "Got it" within 3 minutes of delivery | Then the row is flagged "No confirmation" and the driver goes onto the **Needs a call** list with their number, so the dispatcher calls one driver instead of messaging the group. |
| If the dispatcher sends several changes to the same driver within 60 seconds | Then they go out as one alert listing every change. |
| If the reassigned stop was the driver's next stop | Then the alert says "Your next stop changed" and the route screen opens on the new next stop. |
| If the change data on the phone doesn't match the latest saved change | Then the phone keeps showing the last confirmed route with "Updating route…" and hides "Got it" until the correct version arrives. |

**Technical constraints** (what not to build for the prototype)

- No external APIs: push delivery, timing and signal loss are simulated in the page.
- No login: the dispatcher and driver views sit side by side on one screen.
- In-memory state only (React `useState` style): one state object in the page, no backend and no local storage, so a refresh resets the demo.
- Single self-contained HTML file with no libraries, fonts or images from the network.
- No maps, GPS, real ETAs or AI.

#### 3. The logistics

**Features out** (from Won't Have, now)

- Compliance-flag alerts (B6 full rollout, Next lane).
- Rollout beyond the 3 pilot accounts.
- Two-way chat to replace WhatsApp; the status trail is meant to make it unnecessary.
- Automatic or AI-suggested reassignments.
- Customer-facing ETA or change notifications.
- A general fix for the 20 to 60 minute driver-status lag; this feature covers status only for the changes it sends.

**Edge cases**

- **No signal (rural routes):** the alert queues; the board shows "waiting for signal" instead of a false "Delivered."
- **Driver never confirms:** after 3 minutes the driver goes onto the **Needs a call** list; the change is not resent automatically, to avoid duplicate alerts.
- **Long Android routes (40+ stops):** the update applies only the changed stops; if it fails, the phone keeps the previous full route rather than showing a blank list.
- **Stop reassigned twice in quick succession:** only the latest version is shown; superseded alerts are marked "Replaced by a newer change."
- **Safety and hallucination guard:** the phone never displays a route it can't match to the latest saved version, and the board never shows "Acknowledged" without a driver tap. If data is uncertain, both sides say so ("Updating route…", "Not confirmed") instead of guessing. Alerts are glanceable and need one tap, so drivers aren't reading long text while driving.

**Decision log**

1. **Acknowledgment is a single "Got it" tap, not a reply or chat.** A chat would rebuild WhatsApp inside RouteLogic and add the kind of layer Velocity is stripping out; a single tap is the smallest signal that ends double-sending.
2. **Compliance-flag alerts stay out of v1.** They share the push channel but don't touch the dispatcher's moment of misery; adding them would split the 2-engineer team before the week-2 checkpoint.

**Evals** (prototype and pilot targets)

| Eval | Type | Target |
|---|---|---|
| Route accuracy | % accuracy | 100% of test reassignments show the same added and removed stops on the phone as on the board, and remaining stop count matches on routes of 40+ stops. |
| Change to confirmation | Time-on-task | Median time from send to the driver's "Got it" under 3 minutes, against the 8 to 15 minute baseline; dispatcher completes a reassignment on the board in under 20 seconds. |
| False confirmations | Safety trigger | 0 rows shown as "Delivered" while the phone is offline and 0 shown as "Acknowledged" without a driver tap. Any occurrence blocks the pilot. |

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: [`04-roadmap/prototype.html`](prototype.html)

Demonstrates the B6a core flow: a dispatcher reassigns an at-risk stop, both drivers get a push alert with their updated route (the 46-stop route stays intact), and the board shows Sent → Delivered → Acknowledged, and a **Needs a call** list flags any driver with no signal or no confirmation, with their number and a "Mark as called" button.
