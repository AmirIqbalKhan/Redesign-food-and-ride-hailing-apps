# Plan and book

Follow the dispatch model found in the target. Automatic matching, rider bidding, scheduled pickup and metered taxi can lead to different promises even when their maps look identical.

## R01 · Welcome, identity and permissions

Keep the app’s existing authentication requirements and return the passenger to their intended trip after sign-in. Ask for location when it can fill a pickup point. With approximate location, show an editable location and its uncertainty. With denied permission, offer a typed pickup and named search results. Preserve text entry and saved places when the map cannot load. Request other permissions in the relevant flow, and offer supported fallbacks.

## R02 · Home and re-entry

The focal control is normally a destination field for an on-demand trip. Put recent places, saved places and scheduling nearby when supported. A rider returning to a live or scheduled trip needs a clear route back to that booking. Keep service cross-sells below the active task. In a multi-service app, show a distinctive entry for rides and retain the chosen service on return. Tapping a map icon should have a predictable, named effect.

## R03 · Destination search and route editing

Name origin, destination and intermediate stops separately. Put keyboard focus in the field the user activated. Give similarly named businesses a street or neighborhood and carry the chosen location ID through the flow. Show loading, no matches, recent places and a manual map alternative in the same result area. Restore the previous route after dismissing an uncommitted edit. Reverse-trip or reorder actions, where available, should trigger a visible re-quote.

## R04 · Exact pickup, venues and rider notes

At a large venue, the building name and the meeting point are different data. Label the terminal, floor, exit or bay; pair map pins with an accessible list of permitted entrances. A selected option should be visually distinct on both surfaces. Put supported walking directions or a landmark photo next to the named point. Let the rider add or edit a driver note and see how it will be shared. After a pin drag, re-resolve and confirm the address. A text path must support the same task.

## R05 · Route and ride-class comparison

Fit the endpoints and route into the visible map area above the sheet. Give each option the same reading order: class, seats or constraints, **pickup wait**, **estimated destination arrival**, fare or range. If only one time is known, label it. Keep numbers aligned, explain meaningful differences such as extra space or a longer wait, and make the whole row selectable. Keep unavailable options distinct. For a metered product, preserve the actual estimate or tariff model and reveal what the price represents.

## R06 · Upfront review and request

Bring chosen class, pickup, destination, payment profile and quoted fare into one review. Use a verb that names the actual next action, such as requesting a class. An edit to destination, stops, pickup or payment may invalidate a quote; reconcile before submission. When a quote expires, show the revised amount and give the rider a clear choice. After a network timeout, look up the existing booking attempt before enabling another request.

## R07 · Rider-proposed fare

Name the input “Your offer” or use the target’s equivalent. If the product supplies a suggested price, identify its provenance and enforce only the actual local limits. Keep route and payment method in view while entering an amount. Sending an offer opens a waiting state with the rider’s proposal and permitted edit or withdrawal actions. Indicate that assignment is still pending. Currency formatting, keyboard behavior and quoted minimums need local test data.

## R08 · Offers, counteroffers and acceptance

An offer row belongs to a specific driver and revision. Align fare, pickup estimate, vehicle and available identity cues. Keep rows stable while the rider reads or taps; avoid reordering under a finger or screen-reader focus. On a counteroffer, distinguish the rider’s bid from the driver’s amount, with an action bound to that offer. Revalidate a stale selection. If the chosen offer expires, preserve the other offers and explain the change. Show the accepted price and driver only after the service acknowledges the match.

## R09 · Scheduled booking and modifications

Use a date and time picker with date, pickup time and time zone where ambiguity is likely. State the requested pickup window and what the platform actually guarantees. Show scheduled trips on re-entry. Editing a reservation should disclose resulting price or availability changes. Use policy returned for this trip when previewing cancellation costs. An unassigned reservation must remain visually distinct from a driver already on the way.

## R10 · Matching, no supply and retry

Center the state and next useful action. For auto-dispatch, show that the request is seeking a driver. For a marketplace bid, show that drivers may respond. Put a time estimate on the screen only if the service supplies it. Avoid an animated progress percentage or nearby cars that imply an actual match. On no supply, preserve the route and offer supported alternatives such as re-requesting a class or adjusting the bid. On reconnect or app resume, fetch the current booking to avoid duplicate trips.

See [research notes](research.md) for Lyft’s accessible sequence, Gojek’s time/price choices, inDrive’s offer flow and Grab’s venue work.
