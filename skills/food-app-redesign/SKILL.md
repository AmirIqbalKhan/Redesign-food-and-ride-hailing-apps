---
name: food-app-redesign
description: Redesign an existing restaurant ordering, takeaway, or food-delivery app screen by screen. Use for branded restaurant apps, multi-merchant marketplaces, and their existing order-management surfaces, from discovery and meal configuration through checkout, handoff and recovery.
---

# Food app redesign

Start with the customer's order. Identify who sells the food, which branch supplies it, how it will reach the customer, and which choices affect its price. These answers determine the interface more reliably than a competitor's home screen.

## Work from the existing product

1. Open the project and run its normal entry point when available. Identify platform, design tokens, real menu data, cart and payment ownership, route definitions, deep links, feature flags, locales and existing roles. Inspect a new session, a returning session and an active order. Use supplied screens or designs when those are the available evidence. A screenshot alone cannot verify behavior.
2. Trace an order before editing. For each reachable screen, sheet and external return, record **entry → customer's decision → primary action → resulting state → way back**. Include order-history links, push entry, settings and failure paths. Mark each surface as retained, revised, merged with a reachable destination, or inaccessible. This working inventory defines “complete.” Extend it for features specific to the actual app.
3. Choose the right visual center. A single chain can start with a branch, mode, recent meal and menu. A marketplace needs service area, merchant comparison and search. A product serving both can share a cart summary while presenting a different discovery experience. Keep the client's brand and established order terminology. Identify one recognizably brand-specific treatment for photography, type or illustration.
4. Establish the system on **one menu, one checkout and one handoff screen**. Use real long names, prices and missing images. Check the same components on all three. Then carry the working components through the inventory, including loading, empty, selected, unavailable and error states where they can occur.
5. For an implementation request, change the existing routes and shared components in the app's stack. Preserve supported modifiers, cart persistence, pricing, merchant ownership, account permissions and order IDs. Reuse existing payment and tracking integrations. For a design-only request, produce annotated screens with the same data and interaction contracts. If the app cannot run, identify which evidence came from source, supplied screens or fixtures.

## Choose the relevant reference

| Work area | Guide |
|---|---|
| Visual direction, responsive layouts, imagery, motion, accessibility | [Visual system](references/visual-system.md) and [annotated interface studies](references/screen-studies.png) |
| Home, location, discovery, search, merchant menu and modifiers | [Find and configure food](references/browse-and-configure.md) |
| Cart, vouchers, payment, scheduling, tracking, pickup, refunds | [Order and handoff](references/order-and-handoff.md) |
| History, rewards, account, merchant and courier screens already in the product | [Returning customers and operations](references/return-and-operations.md) |
| Real-world paths to replay and evidence to hand over | [Verification](references/verification.md) |
| Competitor observations, dated evidence and platform guidance | [Research notes](references/research.md) |

Use the references as screen briefs. Select the patterns supported by the product and market. A reference to split payment, restaurant tablets or loyalty offers does not imply that these features should be added.

## Finish in the running experience

Reach each changed flow through its usual entry. Compare the basket and paid amount against the existing price calculation after modifiers, quantity edits, fulfillment changes and promotions. Exercise a failed or interrupted transition with safe test data. Check sticky controls, focus, large text and navigation restoration on the supported platform. Return the implementation or requested design artifact, the coverage achieved and any surfaces whose behavior still needs access to a device, account or service.
