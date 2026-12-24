# Plan

Known faults in the [public contract](CONTRACT.md), to resolve before or with the first implementation. Resolve each at its source (contract, conceptual design or owning artefact) and remove it here when done. Dependencies on other owners are listed once, under [Open reconciliation](CONTRACT.md#open-reconciliation).

## Contract faults

| Fault | Effect | Resolution needed |
|---|---|---|
| `eventClaims` identifies events by ID, but the *Message Queue contract* verifies and checkpoints a full claim, and `BasketEvent` lacks claim fields such as classification, purpose, commit time, checkpoint and commitment evidence | A host would have to write its own relay adapter, which ADR-0012 does not allow | Publish claim-compatible source functions and fields |
| `tasks[].every` states no unit | A host scheduler may run maintenance at the wrong interval | State that it is seconds, or use an explicit interval form |
| Screens can be switched off by both the `presentation` setting and `nuxt.config`, with no precedence | Hosts may get different results | Keep one switch or state precedence |
| The relationship between `marketplaceEnabled` and a channel's `mode` is not stated | A marketplace channel with the setting off has undefined behaviour | State which governs and the failure returned |
| `resolveContext` and `BasketCaller` differ from the shared caller shape of ADR-0012 | Hosts cannot reuse their common caller adapter as it stands | Accept the shared shape with a published mapping, or agree the variation |
| The report cutoff rule sits under *Declarations* | It is easy to miss | Move it beside the report types |

## Choices to confirm

The contract makes these choices, which the conceptual design does not specify. Confirm each in the design or change the contract:

- audit event risk and capture tiers, and setting risk levels;
- reports are `partial` when the source cutoff is more than 900 seconds old;
- `shopping-basket.privacy:manage` is registered as medium risk so that rights workloads can use it, with step-up enforced for people by Basket.
