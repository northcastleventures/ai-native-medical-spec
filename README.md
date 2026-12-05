---
title: "Sovereign Clinical AI Edge Infrastructure"
version: "0.2.1"
status: "RFC"
canonical: "https://www.ainativeoffice.org/medical/"
---

# Sovereign Clinical AI Edge Infrastructure

> Version 0.2.1 — RFC. Canonical HTML edition: https://www.ainativeoffice.org/medical/

This directory is a generated markdown mirror of the AI-Native Medical specification, a vendor-neutral sibling of the AI-Native Office specification published on ainativeoffice.org. It is produced from the same source tree that renders the website, so the two cannot diverge. Do not edit these files by hand — edit `apps/ai-native-office/lib/content/medical/` in the source repository and run `pnpm spec:medical`.

## Abstract

The delivery of modern healthcare across suburban and retail Medical Office Buildings faces an operational bottleneck: the friction between cloud-dependent AI platforms and strict regulatory, network, and performance constraints. Contemporary clinical workflows demand continuous multimodal AI — real-time ambient transcription, immediate documentation synthesis, automated triage of high-resolution imaging, and low-latency augmented-reality guidance inside a bounded end-to-end budget — yet routing Protected Health Information across public networks to hyperscale clouds can introduce latency beyond interactive budgets, recurring egress charges, an expanded Business Associate Agreement and subprocessor surface, and network saturation risk. This specification proposes a healthcare real estate category: a zero-egress, on-premise sovereign edge compute node built into the physical Medical Office Building, powered by tenant-owned NVIDIA L40S-class GPU clusters in acoustically isolated, liquid-cooled utility enclaves. Ambient clinical data is ingested and processed locally, with no configured path across the property's network boundary, a design intended to keep custody of the data with the tenant, avoid recurring cloud egress charges on that data, and hold interactive guidance to a 13-millisecond glass-to-photon budget, to be measured per deployment. The specification positions zero egress as a physical and technical control within a defense-in-depth HIPAA Security Architecture pursuant to 45 CFR § 164.312, not as a substitute for the administrative, physical, and technical safeguards that rule requires. Architecture reduces the exposure surface; it does not by itself establish regulatory compliance.

## Sections

- [The Clinical AI Bottleneck](./sections/ceiling.md) — Why frontier clinical AI stalls in Medical Office Buildings: latency, egress cost, BAA surface, and uplink dependence in the cloud delivery model.
- [Who This Is For](./sections/for.md) — The practices, owners, and lenders this healthcare specification is written for, and the maturity condition that qualifies them.
- [How the Architecture Works](./sections/architecture.md) — The sovereign edge pipeline, the glass-to-photon latency budget, and the Tripartite Ownership Model in a Medical Office Building.
- [Zero-Trust Physical Identity & The MCP Standard](./sections/identity.md) — Zero-trust physical identity, the Model Context Protocol, and the policy engine that bounds clinical AI agents to authorized tool calls.
- [Real Estate Economics & Landlord-Tenant Alignment](./sections/economics.md) — An underwriting sensitivity analysis for infrastructure-enhanced Medical Office Buildings, and the colocation compute service model.
- [The Compliance Moat](./sections/compliance.md) — Zero egress as one control within a HIPAA Security Architecture, the precise Business Associate consequence, and STARK and Anti-Kickback limits.
- [Engage](./sections/engage.md) — How practices, property owners, and contributors can engage with the AI-Native Medical specification and its RFC process.

## Technical appendices

The technical appendices are shared with the AI-Native Office specification and published with it.

- [The Cloud Egress Trap: The Physics and Economics of Multimodal Data](./sections/egress.md) — https://www.ainativeoffice.org/sections/egress/
- [The Space as a Sensory Organ: The Death of the Keyboard](./sections/sensory.md) — https://www.ainativeoffice.org/sections/sensory/
- [The Sovereign Enclave: The Architecture of the Hardened Shell](./sections/enclave.md) — https://www.ainativeoffice.org/sections/enclave/
- [The Intelligence Flywheel & Absolute Sovereignty: Enterprise GraphRAG](./sections/flywheel.md) — https://www.ainativeoffice.org/sections/flywheel/
- [The Demise of Cloud Proxies: The Imperative for Physical Sovereignty](./sections/proxies.md) — https://www.ainativeoffice.org/sections/proxies/
- [The Hypervisor for Physical Space: Architectural Topography](./sections/topography.md) — https://www.ainativeoffice.org/sections/topography/
- [Stateless Multimodal Routing: The Ingestion Pipeline](./sections/ingestion.md) — https://www.ainativeoffice.org/sections/ingestion/
- [Edge-Native Agentic Orchestration: The Orchestration Daemon](./sections/orchestration.md) — https://www.ainativeoffice.org/sections/orchestration/
- [Cryptographic Isolation and the Zero-Trust Moat](./sections/isolation.md) — https://www.ainativeoffice.org/sections/isolation/
- [System Mandate: Bare-Metal PCIe Node Deployment Protocol](./sections/deployment.md) — https://www.ainativeoffice.org/sections/deployment/
- [Open-Weights Architectures and Sub-Dimensional Memory Compression](./sections/compression.md) — https://www.ainativeoffice.org/sections/compression/

## Reference

- [Normative requirements](./normative-requirements.md) — 79 numbered clauses and the conformance classes.
- [Terminology](./terminology.md) — 17 shared terms the requirements rely on.
- [How to cite](./CITATION.md) — BibTeX, APA, Chicago, and IEEE.

## Citation

If you reference this work, please cite it. See [CITATION.md](./CITATION.md) for BibTeX and prose formats, or [`CITATION.cff`](./CITATION.cff) for the machine-readable record that GitHub and Zenodo read.

## Licence

Copyright © 2026 North Castle Ventures LLC. Authors: Timothy Walsh and Parham Alizadeh (see [CITATION.cff](./CITATION.cff)).

This specification is licensed under the Creative Commons Attribution 4.0 International Licence ([CC-BY-4.0](./LICENSE)). You may share and adapt it for any purpose, including commercially, provided you give appropriate credit, link to the licence, and indicate whether changes were made.

Attribute as: *Sovereign Clinical AI Edge Infrastructure*, https://www.ainativeoffice.org/medical/
