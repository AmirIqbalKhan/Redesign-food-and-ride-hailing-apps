# Verify the redesigned ride app

Use a simulated trip, the existing dispatch test environment or approved recorded fixtures. Active trip states require evidence from actual events; a screenshot of a car near a pin cannot verify driver arrival. Keep live drivers, real bookings, payments and emergency dispatch outside routine design tests.

## Representative walkthroughs

| Fixture | Actions | Observable pass condition |
|---|---|---|
| No GPS, two station exits | Deny location, search a station, select its east entrance by text and reopen pickup details | Name, entrance, route and driver note survive. The rider can finish without dragging a map pin |
| Automatic quote | Choose a class with a quoted 24.00 fare. Change the destination so the service returns 28.00, then submit in a test environment | The new quote is visible before commitment, and only the confirmed class, endpoints and current amount are requested |
| Competing bids | Bid 700. Driver A offers 760 and driver B offers 710. While B has focus, A revises to 695. Accept B | The target remains B at 710 through the list update. If B expires before acceptance, the stale response cannot assign A or charge B's old fare |
| Interrupted request | Lose connectivity after requesting a trip or accepting an offer. Reopen from a notification | The app looks up the existing identifier and resumes seeking or confirmed status correctly. It does not create a duplicate trip |
| Driver reassignment | Assign A, replace A with B through a fixture, then reopen pickup from the minimized map | Plate, car, photo, contact action and any verification details all belong to B. The rider gets an understandable reassignment message |
| Cancellation race | Request cancellation while a match arrives, with the backend returning a fee or a rejected cancellation | The displayed final state and money effect match the authoritative response. Any new charge follows the existing confirmation policy |
| Scheduled and edited trip | Schedule around midnight, reopen from Upcoming, edit the time or an in-trip stop if supported | The local date and time remain clear. The rider sees resulting fare or availability changes. The receipt explains supported fare adjustments |
| Nonvisual pickup | With a screen reader, book, find the assigned car and read the plate and meeting point. Expand the sheet without dragging | All decisions and essential trip state have a text route. Reading order remains stable as GPS updates arrive |
| Driver state, if included | Let a driver express interest in an offer, lose the match, then receive and complete a different test trip | The opportunity, assigned trip and payout refer to the correct IDs. A reconnection cannot replay a completed ride |

Use the project’s own monetary rules. Sample numbers demonstrate data consistency and are not fare recommendations.

## Visual and product handoff

For each changed surface record **route and role | dispatch or fare state | before/after evidence | primary action and effect | tested entry or recovery | result**. Verify return from background and entry from notifications as well as the first-run path. Check that sheet expansion keeps map content visible or offers the same information in text.

A useful usability test asks the rider to identify **where to meet, what the next tap commits, who has accepted and which amount applies** at specific moments. Record wrong-vehicle or wrong-offer selections, pickup-point corrections and time to identify the assigned car. Use existing analytics where available. Distinguish a design hypothesis from a measured improvement.
