# CHANGELOG

All notable changes to ShowRing Pro will be noted here. I try to keep this updated but sometimes I forget and have to go back through git history. Sorry about that.

---

## [2.4.1] - 2026-04-18

- Fixed a judge conflict-of-interest flag that was triggering incorrectly when the same judge appeared in back-to-back breed classes across different species — turns out the 72-hour window was being calculated in UTC and county fairs are not in UTC (#1337)
- Prize money disbursement now correctly handles split-class placings where two exhibitors tie for Grand Champion; previously it was just giving all of it to whoever was listed first alphabetically which, yeah, that was bad
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Overhauled the breed class entry validation engine — it now cross-references sex, breed, and weight class together instead of separately, so you can't accidentally enter a Hampshire gilt into a Duroc barrow class and have it silently pass (#892)
- Added real-time ribbon ledger sync so the results board updates without a manual refresh; this was the most-requested thing since basically launch and I finally had a weekend to sit down and do it right
- Official results export now includes a 4-H record book compatible PDF with the correct USDA breed abbreviations baked in
- Performance improvements

---

## [2.3.2] - 2026-01-14

- Hotfix for the judge scheduling grid throwing a null reference when a show had more than 14 ring assignments in a single day — apparently county fairs get big, good to know (#441)
- The placing entry form no longer resets your scroll position after every save, which I am genuinely embarrassed took this long to fix

---

## [2.2.0] - 2025-07-29

- First pass at multi-species support — ShowRing Pro now handles swine, beef cattle, and sheep classes under one show umbrella instead of requiring separate show files for each; goats are still on the roadmap
- Rebuilt the exhibitor import flow from scratch because the old CSV parser was choking on any name with an apostrophe in it, which is an embarrassingly common thing to have in a name
- Added a confirmation step before prize money disbursement is finalized because several beta testers had already paid out before catching a data entry mistake and I felt terrible about it
- General stability improvements and some backend cleanup I should have done six months ago