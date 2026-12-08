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
2. **Bounce Days:** two versions in the left panel. **New rider:** count and subtext, a horizontal "Benefit Days" track from Day 0 to Day 1,095 (3 years) and then
   "More, Coming soon". Tap a day for its benefit. "Your benefits" shows "x/y used" with 5 rows visible (the rest scroll),
   and an "Active" tag while a benefit is booked or running. "How it works" scrolls to "How Bounce Days work".
   **Existing rider** (active or inactive on launch day): the only change is the track. It starts at launch day with
   a green block arrow whose tip runs into the line (nothing before launch day is drawn), labelled "Launch day ⌄";
   tapping it explains the launch-day count and the Thank You benefits.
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
4. **Pay later, EMI week, 2 hrs EV unlock, Free day (drafts, waiting for product owner review).** Same page
   structure as Hold EV: a short box saying what the benefit is, a "Demo: If you use … now" box (or "Your Active …
   Details"), then "How it works". Each benefit has a sheet, a success screen, and active, expired-plan and
   none-left states in the left panel.
   - **Pay later:** a 1-day plan with 100 km. It starts when the plan ends, or now if the plan has already ended.
     ₹340 is added to dues. A "Pay your dues" sheet clears them. The page always shows "Pay later day starts" and
     "Pay later day ends"; if the plan has already ended, the start row says "EV unlocks in 5 min, after you use Pay
     later".
   - **EMI week:** a 7-day plan paid in 4 parts. The price is the rider's last 7-day plan, or ₹2,199 if they
     have never bought one ("Actual plan amount applies here"). Parts are rounded up and the last part takes the
     rest: ₹2,199 = ₹550 + ₹550 + ₹550 + ₹549. Part 1 now, then one part a day. A part
     can be paid early, one at a time. Pay later dues must be cleared first.
   - **2 hrs EV unlock:** only after the plan ends. ₹100 is held from the deposit and returned on recharge. The
     rider returns the EV at any Bounce hub. One unlock every 24 hours.
   - **Free day:** 24 hours with 100 km, nothing to pay. Same timing as Pay later. Pay later dues must be cleared
     first.

5. **Return EV** (the home "Submit EV" tile is renamed "Return EV"). Full screens with a 3-part progress bar.
   - **Reason:** "Why are you returning your EV?" Going out of town, Taking a break, Problem with the EV, Stopping
     delivery work, Other reason (optional note).
   - **Keep riding (same screen for every reason):** "Only a short break?" shows only unlocked benefits: Hold EV
     ("Keep your EV with you"), the rest under "Other benefits you have". "Problem with your EV?" shows "Damage
     Protection: Paid and Active" when paid, an apology line, and "Get it fixed for free", which opens a sheet: come
     to the hub (fixed first) or call customer support. The section that fits the reason gets a red border (town and
     break: short break; EV problem: problem section; work and other: none).
   - **Reserve:** ₹500, Bounce adds ₹300. "Your 214 Bounce Days have earned this benefit for you." for every reason
     except an EV problem. Then "Reserve with ₹500" or "Skip, return EV".
   - **Return request raised:** nearest hub, any hub, cancel request, EV lock card (plan active: locks after plan
     end; plan expired: "EV locked" with "Unlock for 2 hrs", which opens the unlock sheet), "Avoid penalty", a separate
     "EV locked before you reach a hub?" card, and Recharge. Text on this screen and the reserve screen is taken from
     the earlier return prototype (pr-architect.github.io/bounce-days-return-v3).

## Hold EV rules (product owner, 8 Dec 2026; these replace the doc where they differ)

- Hold EV starts when the rider opts in and pays ₹150: the EV locks then. It ends 24 hours later and the EV unlocks.
- No cancellation once paid. The rider can end it early with **End Hold** (never called "cancel").
- The booking extends by the time the EV is on hold: by 24 hours if the hold runs fully, or by the hours actually
  held if the rider taps End Hold (e.g. held 4 hours → plan end 20 Oct 10:30 PM moves to 21 Oct 2:30 AM).
- If the plan has already expired, the hold counts from the time the plan expired (20 Oct 10:30 PM to 21 Oct
  10:30 PM), and the booking extends to the same time. The EV stays locked after the hold ends; the rider recharges
  to unlock it.
- A hold day counts towards Bounce Days.
- No usage limits: once a hold is over, the rider can opt again if they have one available.
- After End Hold, the EV unlocks within about 5 minutes.

## Rules for every benefit (product owner, 8 Dec 2026)

- If the plan has already expired, every benefit counts from the time it expired, not from when the rider uses it.
- Every benefit day counts towards Bounce Days (Hold EV, Pay later, EMI week, Free day).
- A benefit can be used only when the rider has no unpaid dues at that moment. The page shows "Pay ₹340 dues first".
  This applies to the 2 hrs EV unlock too.
- EMI week parts are paid one at a time. There is no "pay all remaining" option.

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
- **Still to confirm:** the 2 hrs EV unlock doesn't add a Bounce Day (it is 2 hours, not a day). "Find nearest hub"
  and "Add km" only show a message.
- Payment is simulated. Dates on the screens follow the home prototype (20 Oct plan end). "Now" in the scenarios is
  20 Oct, 2:00 PM (plan active) and 21 Oct, 9:00 AM (plan expired).
