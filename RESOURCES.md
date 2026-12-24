# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Shopping Basket conceptual design | Ownership, behaviour, interfaces and acceptance | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/shopping-basket/capability-record.md) |
| Shopping Basket descriptor | Interface identifiers and dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/shopping-basket/artefact.json) |
| Artefact definition | Design completeness, implementation profiles and resources | [artefact-definition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/artefact-definition.md) |
| Capability standard | Public contracts, repository files and manifest | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition standard | Composition and resource contributions | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Nuxt layer standard | The optional Nuxt layer | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Identity and access standard | Callers, permissions and assurance | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Security standard | Protection of access and data | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Personal data and storage | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Presentation standard | Screens, internationalisation and accessibility | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Engineering standard | Engineering and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| ADR-0002 | Persistence and owned schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Data store security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Independent delivery and compatibility | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless layers and presentation | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled layer specialisation | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0018 | Policy and procedure governance | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework-independent architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Shared information and discovery | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Infrastructure contract | Environment resources and bindings | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Consumed contracts

Normative for the behaviour Basket consumes or implements. Product, Marketplace, Pricing, Order and Checkout publish no basket-facing interface yet; their conceptual designs apply until they do.

| Entry | Provides | Reference |
|---|---|---|
| Authorisation contract | Access decisions | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Clock contract | Current instant and elapsed time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| UUID Generator contract | Owned identifiers | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Cryptographic contract | Digests and profiles | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| Error Normalisation contract | Error catalogue and safe projection | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Audit contract | Evidence intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Inventory contract | Stock availability | [CONTRACT.md](https://github.com/nuxt-layers/inventory/blob/master/CONTRACT.md) |
| Booking contract | Capacity availability | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| Configuration contract | Effective settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Privacy contract | Rights decisions and source-owner port | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance contract | Constraints and holds | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Scheduler contract | Task registration | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Message Queue contract | Event handoff | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Logging contract | Diagnostic intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Reporting contract | Report source port | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Theme Manager contract | Semantic theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI contract | Shared components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Product design | Selection validation | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/product/capability-record.md) |
| Marketplace design | Listing and seller standing | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/marketplace/capability-record.md) |
| Pricing design | Quotes | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/pricing/capability-record.md) |
| Checkout design | Attempts and reconciliation | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/checkout/capability-record.md) |
| Order design | Accepted commitments | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/order/capability-record.md) |

## External specifications

Normative where the contract relies on them. Listing them claims no certification or legal compliance.

| Entry | Used for | Reference |
|---|---|---|
| RFC 9110 | HTTP semantics | [RFC 9110](https://www.rfc-editor.org/info/rfc9110/) |
| RFC 9457 | HTTP problem details | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |
| RFC 3339 | Timestamps | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| RFC 9562 | UUIDs | [RFC 9562](https://www.rfc-editor.org/info/rfc9562/) |
| RFC 5646 | BCP 47 language tags | [RFC 5646](https://www.rfc-editor.org/info/rfc5646/) |
| ISO 4217:2015 | Currency codes | [ISO 4217:2015](https://www.iso.org/standard/64758.html) |
| WCAG 2.2 | Accessibility, level AA | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |
| OWASP ASVS 5.0.0 | Application security baseline | [OWASP ASVS 5.0.0](https://github.com/OWASP/ASVS/tree/v5.0.0) |

## Informative references

Market-specific consumer, privacy and accessibility law is selected by the host and Legal Compliance; the reviewed editions are recorded in the architecture's resources.

| Entry | Used for | Reference |
|---|---|---|
| Architecture resources | Reviewed legal and standards editions named by the design | [RESOURCES.md](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md) |

## Shared repository resources

Provisioned from the latest accepted revision.

| Entry | Provides | Reference |
|---|---|---|
| Shared repository resources | `AGENTS.md` common text, `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`, `.gitignore`, `.editorconfig`, `.gitattributes`, `.node-version`, `.npmrc` and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
