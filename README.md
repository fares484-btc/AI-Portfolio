# Fares Alharthy — AI Systems Portfolio

![Fares Alharthy — AI Systems & Agentic Infrastructure](showcase/portfolio-banner.svg)

[Projects](#projects) · [Architecture](architecture/README.md) · [Engineering](engineering/README.md) · [Evidence](benchmarks/README.md) · [Walkthrough](demos/README.md) · [Roadmap](ROADMAP.md)

## Building governed AI systems

I am an independent AI builder and communications engineer focused on the infrastructure behind reliable agentic systems: governed execution, human authority, persistent context, and verifiable evidence.

This portfolio introduces five independently bounded projects under active engineering development. Each addresses a distinct responsibility in a broader AI systems architecture. The aim is to make AI-assisted work controllable, auditable, and trustworthy rather than merely autonomous.

## Projects

| Project | Responsibility | Documented engineering status |
| --- | --- | --- |
| [NexAura](projects/NexAura.md) | Governed workflow execution and orchestration | Core execution implemented; engineering closure in progress |
| [VARKON](projects/VARKON.md) | Arabic-first human command intelligence | Command interface and controlled integrations implemented; operational validation pending |
| [FED](projects/FED.md) | Deterministic policy and approval decisions | Integrated governance package; commercial release not approved |
| [MemoryOS](projects/MemoryOS.md) | Governed memory and context infrastructure | Memory core implemented; live service binding pending |
| [ProofGate](projects/ProofGate.md) | Product assurance and evidence verification | Approved for a controlled pilot; first real pilot not yet run |

## How the systems fit together

![Conceptual responsibility map](architecture/responsibility-map.svg)

This is a conceptual view of responsibilities, not a production topology or a claim of live end-to-end integration. The engines retain independent boundaries. VARKON provides a human-facing control surface; FED evaluates authority; NexAura executes within approved constraints; MemoryOS supplies governed context; ProofGate evaluates evidence independently of execution.

## Engineering evidence

Selected, dated engineering records from the private development projects:

| Project | Recorded verification milestone |
| --- | --- |
| NexAura | 323/323 checks passed on a merged baseline (5 Dec 2026) |
| VARKON | 494/494 local tests passed on the recorded baseline; associated CI successful (1 Dec 2026 record) |
| FED | 257 tests recorded for the office-policy milestone (23 Nov 2026) |
| MemoryOS | 73 tests recorded for tenant isolation and deployment-preparation work (23 Nov 2026) |
| ProofGate | 70/70 tests passed at the technical acceptance milestone (25 Oct 2026 record) |

These are historical engineering records, not a common benchmark, an independent certification, or proof of production readiness. See [evidence scope and limitations](benchmarks/README.md).

## Engineering principles

- Explicit human authority and bounded actions.
- Typed contracts and validated inputs.
- Separation of policy, execution, memory, and assurance.
- Fail-closed behavior and evidence-backed review.
- Least-privilege integration and privacy by default.

## What I am building toward

Provider-neutral AI infrastructure that can support supervised agents and controlled business workflows, with Arabic-first human interaction where relevant. Future integrations and deployments remain subject to verification and explicit approval.

## About this repository

This is a public-facing portfolio, not an open-source distribution of the underlying products. Source code, credentials, live customer data, internal configurations, and non-public evidence remain private. The diagrams and walkthrough are explanatory assets. No production service, API, or customer deployment is offered through this repository.

**Contact:** [GitHub profile](https://github.com/fares484-btc).

[Copyright and usage](COPYRIGHT.md) · [Security and responsible disclosure](SECURITY.md)
