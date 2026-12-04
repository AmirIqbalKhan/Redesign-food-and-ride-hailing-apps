# Visual direction for food ordering

Open the [four annotated screen studies](screen-studies.png) when choosing the hierarchy. They show how much information belongs near a particular decision. Develop the client's own art direction from its actual ingredients, photography, packaging, wordmark and typography.

## Choose a composition the brand can sustain

**Single restaurant or chain.** Let food photography and descriptive dish names carry the identity. Use the brand's expressive face for short menu or category titles if it remains legible. Use a quiet text face for modifiers, prices, times and controls. A regular grid can work for a short, familiar menu; use rows when modifiers, long names or dietary information need room. Keep oversized campaign art out of the path between a diner and their usual meal.

**Marketplace.** Standardize row anatomy, image ratio, fee treatment and time labels across merchants. Allow merchant identity inside the photo and name. A proprietary illustration or color can identify the marketplace at entry and handoff. Keep the comparison surface visually calm enough to distinguish an actual deal from an ad or a member-only benefit.

**Checkout and tracking.** Reduce photography as the task becomes more literal. Use a ledger for money, a short sequence for preparation and a map only when location resolves a real question. Continue the brand through typography, icon forms, separators and one action color.

## Establish the tokens in representative screens

Start with the current design system. If none exists, the following is a working baseline for a compact phone, to be tuned on the target device.

| Role | Starting treatment | Stress test |
|---|---|---|
| Page and list grid | 16 logical units at the sides, 8 between related controls, 16–24 between groups; share a left edge between name, description and price | A dish name wraps to two lines without shifting another row's price |
| Type | Section titles around 20–24, item names 16–18, body 15–17, supporting labels 13–14 at default scale; use platform-scaled styles | A required selection, price and checkout action survive the largest supported type scale |
| Money | Tabular digits in comparisons and totals; format signs, decimals and symbol placement for the locale | Two currency values with different digit counts align in a receipt |
| Surfaces | Canvas, raised sheet, divider, selected, disabled, error and warning tokens; preserve the distinction in dark mode | A selected modifier remains identifiable in grayscale |
| Imagery | Consistent crop and focal point by role; allow a neutral missing-photo row with the same content | Images loading late do not shift controls; the product can be identified without the photo |
| Controls | One visually dominant next action per decision area; put a reason near an unavailable action | A sticky footer leaves the final option and any validation message visible |

## Three compositions to implement first

**Item editor.** Top edge carries Back and item identity. In the scroll area, photo → name and base price → required group with progress → optional extras. Each option has a leading selection control, flexible label and trailing surcharge. A bottom action region contains a named quantity control and the calculated add or save action. On a small screen, a wide price or large text moves the action to a second row. On a tablet, a photo/detail split can keep the option list and total together. A giant image should never be the only visible contents of an item editor.

**Marketplace result.** Lead with merchant identity and availability. Beneath it, use a comparable line for ETA and delivery fee. Add one offer with its qualifying condition. Put unrelated merchandise or promotional carousels outside this row. A dish-first result adds its selling merchant directly under the dish. Keep badges off the part of a photo that identifies the meal. Choose visual rank based on what a shopper must compare before tapping.

**Checkout.** Put branch or address and expected fulfillment at the top, with edit targets. Follow with basket edits, payment and price lines. Align all amounts on a single edge and give the final total a distinct weight and spacing. Expand fee explanations inline or in a dismissible sheet that returns focus to the triggering line. Design the keyboard-open version before shipping address notes or voucher entry.

## Interaction, platform and finish

- Use motion to connect a tapped item to its detail, acknowledge a quantity edit, or reveal validation. Stable image dimensions, a short opacity transition or an immediate update are preferable on low bandwidth or with reduced motion. A pay action needs a persistent pending state.
- Keep dietary, discount and failure states recognizable through text or shape as well as color. Give steppers names such as “Increase dinner rolls.” Announce the resulting count and total together after a user action. Preserve logical reading order through chip rows and modal sheets.
- For iOS, use Dynamic Type and platform hit regions, commonly 44 × 44 pt as a comfortable default. Android recommends 48 × 48 dp touch targets. The web has separate WCAG criteria, including text contrast, visible focus and target size with exceptions. Check text at 4.5:1 for ordinary text and 3:1 for large text on web unless an exception applies. Measure the actual foreground/background combination. [Apple accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility/apps) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- With RTL text, mirror navigation and directional icons where appropriate, preserve numerals and currency formatting, and test mixed-script branch names. When split-view is available, keep menu and basket independently scrollable, with one authoritative total. Use device-safe insets and a visible final action above system navigation.
- Compare before/after renders at the same width and data. Ask a reviewer to identify the merchant, mode, actual price and next action without tapping. If the answer requires reading a banner or opening a tooltip, revise the hierarchy.
