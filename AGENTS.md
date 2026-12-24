# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Shopping Basket owns non-binding purchase intent only: lines, holder binding, guest proof, claim and merge, preparation snapshots, conversion projections, its `shopping_basket` schema and events. It owns no product, listing, price, stock, capacity, checkout, order, payment, identity or policy decision, and no basket state creates a sale, reservation or obligation.

[CONTRACT.md](CONTRACT.md) opens with the status table; keep it accurate and keep lifecycle status there. The *Shopping Basket conceptual design* and the contract are what code is built from: resolve a conflict at its source, not by local reinterpretation. Items under *Open reconciliation* need their owners; do not invent another artefact's interface.

Change the contract, [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json), [README.md](README.md) and the package exports together.

When implementing:

- keep the core framework-independent TypeScript; the Nuxt layer only adapts HTTP, screens, help and messages, and composition stays within 50 host lines;
- reach other artefacts only through the ports in the contract; substitutes are refused outside test configuration and never stand in for real-provider acceptance;
- enforce scope, live authority, revision and idempotency in every operation; write state, receipt and outbox in one transaction;
- fail closed on missing authority, policy, evidence or time; keep uncertain outcomes uncertain and never submit or retry a purchase;
- never log, store or expose a guest proof; add no own cryptography, payment data or delivery address;
- verify licence, security and transitive dependencies before adding or pinning a package; keep `STORAGE-REGISTER.md` once storage exists;
- in the first implementation change, create the package manifest and lockfile in step with [toolchain.json](toolchain.json);
- demonstrate the contract's acceptance outcomes before claiming behaviour, in a real consumer and host, not only here.

Checks are run by CI or the owner.
