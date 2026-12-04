# Account and existing driver surfaces

A rider redesign should preserve supporting routes. Apply driver and operations guidance when those roles are part of the requested existing product.

## R19 · Trips, reservations and receipts

Separate active, upcoming and past trips by state. Each row needs local date, route or recognizable places, status and amount where applicable. A future ride opens edit or cancellation details; a past ride opens its historical receipt and support. A repeat-trip action creates a fresh quote from current pickup, fare and availability. A notification about an old trip should open that trip instead of replacing the currently active one.

## R20 · Wallet, profile, saved places and settings

Label personal versus business payment profiles explicitly near booking and in settings. Keep the selected method for the current trip distinct from the default for future trips. Provide clear managed paths for saved places, receipts, accessibility preferences, language, safety settings and account privacy where present. Support the target’s account recovery and deletion flows. Persist settings according to their actual scope, including someone booking for another passenger.

## R21 · Driver availability and incoming opportunities

Promote offline, available, on-trip and taking-a-break states. Show when going offline takes effect during an active trip. An incoming offer needs pickup distance or time, trip information and earnings fields the actual service discloses. Exclusive acceptance, indicating interest in a shared request and sending a counteroffer are different commitments. Copy and pending states should reflect that. An expired request should never become the next request under the same tap.

## R22 · Driver counteroffer and assignment

Keep the passenger’s bid and the driver's proposed amount separately labeled. While a reply is pending, identify the request by origin, destination and current offer. An accepted response must replace the opportunity state with one confirmed trip. Handle rejection, passenger cancellation, another driver's match and network interruption from authoritative events. Expose only identity information appropriate to the driver’s current stage and permissions.

## R23 · Navigate to pickup, arrive and start

Keep navigation legible in bright sun, dark mode and a mounted-phone layout. Show a concise next maneuver, named pickup point and passenger identification supported by policy. Put the arrival and start actions at their actual stages; a geofence or proximity estimate alone cannot prove the passenger is aboard. At pickup, surface the relevant note or verification step while stationary. Minimize reading and typing during movement. When navigation occurs in another app, preserve trip context on return.

## R24 · On-trip navigation, completion and earnings

Keep high-frequency guidance glanceable, and move complex editing to an appropriate stopped state. Confirm the correct destination and trip before ending. Separate a pending completion from a settled fare or cash collection. In history and earnings, distinguish gross trip fare, fees, tips and payout according to the product’s ledger. If the driver goes offline during a transition, reconcile the existing trip before replaying a completion or payment action.

## R25 · Dispatch and service console, if present

For a dispatcher, queue state, pickup area, assigned driver and last reliable update take priority. Provide a synchronized list beside the map and preserve row selection when location updates arrive. Before reassignment, show the affected booking and current driver; give the rider-facing surface a verified identity change event. Disputes should open the historical quote, accepted offer, trip events and receipt within the staff member’s existing permissions.
