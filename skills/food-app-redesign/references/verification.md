# Verify the redesigned food app

Use the project’s normal entry points, tooling and test data. Verify the underlying basket and order state as well as the visual result. A static design can demonstrate hierarchy and state coverage; report behavioral checks as pending until the implementation is exercised.

## Representative walkthroughs

| Fixture | Actions | Observable pass condition |
|---|---|---|
| Independent extra | Configure a base meal at 2,590, add one separately counted roll at 50, double the meal, then double the roll | In a product with independent extras, totals progress through 2,590 → 2,640 → 5,230 → 5,280. Labels identify which quantity changed. For per-meal modifiers, use the target's different expected amounts |
| Changed branch | Reopen a previous basket at branch A, switch to branch B where a modifier is unavailable, then use Back | The unavailable selection and changed prices are explained. Valid lines survive the transition. Review and confirmation reference the same branch and mode |
| Ambiguous promotion | Compare a low item price with a fee and a benefit requiring minimum spend. Cross the threshold in both directions | Eligibility, discount and payable total update together. Final review uses the actual payable amount and explains its fee components |
| Interrupted checkout | Submit in a test environment, lose connectivity after the request, close and resume the app | A pending attempt resolves against the original order. One tap or repeated return cannot create two purchases. A confirmed failure preserves recoverable inputs |
| Pickup handoff | Place a fixture order in each supported pickup mode, then return through a notification | The appropriate reference, collection point or spot-entry action appears for the right branch. Displayed readiness matches the actual order stage |
| Delivery recovery | Track a delayed order, make location stale, then open help or report one missing item | Stale coordinates never imply a fresh location. Support opens with the right order and item. A refund request stays distinguishable from an issued refund |
| Accessible editing | With large text and VoiceOver, TalkBack or web keyboard, select a required side, change quantity and open checkout | Control names identify the dish or extra, selected states are announced, the amount is reachable and the first invalid group can receive focus |
| Return and deep link | Enter via order history, a saved item and an expired offer link; return from each | The right entity opens or explains its unavailability. Back returns to the originating list and preserves scroll and selections |

Choose cases that match real capabilities. Use the actual payment provider’s test mode, mock dispatch or a local fixture when a checkout could charge a customer or create a real order.

## Visual and product handoff

Use a compact table in working notes or the final handoff: **route and role | before evidence | revised screen and primary action | retained behavior | tested states | result or access gap**. Capture representative before/after views at the same size with the same data. A full redesign accounts for every reachable route, including any retained settings pages.

A useful usability test asks a diner to state **which branch, which meal configuration, when it will arrive and what they will pay** before commitment. Record correctness and recovery, then time. If analytics already exist, preserve event meaning and compare wrong-branch corrections, checkout failures and successful order-specific help. Label proposed measurements as hypotheses until the product collects data.
