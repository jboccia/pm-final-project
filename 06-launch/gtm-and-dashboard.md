# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

**Feature:** B6a Driver Alert Notifications v1: push on reassignment. The moment a dispatcher reassigns a stop, the affected drivers get a push alert with their updated route already on the phone, and their one-tap "Got it" shows on the dispatcher board, so nobody has to re-send the change in WhatsApp.

**Goal: Engagement.** I want to move as many people as possible off offline processes, which improves the experience for coordinators and, in turn, drivers. Many business metrics should move with it: overall satisfaction for both coordinators and drivers, better-organized deliveries, less time wasted. Engagement with the push notifications is the best thing to measure because it drives all of these.

**Target audience:** The Real-Time Dispatcher (and the drivers they coordinate).

**Launch tier: M, Targeted.** The pilot reaches only a few people, but the revenue riding on it is large, and launching it quietly carries real risk. Small would underplay it; Large would announce something not yet proven. Only 3 pilot accounts, and only the Real-Time Dispatchers and their drivers in them. Admin and reporting users never see it, and the PRD rules out rollout beyond the pilot. It's aimed at the largest enterprise account, which is trialing a leaner competitor and calls RouteLogic an administrative burden; my M2 research flags that renewal as Critical. One feature won't create new revenue, but it's the main thing standing between RouteLogic and that churn.

What silence would risk: losing the largest account anyway; nobody changes their habits, so engagement stays flat; bad pilot data; the board's concern goes unanswered.

**Channels (all owned):**
1. Email announcement
2. In-app messages
3. Push notifications

**Enablement & assets:** product demos, customer stories, webinars, interactive product tour. Sales, customer success and account management need to understand the feature through these assets. Implementation and professional services teams, who work closely and tactically with each customer, also need them so they can support and drive adoption.

**Ownership & budget:** PM owns the plan; product marketing owns the email comms, webinar and customer stories; the enablement team owns the product tours and demos. Budget: [budget].

**Timeline:**
- **Before week 1:** Decide who owns the Android crash fix; tracking events in place; driver explainer and dispatcher walkthrough ready; dispatcher baseline survey (31 min/day workaround time).
- **Weeks 1–2:** B6a on for a small group first: one shift at one pilot account [which pilot account?]. Check delivery reliability (push within 30 seconds; no false "Delivered" or "Acknowledged"). App update and crash fix rolled out to pilot drivers.
- **End of week 2:** Live for all 3 pilot accounts. Executive briefing for the largest account; in-product announcement to dispatchers; first-run explainer for drivers. Week-2 checkpoint: workaround time down 10 minutes?
- **Weeks 3–4:** Track engagement weekly (acknowledged with no WhatsApp follow-up; dispatcher sends per shift); interviews alongside; CS check-in with the largest account.
- **Week 4:** Ship, iterate or kill, using the M5 criteria (≥ 2 fewer workaround minutes per day, p < 0.05). If ship, plan B6 (full rollout, Large launch).

**Bad signal to watch for:** low adoption.
**Likely post-launch decision:** double down.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Dispatcher adoption rate: % of active pilot dispatchers who send at least one reassignment through B6a per shift | 0% (new feature) | [target %] | Weekly, weeks 3–4 of the pilot |
| Time to acknowledgment: median time from a dispatcher's send to the driver tapping "Got it" | n/a (no acknowledgment today; changes take 8–15 min to reach drivers) | [target time] | Weekly, weeks 3–4 of the pilot |
| Closed-loop rate: % of reassignments that reach "Acknowledged" with no WhatsApp or text follow-up | [baseline] | [target %] | Weekly, weeks 3–4 of the pilot |
| Average daily time lost to manual workarounds per dispatcher (M3/M5 primary metric) | 31 min/day | ≤ 29 min/day (≥ 2 min fewer, p < 0.05) | 4-week pilot, checkpoint at week 2 |
