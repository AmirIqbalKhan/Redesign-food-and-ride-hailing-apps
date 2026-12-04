# Food & Ride-Hailing App Redesign

Two Codex skills for redesigning an existing ordering or ride-booking app from its first screen to its receipt. Each starts with the app’s real routes, data, and brand, then guides implementation and verification in the existing stack.

<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/redesign-comparison-mobile.svg">
  <img src="docs/assets/redesign-comparison.svg" alt="Two illustrative screens. A food basket keeps meal and extra quantities separate. A ride offer pairs each driver's fare with their pickup time." width="1120">
</picture>

[Choose a skill](#choose-a-skill) · [Install](#install) · [Use in your project](#use-in-your-project) · [Screen guides](#screen-guides) · [Research and verification](#research-and-verification)

## Choose a skill

| Skill | Best fit | A decision it helps you get right |
| --- | --- | --- |
| [Food App Redesign](skills/food-app-redesign/SKILL.md) | Restaurant chains, takeaway apps, food-delivery marketplaces | If a diner orders two meals and one extra side, which quantity changes when they tap **+**? |
| [Ride-Hailing Redesign](skills/ride-hailing-redesign/SKILL.md) | Taxi booking, automatic dispatch, rider bidding and driver counteroffers | When a rider taps **Accept**, which driver and fare become binding if another offer arrives at the same moment? |

The food skill contains **26 screen briefs** and the ride skill contains **25**. Each covers customer screens and the operational roles already present in the product. For an app spanning both niches, use the food skill on the order flow and the ride skill on the trip flow.

## Install

Paste this into Codex to install both skills from GitHub. To install one, keep its path in the request.

```text
Use $skill-installer to install these two skills from AmirIqbalKhan/Redesign-food-and-ride-hailing-apps:
skills/food-app-redesign
skills/ride-hailing-redesign
```

<details>
<summary>Terminal installation on macOS or Linux</summary>

With Codex’s bundled skill installer and Python 3 available, run:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo AmirIqbalKhan/Redesign-food-and-ride-hailing-apps \
  --path skills/food-app-redesign skills/ride-hailing-redesign
```

The installer copies each skill into your Codex skills directory. If a destination already exists, it stops so you can review your installed copy.

</details>

## Use in your project

Open the app’s repository in Codex and invoke the relevant skill. Specify which roles and platforms are in scope.

**Food ordering**

```text
Use $food-app-redesign to redesign and implement our customer-facing ordering app.
Keep our brand, pickup and delivery modes, and current pricing rules.
Trace a returning diner's order through customization, payment and handoff.
Verify what happens if the selected branch has an unavailable item.
```

**Ride-hailing**

```text
Use $ride-hailing-redesign to redesign our rider booking flow in the existing app.
Cover route entry, driver offers, pickup, the active trip and the receipt.
Keep the chosen driver and fare stable when a counteroffer arrives.
Verify that a rider can choose a pickup entrance without dragging a map pin.
```

For a design-only engagement, ask for annotated screens and state transitions. With a runnable project, ask for implementation and before-and-after evidence at the same device size.

## Screen guides

| Stage | Food ordering | Ride-hailing |
| --- | --- | --- |
| Find and choose | [Location, discovery, menus and modifiers](skills/food-app-redesign/references/browse-and-configure.md) | [Destination, pickup, classes, bids and matching](skills/ride-hailing-redesign/references/plan-and-book.md) |
| Commit and follow through | [Basket, payment, tracking, handoff and refunds](skills/food-app-redesign/references/order-and-handoff.md) | [Driver arrival, verification, trip changes and receipts](skills/ride-hailing-redesign/references/pickup-to-receipt.md) |
| Return and operate | [Reorder, rewards, kitchen and courier screens](skills/food-app-redesign/references/return-and-operations.md) | [Trip history, wallet, driver and dispatch screens](skills/ride-hailing-redesign/references/account-and-driver.md) |
| Build the visual system | [Food photography, menu density and price hierarchy](skills/food-app-redesign/references/visual-system.md) | [Map layers, sheet behavior and vehicle identity](skills/ride-hailing-redesign/references/visual-system.md) |

## Research and verification

The guides distinguish what a publisher’s screen shows, what the operator documents, and what to test in your own app. The research notes link to the original sources and identify the storefront for each studied screen. [Food research notes](skills/food-app-redesign/references/research.md) · [Ride research notes](skills/ride-hailing-redesign/references/research.md)

<details>
<summary>View eight annotated interface examples</summary>

### Food ordering

![Four annotated food app examples showing restaurant comparison, required modifiers, reorder and courier handoff.](skills/food-app-redesign/references/screen-studies.png)

### Ride-hailing

![Four annotated ride app examples showing time and fare comparison, class confirmation, competing offers and assigned-driver actions.](skills/ride-hailing-redesign/references/screen-studies.png)

</details>

A redesign is ready to review when the critical transitions work with realistic data. The included walkthroughs exercise interrupted payments, branch changes, stale offers, driver reassignment, large text, and nonvisual pickup. Use safe fixtures or the app’s test environment for transactions and dispatch. [Food verification scenarios](skills/food-app-redesign/references/verification.md) · [Ride verification scenarios](skills/ride-hailing-redesign/references/verification.md)
