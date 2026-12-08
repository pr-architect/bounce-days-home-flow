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
3. **Benefit detail pages:** Hold EV, Pay later, EMI week, 2 hrs EV unlock, and locked ones (Free day, goodies).
4. **Use a benefit:** confirm or pay sheet, then a success screen.
   - Hold EV: ₹150, runs 24 hours from plan end, can be cancelled before plan end (₹150 and hold day returned).
   - Pay later: 1-day plan with 100 km from plan end, ₹340 added to dues.
   - EMI week: 7-day plan in 4 parts of ₹500. Pay-later dues have to be cleared first.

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
- Payment is simulated. Dates on the screens follow the home prototype (20 Oct plan end).
