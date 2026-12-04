---
name: ride-hailing-redesign
description: Redesign an existing ride-hailing, taxi-booking, or negotiated-fare app screen by screen. Use for rider booking, class or driver-offer selection, pickup, in-trip controls, receipts and the existing driver experience.
---

# Ride-hailing redesign

Identify what becomes binding at each action. A rider can select a service, send a request, propose a fare, accept a driver offer, or confirm a meeting point. Use a different label and visible state for each event the target product actually supports.

## Work from the existing product

1. Inspect the repository or supplied design, platform conventions, navigation, quote model, dispatch events, map provider, existing support channels, account roles and markets. Run the current app when available. Follow rider and driver flows separately if both are in scope. Identify automatic dispatch, negotiated fare, metered taxi, scheduled booking or a combination. The product contract governs the redesign.
2. Inventory every route, sheet, system permission, notification/deep link and re-entry surface, including payment, account and support. For each, record **entry → trip or offer state → customer's decision → effect of primary action → next state or recovery**. Mark retained, revised, merged or inaccessible. Preserve access to every supported task when consolidating screens.
3. Establish the visual system on three different moments: selecting a ride or offer, identifying the arriving vehicle, and reading the receipt. Reuse the same fare, time and identity components while changing their emphasis. Draw from the client's brand, local street naming and vehicle types.
4. Implement in the existing stack when implementation is requested. Reuse dispatch, pricing, routing and payment services. Bind the UI to stable trip, quote, driver and offer identifiers. An animation or timer must never advance an actual trip. Preserve the existing state on a notification return, reconnect, driver reassignment and app restart. For a design-only brief, annotate which event would drive each transition.
5. Extend the system through the entire reachable inventory. Cover the map and its text alternative, virtual keyboard, sheet expansion, Android back or iOS dismissal, no supply, stale quotes, pending actions and post-trip recovery. Inspect dark mode on actual map tiles when supported.

## Choose the relevant reference

| Work area | Guide |
|---|---|
| Cartography, map and sheet composition, type, motion and accessibility | [Visual system](references/visual-system.md) and [annotated interface studies](references/screen-studies.png) |
| Entry, destination, pickup, quotes, bidding, scheduling and matching | [Plan and book](references/plan-and-book.md) |
| Driver arrival, verification, in-trip changes, cancellation, receipt and support | [Meet, ride and recover](references/pickup-to-receipt.md) |
| History, payment profiles, account and existing driver or dispatch surfaces | [Account and driver](references/account-and-driver.md) |
| Replay scenarios, state invariants and evidence for handoff | [Verification](references/verification.md) |
| Published product flows and platform guidance | [Research notes](references/research.md) |

## Finish in the running experience

Replay the supported booking model with existing test data. Check what the rider sees before a request, after a match, at the curb and on the receipt. On a negotiated trip, verify exactly which driver and offer were accepted. Check the same tasks with the map inaccessible, a large text setting and a returning session. Deliver the requested implementation or designs with route coverage, observed results and any behavior that could only be evaluated from fixtures.
