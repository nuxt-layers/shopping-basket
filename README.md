# Shopping Basket

Persistent, non-binding purchase intent for Nuxt Layers hosts: guest and account baskets that survive sessions and devices, seller-scoped lines, explicit claim and merge, and source-verified checkout conversion.

This repository contains the public contract and declarations only, without implementation or release.

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative in which AI does the principal architecture, development, testing, security assessment and documentation, under human direction. The project owner decides requirements, governance, acceptance and releases. Every contribution meets the same standards, whatever its origin; the method is the *Development protocol* entry in [RESOURCES.md](RESOURCES.md).

## What it covers

- Add, change, select, remove and save lines for goods, services, bookings and subscription starts, from one or several sellers.
- Recover a basket as a guest or account holder, and claim or merge it deliberately.
- Show source-supplied amounts and availability honestly, including when unknown.
- Prepare selected lines for checkout and reconcile per-seller outcomes.
- Retention, export and erasure, events, reporting aggregates and optional accessible screens.

It does not take payments, create orders, reserve stock or set prices.

## Using it

A host composes the core with one `createShoppingBasket` call, or extends the optional Nuxt layer, supplying PostgreSQL, its sales channels and ports for access, policy, evidence, digests and product facts. Other sources and screens are added by mode. See [Install](CONTRACT.md#install) and [Host passes](CONTRACT.md#host-passes).

The contract is sufficient for consumers to build and test against a conforming substitute; see [Test doubles and verification](CONTRACT.md#test-doubles-and-verification).

## Documents

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md), [security](SECURITY.md), [agent instructions](AGENTS.md), [changelog](CHANGELOG.md) and [resources](RESOURCES.md)
