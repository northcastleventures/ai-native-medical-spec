---
title: "Normative Requirements"
version: "0.2.1"
canonical: "https://www.ainativeoffice.org/medical/conformance/"
---
# Normative Requirements & Conformance

> The normative requirements of the AI-Native Medical specification, stated as numbered RFC 2119 clauses, with three conformance classes an implementation may claim against.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are to be interpreted as described in IETF RFC 2119.

- MUST: An absolute requirement. A deployment that does not satisfy a MUST clause applicable to its claimed conformance class does not conform to this specification.
- MUST NOT: An absolute prohibition. The named capability, path, or practice is required to be absent — not merely disabled by configuration or forbidden by policy.
- SHOULD: A strong recommendation. Valid reasons may exist to deviate in particular circumstances, but the full implications must be understood and the deviation documented.
- SHOULD NOT: A strong discouragement. The behavior is permitted only where its consequences have been examined and accepted in writing.
- MAY: Truly optional. An implementation that omits a MAY clause remains fully conformant, and one that includes it must interoperate with one that does not.

## Conformance classes

### Class A — Sovereign Ambient Enclave

The complete architecture. Tenant-owned inference hardware inside an acoustically engineered enclave, with continuous ambient ingestion, physical identity enforcement, and no egress path for inference payloads.

Applicability: Claimed by deployments serving regulated practice areas where the spoken record is the primary asset: transaction teams, litigation groups, clinical review, and investment committees.

Excludes: A Class A claim requires every clause in this specification marked applicable to Class A, including the full acoustic and ambient-ingestion requirements. Partial ambient capability is a Class B deployment, not a reduced Class A.

### Class B — Sovereign Compute Enclave

Tenant-owned inference hardware inside a declared demarcation boundary with no egress path, but without continuous ambient sensory ingestion. Input arrives through conventional interfaces.

Applicability: Claimed by organizations that require sovereign inference and zero egress but are not prepared to operate continuous ambient capture, whether for works-council, jurisdictional, or cultural reasons.

Excludes: A Class B deployment makes no ambient-intelligence claim and must not be described as capturing the spoken record. Acoustic clauses apply only insofar as they protect displayed and audible material.

### Class C — AI-Ready Shell

Building infrastructure prepared to host a Class A or Class B enclave — power, cooling, structural, and pathway capacity verified — with no tenant compute installed and no inference occurring.

Applicability: Claimed by property owners and developers documenting readiness in advance of a tenant. Class C is a property-layer claim about capability, not an operational claim about workloads.

Excludes: A Class C claim conveys nothing about data handling, because no data is processed. Class C must never be represented as sovereign inference, and a Class C shell must not be marketed as an AI-Native Medical in operation.

## Requirements

### 1. Conformance & Terminology

How a claim of conformance is made, scoped, and withdrawn. These clauses govern the use of the specification itself rather than the architecture it describes.

#### ANM-1.1 [MUST] [Class A, B, C]

An implementation claiming conformance to the AI-Native Medical specification MUST declare exactly one conformance class — A, B, or C — together with the specification version against which the claim is made.

Rationale: An undifferentiated claim of conformance is unfalsifiable. Naming a class and a version makes the claim reviewable and lets it expire honestly as the specification advances.

Verification: The claim is published in writing and names both the class and the version.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-1.1

#### ANM-1.2 [MUST] [Class A, B, C]

A conformance claim MUST identify the specific physical premises to which it applies, and MUST NOT be stated at the level of an organization, a product, or a portfolio.

Rationale: Conformance in this specification is a property of a room and the hardware inside it. An organization-wide claim would assert something the architecture cannot guarantee across sites.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-1.2

#### ANM-1.3 [MUST NOT] [Class A, B, C]

An implementation MUST NOT describe a conformance claim as certification, accreditation, or independent review unless an independent conformance body has been established and has issued that finding.

Rationale: No such body exists at the time of this revision. All current claims are self-declared, and representing them otherwise would misstate their weight.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-1.3

#### ANM-1.4 [MUST] [Class A, B, C]

The keywords MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in the AI-Native Medical specification MUST be interpreted as described in RFC 2119.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-1.4

#### ANM-1.5 [MUST] [Class A, B, C]

A deployment that ceases to satisfy any MUST clause applicable to its declared class MUST withdraw or downgrade its conformance claim before continuing to represent itself as conformant.

Rationale: Conformance describes an operating condition, not a milestone once achieved. Hardware is removed, boundaries are redrawn, and claims must track those changes.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-1.5

### 2. The Demarcation Boundary

Every other requirement in this specification is evaluated against a boundary. These clauses require that the boundary be declared explicitly, enumerated exhaustively, and kept inspectable.

Formalizes: Cryptographic Isolation and the Zero-Trust Moat (https://www.ainativeoffice.org/sections/isolation/)

#### ANM-2.1 [MUST] [Class A, B]

A conforming deployment MUST declare a demarcation boundary that is simultaneously physical and logical, identifying the rooms, racks, and network segments inside which tenant data is processed.

Rationale: A boundary that exists only as a network diagram cannot support a claim grounded in physical custody. The declaration must be walkable.

Verification: A written boundary declaration exists and can be reconciled against a site plan.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-2.1

#### ANM-2.2 [MUST] [Class A, B]

A conforming deployment MUST maintain a current and exhaustive enumeration of every network path that crosses its demarcation boundary, including management, telemetry, licensing, update, and out-of-band paths.

Rationale: Egress claims fail at the paths nobody counted. Management and telemetry channels are the usual omissions, and both are capable of carrying payload.

Verification: The enumeration is complete against an independent scan of the boundary and is dated within the current review period.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-2.2

#### ANM-2.3 [MUST] [Class A, B]

Each boundary-crossing path enumerated under ANM-2.2 MUST be annotated with the categories of data it is capable of carrying, and MUST be justified against the deployment's operating requirements.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-2.3

#### ANM-2.4 [MUST NOT] [Class A, B]

A conforming deployment MUST NOT rely on a boundary whose enforcement depends on a control plane operated outside that boundary.

Rationale: A boundary policed from outside is a boundary held at another party's discretion, which is the dependency this specification exists to remove.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-2.4

#### ANM-2.5 [SHOULD] [Class A, B]

A conforming deployment SHOULD be able to continue serving inference for a defined minimum interval with all boundary-crossing paths severed, and SHOULD document that interval.

Rationale: Survivability under full disconnection is the practical test of sovereignty. A deployment that halts when the uplink drops was never independent of it.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-2.5

#### ANM-2.6 [MUST] [Class C]

A Class C shell MUST declare the boundary a future enclave is intended to occupy, and MUST state plainly that no demarcation boundary is presently in force because no tenant compute is installed.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-2.6

### 3. Data Movement & Egress

The zero-egress property, stated as a prohibition on paths rather than a preference for behavior. A control that could be reconfigured to permit egress does not satisfy this chapter.

Formalizes: The Cloud Egress Trap (https://www.ainativeoffice.org/sections/egress/)

#### ANM-3.1 [MUST NOT] [Class A, B]

A conforming deployment MUST NOT transmit inference payloads — prompts, retrieved context, intermediate representations, embeddings, or generated outputs — across its demarcation boundary during normal operation.

Rationale: This is the specification's central prohibition. Embeddings and intermediate representations are named explicitly because they are frequently treated as non-sensitive despite being derived directly from privileged material.

Verification: Egress monitoring over a representative operating period shows no payload-bearing flow across any enumerated path.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.1

#### ANM-3.2 [MUST] [Class A, B]

The absence of an egress path for inference payloads MUST be a structural property of a conforming deployment rather than a policy, feature flag, or configuration setting that a privileged operator could reverse.

Rationale: A prohibition that can be lifted by changing a setting is a procedural control wearing structural language, and it collapses under the examination this architecture is meant to withstand.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.2

#### ANM-3.3 [MUST NOT] [Class A, B]

A conforming deployment MUST NOT send tenant-derived telemetry, usage analytics, error payloads, or diagnostic samples to any party outside its demarcation boundary.

Rationale: Diagnostic exhaust is the most common unexamined egress channel, and stack traces and error payloads routinely contain the exact material the boundary exists to hold.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.3

#### ANM-3.4 [MAY] [Class A, B]

A conforming deployment MAY transmit aggregate operational counters that contain no tenant-derived content, provided each such counter is enumerated under ANM-2.2 and disclosed to the tenant.

Rationale: Sovereignty need not preclude knowing whether a fan is failing. The requirement is that the exception be named rather than assumed.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.4

#### ANM-3.5 [MUST] [Class A, B]

Model weights, container images, and software updates entering a conforming deployment MUST be verified against a cryptographic signature before installation, and the verification MUST be performed inside the demarcation boundary.

Rationale: Inbound supply chain is the boundary's remaining exposure once egress is closed. Verifying outside the boundary reintroduces the trust dependency.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.5

#### ANM-3.6 [SHOULD NOT] [Class A, B]

A conforming deployment SHOULD NOT depend on an external service for any function on the critical path of inference, including authentication, license validation, model retrieval, or rate authorization.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.6

#### ANM-3.7 [MUST] [Class A, B]

A conforming deployment MUST implement the administrative, physical, and technical safeguards required by 45 CFR §§ 164.308 and 164.312 within the demarcation boundary, and MUST NOT rely on the absence of an egress path as a substitute for them. At minimum this includes unique user identification with role-based access control, encryption of Protected Health Information at rest, mutually authenticated encryption in transit across intra-enclave hops, append-only audit logging, integrity verification of stored artifacts and model weights, a hardware root of trust with measured boot, and a documented risk analysis naming the enclave in scope.

Rationale: Zero egress is one physical and technical control inside a defense-in-depth architecture. The Security Rule applies in full to hardware sited within the practice's own walls, and a local deployment that neglects access control, encryption, or audit logging is no more defensible than a cloud one.

Verification: Evidence for each enumerated safeguard, together with a current risk analysis whose scope statement names the enclave.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.7

#### ANM-3.8 [MUST NOT] [Class A, B, C]

An implementation MUST NOT represent zero-egress architecture, on-premises siting, or tenant hardware ownership as establishing HIPAA compliance, and MUST NOT describe compliance as an architectural property of the real estate.

Rationale: Compliance is a program obligation assessed against a covered entity's safeguards, not a conclusion derivable from network topology. Presenting architecture as compliance invites a reviewer to substitute a siting decision for a risk analysis.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.8

#### ANM-3.9 [MUST] [Class A, B]

An implementation claiming reduced Business Associate Agreement exposure MUST scope that claim to the elimination of third-party hyperscaler data processors and their subprocessor chains, and MUST maintain Business Associate Agreements with every party that creates, receives, maintains, or transmits Protected Health Information on the covered entity's behalf, including managed-service providers, integrators holding privileged access, local software vendors with support access, and property personnel whose maintenance role reaches systems processing Protected Health Information.

Rationale: Locality removes a category of business associate; it does not remove the category. The defensible claim is a small, locally situated, individually auditable set of agreements rather than their absence.

Verification: A current business-associate register with executed agreements, reconciled against every party holding privileged access to the enclave.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.9

#### ANM-3.10 [MUST] [Class A, B]

A conforming deployment MUST distinguish minimization of raw ambient capture from retention of generated artifacts, and MUST treat clinical documentation, finalized reports, triage outputs, structured observations, and audit records as persistent Protected Health Information subject to ANM-3.7, the tenant's retention schedule, and applicable breach-notification obligations. An implementation MUST NOT claim that no persistent Protected Health Information exists.

Rationale: The system's outputs are the purpose of the system, and they persist. Releasing a volatile capture buffer minimizes raw media exposure; it is not a cryptographic erasure proof, and it says nothing about the records written downstream.

Verification: A documented artifact lifecycle identifying each persisted class, its storage location inside the boundary, its encryption state, and its retention period.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-3.10

### 4. Compute & Siting

Where inference executes, on whose hardware, and under what failure and dependency conditions. These clauses establish that sovereignty is a property of physical custody.

Formalizes: How It Works (https://www.ainativeoffice.org/medical/sections/architecture/)

#### ANM-4.1 [MUST] [Class A, B]

Inference in a conforming deployment MUST execute on accelerator hardware physically located inside the declared demarcation boundary.

Verification: Hardware inventory reconciles to the boundary declaration and to physical inspection.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.1

#### ANM-4.2 [MUST] [Class A, B]

The tenant MUST hold outright ownership of the accelerator hardware, the storage media, the inference data, and all model outputs produced within a conforming deployment.

Rationale: Ownership rather than lease or license is what lets the tenant's custody claim withstand the insolvency, acquisition, or policy change of a counterparty.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.2

#### ANM-4.3 [MUST NOT] [Class A, B]

A conforming deployment MUST NOT route any portion of an inference request to a model endpoint hosted outside its demarcation boundary, including for overflow capacity, fallback, quality comparison, or evaluation.

Rationale: Hybrid routing defeats the entire architecture while preserving its vocabulary. A single fallback path to a hosted endpoint makes every prior guarantee conditional.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.3

#### ANM-4.4 [MUST] [Class A, B, C]

A conforming deployment MUST be provisioned with power and thermal capacity sufficient to sustain its accelerator hardware at continuous full utilization rather than at intermittent or bursty load.

Rationale: Ambient and agentic workloads are continuous by nature. Sizing to office-equipment duty cycles produces thermal throttling that is then misdiagnosed as a model limitation.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.4

#### ANM-4.5 [MUST] [Class A, B]

A conforming deployment MUST provide backup power sufficient to bring inference hardware and storage to an orderly shutdown without loss of tenant data.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.5

#### ANM-4.6 [SHOULD] [Class A, B]

Inference hardware in a conforming deployment SHOULD be sited to keep end-to-end response latency dominated by computation rather than by network transit.

Rationale: The architecture's experiential claim is that machine capability feels adjacent. Latency budget spent on transit is the cost this siting is chosen to minimize.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.6

#### ANM-4.7 [MUST] [Class C]

A Class C shell MUST document its available power capacity, thermal rejection capacity, floor loading, and cable pathway capacity in terms that permit a prospective tenant to size an enclave against them.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.7

#### ANM-4.8 [MUST] [Class A, B]

A deployment claiming an interactive latency figure MUST publish a glass-to-photon latency budget that allocates the end-to-end path across sensor capture, local transport, inference execution, and render and scan-out, and MUST state the measured contribution of each stage rather than the inference time alone.

Rationale: GPU proximity removes wide-area transit from the path and nothing else. Sensor integration, codec conversion, scheduling jitter, and display scan-out routinely exceed the inference kernel, so a figure derived from locality alone is not a claim about what a clinician perceives.

Verification: A published budget table whose stage allocations sum to the claimed total, each traceable to an instrumented measurement method.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.8

#### ANM-4.9 [MUST] [Class A, B]

Latency claims supporting augmented-reality or other interactive clinical guidance MUST be measured end to end at the display surface under representative clinical load, and MUST be reported at the 99th percentile rather than as a mean or best-case value.

Rationale: Procedural error is induced by the slow frames, not the average one. A mean figure captured on an idle node conceals exactly the tail behavior that determines whether an overlay is safe to rely on during instrument manipulation.

Verification: Measurement records showing p99 end-to-end latency with concurrent inference workloads active, captured at the panel rather than at kernel exit.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.9

#### ANM-4.10 [MUST NOT] [Class A, B, C]

An implementation MUST NOT characterize inference latency as sub-millisecond, instantaneous, or real-time when describing an end-to-end interactive path that includes sensor capture and display rendering.

Rationale: Sub-millisecond figures describe individual operations such as an in-memory graph traversal. Applying them to a perceptual path that necessarily includes capture and scan-out overstates the system's behavior by an order of magnitude.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-4.10

### 5. The Acoustic Enclave

Physical containment of the captured field. Continuous ambient capture is defensible only where the room can be shown to contain what it hears, which makes acoustics a security control.

Formalizes: The Sovereign Enclave (https://www.ainativeoffice.org/sections/enclave/)

#### ANM-5.1 [MUST] [Class A]

An enclave in a Class A deployment MUST achieve a Sound Transmission Class rating of not less than STC 55 across every partition, door, and penetration bounding the captured acoustic field.

Rationale: STC 55 is a laboratory assembly rating adopted here as a construction floor, not a statement about speech intelligibility in the delivered room. Stating a number converts confidentiality from an assertion into an inspectable building property; ANM-5.7 states the field criterion the number is intended to achieve.

Verification: Field testing of the assembled construction, not the rated assembly specification alone.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.1

#### ANM-5.2 [MUST] [Class A]

Acoustic performance in a Class A deployment MUST be verified by field measurement of the constructed enclave after installation of all services, and MUST NOT be claimed solely on the basis of laboratory ratings for the specified assemblies.

Rationale: Rated assemblies routinely underperform once penetrated by conduit, ductwork, and outlets. The delivered room is the only meaningful subject of the measurement.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.2

#### ANM-5.3 [MUST] [Class A]

Every mechanical, electrical, and plumbing penetration of a Class A enclave boundary MUST be acoustically sealed and MUST be included in the verification required by ANM-5.2.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.3

#### ANM-5.4 [MUST] [Class A]

A Class A enclave MUST maintain an ambient noise floor low enough for reliable speech capture at the far field of the room, so that ingestion accuracy does not depend on participants addressing a device directly.

Rationale: Ambient intelligence fails quietly when the room is noisy: the system degrades to capturing only the loudest speaker, which is rarely the most consequential one.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.4

#### ANM-5.5 [SHOULD] [Class B]

A Class B deployment SHOULD apply the acoustic requirements of this chapter to any space in which privileged material is displayed or discussed, notwithstanding the absence of ambient capture.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.5

#### ANM-5.6 [MUST] [Class C]

A Class C shell claiming acoustic readiness MUST identify which specific spaces are capable of achieving STC 55 and what construction is outstanding, and MUST NOT represent an unbuilt rating as achieved.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.6

#### ANM-5.7 [MUST] [Class A]

A Class A enclave MUST demonstrate confidential speech privacy in the constructed room by achieving a Privacy Index greater than 95% and an Articulation Index below 0.05, measured under ASTM E1130 field testing conditions.

Rationale: Sound Transmission Class rates an assembly in a laboratory; it does not measure the intelligibility of speech leaving a finished room with doors, returns, and flanking paths. Privacy Index and Articulation Index are the recognized field metrics for confidential speech privacy, which makes them the correct basis for a security claim.

Verification: An ASTM E1130 field measurement report for each enclave, produced after all services are installed, stating measured PI and AI values against the source and receiver positions used.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.7

#### ANM-5.8 [MUST NOT] [Class A, B, C]

An implementation MUST NOT represent any Sound Transmission Class rating as rendering speech inaudible, unrecoverable, or immune to reconstruction, and MUST NOT describe an acoustic assembly as an air gap.

Rationale: Acoustic isolation reduces intelligibility to a measurable threshold under defined test conditions. It does not defeat an instrumented adversary using structural or vibration-based capture, and stating otherwise misrepresents the control to reviewers who may rely on it.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-5.8

### 6. Sensory Ingestion

How ambient reality enters the system, and what the ingestion layer is forbidden to retain. Statelessness is required here precisely because raw capture is the largest available liability.

Formalizes: Stateless Multimodal Routing (https://www.ainativeoffice.org/sections/ingestion/)

#### ANM-6.1 [MUST NOT] [Class A]

The ingestion layer of a Class A deployment MUST NOT persist raw uncompressed acoustic or spatial capture to durable storage at any point in its processing pipeline.

Rationale: A durable archive of everything ever said in an institution is an extraordinary liability and an unnecessary one, because the structured product of the capture is what carries the value.

Verification: Storage inspection during and after an active capture session shows no raw retention.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-6.1

#### ANM-6.2 [MUST] [Class A]

The ingestion layer of a Class A deployment MUST reduce ambient capture to structured records in flight, and MUST discard the source capture once reduction completes.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-6.2

#### ANM-6.3 [MUST] [Class A]

A Class A deployment MUST make the operating state of ambient capture perceptible to every person present in the enclave without requiring that person to consult a screen or an application.

Rationale: Consent to ambient capture is meaningless if its subjects cannot tell whether it is active. The indication belongs to the room, not to a settings panel.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-6.3

#### ANM-6.4 [MUST] [Class A]

A Class A deployment MUST provide an in-room means of suspending ambient capture that is available to any occupant and that takes effect without administrative approval.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-6.4

#### ANM-6.5 [MUST] [Class A]

Structured records derived from ambient capture MUST remain inside the demarcation boundary and MUST inherit every prohibition of Chapter 3 that applies to inference payloads.

Rationale: Derived records are frequently treated as a different class of data than the capture they came from. They are not, and the boundary must not distinguish them.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-6.5

#### ANM-6.6 [SHOULD] [Class A]

A Class A deployment SHOULD support per-session exclusion of identified participants from ambient capture, so that privilege, works-council obligations, and individual objection can be honored without disabling the room.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-6.6

#### ANM-6.7 [MUST NOT] [Class B]

A Class B deployment MUST NOT represent itself as providing ambient intelligence, ambient capture, or continuous sensory ingestion.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-6.7

### 7. Orchestration & Agent Authority

The bounds within which autonomous software may act. These clauses constrain tool invocation, including invocation through the Model Context Protocol, to authority that is physically established.

Formalizes: Edge-Native Agentic Orchestration (https://www.ainativeoffice.org/sections/orchestration/)

#### ANM-7.1 [MUST] [Class A, B]

The orchestration layer of a conforming deployment MUST execute inside the demarcation boundary, including its policy evaluation, routing decisions, and scheduling state.

Rationale: An orchestrator hosted outside the boundary observes every request it routes, which reproduces the exposure the boundary was drawn to prevent.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.1

#### ANM-7.2 [MUST] [Class A, B]

Every tool invocation available to an autonomous agent in a conforming deployment MUST be declared in advance, and an agent MUST NOT acquire a capability at runtime that was not present in its declared set.

Rationale: Dynamic capability acquisition makes an agent's authority unbounded and unauditable, which no regulated institution can grant standing access under.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.2

#### ANM-7.3 [MUST] [Class A, B]

Tool invocation through the Model Context Protocol in a conforming deployment MUST be authorized against the physical identity established under Chapter 8, and MUST be denied when no authorizing presence is established.

Rationale: This is the specific point at which the agentic workload meets the physical architecture: an agent's reach is bounded by who is verifiably in the room, not by a credential that may have leaked.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.3

#### ANM-7.4 [MUST] [Class A, B]

A conforming deployment MUST record every autonomous tool invocation with the invoking agent, the authorizing identity, the parameters supplied, and the outcome, and MUST retain that record inside the demarcation boundary.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.4

#### ANM-7.5 [MUST] [Class A, B]

A conforming deployment MUST classify tool invocations that mutate external state, transfer value, or communicate outside the organization as requiring explicit human authorization for each occurrence.

Rationale: Autonomy is acceptable for reasoning and retrieval and unacceptable for irreversible action. The line is drawn at consequence, not at capability.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.5

#### ANM-7.6 [MUST] [Class A, B]

Retrieval assets built from tenant material — indexes, knowledge graphs, embeddings, and evaluation sets — MUST be stored inside the demarcation boundary and MUST be owned by the tenant.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.6

#### ANM-7.7 [SHOULD] [Class A]

A conforming deployment SHOULD express retrieval over typed relationships between people, documents, decisions, and events rather than over undifferentiated similarity alone.

Rationale: The ambient record's distinctive value is relational: who met whom, about what, and in what order. Flat similarity search discards precisely that structure.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.7

#### ANM-7.8 [MUST] [Class A, B]

A conforming deployment MUST interpose a policy and authorization engine between the agent and the Model Context Protocol server, such that no tool invocation reaches building hardware or clinical records on the model's authority alone. Policy MUST be externalized from both the model weights and the Model Context Protocol server, MUST be evaluated deterministically, and MUST default to deny.

Rationale: A model that ingests ambient clinical dialogue is ingesting untrusted input. Placing the authorization decision outside the model is what prevents a phrase spoken in the room, dictated from a patient's document, or embedded in a scanned referral from redirecting the agent, and it keeps the decision reviewable by an examiner.

Verification: Configuration evidence showing an external decision engine in the invocation path, its policy corpus under version control, and a default-deny result for an undeclared tool.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.8

#### ANM-7.9 [MUST] [Class A, B]

A conforming deployment MUST treat all ambient capture, patient-supplied documents, and third-party correspondence entering the inference path as untrusted input with respect to agent authority, and MUST NOT allow instructions originating in that content to alter the agent's declared tool set, its authorization scope, or the policy governing it.

Rationale: Prompt injection, privilege escalation through chained invocations, and confused-deputy execution against door-strike or record-retrieval interfaces are the governing risks of an agentic clinical deployment. None of them are mitigated by processing the model locally.

Verification: Documented adversarial testing against injection and escalation attempts, with results retained inside the boundary.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.9

#### ANM-7.10 [MUST] [Class A, B]

Transport between the agent, the policy and authorization engine, and the Model Context Protocol server MUST be mutually authenticated using short-lived workload credentials, and authorization MUST be expressed as fine-grained access control enumerated per tool rather than as a single privileged service identity.

Rationale: The local network sits inside the demarcation boundary but not inside the trust boundary. Locality is not a substitute for authenticating the workloads that speak to each other across it.

Verification: Certificate and policy configuration showing mutual authentication on each hop and a per-tool authorization matrix.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.10

#### ANM-7.11 [MUST NOT] [Class A, B, C]

An implementation MUST NOT treat a discovery artifact such as an llm.txt file as a source of authority, capability, or policy. Machine-level execution MUST be carried by the Model Context Protocol and local programmatic endpoints, and a conforming deployment MUST operate fully with no discovery artifact present.

Rationale: A discovery file is a documentation convention that is trivially editable and unauthenticated. Elevating it to a system-level protocol would place the enclave's capability model in a file that confers no cryptographic assurance whatsoever.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-7.11

### 8. Identity & Physical Access

Entry to the enclave is an authentication event. These clauses require that physical presence be established, recorded, and bound to the inference sessions it authorizes.

Formalizes: Physical Identity & MCP (https://www.ainativeoffice.org/medical/sections/identity/)

#### ANM-8.1 [MUST] [Class A, B]

A conforming deployment MUST treat entry to the enclave as an authentication event of equal standing to a software credential, and MUST record it as such.

Rationale: A sovereign compute environment is only as strong as its physical access log. Treating the door as facilities management rather than as identity infrastructure leaves the strongest control unrecorded.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-8.1

#### ANM-8.2 [MUST] [Class A, B]

A conforming deployment MUST bind each inference session to the physical identity or identities established as present in the enclave at the time the session is initiated.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-8.2

#### ANM-8.3 [MUST] [Class A, B]

Physical access records for a conforming deployment MUST be retained inside the demarcation boundary and MUST be subject to the prohibitions of Chapter 3.

Rationale: Access logs describe who was in the room and when, which is itself privileged information in a transaction, litigation, or clinical context.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-8.3

#### ANM-8.4 [MUST NOT] [Class A, B]

A conforming deployment MUST NOT permit administrative access to inference hardware, storage, or orchestration state from outside its demarcation boundary.

Rationale: Remote administrative access is a payload-capable path with the highest privilege in the system, and its convenience is the most common reason sovereignty claims fail on inspection.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-8.4

#### ANM-8.5 [MUST] [Class A, B]

Maintenance performed by a software integrator MUST occur under an identity distinct from any tenant identity, and MUST be recorded with the same fidelity required of tenant access by ANM-8.1.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-8.5

#### ANM-8.6 [SHOULD] [Class A]

A conforming deployment SHOULD detect and record the presence of unenrolled individuals in the enclave during an active ambient capture session.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-8.6

#### ANM-8.7 [MUST] [Class C]

A Class C shell MUST document the physical access control provisions available at the intended enclave location, and MUST NOT claim identity binding, because no inference sessions exist to bind.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-8.7

### 9. Ownership & Governance

The Tripartite Ownership Model, stated as enforceable separations rather than as commercial preference. These clauses define what each party is forbidden to hold.

Formalizes: The Economics (https://www.ainativeoffice.org/medical/sections/economics/)

#### ANM-9.1 [MUST] [Class A, B]

A conforming deployment MUST separate the property owner, the tenant, and the software integrator into distinct parties whose holdings do not overlap, in accordance with the Tripartite Ownership Model.

Verification: Executed agreements reflect the separation and are available for examination.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.1

#### ANM-9.2 [MUST NOT] [Class A, B]

The property owner in a conforming deployment MUST NOT hold ownership of, access to, or a contingent interest in tenant compute hardware, inference data, retrieval assets, or model outputs.

Rationale: This separation is what allows a landlord to finance and install sovereign infrastructure without acquiring rights that would make the tenant's custody claim unsustainable.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.2

#### ANM-9.3 [MUST NOT] [Class A, B]

The software integrator in a conforming deployment MUST NOT hold ownership of tenant data, policies, evaluations, routing logic, retrieval assets, or commissioned model adaptations.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.3

#### ANM-9.4 [MUST] [Class A, B]

A conforming deployment MUST provide the tenant with a documented exit under which inference capability, retrieval assets, and accumulated institutional memory remain operable after termination of any agreement with the software integrator or the property owner.

Rationale: Sovereignty that evaporates at contract termination was vendor dependence with a longer notice period.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.4

#### ANM-9.5 [MUST] [Class A, B]

A conforming deployment MUST disclose to the tenant every third-party license, model license, and usage restriction that constrains the tenant's use of outputs produced within the enclave.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.5

#### ANM-9.6 [MUST NOT] [Class A, B]

A conforming deployment MUST NOT use tenant material to train, fine-tune, evaluate, or improve any model or system made available to another party.

Rationale: Cross-tenant improvement is the mechanism by which a sovereignty claim is most often quietly voided, and it is rarely visible in the operating architecture.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.6

#### ANM-9.7 [MUST] [Class C]

A Class C shell MUST disclose the ownership structure under which a future enclave would be delivered, so that a prospective tenant can evaluate the separation required by ANM-9.1 before committing.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.7

#### ANM-9.8 [MUST] [Class A, B, C]

Where the property owner is or may be a referral source for the tenant, space and compute arrangements between the parties MUST satisfy an applicable rental exception under 42 CFR § 411.357 in full, including a signed written agreement, a term of at least one year, a description of the premises and equipment covered, space and equipment not exceeding what is reasonable and necessary for the tenant's legitimate business purposes, compensation set in advance at fair market value, and commercial reasonableness assessed independent of referrals.

Rationale: Fair market value is a necessary condition of a defensible arrangement, not a safe harbor in itself. The rental exceptions impose several further conditions, and an arrangement priced correctly but structured loosely still fails.

Verification: Executed agreements together with a contemporaneous independent valuation, refreshed on a defined cycle rather than performed once at signing.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.8

#### ANM-9.9 [MUST NOT] [Class A, B, C]

Compute pricing, capacity allocation, tiering, escalation, discounts, and service credits MUST NOT be determined in any manner that takes into account the volume or value of referrals or other business generated between the parties. Percentage-of-revenue and per-referral compute pricing MUST NOT be used.

Rationale: Capacity provisioned by reference to a tenant's referral footprint rather than its clinical throughput is the specific failure mode this architecture could otherwise enable at scale, and the Anti-Kickback Statute turns on intent rather than on valuation mechanics.

Verification: The compute rate schedule and allocation methodology, documented in terms of throughput and capacity units with no referral-derived variable.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-9.9

### 10. Auditability & Evidence

What a deployment must be able to show an examiner. The specification's argument for its controls is structural, which obligates it to be demonstrable on inspection.

Formalizes: The Compliance Moat (https://www.ainativeoffice.org/medical/sections/compliance/)

#### ANM-10.1 [MUST] [Class A, B]

A conforming deployment MUST be able to demonstrate the absence of an egress path for inference payloads to an examiner on site, without relying on an attestation issued by a third party.

Rationale: The specification's argument for its controls is that architecture can be shown rather than asserted. That claim obligates the deployment to be demonstrable on inspection.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-10.1

#### ANM-10.2 [MUST] [Class A, B]

A conforming deployment MUST maintain records of physical access, tool invocation, model and software version history, and boundary configuration changes, sufficient to reconstruct the operating state of the enclave at any past point within its retention period.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-10.2

#### ANM-10.3 [MUST] [Class A, B]

Audit records in a conforming deployment MUST be append-only and MUST NOT be alterable by the software integrator.

Rationale: An audit record that the operating party can edit does not constrain the operating party.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-10.3

#### ANM-10.4 [MUST] [Class A, B]

A conforming deployment MUST identify the specific statutory or regulatory obligations its architecture is intended to satisfy, and MUST map each to the clauses of this specification relied upon.

Rationale: A claim that architecture supports a regulatory obligation is only useful if it names the obligation. An unmapped claim cannot be examined and should not be credited.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-10.4

#### ANM-10.5 [SHOULD] [Class A, B]

A conforming deployment SHOULD re-verify the acoustic performance required by Chapter 5 and the path enumeration required by ANM-2.2 after any construction, reconfiguration, or hardware change affecting the enclave.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-10.5

#### ANM-10.6 [MUST] [Class A, B, C]

A conforming deployment MUST publish the date of its most recent conformance self-assessment alongside any conformance claim it makes.

Permalink: https://www.ainativeoffice.org/medical/conformance/#anm-10.6

Clauses: 79
