# Order, pay and receive

Use the existing order lifecycle to decide which screen owns each action. Payment authorization, merchant acceptance, courier assignment and handoff can happen at different times.

## F11 · Basket and editing

Group by merchant when a cart can contain several. Each line needs quantity, item name, selected modifiers and extended price; keep edit/remove actions with that line. Different configurations of the same dish need separately addressable lines. Show fulfilled-by context, any minimum threshold and a subtotal above checkout. Expanding a fee tally should preserve edits and scroll. An empty cart needs a route back to the relevant menu. Preserve a recoverable removed line where the underlying basket supports undo.

## F12 · Vouchers, membership and price changes

Show applied, eligible and ineligible offers distinctly. Put the unmet condition on the affected offer, such as minimum spend or pickup only. After a mode or quantity change, reconcile the discount and total together. Where repricing changes a payable amount, show the difference before final commitment. Keep a trial or subscription purchase distinct from applying an existing benefit. Server or store eligibility decides which message is accurate.

## F13 · Group cart and multiple merchants, when present

Call out the host, whose items are editable, the destination, cutoff and payment model. Show each participant’s contribution and ownership of common charges. In a split-payment product, distinguish invited, choosing, ready and paid where the service exposes those states. If someone leaves, refresh shares before the host finalizes. Never infer that a participant has paid from an item appearing in the cart. For an added merchant, anchor its delivery fee and arrival estimate to its group.

## F14 · Fulfillment details and scheduling

Lead with “Deliver to” or “Pick up at” and the selected address. Keep an edit action beside the value. Put delivery notes, contact preference, date/time and pickup method in the same review flow. Use local dates for overnight slots and distinguish a time window from an exact appointment. If a slot expires, keep the cart and identify the next available option. Separate restaurant preparation notes from directions for the courier.

## F15 · Checkout and payment selection

Present destination, time, payment method, item subtotal, fees, tax, discounts and a single payable total in reading order. Use a fixed footer only if the address, error and last fee row can all be reached above it. Format prices with the market's currency rules. Show provider-specific payment methods only when supported. Changing from prepaid to cash must update the meaning of the final action and receipt. A tip, donation or promotional signup should have a readable cost and selected state.

## F16 · External payment, pending and failure

On the final action, show that submission is in progress and use the existing order or payment-attempt identity. On return from a wallet, authentication challenge or network interruption, retrieve authoritative payment and order status. A timeout can mean unknown. While resolving it, show the attempted amount and how to check the order. Offer a new payment attempt only after the underlying flow says it is safe. A failed attempt should preserve the basket, address and recoverable selections.

## F17 · Confirmation and preparation

Name the actual milestone (“Order received” and “Restaurant accepted” have different meanings). Pair it with the reference, fulfillment mode, estimate and next real event. If a scheduled order is accepted for later, show the date early. Changes, cancellation or support belong to this specific order. For a merchant rejection or sold-out dish, explain the affected lines, available resolution and payment status. Use a stage timeline only when each displayed step has an event source.

## F18 · Courier tracking and delay

While the kitchen prepares the meal, lead with stage and time. Once a courier is assigned, group identity, arrival window, handoff instructions and contact; introduce the map when location data is useful. An idle marker should not imply a precise live position. Use last-update information or a status-only view when data goes stale. When a delivery is late, surface order-specific help without making the diner hunt through account settings. Keep directions separate from support about payment or missing items.

## F19 · Pickup, curbside and delivery handoff

Switch the main content to the actual handoff task. For counter pickup, show branch, reference and where to collect. For curbside or table service, show the spot or table input and its acknowledged state when supported. For drive-through, prioritize the applicable code and instructions for a stationary customer. For delivery, show agreed handoff method and any available note or photo. Offer a way to report a missing handoff from this order. A courier proximity signal alone does not establish collection.

## F20 · Cancellation, refund and item-level help

Before cancellation, show the consequence returned by the product for this stage, including any known charge or refund. After the action, show order state and money state separately. Let a missing-item report start from the actual line and quantity. Reuse order ID and payment context in support. In a refund view, distinguish requested, approved and issued, show the destination and use provider-supplied time estimates. Returning customers should be able to reopen the case.

See the [verification recipes](verification.md) for interrupted payment, changed fulfillment and a delivery marked complete but not found.
