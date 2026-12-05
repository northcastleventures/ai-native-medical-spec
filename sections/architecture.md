---
title: "How the Architecture Works"
version: "0.2.1"
canonical: "https://www.ainativeoffice.org/medical/sections/architecture/"
---
# How the Architecture Works

> From *Sovereign Clinical AI Edge Infrastructure* — Version 0.2.1 — RFC. Canonical URL: https://www.ainativeoffice.org/medical/sections/architecture/

The sovereign edge pipeline, the glass-to-photon latency budget, and the Tripartite Ownership Model in a Medical Office Building.

### The Sovereign Edge Pipeline

The AI-Native Medical Office Building processes ambient clinical reality through an integrated hardware and protocol pipeline sited entirely inside the property. Sensor data is designed to flow from exam-room devices into local GPU memory without crossing a public WAN boundary. Each stage is a discrete, inspectable layer of the sovereign enclave.

| Pipeline Layer | Integrated Hardware & Protocol | Core Functional Mechanic |
| --- | --- | --- |
| 1. Ambient Spatial Sensing | Shure MXA920 ceiling array + Casambi BLE mesh (48 kHz/24-bit, AES67/Dante, PTP sync) | Dynamic beamforming isolates speaker audio; BLE Angle-of-Arrival tracks provider and patient position in real time. |
| 2. Telecom Ingestion | Asterisk PBX + ARI interface (bidirectional RTP stream forking) | Ingests uncompressed audio directly into processing memory without touching persistent storage disks. |
| 3. Ephemeral In-Memory Pipeline | Linux tmpfs RAM disk (/dev/shm) | Processes raw audio frames entirely in volatile RAM; buffers are released on session termination — minimizing persistent raw encounter media. Generated artifacts are persisted downstream. |
| 4. Local Speech Recognition | Streaming Whisper ASR (LocalAgreement policy) on local GPU cores | Converts multi-speaker clinical dialogue into streaming text, targeting sub-3-second latency, without cloud egress. |
| 5. Deterministic Reasoning | Memgraph C++ in-memory database (native C++, no JVM) | Traverses local patient records and medical ontologies for GraphRAG contextual queries, targeting sub-millisecond execution. |
| 6. Sovereign Compute Enclave | NVIDIA L40S bare-metal GPU cluster (Ada Lovelace, 48 GB GDDR6, FP8 Transformer Engine) | Executes MONAI imaging triage, high-frame-rate AR guidance, and clinical LLM synthesis. |
| 7. Execution & Policy Layer | Model Context Protocol (MCP) server over JSON-RPC/REST, fronted by a Policy & Authorization Engine (OPA, mTLS, fine-grained RBAC) | Exposes room acoustic profiles, spatial channels, and compute endpoints to clinical AI agents, with every tool call authorized deterministically before execution. An optional llm.txt file provides human- and agent-readable discovery only. |

Featuring 48 GB of GDDR6 memory, 864 GB/s memory bandwidth, 18,176 CUDA cores, and 568 fourth-generation Tensor Cores running the FP8 Transformer Engine, a single L40S node is rated by NVIDIA at up to 1,466 TFLOPS of FP8 inference compute (NVIDIA's published peak figure). Operating over a local dark-fiber or enterprise 10GbE LAN, sensor data is designed to flow directly from exam-room devices to local GPU memory without crossing a public WAN boundary.

### The Glass-to-Photon Latency Budget

GPU locality is a necessary condition for interactive clinical guidance, not a sufficient one. Proximity removes wide-area transit from the path; it does not remove sensor integration time, codec and color-space conversion, scheduling jitter, or display scan-out. A specification that claims an interactive latency figure is therefore obligated to state where every millisecond is spent, and to require that the figure be measured at the display rather than inferred from the inference kernel.

The budget below allocates the end-to-end path from photons entering the sensor to photons leaving the display panel. Each line is independently measurable, which makes the total falsifiable on a specific deployment instead of aspirational across all of them.

$$L_{\text{total}} = L_{\text{capture}} + L_{\text{transport}} + L_{\text{inference}} + L_{\text{render}}$$

$$L_{\text{total}} = 3\,\text{ms} + 1\,\text{ms} + 5\,\text{ms} + 4\,\text{ms} = 13\,\text{ms}$$

| Budget Stage | Allocation | Dominant Contributor | Measurement Method |
| --- | --- | --- | --- |
| Sensor capture & exposure | 3 ms | Rolling-shutter readout, sensor integration time, MIPI serialization | Hardware timestamp at frame-ready interrupt against an external strobe reference |
| Local transport & ingestion | 1 ms | 10GbE/dark-fiber transit, PTP-synchronized AES67 framing, DMA into GPU memory | PTP-correlated packet capture at both endpoints |
| FP8 inference execution | 5 ms | L40S Tensor Core kernel execution, batch assembly, memory-bandwidth pressure | CUDA event instrumentation at kernel entry and exit, reported at p99 rather than mean |
| Render, encode & scan-out | 4 ms | Overlay composition, display pipeline latency, panel refresh interval | High-frame-rate photodiode capture of the panel against the source strobe |
| Total budgeted path | 13 ms | Sum of allocations, exclusive of scheduling-jitter headroom | End-to-end glass-to-photon measurement, verified per site |

Thirteen milliseconds sits inside the approximately 15-millisecond threshold above which overlay misregistration becomes perceptible during instrument manipulation, but it does so with only two milliseconds of margin. That margin is the operative engineering constraint: a deployment that adds a display with 8 milliseconds of internal processing, batches inference requests across concurrent rooms, or permits a non-real-time kernel to preempt the inference thread will exceed the budget regardless of how close the GPU sits to the patient. Conformance requires measurement at p99 under clinical load, not a best-case figure captured on an idle node.

### The Tripartite Ownership Model

The governance architecture rests on a clear separation of ownership and responsibility across three parties, each with a distinct role and none with access to what belongs to the other two. This structure is intended to support a defensible separation between physical real estate, compute hardware custody, and clinical intelligence operations.

The Landlord provisions the physical environment: the hardened subterranean or utility shell, the STC-55 acoustic isolation, the 208V/415V three-phase power envelope, the Direct-to-Chip liquid-cooling manifolds, and the dark-fiber pathways. The Landlord builds and maintains the enclave. Under the model, the Landlord has no access to the tenant's compute or clinical data.

The Tenant — the medical practice — owns the compute hardware outright under a Bring Your Own Silicon (BYOS) framework. Physical custody and legal title to the NVIDIA L40S cluster running inference workloads belong to the practice, installed in the practice's dedicated space, with access restricted to the practice. The model provides for no shared compute pool and no subprocessor inside the hardware envelope.

The Software Integrator deploys and operates the intelligence stack — the MCP server, the ephemeral ingestion pipeline, the Whisper and MONAI and Memgraph runtimes — binding the tenant's compute to the physical sensors and keeping the stack current. The Software Integrator operates at the software layer only. Under the model it does not hold, transmit, or access the tenant's PHI or clinical outputs.

The intended result: no shared compute in the stack, no third-party model access to clinical inference, and data custody that follows from who owns what — supported by policy, not replaced by it.

### Physical Sovereignty

Deploying high-density GPU nodes in a Medical Office Building requires an overhaul of the traditional Intermediate Distribution Frame closet, which is engineered for low-density switches and small UPS units and is typically unsuited to the power, heat, and acoustic load of a sovereign compute enclave. Systems architects instead build a dedicated subterranean or utility node.

The enclave is constructed with double-stud wall assemblies, resilient channels, and sound-dampening insulation engineered to an STC-55 acoustic isolation rating, to limit operational noise reaching adjacent clinical areas and to limit the intelligibility of clinical conversation outside the enclave. Acoustic isolation is treated as a security control, not a comfort amenity, and it is specified against measurable criteria rather than asserted absolutes: STC-55 assemblies are engineered to achieve a Privacy Index greater than 95% and an Articulation Index below 0.05 under ASTM E1130 field testing for confidential speech privacy. Those figures describe the intelligibility available to a listener at the boundary under defined test conditions; they are a quantified confidentiality threshold, not a claim that audio is physically unrecoverable by an instrumented adversary. Cooling is addressed with Direct-to-Chip liquid cooling — cold plates attached directly to the GPU and CPU processors circulating a closed-loop coolant — which removes the need for high-decibel chassis fans, helps hold stable junction temperatures, and lets high-density nodes run in compact utility spaces.

### Ambient Clinical Intelligence

A clinical AI deployment built only on structured inputs — typed EHR notes, post-visit summaries, dictated letters — operates on a reduced version of the encounter. Physicians spend up to two hours on EHR documentation for every hour of direct patient engagement, and the gap between what happened in the room and what got charted afterward is where clinical reasoning can go undocumented and billing codes can be missed.

The AI-Native Medical Office Building is designed to narrow that gap. Exam rooms feature ceiling-mounted Shure MXA920 acoustic arrays whose steerable beams isolate speaker voices while filtering HVAC and hallway noise. Uncompressed audio routes into an ephemeral /dev/shm RAM directory on the local GPU node, where a streaming Whisper model transcribes multi-speaker dialogue at sub-3-second latency. A local Memgraph C++ GraphRAG engine links spoken terms to the clinic's local EHR records and drafts structured SOAP notes with suggested ICD-10 and CPT codes for clinician review, with the aim of completing the draft before the patient leaves the suite. Because audio frames are processed in volatile RAM and released on session end, the design does not write raw voice recordings to disk or transmit them externally.

The design intent is not surveillance. It is the practice's own intelligence system, operating on the practice's own data, in the practice's own sovereign enclave, for the practice's own clinical and administrative benefit.

### Taxonomy of Medical Practices & AI-Native Workloads

The sovereign edge pipeline specializes to the workload of each practice type. Primary care runs ambient transcription and GraphRAG synthesis; ambulatory surgery runs AR overlay against a published glass-to-photon budget; radiology runs local volumetric DICOM triage via MONAI; orthopedics runs markerless kinematic gait analysis; and dermatology runs multi-spectral image alignment. Each targets a distinct latency threshold and clinical outcome, and each is designed to keep its highest-sensitivity data — voice, DICOM volumes, facial imagery — inside the building.

| Practice Specialty | Primary AI Workload | Software & GPU Target | Latency Threshold | Key Clinical Outcome |
| --- | --- | --- | --- | --- |
| Primary Care & Internal Medicine | Ambient transcription & contextual GraphRAG synthesis | Streaming Whisper ASR + Memgraph C++ GraphRAG on L40S | < 3.0 s (streaming text) | Aims to reduce documentation time; drafts suggested ICD-10/CPT codes for clinician review. |
| Ambulatory Surgery & Urgent Care | Low-latency heads-up AR visual overlay & triage | Low-latency computer vision + AR render engine on L40S | 13 ms budget (glass-to-photon), measured per site | Supports sterile-field workflows; holds AR display latency to a measured budget; can automate operative logging. |
| Diagnostic Radiology & Imaging | Local volumetric DICOM triage & screening | MONAI framework + FP8 tensor execution on bare-metal cluster | < 5.0 s (3D study triage) | Can flag studies with suspected emergent findings for prioritized review; avoids WAN transfer for on-site triage. |
| Orthopedics & Sports Medicine | Markerless kinematic gait analysis & motion capture | High-frame-rate multi-stream skeletal pose estimation | < 15 ms render target, measured per site | 3D joint kinematic reports available during routine office visits. |
| Medical Aesthetics & Dermatology | Multi-spectral image alignment & spatial feature mapping | Calibrated image segmentation & spatial registration models | < 1.0 s (image alignment) | Facial imagery retained within the tenant boundary; supports automated tracking of lesions and tissue volume. |

### The Four Principles

> **Zero Egress.** No configured path carries inference payloads, ambient telemetry, or PHI across the property's network boundary. The inference runs on tenant-owned GPUs inside the building. Generated outputs are retained under the practice's custody and safeguards.

> **The Room as the Interface.** The exam room is the primary data source. The encounter is captured directly through ceiling arrays and spatial mesh rather than reconstructed from a typed note.

> **The Hardened Shell.** Acoustic and physical isolation engineered to STC-55 and verified by ASTM E1130 field measurement, with Direct-to-Chip liquid cooling. The shell makes sovereignty physically inspectable rather than merely asserted in policy — and the policy layer still has to exist.

> **Sovereign Compute.** Tenant-owned NVIDIA L40S silicon under a BYOS framework. No per-token billing, no third-party model access, and no cloud subprocessor in the inference chain.
