# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Get your documents ready
- **From M3, your hypothesis sentence:** _(not filled in)_
- **From M3, your primary success metric & guardrail metric:** _(not filled in)_
- **From M4, the feature you scoped in your PRD this is what you're testing:** _(not filled in)_

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** B6a Driver Alert Notifications v1: push on reassignment. The moment a dispatcher reassigns a stop, the affected drivers get a push alert with their updated route already on the phone, and their one-tap "Got it" shows on the dispatcher board, so nobody has to re-send the change in WhatsApp.
- **Persona pull your M2 persona:** the Real-Time Dispatcher (often on night shift) who reassigns stops and steers drivers through late or failed deliveries as they happen
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Route changes reach drivers in under 30 seconds instead of 8 to 15 minutes, and the dispatcher can see on the board that each driver has acknowledged them. Drivers stop driving the old route, so reassigned stops get delivered before customers notice a delay. Dispatchers no longer re-send every change in WhatsApp, which cuts the time they lose to manual workarounds (31 min/day today) and makes RouteLogic the place where coordination happens again.
- **Primary success metric the one number that defines success, from M3:** Leading indicator Average daily time lost to manual workarounds per dispatcher
- **Baseline rate today's rate of your primary metric, from your M3 data:** 31 minutes per day
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Scheduling CSAT for coordinators; must not fall more than 10% below its pre-test baseline
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 2 minutes per day (≈ 6.5%, from 31 to 29 minutes)
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 8,676
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Moment of misery / red flag #1: App crashes when users really need it to track and make updates to deliveries

Moment of misery / red flag #2: Hard to find what you're looking for because the app does too much

Moment of misery / red flag #3: The app isn't real-time enough
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Push notification to the driver app the moment a dispatcher reassigns a stop, with a "received" acknowledgment from the driver shown on the dispatcher board. Android and iOS, 3 pilot accounts. (2 engineers, designer for the acknowledgment state.)
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** N/A

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that B6a Driver Alert Notifications v1, which pushes a reassigned stop to the driver's phone with the updated route and shows the driver's one-tap "Got it" on the dispatcher board, for the Real-Time Dispatcher (often on night shift) who reassigns stops and steers drivers through late or failed deliveries will result in route changes reaching drivers in under 30 seconds instead of 8 to 15 minutes, without being re-sent in WhatsApp,
as measured by a 6.5% reduction (31 → 29 minutes) in average daily time lost to manual workarounds per dispatcher within 2 weeks.
We will protect Scheduling CSAT for coordinators throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if average daily time lost to manual workarounds per dispatcher improves by ≥ 2 minutes per day (≈ 6.5%, from 31 to 29 minutes) at p < 0.05
and Scheduling CSAT for coordinators does not fall more than 10% below its pre-test baseline after 2 weeks.

We will ITERATE if direction is positive but lift is below the MDE.

We will KILL if the primary metric shows no improvement or moves negatively.

The read date is fixed at the end of 2 weeks, no results reviewed before this date.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** Time it takes per workflow as that is hard to define
