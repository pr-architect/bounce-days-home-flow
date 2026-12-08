# Bounce Days: home to benefits (prototype)

Live: https://pr-architect.github.io/bounce-days-home-flow/

A click-through of the rider app's Bounce Days flow, built on the design team's home screen v4.51
(`2026-12-07_home-quick-actions_v4-51_bounce-days-box-gradient.html`). Open it on a phone for the full-screen view.
On a laptop, the panel on the left jumps to any step.

## The rider in this prototype

- On Bounce Day 214, with an active plan ending 20 Oct, 10:30 PM.
- Was active on launch day (7 Dec), so has the Thank You benefits: 1 Hold EV, 1 Pay later, 1 EMI week.
- 2 hrs EV unlock is always on from Day 2, but can only be used after the plan ends.

## Screens

1. **Home:** tap the Bounce Days quick action or the Bounce Days card. The card's boxes show benefit names only; the
   last box is "+ Many more".
2. **Bounce Days:** count and subtext, a horizontal "Benefit Days" track from Day 0 to Day 1,095 (3 years) and then
   "More, Coming soon". Tap a day for its benefit. "Your benefits" shows "x/y used" with 5 rows visible (the rest scroll),
   and an "Active" tag while a benefit is booked or running. "How it works" scrolls to "How Bounce Days work".
3. **Hold EV (finalised with the product owner).** Every scenario is in the left panel, for both a plan that is
   active and a plan that has already ended.
   - **Page:** benefit name and tag ("1 available" / "Active" / "0 available") in the header; a "Not working for a
     day?" box; "Demo: If you opt for Hold EV now" (or "Your Active Hold EV Details" while a hold runs) with start,
     end, booking extension, fee and availability; then "How it works".
   - **Sheet → pay → success:** Hold EV starts now (the EV locks) and ends 24 hours later (the EV unlocks). Success
     screen has one button, "Go to home".
   - **End Hold** (from the page or the home strip): "End Hold EV now?" sheet, then a "Hold EV ended" sheet ("Your EV
     will be unlocked in 5 min."). When the plan has already ended, ending the hold and recharging are separate:
     the rider ends the hold first, then recharges.
4. **Pay later and EMI week:** first drafts, not reviewed yet. Pay later: 1-day plan with 100 km, ₹340 added to dues.
   EMI week: 7-day plan in 4 parts of ₹500; pay-later dues have to be cleared first.

## Hold EV rules (product owner, 8 Dec 2026; these replace the doc where they differ)

- Hold EV starts when the rider opts in and pays ₹150: the EV locks then. It ends 24 hours later and the EV unlocks.
- No cancellation once paid. The rider can end it early with **End Hold** (never called "cancel").
- The booking extends by the time the EV is on hold: by 24 hours if the hold runs fully, or by the hours actually
  held if the rider taps End Hold (e.g. held 4 hours → plan end 20 Oct 10:30 PM moves to 21 Oct 2:30 AM).
- If the plan has already expired, the EV stays locked after the hold ends; the rider recharges to unlock it.
- A hold day counts towards Bounce Days.
- No usage limits: once a hold is over, the rider can opt again if they have one available.
- After End Hold, the EV unlocks within about 5 minutes.

## Source of the rules

Google Doc "Bounce Days: a retention programme for riders":
- §6 The Milestones: the milestone days up to Day 548.
- Tab "Benefits - Policy & Engg details": the rules and worked examples for each benefit.

Prices (₹150, ₹340, ₹500 a part) are the doc's example prices.

## Not final yet

- **Days 549 to 1,095 are not in the doc.** The prototype continues the doc's pattern to fill the 3-year track
  (Hold EV every 28 days, then EMI week +5 days, Pay later +14 days; Free day about every 91 days; holder, raincoat,
  helmet in turn every 90 days). Wait for the agreed schedule before building these days.
- **Pay later timing:** the doc's "Hold EV" tab says pay later only after plan expiry, one at a time. The "Policy &
  Engg" tab allows it any time and lets dues add up. The prototype follows the Policy & Engg tab.
- **EMI amount:** a ₹1,999 plan in 4 parts of ₹500 adds up to ₹2,000. Copied from the doc as it is.
- **Hold EV, plan already expired:** the booking is shown as extending to plan expiry + 24 hours (21 Oct, 10:30 PM),
  which is before the hold itself ends (22 Oct, 9:00 AM). Check this case with the product owner before building it.
- Payment is simulated. Dates on the screens follow the home prototype (20 Oct plan end). "Now" in the scenarios is
  20 Oct, 2:00 PM (plan active) and 21 Oct, 9:00 AM (plan expired).
