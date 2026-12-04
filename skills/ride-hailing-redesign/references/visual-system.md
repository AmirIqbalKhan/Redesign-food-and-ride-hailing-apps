# Visual direction for ride-hailing

Open the [four annotated screen studies](screen-studies.png) to compare a route, class list, fare negotiation and accepted trip. Identity should come from the client's type, iconography, vehicle treatment and wayfinding. The map and the trip sheet need a consistent reading order as the trip changes.

## Compose the map around the decision

**Planning.** De-emphasize unrelated points of interest. Keep street and venue labels useful at pickup scale; distinguish pickup, stop and destination by shape and text. Frame the route inside the unobscured rectangle after subtracting the sheet, top chrome and safe insets. Verify both endpoints are visible at the default sheet height.

**Choosing.** A compact sheet carries the trip summary and the most relevant classes or offers. Its expanded state provides details and alternatives. Give it a labeled open/close action in addition to a drag handle. At large text or with the keyboard open, allow the sheet or a full-screen list to own the viewport. Restore focus to the triggering control on dismissal. A wide screen can place a fixed-width list beside the map.

**Meeting.** Give the vehicle identifier, named entrance and pickup ETA the strongest contrast. A small driver photo can aid recognition; the text identity remains necessary. Once assigned, remove decorative supply markers that can be mistaken for the rider’s car. Keep last-update and connectivity states visible when the distinction matters.

## Token and component decisions

| Role | Starting treatment | Stress test |
|---|---|---|
| Map layers | Base geometry → road and place labels → route → endpoints → assigned vehicle. Preserve tile attribution and provider insets | All overlays remain legible in light/dark themes and complex street geometry |
| Route drawing | High-contrast line with an outline where needed; separate origin and destination shapes plus labels | Color-blind or grayscale view still distinguishes pickup from destination |
| Option row | Consistent leading vehicle/driver identifier, elastic text column, aligned trailing fare; capacity and wait on a second line | Long vehicle names, multi-digit currencies and large text wrap without truncating the fare |
| Pickup identity | Use the local plate format and a highly legible face. Pair the car's color with its written name | The rider can read the plate outdoors without opening another layer |
| Type and spacing | Reuse platform-scaled styles. On a compact phone, try 16-unit side gutters, 8-unit intra-row gaps and 16–24 between groups. Start body and row labels around 16–18 at default scale | Long place names wrap and do not push confirm, contact or safety controls offscreen |
| States and actions | Brand accent for committed selection and the primary action; semantic warning/error roles for stale prices and cancellation consequences | Selected, pending, matched and expired states each have explicit text |

## Three screen compositions

**Class comparison.** Show route and endpoint labels above the sheet. Within it, align class, seats, pickup wait and fare for each row. Let the selected row grow to explain a meaningful benefit. Place payment profile and a product-specific request action at the bottom. In the large-text layout the time and fare can form a second line; keep the class name readable. Label any estimate, range or surge explanation according to the actual quote contract.

**Offer inbox.** Show the rider's proposed amount once above the responses. In each response, put the driver's identifier with the vehicle, pickup estimate and offered amount. When bids arrive, retain reading and touch position. Make the accept action specific to the chosen offer. A revised offer should expose its new terms before the rider can commit. Avoid animated resorting or timers unsupported by the service.

**Assigned car at a venue.** Lead with “Meet at” plus entrance or bay and a legible plate. Put car make/color, driver and time in the same region. Follow with directions, contact and safety. When the sheet expands, retain the meeting-point label so the rider can compare the venue photo or steps with the physical location. Keep the receipt visually related through typography and spacing while letting it use a simple ledger without the map.

## Motion, accessibility and map quality

- Preserve a manual map pan; offer recenter instead of snapping back on each GPS event. Update route geometry when the route changes. Only interpolate vehicle movement between valid measurements while freshness permits, and provide an immediate state change for reduced motion. Avoid revealing personal locations on a lock-screen surface beyond existing privacy settings.
- Give nonvisual users a complete route summary, named pickup list, selectable ride rows, vehicle identity and actionable status. Describe pickup wait and journey duration separately. Announce meaningful transitions such as driver reassignment once. Avoid announcing every GPS tick. [Lyft VoiceOver booking guide](https://help.lyft.com/hc/en-us/all/articles/360047353153-Using-VoiceOver-in-iOS-to-request-a-ride)
- Check focus after a sheet expands, search closes and a trip notification opens the app. Keyboard or screen-reader navigation must reach contact and help even when the base map is inaccessible. For web, offer a non-dragging way to select a pickup and operate sheets. Use ordinary web text contrast of 4.5:1 and large-text contrast of 3:1 where applicable. A comfortable iOS target is generally 44 × 44 pt; Android recommends 48 × 48 dp. Do not equate these units with CSS pixels. [Apple accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility/apps) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- Review a narrow phone, a supported wide layout, long multilingual addresses, city-center map density and poor connectivity. Long words or RTL should change the panel layout while the map geography stays geographically correct.
