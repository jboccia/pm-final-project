# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

An A/B test of **B6a Driver Alert Notifications v1** with Real-Time Dispatchers in the 3 pilot accounts. Today a reassignment reaches the driver silently 8 to 15 minutes later, so dispatchers re-send every change in WhatsApp. The variant pushes the change to the driver in under 30 seconds and shows the driver's "Got it" on the dispatcher board. If it works, dispatchers stop re-sending changes outside RouteLogic, and the time they lose to manual workarounds (31 min/day today) falls. Scheduling CSAT for coordinators is the guardrail, so the new alerts can't come at the cost of the people who build the schedules.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | Push-on-reassignment with driver acknowledgment will cut the time dispatchers lose to manual workarounds, because they no longer need WhatsApp to get a route change to a driver and confirm it landed. |
| Experiment design (A/B, etc.) | A/B test, 50/50 split, 2 weeks, in the 3 pilot accounts. Control: today's silent 8 to 15 minute sync. Variant: push alert with route attached plus one-tap acknowledgment on the board. Randomization unit: [dispatcher / depot / shift — to decide] |
| Primary metric | Leading indicator: average daily time lost to manual workarounds per dispatcher (baseline 31 min/day); MDE 2 min/day |
| Guardrail metric | Scheduling CSAT for coordinators: must not fall more than 10% below its pre-test baseline at any weekly read |
| Decision rule (ship / kill / pivot) | **Ship** if workaround time falls by ≥ 2 min/day at p < 0.05 and the CSAT guardrail holds. **Iterate** if it moves the right way but by less than the MDE. **Kill** if it shows no improvement or gets worse. One read, at the end of week 2. |

## A/B Experiment Brief

### Parameters

| Parameter | Decision |
|---|---|
| Feature under test | B6a Driver Alert Notifications v1: push on reassignment. The moment a dispatcher reassigns a stop, the affected drivers get a push alert with their updated route already on the phone, and their one-tap "Got it" shows on the dispatcher board, so nobody has to re-send the change in WhatsApp. |
| Persona | The Real-Time Dispatcher (often on night shift) who reassigns stops and steers drivers through late or failed deliveries as they happen |
| Expected outcome | Route changes reach drivers in under 30 seconds instead of 8 to 15 minutes, and the dispatcher can see on the board that each driver has acknowledged them. Drivers stop driving the old route, so reassigned stops get delivered before customers notice a delay. Dispatchers no longer re-send every change in WhatsApp, which cuts the time they lose to manual workarounds (31 min/day today) and makes RouteLogic the place where coordination happens again. |
| Primary success metric | Leading indicator: average daily time lost to manual workarounds per dispatcher |
| Baseline | 31 minutes per day |
| Guardrail metric | Scheduling CSAT for coordinators |
| Guardrail boundary | Must not fall more than 10% below its pre-test baseline at any weekly read |
| Second guardrail | [second guardrail — not set] |
| Minimum Detectable Effect | 2 minutes per day |
| Sample size per arm | [sample size per arm — the builder returned 8,676, which needs rechecking for a minutes-per-day metric] |
| Traffic split | 50/50 |
| Test duration | 2 weeks |
| Significance threshold | 0.05 (p < 0.05) |

### Control vs. Variant

- **Control (A):** Today's experience. A reassignment syncs to the driver app silently 8 to 15 minutes later, with no alert and no way for the dispatcher to see that the driver got it, so the dispatcher re-sends the change in WhatsApp. This is where the three moments of misery show up: the app isn't real-time enough, it's hard to find things because it does too much, and it crashes when drivers most need it to track and update deliveries.
- **Variant (B):** Push notification to the driver app the moment a dispatcher reassigns a stop, with a "received" acknowledgment from the driver shown on the dispatcher board. Android and iOS, 3 pilot accounts. (2 engineers, designer for the acknowledgment state.)
- **Held constant (isolation check):** [what stays the same in both arms — not filled in]

### Hypothesis

> I believe that **B6a Driver Alert Notifications v1** (push on reassignment, with the updated route on the phone and the driver's one-tap "Got it" on the dispatcher board) for **the Real-Time Dispatcher** who reassigns stops and steers drivers through late or failed deliveries will result in **route changes reaching drivers in under 30 seconds instead of 8 to 15 minutes, with no need to re-send them in WhatsApp**, as measured by a **2-minute-per-day drop in average daily time lost to manual workarounds per dispatcher (from 31 minutes)** within **2 weeks**. We will protect **Scheduling CSAT for coordinators** throughout the test.

### Shipping criteria

> We will **ship** if average daily time lost to manual workarounds per dispatcher falls by ≥ 2 minutes per day at p < 0.05 and Scheduling CSAT for coordinators does not fall more than 10% below its pre-test baseline at any weekly read during the 2 weeks.
> We will **iterate** if the direction is positive but the drop is smaller than the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of the 2 weeks; no results are reviewed before this date.

## Findings & decision _(after running it)_

[Findings and decision — fill in after the test runs]
