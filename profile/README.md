<div align="center">

# PulseAutomate

**Typed automations. Hot-swapped.**  
Open-source home of the **Pulse** ecosystem for Home Assistant.

[![Status](https://img.shields.io/badge/status-planning-blue)](#)
[![HA](https://img.shields.io/badge/target-Home%20Assistant-03a9f4)](#)
[![MVP](https://img.shields.io/badge/MVP-Java%20first-4c1)](#)
[![License](https://img.shields.io/badge/license-Apache--2.0-lightgrey)](#license)

</div>

Pulse makes Home Assistant automation **developer-grade** without leaving power users behind:
type-safe codegen, deterministic tests, and zero-restart hot-swaps.

---

## What lives here

**Core products**
- **Pulse Core** — automation runner (executes IR inside HA, hot-swap deploys)
- **Pulse Map** — HA discovery + **typed** entities/services codegen
- **Pulse Types** — smart value objects (Percent, Temperature, Duration, …)
- **Pulse Sandbox** — deterministic test harness with virtual time & fakes
- **Pulse Forge** — project wizard to scaffold a ready-to-ship workspace

**Supporting**
- **Pulse Core Bundle** — package IR + locks into a `.ppk` and deploy to Core
- **Pulse Map Extensions** — VS Code / IntelliJ helpers (autocomplete, hovers)
- **Docs** — guides, cookbooks, and the IR/Types specs

> Repos will appear here as they’re created. This org is public by design—follow along!

---

## Roadmap snapshot

**Alpha** → IR & executor skeleton, Types (JVM), Map codegen (Java), Sandbox (JUnit), first end-to-end demo  
**Beta** → YAML/Node-RED parity flows, HA add-on packaging, hot-swap, docs & examples  
**1.0 GA** → hardening, security gates, metrics/observability, contribution guide & templates

(Full roadmap will be tracked in issues/milestones.)

---

## Contributing

We ❤️ contributions from both **developers** and **HA automators**.

- Start a discussion in **Discussions** for ideas/RFCs
- File issues with clear repro/expected behavior
- Look for `good-first-issue` labels once repos land
- Follow the Code of Conduct (link below)

---

## Community & Support

- **Discussions:** _coming soon_
- **Chat/Discord:** _coming soon_
- **Docs site:** _coming soon (GitHub Pages)_

---

## License

Unless noted otherwise, projects here are released under **Apache-2.0**.

---

### Maintainer

Created & led by **Adam Nicholls**.

> Watch this org for new repos and milestones. First public modules: **Core**, **Map**, **Types**, **Sandbox**, **Forge**.
